---
title: 构建你自己的文本编辑器：第 7 章 - 语法高亮
date: 2026-12-24
categories: [build-your-own-x]
tags: [构建你自己的文本编辑器]
toc: true
description: 《构建你自己的文本编辑器》系列第 7/8 章：语法高亮。用 C 语言分 184 步从零构建文本编辑器，译自 antirez 的 kilo。
---
> 本文是《构建你自己的文本编辑器》系列第 7/8 章，译自 [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) [返回目录](/posts/kilo-tutorial/)

# 语法高亮

## 彩色的数字

先尽可能简单地让屏幕上出现一点颜色。我们试着把每个数字字符标成<span style="color: red">红色</span>来高亮数字。

**步骤 142：`syntax-digits`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -529,7 +529,17 @@ void editorDrawRows(struct abuf *ab) {
       int len = E.row[filerow].rsize - E.coloff;
       if (len < 0) len = 0;
       if (len > E.screencols) len = E.screencols;
-      abAppend(ab, &E.row[filerow].render[E.coloff], len);
+      char *c = &E.row[filerow].render[E.coloff];
+      int j;
+      for (j = 0; j < len; j++) {
+        if (isdigit(c[j])) {
+          abAppend(ab, "\x1b[31m", 5);
+          abAppend(ab, &c[j], 1);
+          abAppend(ab, "\x1b[39m", 5);
+        } else {
+          abAppend(ab, &c[j], 1);
+        }
+      }
     }
 
     abAppend(ab, "\x1b[K", 3);
