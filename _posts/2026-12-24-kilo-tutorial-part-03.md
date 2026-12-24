---
title: 构建你自己的文本编辑器：第 3 章 - 原始输入与输出
date: 2026-12-24
categories: [build-your-own-x]
tags: [构建你自己的文本编辑器]
toc: true
description: 《构建你自己的文本编辑器》系列第 3/8 章：原始输入与输出。用 C 语言分 184 步从零构建文本编辑器，译自 antirez 的 kilo。
---
> 本文是《构建你自己的文本编辑器》系列第 3/8 章，译自 [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) [返回目录](/posts/kilo-tutorial/)

# 原始输入与输出

## 按 <kbd>Ctrl-Q</kbd> 退出

上一章我们看到，<kbd>Ctrl</kbd> 键与字母键组合后似乎映射为字节 1–26。我们可以利用这一点来检测 <kbd>Ctrl</kbd> 组合键，并把它映射到编辑器中的不同操作。先把 <kbd>Ctrl-Q</kbd> 映射到退出操作。

**步骤 20：`ctrl-q`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -7,6 +7,10 @@
 #include <termios.h>
 #include <unistd.h>
 
+/*** defines ***/
+
+#define CTRL_KEY(k) ((k) & 0x1f)
+
 /*** data ***/
 
 struct termios orig_termios;
@@ -51,7 +55,7 @@ int main() {
     } else {
       printf("%d ('%c')\r\n", c, c);
     }
-    if (c == 'q') break;
+    if (c == CTRL_KEY('q')) break;
   }
 
   return 0;
```

`CTRL_KEY` 宏把一个字符与二进制值 `00011111` 按位与。（在 C 中通常用十六进制来指定位掩码，因为 C 没有二进制字面量，而且一旦习惯之后，十六进制更简洁易读。）换句话说，它把字符的高 3 位设为 `0`。这与 <kbd>Ctrl</kbd> 键在终端里的行为如出一辙：无论你按哪个键与 <kbd>Ctrl</kbd> 组合，它都会去掉第 5、6 位后再发送出去。（按惯例，位编号从 0 开始。）ASCII 字符集看起来就是特意这样设计的（同样地，设置或清除第 5 位可以在小写与大写之间切换）。

## 重构键盘输入

我们做一个函数负责底层按键读取，再做另一个函数负责把按键映射到编辑器操作。同时从现在起不再打印按键。

**步骤 21：`refactor-input`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -42,20 +42,34 @@ void enableRawMode() {
   if (tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw) == -1) die("tcsetattr");
 }
 
+char editorReadKey() {
+  int nread;
+  char c;
+  while ((nread = read(STDIN_FILENO, &c, 1)) != 1) {
+    if (nread == -1 && errno != EAGAIN) die("read");
+  }
+  return c;
+}
+
+/*** input ***/
+
+void editorProcessKeypress() {
+  char c = editorReadKey();
+
+  switch (c) {
+    case CTRL_KEY('q'):
+      exit(0);
+      break;
+  }
+}
+
 /*** init ***/
 
 int main() {
   enableRawMode();
 
   while (1) {
-    char c = '\0';
-    if (read(STDIN_FILENO, &c, 1) == -1 && errno != EAGAIN) die("read");
-    if (iscntrl(c)) {
-      printf("%d\r\n", c);
-    } else {
-      printf("%d ('%c')\r\n", c, c);
-    }
-    if (c == CTRL_KEY('q')) break;
+    editorProcessKeypress();
   }
 
   return 0;
```

`editorReadKey()` 的职责是等待一次按键并返回它。之后我们会扩展这个函数来处理转义序列，也就是读取多个字节来表示一次按键，方向键就是这种情况。

`editorProcessKeypress()` 等待一次按键，然后处理它。之后它会把各种 <kbd>Ctrl</kbd> 组合键和其他特殊键映射到不同的编辑器功能，并把字母数字键及其他可打印键的字符插入到正在编辑的文本中。

注意 `editorReadKey()` 属于 `/*** terminal ***/` 分段，因为它处理底层终端输入；而 `editorProcessKeypress()` 属于新的 `/*** input ***/` 分段，因为它处理的是更高层级的「按键到编辑器功能」映射。

现在 `main()` 大大简化了，我们也会尽量保持这样。

## 清屏

每次按键之后，我们都要把编辑器的用户界面渲染到屏幕上。先从单纯的清屏开始。

**步骤 22：`clear-screen`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -51,6 +51,12 @@ char editorReadKey() {
   return c;
 }
 
