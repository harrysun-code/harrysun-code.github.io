---
title: 构建你自己的文本编辑器：第 4 章 - 文本查看器
date: 2026-12-24
categories: [build-your-own-x]
tags: [构建你自己的文本编辑器]
toc: true
description: 《构建你自己的文本编辑器》系列第 4/8 章：文本查看器。用 C 语言分 184 步从零构建文本编辑器，译自 antirez 的 kilo。
---
> 本文是《构建你自己的文本编辑器》系列第 4/8 章，译自 [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) [返回目录](/posts/kilo-tutorial/)

# 文本查看器

## 单行查看器

先为编辑器中存储一行文本创建一个数据类型。

**步骤 55：`erow`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -29,10 +29,17 @@ enum editorKey {
 
 /*** data ***/
 
+typedef struct erow {
+  int size;
+  char *chars;
+} erow;
+
 struct editorConfig {
   int cx, cy;
   int screenrows;
   int screencols;
+  int numrows;
+  erow row;
   struct termios orig_termios;
 };
 
@@ -286,6 +293,7 @@ void editorProcessKeypress() {
 void initEditor() {
   E.cx = 0;
   E.cy = 0;
+  E.numrows = 0;
 
   if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
 }
```

`erow` 代表 "editor row"（编辑器行），它用指向动态分配字符数据的指针和长度来保存一行文本。`typedef` 让我们可以直接用 `erow` 指代这个类型，而不必写 `struct erow`。

我们往编辑器全局状态里加一个 `erow` 值，以及一个 `numrows` 变量。目前编辑器只显示一行文本，所以 `numrows` 只可能是 `0` 或 `1`，在 `initEditor()` 里初始化为 `0`。

现在往这个 `erow` 里填点文字。暂时还不用操心从文件读取，先硬编码一个 "Hello, world" 字符串。

**步骤 56：`hello-world`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -6,6 +6,7 @@
 #include <stdlib.h>
 #include <string.h>
 #include <sys/ioctl.h>
+#include <sys/types.h>
 #include <termios.h>
 #include <unistd.h>
 
@@ -157,6 +158,19 @@ int getWindowSize(int *rows, int *cols) {
   }
 }
 
+/*** file i/o ***/
+
+void editorOpen() {
+  char *line = "Hello, world!";
+  ssize_t linelen = 13;
+
+  E.row.size = linelen;
+  E.row.chars = malloc(linelen + 1);
+  memcpy(E.row.chars, line, linelen);
+  E.row.chars[linelen] = '\0';
+  E.numrows = 1;
+}
+
 /*** append buffer ***/
 
 struct abuf {
@@ -301,6 +315,7 @@ void initEditor() {
 int main() {
   enableRawMode();
   initEditor();
+  editorOpen();
 
   while (1) {
     editorRefreshScreen();
```

`malloc()` 来自 `<stdlib.h>`，`ssize_t` 来自 `<sys/types.h>`。

`editorOpen()` 最终会用于打开并读取磁盘上的文件，所以我们把它放在新的 `/*** file i/o ***/` 分段中。要把 "Hello, world" 消息加载进编辑器的 `erow` 结构体，我们把 `size` 字段设为消息长度，用 `malloc()` 分配所需内存，再用 `memcpy()` 把消息复制到指向这块内存的 `chars` 字段。最后把 `E.numrows` 设为 `1`，表示 `erow` 现在包含一行应该显示出来的内容。

那就把它显示出来吧。

**步骤 57：`draw-erow`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -198,20 +198,26 @@ void abFree(struct abuf *ab) {
 void editorDrawRows(struct abuf *ab) {
   int y;
   for (y = 0; y < E.screenrows; y++) {
-    if (y == E.screenrows / 3) {
-      char welcome[80];
-      int welcomelen = snprintf(welcome, sizeof(welcome),
-        "Kilo editor -- version %s", KILO_VERSION);
-      if (welcomelen > E.screencols) welcomelen = E.screencols;
-      int padding = (E.screencols - welcomelen) / 2;
-      if (padding) {
+    if (y >= E.numrows) {
+      if (y == E.screenrows / 3) {
+        char welcome[80];
+        int welcomelen = snprintf(welcome, sizeof(welcome),
+          "Kilo editor -- version %s", KILO_VERSION);
+        if (welcomelen > E.screencols) welcomelen = E.screencols;
+        int padding = (E.screencols - welcomelen) / 2;
+        if (padding) {
+          abAppend(ab, "~", 1);
+          padding--;
+        }
+        while (padding--) abAppend(ab, " ", 1);
+        abAppend(ab, welcome, welcomelen);
+      } else {
         abAppend(ab, "~", 1);
-        padding--;
       }
-      while (padding--) abAppend(ab, " ", 1);
-      abAppend(ab, welcome, welcomelen);
     } else {
-      abAppend(ab, "~", 1);
+      int len = E.row.size;
+      if (len > E.screencols) len = E.screencols;
+      abAppend(ab, E.row.chars, len);
     }
 
     abAppend(ab, "\x1b[K", 3);
```

我们把之前的行绘制代码包进一个 `if` 语句，用来判断当前绘制的是文本缓冲区中的一行，还是文本缓冲区末尾之后的空行。

要绘制文本缓冲区中的一行，只需写出 `erow` 的 `chars` 字段；但在此之前，如果这一行会超出屏幕右边缘，要先截断。

接下来让用户打开一个真正的文本文件，读取并显示文件的第一行。

**步骤 58：`open-file`**（可能编译也可能不编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -160,15 +160,26 @@ int getWindowSize(int *rows, int *cols) {
 
 /*** file i/o ***/
 
-void editorOpen() {
-  char *line = "Hello, world!";
-  ssize_t linelen = 13;
+void editorOpen(char *filename) {
+  FILE *fp = fopen(filename, "r");
+  if (!fp) die("fopen");
 
-  E.row.size = linelen;
-  E.row.chars = malloc(linelen + 1);
-  memcpy(E.row.chars, line, linelen);
-  E.row.chars[linelen] = '\0';
-  E.numrows = 1;
+  char *line = NULL;
+  size_t linecap = 0;
+  ssize_t linelen;
+  linelen = getline(&line, &linecap, fp);
+  if (linelen != -1) {
+    while (linelen > 0 && (line[linelen - 1] == '\n' ||
+                           line[linelen - 1] == '\r'))
+      linelen--;
+    E.row.size = linelen;
+    E.row.chars = malloc(linelen + 1);
+    memcpy(E.row.chars, line, linelen);
+    E.row.chars[linelen] = '\0';
+    E.numrows = 1;
+  }
+  free(line);
+  fclose(fp);
 }
 
 /*** append buffer ***/
@@ -318,10 +329,12 @@ void initEditor() {
   if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
 }
 
-int main() {
+int main(int argc, char *argv[]) {
   enableRawMode();
   initEditor();
-  editorOpen();
+  if (argc >= 2) {
+    editorOpen(argv[1]);
+  }
 
   while (1) {
     editorRefreshScreen();
```

`FILE`、`fopen()` 和 `getline()` 来自 `<stdio.h>`。

`editorOpen()` 的核心逻辑不变，只是现在 `line` 和 `linelen` 来自 `getline()`，不再是硬编码的值。

`editorOpen()` 现在接受一个文件名，并用 `fopen()` 打开文件来读取。我们通过检查命令行参数来让用户选择要打开的文件：如果传了文件名，就调用 `editorOpen()` 并传入该文件名；如果直接运行 `./kilo` 而不带参数，就不会调用 `editorOpen()`，用户将从一个空白文件开始。

当我们不知道每行该分配多少内存时，`getline()` 非常适合从文件读取行，它会替你管理内存。先传给它一个空的 `line` 指针和 `linecap`（行容量）`0`，它会为读到的下一行分配新内存，让 `line` 指向这块内存，并把 `linecap` 设为已分配的大小。返回值是读到的行长度，到达文件末尾、没有更多行可读时返回 `-1`。等以后让 `editorOpen()` 读取多行时，就可以反复把新的 `line` 和 `linecap` 传回 `getline()`；只要 `linecap` 足够容纳下一行，它就会尽量复用 `line` 指向的内存。目前我们只把它读到的那一行复制到 `E.row.chars`，然后 `free()` 掉 `getline()` 分配的 `line`。

复制到 `erow` 之前，我们还会去掉行尾的换行符或回车符。既然每个 `erow` 代表一行文本，在末尾存一个换行符就没有意义。

如果编译器对 `getline()` 报错，可能需要定义一个[特性测试宏（feature test macro）](https://www.gnu.org/software/libc/manual/html_node/Feature-Test-Macros.html)。即使在本机不加也能编译通过，我们还是加上它们，让代码更具可移植性。

**步骤 59：`feature-test-macros`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -1,5 +1,9 @@
 /*** includes ***/
 
+#define _DEFAULT_SOURCE
+#define _BSD_SOURCE
+#define _GNU_SOURCE
+
 #include <ctype.h>
 #include <errno.h>
 #include <stdio.h>
```

我们把它们放在 `#include` 之前，因为要包含的头文件会根据这些宏来决定开放哪些特性。

现在顺手修一个小 bug：我们希望欢迎信息只在用户不带参数启动程序时显示，打开文件时不要显示，免得挡住文件内容。

**步骤 60：`hide-welcome`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -214,7 +214,7 @@ void editorDrawRows(struct abuf *ab) {
   int y;
   for (y = 0; y < E.screenrows; y++) {
     if (y >= E.numrows) {
-      if (y == E.screenrows / 3) {
+      if (E.numrows == 0 && y == E.screenrows / 3) {
         char welcome[80];
         int welcomelen = snprintf(welcome, sizeof(welcome),
           "Kilo editor -- version %s", KILO_VERSION);
```

好了，现在只有文本缓冲区完全为空时才会显示欢迎信息。

## 多行

要存储多行，我们把 `E.row` 改成 `erow` 结构体数组。它将是动态分配的数组，所以我们把它做成指向 `erow` 的指针，并初始化为 `NULL`。（这会破坏一些原本不把 `E.row` 当指针的代码，所以接下来几步程序会编译失败。）

**步骤 61：`erow-array`**（无法编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -44,7 +44,7 @@ struct editorConfig {
   int screenrows;
   int screencols;
   int numrows;
-  erow row;
+  erow *row;
   struct termios orig_termios;
 };
 
@@ -329,6 +329,7 @@ void initEditor() {
   E.cx = 0;
   E.cy = 0;
   E.numrows = 0;
+  E.row = NULL;
 
   if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
 }
```

接着把 `editorOpen()` 中初始化 `E.row` 的代码移到一个新函数 `editorAppendRow()` 里，并放到新分段 `/*** row operations ***/` 下。

**步骤 62：`append-row`**（无法编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -162,6 +162,16 @@ int getWindowSize(int *rows, int *cols) {
   }
 }
 
+/*** row operations ***/
+
+void editorAppendRow(char *s, size_t len) {
+  E.row.size = len;
+  E.row.chars = malloc(len + 1);
+  memcpy(E.row.chars, s, len);
+  E.row.chars[len] = '\0';
+  E.numrows = 1;
+}
+
 /*** file i/o ***/
 
 void editorOpen(char *filename) {
@@ -176,11 +186,7 @@ void editorOpen(char *filename) {
     while (linelen > 0 && (line[linelen - 1] == '\n' ||
                            line[linelen - 1] == '\r'))
       linelen--;
-    E.row.size = linelen;
-    E.row.chars = malloc(linelen + 1);
-    memcpy(E.row.chars, line, linelen);
-    E.row.chars[linelen] = '\0';
-    E.numrows = 1;
+    editorAppendRow(line, linelen);
   }
   free(line);
   fclose(fp);
```

注意我们把 `line` 和 `linelen` 变量重命名成了 `s` 和 `len`，它们现在是 `editorAppendRow()` 的参数。

我们希望 `editorAppendRow()` 为新的 `erow` 分配空间，然后把给定字符串复制到 `E.row` 数组末尾的新 `erow` 中。现在就来做。

**步骤 63：`fix-append-row`**（无法编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -165,11 +165,14 @@ int getWindowSize(int *rows, int *cols) {
 /*** row operations ***/
 
 void editorAppendRow(char *s, size_t len) {
-  E.row.size = len;
-  E.row.chars = malloc(len + 1);
-  memcpy(E.row.chars, s, len);
-  E.row.chars[len] = '\0';
-  E.numrows = 1;
+  E.row = realloc(E.row, sizeof(erow) * (E.numrows + 1));
+
+  int at = E.numrows;
+  E.row[at].size = len;
+  E.row[at].chars = malloc(len + 1);
+  memcpy(E.row[at].chars, s, len);
+  E.row[at].chars[len] = '\0';
+  E.numrows++;
 }
 
 /*** file i/o ***/
```

必须告诉 `realloc()` 要分配多少字节，所以把每个 `erow` 占用的字节数（`sizeof(erow)`）乘以想要的行数。然后把 `at` 设为要初始化的新行的索引，并把所有 `E.row` 替换为 `E.row[at]`。最后把 `E.numrows = 1` 改为 `E.numrows++`。

接下来更新 `editorDrawRows()`，打印当前行时改用 `E.row[y]` 而非 `E.row`。

**步骤 64：`draw-multiple-erows`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -239,9 +239,9 @@ void editorDrawRows(struct abuf *ab) {
         abAppend(ab, "~", 1);
       }
     } else {
-      int len = E.row.size;
+      int len = E.row[y].size;
       if (len > E.screencols) len = E.screencols;
-      abAppend(ab, E.row.chars, len);
+      abAppend(ab, E.row[y].chars, len);
     }
 
     abAppend(ab, "\x1b[K", 3);
```

此时代码应该能编译了，但仍只从文件读取一行。给 `editorOpen()` 加一个 `while` 循环，把整个文件读进 `E.row`。

**步骤 65：`read-multiple-lines`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -184,8 +184,7 @@ void editorOpen(char *filename) {
   char *line = NULL;
   size_t linecap = 0;
   ssize_t linelen;
-  linelen = getline(&line, &linecap, fp);
-  if (linelen != -1) {
+  while ((linelen = getline(&line, &linecap, fp)) != -1) {
     while (linelen > 0 && (line[linelen - 1] == '\n' ||
                            line[linelen - 1] == '\r'))
       linelen--;
```

这个 `while` 循环能工作，是因为 `getline()` 到达文件末尾、没有更多行可读时会返回 `-1`。

现在运行 `./kilo kilo.c`，应该能看到屏幕上被文本内容填满。

## 垂直滚动

接下来让用户能浏览整个文件，而不只是看开头几行。我们向全局编辑器状态添加一个 `rowoff`（行偏移）变量，记录用户当前滚动到了文件的哪一行。

**步骤 66：`rowoff`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -41,6 +41,7 @@ typedef struct erow {
 
 struct editorConfig {
   int cx, cy;
+  int rowoff;
   int screenrows;
   int screencols;
   int numrows;
@@ -336,6 +337,7 @@ void editorProcessKeypress() {
 void initEditor() {
   E.cx = 0;
   E.cy = 0;
+  E.rowoff = 0;
   E.numrows = 0;
   E.row = NULL;
 
```

把它初始化为 `0`，表示默认滚动到文件顶部。

现在让 `editorDrawRows()` 根据 `rowoff` 的值显示正确的行范围。

**步骤 67：`filerow`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -222,7 +222,8 @@ void abFree(struct abuf *ab) {
 void editorDrawRows(struct abuf *ab) {
   int y;
   for (y = 0; y < E.screenrows; y++) {
-    if (y >= E.numrows) {
+    int filerow = y + E.rowoff;
+    if (filerow >= E.numrows) {
       if (E.numrows == 0 && y == E.screenrows / 3) {
         char welcome[80];
         int welcomelen = snprintf(welcome, sizeof(welcome),
@@ -239,9 +240,9 @@ void editorDrawRows(struct abuf *ab) {
         abAppend(ab, "~", 1);
       }
     } else {
-      int len = E.row[y].size;
+      int len = E.row[filerow].size;
       if (len > E.screencols) len = E.screencols;
-      abAppend(ab, E.row[y].chars, len);
+      abAppend(ab, E.row[filerow].chars, len);
     }
 
     abAppend(ab, "\x1b[K", 3);
```

要得到每个 `y` 位置应显示的文件行，把 `E.rowoff` 加到 `y` 上。所以定义一个新变量 `filerow` 保存这个值，并用它作为 `E.row` 的索引。

那么在哪里设置 `E.rowoff` 呢？我们的策略是：检查光标是否移出了可见窗口，如果是，就调整 `E.rowoff`，让光标刚好位于可见窗口内。把这段逻辑放进 `editorScroll()`，并在刷新屏幕前调用它。

**步骤 68：`editor-scroll`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -219,6 +219,15 @@ void abFree(struct abuf *ab) {
 
 /*** output ***/
 
+void editorScroll() {
+  if (E.cy < E.rowoff) {
+    E.rowoff = E.cy;
+  }
+  if (E.cy >= E.rowoff + E.screenrows) {
+    E.rowoff = E.cy - E.screenrows + 1;
+  }
+}
+
 void editorDrawRows(struct abuf *ab) {
   int y;
   for (y = 0; y < E.screenrows; y++) {
@@ -253,6 +262,8 @@ void editorDrawRows(struct abuf *ab) {
 }
 
 void editorRefreshScreen() {
+  editorScroll();
+
   struct abuf ab = ABUF_INIT;
 
   abAppend(&ab, "\x1b[?25l", 6);
```

第一个 `if` 检查光标是否位于可见窗口上方，若是则向上滚动到光标处。第二个 `if` 检查光标是否越过了可见窗口底部，其中的算术稍微复杂些，因为 `E.rowoff` 指的是屏幕*顶部*的内容，而要讨论屏幕*底部*就需要把 `E.screenrows` 牵扯进来。

现在让光标能够越过屏幕底部（但不能越过文件末尾）。

**步骤 69：`enable-vertical-scroll`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -301,7 +301,7 @@ void editorMoveCursor(int key) {
       }
       break;
     case ARROW_DOWN:
-      if (E.cy != E.screenrows - 1) {
+      if (E.cy < E.numrows) {
         E.cy++;
       }
       break;
```

运行 `./kilo kilo.c` 时应该就能滚动查看整个文件了。（如果文件包含制表符，你会看到重绘时制表符占据的字符没有被正确擦掉，我们很快会修这个问题；在此期间可以用不含很多制表符的文件来测试。）

如果试着往回滚，可能会发现光标位置不对。那是因为 `E.cy` 已经不再指光标在屏幕上的位置，而是指光标在文本文件中的位置。要把光标放到屏幕上，现在得从 `E.cy` 中减去 `E.rowoff`。

**步骤 70：`fix-cursor-scrolling`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -272,7 +272,7 @@ void editorRefreshScreen() {
   editorDrawRows(&ab);
 
   char buf[32];
-  snprintf(buf, sizeof(buf), "\x1b[%d;%dH", E.cy + 1, E.cx + 1);
+  snprintf(buf, sizeof(buf), "\x1b[%d;%dH", (E.cy - E.rowoff) + 1, E.cx + 1);
   abAppend(&ab, buf, strlen(buf));
 
   abAppend(&ab, "\x1b[?25h", 6);
```

## 水平滚动

现在来做水平滚动，实现方式和垂直滚动几乎一样。先往全局编辑器状态添加 `coloff`（列偏移）变量。

**步骤 71：`coloff`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -42,6 +42,7 @@ typedef struct erow {
 struct editorConfig {
   int cx, cy;
   int rowoff;
+  int coloff;
   int screenrows;
   int screencols;
   int numrows;
@@ -350,6 +351,7 @@ void initEditor() {
   E.cx = 0;
   E.cy = 0;
   E.rowoff = 0;
+  E.coloff = 0;
   E.numrows = 0;
   E.row = NULL;
 
```

要按列偏移显示每一行，我们用 `E.coloff` 作为每个 `erow` 的 `chars` 索引，并从行长度中减去偏移左侧的字符数。

**步骤 72：`use-coloff`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -250,9 +250,10 @@ void editorDrawRows(struct abuf *ab) {
         abAppend(ab, "~", 1);
       }
     } else {
-      int len = E.row[filerow].size;
+      int len = E.row[filerow].size - E.coloff;
+      if (len < 0) len = 0;
       if (len > E.screencols) len = E.screencols;
-      abAppend(ab, E.row[filerow].chars, len);
+      abAppend(ab, &E.row[filerow].chars[E.coloff], len);
     }
 
     abAppend(ab, "\x1b[K", 3);
```

注意从长度中减去 `E.coloff` 后，`len` 可能是负数，表示用户水平滚动到了行尾之外。此时把 `len` 设为 `0`，这一行就不显示任何内容。

接下来更新 `editorScroll()` 以处理水平滚动。

**步骤 73：`editor-scroll-horizontal`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -227,6 +227,12 @@ void editorScroll() {
   if (E.cy >= E.rowoff + E.screenrows) {
     E.rowoff = E.cy - E.screenrows + 1;
   }
+  if (E.cx < E.coloff) {
+    E.coloff = E.cx;
+  }
+  if (E.cx >= E.coloff + E.screencols) {
+    E.coloff = E.cx - E.screencols + 1;
+  }
 }
 
 void editorDrawRows(struct abuf *ab) {
```

可以看到它与垂直滚动代码完全对称：只需把 `E.cy` 换成 `E.cx`，`E.rowoff` 换成 `E.coloff`，`E.screenrows` 换成 `E.screencols`。

现在让用户能滚动越过屏幕右边缘。

**步骤 74：`enable-horizontal-scroll`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -299,9 +299,7 @@ void editorMoveCursor(int key) {
       }
       break;
     case ARROW_RIGHT:
-      if (E.cx != E.screencols - 1) {
-        E.cx++;
-      }
+      E.cx++;
       break;
     case ARROW_UP:
       if (E.cy != 0) {
```

应该可以确认水平滚动已经生效。

接下来像垂直滚动那样修正光标定位。

**步骤 75：`fix-cursor-scrolling-horizontal`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -280,7 +280,8 @@ void editorRefreshScreen() {
   editorDrawRows(&ab);
 
   char buf[32];
-  snprintf(buf, sizeof(buf), "\x1b[%d;%dH", (E.cy - E.rowoff) + 1, E.cx + 1);
+  snprintf(buf, sizeof(buf), "\x1b[%d;%dH", (E.cy - E.rowoff) + 1,
+                                            (E.cx - E.coloff) + 1);
   abAppend(&ab, buf, strlen(buf));
 
   abAppend(&ab, "\x1b[?25h", 6);
```

## 限制向右滚动

现在 `E.cx` 和 `E.cy` 都指光标在文件中的位置，而不是屏幕上的位置。因此接下来几步的目标是让 `E.cx` 和 `E.cy` 始终只指向文件中的有效位置，否则用户可能把光标移到某一行很靠右的地方并在那里插入文本，这就不太合理了。（仅有的两个例外是：`E.cx` 可以指向行尾之后一个字符的位置，以便能在行尾插入字符；`E.cy` 可以指向文件末尾之后一行，以便能方便地在文件末尾添加新行。）

先不允许用户滚动越过当前行的末尾。

**步骤 76：`scroll-limits`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -293,6 +293,8 @@ void editorRefreshScreen() {
 /*** input ***/
 
 void editorMoveCursor(int key) {
+  erow *row = (E.cy >= E.numrows) ? NULL : &E.row[E.cy];
+
   switch (key) {
     case ARROW_LEFT:
       if (E.cx != 0) {
@@ -300,7 +302,9 @@ void editorMoveCursor(int key) {
       }
       break;
     case ARROW_RIGHT:
-      E.cx++;
+      if (row && E.cx < row->size) {
+        E.cx++;
+      }
       break;
     case ARROW_UP:
       if (E.cy != 0) {
```

由于允许 `E.cy` 等于文件最后一行之后的一行，我们用三元运算符检查光标是否确实落在某一行上。如果是，`row` 变量就指向光标所在的 `erow`，在允许光标右移之前检查 `E.cx` 是否还在该行末尾左侧。

## 让光标吸附到行尾

不过用户仍可能把光标移到行尾之外：把光标移到一长行的末尾，再向下移到更短的下一行，`E.cx` 不变，光标就落在了当前行末尾的右侧。

给 `editorMoveCursor()` 加些代码，当 `E.cx` 超过当前行末尾时修正它。

**步骤 77：`snap-cursor`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -317,6 +317,12 @@ void editorMoveCursor(int key) {
       }
       break;
   }
+
+  row = (E.cy >= E.numrows) ? NULL : &E.row[E.cy];
+  int rowlen = row ? row->size : 0;
+  if (E.cx > rowlen) {
+    E.cx = rowlen;
+  }
 }
 
 void editorProcessKeypress() {
```

必须重新设置 `row`，因为 `E.cy` 可能指向了与之前不同的行。然后如果 `E.cx` 在当前行末尾右侧，就把 `E.cx` 设为该行末尾。另外注意我们把 `NULL` 行视为长度 `0`，在这里正好适用。

## 在行首向左移动

让用户在一行开头按 <kbd>←</kbd> 时，移到上一行的末尾。

**步骤 78：`moving-left`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -299,6 +299,9 @@ void editorMoveCursor(int key) {
     case ARROW_LEFT:
       if (E.cx != 0) {
         E.cx--;
+      } else if (E.cy > 0) {
+        E.cy--;
+        E.cx = E.row[E.cy].size;
       }
       break;
     case ARROW_RIGHT:
```

先确认他们不在第一行，再向上移动一行。

## 在行尾向右移动

类似地，让用户在一行末尾按 <kbd>→</kbd> 时，移到下一行的开头。

**步骤 79：`moving-right`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -307,6 +307,9 @@ void editorMoveCursor(int key) {
     case ARROW_RIGHT:
       if (row && E.cx < row->size) {
         E.cx++;
+      } else if (row && E.cx == row->size) {
+        E.cy++;
+        E.cx = 0;
       }
       break;
     case ARROW_UP:
```

这里要确认他们不在文件末尾，再向下移动一行。

## 渲染制表符

试着用 `./kilo Makefile` 打开 `Makefile`，你会注意到第二行的制表符占了大约 8 列的宽度。制表符的长度取决于所用终端及其设置。我们希望*确切知道*每个制表符的长度，并控制它的渲染方式，因此在 `erow` 结构体中增加第二个字符串 `render`，用来存放这一行实际要画到屏幕上的字符。目前 `render` 只用于制表符，将来也可以用来把不可打印的控制字符渲染成 `^` 加另一个字符，例如把 <kbd>Ctrl-A</kbd> 显示为 `^A`（这是终端里显示控制字符的常见方式）。

你可能还会注意到，`Makefile` 中的制表符由终端显示时，并不会擦掉制表符范围内的屏幕字符。制表符所做的只是把光标推进到下一个制表位，类似回车或换行。这也是我们想把制表符渲染成多个空格的另一个原因：空格会覆盖掉原来在那里的字符。

那么，先往 `erow` 结构体里加上 `render` 和 `rsize`（保存 `render` 内容的长度），并在构造、初始化新 `erow` 的 `editorAppendRow()` 中初始化它们。

**步骤 80：`render`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -36,7 +36,9 @@ enum editorKey {
 
 typedef struct erow {
   int size;
+  int rsize;
   char *chars;
+  char *render;
 } erow;
 
 struct editorConfig {
@@ -174,6 +176,10 @@ void editorAppendRow(char *s, size_t len) {
   E.row[at].chars = malloc(len + 1);
   memcpy(E.row[at].chars, s, len);
   E.row[at].chars[len] = '\0';
+
+  E.row[at].rsize = 0;
+  E.row[at].render = NULL;
+
   E.numrows++;
 }
 
```

接下来做一个 `editorUpdateRow()` 函数，用 `erow` 的 `chars` 字符串填充 `render` 字符串。我们把 `chars` 里的每个字符复制到 `render`，暂时先不考虑制表符怎么渲染。

**步骤 81：`editor-update-row`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -168,6 +168,19 @@ int getWindowSize(int *rows, int *cols) {
 
 /*** row operations ***/
 
+void editorUpdateRow(erow *row) {
+  free(row->render);
+  row->render = malloc(row->size + 1);
+
+  int j;
+  int idx = 0;
+  for (j = 0; j < row->size; j++) {
+    row->render[idx++] = row->chars[j];
+  }
+  row->render[idx] = '\0';
+  row->rsize = idx;
+}
+
 void editorAppendRow(char *s, size_t len) {
   E.row = realloc(E.row, sizeof(erow) * (E.numrows + 1));
 
@@ -179,6 +192,7 @@ void editorAppendRow(char *s, size_t len) {
 
   E.row[at].rsize = 0;
   E.row[at].render = NULL;
+  editorUpdateRow(&E.row[at]);
 
   E.numrows++;
 }
```

`for` 循环结束后，`idx` 就是复制到 `row->render` 中的字符数，把它赋给 `row->rsize`。

现在在 `editorDrawRows()` 显示每个 `erow` 时，把 `chars` 和 `size` 换成 `render` 和 `rsize`。

**步骤 82：`use-render`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -276,10 +276,10 @@ void editorDrawRows(struct abuf *ab) {
         abAppend(ab, "~", 1);
       }
     } else {
-      int len = E.row[filerow].size - E.coloff;
+      int len = E.row[filerow].rsize - E.coloff;
       if (len < 0) len = 0;
       if (len > E.screencols) len = E.screencols;
-      abAppend(ab, &E.row[filerow].chars[E.coloff], len);
+      abAppend(ab, &E.row[filerow].render[E.coloff], len);
     }
 
     abAppend(ab, "\x1b[K", 3);
```

现在文本查看器显示的是 `render` 中的字符。给 `editorUpdateRow()` 加上代码，把制表符渲染成多个空格。

**步骤 83：`tabs`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -169,13 +169,22 @@ int getWindowSize(int *rows, int *cols) {
 /*** row operations ***/
 
 void editorUpdateRow(erow *row) {
-  free(row->render);
-  row->render = malloc(row->size + 1);
-
+  int tabs = 0;
   int j;
+  for (j = 0; j < row->size; j++)
+    if (row->chars[j] == '\t') tabs++;
+
+  free(row->render);
+  row->render = malloc(row->size + tabs*7 + 1);
+
   int idx = 0;
   for (j = 0; j < row->size; j++) {
-    row->render[idx++] = row->chars[j];
+    if (row->chars[j] == '\t') {
+      row->render[idx++] = ' ';
+      while (idx % 8 != 0) row->render[idx++] = ' ';
+    } else {
+      row->render[idx++] = row->chars[j];
+    }
   }
   row->render[idx] = '\0';
   row->rsize = idx;
```

首先要遍历该行的 `chars` 统计制表符个数，才能知道该为 `render` 分配多少内存。每个制表符最多需要 8 个字符，`row->size` 已经为每个制表符算了 1，所以把制表符数量乘以 7 再加到 `row->size` 上，就得到渲染后这一行所需的最大内存。

分配好内存后，修改 `for` 循环，检查当前字符是不是制表符：如果是，先追加一个空格（因为每个制表符至少要推进一列），然后继续追加空格，直到到达制表位，也就是列号能被 8 整除的位置。

此时大概该把制表位宽度定义成常量了。

**步骤 84：`tab-stop`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -17,6 +17,7 @@
 /*** defines ***/
 
 #define KILO_VERSION "0.0.1"
+#define KILO_TAB_STOP 8
 
 #define CTRL_KEY(k) ((k) & 0x1f)
 
@@ -175,13 +176,13 @@ void editorUpdateRow(erow *row) {
     if (row->chars[j] == '\t') tabs++;
 
   free(row->render);
-  row->render = malloc(row->size + tabs*7 + 1);
+  row->render = malloc(row->size + tabs*(KILO_TAB_STOP - 1) + 1);
 
   int idx = 0;
   for (j = 0; j < row->size; j++) {
     if (row->chars[j] == '\t') {
       row->render[idx++] = ' ';
-      while (idx % 8 != 0) row->render[idx++] = ' ';
+      while (idx % KILO_TAB_STOP != 0) row->render[idx++] = ' ';
     } else {
       row->render[idx++] = row->chars[j];
     }
```

这让代码更清晰，也让制表位宽度可配置。

<span id="tabs-and-the-cursor"></span>

## 制表符与光标

目前光标与制表符的配合不太好。把光标定位到屏幕上时，我们仍假设每个字符只占屏幕一列。为解决这个问题，引入一个新的水平坐标变量 `E.rx`。`E.cx` 是 `erow` 的 `chars` 字段索引，而 `E.rx` 是 `render` 字段的索引。如果当前行没有制表符，`E.rx` 与 `E.cx` 相同；如果有制表符，`E.rx` 就比 `E.cx` 多出这些制表符渲染时额外占的空格数。

先在全局状态结构体里加上 `rx`，并初始化为 `0`。

**步骤 85：`rx`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -44,6 +44,7 @@ typedef struct erow {
 
 struct editorConfig {
   int cx, cy;
+  int rx;
   int rowoff;
   int coloff;
   int screenrows;
@@ -402,6 +403,7 @@ void editorProcessKeypress() {
 void initEditor() {
   E.cx = 0;
   E.cy = 0;
+  E.rx = 0;
   E.rowoff = 0;
   E.coloff = 0;
   E.numrows = 0;
```

我们在 `editorScroll()` 开头设置 `E.rx`，暂时先让它等于 `E.cx`。然后把 `editorScroll()` 中所有 `E.cx` 替换为 `E.rx`，因为滚动应当考虑实际渲染到屏幕上的字符以及光标渲染后的位置。

**步骤 86：`rx-scroll`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -252,17 +252,19 @@ void abFree(struct abuf *ab) {
 /*** output ***/
 
 void editorScroll() {
+  E.rx = E.cx;
+
   if (E.cy < E.rowoff) {
     E.rowoff = E.cy;
   }
   if (E.cy >= E.rowoff + E.screenrows) {
     E.rowoff = E.cy - E.screenrows + 1;
   }
-  if (E.cx < E.coloff) {
-    E.coloff = E.cx;
+  if (E.rx < E.coloff) {
+    E.coloff = E.rx;
   }
-  if (E.cx >= E.coloff + E.screencols) {
-    E.coloff = E.cx - E.screencols + 1;
+  if (E.rx >= E.coloff + E.screencols) {
+    E.coloff = E.rx - E.screencols + 1;
   }
 }
 
```

再把 `editorRefreshScreen()` 中设置光标位置处的 `E.cx` 改为 `E.rx`。

**步骤 87：`use-rx`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -314,7 +314,7 @@ void editorRefreshScreen() {
 
   char buf[32];
   snprintf(buf, sizeof(buf), "\x1b[%d;%dH", (E.cy - E.rowoff) + 1,
-                                            (E.cx - E.coloff) + 1);
+                                            (E.rx - E.coloff) + 1);
   abAppend(&ab, buf, strlen(buf));
 
   abAppend(&ab, "\x1b[?25h", 6);
```

剩下要做的是在 `editorScroll()` 里正确计算 `E.rx`。创建一个 `editorRowCxToRx()` 函数，把 `chars` 索引转换为 `render` 索引。需要遍历 `cx` 左侧的所有字符，算出每个制表符占多少空格。

**步骤 88：`cx-to-rx`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -170,6 +170,17 @@ int getWindowSize(int *rows, int *cols) {
 
 /*** row operations ***/
 
+int editorRowCxToRx(erow *row, int cx) {
+  int rx = 0;
+  int j;
+  for (j = 0; j < cx; j++) {
+    if (row->chars[j] == '\t')
+      rx += (KILO_TAB_STOP - 1) - (rx % KILO_TAB_STOP);
+    rx++;
+  }
+  return rx;
+}
+
 void editorUpdateRow(erow *row) {
   int tabs = 0;
   int j;
```

对每个字符，如果是制表符，就用 `rx % KILO_TAB_STOP` 算出距上一个制表位右侧有多少列，再用 `KILO_TAB_STOP - 1` 减去它，得到距下一个制表位左侧还有多少列。把这个数加到 `rx` 上就到了下一个制表位左侧，接着无条件的 `rx++` 把 `rx` 正好推到该制表位上。注意即使当前已经在制表位上，这套算法也照样成立。

最后在 `editorScroll()` 开头调用 `editorRowCxToRx()`，把 `E.rx` 设为正确的值。

**步骤 89：`set-rx`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -263,7 +263,10 @@ void abFree(struct abuf *ab) {
 /*** output ***/
 
 void editorScroll() {
-  E.rx = E.cx;
+  E.rx = 0;
+  if (E.cy < E.numrows) {
+    E.rx = editorRowCxToRx(&E.row[E.cy], E.cx);
+  }
 
   if (E.cy < E.rowoff) {
     E.rowoff = E.cy;
```

现在应该可以确认，光标在包含制表符的行中也能正确移动了。

## 用 <kbd>Page Up</kbd> 和 <kbd>Page Down</kbd> 滚动

既然已经支持滚动，就让 <kbd>Page Up</kbd> 和 <kbd>Page Down</kbd> 每次滚动一整页。

**步骤 90：`page-up-down`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -399,6 +399,13 @@ void editorProcessKeypress() {
     case PAGE_UP:
     case PAGE_DOWN:
       {
+        if (c == PAGE_UP) {
+          E.cy = E.rowoff;
+        } else if (c == PAGE_DOWN) {
+          E.cy = E.rowoff + E.screenrows - 1;
+          if (E.cy > E.numrows) E.cy = E.numrows;
+        }
+
         int times = E.screenrows;
         while (times--)
           editorMoveCursor(c == PAGE_UP ? ARROW_UP : ARROW_DOWN);
```

向上或向下翻一页的做法是：把光标放到屏幕顶部或底部，然后模拟一整屏的 <kbd>↑</kbd> 或 <kbd>↓</kbd> 按键。交给 `editorMoveCursor()` 处理，就能自动完成移动光标所需的全部边界检查和光标修正。

## 用 <kbd>End</kbd> 移到行尾

现在让 <kbd>End</kbd> 键把光标移到当前行的末尾（<kbd>Home</kbd> 键已经能把光标移到行首，因为我们让 `E.cx` 相对文件而非相对屏幕）。

**步骤 91：`end-key`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -393,7 +393,8 @@ void editorProcessKeypress() {
       break;
 
     case END_KEY:
-      E.cx = E.screencols - 1;
+      if (E.cy < E.numrows)
+        E.cx = E.row[E.cy].size;
       break;
 
     case PAGE_UP:
```

<kbd>End</kbd> 键把光标带到当前行末尾。如果没有当前行，那么 `E.cx` 必然是 `0`，也应保持 `0`，所以无需处理。

## 状态栏

在终于开始实现文本编辑之前，最后要加的是状态栏。它会显示文件名、文件总行数、当前所在行等有用信息；之后我们还会加上一个标记，表示文件自上次保存以来是否已修改，并在实现语法高亮时显示文件类型。

首先只在屏幕底部为一行状态栏腾出空间。

**步骤 92：`status-bar-make-room`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -310,9 +310,7 @@ void editorDrawRows(struct abuf *ab) {
     }
 
     abAppend(ab, "\x1b[K", 3);
-    if (y < E.screenrows - 1) {
-      abAppend(ab, "\r\n", 2);
-    }
+    abAppend(ab, "\r\n", 2);
   }
 }
 
@@ -434,6 +432,7 @@ void initEditor() {
   E.row = NULL;
 
   if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
+  E.screenrows -= 1;
 }
 
 int main(int argc, char *argv[]) {
```

我们递减 `E.screenrows`，让 `editorDrawRows()` 不再在屏幕底部绘制文本行；同时让 `editorDrawRows()` 在画完最后一行后打印一个换行，因为状态栏现在是屏幕上最后绘制的一行。

注意这两处改动之后，文本查看器依然工作正常，包括滚动和光标移动，而状态栏所在的那一行不会被其余显示代码碰触。

为了让状态栏醒目，我们用反色显示：白底黑字。转义序列 `<esc>[7m` 切换到反色，`<esc>[m` 切回正常格式。先画一条由反色空格组成的空白白色状态栏。

**步骤 93：`blank-status-bar`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -314,6 +314,16 @@ void editorDrawRows(struct abuf *ab) {
   }
 }
 
+void editorDrawStatusBar(struct abuf *ab) {
+  abAppend(ab, "\x1b[7m", 4);
+  int len = 0;
+  while (len < E.screencols) {
+    abAppend(ab, " ", 1);
+    len++;
+  }
+  abAppend(ab, "\x1b[m", 3);
+}
+
 void editorRefreshScreen() {
   editorScroll();
 
@@ -323,6 +333,7 @@ void editorRefreshScreen() {
   abAppend(&ab, "\x1b[H", 3);
 
   editorDrawRows(&ab);
+  editorDrawStatusBar(&ab);
 
   char buf[32];
   snprintf(buf, sizeof(buf), "\x1b[%d;%dH", (E.cy - E.rowoff) + 1,
```

`m` 命令（[选择图形表现 Select Graphic Rendition](https://vt100.net/docs/vt100-ug/chapter3.html#SGR)）让后续打印的文本带上各种属性，包括粗体（`1`）、下划线（`4`）、闪烁（`5`）和反色（`7`）。例如可以用 `<esc>[1;4;5;7m` 同时指定这些属性。参数 `0` 会清除所有属性，且是默认参数，所以我们用 `<esc>[m` 恢复普通文本格式。

因为想在状态栏显示文件名，我们往全局编辑器状态里加一个 `filename` 字符串，在打开文件时保存一份文件名副本。

**步骤 94：`filename`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -51,6 +51,7 @@ struct editorConfig {
   int screencols;
   int numrows;
   erow *row;
+  char *filename;
   struct termios orig_termios;
 };
 
@@ -222,6 +223,9 @@ void editorAppendRow(char *s, size_t len) {
 /*** file i/o ***/
 
 void editorOpen(char *filename) {
+  free(E.filename);
+  E.filename = strdup(filename);
+
   FILE *fp = fopen(filename, "r");
   if (!fp) die("fopen");
 
@@ -441,6 +445,7 @@ void initEditor() {
   E.coloff = 0;
   E.numrows = 0;
   E.row = NULL;
+  E.filename = NULL;
 
   if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
   E.screenrows -= 1;
```

`strdup()` 来自 `<string.h>`，它会复制给定字符串，分配所需内存，并假设你会负责 `free()` 这块内存。

我们把 `E.filename` 初始化为 `NULL` 指针，如果没有打开文件（即不带参数运行程序），它就保持 `NULL`。

现在可以在状态栏里显示一些信息了：显示最多 20 个字符的文件名，后跟文件行数；如果没有文件名，就显示 `[No Name]`。

**步骤 95：`status-bar-left`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -320,7 +320,11 @@ void editorDrawRows(struct abuf *ab) {
 
 void editorDrawStatusBar(struct abuf *ab) {
   abAppend(ab, "\x1b[7m", 4);
-  int len = 0;
+  char status[80];
+  int len = snprintf(status, sizeof(status), "%.20s - %d lines",
+    E.filename ? E.filename : "[No Name]", E.numrows);
+  if (len > E.screencols) len = E.screencols;
+  abAppend(ab, status, len);
   while (len < E.screencols) {
     abAppend(ab, " ", 1);
     len++;
```

务必把状态字符串截断，以免超出窗口宽度。注意我们仍然使用那段画空格直到屏幕末尾的代码，让整条状态栏都有白色背景。

现在显示当前行号，并把它右对齐到屏幕右边缘。

**步骤 96：`status-bar-right`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -320,14 +320,21 @@ void editorDrawRows(struct abuf *ab) {
 
 void editorDrawStatusBar(struct abuf *ab) {
   abAppend(ab, "\x1b[7m", 4);
-  char status[80];
+  char status[80], rstatus[80];
   int len = snprintf(status, sizeof(status), "%.20s - %d lines",
     E.filename ? E.filename : "[No Name]", E.numrows);
+  int rlen = snprintf(rstatus, sizeof(rstatus), "%d/%d",
+    E.cy + 1, E.numrows);
   if (len > E.screencols) len = E.screencols;
   abAppend(ab, status, len);
   while (len < E.screencols) {
-    abAppend(ab, " ", 1);
-    len++;
+    if (E.screencols - len == rlen) {
+      abAppend(ab, rstatus, rlen);
+      break;
+    } else {
+      abAppend(ab, " ", 1);
+      len++;
+    }
   }
   abAppend(ab, "\x1b[m", 3);
 }
```

当前行保存在 `E.cy` 中，因为 `E.cy` 是 0 起始的，所以要加 `1`。打印完第一段状态字符串后，我们继续打印空格，直到再打印第二段状态字符串就会正好贴住屏幕右边缘的位置，即 `E.screencols - len` 等于第二段状态字符串长度时。此时打印第二段状态字符串并跳出循环，整条状态栏就打印完毕了。

## 状态消息

我们再在状态栏下方加一行，用于向用户显示消息，以及在搜索等场景下提示用户输入。当前消息保存在全局编辑器状态中名为 `statusmsg` 的字符串里，同时还会保存消息的时间戳，以便在显示几秒后将其擦除。

**步骤 97：`status-message`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -12,6 +12,7 @@
 #include <sys/ioctl.h>
 #include <sys/types.h>
 #include <termios.h>
+#include <time.h>
 #include <unistd.h>
 
 /*** defines ***/
@@ -52,6 +53,8 @@ struct editorConfig {
   int numrows;
   erow *row;
   char *filename;
+  char statusmsg[80];
+  time_t statusmsg_time;
   struct termios orig_termios;
 };
 
@@ -457,6 +460,8 @@ void initEditor() {
   E.numrows = 0;
   E.row = NULL;
   E.filename = NULL;
+  E.statusmsg[0] = '\0';
+  E.statusmsg_time = 0;
 
   if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
   E.screenrows -= 1;
```

`time_t` 来自 `<time.h>`。

我们把 `E.statusmsg` 初始化为空字符串，这样默认不显示任何消息；`E.statusmsg_time` 保存设置状态消息时的时间戳。

接下来定义 `editorSetStatusMessage()` 函数，它像 `printf()` 系列函数一样接受格式字符串和可变数量的参数。

**步骤 98：`set-status-message`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -7,6 +7,7 @@
 #include <ctype.h>
 #include <errno.h>
 #include <stdio.h>
+#include <stdarg.h>
 #include <stdlib.h>
 #include <string.h>
 #include <sys/ioctl.h>
@@ -364,6 +365,14 @@ void editorRefreshScreen() {
   abFree(&ab);
 }
 
+void editorSetStatusMessage(const char *fmt, ...) {
+  va_list ap;
+  va_start(ap, fmt);
+  vsnprintf(E.statusmsg, sizeof(E.statusmsg), fmt, ap);
+  va_end(ap);
+  E.statusmsg_time = time(NULL);
+}
+
 /*** input ***/
 
 void editorMoveCursor(int key) {
@@ -474,6 +483,8 @@ int main(int argc, char *argv[]) {
     editorOpen(argv[1]);
   }
 
+  editorSetStatusMessage("HELP: Ctrl-Q = quit");
+
   while (1) {
     editorRefreshScreen();
     editorProcessKeypress();
```

`va_list`、`va_start()` 和 `va_end()` 来自 `<stdarg.h>`，`vsnprintf()` 来自 `<stdio.h>`，`time()` 来自 `<time.h>`。

在 `main()` 中，我们把初始状态消息设为帮助信息，列出文本编辑器当前使用的按键绑定（目前只有 <kbd>Ctrl-Q</kbd> 退出）。

`vsnprintf()` 帮我们实现自己的 `printf()` 风格函数。我们把结果字符串存进 `E.statusmsg`，并把 `E.statusmsg_time` 设为当前时间，给 `time()` 传 `NULL` 即可获得（它返回自[1970 年 1 月 1 日午夜](https://en.wikipedia.org/wiki/Unix_time)以来经过的秒数，为整数）。

`...` 参数让 `editorSetStatusMessage()` 成为一个[可变参数函数（variadic function）](https://en.wikipedia.org/wiki/Variadic_function)，可以接受任意数量的参数。C 语言处理这些参数的方式，是让你对 `va_list` 类型的值调用 `va_start()` 和 `va_end()`。`...` 之前的最后一个参数（这里是 `fmt`）必须传给 `va_start()`，这样才能知道后续参数的地址；在 `va_start()` 和 `va_end()` 之间，可以调用 `va_arg()` 并传入下一个参数的类型（通常从格式字符串得知），它就会返回该参数的值。这里我们把 `fmt` 和 `ap` 传给 `vsnprintf()`，由它负责读取格式字符串并调用 `va_arg()` 取得各个参数。

既然有了要显示的状态消息，就在状态栏下方再腾出一行来显示它。

**步骤 99：`message-bar-make-room`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -341,6 +341,7 @@ void editorDrawStatusBar(struct abuf *ab) {
     }
   }
   abAppend(ab, "\x1b[m", 3);
+  abAppend(ab, "\r\n", 2);
 }
 
 void editorRefreshScreen() {
@@ -473,7 +474,7 @@ void initEditor() {
   E.statusmsg_time = 0;
 
   if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
-  E.screenrows -= 1;
+  E.screenrows -= 2;
 }
 
 int main(int argc, char *argv[]) {
```

再次递减 `E.screenrows`，并在第一条状态栏后打印一个换行，于是又留出了空白的最后一行。

在新函数 `editorDrawMessageBar()` 中绘制消息栏。

**步骤 100：`draw-message-bar`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -344,6 +344,14 @@ void editorDrawStatusBar(struct abuf *ab) {
   abAppend(ab, "\r\n", 2);
 }
 
+void editorDrawMessageBar(struct abuf *ab) {
+  abAppend(ab, "\x1b[K", 3);
+  int msglen = strlen(E.statusmsg);
+  if (msglen > E.screencols) msglen = E.screencols;
+  if (msglen && time(NULL) - E.statusmsg_time < 5)
+    abAppend(ab, E.statusmsg, msglen);
+}
+
 void editorRefreshScreen() {
   editorScroll();
 
@@ -354,6 +362,7 @@ void editorRefreshScreen() {
 
   editorDrawRows(&ab);
   editorDrawStatusBar(&ab);
+  editorDrawMessageBar(&ab);
 
   char buf[32];
   snprintf(buf, sizeof(buf), "\x1b[%d;%dH", (E.cy - E.rowoff) + 1,
```

先用 `<esc>[K` 转义序列清除消息栏，然后确认消息能放进屏幕宽度，再显示消息——但仅在消息发出不到 5 秒时显示。

现在启动程序，应该能在底部看到帮助消息；5 秒后*按任意键*它就会消失。记住，我们只在每次按键后刷新屏幕。

在[下一章](/posts/kilo-tutorial-part-05/)中，我们要把文本查看器变成真正的文本编辑器，让用户可以插入、删除字符并把修改保存到磁盘。

[← 上一篇](/posts/kilo-tutorial-part-03/) | [目录](/posts/kilo-tutorial/) | [下一篇 →](/posts/kilo-tutorial-part-05/)
