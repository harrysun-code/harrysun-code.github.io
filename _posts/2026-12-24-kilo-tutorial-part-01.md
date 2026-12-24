---
title: 构建你自己的文本编辑器：第 1 章 - 环境搭建
date: 2026-12-24
categories: [build-your-own-x]
tags: [构建你自己的文本编辑器]
toc: true
description: 《构建你自己的文本编辑器》系列第 1/8 章：环境搭建。用 C 语言分 184 步从零构建文本编辑器，译自 antirez 的 kilo。
---
> 本文是《构建你自己的文本编辑器》系列第 1/8 章，译自 [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) [返回目录](/posts/kilo-tutorial/)

# 环境搭建

![乐高说明书第 1 步：单独的一块乐高积木](/assets/img/kilo-tutorial/lego-step-one.png)

啊哈，第 1 步。你难道不喜欢从一张白纸重新开始吗？再挑出那块独一无二的积木，打算在它之上建起整座宫殿？

可惜的是，在构建*计算机程序*时，第 1 步可能会变得……复杂又让人头疼。你必须确保环境已经为所用的编程语言配置妥当，还得弄清楚如何在这个环境里编译并运行程序。

好在我们开发的程序不依赖任何外部库，所以除了 C 编译器及随附的标准库之外，什么都不需要（我们还会用到 `make` 程序）。要检查是否已安装 C 编译器，可以在命令行运行 `cc --version`（`cc` 代表 "C Compiler"）。要检查是否有 `make`，运行 `make -v`。

## 如何安装 C 编译器……

### ……在 Windows 上

