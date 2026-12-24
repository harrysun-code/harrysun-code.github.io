---
title: 构建你自己的文本编辑器：第 5 章 - 文本编辑器
date: 2026-12-24
categories: [build-your-own-x]
tags: [构建你自己的文本编辑器]
toc: true
description: 《构建你自己的文本编辑器》系列第 5/8 章：文本编辑器。用 C 语言分 184 步从零构建文本编辑器，译自 antirez 的 kilo。
---
> 本文是《构建你自己的文本编辑器》系列第 5/8 章，译自 [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) [返回目录](/posts/kilo-tutorial/)

# 文本编辑器

## 插入普通字符

先写一个函数，在 `erow` 的指定位置插入单个字符。

**步骤 101：`row-insert-char`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -224,6 +224,15 @@ void editorAppendRow(char *s, size_t len) {
   E.numrows++;
 }
 
+void editorRowInsertChar(erow *row, int at, int c) {
+  if (at < 0 || at > row->size) at = row->size;
+  row->chars = realloc(row->chars, row->size + 2);
+  memmove(&row->chars[at + 1], &row->chars[at], row->size - at + 1);
+  row->size++;
+  row->chars[at] = c;
+  editorUpdateRow(row);
+}
+
 /*** file i/o ***/
 
 void editorOpen(char *filename) {
```

`memmove()` 来自 `<string.h>`，它与 `memcpy()` 类似，但当源数组与目标数组重叠时可以安全使用。

首先校验 `at`，即要插入字符的索引。注意 `at` 允许比字符串末尾多出 1，此时字符应插入到字符串末尾。

然后为 `erow` 的 `chars` 多分配 1 个字节（加 `2` 是因为还要为空字节留出空间），并用 `memmove()` 给新字符腾出位置。接着递增 `chars` 数组的 `size`，真正把字符赋到数组中的对应位置。最后调用 `editorUpdateRow()`，用新的行内容更新 `render` 和 `rsize` 字段。

现在新建一个名为 `/*** editor operations ***/` 的分段。这个分段用来存放我们从 `editorProcessKeypress()` 中调用的函数，负责把按键映射到各种文本编辑操作。往这个分段加一个 `editorInsertChar()` 函数，它接受一个字符，并用 `editorRowInsertChar()` 把该字符插入光标所在位置。

**步骤 102：`editor-insert-char`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -233,6 +233,16 @@ void editorRowInsertChar(erow *row, int at, int c) {
   editorUpdateRow(row);
 }
 
+/*** editor operations ***/
+
+void editorInsertChar(int c) {
+  if (E.cy == E.numrows) {
+    editorAppendRow("", 0);
+  }
+  editorRowInsertChar(&E.row[E.cy], E.cx, c);
+  E.cx++;
+}
+
 /*** file i/o ***/
 
 void editorOpen(char *filename) {
```

如果 `E.cy == E.numrows`，说明光标在文件末尾之后的波浪号行上，因此插入字符前要先给文件追加一个新行。插入字符后把光标向前移一格，这样用户接着输入的下一个字符才会排在刚插入的字符后面。

注意 `editorInsertChar()` 不必关心修改 `erow` 的细节，`editorRowInsertChar()` 也不必关心光标在哪里。这就是 `/*** editor operations ***/` 分段中的函数与 `/*** row operations ***/` 分段中的函数的区别。

在 `editorProcessKeypress()` 的 `switch` 语句的 `default:` 分支中调用 `editorInsertChar()`。这样任何没有映射到其他编辑器功能的按键，都会直接插入正在编辑的文本。

**步骤 103：`key-insert-char`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -484,6 +484,10 @@ void editorProcessKeypress() {
     case ARROW_RIGHT:
       editorMoveCursor(c);
       break;
+
+    default:
+      editorInsertChar(c);
+      break;
   }
 }
 
```

至此，我们正式把文本查看器升级成了文本编辑器。

## 防止插入特殊字符

目前如果按 <kbd>Backspace</kbd> 或 <kbd>Enter</kbd> 之类的键，这些字符会被直接插进文本里，这当然不是我们想要的。在 `editorProcessKeypress()` 中处理一批这样的特殊键，让它们不会落到调用 `editorInsertChar()` 的 `default` 分支。

**步骤 104：`block-special-chars`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -24,6 +24,7 @@
 #define CTRL_KEY(k) ((k) & 0x1f)
 
 enum editorKey {
+  BACKSPACE = 127,
   ARROW_LEFT = 1000,
   ARROW_RIGHT,
   ARROW_UP,
@@ -447,6 +448,10 @@ void editorProcessKeypress() {
   int c = editorReadKey();
 
   switch (c) {
+    case '\r':
+      /* TODO */
+      break;
+
     case CTRL_KEY('q'):
       write(STDOUT_FILENO, "\x1b[2J", 4);
       write(STDOUT_FILENO, "\x1b[H", 3);
@@ -462,6 +467,12 @@ void editorProcessKeypress() {
         E.cx = E.row[E.cy].size;
       break;
 
+    case BACKSPACE:
+    case CTRL_KEY('h'):
+    case DEL_KEY:
+      /* TODO */
+      break;
+
     case PAGE_UP:
     case PAGE_DOWN:
       {
@@ -485,6 +496,10 @@ void editorProcessKeypress() {
       editorMoveCursor(c);
       break;
 
+    case CTRL_KEY('l'):
+    case '\x1b':
+      break;
+
     default:
       editorInsertChar(c);
       break;
```

