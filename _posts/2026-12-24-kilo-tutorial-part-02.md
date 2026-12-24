---
title: 构建你自己的文本编辑器：第 2 章 - 进入原始模式
date: 2026-12-24
categories: [build-your-own-x]
tags: [构建你自己的文本编辑器]
toc: true
description: 《构建你自己的文本编辑器》系列第 2/8 章：进入原始模式。用 C 语言分 184 步从零构建文本编辑器，译自 antirez 的 kilo。
---
> 本文是《构建你自己的文本编辑器》系列第 2/8 章，译自 [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) [返回目录](/posts/kilo-tutorial/)

# 进入原始模式

让我们试着读取用户的按键。（需要添加的行会高亮并用箭头标出。）

**步骤 3：`read`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -1,3 +1,7 @@
+#include <unistd.h>
+
 int main() {
+  char c;
+  while (read(STDIN_FILENO, &c, 1) == 1);
   return 0;
 }
```

`read()` 和 `STDIN_FILENO` 来自 `<unistd.h>`。我们让 `read()` 从标准输入读取 `1` 个字节到变量 `c` 中，并不断重复，直到没有更多字节可读。`read()` 返回它读到的字节数，到达文件末尾时返回 `0`。

运行 `./kilo` 时，终端会连接到标准输入，于是键盘输入就被读进 `c` 变量。不过默认情况下，终端处于**规范模式（canonical mode）**，也叫**熟模式（cooked mode）**。在这种模式下，只有用户按下 <kbd>Enter</kbd> 时，键盘输入才会被送给程序。这对许多程序很有用：用户可以输入一行文本，用 <kbd>Backspace</kbd> 改错，直到输入完全符合预期，最后按 <kbd>Enter</kbd> 提交给程序。但对于文本编辑器这类具有更复杂用户界面的程序来说，这样就不合适了。我们希望每个按键一到就立即处理，以便马上做出响应。

我们想要的是**原始模式（raw mode）**。遗憾的是，并没有一个简单的开关可以把终端切到原始模式。原始模式要靠关闭终端里的许多标志位来实现，本章我们会逐步完成。

要退出上面的程序，按 <kbd>Ctrl-D</kbd> 告诉 `read()` 已到达文件末尾；或者随时按 <kbd>Ctrl-C</kbd> 给进程发信号，让它立即终止。

## 按 <kbd>q</kbd> 退出？

为了演示规范模式的工作方式，我们让程序在读到用户按下的 <kbd>q</kbd> 时退出。（需要修改的行同样会高亮并用箭头标出。）

**步骤 4：`press-q`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -2,6 +2,6 @@
 
 int main() {
   char c;
-  while (read(STDIN_FILENO, &c, 1) == 1);
+  while (read(STDIN_FILENO, &c, 1) == 1 && c != 'q');
   return 0;
 }
```

要退出这个程序，你必须输入一整行包含 `q` 的文本，然后按回车。程序会逐字符快速读完这一行，直到读到 `q`，此时 `while` 循环停止，程序退出。`q` 之后的字符仍留在输入队列里没被读取，程序退出后你可能会看到这些输入被送进了 shell。

## 关闭回显

我们可以这样设置终端属性：(1) 用 `tcgetattr()` 把当前属性读入一个结构体；(2) 手动修改这个结构体；(3) 把修改后的结构体传给 `tcsetattr()`，写回新的终端属性。先试试用这种方式关掉 `ECHO` 功能。

**步骤 5：`echo`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -1,6 +1,19 @@
+#include <termios.h>
 #include <unistd.h>
 