```

现在不能把 `render` 中要打印的子串直接交给 `abAppend()` 了，从今往后要逐字符处理。于是我们遍历每个字符，用 `isdigit()` 判断它是不是数字。如果是，就在它前面加 `<esc>[31m` 转义序列，后面加 `<esc>[39m`。

之前我们用 `m` 命令（[选择图形表现 Select Graphic Rendition](https://vt100.net/docs/vt100-ug/chapter3.html#SGR)）以反色绘制状态栏，现在用它来设置文本颜色。[VT100 用户指南](https://vt100.net/docs/vt100-ug/chapter3.html)没有记录颜色，所以参考维基百科关于 [ANSI 转义码](https://en.wikipedia.org/wiki/ANSI_escape_code) 的文章，其中有一张大表，列出了各种终端下 `m` 命令可用的全部参数码，还附有 ANSI 颜色表，列出了 8 种前景/背景色。

第一张表说可以用 `30` 到 `37` 设置文本颜色，用 `39` 恢复默认颜色；颜色表说 `0` 是黑色、`1` 是红色，依此类推直到 `7` 是白色。把两者结合，给 `m` 命令传参数 `31` 就能把文本设为红色；打印完数字后再传 `39` 把文本颜色恢复正常。

## 重构语法高亮

现在知道怎么给文本上色了，但要真正高亮整个字符串、关键字、注释等，还需要做更多工作。不能像现在处理数字那样，只按每个字符的类别决定颜色。我们想在显示每一行之前先算好它的高亮方案，并在该行被改动时重新高亮。为此需要把每一行的高亮信息存进数组：在 `erow` 结构体中加一个名为 `hl` 的数组，代表 "highlight"（高亮）。

**步骤 143：`syntax-refactoring`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -45,6 +45,7 @@ typedef struct erow {
   int rsize;
   char *chars;
   char *render;
+  unsigned char *hl;
 } erow;
 
 struct editorConfig {
@@ -244,6 +245,7 @@ void editorInsertRow(int at, char *s, size_t len) {
 
   E.row[at].rsize = 0;
   E.row[at].render = NULL;
+  E.row[at].hl = NULL;
   editorUpdateRow(&E.row[at]);
 
   E.numrows++;
@@ -253,6 +255,7 @@ void editorInsertRow(int at, char *s, size_t len) {
 void editorFreeRow(erow *row) {
   free(row->render);
   free(row->chars);
+  free(row->hl);
 }
 
 void editorDelRow(int at) {
```

`hl` 是 `unsigned char` 值组成的数组，即 0 到 255 范围内的整数。数组中的每个值对应 `render` 中的一个字符，说明该字符属于字符串、注释还是数字等。我们创建一个 `enum`，列出 `hl` 数组可能取的值。

**步骤 144：`highlight-enum`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -38,6 +38,11 @@ enum editorKey {
   PAGE_DOWN
 };
 
+enum editorHighlight {
+  HL_NORMAL = 0,
+  HL_NUMBER
+};
+
 /*** data ***/
 
 typedef struct erow {
```

目前只专注于高亮数字，所以希望属于数字的每个字符在 `hl` 数组中对应 `HL_NUMBER`，其余值都是 `HL_NORMAL`。

新建一个 `/*** syntax highlighting ***/` 分段，在其中创建 `editorUpdateSyntax()` 函数，遍历 `erow` 的字符，通过设置 `hl` 数组的每个值来完成高亮。

**步骤 145：`editor-update-syntax`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -189,6 +189,20 @@ int getWindowSize(int *rows, int *cols) {
   }
 }
 
+/*** syntax highlighting ***/
+
+void editorUpdateSyntax(erow *row) {
+  row->hl = realloc(row->hl, row->rsize);
+  memset(row->hl, HL_NORMAL, row->rsize);
+
+  int i;
+  for (i = 0; i < row->rsize; i++) {
+    if (isdigit(row->render[i])) {
+      row->hl[i] = HL_NUMBER;
+    }
+  }
+}
+
 /*** row operations ***/
 
 int editorRowCxToRx(erow *row, int cx) {
```

`memset()` 来自 `<string.h>`。

先 `realloc()` 所需内存，因为这可能是一个新行，或者比上次高亮时更长了。注意 `hl` 数组的大小与 `render` 数组相同，所以用 `rsize` 作为给 `hl` 分配的内存大小。

然后用 `memset()` 默认把所有字符设为 `HL_NORMAL`，再遍历字符、把数字设为 `HL_NUMBER`。（别担心，很快就会用更好的方式识别数字，现在先专注于重构。）

现在真正调用 `editorUpdateSyntax()`。

**步骤 146：`call-update-syntax`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -249,6 +249,8 @@ void editorUpdateRow(erow *row) {
   }
   row->render[idx] = '\0';
   row->rsize = idx;
+
+  editorUpdateSyntax(row);
 }
 
 void editorInsertRow(int at, char *s, size_t len) {
```

`editorUpdateRow()` 本来就负责在行文本变化时更新 `render` 数组，所以也应该由它在更新完 `render` 后调用 `editorUpdateSyntax()` 来更新 `hl` 数组。

接下来做 `editorSyntaxToColor()` 函数，把 `hl` 中的值映射成实际要绘制的 ANSI 颜色码。

**步骤 147：`map-colors`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -203,6 +203,13 @@ void editorUpdateSyntax(erow *row) {
   }
 }
 
+int editorSyntaxToColor(int hl) {
+  switch (hl) {
+    case HL_NUMBER: return 31;
+    default: return 37;
+  }
+}
+
 /*** row operations ***/
 
 int editorRowCxToRx(erow *row, int cx) {
```

数字返回「前景红」的 ANSI 码，其他漏网的值返回「前景白」。（`HL_NORMAL` 会单独处理，所以 `editorSyntaxToColor()` 不需要管它。）

现在终于把高亮后的文本画到屏幕上！

**步骤 148：`use-hl`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -561,16 +561,21 @@ void editorDrawRows(struct abuf *ab) {
       if (len < 0) len = 0;
       if (len > E.screencols) len = E.screencols;
       char *c = &E.row[filerow].render[E.coloff];
+      unsigned char *hl = &E.row[filerow].hl[E.coloff];
       int j;
       for (j = 0; j < len; j++) {
-        if (isdigit(c[j])) {
-          abAppend(ab, "\x1b[31m", 5);
-          abAppend(ab, &c[j], 1);
+        if (hl[j] == HL_NORMAL) {
           abAppend(ab, "\x1b[39m", 5);
+          abAppend(ab, &c[j], 1);
         } else {
+          int color = editorSyntaxToColor(hl[j]);
+          char buf[16];
+          int clen = snprintf(buf, sizeof(buf), "\x1b[%dm", color);
+          abAppend(ab, buf, clen);
           abAppend(ab, &c[j], 1);
         }
       }
+      abAppend(ab, "\x1b[39m", 5);
     }
 
     abAppend(ab, "\x1b[K", 3);
```

先取得指针 `hl`，指向 `hl` 数组中与正在打印的 `render` 片段相对应的那一段。然后逐字符处理：如果是 `HL_NORMAL`，用 `<esc>[39m` 确保打印前使用默认文本色；否则用 `snprintf()` 把转义序列写进缓冲区，先 `abAppend()` 它，再追加实际字符。最后遍历完所有字符后，再打印一个 `<esc>[39m`，确保文本颜色重置为默认。

这样能工作，但真的必须在每个字符前都写一次转义序列吗？实际上大多数字符的颜色与前一个字符相同，所以大多数转义序列都是多余的。我们遍历字符时记录当前文本颜色，只在颜色变化时打印转义序列。

**步骤 149：`current-color`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -562,16 +562,23 @@ void editorDrawRows(struct abuf *ab) {
       if (len > E.screencols) len = E.screencols;
       char *c = &E.row[filerow].render[E.coloff];
       unsigned char *hl = &E.row[filerow].hl[E.coloff];
+      int current_color = -1;
       int j;
       for (j = 0; j < len; j++) {
         if (hl[j] == HL_NORMAL) {
-          abAppend(ab, "\x1b[39m", 5);
+          if (current_color != -1) {
+            abAppend(ab, "\x1b[39m", 5);
+            current_color = -1;
+          }
           abAppend(ab, &c[j], 1);
         } else {
           int color = editorSyntaxToColor(hl[j]);
-          char buf[16];
-          int clen = snprintf(buf, sizeof(buf), "\x1b[%dm", color);
-          abAppend(ab, buf, clen);
+          if (color != current_color) {
+            current_color = color;
+            char buf[16];
+            int clen = snprintf(buf, sizeof(buf), "\x1b[%dm", color);
+            abAppend(ab, buf, clen);
+          }
           abAppend(ab, &c[j], 1);
         }
       }
```

想要默认文本色时 `current_color` 为 `-1`，否则设为 `editorSyntaxToColor()` 上次返回的值。颜色变化时打印对应颜色的转义序列，并把 `current_color` 设为新颜色；从高亮文本回到 `HL_NORMAL` 时，打印 `<esc>[39m` 并把 `current_color` 设为 `-1`。

语法高亮系统的重构到此完成。

## 彩色的搜索结果

在开始高亮字符串和关键字之前，先用这套高亮系统来高亮搜索结果。给 `editorHighlight` 枚举加上 `HL_MATCH`，并在 `editorSyntaxToColor()` 中把它映射成蓝色（`34`）。

**步骤 150：`hl-match`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -40,7 +40,8 @@ enum editorKey {
 
 enum editorHighlight {
   HL_NORMAL = 0,
-  HL_NUMBER
+  HL_NUMBER,
+  HL_MATCH
 };
 
 /*** data ***/
@@ -206,6 +207,7 @@ void editorUpdateSyntax(erow *row) {
 int editorSyntaxToColor(int hl) {
   switch (hl) {
     case HL_NUMBER: return 31;
+    case HL_MATCH: return 34;
     default: return 37;
   }
 }
```

现在只需要在搜索代码里对匹配的子串 `memset()` 成 `HL_MATCH`。

**步骤 151：`search-highlighting`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -470,6 +470,8 @@ void editorFindCallback(char *query, int key) {
       E.cy = current;
       E.cx = editorRowRxToCx(row, match - row->render);
       E.rowoff = E.numrows;
+
+      memset(&row->hl[match - row->render], HL_MATCH, strlen(query));
       break;
     }
   }
```

`match - row->render` 是匹配位置在 `render` 中的索引，因此可用作 `hl` 的索引。

## 搜索后恢复语法高亮

目前搜索结束后，搜索结果仍保持蓝色高亮。我们希望每次搜索后把 `hl` 恢复成原来的值。为此在 `editorFindCallback()` 中用一个名为 `saved_hl` 的静态变量保存 `hl` 的原始内容，并在回调开头把 `hl` 恢复为 `saved_hl` 的内容。

**步骤 152：`restore-hl`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -442,6 +442,15 @@ void editorFindCallback(char *query, int key) {
   static int last_match = -1;
   static int direction = 1;
 
+  static int saved_hl_line;
+  static char *saved_hl = NULL;
+
+  if (saved_hl) {
+    memcpy(E.row[saved_hl_line].hl, saved_hl, E.row[saved_hl_line].rsize);
+    free(saved_hl);
+    saved_hl = NULL;
+  }
+
   if (key == '\r' || key == '\x1b') {
     last_match = -1;
     direction = 1;
@@ -471,6 +480,9 @@ void editorFindCallback(char *query, int key) {
       E.cx = editorRowRxToCx(row, match - row->render);
       E.rowoff = E.numrows;
 
+      saved_hl_line = current;
+      saved_hl = malloc(row->rsize);
+      memcpy(saved_hl, row->hl, row->rsize);
       memset(&row->hl[match - row->render], HL_MATCH, strlen(query));
       break;
     }
```

再用另一个静态变量 `saved_hl_line` 记录需要恢复哪一行的 `hl`。`saved_hl` 是动态分配的数组，没有需要恢复的内容时指向 `NULL`。如果有内容要恢复，就 `memcpy()` 回保存行的 `hl`，然后释放 `saved_hl` 并重新置为 `NULL`。

注意 `malloc()` 出来的内存一定会被 `free()`：用户按 <kbd>Enter</kbd> 或 <kbd>Escape</kbd> 关闭搜索提示时，`editorPrompt()` 会调用我们的回调，让 `hl` 有机会在 `editorPrompt()` 最终返回前被恢复。还要注意 `saved_hl` 不可能在旧值被 `free()` 之前就 `malloc()`，因为我们总在函数开头先 `free()` 它。最后，保存与恢复 `hl` 之间用户不可能编辑文件，所以可以安全地把 `saved_hl_line` 当作 `E.row` 的索引。（这些细节值得认真想一想。）

## 彩色的数字

好了，开始认真处理数字高亮。先把 `editorUpdateSyntax()` 中的 `for` 循环改成 `while` 循环，以便在每次迭代中消费多个字符（数字仍然一次只消费一个字符，但这样改对后面有用）。

**步骤 153：`syntax-while`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -196,11 +196,15 @@ void editorUpdateSyntax(erow *row) {
   row->hl = realloc(row->hl, row->rsize);
   memset(row->hl, HL_NORMAL, row->rsize);
 
-  int i;
-  for (i = 0; i < row->rsize; i++) {
-    if (isdigit(row->render[i])) {
+  int i = 0;
+  while (i < row->rsize) {
+    char c = row->render[i];
+
+    if (isdigit(c)) {
       row->hl[i] = HL_NUMBER;
     }
+
+    i++;
   }
 }
 
```

现在定义 `is_separator()` 函数，接受一个字符，判断它是否算分隔符。

**步骤 154：`is-separator`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -192,6 +192,10 @@ int getWindowSize(int *rows, int *cols) {
 
 /*** syntax highlighting ***/
 
+int is_separator(int c) {
+  return isspace(c) || c == '\0' || strchr(",.()+-/*=~%<>[];", c) != NULL;
+}
+
 void editorUpdateSyntax(erow *row) {
   row->hl = realloc(row->hl, row->rsize);
   memset(row->hl, HL_NORMAL, row->rsize);
```

`strchr()` 来自 `<string.h>`，它在字符串中查找某个字符首次出现的位置，返回指向匹配字符的指针；找不到时返回 `NULL`。

目前即使数字是标识符的一部分（例如 `int32_t` 里的 `32`），也会被高亮。为修正这一点，我们要求数字前面必须是分隔符，包括空白或标点字符。此外还包含空字节（`'\0'`），这样就可以把每行末尾的空字节也算作分隔符，以后某些代码会因此更简单。

给 `editorUpdateSyntax()` 加一个 `prev_sep` 变量，记录前一个字符是否是分隔符，再用它来正确识别并高亮数字。

**步骤 155：`prev-sep`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -200,14 +200,21 @@ void editorUpdateSyntax(erow *row) {
   row->hl = realloc(row->hl, row->rsize);
   memset(row->hl, HL_NORMAL, row->rsize);
 
+  int prev_sep = 1;
+
   int i = 0;
   while (i < row->rsize) {
     char c = row->render[i];
+    unsigned char prev_hl = (i > 0) ? row->hl[i - 1] : HL_NORMAL;
 
-    if (isdigit(c)) {
+    if (isdigit(c) && (prev_sep || prev_hl == HL_NUMBER)) {
       row->hl[i] = HL_NUMBER;
+      i++;
+      prev_sep = 0;
+      continue;
     }
 
+    prev_sep = is_separator(c);
     i++;
   }
 }
```

把 `prev_sep` 初始化为 `1`（真），因为我们把行首视为分隔符（否则行首的数字就不会被高亮）。

`prev_hl` 保存前一个字符的高亮类型。现在要把某个数字标为 `HL_NUMBER`，要求前一个字符要么是分隔符，要么本身也被高亮为 `HL_NUMBER`。

当我们决定以某种方式高亮当前字符（这里是 `HL_NUMBER`）时，递增 `i`「消费」该字符，把 `prev_sep` 设为 `0` 表示正处于高亮内容之中，然后 `continue` 进入下一轮循环。之后高亮的每一种内容都采用这个套路。

如果最终没有高亮当前字符，就会走到 `while` 循环末尾，在那里根据当前字符是否为分隔符来设置 `prev_sep`，并递增 `i` 消费该字符。函数开头做的 `memset()` 保证未高亮的字符在 `hl` 中值为 `HL_NORMAL`。

现在支持高亮带小数点的数字。

**步骤 156：`decimal-point`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -207,7 +207,8 @@ void editorUpdateSyntax(erow *row) {
     char c = row->render[i];
     unsigned char prev_hl = (i > 0) ? row->hl[i - 1] : HL_NORMAL;
 
-    if (isdigit(c) && (prev_sep || prev_hl == HL_NUMBER)) {
+    if ((isdigit(c) && (prev_sep || prev_hl == HL_NUMBER)) ||
+        (c == '.' && prev_hl == HL_NUMBER)) {
       row->hl[i] = HL_NUMBER;
       i++;
       prev_sep = 0;
```

紧跟在刚被高亮为数字的字符后面的 `.`，现在也被视为数字的一部分。

## 识别文件类型

在继续高亮其他内容之前，先给编辑器加上文件类型识别，这样就能针对不同类型的文件采用不同的高亮规则。例如纯文本文件不该有任何高亮，而 C 文件应当高亮数字、字符串、C/C++ 风格注释以及许多 C 特有的关键字。

创建一个 `editorSyntax` 结构体，保存某种文件类型的全部语法高亮信息。

**步骤 157：`editor-syntax`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -44,8 +44,16 @@ enum editorHighlight {
   HL_MATCH
 };
 
+#define HL_HIGHLIGHT_NUMBERS (1<<0)
+
 /*** data ***/
 
+struct editorSyntax {
+  char *filetype;
+  char **filematch;
+  int flags;
+};
+
 typedef struct erow {
   int size;
   int rsize;
```

`filetype` 字段是将在状态栏显示给用户的文件类型名；`filematch` 是字符串数组，每个字符串包含一个用于匹配文件名的模式，匹配成功就认为文件属于该类型；最后 `flags` 是一个位域，保存该类型是否高亮数字、是否高亮字符串等标志。目前只定义 `HL_HIGHLIGHT_NUMBERS` 这一个标志位。

现在创建一个内置的 `editorSyntax` 结构体数组，并为 C 语言加一项。

**步骤 158：`hldb`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -80,6 +80,20 @@ struct editorConfig {
 
 struct editorConfig E;
 
+/*** filetypes ***/
+
+char *C_HL_extensions[] = { ".c", ".h", ".cpp", NULL };
+
+struct editorSyntax HLDB[] = {
+  {
+    "c",
+    C_HL_extensions,
+    HL_HIGHLIGHT_NUMBERS
+  },
+};
+
+#define HLDB_ENTRIES (sizeof(HLDB) / sizeof(HLDB[0]))
+
 /*** prototypes ***/
 
 void editorSetStatusMessage(const char *fmt, ...);
```

`HLDB` 代表 "highlight database"（高亮数据库）。C 语言的 `editorSyntax` 结构体里，`filetype` 为字符串 `"c"`，`filematch` 为扩展名 `".c"`、`".h"`、`".cpp"`（数组必须以 `NULL` 结尾），`flags` 中打开 `HL_HIGHLIGHT_NUMBERS`。

然后定义常量 `HLDB_ENTRIES` 保存 `HLDB` 数组的长度。

现在往全局编辑器状态中加一个指向当前 `editorSyntax` 结构体的指针，初始化为 `NULL`。

**步骤 159：`e-syntax`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -75,6 +75,7 @@ struct editorConfig {
   char *filename;
   char statusmsg[80];
   time_t statusmsg_time;
+  struct editorSyntax *syntax;
   struct termios orig_termios;
 };
 
@@ -880,6 +881,7 @@ void initEditor() {
   E.filename = NULL;
   E.statusmsg[0] = '\0';
   E.statusmsg_time = 0;
+  E.syntax = NULL;
 
   if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
   E.screenrows -= 2;
```

当 `E.syntax` 为 `NULL` 时，表示当前文件没有文件类型，不做任何语法高亮。

在状态栏显示当前文件类型；如果 `E.syntax` 为 `NULL`，就显示 `no ft`（"no filetype"）。

**步骤 160：`show-filetype`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -651,8 +651,8 @@ void editorDrawStatusBar(struct abuf *ab) {
   int len = snprintf(status, sizeof(status), "%.20s - %d lines %s",
     E.filename ? E.filename : "[No Name]", E.numrows,
     E.dirty ? "(modified)" : "");
-  int rlen = snprintf(rstatus, sizeof(rstatus), "%d/%d",
-    E.cy + 1, E.numrows);
+  int rlen = snprintf(rstatus, sizeof(rstatus), "%s | %d/%d",
+    E.syntax ? E.syntax->filetype : "no ft", E.cy + 1, E.numrows);
   if (len > E.screencols) len = E.screencols;
   abAppend(ab, status, len);
   while (len < E.screencols) {
```

接下来修改 `editorUpdateSyntax()`，让它考虑当前的 `E.syntax`。

**步骤 161：`use-filetype`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -223,6 +223,8 @@ void editorUpdateSyntax(erow *row) {
   row->hl = realloc(row->hl, row->rsize);
   memset(row->hl, HL_NORMAL, row->rsize);
 
+  if (E.syntax == NULL) return;
+
   int prev_sep = 1;
 
   int i = 0;
@@ -230,12 +232,14 @@ void editorUpdateSyntax(erow *row) {
     char c = row->render[i];
     unsigned char prev_hl = (i > 0) ? row->hl[i - 1] : HL_NORMAL;
 
-    if ((isdigit(c) && (prev_sep || prev_hl == HL_NUMBER)) ||
-        (c == '.' && prev_hl == HL_NUMBER)) {
-      row->hl[i] = HL_NUMBER;
-      i++;
-      prev_sep = 0;
-      continue;
+    if (E.syntax->flags & HL_HIGHLIGHT_NUMBERS) {
+      if ((isdigit(c) && (prev_sep || prev_hl == HL_NUMBER)) ||
+          (c == '.' && prev_hl == HL_NUMBER)) {
+        row->hl[i] = HL_NUMBER;
+        i++;
+        prev_sep = 0;
+        continue;
+      }
     }
 
     prev_sep = is_separator(c);
```

如果没有设置文件类型，就把整行 `memset()` 成 `HL_NORMAL` 后立即 `return`；同时把数字高亮代码包进一个 `if`，检查当前文件类型是否应该高亮数字。

现在创建 `editorSelectSyntaxHighlight()` 函数，尝试把当前文件名与 `HLDB` 中的某个 `filematch` 匹配，匹配成功就把 `E.syntax` 设为对应的文件类型。

**步骤 162：`select-syntax`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -255,6 +255,27 @@ int editorSyntaxToColor(int hl) {
   }
 }
 
+void editorSelectSyntaxHighlight() {
+  E.syntax = NULL;
+  if (E.filename == NULL) return;
+
+  char *ext = strrchr(E.filename, '.');
+
+  for (unsigned int j = 0; j < HLDB_ENTRIES; j++) {
+    struct editorSyntax *s = &HLDB[j];
+    unsigned int i = 0;
+    while (s->filematch[i]) {
+      int is_ext = (s->filematch[i][0] == '.');
+      if ((is_ext && ext && !strcmp(ext, s->filematch[i])) ||
+          (!is_ext && strstr(E.filename, s->filematch[i]))) {
+        E.syntax = s;
+        return;
+      }
+      i++;
+    }
+  }
+}
+
 /*** row operations ***/
 
 int editorRowCxToRx(erow *row, int cx) {
```

`strrchr()` 和 `strcmp()` 来自 `<string.h>`。`strrchr()` 返回字符串中某个字符最后一次出现的位置，`strcmp()` 在两个字符串相等时返回 `0`。

先把 `E.syntax` 设为 `NULL`，这样如果没有任何匹配或没有文件名，就没有文件类型。

然后用 `strrchr()` 查找 `.` 最后一次出现的位置，得到文件名中扩展名部分的指针；没有扩展名时 `ext` 为 `NULL`。

最后遍历 `HLDB` 数组中的每个 `editorSyntax` 结构体，对其 `filematch` 数组中的每个模式进行检查：模式以 `.` 开头表示扩展名模式，用 `strcmp()` 判断文件名是否以该扩展名结尾；否则用 `strstr()` 检查该模式是否出现在文件名的任意位置。若按上述规则匹配成功，就把 `E.syntax` 设为当前结构体并 `return`。

凡是 `E.filename` 发生变化的地方都要调用 `editorSelectSyntaxHighlight()`，即 `editorOpen()` 和 `editorSave()`。

**步骤 163：`detect-filetype`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -453,6 +453,8 @@ void editorOpen(char *filename) {
   free(E.filename);
   E.filename = strdup(filename);
 
+  editorSelectSyntaxHighlight();
+
   FILE *fp = fopen(filename, "r");
   if (!fp) die("fopen");
 
@@ -477,6 +479,7 @@ void editorSave() {
       editorSetStatusMessage("Save aborted");
       return;
     }
+    editorSelectSyntaxHighlight();
   }
 
   int len;
```

此时在编辑器中打开一个 C 文件，应该能看到数字被高亮，状态栏的文件类型处显示 `c`。不带参数启动编辑器、再以 `.c` 结尾的文件名保存时，应该能满意地看到状态栏里的文件类型从 `no ft` 变成 `c`。不过文件里已有的数字并不会被高亮！真让人不满意！

在 `editorSelectSyntaxHighlight()` 中设置好 `E.syntax` 后，重新高亮整个文件。

**步骤 164：`rehighlight`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -269,6 +269,12 @@ void editorSelectSyntaxHighlight() {
       if ((is_ext && ext && !strcmp(ext, s->filematch[i])) ||
           (!is_ext && strstr(E.filename, s->filematch[i]))) {
         E.syntax = s;
+
+        int filerow;
+        for (filerow = 0; filerow < E.numrows; filerow++) {
+          editorUpdateSyntax(&E.row[filerow]);
+        }
+
         return;
       }
       i++;
```

我们只需遍历文件中的每一行，对其调用 `editorUpdateSyntax()`。现在文件类型一变，高亮就立刻跟着变。

## 彩色的字符串

把这些铺垫都做完，终于可以高亮更多东西了！先从字符串开始。

**步骤 165：`hl-string`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -40,6 +40,7 @@ enum editorKey {
 
 enum editorHighlight {
   HL_NORMAL = 0,
+  HL_STRING,
   HL_NUMBER,
   HL_MATCH
 };
@@ -249,6 +250,7 @@ void editorUpdateSyntax(erow *row) {
 
 int editorSyntaxToColor(int hl) {
   switch (hl) {
+    case HL_STRING: return 35;
     case HL_NUMBER: return 31;
     case HL_MATCH: return 34;
     default: return 37;
```

我们用品红色（`35`）给字符串上色。

现在往 `editorSyntax` 结构体的 `flags` 字段加一个 `HL_HIGHLIGHT_STRINGS` 位标志，并在高亮 C 文件时打开它。

**步骤 166：`string-flag`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -46,6 +46,7 @@ enum editorHighlight {
 };
 
 #define HL_HIGHLIGHT_NUMBERS (1<<0)
+#define HL_HIGHLIGHT_STRINGS (1<<1)
 
 /*** data ***/
 
@@ -90,7 +91,7 @@ struct editorSyntax HLDB[] = {
   {
     "c",
     C_HL_extensions,
-    HL_HIGHLIGHT_NUMBERS
+    HL_HIGHLIGHT_NUMBERS | HL_HIGHLIGHT_STRINGS
   },
 };
 
```

接下来是真正的高亮代码。用 `in_string` 变量记录当前是否处于字符串中：如果是，就一直把当前字符高亮为字符串，直到遇到闭合引号。

**步骤 167：`syntax-strings`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -228,12 +228,30 @@ void editorUpdateSyntax(erow *row) {
   if (E.syntax == NULL) return;
 
   int prev_sep = 1;
+  int in_string = 0;
 
   int i = 0;
   while (i < row->rsize) {
     char c = row->render[i];
     unsigned char prev_hl = (i > 0) ? row->hl[i - 1] : HL_NORMAL;
 
+    if (E.syntax->flags & HL_HIGHLIGHT_STRINGS) {
+      if (in_string) {
+        row->hl[i] = HL_STRING;
+        if (c == in_string) in_string = 0;
+        i++;
+        prev_sep = 1;
+        continue;
+      } else {
+        if (c == '"' || c == '\'') {
+          in_string = c;
+          row->hl[i] = HL_STRING;
+          i++;
+          continue;
+        }
+      }
+    }
+
     if (E.syntax->flags & HL_HIGHLIGHT_NUMBERS) {
       if ((isdigit(c) && (prev_sep || prev_hl == HL_NUMBER)) ||
           (c == '.' && prev_hl == HL_NUMBER)) {
```

可以看到，我们同时高亮双引号字符串和单引号字符串（抱歉了，Lisp 和 Rust 爱好者）。我们把双引号（`"`）或单引号（`'`）字符本身存进 `in_string`，这样就知道哪个引号负责闭合字符串。

从上往下读代码：如果 `in_string` 已设置，就知道当前字符可以高亮为 `HL_STRING`；然后检查当前字符是不是闭合引号（`c == in_string`），若是就把 `in_string` 重置为 `0`；既然高亮了当前字符，就要递增 `i` 消费它并 `continue` 跳出本轮循环；同时把 `prev_sep` 设为 `1`，这样字符串高亮结束后，闭合引号会被视为分隔符。

如果当前不在字符串中，就检查是否处于字符串开头，即遇到双引号或单引号；若是，就把该引号存入 `in_string`，高亮为 `HL_STRING` 并消费它。

高亮字符串时大概还该考虑转义引号：如果字符串中出现 `\'` 或 `\"`，在绝大多数语言里被转义的引号并不结束字符串。

**步骤 168：`string-escapes`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -238,6 +238,11 @@ void editorUpdateSyntax(erow *row) {
     if (E.syntax->flags & HL_HIGHLIGHT_STRINGS) {
       if (in_string) {
         row->hl[i] = HL_STRING;
+        if (c == '\\' && i + 1 < row->rsize) {
+          row->hl[i + 1] = HL_STRING;
+          i += 2;
+          continue;
+        }
         if (c == in_string) in_string = 0;
         i++;
         prev_sep = 1;
```

如果处于字符串中，当前字符是反斜杠（``\``），*并且*该行在反斜杠之后至少还有一个字符，就把反斜杠后面的那个字符高亮为 `HL_STRING` 并消费它。把 `i` 增加 `2`，一次消费两个字符。

## 彩色的单行注释

接下来高亮单行注释（多行注释留到最后，因为比较复杂）。

**步骤 169：`hl-comment`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -40,6 +40,7 @@ enum editorKey {
 
 enum editorHighlight {
   HL_NORMAL = 0,
+  HL_COMMENT,
   HL_STRING,
   HL_NUMBER,
   HL_MATCH
@@ -274,6 +275,7 @@ void editorUpdateSyntax(erow *row) {
 
 int editorSyntaxToColor(int hl) {
   switch (hl) {
+    case HL_COMMENT: return 36;
     case HL_STRING: return 35;
     case HL_NUMBER: return 31;
     case HL_MATCH: return 34;
```

注释用青色（`36`）高亮。

让每种语言自己指定单行注释的起始模式，因为各语言差异很大。往 `editorSyntax` 结构体加一个 `singleline_comment_start` 字符串，C 文件类型设为 `"//"`。

**步骤 170：`scs`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -54,6 +54,7 @@ enum editorHighlight {
 struct editorSyntax {
   char *filetype;
   char **filematch;
+  char *singleline_comment_start;
   int flags;
 };
 
@@ -92,6 +93,7 @@ struct editorSyntax HLDB[] = {
   {
     "c",
     C_HL_extensions,
+    "//",
     HL_HIGHLIGHT_NUMBERS | HL_HIGHLIGHT_STRINGS
   },
 };
```

好了，现在看高亮代码。

**步骤 171：`syntax-comments`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -230,6 +230,9 @@ void editorUpdateSyntax(erow *row) {
 
   if (E.syntax == NULL) return;
 
+  char *scs = E.syntax->singleline_comment_start;
+  int scs_len = scs ? strlen(scs) : 0;
+
   int prev_sep = 1;
   int in_string = 0;
 
@@ -238,6 +241,13 @@ void editorUpdateSyntax(erow *row) {
     char c = row->render[i];
     unsigned char prev_hl = (i > 0) ? row->hl[i - 1] : HL_NORMAL;
 
+    if (scs_len && !in_string) {
+      if (!strncmp(&row->render[i], scs, scs_len)) {
+        memset(&row->hl[i], HL_COMMENT, row->rsize - i);
+        break;
+      }
+    }
+
     if (E.syntax->flags & HL_HIGHLIGHT_STRINGS) {
       if (in_string) {
         row->hl[i] = HL_STRING;
```

`strncmp()` 来自 `<string.h>`。

如果某种文件类型不需要单行注释高亮，可以把 `singleline_comment_start` 设为 `NULL` 或空字符串（`""`）。我们让 `scs` 作为 `E.syntax->singleline_comment_start` 的别名，少打点字（也许还更易读？）。然后把 `scs_len` 设为该字符串长度，若为 `NULL` 则为 `0`，这样就可以用 `scs_len` 当布尔值判断要不要高亮单行注释。

于是把单行注释高亮代码包进一个 `if`，检查 `scs_len`，同时确保不在字符串中——因为这段代码放在字符串高亮代码之前（这个函数里顺序非常重要）。

如果检查通过，就用 `strncmp()` 判断当前字符是不是单行注释的开头。若是，就把这一行剩余部分全部 `memset()` 成 `HL_COMMENT`，并 `break` 跳出语法高亮循环。就这样，这一行高亮完毕。

## 彩色的关键字

现在处理关键字高亮。我们让语言可以指定两类关键字，用不同颜色高亮（在 C 里，一类是真正的关键字，另一类是常见类型名）。

**步骤 172：`hl-keywords`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -41,6 +41,8 @@ enum editorKey {
 enum editorHighlight {
   HL_NORMAL = 0,
   HL_COMMENT,
+  HL_KEYWORD1,
+  HL_KEYWORD2,
   HL_STRING,
   HL_NUMBER,
   HL_MATCH
@@ -288,6 +290,8 @@ void editorUpdateSyntax(erow *row) {
 int editorSyntaxToColor(int hl) {
   switch (hl) {
     case HL_COMMENT: return 36;
+    case HL_KEYWORD1: return 33;
+    case HL_KEYWORD2: return 32;
     case HL_STRING: return 35;
     case HL_NUMBER: return 31;
     case HL_MATCH: return 34;
```

两类关键字分别用黄色（`33`）和绿色（`32`）。

往 `editorSyntax` 结构体加一个 `keywords` 数组，这是一个以 `NULL` 结尾的字符串数组，每个字符串包含一个关键字。为区分两类关键字，第二类关键字用竖线（`|`）字符结尾。

**步骤 173：`c-keywords`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -56,6 +56,7 @@ enum editorHighlight {
 struct editorSyntax {
   char *filetype;
   char **filematch;
+  char **keywords;
   char *singleline_comment_start;
   int flags;
 };
@@ -90,11 +91,19 @@ struct editorConfig E;
 /*** filetypes ***/
 
 char *C_HL_extensions[] = { ".c", ".h", ".cpp", NULL };
+char *C_HL_keywords[] = {
+  "switch", "if", "while", "for", "break", "continue", "return", "else",
+  "struct", "union", "typedef", "static", "enum", "class", "case",
+
+  "int|", "long|", "double|", "float|", "char|", "unsigned|", "signed|",
+  "void|", NULL
+};
 
 struct editorSyntax HLDB[] = {
   {
     "c",
     C_HL_extensions,
+    C_HL_keywords,
     "//",
     HL_HIGHLIGHT_NUMBERS | HL_HIGHLIGHT_STRINGS
   },
```

如前所述，我们把常见的 C 类型作为第二类关键字高亮，所以每个都以 `|` 结尾。

现在来高亮它们。

**步骤 174：`syntax-keywords`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -241,6 +241,8 @@ void editorUpdateSyntax(erow *row) {
 
   if (E.syntax == NULL) return;
 
+  char **keywords = E.syntax->keywords;
+
   char *scs = E.syntax->singleline_comment_start;
   int scs_len = scs ? strlen(scs) : 0;
 
@@ -291,6 +293,26 @@ void editorUpdateSyntax(erow *row) {
       }
     }
 
+    if (prev_sep) {
+      int j;
+      for (j = 0; keywords[j]; j++) {
+        int klen = strlen(keywords[j]);
+        int kw2 = keywords[j][klen - 1] == '|';
+        if (kw2) klen--;
+
+        if (!strncmp(&row->render[i], keywords[j], klen) &&
+            is_separator(row->render[i + klen])) {
+          memset(&row->hl[i], kw2 ? HL_KEYWORD2 : HL_KEYWORD1, klen);
+          i += klen;
+          break;
+        }
+      }
+      if (keywords[j] != NULL) {
+        prev_sep = 0;
+        continue;
+      }
+    }
+
     prev_sep = is_separator(c);
     i++;
   }
```

首先在函数顶部让 `keywords` 作为 `E.syntax->keywords` 的别名，因为后面会频繁用到，而且代码相当密集。

关键字前后都需要有分隔符，否则 `avoid`、`voided` 或 `avoidable` 里的 `void` 也会被当成关键字高亮，这显然是个需要……绕开的问题。

所以先检查 `prev_sep`，确保关键字之前是分隔符，再遍历所有可能的关键字。对每个关键字，把长度存进 `klen`，把是否属于第二类关键字存进 `kw2`，若是第二类就把 `klen` 减 1，去掉多余的 `|` 字符。

然后用 `strncmp()` 检查当前文本位置是否正好是该关键字，*并且*检查关键字后面是否跟着分隔符。由于 `\0` 也算分隔符，所以关键字恰好在行尾时也能成立。

如果全部通过，就说明找到了要高亮的关键字。用 `memset()` 一次性高亮整个关键字，根据 `kw2` 决定用 `HL_KEYWORD1` 还是 `HL_KEYWORD2`；然后递增 `i` 跳过整个关键字。这里用 `break` 而不是 `continue`，因为正处于内层循环，必须先跳出它再继续外层循环。因此在 `for` 循环之后，我们检查循环是否因到达终止的 `NULL` 而正常结束，若不是（即提前 break 了）就 `continue`。

## 不可打印字符

在攻克多行注释之前，先从 `editorUpdateSyntax()` 稍作休息。

我们要用更友好的方式显示不可打印字符。目前不可打印字符会彻底扰乱编辑器的渲染。试着运行 `kilo` 并把可执行文件自身传给它当参数，也就是用 `kilo` 打开 `kilo` 可执行文件，再移动光标、输入字符，场面可不怎么好看：每次按键终端都会「叮」一声，因为响铃字符（`7`）被打印了出来；代码里包含终端转义序列的字符串被当成真正的转义序列打印出来，因为它们在原始可执行文件中就是那样存储的。

为避免这些，我们把不可打印字符翻译成可打印字符：字母控制字符（<kbd>Ctrl-A</kbd> = `1`、<kbd>Ctrl-B</kbd> = `2`、……、<kbd>Ctrl-Z</kbd> = `26`）渲染成大写字母 `A` 到 `Z`；`0` 字节也按控制字符处理，<kbd>Ctrl-@</kbd> = `0`，所以渲染成 `@`；其他不可打印字符一律渲染成问号（`?`）。为了与对应的可打印字符区分，用反色（白底黑字）渲染它们。

**步骤 175：`nonprintables`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -729,7 +729,12 @@ void editorDrawRows(struct abuf *ab) {
       int current_color = -1;
       int j;
       for (j = 0; j < len; j++) {
-        if (hl[j] == HL_NORMAL) {
+        if (iscntrl(c[j])) {
+          char sym = (c[j] <= 26) ? '@' + c[j] : '?';
+          abAppend(ab, "\x1b[7m", 4);
+          abAppend(ab, &sym, 1);
+          abAppend(ab, "\x1b[m", 3);
+        } else if (hl[j] == HL_NORMAL) {
           if (current_color != -1) {
             abAppend(ab, "\x1b[39m", 5);
             current_color = -1;
```

用 `iscntrl()` 检查当前字符是否是控制字符。若是，就给它加上 `'@'` 的值翻译成可打印字符（ASCII 中大写字母排在 `@` 之后），不在字母范围内的就用 `'?'`。

然后在打印翻译后的符号前，用 `<esc>[7m` 切换到反色，再用 `<esc>[m` 关闭反色。

遗憾的是 `<esc>[m` 会关闭*所有*文本格式，包括颜色，所以之后再打印当前颜色对应的转义序列。

**步骤 176：`nonprintables-fix-color`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -734,6 +734,11 @@ void editorDrawRows(struct abuf *ab) {
           abAppend(ab, "\x1b[7m", 4);
           abAppend(ab, &sym, 1);
           abAppend(ab, "\x1b[m", 3);
+          if (current_color != -1) {
+            char buf[16];
+            int clen = snprintf(buf, sizeof(buf), "\x1b[%dm", current_color);
+            abAppend(ab, buf, clen);
+          }
         } else if (hl[j] == HL_NORMAL) {
           if (current_color != -1) {
             abAppend(ab, "\x1b[39m", 5);
```

可以按 <kbd>Ctrl-A</kbd>、<kbd>Ctrl-B</kbd> 等把控制字符插进字符串或注释里，测试不可打印字符的着色效果：它们应该与周围字符同色，只是反色显示。

## 彩色的多行注释

好，最后一个要实现的功能：多行注释高亮。先往 `editorHighlight` 枚举加 `HL_MLCOMMENT`。

**步骤 177：`hl-multiline-comments`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -41,6 +41,7 @@ enum editorKey {
 enum editorHighlight {
   HL_NORMAL = 0,
   HL_COMMENT,
+  HL_MLCOMMENT,
   HL_KEYWORD1,
   HL_KEYWORD2,
   HL_STRING,
@@ -320,7 +321,8 @@ void editorUpdateSyntax(erow *row) {
 
 int editorSyntaxToColor(int hl) {
   switch (hl) {
-    case HL_COMMENT: return 36;
+    case HL_COMMENT:
+    case HL_MLCOMMENT: return 36;
     case HL_KEYWORD1: return 33;
     case HL_KEYWORD2: return 32;
     case HL_STRING: return 35;
```

多行注释与单行注释用同一种颜色（青色）高亮。

现在往 `editorSyntax` 加两个字符串：`multiline_comment_start` 和 `multiline_comment_end`，C 语言中分别是 `"/*"` 和 `"*/"`。

**步骤 178：`mcs-mce`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -59,6 +59,8 @@ struct editorSyntax {
   char **filematch;
   char **keywords;
   char *singleline_comment_start;
+  char *multiline_comment_start;
+  char *multiline_comment_end;
   int flags;
 };
 
@@ -105,7 +107,7 @@ struct editorSyntax HLDB[] = {
     "c",
     C_HL_extensions,
     C_HL_keywords,
-    "//",
+    "//", "/*", "*/",
     HL_HIGHLIGHT_NUMBERS | HL_HIGHLIGHT_STRINGS
   },
 };
```

再次打开 `editorUpdateSyntax()`，加上与单行注释的 `scs` 类似的 `mcs`、`mce` 别名，以及 `mcs_len`、`mce_len`。

**步骤 179：`mcs-mce-len`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -247,7 +247,12 @@ void editorUpdateSyntax(erow *row) {
   char **keywords = E.syntax->keywords;
 
   char *scs = E.syntax->singleline_comment_start;
+  char *mcs = E.syntax->multiline_comment_start;
+  char *mce = E.syntax->multiline_comment_end;
+
   int scs_len = scs ? strlen(scs) : 0;
+  int mcs_len = mcs ? strlen(mcs) : 0;
+  int mce_len = mce ? strlen(mce) : 0;
 
   int prev_sep = 1;
   int in_string = 0;
```

接下来是高亮代码，暂时先不考虑跨行。

**步骤 180：`syntax-mlcomment`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -256,6 +256,7 @@ void editorUpdateSyntax(erow *row) {
 
   int prev_sep = 1;
   int in_string = 0;
+  int in_comment = 0;
 
   int i = 0;
   while (i < row->rsize) {
@@ -269,6 +270,27 @@ void editorUpdateSyntax(erow *row) {
       }
     }
 
+    if (mcs_len && mce_len && !in_string) {
+      if (in_comment) {
+        row->hl[i] = HL_MLCOMMENT;
+        if (!strncmp(&row->render[i], mce, mce_len)) {
+          memset(&row->hl[i], HL_MLCOMMENT, mce_len);
+          i += mce_len;
+          in_comment = 0;
+          prev_sep = 1;
+          continue;
+        } else {
+          i++;
+          continue;
+        }
+      } else if (!strncmp(&row->render[i], mcs, mcs_len)) {
+        memset(&row->hl[i], HL_MLCOMMENT, mcs_len);
+        i += mcs_len;
+        in_comment = 1;
+        continue;
+      }
+    }
+
     if (E.syntax->flags & HL_HIGHLIGHT_STRINGS) {
       if (in_string) {
         row->hl[i] = HL_STRING;
```

首先加一个 `in_comment` 布尔变量，记录当前是否处于多行注释中（单行注释不用这个变量）。

进入 `while` 循环后，要求 `mcs` 和 `mce` 都是非 `NULL` 且长度大于 `0` 的字符串，才开启多行注释高亮；同时还要确认不在字符串中，因为大多数语言里字符串中的 `/*` 并不开启注释。好吧，我索性说死：*所有*语言都是如此。

如果当前在多行注释中，就可以放心地把当前字符高亮为 `HL_MLCOMMENT`；然后用 `strncmp()` 和 `mce` 检查是否到了多行注释末尾，若是就用 `memset()` 把整个 `mce` 字符串高亮为 `HL_MLCOMMENT` 并消费掉；若不是注释末尾，就只消费已经高亮的当前字符。

如果当前不在多行注释中，就用 `strncmp()` 和 `mcs` 检查是否到了多行注释开头，若是就用 `memset()` 把整个 `mcs` 字符串高亮为 `HL_MLCOMMENT`，把 `in_comment` 设为真，并消费整个 `mcs` 字符串。

现在修正多行注释带来的一个麻烦：多行注释内部不应识别单行注释。

**步骤 181：`slcomment-within-mlcomment`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -263,7 +263,7 @@ void editorUpdateSyntax(erow *row) {
     char c = row->render[i];
     unsigned char prev_hl = (i > 0) ? row->hl[i - 1] : HL_NORMAL;
 
-    if (scs_len && !in_string) {
+    if (scs_len && !in_string && !in_comment) {
       if (!strncmp(&row->render[i], scs, scs_len)) {
         memset(&row->hl[i], HL_COMMENT, row->rsize - i);
         break;
```

接下来处理真正跨越多行的多行注释高亮。为此需要知道上一行是否处在一个尚未闭合的多行注释中。往 `erow` 结构体加一个 `hl_open_comment` 布尔变量，同时加一个 `idx` 整数变量，让每个 `erow` 知道自己在文件中的索引，这样每一行都能查看上一行的 `hl_open_comment` 值。

**步骤 182：`idx-and-hloc`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -65,11 +65,13 @@ struct editorSyntax {
 };
 
 typedef struct erow {
+  int idx;
   int size;
   int rsize;
   char *chars;
   char *render;
   unsigned char *hl;
+  int hl_open_comment;
 } erow;
 
 struct editorConfig {
@@ -444,6 +446,8 @@ void editorInsertRow(int at, char *s, size_t len) {
   E.row = realloc(E.row, sizeof(erow) * (E.numrows + 1));
   memmove(&E.row[at + 1], &E.row[at], sizeof(erow) * (E.numrows - at));
 
+  E.row[at].idx = at;
+
   E.row[at].size = len;
   E.row[at].chars = malloc(len + 1);
   memcpy(E.row[at].chars, s, len);
@@ -452,6 +456,7 @@ void editorInsertRow(int at, char *s, size_t len) {
   E.row[at].rsize = 0;
   E.row[at].render = NULL;
   E.row[at].hl = NULL;
+  E.row[at].hl_open_comment = 0;
   editorUpdateRow(&E.row[at]);
 
   E.numrows++;
```

在插入行时把 `idx` 初始化为该行在文件中的索引。务必在文件中插入或删除行时更新每一行的 `idx`。

**步骤 183：`update-idx`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -445,6 +445,7 @@ void editorInsertRow(int at, char *s, size_t len) {
 
   E.row = realloc(E.row, sizeof(erow) * (E.numrows + 1));
   memmove(&E.row[at + 1], &E.row[at], sizeof(erow) * (E.numrows - at));
+  for (int j = at + 1; j <= E.numrows; j++) E.row[j].idx++;
 
   E.row[at].idx = at;
 
@@ -473,6 +474,7 @@ void editorDelRow(int at) {
   if (at < 0 || at >= E.numrows) return;
   editorFreeRow(&E.row[at]);
   memmove(&E.row[at], &E.row[at + 1], sizeof(erow) * (E.numrows - at - 1));
+  for (int j = at; j < E.numrows - 1; j++) E.row[j].idx--;
   E.numrows--;
   E.dirty++;
 }
```

这些 `for` 循环负责更新因插入或删除操作而位移的每一行的索引。

现在，最后一步。

**步骤 184：`propagate-highlight`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -258,7 +258,7 @@ void editorUpdateSyntax(erow *row) {
 
   int prev_sep = 1;
   int in_string = 0;
-  int in_comment = 0;
+  int in_comment = (row->idx > 0 && E.row[row->idx - 1].hl_open_comment);
 
   int i = 0;
   while (i < row->rsize) {
@@ -348,6 +348,11 @@ void editorUpdateSyntax(erow *row) {
     prev_sep = is_separator(c);
     i++;
   }
+
+  int changed = (row->hl_open_comment != in_comment);
+  row->hl_open_comment = in_comment;
+  if (changed && row->idx + 1 < E.numrows)
+    editorUpdateSyntax(&E.row[row->idx + 1]);
 }
 
 int editorSyntaxToColor(int hl) {
```

在 `editorUpdateSyntax()` 顶部附近，如果上一行有未闭合的多行注释，就把 `in_comment` 初始化为真；此时当前行一开始就会按多行注释高亮。

在 `editorUpdateSyntax()` 末尾，把当前行的 `hl_open_comment` 设为处理完整行后 `in_comment` 的最终状态，从而表明这一行结束时是否仍处于未闭合的多行注释中。

然后还要考虑更新文件中后续行的语法。到目前为止，我们只会在用户改动某一行时更新那一行的语法；但有了多行注释，用户改一行就可能把整个文件注释掉。所以看起来需要更新当前行之后所有行的语法。不过我们知道，如果当前行的 `hl_open_comment` 没变，下一行的高亮就不会变。因此只在 `hl_open_comment` 发生变化时才对下一行调用 `editorUpdateSyntax()`（且文件中确有下一行）。由于 `editorUpdateSyntax()` 会不断对下一行递归调用自己，改动会一直向后传播，直到某一行没有变化，此时就可以确定它之后的所有行也不会变化。

## 大功告成

就这样！我们的文本编辑器完成了。在[附录](/posts/kilo-tutorial-part-08/)中，你可以找到一些自行扩展编辑器功能的思路。

[← 上一篇](/posts/kilo-tutorial-part-06/) | [目录](/posts/kilo-tutorial/) | [下一篇 →](/posts/kilo-tutorial-part-08/)