<kbd>Backspace</kbd> 在 C 里没有易读的反斜杠转义表示（不像 `\n`、`\r` 等），所以我们把它加入 `editorKey` 枚举，并赋值为它的 ASCII 值 `127`。

在 `editorProcessKeypress()` 中，我们加入 `switch` 的第一个新键是 `'\r'`，也就是 <kbd>Enter</kbd> 键。暂时先忽略它，但显然之后要让它干活，所以标上 `TODO` 注释。

我们用类似方式处理 <kbd>Backspace</kbd> 和 <kbd>Delete</kbd>，同样标上 `TODO`。还处理 <kbd>Ctrl-H</kbd> 组合键，它发送控制码 `8`，这原本是早年 <kbd>Backspace</kbd> 键发送的字符。查一下 [ASCII 表](https://www.asciitable.com/) 可以看到，ASCII 码 `8` 叫 `BS`（backspace），ASCII 码 `127` 叫 `DEL`（delete）。但不知为何，在现代计算机上 <kbd>Backspace</kbd> 键映射到了 `127`，而 <kbd>Delete</kbd> 键映射到转义序列 `<esc>[3~`，正如[第 3 章末尾](/posts/kilo-tutorial-part-03/#the-delete-key)所见。

最后，对 <kbd>Ctrl-L</kbd> 和 <kbd>Escape</kbd> 不做任何处理。<kbd>Ctrl-L</kbd> 传统上用于在终端程序里刷新屏幕，而我们的编辑器在*任意*按键后都会刷新，所以无需额外实现。忽略 <kbd>Escape</kbd> 是因为还有许多转义序列我们没有处理（例如 <kbd>F1</kbd>–<kbd>F12</kbd> 键），而且按我们写 `editorReadKey()` 的方式，按这些键等同于按 <kbd>Escape</kbd>。我们不希望用户一不小心把转义字符 `27` 插进文本里，所以把这些按键忽略掉。

## 保存到磁盘

文本终于可编辑了，接下来实现保存到磁盘。先写一个函数，把 `erow` 结构体数组转换成一个可直接写入文件的字符串。

**步骤 105：`rows-to-string`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -246,6 +246,25 @@ void editorInsertChar(int c) {
 
 /*** file i/o ***/
 
+char *editorRowsToString(int *buflen) {
+  int totlen = 0;
+  int j;
+  for (j = 0; j < E.numrows; j++)
+    totlen += E.row[j].size + 1;
+  *buflen = totlen;
+
+  char *buf = malloc(totlen);
+  char *p = buf;
+  for (j = 0; j < E.numrows; j++) {
+    memcpy(p, E.row[j].chars, E.row[j].size);
+    p += E.row[j].size;
+    *p = '\n';
+    p++;
+  }
+
+  return buf;
+}
+
 void editorOpen(char *filename) {
   free(E.filename);
   E.filename = strdup(filename);
```

先把每一行文本的长度加起来，每行再加 `1` 作为行尾换行符，把总长度存进 `buflen`，告诉调用方这个字符串有多长。

然后分配所需内存，遍历各行，用 `memcpy()` 把每行内容复制到缓冲区末尾，并在每行后追加一个换行符。

返回 `buf`，由调用方负责 `free()` 这块内存。

现在实现 `editorSave()` 函数，把 `editorRowsToString()` 返回的字符串真正写到磁盘上。

**步骤 106：`save`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -6,6 +6,7 @@
 
 #include <ctype.h>
 #include <errno.h>
+#include <fcntl.h>
 #include <stdio.h>
 #include <stdarg.h>
 #include <stdlib.h>
@@ -285,6 +286,19 @@ void editorOpen(char *filename) {
   fclose(fp);
 }
 
+void editorSave() {
+  if (E.filename == NULL) return;
+
+  int len;
+  char *buf = editorRowsToString(&len);
+
+  int fd = open(E.filename, O_RDWR | O_CREAT, 0644);
+  ftruncate(fd, len);
+  write(fd, buf, len);
+  close(fd);
+  free(buf);
+}
+
 /*** append buffer ***/
 
 struct abuf {
```

`open()`、`O_RDWR` 和 `O_CREAT` 来自 `<fcntl.h>`，`ftruncate()` 和 `close()` 来自 `<unistd.h>`。

如果是新文件，`E.filename` 为 `NULL`，我们不知道该存到哪里，所以暂时直接 `return` 什么都不做。之后会想办法提示用户输入文件名。

否则调用 `editorRowsToString()`，把字符串 `write()` 到 `E.filename` 所指的路径。我们告诉 `open()`：如果文件不存在就创建（`O_CREAT`），并以读写方式打开（`O_RDWR`）。因为用了 `O_CREAT` 标志，必须额外传一个参数指定新文件的权限模式。`0644` 是文本文件通常需要的标准权限：文件所有者可读写，其他人只能读。

`ftruncate()` 把文件大小设置为指定长度。如果文件比它大，就会截掉末尾多余的数据；如果更短，就会在末尾补 `0` 字节到该长度。

覆盖文件的常规做法是给 `open()` 传 `O_TRUNC` 标志，先把文件彻底截断为空，再写入新数据。我们改为自己把文件截断到与即将写入的数据相同的长度，这样整个覆盖操作会稍微安全一点：万一 `ftruncate()` 成功而 `write()` 失败，文件里仍保留着原来的大部分数据；但如果被 `open()` 彻底截断后 `write()` 失败，所有数据就全丢了。

更高级的编辑器会先写到一个新的临时文件，再把该文件重命名为用户真正要覆盖的文件，并在整个过程中仔细检错。

总之，现在要做的就是把某个键映射到 `editorSave()`，我们用 <kbd>Ctrl-S</kbd>。

**步骤 107：`ctrl-s`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -491,6 +491,10 @@ void editorProcessKeypress() {
       exit(0);
       break;
 
+    case CTRL_KEY('s'):
+      editorSave();
+      break;
+
     case HOME_KEY:
       E.cx = 0;
       break;
```

现在应该能在编辑器里打开文件、插入一些字符、按 <kbd>Ctrl-S</kbd>，再重新打开文件确认修改已保存。

给 `editorSave()` 加上错误处理。

**步骤 108：`save-errors`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -293,9 +293,17 @@ void editorSave() {
   char *buf = editorRowsToString(&len);
 
   int fd = open(E.filename, O_RDWR | O_CREAT, 0644);
-  ftruncate(fd, len);
-  write(fd, buf, len);
-  close(fd);
+  if (fd != -1) {
+    if (ftruncate(fd, len) != -1) {
+      if (write(fd, buf, len) == len) {
+        close(fd);
+        free(buf);
+        return;
+      }
+    }
+    close(fd);
+  }
+
   free(buf);
 }
 
```

`open()` 和 `ftruncate()` 出错时都返回 `-1`。我们期望 `write()` 返回告诉它要写的字节数。无论是否出错，都确保关闭文件并释放 `buf` 指向的内存。

再用 `editorSetStatusMessage()` 通知用户保存是否成功。顺便把 <kbd>Ctrl-S</kbd> 快捷键加进 `main()` 中设置的帮助信息里。

**步骤 109：`save-status-message`**（无法编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -298,6 +298,7 @@ void editorSave() {
       if (write(fd, buf, len) == len) {
         close(fd);
         free(buf);
+        editorSetStatusMessage("%d bytes written to disk", len);
         return;
       }
     }
@@ -305,6 +306,7 @@ void editorSave() {
   }
 
   free(buf);
+  editorSetStatusMessage("Can't save! I/O error: %s", strerror(errno));
 }
 
 /*** append buffer ***/
@@ -576,7 +578,7 @@ int main(int argc, char *argv[]) {
     editorOpen(argv[1]);
   }
 
-  editorSetStatusMessage("HELP: Ctrl-Q = quit");
+  editorSetStatusMessage("HELP: Ctrl-S = save | Ctrl-Q = quit");
 
   while (1) {
     editorRefreshScreen();
```

`strerror()` 来自 `<string.h>`。

`strerror()` 类似 `perror()`（我们在 `die()` 中使用），但它把 `errno` 值作为参数，返回该错误码对应的可读字符串，这样我们就能把错误放进显示给用户的状态消息里。

上面的代码其实无法编译，因为我们试图在 `editorSetStatusMessage()` 定义之前调用它。在 C 里不能这么干，因为 C 被设计成可用[单遍编译（single pass）](https://en.wikipedia.org/wiki/One-pass_compiler)的语言，也就是说，编译程序的每一部分时都应该不需要知道后面会出现什么。

在 C 中调用函数时，编译器需要知道该函数的参数和返回值。我们可以在文件顶部附近为 `editorSetStatusMessage()` 声明一个函数原型，把这些告诉编译器，这样就能在定义之前调用它。我们新建一个 `/*** prototypes ***/` 分段，把声明放在下面。

**步骤 110：`prototypes`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -63,6 +63,10 @@ struct editorConfig {
 
 struct editorConfig E;
 
+/*** prototypes ***/
+
+void editorSetStatusMessage(const char *fmt, ...);
+
 /*** terminal ***/
 
 void die(const char *s) {
```

## 脏标记

我们希望记录编辑器中加载的文本是否与磁盘上的文件不同，这样用户试图退出时，就能提醒他们可能丢失未保存的修改。

如果文本缓冲区自打开或保存文件以来被修改过，就称它是「脏的（dirty）」。往全局编辑器状态添加一个 `dirty` 变量，初始化为 `0`。

**步骤 111：`dirty`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -55,6 +55,7 @@ struct editorConfig {
   int screencols;
   int numrows;
   erow *row;
+  int dirty;
   char *filename;
   char statusmsg[80];
   time_t statusmsg_time;
@@ -567,6 +568,7 @@ void initEditor() {
   E.coloff = 0;
   E.numrows = 0;
   E.row = NULL;
+  E.dirty = 0;
   E.filename = NULL;
   E.statusmsg[0] = '\0';
   E.statusmsg_time = 0;
```

在状态栏中显示 `E.dirty` 的状态：如果文件被修改过，就在文件名后显示 `(modified)`。

**步骤 112：`show-dirty`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -393,8 +393,9 @@ void editorDrawRows(struct abuf *ab) {
 void editorDrawStatusBar(struct abuf *ab) {
   abAppend(ab, "\x1b[7m", 4);
   char status[80], rstatus[80];
-  int len = snprintf(status, sizeof(status), "%.20s - %d lines",
-    E.filename ? E.filename : "[No Name]", E.numrows);
+  int len = snprintf(status, sizeof(status), "%.20s - %d lines %s",
+    E.filename ? E.filename : "[No Name]", E.numrows,
+    E.dirty ? "(modified)" : "");
   int rlen = snprintf(rstatus, sizeof(rstatus), "%d/%d",
     E.cy + 1, E.numrows);
   if (len > E.screencols) len = E.screencols;
```

接下来在每个会改动文本的行操作中递增 `E.dirty`。

**步骤 113：`increment-dirty`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -229,6 +229,7 @@ void editorAppendRow(char *s, size_t len) {
   editorUpdateRow(&E.row[at]);
 
   E.numrows++;
+  E.dirty++;
 }
 
 void editorRowInsertChar(erow *row, int at, int c) {
@@ -238,6 +239,7 @@ void editorRowInsertChar(erow *row, int at, int c) {
   row->size++;
   row->chars[at] = c;
   editorUpdateRow(row);
+  E.dirty++;
 }
 
 /*** editor operations ***/
```

我们本可以用 `E.dirty = 1` 代替 `E.dirty++`，但递增能让我们对文件「有多脏」有个概念，说不定以后有用。（本教程里我们只把 `E.dirty` 当布尔值用，所以其实无所谓。）

此时如果你打开一个文件，还没做任何修改就会看到 `(modified)`。这是因为 `editorOpen()` 调用了 `editorAppendRow()`，而它会递增 `E.dirty`。为修正这一点，在 `editorOpen()` 末尾以及 `editorSave()` 中把 `E.dirty` 重置为 `0`。

**步骤 114：`reset-dirty`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -291,6 +291,7 @@ void editorOpen(char *filename) {
   }
   free(line);
   fclose(fp);
+  E.dirty = 0;
 }
 
 void editorSave() {
@@ -305,6 +306,7 @@ void editorSave() {
       if (write(fd, buf, len) == len) {
         close(fd);
         free(buf);
+        E.dirty = 0;
         editorSetStatusMessage("%d bytes written to disk", len);
         return;
       }
```

现在插入第一个字符时应该会看到状态栏出现 `(modified)`，而保存到磁盘后它又会消失。

## 退出确认

现在可以在用户试图退出时提醒他们有未保存的修改了。如果 `E.dirty` 为真，就在状态栏显示警告，并要求用户再按三次 <kbd>Ctrl-Q</kbd> 才能不保存退出。

**步骤 115：`quit-confirmation`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -21,6 +21,7 @@
 
 #define KILO_VERSION "0.0.1"
 #define KILO_TAB_STOP 8
+#define KILO_QUIT_TIMES 3
 
 #define CTRL_KEY(k) ((k) & 0x1f)
 
@@ -498,6 +499,8 @@ void editorMoveCursor(int key) {
 }
 
 void editorProcessKeypress() {
+  static int quit_times = KILO_QUIT_TIMES;
+
   int c = editorReadKey();
 
   switch (c) {
@@ -506,6 +509,12 @@ void editorProcessKeypress() {
       break;
 
     case CTRL_KEY('q'):
+      if (E.dirty && quit_times > 0) {
+        editorSetStatusMessage("WARNING!!! File has unsaved changes. "
+          "Press Ctrl-Q %d more times to quit.", quit_times);
+        quit_times--;
+        return;
+      }
       write(STDOUT_FILENO, "\x1b[2J", 4);
       write(STDOUT_FILENO, "\x1b[H", 3);
       exit(0);
@@ -561,6 +570,8 @@ void editorProcessKeypress() {
       editorInsertChar(c);
       break;
   }
+
+  quit_times = KILO_QUIT_TIMES;
 }
 
 /*** init ***/
```

我们在 `editorProcessKeypress()` 中使用一个静态变量，记录用户还需按几次 <kbd>Ctrl-Q</kbd> 才能退出。每次在有未保存修改时按 <kbd>Ctrl-Q</kbd>，就设置状态消息并递减 `quit_times`；当 `quit_times` 减到 `0` 时，才允许程序退出。只要按了 <kbd>Ctrl-Q</kbd> 以外的任何键，`quit_times` 就会在 `editorProcessKeypress()` 函数末尾重置回 `3`。

## 简单的退格

接下来实现退格。先创建 `editorRowDelChar()` 函数，用于删除 `erow` 中的一个字符。

**步骤 116：`row-del-char`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -243,6 +243,14 @@ void editorRowInsertChar(erow *row, int at, int c) {
   E.dirty++;
 }
 
+void editorRowDelChar(erow *row, int at) {
+  if (at < 0 || at >= row->size) return;
+  memmove(&row->chars[at], &row->chars[at + 1], row->size - at);
+  row->size--;
+  editorUpdateRow(row);
+  E.dirty++;
+}
+
 /*** editor operations ***/
 
 void editorInsertChar(int c) {
```

可以看到它和 `editorRowInsertChar()` 非常相似，只是不需要做内存管理。我们用 `memmove()` 让后面的字符覆盖掉被删的字符（注意末尾的空字节也一并移动了），然后递减行的 `size`、调用 `editorUpdateRow()`、递增 `E.dirty`。

现在实现 `editorDelChar()`，它用 `editorRowDelChar()` 删除光标左侧的字符。

**步骤 117：`editor-del-char`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -261,6 +261,16 @@ void editorInsertChar(int c) {
   E.cx++;
 }
 
+void editorDelChar() {
+  if (E.cy == E.numrows) return;
+
+  erow *row = &E.row[E.cy];
+  if (E.cx > 0) {
+    editorRowDelChar(row, E.cx - 1);
+    E.cx--;
+  }
+}
+
 /*** file i/o ***/
 
 char *editorRowsToString(int *buflen) {
```

如果光标在文件末尾之后，就没有什么可删，直接 `return`。否则取得光标所在的 `erow`，如果光标左侧有字符，就删掉它并把光标左移一格。

把 <kbd>Backspace</kbd>、<kbd>Ctrl-H</kbd> 和 <kbd>Delete</kbd> 键映射到 `editorDelChar()`。

**步骤 118：`key-del-char`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -554,7 +554,8 @@ void editorProcessKeypress() {
     case BACKSPACE:
     case CTRL_KEY('h'):
     case DEL_KEY:
-      /* TODO */
+      if (c == DEL_KEY) editorMoveCursor(ARROW_RIGHT);
+      editorDelChar();
       break;
 
     case PAGE_UP:
```

碰巧的是，在我们的编辑器里，先按 <kbd>→</kbd> 再按 <kbd>Backspace</kbd>，效果正是你在文本编辑器里按 <kbd>Delete</kbd> 所期望的：删除光标右侧的字符。所以上面就用这种方式实现 <kbd>Delete</kbd> 键。

## 在行首退格

目前光标位于行首时，`editorDelChar()` 什么都不做。用户在行首按退格时，我们希望把这一行的内容追加到上一行末尾，再删除当前行，实际效果相当于退格删掉两行之间隐含的 `\n`，把它们合并成一行。

所以需要两个新的行操作：一个向行追加字符串，一个删除行。先实现 `editorDelRow()`，它还需要一个 `editorFreeRow()` 函数来释放被删 `erow` 所占的内存。

**步骤 119：`del-row`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -233,6 +233,19 @@ void editorAppendRow(char *s, size_t len) {
   E.dirty++;
 }
 
+void editorFreeRow(erow *row) {
+  free(row->render);
+  free(row->chars);
+}
+
+void editorDelRow(int at) {
+  if (at < 0 || at >= E.numrows) return;
+  editorFreeRow(&E.row[at]);
+  memmove(&E.row[at], &E.row[at + 1], sizeof(erow) * (E.numrows - at - 1));
+  E.numrows--;
+  E.dirty++;
+}
+
 void editorRowInsertChar(erow *row, int at, int c) {
   if (at < 0 || at > row->size) at = row->size;
   row->chars = realloc(row->chars, row->size + 2);
```

`editorDelRow()` 看起来很像 `editorRowDelChar()`，因为两者都是按索引从元素数组中删除单个元素。

先校验 `at` 索引，然后用 `editorFreeRow()` 释放该行占用的内存，再用 `memmove()` 让后面的行覆盖掉被删的行结构体，并递减 `numrows`，最后递增 `E.dirty`。

现在实现 `editorRowAppendString()`，把字符串追加到某一行末尾。

**步骤 120：`row-append-string`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -256,6 +256,15 @@ void editorRowInsertChar(erow *row, int at, int c) {
   E.dirty++;
 }
 
+void editorRowAppendString(erow *row, char *s, size_t len) {
+  row->chars = realloc(row->chars, row->size + len + 1);
+  memcpy(&row->chars[row->size], s, len);
+  row->size += len;
+  row->chars[row->size] = '\0';
+  editorUpdateRow(row);
+  E.dirty++;
+}
+
 void editorRowDelChar(erow *row, int at) {
   if (at < 0 || at >= row->size) return;
   memmove(&row->chars[at], &row->chars[at + 1], row->size - at);
```

该行新的大小是 `row->size + len + 1`（包含空字节），所以先为 `row->chars` 分配这么多内存，然后把给定字符串 `memcpy()` 到 `row->chars` 现有内容的末尾。更新 `row->size`，照例调用 `editorUpdateRow()`，并照例递增 `E.dirty`。

现在可以让 `editorDelChar()` 处理光标位于行首的情况了。

**步骤 121：`del-char-row`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -285,11 +285,17 @@ void editorInsertChar(int c) {
 
 void editorDelChar() {
   if (E.cy == E.numrows) return;
+  if (E.cx == 0 && E.cy == 0) return;
 
   erow *row = &E.row[E.cy];
   if (E.cx > 0) {
     editorRowDelChar(row, E.cx - 1);
     E.cx--;
+  } else {
+    E.cx = E.row[E.cy - 1].size;
+    editorRowAppendString(&E.row[E.cy - 1], row->chars, row->size);
+    editorDelRow(E.cy);
+    E.cy--;
   }
 }
 
```

如果光标在_第一行_的行首，就无事可做，直接 `return`。否则若发现 `E.cx == 0`，就按计划调用 `editorRowAppendString()`，再调用 `editorDelRow()`。`row` 指向即将被删的那一行，所以把 `row->chars` 追加到上一行，然后删除 `E.cy` 所在的这一行。在追加之前，先把 `E.cx` 设为上一行原有内容的末尾，这样光标最终就会停在两行合并的位置。

注意在行尾按 <kbd>Delete</kbd> 键的效果也符合用户预期：把当前行与下一行合并。因为在行尾把光标右移会移到下一行行首，所以让 <kbd>Delete</kbd> 充当「<kbd>→</kbd> + <kbd>Backspace</kbd>」依然成立。

## <kbd>Enter</kbd> 键

最后一个要实现的编辑器操作是 <kbd>Enter</kbd> 键，它让用户插入新行，或把一行拆成两行。首先要把 `editorAppendRow(...)` 函数重命名为 `editorInsertRow(int at, ...)`，现在它能按新参数 `at` 指定的索引插入一行。

**步骤 122：`append-to-insert`**（无法编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -216,10 +216,12 @@ void editorUpdateRow(erow *row) {
   row->rsize = idx;
 }
 
-void editorAppendRow(char *s, size_t len) {
-  E.row = realloc(E.row, sizeof(erow) * (E.numrows + 1));
+void editorInsertRow(int at, char *s, size_t len) {
+  if (at < 0 || at > E.numrows) return;
+
+  E.row = realloc(E.row, sizeof(erow) * (E.numrows + 1));
+  memmove(&E.row[at + 1], &E.row[at], sizeof(erow) * (E.numrows - at));
 
-  int at = E.numrows;
   E.row[at].size = len;
   E.row[at].chars = malloc(len + 1);
   memcpy(E.row[at].chars, s, len);
```

和 `editorRowInsertChar()` 很像：先校验 `at`，再为多出的一个 `erow` 分配内存，用 `memmove()` 在指定索引处为新行腾出空间。

同时删掉旧的 `int at = ...` 那一行，因为 `at` 现在作为参数传入。

接下来把所有 `editorAppendRow(...)` 调用替换成 `editorInsertRow(E.numrows, ...)`。

**步骤 123：`use-insert-row`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -279,7 +279,7 @@ void editorRowDelChar(erow *row, int at) {
 
 void editorInsertChar(int c) {
   if (E.cy == E.numrows) {
-    editorAppendRow("", 0);
+    editorInsertRow(E.numrows, "", 0);
   }
   editorRowInsertChar(&E.row[E.cy], E.cx, c);
   E.cx++;
@@ -336,7 +336,7 @@ void editorOpen(char *filename) {
     while (linelen > 0 && (line[linelen - 1] == '\n' ||
                            line[linelen - 1] == '\r'))
       linelen--;
-    editorAppendRow(line, linelen);
+    editorInsertRow(E.numrows, line, linelen);
   }
   free(line);
   fclose(fp);
```

有了 `editorInsertRow()`，就可以实现处理 <kbd>Enter</kbd> 按键的 `editorInsertNewline()` 了。

**步骤 124：`insert-newline`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -285,6 +285,21 @@ void editorInsertChar(int c) {
   E.cx++;
 }
 
+void editorInsertNewline() {
+  if (E.cx == 0) {
+    editorInsertRow(E.cy, "", 0);
+  } else {
+    erow *row = &E.row[E.cy];
+    editorInsertRow(E.cy + 1, &row->chars[E.cx], row->size - E.cx);
+    row = &E.row[E.cy];
+    row->size = E.cx;
+    row->chars[row->size] = '\0';
+    editorUpdateRow(row);
+  }
+  E.cy++;
+  E.cx = 0;
+}
+
 void editorDelChar() {
   if (E.cy == E.numrows) return;
   if (E.cx == 0 && E.cy == 0) return;
```

如果位于行首，只需在当前行之前插入一个新的空行。

否则要把当前行拆成两行：先调用 `editorInsertRow()`，把当前行光标右侧的字符传给它，这样就在当前行之后创建了一行内容正确的新行。然后重新给 `row` 指针赋值，因为 `editorInsertRow()` 调用了 `realloc()`，它可能搬动内存，使旧指针失效（哎呀）。接着把当前行的内容截断，把它的 `size` 设为光标位置，并对截断后的行调用 `editorUpdateRow()`（`editorInsertRow()` 已为新行调用过 `editorUpdateRow()`）。

两种情况都会递增 `E.cy`，并把 `E.cx` 设为 `0`，把光标移到该行行首。

最后把 <kbd>Enter</kbd> 键真正映射到 `editorInsertNewline()` 操作。

**步骤 125：`enter-key`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -568,7 +568,7 @@ void editorProcessKeypress() {
 
   switch (c) {
     case '\r':
-      /* TODO */
+      editorInsertNewline();
       break;
 
     case CTRL_KEY('q'):
```

我们要实现的文本编辑操作就全部完成了。如果你愿意，也够勇敢的话，现在就可以开始用这个编辑器来修改本教程剩余部分的自身代码。如果这么做，建议定期用 `git` 之类备份工作成果，以防编辑器本身有 bug。

## 另存为……

目前用户不带参数运行 `./kilo` 时，会得到一个空白文件可供编辑，却没办法保存。我们需要在保存新文件时提示用户输入文件名。做一个 `editorPrompt()` 函数，在状态栏显示提示语，并让用户在提示语后输入一行文本。

**步骤 126：`prompt`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -68,6 +68,7 @@ struct editorConfig E;
 /*** prototypes ***/
 
 void editorSetStatusMessage(const char *fmt, ...);
+void editorRefreshScreen();
 
 /*** terminal ***/
 
@@ -522,6 +523,34 @@ void editorSetStatusMessage(const char *fmt, ...) {
 
 /*** input ***/
 
+char *editorPrompt(char *prompt) {
+  size_t bufsize = 128;
+  char *buf = malloc(bufsize);
+
+  size_t buflen = 0;
+  buf[0] = '\0';
+
+  while (1) {
+    editorSetStatusMessage(prompt, buf);
+    editorRefreshScreen();
+
+    int c = editorReadKey();
+    if (c == '\r') {
+      if (buflen != 0) {
+        editorSetStatusMessage("");
+        return buf;
+      }
+    } else if (!iscntrl(c) && c < 128) {
+      if (buflen == bufsize - 1) {
+        bufsize *= 2;
+        buf = realloc(buf, bufsize);
+      }
+      buf[buflen++] = c;
+      buf[buflen] = '\0';
+    }
+  }
+}
+
 void editorMoveCursor(int key) {
   erow *row = (E.cy >= E.numrows) ? NULL : &E.row[E.cy];
 
```

用户输入保存在 `buf` 中，这是一个动态分配的字符串，初始化为空字符串。随后进入无限循环，不断设置状态消息、刷新屏幕、等待按键并处理。`prompt` 应当是一个包含 `%s` 的格式字符串，用户输入会显示在该位置。

当用户按 <kbd>Enter</kbd> 且输入非空时，清空状态消息并返回输入内容；否则若输入的是可打印字符，就追加到 `buf`。如果 `buflen` 已达到分配的最大容量（保存在 `bufsize` 中），就把 `bufsize` 翻倍并重新分配内存，再追加到 `buf`。同时确保 `buf` 以 `\0` 结尾，因为 `editorSetStatusMessage()` 和 `editorPrompt()` 的调用方都要靠它判断字符串结束位置。

注意必须确保输入键不是 `editorKey` 枚举中的特殊键（它们具有较大的整数值）。为此我们检查输入键是否落在 `char` 的范围内，即小于 `128`。

现在当 `E.filename` 为 `NULL` 时，在 `editorSave()` 中提示用户输入文件名。

**步骤 127：`save-as`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -69,6 +69,7 @@ struct editorConfig E;
 
 void editorSetStatusMessage(const char *fmt, ...);
 void editorRefreshScreen();
+char *editorPrompt(char *prompt);
 
 /*** terminal ***/
 
@@ -360,7 +361,9 @@ void editorOpen(char *filename) {
 }
 
 void editorSave() {
-  if (E.filename == NULL) return;
+  if (E.filename == NULL) {
+    E.filename = editorPrompt("Save as: %s");
+  }
 
   int len;
   char *buf = editorRowsToString(&len);
```

太好了，现在有了基本的「另存为……」功能。接下来让用户按 <kbd>Escape</kbd> 可以取消输入提示。

**步骤 128：`prompt-escape`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -538,7 +538,11 @@ char *editorPrompt(char *prompt) {
     editorRefreshScreen();
 
     int c = editorReadKey();
-    if (c == '\r') {
+    if (c == '\x1b') {
+      editorSetStatusMessage("");
+      free(buf);
+      return NULL;
+    } else if (c == '\r') {
       if (buflen != 0) {
         editorSetStatusMessage("");
         return buf;
```

取消输入提示时，我们自己 `free()` 掉 `buf` 并返回 `NULL`。因此在 `editorSave()` 中处理 `NULL` 返回值：中止保存操作，并显示 "Save aborted" 消息。

**步骤 129：`abort-save`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -362,7 +362,11 @@ void editorOpen(char *filename) {
 
 void editorSave() {
   if (E.filename == NULL) {
-    E.filename = editorPrompt("Save as: %s");
+    E.filename = editorPrompt("Save as: %s (ESC to cancel)");
+    if (E.filename == NULL) {
+      editorSetStatusMessage("Save aborted");
+      return;
+    }
   }
 
   int len;
```

（注意：如果你用的是 **Bash on Windows**，需要按 3 次 <kbd>Escape</kbd> 才会被我们的程序识别为一次 <kbd>Escape</kbd> 按键，因为 `editorReadKey()` 里用于探测转义序列的 `read()` 调用不会超时。）

现在让用户在输入提示中可以使用 <kbd>Backspace</kbd>（或 <kbd>Ctrl-H</kbd>、<kbd>Delete</kbd>）。

**步骤 130：`prompt-backspace`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -542,7 +542,9 @@ char *editorPrompt(char *prompt) {
     editorRefreshScreen();
 
     int c = editorReadKey();
-    if (c == '\x1b') {
+    if (c == DEL_KEY || c == CTRL_KEY('h') || c == BACKSPACE) {
+      if (buflen != 0) buf[--buflen] = '\0';
+    } else if (c == '\x1b') {
       editorSetStatusMessage("");
       free(buf);
       return NULL;
```

在[下一章](/posts/kilo-tutorial-part-06/)中，我们会利用 `editorPrompt()` 在编辑器里实现增量搜索功能。

[← 上一篇](/posts/kilo-tutorial-part-04/) | [目录](/posts/kilo-tutorial/) | [下一篇 →](/posts/kilo-tutorial-part-06/)