+/*** output ***/
+
+void editorRefreshScreen() {
+  write(STDOUT_FILENO, "\x1b[2J", 4);
+}
+
 /*** input ***/
 
 void editorProcessKeypress() {
@@ -69,6 +75,7 @@ int main() {
   enableRawMode();
 
   while (1) {
+    editorRefreshScreen();
     editorProcessKeypress();
   }
 
```

`write()` 和 `STDOUT_FILENO` 来自 `<unistd.h>`。

`write()` 调用里的 `4` 表示要向终端写出 `4` 个字节。第一个字节是 `\x1b`，即转义字符，十进制为 `27`。（记住 `\x1b`，后面会经常用到。）另外三个字节是 `[2J`。

我们正在向终端写入一个*转义序列（escape sequence）*。转义序列总是以转义字符（`27`）开头，后跟一个 `[` 字符。转义序列指示终端完成各种文本格式化任务，例如给文本着色、移动光标、清除屏幕的某一部分。

我们使用的 `J` 命令是[擦除显示（Erase In Display）](https://vt100.net/docs/vt100-ug/chapter3.html#ED)，用来清屏。转义序列命令的参数放在命令之前，这里参数是 `2`，表示清空整个屏幕。`<esc>[1J` 会清空光标位置之前的内容，`<esc>[0J` 会清空从光标到屏幕末尾的内容。另外，`0` 是 `J` 的默认参数，所以只写 `<esc>[J` 也会清空从光标到末尾的内容。

我们的文本编辑器主要使用 [VT100](https://en.wikipedia.org/wiki/VT100) 转义序列，现代终端模拟器对它的支持非常广泛。各转义序列的完整说明参见 [VT100 用户指南](https://vt100.net/docs/vt100-ug/chapter3.html)。

如果想支持尽可能多的终端，可以使用 [ncurses](https://en.wikipedia.org/wiki/Ncurses) 库，它借助 [terminfo](https://en.wikipedia.org/wiki/Terminfo) 数据库来判断终端的能力，以及该终端该用哪些转义序列。

## 重新定位光标

你可能注意到 `<esc>[2J` 命令把光标留在了屏幕底部。我们把它移回左上角，好从上到下绘制编辑器界面。

**步骤 23：`cursor-home`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -55,6 +55,7 @@ char editorReadKey() {
 
 void editorRefreshScreen() {
   write(STDOUT_FILENO, "\x1b[2J", 4);
+  write(STDOUT_FILENO, "\x1b[H", 3);
 }
 
 /*** input ***/
```

这个转义序列只有 `3` 个字节，使用 `H` 命令（[光标定位 Cursor Position](https://vt100.net/docs/vt100-ug/chapter3.html#CUP)）来放置光标。`H` 命令实际接受两个参数：要定位到的行号和列号。所以如果你有一个 80×24 的终端，想把光标放到屏幕中央，可以用 `<esc>[12;40H`（多个参数用 `;` 分隔）。`H` 的两个默认参数恰好都是 `1`，因此我们可以省略它们，光标会被放到第 1 行第 1 列，相当于发送 `<esc>[1;1H`。（行和列从 `1` 开始编号，而不是 `0`。）

## 退出时清屏

程序退出时，我们来清屏并重新定位光标。如果渲染屏幕的中途发生错误，我们不希望屏幕上留下一堆垃圾，也不希望错误信息被打印在光标恰好所在的任意位置。

**步骤 24：`clean-exit`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -18,6 +18,9 @@ struct termios orig_termios;
 /*** terminal ***/
 
 void die(const char *s) {
+  write(STDOUT_FILENO, "\x1b[2J", 4);
+  write(STDOUT_FILENO, "\x1b[H", 3);
+
   perror(s);
   exit(1);
 }
@@ -65,6 +68,8 @@ void editorProcessKeypress() {
 
   switch (c) {
     case CTRL_KEY('q'):
+      write(STDOUT_FILENO, "\x1b[2J", 4);
+      write(STDOUT_FILENO, "\x1b[H", 3);
       exit(0);
       break;
   }
```

我们有两个退出点需要清屏：`die()`，以及用户按 <kbd>Ctrl-Q</kbd> 退出时。

可以用 `atexit()` 在程序退出时清屏，但那样 `die()` 打印的错误信息会在刚打印完就被擦掉。

## 波浪号

该开始绘制了。我们在屏幕左侧绘制一列波浪号（`~`），就像 [vim](https://www.vim.org/) 那样。在编辑器里，对于超出被编辑文件末尾的那些行，我们会在行首画一个波浪号。

**步骤 25：`tildes`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -56,9 +56,20 @@ char editorReadKey() {
 
 /*** output ***/
 
+void editorDrawRows() {
+  int y;
+  for (y = 0; y < 24; y++) {
+    write(STDOUT_FILENO, "~\r\n", 3);
+  }
+}
+
 void editorRefreshScreen() {
   write(STDOUT_FILENO, "\x1b[2J", 4);
   write(STDOUT_FILENO, "\x1b[H", 3);
+
+  editorDrawRows();
+
+  write(STDOUT_FILENO, "\x1b[H", 3);
 }
 
 /*** input ***/
```

`editorDrawRows()` 负责绘制正在编辑的文本缓冲区的每一行。目前它在每一行都画一个波浪号，表示该行不属于文件，不能包含文本。

我们还不知道终端的大小，所以不知道该画多少行。暂时先画 `24` 行。

绘制完成后，再发一次 `<esc>[H` 转义序列，把光标移回左上角。

## 全局状态

下一个目标是获取终端大小，这样 `editorDrawRows()` 才知道要画多少行。不过先来建立一个保存编辑器状态的全局结构体，用来存放终端的宽和高。现在先把 `orig_termios` 全局变量放进去。

**步骤 26：`global-state`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -13,7 +13,11 @@
 
 /*** data ***/
 
-struct termios orig_termios;
+struct editorConfig {
+  struct termios orig_termios;
+};
+
+struct editorConfig E;
 
 /*** terminal ***/
 
@@ -26,15 +30,15 @@ void die(const char *s) {
 }
 
 void disableRawMode() {
-  if (tcsetattr(STDIN_FILENO, TCSAFLUSH, &orig_termios) == -1)
+  if (tcsetattr(STDIN_FILENO, TCSAFLUSH, &E.orig_termios) == -1)
     die("tcsetattr");
 }
 
 void enableRawMode() {
-  if (tcgetattr(STDIN_FILENO, &orig_termios) == -1) die("tcgetattr");
+  if (tcgetattr(STDIN_FILENO, &E.orig_termios) == -1) die("tcgetattr");
   atexit(disableRawMode);
 
-  struct termios raw = orig_termios;
+  struct termios raw = E.orig_termios;
   raw.c_iflag &= ~(BRKINT | ICRNL | INPCK | ISTRIP | IXON);
   raw.c_oflag &= ~(OPOST);
   raw.c_cflag |= (CS8);
```

保存编辑器状态的全局变量叫 `E`。必须把所有 `orig_termios` 的出现都替换为 `E.orig_termios`。

## 获取窗口大小：简单办法

在大多数系统上，只需用 `TIOCGWINSZ` 请求调用 `ioctl()` 就能获取终端大小。（据我所知，它代表 **T**erminal **IOC**tl（本身是 **I**nput/**O**utput **C**on**t**ro**l** 的缩写）**G**et **WIN**dow **S**i**Z**e。）

**步骤 27：`ioctl`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -4,6 +4,7 @@
 #include <errno.h>
 #include <stdio.h>
 #include <stdlib.h>
+#include <sys/ioctl.h>
 #include <termios.h>
 #include <unistd.h>
 
@@ -58,6 +59,18 @@ char editorReadKey() {
   return c;
 }
 
+int getWindowSize(int *rows, int *cols) {
+  struct winsize ws;
+
+  if (ioctl(STDOUT_FILENO, TIOCGWINSZ, &ws) == -1 || ws.ws_col == 0) {
+    return -1;
+  } else {
+    *cols = ws.ws_col;
+    *rows = ws.ws_row;
+    return 0;
+  }
+}
+
 /*** output ***/
 
 void editorDrawRows() {
```

`ioctl()`、`TIOCGWINSZ` 和 `struct winsize` 来自 `<sys/ioctl.h>`。

成功时，`ioctl()` 会把终端的列数和行数放进给定的 `winsize` 结构体。失败时 `ioctl()` 返回 `-1`。我们还会检查返回的值是不是 `0`，因为显然那也可能是一种错误结果。如果 `ioctl()` 以任一方式失败，就让 `getWindowSize()` 返回 `-1` 表示失败；如果成功，就通过设置传入函数的 `int` 引用把值传回去。（这是在 C 中让函数返回多个值的常见做法，同时也允许用返回值表示成功或失败。）

现在把 `screenrows` 和 `screencols` 加到全局编辑器状态里，并调用 `getWindowSize()` 来填充它们。

**步骤 28：`init-editor`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -15,6 +15,8 @@
 /*** data ***/
 
 struct editorConfig {
+  int screenrows;
+  int screencols;
   struct termios orig_termios;
 };
 
@@ -105,8 +107,13 @@ void editorProcessKeypress() {
 
 /*** init ***/
 
+void initEditor() {
+  if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
+}
+
 int main() {
   enableRawMode();
+  initEditor();
 
   while (1) {
     editorRefreshScreen();
```

`initEditor()` 的职责是初始化 `E` 结构体中的所有字段。

现在可以显示正确数量的波浪号了：

**步骤 29：`screenrows`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -77,7 +77,7 @@ int getWindowSize(int *rows, int *cols) {
 
 void editorDrawRows() {
   int y;
-  for (y = 0; y < 24; y++) {
+  for (y = 0; y < E.screenrows; y++) {
     write(STDOUT_FILENO, "~\r\n", 3);
   }
 }
```

## 获取窗口大小：备选办法

`ioctl()` 并不能保证在所有系统上都能请求到窗口大小，所以我们要提供一个备选方法。

策略是：先把光标定位到屏幕右下角，再用转义序列查询光标的位置，这样就能知道屏幕上有多少行、多少列。

先把光标移到右下角。

**步骤 30：`bottom-right`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -64,7 +64,9 @@ char editorReadKey() {
 int getWindowSize(int *rows, int *cols) {
   struct winsize ws;
 
-  if (ioctl(STDOUT_FILENO, TIOCGWINSZ, &ws) == -1 || ws.ws_col == 0) {
+  if (1 || ioctl(STDOUT_FILENO, TIOCGWINSZ, &ws) == -1 || ws.ws_col == 0) {
+    if (write(STDOUT_FILENO, "\x1b[999C\x1b[999B", 12) != 12) return -1;
+    editorReadKey();
     return -1;
   } else {
     *cols = ws.ws_col;
```

从代码大概能猜到，并没有一条简单的「把光标移到右下角」命令。

我们连续发送两个转义序列。`C` 命令（[光标前进 Cursor Forward](https://vt100.net/docs/vt100-ug/chapter3.html#CUF)）把光标向右移，`B` 命令（[光标下移 Cursor Down](https://vt100.net/docs/vt100-ug/chapter3.html#CUD)）把光标向下移，参数指定移动多少格。我们用一个很大的值 `999`，应该足以确保光标到达屏幕的右边缘和下边缘。

`C` 和 `B` 命令的[文档](https://vt100.net/docs/vt100-ug/chapter3.html#CUD)明确说明光标不会越过屏幕边缘。我们不用 `<esc>[999;999H`，是因为[文档](https://vt100.net/docs/vt100-ug/chapter3.html#CUP)没有规定把光标移出屏幕时会发生什么。

注意我们在 `if` 条件前面临时加了个 `1 ||`，方便测试正在开发的这条备选分支。

由于此时 `getWindowSize()` 总是返回 `-1`（表示出错），我们调用一次 `editorReadKey()`，以便在程序调用 `die()` 清屏之前观察转义序列的结果。运行程序时，应该能看到光标停在屏幕右下角，然后按任意键，就会看到 `die()` 清屏后打印的错误信息。

接下来要获取光标位置。`n` 命令（[设备状态报告 Device Status Report](https://vt100.net/docs/vt100-ug/chapter3.html#DSR)）可以向终端查询状态信息。我们给它参数 `6` 来询问光标位置，然后从标准输入读取回复。先把标准输入里的每个字符打印出来，看看回复长什么样。

**步骤 31：`cursor-query`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -61,13 +61,30 @@ char editorReadKey() {
   return c;
 }
 
+int getCursorPosition(int *rows, int *cols) {
+  if (write(STDOUT_FILENO, "\x1b[6n", 4) != 4) return -1;
+
+  printf("\r\n");
+  char c;
+  while (read(STDIN_FILENO, &c, 1) == 1) {
+    if (iscntrl(c)) {
+      printf("%d\r\n", c);
+    } else {
+      printf("%d ('%c')\r\n", c, c);
+    }
+  }
+
+  editorReadKey();
+
+  return -1;
+}
+
 int getWindowSize(int *rows, int *cols) {
   struct winsize ws;
 
   if (1 || ioctl(STDOUT_FILENO, TIOCGWINSZ, &ws) == -1 || ws.ws_col == 0) {
     if (write(STDOUT_FILENO, "\x1b[999C\x1b[999B", 12) != 12) return -1;
-    editorReadKey();
-    return -1;
+    return getCursorPosition(rows, cols);
   } else {
     *cols = ws.ws_col;
     *rows = ws.ws_row;
```

回复本身是一个转义序列！它是转义字符（`27`），后跟 `[`，然后是真正的响应内容：`24;80R` 之类。（这个转义序列的文档叫[光标位置报告 Cursor Position Report](https://vt100.net/docs/vt100-ug/chapter3.html#CPR)。）

和之前一样，我们临时插入了一次 `editorReadKey()` 调用，以便在退出清屏前看到调试输出。

（注意：如果你用的是 **Bash on Windows**，`read()` 不会超时，你会陷入死循环。只能从外部杀掉进程，或者退出并重新打开命令提示符窗口。）

我们需要解析这个响应。不过先把它读进缓冲区，一直读字符直到遇到 `R`。

**步骤 32：`response-buffer`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -62,17 +62,19 @@ char editorReadKey() {
 }
 
 int getCursorPosition(int *rows, int *cols) {
+  char buf[32];
+  unsigned int i = 0;
+
   if (write(STDOUT_FILENO, "\x1b[6n", 4) != 4) return -1;
 
-  printf("\r\n");
-  char c;
-  while (read(STDIN_FILENO, &c, 1) == 1) {
-    if (iscntrl(c)) {
-      printf("%d\r\n", c);
-    } else {
-      printf("%d ('%c')\r\n", c, c);
-    }
+  while (i < sizeof(buf) - 1) {
+    if (read(STDIN_FILENO, &buf[i], 1) != 1) break;
+    if (buf[i] == 'R') break;
+    i++;
   }
+  buf[i] = '\0';
+
+  printf("\r\n&buf[1]: '%s'\r\n", &buf[1]);
 
   editorReadKey();
 
```

打印缓冲区内容时，我们不想打印 `'\x1b'` 字符，因为终端会把它当成转义序列而不显示出来。所以传给 `printf()` 的是 `&buf[1]`，跳过 `buf` 的第一个字符。`printf()` 要求字符串以 `0` 字节结尾，因此我们确保给 `buf` 的最后一个字节赋 `'\0'`。

运行程序时，你会看到 `buf` 里的响应形如 `<esc>[24;80`。用 `sscanf()` 把其中的两个数字解析出来：

**步骤 33：`parse-response`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -74,11 +74,10 @@ int getCursorPosition(int *rows, int *cols) {
   }
   buf[i] = '\0';
 
-  printf("\r\n&buf[1]: '%s'\r\n", &buf[1]);
+  if (buf[0] != '\x1b' || buf[1] != '[') return -1;
+  if (sscanf(&buf[2], "%d;%d", rows, cols) != 2) return -1;
 
-  editorReadKey();
-
-  return -1;
+  return 0;
 }
 
 int getWindowSize(int *rows, int *cols) {
```

`sscanf()` 来自 `<stdio.h>`。

先确认对方回复的是转义序列，然后把指向 `buf` 第 3 个字符的指针传给 `sscanf()`，跳过 `'\x1b'` 和 `'['`，也就是传入形如 `24;80` 的字符串。同时传入格式串 `%d;%d`，告诉它解析两个以 `;` 分隔的整数，并存入 `rows` 和 `cols` 变量。

获取窗口大小的备选方法至此完成。你应该能看到 `editorDrawRows()` 打印出的波浪号数量与终端高度相符。

确认可行之后，把 `if` 条件里临时加的 `1 ||` 去掉。

**步骤 34：`back-to-ioctl`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -83,7 +83,7 @@ int getCursorPosition(int *rows, int *cols) {
 int getWindowSize(int *rows, int *cols) {
   struct winsize ws;
 
-  if (1 || ioctl(STDOUT_FILENO, TIOCGWINSZ, &ws) == -1 || ws.ws_col == 0) {
+  if (ioctl(STDOUT_FILENO, TIOCGWINSZ, &ws) == -1 || ws.ws_col == 0) {
     if (write(STDOUT_FILENO, "\x1b[999C\x1b[999B", 12) != 12) return -1;
     return getCursorPosition(rows, cols);
   } else {
```

## 最后一行

也许你注意到屏幕最后一行好像没有波浪号。这是代码里的一个小 bug：打印最后一个波浪号时，我们和其他行一样打印了 `"\r\n"`，这会让终端滚动，为新的空行腾出空间。打印 `"\r\n"` 时把最后一行作为例外处理。

**步骤 35：`last-line`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -98,7 +98,11 @@ int getWindowSize(int *rows, int *cols) {
 void editorDrawRows() {
   int y;
   for (y = 0; y < E.screenrows; y++) {
-    write(STDOUT_FILENO, "~\r\n", 3);
+    write(STDOUT_FILENO, "~", 1);
+
+    if (y < E.screenrows - 1) {
+      write(STDOUT_FILENO, "\r\n", 2);
+    }
   }
 }
 
```

## 追加缓冲区

每次刷新屏幕都进行一大堆小 `write()` 并不是好主意，最好做一次大的 `write()`，让整屏一次更新完毕。否则各次 `write()` 之间可能出现难以预料的小停顿，造成恼人的闪烁。

我们想把所有 `write()` 调用替换成：先把字符串追加到一个缓冲区，最后再 `write()` 这个缓冲区。可惜 C 没有动态字符串，所以我们要自己造一个只支持「追加」这一种操作的动态字符串类型。

先新建一个 `/*** append buffer ***/` 分段，在其下定义 `abuf` 结构体。

**步骤 36：`abuf-struct`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -93,6 +93,15 @@ int getWindowSize(int *rows, int *cols) {
   }
 }
 
+/*** append buffer ***/
+
+struct abuf {
+  char *b;
+  int len;
+};
+
+#define ABUF_INIT {NULL, 0}
+
 /*** output ***/
 
 void editorDrawRows() {
```

一个追加缓冲区由指向内存中缓冲区的指针和长度组成。我们定义一个 `ABUF_INIT` 常量表示空缓冲区，它相当于 `abuf` 类型的构造函数。

接下来定义 `abAppend()` 操作以及 `abFree()` 析构函数。

**步骤 37：`abuf-append`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -4,6 +4,7 @@
 #include <errno.h>
 #include <stdio.h>
 #include <stdlib.h>
+#include <string.h>
 #include <sys/ioctl.h>
 #include <termios.h>
 #include <unistd.h>
@@ -102,6 +103,19 @@ struct abuf {
 
 #define ABUF_INIT {NULL, 0}
 
+void abAppend(struct abuf *ab, const char *s, int len) {
+  char *new = realloc(ab->b, ab->len + len);
+
+  if (new == NULL) return;
+  memcpy(&new[ab->len], s, len);
+  ab->b = new;
+  ab->len += len;
+}
+
+void abFree(struct abuf *ab) {
+  free(ab->b);
+}
+
 /*** output ***/
 
 void editorDrawRows() {
```

`realloc()` 和 `free()` 来自 `<stdlib.h>`，`memcpy()` 来自 `<string.h>`。

要把字符串 `s` 追加到 `abuf`，首先要确保分配了足够的内存来容纳新字符串。我们让 `realloc()` 给出一块大小为「当前字符串长度 + 待追加字符串长度」的内存。`realloc()` 要么扩展已分配的内存块，要么负责 `free()` 当前内存块并在别处分配一块足够大的新内存。

然后用 `memcpy()` 把字符串 `s` 复制到缓冲区现有数据的末尾，并把 `abuf` 的指针和长度更新为新值。

`abFree()` 是析构函数，负责释放 `abuf` 占用的动态内存。

好了，`abuf` 类型可以投入使用了。

**步骤 38：`use-abuf`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -118,24 +118,29 @@ void abFree(struct abuf *ab) {
 
 /*** output ***/
 
-void editorDrawRows() {
+void editorDrawRows(struct abuf *ab) {
   int y;
   for (y = 0; y < E.screenrows; y++) {
-    write(STDOUT_FILENO, "~", 1);
+    abAppend(ab, "~", 1);
 
     if (y < E.screenrows - 1) {
-      write(STDOUT_FILENO, "\r\n", 2);
+      abAppend(ab, "\r\n", 2);
     }
   }
 }
 
 void editorRefreshScreen() {
-  write(STDOUT_FILENO, "\x1b[2J", 4);
-  write(STDOUT_FILENO, "\x1b[H", 3);
+  struct abuf ab = ABUF_INIT;
 
-  editorDrawRows();
+  abAppend(&ab, "\x1b[2J", 4);
+  abAppend(&ab, "\x1b[H", 3);
 
-  write(STDOUT_FILENO, "\x1b[H", 3);
+  editorDrawRows(&ab);
+
+  abAppend(&ab, "\x1b[H", 3);
+
+  write(STDOUT_FILENO, ab.b, ab.len);
+  abFree(&ab);
 }
 
 /*** input ***/
```

在 `editorRefreshScreen()` 中，我们先把 `ABUF_INIT` 赋给新变量 `ab` 来初始化，再把每一处 `write(STDOUT_FILENO, ...)` 替换为 `abAppend(&ab, ...)`。同时把 `ab` 传给 `editorDrawRows()`，让它也能使用 `abAppend()`。最后把缓冲区内容 `write()` 到标准输出，并释放 `abuf` 占用的内存。

## 重绘时隐藏光标

恼人的闪烁还有另一个可能来源，我们现在来处理。终端绘制屏幕时，光标有可能一瞬间显示在屏幕中间的某个位置。为了避免这种情况，刷新屏幕前先隐藏光标，刷新完成后立即重新显示。

**步骤 39：`hide-cursor`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -132,12 +132,14 @@ void editorDrawRows(struct abuf *ab) {
 void editorRefreshScreen() {
   struct abuf ab = ABUF_INIT;
 
+  abAppend(&ab, "\x1b[?25l", 6);
   abAppend(&ab, "\x1b[2J", 4);
   abAppend(&ab, "\x1b[H", 3);
 
   editorDrawRows(&ab);
 
   abAppend(&ab, "\x1b[H", 3);
+  abAppend(&ab, "\x1b[?25h", 6);
 
   write(STDOUT_FILENO, ab.b, ab.len);
   abFree(&ab);
```

我们用转义序列告诉终端隐藏和显示光标。`h` 和 `l` 命令（[设置模式 Set Mode](https://vt100.net/docs/vt100-ug/chapter3.html#SM)、[重置模式 Reset Mode](https://vt100.net/docs/vt100-ug/chapter3.html#RM)）用于打开和关闭各种终端特性或[「模式」](https://vt100.net/docs/vt100-ug/chapter3.html#S3.3.4)。刚链接的 VT100 用户指南里并没有记录我们用的参数 `?25`，光标隐藏/显示功能似乎出现在[后来的 VT 机型](https://vt100.net/docs/vt510-rm/DECTCEM.html)中。因此某些终端可能不支持隐藏/显示光标，但不支持的话它们只会忽略这些转义序列，在这里并无大碍。

## 逐行清除

与其在每次刷新前清空整个屏幕，不如在重绘每一行时顺手清掉那一行，这样似乎更优。我们去掉 `<esc>[2J`（清空全屏）转义序列，改为在绘制的每一行末尾加上 `<esc>[K`。

**步骤 40：`clear-line`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -123,6 +123,7 @@ void editorDrawRows(struct abuf *ab) {
   for (y = 0; y < E.screenrows; y++) {
     abAppend(ab, "~", 1);
 
+    abAppend(ab, "\x1b[K", 3);
     if (y < E.screenrows - 1) {
       abAppend(ab, "\r\n", 2);
     }
@@ -133,7 +134,6 @@ void editorRefreshScreen() {
   struct abuf ab = ABUF_INIT;
 
   abAppend(&ab, "\x1b[?25l", 6);
-  abAppend(&ab, "\x1b[2J", 4);
   abAppend(&ab, "\x1b[H", 3);
 
   editorDrawRows(&ab);
```

`K` 命令（[擦除行内 Erase In Line](https://vt100.net/docs/vt100-ug/chapter3.html#EL)）擦除当前行的一部分，其参数与 `J` 命令类似：`2` 擦除整行，`1` 擦除光标左侧的部分，`0` 擦除光标右侧的部分。`0` 是默认参数，也正是我们想要的，所以省略参数，只用 `<esc>[K`。

## 欢迎信息

或许是时候显示一条欢迎信息了。我们在屏幕约三分之一高度处显示编辑器名称和版本号。

**步骤 41：`welcome`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -11,6 +11,8 @@
 
 /*** defines ***/
 
+#define KILO_VERSION "0.0.1"
+
 #define CTRL_KEY(k) ((k) & 0x1f)
 
 /*** data ***/
@@ -121,7 +123,15 @@ void abFree(struct abuf *ab) {
 void editorDrawRows(struct abuf *ab) {
   int y;
   for (y = 0; y < E.screenrows; y++) {
-    abAppend(ab, "~", 1);
+    if (y == E.screenrows / 3) {
+      char welcome[80];
+      int welcomelen = snprintf(welcome, sizeof(welcome),
+        "Kilo editor -- version %s", KILO_VERSION);
+      if (welcomelen > E.screencols) welcomelen = E.screencols;
+      abAppend(ab, welcome, welcomelen);
+    } else {
+      abAppend(ab, "~", 1);
+    }
 
     abAppend(ab, "\x1b[K", 3);
     if (y < E.screenrows - 1) {
```

`snprintf()` 来自 `<stdio.h>`。

我们用 `welcome` 缓冲区和 `snprintf()` 把 `KILO_VERSION` 字符串插入欢迎信息，同时截断字符串长度，以防终端太小放不下欢迎信息。

现在把它居中。

**步骤 42：`center`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -128,6 +128,12 @@ void editorDrawRows(struct abuf *ab) {
       int welcomelen = snprintf(welcome, sizeof(welcome),
         "Kilo editor -- version %s", KILO_VERSION);
       if (welcomelen > E.screencols) welcomelen = E.screencols;
+      int padding = (E.screencols - welcomelen) / 2;
+      if (padding) {
+        abAppend(ab, "~", 1);
+        padding--;
+      }
+      while (padding--) abAppend(ab, " ", 1);
       abAppend(ab, welcome, welcomelen);
     } else {
       abAppend(ab, "~", 1);
```

要让字符串居中，用屏幕宽度除以 `2`，再减去字符串长度的一半，即 `E.screencols/2 - welcomelen/2`，化简为 `(E.screencols - welcomelen) / 2`。这就是字符串起始位置距屏幕左边缘的距离。于是我们用空格填满这段距离，只有第一个字符画成波浪号。

## 移动光标

现在把注意力转向输入。我们希望用户能够移动光标。第一步是在全局编辑器状态中记录光标的 `x` 和 `y` 位置。

**步骤 43：`cx-cy`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -18,6 +18,7 @@
 /*** data ***/
 
 struct editorConfig {
+  int cx, cy;
   int screenrows;
   int screencols;
   struct termios orig_termios;
@@ -178,6 +179,9 @@ void editorProcessKeypress() {
 /*** init ***/
 
 void initEditor() {
+  E.cx = 0;
+  E.cy = 0;
+
   if (getWindowSize(&E.screenrows, &E.screencols) == -1) die("getWindowSize");
 }
 
```

`E.cx` 是光标的水平坐标（列），`E.cy` 是垂直坐标（行）。两者都初始化为 `0`，因为希望光标从屏幕左上角开始。（C 语言使用从 `0` 开始的索引，所以我们尽可能使用 0 起始的值。）

现在给 `editorRefreshScreen()` 加上代码，把光标移动到 `E.cx` 和 `E.cy` 所保存的位置。

**步骤 44：`set-cursor-position`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -155,7 +155,10 @@ void editorRefreshScreen() {
 
   editorDrawRows(&ab);
 
-  abAppend(&ab, "\x1b[H", 3);
+  char buf[32];
+  snprintf(buf, sizeof(buf), "\x1b[%d;%dH", E.cy + 1, E.cx + 1);
+  abAppend(&ab, buf, strlen(buf));
+
   abAppend(&ab, "\x1b[?25h", 6);
 
   write(STDOUT_FILENO, ab.b, ab.len);
```

`strlen()` 来自 `<string.h>`。

我们把旧的 `H` 命令改成了带参数的 `H` 命令，指定光标要移到的确切位置。（务必删掉旧的 `H` 命令，上面的 diff 很容易让人漏掉这一点。）

我们给 `E.cy` 和 `E.cx` 各加 `1`，把 0 起始的值转换成终端使用的 1 起始的值。

此时可以把 `E.cx` 初始化为 `10` 之类，或在主循环里插入 `E.cx++`，验证目前的代码是否按预期工作。

接下来让用户用 <kbd>w</kbd><kbd>a</kbd><kbd>s</kbd><kbd>d</kbd> 移动光标。（如果不习惯把这些键当方向键：<kbd>w</kbd> 是上，<kbd>s</kbd> 是下，<kbd>a</kbd> 是左，<kbd>d</kbd> 是右。）

**步骤 45：`move-cursor`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -167,6 +167,23 @@ void editorRefreshScreen() {
 
 /*** input ***/
 
+void editorMoveCursor(char key) {
+  switch (key) {
+    case 'a':
+      E.cx--;
+      break;
+    case 'd':
+      E.cx++;
+      break;
+    case 'w':
+      E.cy--;
+      break;
+    case 's':
+      E.cy++;
+      break;
+  }
+}
+
 void editorProcessKeypress() {
   char c = editorReadKey();
 
@@ -176,6 +193,13 @@ void editorProcessKeypress() {
       write(STDOUT_FILENO, "\x1b[H", 3);
       exit(0);
       break;
+
+    case 'w':
+    case 's':
+    case 'a':
+    case 'd':
+      editorMoveCursor(c);
+      break;
   }
 }
 
```

现在应该能用这几个键移动光标了。

## 方向键

既然已经能把按键映射为移动光标，就把 <kbd>w</kbd><kbd>a</kbd><kbd>s</kbd><kbd>d</kbd> 换成真正的方向键。上一章我们[看到](/posts/kilo-tutorial-part-02/#display-keypresses)，按方向键会向程序发送多个字节，形式为以 `'\x1b'`、`'['` 开头的转义序列，后跟 `'A'`、`'B'`、`'C'` 或 `'D'`，取决于按了四个方向键中的哪一个。我们修改 `editorReadKey()`，把这种形式的转义序列当作一次按键读取。

**步骤 46：`detect-arrow-keys`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -62,7 +62,26 @@ char editorReadKey() {
   while ((nread = read(STDIN_FILENO, &c, 1)) != 1) {
     if (nread == -1 && errno != EAGAIN) die("read");
   }
-  return c;
+
+  if (c == '\x1b') {
+    char seq[3];
+
+    if (read(STDIN_FILENO, &seq[0], 1) != 1) return '\x1b';
+    if (read(STDIN_FILENO, &seq[1], 1) != 1) return '\x1b';
+
+    if (seq[0] == '[') {
+      switch (seq[1]) {
+        case 'A': return 'w';
+        case 'B': return 's';
+        case 'C': return 'd';
+        case 'D': return 'a';
+      }
+    }
+
+    return '\x1b';
+  } else {
+    return c;
+  }
 }
 
 int getCursorPosition(int *rows, int *cols) {
```

如果读到转义字符，就立刻再读两个字节放进 `seq` 缓冲区。若其中任何一次读取超时（0.1 秒），就认为用户只是按了 <kbd>Escape</kbd> 并返回它；否则检查这个转义序列是不是方向键序列，如果是，暂时返回对应的 <kbd>w</kbd><kbd>a</kbd><kbd>s</kbd><kbd>d</kbd> 字符；如果不是我们认识的转义序列，就直接返回转义字符。

`seq` 缓冲区设为 3 字节，因为以后要处理更长的转义序列。

我们基本上是把方向键别名到了 <kbd>w</kbd><kbd>a</kbd><kbd>s</kbd><kbd>d</kbd>。这样方向键马上能用，但 <kbd>w</kbd><kbd>a</kbd><kbd>s</kbd><kbd>d</kbd> 仍被映射到 `editorMoveCursor()`。我们希望 `editorReadKey()` 为每个方向键返回特殊值，以便区分具体按下了哪个方向键。

先把所有 <kbd>w</kbd><kbd>a</kbd><kbd>s</kbd><kbd>d</kbd> 字符替换为常量 `ARROW_UP`、`ARROW_LEFT`、`ARROW_DOWN` 和 `ARROW_RIGHT`。

**步骤 47：`arrow-keys-enum`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -15,6 +15,13 @@
 
 #define CTRL_KEY(k) ((k) & 0x1f)
 
+enum editorKey {
+  ARROW_LEFT = 'a',
+  ARROW_RIGHT = 'd',
+  ARROW_UP = 'w',
+  ARROW_DOWN = 's'
+};
+
 /*** data ***/
 
 struct editorConfig {
@@ -71,10 +78,10 @@ char editorReadKey() {
 
     if (seq[0] == '[') {
       switch (seq[1]) {
-        case 'A': return 'w';
-        case 'B': return 's';
-        case 'C': return 'd';
-        case 'D': return 'a';
+        case 'A': return ARROW_UP;
+        case 'B': return ARROW_DOWN;
+        case 'C': return ARROW_RIGHT;
+        case 'D': return ARROW_LEFT;
       }
     }
 
@@ -188,16 +195,16 @@ void editorRefreshScreen() {
 
 void editorMoveCursor(char key) {
   switch (key) {
-    case 'a':
+    case ARROW_LEFT:
       E.cx--;
       break;
-    case 'd':
+    case ARROW_RIGHT:
       E.cx++;
       break;
-    case 'w':
+    case ARROW_UP:
       E.cy--;
       break;
-    case 's':
+    case ARROW_DOWN:
       E.cy++;
       break;
   }
@@ -213,10 +220,10 @@ void editorProcessKeypress() {
       exit(0);
       break;
 
-    case 'w':
-    case 's':
-    case 'a':
-    case 'd':
+    case ARROW_UP:
+    case ARROW_DOWN:
+    case ARROW_LEFT:
+    case ARROW_RIGHT:
       editorMoveCursor(c);
       break;
   }
```

现在只需在 `editorKey` 枚举中为方向键选择与 <kbd>w</kbd><kbd>a</kbd><kbd>s</kbd><kbd>d</kbd> 不冲突的表示方式。我们给它们一个超出 `char` 范围的大整数，这样就不会与普通按键冲突；同时要把所有保存按键的变量类型从 `char` 改为 `int`。

**步骤 48：`arrow-keys-int`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -16,10 +16,10 @@
 #define CTRL_KEY(k) ((k) & 0x1f)
 
 enum editorKey {
-  ARROW_LEFT = 'a',
-  ARROW_RIGHT = 'd',
-  ARROW_UP = 'w',
-  ARROW_DOWN = 's'
+  ARROW_LEFT = 1000,
+  ARROW_RIGHT,
+  ARROW_UP,
+  ARROW_DOWN
 };
 
 /*** data ***/
@@ -63,7 +63,7 @@ void enableRawMode() {
   if (tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw) == -1) die("tcsetattr");
 }
 
-char editorReadKey() {
+int editorReadKey() {
   int nread;
   char c;
   while ((nread = read(STDIN_FILENO, &c, 1)) != 1) {
@@ -193,7 +193,7 @@ void editorRefreshScreen() {
 
 /*** input ***/
 
-void editorMoveCursor(char key) {
+void editorMoveCursor(int key) {
   switch (key) {
     case ARROW_LEFT:
       E.cx--;
@@ -211,7 +211,7 @@ void editorMoveCursor(char key) {
 }
 
 void editorProcessKeypress() {
-  char c = editorReadKey();
+  int c = editorReadKey();
 
   switch (c) {
     case CTRL_KEY('q'):
```

把枚举的第一个常量设为 `1000`，其余常量就会依次得到 `1001`、`1002`、`1003` 等。

方向键处理代码就到这里。此时可以试着在程序运行时手工输入转义序列玩一玩：飞快地依次按 <kbd>Escape</kbd>、<kbd>[</kbd>、<kbd>Shift+C</kbd>，你可能会看到按键被解释成了右方向键。手速得够快才行，可以临时调整 `enableRawMode()` 中的 `VTIME` 值让它更容易。顺带一提，按 <kbd>Ctrl-[</kbd> 等同于按 <kbd>Escape</kbd>，原因和 <kbd>Ctrl-M</kbd> 等同于 <kbd>Enter</kbd> 一样：<kbd>Ctrl</kbd> 会清掉组合按键的第 6、7 位。

## 防止光标移出屏幕

目前可能让 `E.cx` 和 `E.cy` 变成负数，或越过屏幕的右边缘与下边缘。我们在 `editorMoveCursor()` 中加一些边界检查来避免。

**步骤 49：`off-screen`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -196,16 +196,24 @@ void editorRefreshScreen() {
 void editorMoveCursor(int key) {
   switch (key) {
     case ARROW_LEFT:
-      E.cx--;
+      if (E.cx != 0) {
+        E.cx--;
+      }
       break;
     case ARROW_RIGHT:
-      E.cx++;
+      if (E.cx != E.screencols - 1) {
+        E.cx++;
+      }
       break;
     case ARROW_UP:
-      E.cy--;
+      if (E.cy != 0) {
+        E.cy--;
+      }
       break;
     case ARROW_DOWN:
-      E.cy++;
+      if (E.cy != E.screenrows - 1) {
+        E.cy++;
+      }
       break;
   }
 }
```

## <kbd>Page Up</kbd> 与 <kbd>Page Down</kbd> 键

为了补全底层终端代码，我们还要检测几个像方向键那样使用转义序列的特殊按键，先从 <kbd>Page Up</kbd> 和 <kbd>Page Down</kbd> 开始。<kbd>Page Up</kbd> 发送 `<esc>[5~`，<kbd>Page Down</kbd> 发送 `<esc>[6~`。

**步骤 50：`detect-page-up-down`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -19,7 +19,9 @@ enum editorKey {
   ARROW_LEFT = 1000,
   ARROW_RIGHT,
   ARROW_UP,
-  ARROW_DOWN
+  ARROW_DOWN,
+  PAGE_UP,
+  PAGE_DOWN
 };
 
 /*** data ***/
@@ -77,11 +79,21 @@ int editorReadKey() {
     if (read(STDIN_FILENO, &seq[1], 1) != 1) return '\x1b';
 
     if (seq[0] == '[') {
-      switch (seq[1]) {
-        case 'A': return ARROW_UP;
-        case 'B': return ARROW_DOWN;
-        case 'C': return ARROW_RIGHT;
-        case 'D': return ARROW_LEFT;
+      if (seq[1] >= '0' && seq[1] <= '9') {
+        if (read(STDIN_FILENO, &seq[2], 1) != 1) return '\x1b';
+        if (seq[2] == '~') {
+          switch (seq[1]) {
+            case '5': return PAGE_UP;
+            case '6': return PAGE_DOWN;
+          }
+        }
+      } else {
+        switch (seq[1]) {
+          case 'A': return ARROW_UP;
+          case 'B': return ARROW_DOWN;
+          case 'C': return ARROW_RIGHT;
+          case 'D': return ARROW_LEFT;
+        }
       }
     }
 
```

现在明白为什么把 `seq` 声明为能存 3 个字节了吧：如果 `[` 后面是一个数字，就再读一个字节，期望它是 `~`，然后判断那个数字是 `5` 还是 `6`。

让 <kbd>Page Up</kbd> 和 <kbd>Page Down</kbd> 做点事。暂时让它们把光标移到屏幕顶部或底部。

**步骤 51：`page-up-down-simple`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -240,6 +240,15 @@ void editorProcessKeypress() {
       exit(0);
       break;
 
+    case PAGE_UP:
+    case PAGE_DOWN:
+      {
+        int times = E.screenrows;
+        while (times--)
+          editorMoveCursor(c == PAGE_UP ? ARROW_UP : ARROW_DOWN);
+      }
+      break;
+
     case ARROW_UP:
     case ARROW_DOWN:
     case ARROW_LEFT:
```

我们用一对花括号创建一个代码块，以便声明 `times` 变量（不能在 `switch` 语句里直接声明变量）。我们模拟用户按 <kbd>↑</kbd> 或 <kbd>↓</kbd> 足够多次，以到达屏幕顶部或底部。以后实现滚动时，用这种方式实现 <kbd>Page Up</kbd> 和 <kbd>Page Down</kbd> 会轻松很多。

如果你用的是带 <kbd>Fn</kbd> 键的笔记本，可以按 <kbd>Fn</kbd>+<kbd>↑</kbd> 和 <kbd>Fn</kbd>+<kbd>↓</kbd> 来模拟 <kbd>Page Up</kbd> 和 <kbd>Page Down</kbd>。

## <kbd>Home</kbd> 与 <kbd>End</kbd> 键

现在实现 <kbd>Home</kbd> 和 <kbd>End</kbd> 键。和前面的键一样，它们也发送转义序列；但不同的是，根据操作系统或终端模拟器的不同，它们可能发送许多种不同的转义序列。<kbd>Home</kbd> 可能是 `<esc>[1~`、`<esc>[7~`、`<esc>[H` 或 `<esc>OH`（字母 O 后跟 H）；类似地，<kbd>End</kbd> 可能是 `<esc>[4~`、`<esc>[8~`、`<esc>[F` 或 `<esc>OF`（字母 O 后跟 F）。我们把这些情况全都处理掉。

**步骤 52：`detect-home-end`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -20,6 +20,8 @@ enum editorKey {
   ARROW_RIGHT,
   ARROW_UP,
   ARROW_DOWN,
+  HOME_KEY,
+  END_KEY,
   PAGE_UP,
   PAGE_DOWN
 };
@@ -83,8 +85,12 @@ int editorReadKey() {
         if (read(STDIN_FILENO, &seq[2], 1) != 1) return '\x1b';
         if (seq[2] == '~') {
           switch (seq[1]) {
+            case '1': return HOME_KEY;
+            case '4': return END_KEY;
             case '5': return PAGE_UP;
             case '6': return PAGE_DOWN;
+            case '7': return HOME_KEY;
+            case '8': return END_KEY;
           }
         }
       } else {
@@ -93,8 +99,15 @@ int editorReadKey() {
           case 'B': return ARROW_DOWN;
           case 'C': return ARROW_RIGHT;
           case 'D': return ARROW_LEFT;
+          case 'H': return HOME_KEY;
+          case 'F': return END_KEY;
         }
       }
+    } else if (seq[0] == 'O') {
+      switch (seq[1]) {
+        case 'H': return HOME_KEY;
+        case 'F': return END_KEY;
+      }
     }
 
     return '\x1b';
```

让 <kbd>Home</kbd> 和 <kbd>End</kbd> 做点事。暂时让它们把光标移到屏幕左边缘或右边缘。

**步骤 53：`home-end-simple`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -253,6 +253,14 @@ void editorProcessKeypress() {
       exit(0);
       break;
 
+    case HOME_KEY:
+      E.cx = 0;
+      break;
+
+    case END_KEY:
+      E.cx = E.screencols - 1;
+      break;
+
     case PAGE_UP:
     case PAGE_DOWN:
       {
```

如果你用的是带 <kbd>Fn</kbd> 键的笔记本，可以按 <kbd>Fn</kbd>+<kbd>←</kbd> 和 <kbd>Fn</kbd>+<kbd>→</kbd> 来模拟 <kbd>Home</kbd> 和 <kbd>End</kbd>。

<span id="the-delete-key"></span>

## <kbd>Delete</kbd> 键

最后检测 <kbd>Delete</kbd> 键。它只发送转义序列 `<esc>[3~`，很容易加进 switch 语句。暂时先不让这个键做什么。

**步骤 54：`detect-delete-key`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -20,6 +20,7 @@ enum editorKey {
   ARROW_RIGHT,
   ARROW_UP,
   ARROW_DOWN,
+  DEL_KEY,
   HOME_KEY,
   END_KEY,
   PAGE_UP,
@@ -86,6 +87,7 @@ int editorReadKey() {
         if (seq[2] == '~') {
           switch (seq[1]) {
             case '1': return HOME_KEY;
+            case '3': return DEL_KEY;
             case '4': return END_KEY;
             case '5': return PAGE_UP;
             case '6': return PAGE_DOWN;
```

如果你用的是带 <kbd>Fn</kbd> 键的笔记本，可以按 <kbd>Fn</kbd>+<kbd>Backspace</kbd> 来模拟 <kbd>Delete</kbd> 键。

在[下一章](/posts/kilo-tutorial-part-04/)中，我们要让程序显示文本文件，并加上垂直/水平滚动和状态栏。

[← 上一篇](/posts/kilo-tutorial-part-02/) | [目录](/posts/kilo-tutorial/) | [下一篇 →](/posts/kilo-tutorial-part-04/)