+void enableRawMode() {
+  struct termios raw;
+
+  tcgetattr(STDIN_FILENO, &raw);
+
+  raw.c_lflag &= ~(ECHO);
+
+  tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
+}
+
 int main() {
+  enableRawMode();
+
   char c;
   while (read(STDIN_FILENO, &c, 1) == 1 && c != 'q');
   return 0;
```

`struct termios`、`tcgetattr()`、`tcsetattr()`、`ECHO` 和 `TCSAFLUSH` 都来自 `<termios.h>`。

`ECHO` 功能会把你按下的每个键打印到终端上，让你看见自己输入了什么。这在规范模式下很有用，但在原始模式下要精心绘制用户界面时，就会碍事，所以把它关掉。这个程序与上一版做同样的事，只是不再打印你输入的内容。如果你曾在终端里输入密码（比如使用 `sudo` 时），应该对这个模式很熟悉。

程序退出后，根据你所用 shell 的不同，终端可能仍然不回显你输入的内容。别担心，它还是在听你输入。按 <kbd>Ctrl-C</kbd> 给 shell 开启一行新的输入，敲入 `reset` 再按 <kbd>Enter</kbd>。大多数情况下这会把终端恢复成正常状态；如果不行，重启终端模拟器总可以。下一步我们会彻底解决这个问题。

终端属性可以由 `tcgetattr()` 读入 `termios` 结构体，修改后再用 `tcsetattr()` 应用到终端。`TCSAFLUSH` 参数指定何时生效：在这里，它会等待所有待输出的内容都写到终端，并丢弃所有尚未读取的输入。

`c_lflag` 字段表示「本地标志（local flags）」。macOS 的 `<termios.h>` 里有一句注释把它形容为「其他状态的 dumping ground（堆放场）」，所以或许把它理解为「杂项标志」更合适。其余的标志字段有 `c_iflag`（输入标志）、`c_oflag`（输出标志）和 `c_cflag`（控制标志），为了启用原始模式，我们都要修改它们。

`ECHO` 是一个[位标志（bitflag）](https://en.wikipedia.org/wiki/Bit_field)，二进制定义为 `00000000000000000000000000001000`。我们对其按位取反（`~`），得到 `11111111111111111111111111110111`，再与标志字段按位与，从而把第 4 位强制置为 `0`，同时让其他所有位保持原值。在 C 语言里这样翻转比特位很常见。

## 退出时关闭原始模式

为了对用户友好一些，我们在程序退出时恢复终端原有的属性。先保存一份原始状态的 `termios` 结构体，程序退出时再用 `tcsetattr()` 把它应用回终端。

**步骤 6：`atexit`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -1,11 +1,18 @@
+#include <stdlib.h>
 #include <termios.h>
 #include <unistd.h>
 
+struct termios orig_termios;
+
+void disableRawMode() {
+  tcsetattr(STDIN_FILENO, TCSAFLUSH, &orig_termios);
+}
+
 void enableRawMode() {
-  struct termios raw;
-
-  tcgetattr(STDIN_FILENO, &raw);
+  tcgetattr(STDIN_FILENO, &orig_termios);
+  atexit(disableRawMode);
 
+  struct termios raw = orig_termios;
   raw.c_lflag &= ~(ECHO);
 
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
```

`atexit()` 来自 `<stdlib.h>`。我们用它注册 `disableRawMode()` 函数，让程序退出时自动调用——无论是从 `main()` 返回，还是调用了 `exit()` 函数。这样就能保证程序退出时把终端属性还原成原来的样子。

我们把原始终端属性保存在全局变量 `orig_termios` 中，并把 `orig_termios` 赋值给 `raw` 结构体，以便在开始修改前复制一份。

你可能会注意到，程序退出后残留的输入不再被送进 shell 了。这是因为程序退出时传给 `tcsetattr()` 的 `TCSAFLUSH` 选项：如前所述，它会在应用改动前丢弃所有未读输入。（注意：出于某种原因，Cygwin 下不会这样，但等我们改成一次读取一个字节时，这就无关紧要了。）

## 关闭规范模式

有一个 `ICANON` 标志可以用来关闭规范模式。这意味着我们终于能逐字节而不是逐行地读取输入了。

**步骤 7：`icanon`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -13,7 +13,7 @@ void enableRawMode() {
   atexit(disableRawMode);
 
   struct termios raw = orig_termios;
-  raw.c_lflag &= ~(ECHO);
+  raw.c_lflag &= ~(ECHO | ICANON);
 
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
 }
```

`ICANON` 来自 `<termios.h>`。输入标志（`c_iflag` 字段里的标志）通常以 `I` 开头，`ICANON` 也是如此。但令人困惑的是，`ICANON` 并不是输入标志，而是 `c_lflag` 字段里的一个「本地」标志。

现在只要你一按 <kbd>q</kbd>，程序就会退出。

<span id="display-keypresses"></span>

## 显示按键

为了更清楚地了解原始模式下的输入是怎么工作的，我们把 `read()` 读到的每个字节都打印出来：既打印每个字符的数值 ASCII 码，也打印它在可打印时对应的字符。

**步骤 8：`keypresses`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -1,3 +1,5 @@
+#include <ctype.h>
+#include <stdio.h>
 #include <stdlib.h>
 #include <termios.h>
 #include <unistd.h>
@@ -22,6 +24,13 @@ int main() {
   enableRawMode();
 
   char c;
-  while (read(STDIN_FILENO, &c, 1) == 1 && c != 'q');
+  while (read(STDIN_FILENO, &c, 1) == 1 && c != 'q') {
+    if (iscntrl(c)) {
+      printf("%d\n", c);
+    } else {
+      printf("%d ('%c')\n", c, c);
+    }
+  }
+
   return 0;
 }
```

`iscntrl()` 来自 `<ctype.h>`，`printf()` 来自 `<stdio.h>`。

`iscntrl()` 用来判断一个字符是否是控制字符。控制字符是不可打印的字符，我们不想把它们输出到屏幕上。ASCII 码 0–31 全是控制字符，127 也是控制字符；ASCII 码 32–126 都是可打印字符。（可以查一下 [ASCII 表](https://www.asciitable.com/) 查看所有字符。）

`printf()` 可以用多种形式打印一个字节。`%d` 让它把字节按十进制数（即 ASCII 码）格式化，`%c` 则把字节直接作为字符输出。

这是个非常有用的程序，它展示了各种按键会转换成哪些字节。大多数普通键会直接转换成它们所代表的字符。但试着按一下方向键，或者 <kbd>Escape</kbd>、<kbd>Page Up</kbd>、<kbd>Page Down</kbd>、<kbd>Home</kbd>、<kbd>End</kbd>、<kbd>Backspace</kbd>、<kbd>Delete</kbd>、<kbd>Enter</kbd>，看看会发生什么。也可以试试与 <kbd>Ctrl</kbd> 的组合键，比如 <kbd>Ctrl-A</kbd>、<kbd>Ctrl-B</kbd> 等。

你会发现几个有趣的现象：

* 方向键、<kbd>Page Up</kbd>、<kbd>Page Down</kbd>、<kbd>Home</kbd> 和 <kbd>End</kbd> 都会向终端输入 3 或 4 个字节：`27`、`'['`，再加上一两个其他字符。这称为*转义序列（escape sequence）*。所有转义序列都以 `27` 字节开头；单独按 <kbd>Escape</kbd> 则只发送一个 `27` 字节。
* <kbd>Backspace</kbd> 是字节 `127`，<kbd>Delete</kbd> 是一个 4 字节的转义序列。
* <kbd>Enter</kbd> 是字节 `10`，即换行符，也就是 `'\n'`。
* <kbd>Ctrl-A</kbd> 是 `1`，<kbd>Ctrl-B</kbd> 是 `2`，<kbd>Ctrl-C</kbd> 是……哦，那个会终止程序，对吧。不过其他能正常读到的 <kbd>Ctrl</kbd> 组合键，似乎把字母 A–Z 依次映射到 1–26。

顺便说一句，如果你碰巧按了 <kbd>Ctrl-S</kbd>，可能会发现程序像是卡住了。你其实是让程序[停止向你发送输出](https://en.wikipedia.org/wiki/Software_flow_control)了。按 <kbd>Ctrl-Q</kbd> 让它恢复输出即可。

另外，如果按 <kbd>Ctrl-Z</kbd>（在 macOS 上也可能是 <kbd>Ctrl-Y</kbd>），程序会被挂起并转入后台。运行 `fg` 命令把它调回前台（之后它可能马上退出，因为 `read()` 返回了 `-1` 表示发生错误；这在 macOS 上会出现，而 Linux 似乎能正确地恢复 `read()` 调用）。

## 关闭 <kbd>Ctrl-C</kbd> 和 <kbd>Ctrl-Z</kbd> 信号

默认情况下，<kbd>Ctrl-C</kbd> 会向当前进程发送 `SIGINT` 信号使其终止，<kbd>Ctrl-Z</kbd> 会发送 `SIGTSTP` 信号使其挂起。我们把这两个信号的发送都关掉。

**步骤 9：`isig`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -15,7 +15,7 @@ void enableRawMode() {
   atexit(disableRawMode);
 
   struct termios raw = orig_termios;
-  raw.c_lflag &= ~(ECHO | ICANON);
+  raw.c_lflag &= ~(ECHO | ICANON | ISIG);
 
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
 }
```

`ISIG` 来自 `<termios.h>`。和 `ICANON` 一样，它以 `I` 开头，但并不是输入标志。

现在 <kbd>Ctrl-C</kbd> 可以被读成字节 `3`，<kbd>Ctrl-Z</kbd> 可以被读成字节 `26`。

这同时也会在 macOS 上禁用 <kbd>Ctrl-Y</kbd>，它和 <kbd>Ctrl-Z</kbd> 类似，只是会等程序读取输入后再挂起。

## 禁用 <kbd>Ctrl-S</kbd> 和 <kbd>Ctrl-Q</kbd>

默认情况下，<kbd>Ctrl-S</kbd> 和 <kbd>Ctrl-Q</kbd> 用于[软件流控（software flow control）](https://en.wikipedia.org/wiki/Software_flow_control)。<kbd>Ctrl-S</kbd> 会暂停向终端传输数据，直到你按下 <kbd>Ctrl-Q</kbd>。这源自过去需要暂停数据传输、好让打印机之类的设备跟上节奏的年代。我们直接把这个功能关掉。

**步骤 10：`ixon`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -15,6 +15,7 @@ void enableRawMode() {
   atexit(disableRawMode);
 
   struct termios raw = orig_termios;
+  raw.c_iflag &= ~(IXON);
   raw.c_lflag &= ~(ECHO | ICANON | ISIG);
 
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
```

`IXON` 来自 `<termios.h>`。这里的 `I` 代表「输入标志」（这次它确实是输入标志，和前面见过的那些以 `I` 开头的标志不同），而 `XON` 来自 <kbd>Ctrl-S</kbd> 和 <kbd>Ctrl-Q</kbd> 产生的两个控制字符的名字：`XOFF` 表示暂停传输，`XON` 表示恢复传输。

现在 <kbd>Ctrl-S</kbd> 可以被读成字节 `19`，<kbd>Ctrl-Q</kbd> 可以被读成字节 `17`。

## 禁用 <kbd>Ctrl-V</kbd>

在某些系统上，输入 <kbd>Ctrl-V</kbd> 后，终端会等待你再输入一个字符，然后原样发送那个字符。例如在我们禁用 <kbd>Ctrl-C</kbd> 之前，你可以先按 <kbd>Ctrl-V</kbd> 再按 <kbd>Ctrl-C</kbd>，输入一个 `3` 字节。我们可以用 `IEXTEN` 标志关掉这个功能。

关掉 `IEXTEN` 还能修复 macOS 上的 <kbd>Ctrl-O</kbd> 问题——否则 macOS 的终端驱动会丢弃这个控制字符。

**步骤 11：`iexten`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -16,7 +16,7 @@ void enableRawMode() {
 
   struct termios raw = orig_termios;
   raw.c_iflag &= ~(IXON);
-  raw.c_lflag &= ~(ECHO | ICANON | ISIG);
+  raw.c_lflag &= ~(ECHO | ICANON | IEXTEN | ISIG);
 
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
 }
```

`IEXTEN` 来自 `<termios.h>`。它又是一个以 `I` 开头、却属于 `c_lflag` 字段的标志。

现在 <kbd>Ctrl-V</kbd> 可以读成字节 `22`，<kbd>Ctrl-O</kbd> 可以读成字节 `15`。

## 修复 <kbd>Ctrl-M</kbd>

如果现在运行程序，按住 <kbd>Ctrl</kbd> 把整个字母表按一遍，你会发现除了 <kbd>M</kbd> 之外每个字母都有。<kbd>Ctrl-M</kbd> 很怪：它被读成 `10`，但我们期望是 `13`，因为它是字母表的第 13 个字母，而 <kbd>Ctrl-J</kbd> 已经产生了 `10`。还有什么会产生 `10` 呢？<kbd>Enter</kbd> 键。

原来终端「贴心地」把用户输入的回车符（`13`，`'\r'`）转换成了换行符（`10`，`'\n'`）。把这个功能关掉吧。

**步骤 12：`icrnl`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -15,7 +15,7 @@ void enableRawMode() {
   atexit(disableRawMode);
 
   struct termios raw = orig_termios;
-  raw.c_iflag &= ~(IXON);
+  raw.c_iflag &= ~(ICRNL | IXON);
   raw.c_lflag &= ~(ECHO | ICANON | IEXTEN | ISIG);
 
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
```

`ICRNL` 来自 `<termios.h>`。`I` 代表「输入标志」，`CR` 代表「回车（carriage return）」，`NL` 代表「换行（new line）」。

现在 <kbd>Ctrl-M</kbd> 会被读成 `13`（回车），<kbd>Enter</kbd> 键同样被读成 `13`。

## 关闭所有输出处理

原来终端在输出方向也做了类似的转换：它把我们打印的每个换行符（`"\n"`）转换成回车加换行（`"\r\n"`）。终端要开始新的一行，需要这两个字符同时出现：回车把光标移回当前行的开头，换行把光标下移一行（必要时滚动屏幕）。这两种不同的操作起源于打字机和[电传打字机（teletypes）](https://en.wikipedia.org/wiki/Teleprinter)的时代。

我们通过关闭 `OPOST` 标志来关掉所有输出处理功能。实际上，默认开启的输出处理很可能只有 `"\n"` 到 `"\r\n"` 的转换。

**步骤 13：`opost`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -16,6 +16,7 @@ void enableRawMode() {
 
   struct termios raw = orig_termios;
   raw.c_iflag &= ~(ICRNL | IXON);
+  raw.c_oflag &= ~(OPOST);
   raw.c_lflag &= ~(ECHO | ICANON | IEXTEN | ISIG);
 
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
```

`OPOST` 来自 `<termios.h>`。`O` 表示它是输出标志，我猜 `POST` 代表「输出的后期处理（post-processing of output）」。

现在再运行程序，你会发现打印出来的换行符只把光标向下移，而不会移到屏幕左侧。为了修正这一点，我们在 `printf()` 语句里加上回车符。

**步骤 14：`carriage-returns`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -28,9 +28,9 @@ int main() {
   char c;
   while (read(STDIN_FILENO, &c, 1) == 1 && c != 'q') {
     if (iscntrl(c)) {
-      printf("%d\n", c);
+      printf("%d\r\n", c);
     } else {
-      printf("%d ('%c')\n", c, c);
+      printf("%d ('%c')\r\n", c, c);
     }
   }
 
```

从现在起，每当想另起一行时，我们都要写出完整的 `"\r\n"`。

## 杂项标志

再关掉几个标志。

**步骤 15：`misc-flags`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -15,8 +15,9 @@ void enableRawMode() {
   atexit(disableRawMode);
 
   struct termios raw = orig_termios;
-  raw.c_iflag &= ~(ICRNL | IXON);
+  raw.c_iflag &= ~(BRKINT | ICRNL | INPCK | ISTRIP | IXON);
   raw.c_oflag &= ~(OPOST);
+  raw.c_cflag |= (CS8);
   raw.c_lflag &= ~(ECHO | ICANON | IEXTEN | ISIG);
 
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
```

`BRKINT`、`INPCK`、`ISTRIP` 和 `CS8` 都来自 `<termios.h>`。

这一步对你来说大概看不出任何效果，因为这些标志要么本来就已经关掉，要么并不真正适用于现代终端模拟器。但曾几何时，（某位）人士认为关掉它们是启用「原始模式」的一部分，于是我们也沿袭这个传统（不管那位人士是谁）。

据我所知：

* 当 `BRKINT` 开启时，出现[break 条件](https://www.cmrr.umn.edu/~strupp/serial.html#2_3_3)会向程序发送 `SIGINT` 信号，就像按了 `Ctrl-C` 一样。
* `INPCK` 启用奇偶校验，这似乎不适用于现代终端模拟器。
* `ISTRIP` 会把每个输入字节的第 8 位清零，这个功能很可能本来就关着。
* `CS8` 不是标志，而是一个含多个位的位掩码，和前面那些要关掉的标志不同，我们用按位或（`|`）来设置它。它把字符大小（CS）设为每字节 8 位。在我的系统上本来就是这样设置的。

## 给 `read()` 加超时

目前，在返回之前 `read()` 会无限期地等待键盘输入。如果我们想在等待用户输入的同时让屏幕上的内容动起来该怎么办？可以设置超时，让 `read()` 在一段时间内没收到输入就返回。

**步骤 16：`vmin-vtime`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -19,6 +19,8 @@ void enableRawMode() {
   raw.c_oflag &= ~(OPOST);
   raw.c_cflag |= (CS8);
   raw.c_lflag &= ~(ECHO | ICANON | IEXTEN | ISIG);
+  raw.c_cc[VMIN] = 0;
+  raw.c_cc[VTIME] = 1;
 
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
 }
@@ -26,13 +28,15 @@ void enableRawMode() {
 int main() {
   enableRawMode();
 
-  char c;
-  while (read(STDIN_FILENO, &c, 1) == 1 && c != 'q') {
+  while (1) {
+    char c = '\0';
+    read(STDIN_FILENO, &c, 1);
     if (iscntrl(c)) {
       printf("%d\r\n", c);
     } else {
       printf("%d ('%c')\r\n", c, c);
     }
+    if (c == 'q') break;
   }
 
   return 0;
```

`VMIN` 和 `VTIME` 来自 `<termios.h>`。它们是 `c_cc` 字段的索引，该字段代表「控制字符（control characters）」，是一个控制各种终端设置的字节数组。

`VMIN` 设置 `read()` 返回前所需的最少输入字节数。我们把它设为 `0`，这样只要有输入可读，`read()` 就立即返回。`VTIME` 设置 `read()` 返回前最长等待的时间，单位是 1/10 秒，所以我们设为 1/10 秒，即 100 毫秒。如果 `read()` 超时，它会返回 `0`——这也合理，因为它平时的返回值就是读到的字节数。

运行程序时，你能看到 `read()` 多久超时一次。如果不提供任何输入，`read()` 返回时不会给 `c` 赋值，`c` 保持 `0`，于是你会看到不断打印出 `0`。如果你打字很快，会发现每次按键后 `read()` 都立刻返回，并不是每 1/10 秒才能读一个按键。

如果你用的是 **Bash on Windows**，可能会看到 `read()` 仍然阻塞等待输入，它似乎不理会 `VTIME` 的值。好在这对我们的文本编辑器影响不大，因为本来基本也是在阻塞等待输入。

## 错误处理

`enableRawMode()` 现在已经让我们完全进入原始模式了。是时候加上错误处理，把代码整理干净了。

首先，添加一个 `die()` 函数，用于打印错误信息并退出程序。

**步骤 17：`die`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -6,6 +6,11 @@
 
 struct termios orig_termios;
 
+void die(const char *s) {
+  perror(s);
+  exit(1);
+}
+
 void disableRawMode() {
   tcsetattr(STDIN_FILENO, TCSAFLUSH, &orig_termios);
 }
```

`perror()` 来自 `<stdio.h>`，`exit()` 来自 `<stdlib.h>`。

大多数失败的 C 库函数都会设置全局 `errno` 变量来指明错误原因。`perror()` 查看全局 `errno`，打印出相应的描述性错误信息；它还会先打印传入的字符串，用来说明是代码的哪一部分出了错，提供上下文。

打印完错误信息后，我们以退出状态 `1` 退出程序，表示失败（任何非零值都表示失败）。

接下来检查每个库调用是否失败，失败时就调用 `die()`。

**步骤 18：`error-handling`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -1,4 +1,5 @@
 #include <ctype.h>
+#include <errno.h>
 #include <stdio.h>
 #include <stdlib.h>
 #include <termios.h>
@@ -12,11 +13,12 @@ void die(const char *s) {
 }
 
 void disableRawMode() {
-  tcsetattr(STDIN_FILENO, TCSAFLUSH, &orig_termios);
+  if (tcsetattr(STDIN_FILENO, TCSAFLUSH, &orig_termios) == -1)
+    die("tcsetattr");
 }
 
 void enableRawMode() {
-  tcgetattr(STDIN_FILENO, &orig_termios);
+  if (tcgetattr(STDIN_FILENO, &orig_termios) == -1) die("tcgetattr");
   atexit(disableRawMode);
 
   struct termios raw = orig_termios;
@@ -27,7 +29,7 @@ void enableRawMode() {
   raw.c_cc[VMIN] = 0;
   raw.c_cc[VTIME] = 1;
 
-  tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw);
+  if (tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw) == -1) die("tcsetattr");
 }
 
 int main() {
@@ -35,7 +37,7 @@ int main() {
 
   while (1) {
     char c = '\0';
-    read(STDIN_FILENO, &c, 1);
+    if (read(STDIN_FILENO, &c, 1) == -1 && errno != EAGAIN) die("read");
     if (iscntrl(c)) {
       printf("%d\r\n", c);
     } else {
```

`errno` 和 `EAGAIN` 来自 `<errno.h>`。

`tcsetattr()`、`tcgetattr()` 和 `read()` 失败时都返回 `-1`，并设置 `errno` 来指明错误。

在 Cygwin 中，`read()` 超时时会返回 `-1` 且 `errno` 为 `EAGAIN`，而不是像应该的那样直接返回 `0`。为了兼容 Cygwin，我们不把 `EAGAIN` 当作错误。

想让 `tcgetattr()` 失败很简单：给程序传入一个文本文件或管道作为标准输入，而不是终端。传入文件可以运行 `./kilo <kilo.c`，传入管道可以运行 `echo test | ./kilo`。两者都会让 `tcgetattr()` 报出相同的错误，类似 `Inappropriate ioctl for device`。

## 分段

进入原始模式这一章差不多就到这里了。最后要做的是把代码拆分成若干分段（sections）。这样每个 diff 就能更短，因为 diff 中未改动的分段会被折叠成一行。

**步骤 19：`sections`**（可编译，但无可观察效果）

```diff
diff --git a/kilo.c b/kilo.c
--- a/kilo.c
+++ b/kilo.c
@@ -1,3 +1,5 @@
+/*** includes ***/
+
 #include <ctype.h>
 #include <errno.h>
 #include <stdio.h>
@@ -5,8 +7,12 @@
 #include <termios.h>
 #include <unistd.h>
 
+/*** data ***/
+
 struct termios orig_termios;
 
+/*** terminal ***/
+
 void die(const char *s) {
   perror(s);
   exit(1);
@@ -32,6 +38,8 @@ void enableRawMode() {
   if (tcsetattr(STDIN_FILENO, TCSAFLUSH, &raw) == -1) die("tcsetattr");
 }
 
+/*** init ***/
+
 int main() {
   enableRawMode();
 
```

在[下一章](/posts/kilo-tutorial-part-03/)中，我们会继续处理一些底层终端输入/输出，并用它在屏幕上绘制内容、让用户移动光标。

[← 上一篇](/posts/kilo-tutorial-part-01/) | [目录](/posts/kilo-tutorial/) | [下一篇 →](/posts/kilo-tutorial-part-03/)
