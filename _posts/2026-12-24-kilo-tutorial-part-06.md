---
title: 构建你自己的文本编辑器：第 6 章 - 搜索
date: 2026-12-24
categories: [build-your-own-x]
tags: [构建你自己的文本编辑器]
toc: true
description: 《构建你自己的文本编辑器》系列第 6/8 章：搜索。用 C 语言分 184 步从零构建文本编辑器，译自 antirez 的 kilo。
---
> 本文是《构建你自己的文本编辑器》系列第 6/8 章，译自 [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) [返回目录](/posts/kilo-tutorial/)

# 搜索

我们用 `editorPrompt()` 实现一个最简单的搜索功能：用户输入搜索词并按 <kbd>Enter</kbd> 后，遍历文件所有行，若某行包含该搜索词，就把光标移到匹配处。

**步骤 131：`basic-search`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -390,6 +390,27 @@ void editorSave() {
   editorSetStatusMessage("Can't save! I/O error: %s", strerror(errno));
 }
 
+/*** find ***/
+
+void editorFind() {
+  char *query = editorPrompt("Search: %s (ESC to cancel)");
+  if (query == NULL) return;
+
+  int i;
+  for (i = 0; i < E.numrows; i++) {
+    erow *row = &E.row[i];
+    char *match = strstr(row->render, query);
+    if (match) {
+      E.cy = i;
+      E.cx = match - row->render;
+      E.rowoff = E.numrows;
+      break;
+    }
+  }
+
+  free(query);
+}
+
 /*** append buffer ***/
 
 struct abuf {
```

`strstr()` 来自 `<string.h>`。

如果用户按 <kbd>Escape</kbd> 取消了输入提示，`editorPrompt()` 会返回 `NULL`，我们便中止搜索。

否则遍历文件的所有行，用 `strstr()` 检查 `query` 是否是当前行的子串：没有匹配时返回 `NULL`，否则返回指向匹配子串的指针。要把它转换成可赋给 `E.cx` 的索引，只需用 `match` 指针减去 `row->render` 指针，因为 `match` 指向的是 `row->render` 字符串内部。最后把 `E.rowoff` 设成滚动到文件最底部，这样下次刷新屏幕时 `editorScroll()` 会向上滚动，使匹配行恰好位于屏幕最顶部。这样用户不用满屏找光标跳到了哪里、匹配行在哪儿。

不过这里有个问题。发现刚才做错了什么吗？我们把一个 `render` 索引赋给了 `E.cx`，但 `E.cx` 是 `chars` 的索引。如果匹配位置左侧有制表符，光标就会落在错误的位置。在赋给 `E.cx` 之前，得先把 `render` 索引转换成 `chars` 索引。我们创建一个 `editorRowRxToCx()` 函数，它与[第 4 章](/posts/kilo-tutorial-part-04/#tabs-and-the-cursor)写的 `editorRowCxToRx()` 方向相反，但包含很多相同的代码。

**步骤 132：`rx-to-cx`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -196,6 +196,19 @@ int editorRowCxToRx(erow *row, int cx) {
   return rx;
 }
 
+int editorRowRxToCx(erow *row, int rx) {
+  int cur_rx = 0;
+  int cx;
+  for (cx = 0; cx < row->size; cx++) {
+    if (row->chars[cx] == '\t')
+      cur_rx += (KILO_TAB_STOP - 1) - (cur_rx % KILO_TAB_STOP);
+    cur_rx++;
+
+    if (cur_rx > rx) return cx;
+  }
+  return cx;
+}
+
 void editorUpdateRow(erow *row) {
   int tabs = 0;
   int j;
```

要把 `rx` 转换成 `cx`，做法与反向转换几乎一样：遍历 `chars` 字符串，一边走一边计算当前的 `rx` 值（`cur_rx`）。只不过不是在到达某个 `cx` 时停下并返回 `cur_rx`，而是在 `cur_rx` 达到给定的 `rx` 时停下并返回 `cx`。

最末尾的那条 `return` 只是防备调用方传入越界的 `rx`，正常不该发生；`for` 循环里的 `return` 应该能处理所有作为 `render` 有效索引的 `rx`。

现在调用 `editorRowRxToCx()`，把匹配到的索引转换成 `chars` 索引再赋给 `E.cx`。

**步骤 133：`use-rx-to-cx`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -415,7 +415,7 @@ void editorFind() {
     char *match = strstr(row->render, query);
     if (match) {
       E.cy = i;
-      E.cx = match - row->render;
+      E.cx = editorRowRxToCx(row, match - row->render);
       E.rowoff = E.numrows;
       break;
     }
```

最后把 <kbd>Ctrl-F</kbd> 映射到 `editorFind()` 函数，并把它加进 `main()` 中设置的帮助信息。

**步骤 134：`ctrl-f`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -672,6 +672,10 @@ void editorProcessKeypress() {
         E.cx = E.row[E.cy].size;
       break;
 
+    case CTRL_KEY('f'):
+      editorFind();
+      break;
+
     case BACKSPACE:
     case CTRL_KEY('h'):
     case DEL_KEY:
@@ -740,7 +744,8 @@ int main(int argc, char *argv[]) {
     editorOpen(argv[1]);
   }
 
-  editorSetStatusMessage("HELP: Ctrl-S = save | Ctrl-Q = quit");
+  editorSetStatusMessage(
+    "HELP: Ctrl-S = save | Ctrl-Q = quit | Ctrl-F = find");
 
   while (1) {
     editorRefreshScreen();
```

## 增量搜索

现在把搜索功能做得更漂亮些：支持增量搜索，也就是用户输入搜索词时，每按一次键就搜索一次文件。

为此，我们让 `editorPrompt()` 接受一个回调函数作为参数，每次按键后调用它，传入用户当前输入的搜索词以及刚按下的键。

**步骤 135：`prompt-callback`**（无法编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -69,7 +69,7 @@ struct editorConfig E;
 
 void editorSetStatusMessage(const char *fmt, ...);
 void editorRefreshScreen();
-char *editorPrompt(char *prompt);
+char *editorPrompt(char *prompt, void (*callback)(char *, int));
 
 /*** terminal ***/
 
@@ -564,7 +564,7 @@ void editorSetStatusMessage(const char *fmt, ...) {
 
 /*** input ***/
 
-char *editorPrompt(char *prompt) {
+char *editorPrompt(char *prompt, void (*callback)(char *, int)) {
   size_t bufsize = 128;
   char *buf = malloc(bufsize);
 
@@ -580,11 +580,13 @@ char *editorPrompt(char *prompt) {
       if (buflen != 0) buf[--buflen] = '\0';
     } else if (c == '\x1b') {
       editorSetStatusMessage("");
+      if (callback) callback(buf, c);
       free(buf);
       return NULL;
     } else if (c == '\r') {
       if (buflen != 0) {
         editorSetStatusMessage("");
+        if (callback) callback(buf, c);
         return buf;
       }
     } else if (!iscntrl(c) && c < 128) {
@@ -595,6 +597,8 @@ char *editorPrompt(char *prompt) {
       buf[buflen++] = c;
       buf[buflen] = '\0';
     }
+
+    if (callback) callback(buf, c);
   }
 }
 
```

这些 `if` 语句允许调用方给回调传 `NULL`，也就是不使用回调。提示用户输入文件名时就是这种情况，所以那里给 `editorPrompt()` 传 `NULL`。暂时也在 `editorFind()` 里给 `editorPrompt()` 传 `NULL`，好让代码先编译通过。

**步骤 136：`null-callback`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -375,7 +375,7 @@ void editorOpen(char *filename) {
 
 void editorSave() {
   if (E.filename == NULL) {
-    E.filename = editorPrompt("Save as: %s (ESC to cancel)");
+    E.filename = editorPrompt("Save as: %s (ESC to cancel)", NULL);
     if (E.filename == NULL) {
       editorSetStatusMessage("Save aborted");
       return;
@@ -406,7 +406,7 @@ void editorSave() {
 /*** find ***/
 
 void editorFind() {
-  char *query = editorPrompt("Search: %s (ESC to cancel)");
+  char *query = editorPrompt("Search: %s (ESC to cancel)", NULL);
   if (query == NULL) return;
 
   int i;
```

现在把实际执行搜索的代码从 `editorFind()` 移到 `editorFindCallback()` 中。显然，它就是我们要传给 `editorPrompt()` 的回调函数。

**步骤 137：`incremental-search`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -405,9 +405,10 @@ void editorSave() {
 
 /*** find ***/
 
-void editorFind() {
-  char *query = editorPrompt("Search: %s (ESC to cancel)", NULL);
-  if (query == NULL) return;
+void editorFindCallback(char *query, int key) {
+  if (key == '\r' || key == '\x1b') {
+    return;
+  }
 
   int i;
   for (i = 0; i < E.numrows; i++) {
@@ -420,8 +421,14 @@ void editorFind() {
       break;
     }
   }
+}
 
-  free(query);
+void editorFind() {
+  char *query = editorPrompt("Search: %s (ESC to cancel)", editorFindCallback);
+
+  if (query) {
+    free(query);
+  }
 }
 
 /*** append buffer ***/
```

在回调里，如果用户按了 <kbd>Enter</kbd> 或 <kbd>Escape</kbd>，说明要离开搜索模式，就立刻 `return`，不再执行搜索；否则在其他任意按键后，都对当前的 `query` 字符串重新搜索一次。

就这么简单，增量搜索已经实现了。

## 取消搜索时恢复光标位置

用户按 <kbd>Escape</kbd> 取消搜索时，我们希望光标回到开始搜索前的位置。为此要保存他们的光标位置和滚动位置，并在搜索取消后恢复。

**步骤 138：`restore-cursor`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -424,10 +424,20 @@ void editorFindCallback(char *query, int key) {
 }
 
 void editorFind() {
+  int saved_cx = E.cx;
+  int saved_cy = E.cy;
+  int saved_coloff = E.coloff;
+  int saved_rowoff = E.rowoff;
+
   char *query = editorPrompt("Search: %s (ESC to cancel)", editorFindCallback);
 
   if (query) {
     free(query);
+  } else {
+    E.cx = saved_cx;
+    E.cy = saved_cy;
+    E.coloff = saved_coloff;
+    E.rowoff = saved_rowoff;
   }
 }
 
```

如果 `query` 为 `NULL`，说明他们按了 <kbd>Escape</kbd>，此时就恢复保存的值。

## 向前和向后搜索

最后一个想加的功能是让用户用方向键跳到文件中的下一个或上一个匹配项：<kbd>↑</kbd> 和 <kbd>←</kbd> 跳到上一个匹配，<kbd>↓</kbd> 和 <kbd>→</kbd> 跳到下一个匹配。

我们用回调中的两个静态变量实现：`last_match` 保存上一次匹配所在行的索引，没有匹配过时为 `-1`；`direction` 保存搜索方向，`1` 表示向前，`-1` 表示向后。

**步骤 139：`callback-statics`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -406,8 +406,20 @@ void editorSave() {
 /*** find ***/
 
 void editorFindCallback(char *query, int key) {
+  static int last_match = -1;
+  static int direction = 1;
+
   if (key == '\r' || key == '\x1b') {
+    last_match = -1;
+    direction = 1;
     return;
+  } else if (key == ARROW_RIGHT || key == ARROW_DOWN) {
+    direction = 1;
+  } else if (key == ARROW_LEFT || key == ARROW_UP) {
+    direction = -1;
+  } else {
+    last_match = -1;
+    direction = 1;
   }
 
   int i;
```

可以看到，除非按了方向键，我们始终把 `last_match` 重置为 `-1`，因此只有按方向键时才会前进到下一个或上一个匹配项。也可以看到，除非按了 <kbd>←</kbd> 或 <kbd>↑</kbd>，始终把 `direction` 设为 `1`，也就是说默认总是向前搜索，除非用户明确要求从上次匹配处向后搜索。

如果 `key` 是 `'\r'`（<kbd>Enter</kbd>）或 `'\x1b'`（<kbd>Escape</kbd>），说明即将离开搜索模式，于是把 `last_match` 和 `direction` 重置为初始值，为下一次搜索做好准备。

变量都设置好了，现在来用它们。

**步骤 140：`search-arrows`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -422,12 +422,19 @@ void editorFindCallback(char *query, int key) {
     direction = 1;
   }
 
+  if (last_match == -1) direction = 1;
+  int current = last_match;
   int i;
   for (i = 0; i < E.numrows; i++) {
-    erow *row = &E.row[i];
+    current += direction;
+    if (current == -1) current = E.numrows - 1;
+    else if (current == E.numrows) current = 0;
+
+    erow *row = &E.row[current];
     char *match = strstr(row->render, query);
     if (match) {
-      E.cy = i;
+      last_match = current;
+      E.cy = current;
       E.cx = editorRowRxToCx(row, match - row->render);
       E.rowoff = E.numrows;
       break;
```

`current` 是当前正在搜索的行索引。如果有上一次匹配，就从它的下一行（或向前搜索时的上一行）开始；如果没有上一次匹配，就从文件顶部开始向前搜索，找到第一个匹配。

`if ... else if` 让 `current` 从文件末尾绕回开头，或反过来，从而实现搜索到文件末尾后「回绕」到顶部（或底部）继续查找。

找到匹配时，把 `last_match` 设为 `current`，这样用户再按方向键时，就能从该位置继续搜索。

最后别忘了更新提示文本，告诉用户可以使用方向键。

**步骤 141：`search-arrows-help`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -448,7 +448,8 @@ void editorFind() {
   int saved_coloff = E.coloff;
   int saved_rowoff = E.rowoff;
 
-  char *query = editorPrompt("Search: %s (ESC to cancel)", editorFindCallback);
+  char *query = editorPrompt("Search: %s (Use ESC/Arrows/Enter)",
+                             editorFindCallback);
 
   if (query) {
     free(query);
```

在[下一章](/posts/kilo-tutorial-part-07/)中，我们将实现语法高亮和文件类型识别，完成这个文本编辑器。

[← 上一篇](/posts/kilo-tutorial-part-05/) | [目录](/posts/kilo-tutorial/) | [下一篇 →](/posts/kilo-tutorial-part-07/)