你**需要在 Windows 中安装某种 Linux 环境**。因为我们的文本编辑器要通过 `<termios.h>` 头文件与终端进行底层交互，而这个头文件在 Windows 上不可用。我建议使用 [Bash on Windows](https://msdn.microsoft.com/en-us/commandline/wsl/about) 或 [Cygwin](https://www.cygwin.com/)。

**Bash on Windows**：仅适用于 64 位 Windows 10。参见[安装指南](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide)。安装之后，想进入 Linux 环境时就在命令行运行 `bash`。在 `bash` 里运行 `sudo apt-get install gcc make` 来安装 GNU 编译器套件和 `make` 程序。如果 `sudo` 执行任何命令都要等很久，可能需要[修复你的 /etc/hosts 文件](https://superuser.com/questions/1108197)。

**Cygwin**：从 [cygwin.com/install.html](https://cygwin.com/install.html) 下载安装程序。当安装程序要求选择要安装的软件包时，在 `devel` 分类中勾选 `gcc-core` 和 `make`。要使用 Cygwin，必须运行 Cygwin 终端程序。与 Bash on Windows 不同，Cygwin 的主目录与 Windows 主目录是分开的。如果你把 Cygwin 装在 `C:\cygwin64`，那么主目录就是 `C:\cygwin64\home\yourname`。所以如果你想用 Cygwin 之外的文本编辑器写代码，就得把文件保存到那里。

### ……在 macOS 上

当你尝试运行 `cc` 命令时，应该会弹出一个窗口，询问是否要安装命令行开发者工具。也可以运行 `xcode-select --install` 让这个窗口弹出来。然后点「安装」，它就会安装 C 编译器、`make` 等工具。

### ……在 Linux 上

在 Ubuntu 上运行 `sudo apt-get install gcc make`。其他发行版通常也提供 `gcc` 和 `make` 软件包。

## `main()` 函数

新建一个名为 `kilo.c` 的文件，给它一个 `main()` 函数（`kilo` 是我们要构建的文本编辑器的名字）。

**步骤 1：`main`**（可编译）

```diff
diff --git a/kilo.c b/kilo.c
new file mode 100644
--- /dev/null
+++ b/kilo.c
@@ -0,0 +1,3 @@
+int main() {
+  return 0;
+}
```

在 C 语言中，所有可执行代码都必须放在函数里。C 的 `main()` 函数很特殊：它是运行程序时默认的起点。当你从 `main()` 函数 `return` 时，程序退出，并把返回的整数交还给操作系统。返回值 `0` 表示成功。

C 是编译型语言。这意味着我们需要把程序交给 C 编译器，把它变成可执行文件，然后像在命令行运行其他程序一样运行这个可执行文件。

要编译 `kilo.c`，在 shell 中运行 `cc kilo.c -o kilo`。如果没有错误，就会生成一个名为 `kilo` 的可执行文件。`-o` 代表 "output"（输出），用来指定输出的可执行文件名。

要运行 `kilo`，在 shell 中输入 `./kilo` 并按 <kbd>Enter</kbd>。程序不会输出任何内容，但你可以运行 `echo $?` 检查退出状态（即 `main()` 的返回值），应该会打印 `0`。

## 使用 `make` 编译

每次重新编译都要敲一遍 `cc kilo.c -o kilo`，很快就会腻。`make` 程序让你只需运行 `make`，它就会替你编译程序。你只需要提供一个 `Makefile`，告诉它如何编译。

新建一个文件名就叫 `Makefile` 的文件，内容如下。

**步骤 2：`make`**（可编译）

```diff
diff --git a/Makefile b/Makefile
new file mode 100644
--- /dev/null
+++ b/Makefile
@@ -0,0 +1,2 @@
+kilo: kilo.c
+	$(CC) kilo.c -o kilo -Wall -Wextra -pedantic -std=c99
```

第一行说明我们要构建的目标是 `kilo`，而构建它需要 `kilo.c`。第二行指定了实际把 `kilo.c` 编译成 `kilo` 所要执行的命令。务必用真正的制表符（tab）缩进第二行，而不要用空格。C 文件可以随意缩进，但 `Makefile` 必须使用 tab。

我们在编译命令中加了一些选项：

* `$(CC)` 是 `make` 默认展开为 `cc` 的变量。
* `-Wall` 代表 "**all** **W**arnings"（**所有警告**），让编译器在遇到语法上未必出错、但属于不良或可疑 C 语言用法（例如使用未初始化的变量）时发出警告。
* `-Wextra` 和 `-pedantic` 会开启更多警告。本教程的每一步中，只要程序能编译，除了某些情况下的「未使用变量」警告外，不应该出现其他警告。如果出现了别的警告，请检查代码是否与该步骤的代码完全一致。
* `-std=c99` 指定我们使用的 **st**an**d**ard（标准）C 语言版本，即 [C99](https://en.wikipedia.org/wiki/C99)。C99 允许在函数内的任意位置声明变量，而 [ANSI C](https://en.wikipedia.org/wiki/ANSI_C) 要求所有变量都必须在函数或代码块的开头声明。

现在有了 `Makefile`，试着运行 `make` 来编译程序。

它可能会输出 ``make: `kilo' is up to date.``。通过查看各文件的最后修改时间，它能判断出当前版本的 `kilo.c` 已经编译过了。如果 `kilo` 的最后修改时间晚于 `kilo.c`，`make` 就认为 `kilo.c` 已经编译好，于是不再执行编译命令；如果 `kilo.c` 的修改时间更晚，`make` 就会重新编译 `kilo.c`。当项目很大、由许多不同组件构成时，这一特性就更有用了：只改动某个组件的源码时，其余组件不必反复重编。

试着把 `kilo.c` 的返回值改成 `0` 以外的数字，然后运行 `make`，应该会看到它重新编译。运行 `./kilo`，再用 `echo $?` 看看是否得到了你改成的那个数字。之后把它改回 `0`，重新编译，确认返回值又变回 `0`。

本教程的每一步之后，你都要重新编译 `kilo.c`，看看有没有报错，然后运行 `./kilo`。很容易忘记重新编译，直接运行 `./kilo`，然后纳闷为什么对 `kilo.c` 的改动似乎毫无效果。只有重新编译，`kilo.c` 中的改动才会体现在 `kilo` 中。

在[下一章](/posts/kilo-tutorial-part-02/)中，我们要让终端进入*原始模式（raw mode）*，并读取用户按下的单个按键。

[← 系列目录](/posts/kilo-tutorial/) | [目录](/posts/kilo-tutorial/) | [下一篇 →](/posts/kilo-tutorial-part-02/)
