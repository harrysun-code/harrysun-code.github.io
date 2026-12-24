---
title: 构建你自己的文本编辑器：第 8 章 - 附录
date: 2026-12-24
categories: [build-your-own-x]
tags: [构建你自己的文本编辑器]
toc: true
description: 《构建你自己的文本编辑器》系列第 8/8 章：附录。用 C 语言分 184 步从零构建文本编辑器，译自 antirez 的 kilo。
---
> 本文是《构建你自己的文本编辑器》系列第 8/8 章，译自 [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) [返回目录](/posts/kilo-tutorial/)

# 附录

## diff 是怎么工作的

本教程的每一步都以一个 diff 呈现。diff 展示了要从上一步的代码到达当前步骤所需的改动。下面是一个示例 diff，来自第 7 步：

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

每个 diff 首先包含要编辑的文件名（`"kilo.c"`）、步骤编号（"Step 7"）和步骤名称（`"icanon"`）。在原版网页中，点击文件名可在 GitHub 上查看该步骤的完整源码，点击最右侧的步骤名可在 GitHub 上浏览该步骤的所有文件（本教程只操作一个源文件，所以用处不大）。

头部之后是文件内容：需要添加或修改的行会高亮并带箭头标记；不包含改动的函数会被折叠成一行、隐藏其内容。

需要删除的行会用红色背景、<s>删除线</s>样式并标上 ✕ 表示。当删除行紧邻新增或修改行时不会显示，所以平时不太常见。

每个 diff 底部显示该步骤的编译状态：绿色 "compiles" 表示完成该步后代码应当能编译，运行程序时可以观察到变化；若该步没有可观察的效果，编译状态为蓝色，显示 "compiles, but with no observable effects"；极少数情况下该步骤无法编译，则显示红色 "doesn't compile"。

（本中文版博客把每个步骤的 diff 直接展开为代码块，并在代码块上方标明步骤编号、名称与编译状态。）

## 卡住了怎么办

本教程中有些代码要一字不差地敲出来相当讲究，尤其是还不习惯 C 语言的时候。改某一行时特别容易出错：你以为这行已经改完了，其实漏掉了同一行另一处的小改动。务必慢慢来，把 diff 中改动的部分与自己的代码*逐字符*对照，确认完全一致。

如果怀疑自己犯了错，却不知道错在哪、也不知道错在多少步之前，就该让计算机帮你对比：把你写的 `kilo.c` 与教程当前步骤的 `kilo.c` 做一次 diff。[kilo-src](https://github.com/snaptoken/kilo-src) 仓库包含教程每一步的 `kilo.c` 源码。

这需要用到 `git`。安装 `git`（假设已完成[第 1 章](/posts/kilo-tutorial-part-01/)）：在 **Ubuntu / Bash on Windows** 上运行 `sudo apt-get install git`；在 **Cygwin** 上重新运行安装程序并勾选 `git` 包；在 **macOS** 上，安装命令行工具时应该已经装好了 `git`。

装好 `git` 后，运行 `git clone https://github.com/snaptoken/kilo-src` 克隆 [kilo-src](https://github.com/snaptoken/kilo-src) 仓库，再用 `cd kilo-src` 进入。该仓库为每一步都有一个[标签（tag）](https://git-scm.com/book/en/v2/Git-Basics-Tagging)，把步骤名指向对应提交的快照。所以要获取名为 `icanon` 的步骤源码，运行 `git checkout icanon`，此时 `kilo.c` 就包含该步骤的代码。可以用类似 `git diff --no-index -b ../path/to/your/kilo.c kilo.c` 的命令把自己的 `kilo.c` 与它对比，结果显示的就是需要如何修改自己的 `kilo.c` 才能与仓库中的一致。`-b` 选项忽略空白差异，所以即便缩进风格与教程不同也没关系。

## 到哪里求助

如果遇到问题，欢迎在教程的 [GitHub 仓库](https://github.com/snaptoken/kilo-tutorial) 里提一个 [issue](https://github.com/snaptoken/kilo-tutorial/issues) 提问。

如果不想用 GitHub，也可以直接[给我发邮件](mailto:jeremy.ruten@gmail.com)。

## 可以自行添加的功能点子

如果你想自己扩展 `kilo`，我建议先真正把 `kilo` *当作*文本编辑器用上一阵子。很快你就会深切体会到，自己习以为常、但 `kilo` 里缺失的各种功能——那些就是你该尝试添加的功能。并且，写 `kilo.c` 时也该用 `kilo` 来写。

如果还在找灵感，这里有一小份清单，大致按难度递增排列：

* **更多文件类型**：往 `HLDB` 数组中添加你喜欢的语言的语法高亮规则。
* **行号**：在文件每一行左侧显示行号。
* **软缩进**：如果你喜欢用空格代替制表符，让 <kbd>Tab</kbd> 键插入空格而不是 `\t`，也可以让 <kbd>Backspace</kbd> 一次删掉相当于一个 <kbd>Tab</kbd> 的空格数。
* **自动缩进**：另起新行时，缩进到与上一行相同的层级。
* **硬换行**：当用户即将输入到屏幕边缘之外时，在文本中插入换行符，尽量不要在单词中间断行。
* **软换行**：当某一行比屏幕宽时，用屏幕上的多行来显示它，而不是水平滚动。
* **使用 ncurses**：[ncurses](https://en.wikipedia.org/wiki/Ncurses) 库替你处理大量底层终端交互，让程序更具可移植性。
* **复制与粘贴**：让用户能够选中文本，按 <kbd>Ctrl-C</kbd> 复制选中的内容，按 <kbd>Ctrl-V</kbd> 粘贴。
* **配置文件**：让 `kilo` 读取一个配置文件（比如叫 `.kilorc`）来设置目前是常量的选项，如 `KILO_TAB_STOP` 和 `KILO_QUIT_TIMES`，并让更多东西可配置。
* **模式化编辑**：如果你喜欢 [vim](https://www.vim.org/)，可以让 `kilo` 更像 vim：按 <kbd>i</kbd> 进入「插入模式」，按 <kbd>Escape</kbd> 回到「普通模式」，然后逐步添加你喜欢的 vim 命令，从基础移动命令（<kbd>h</kbd><kbd>j</kbd><kbd>k</kbd><kbd>l</kbd>）开始。
* **多缓冲区**：允许同时打开多个文件，并提供在它们之间切换的方式。

## 更多类似的教程

我计划制作更多类似的教程，都会发布在 [viewsourcecode.org/snaptoken](https://viewsourcecode.org/snaptoken)。那里有一个链接，可以订阅邮件，以便在新教程发布时收到通知；还列有世界各地其他人撰写的类似教程。

接下来的教程会与本篇略有不同：例如可能是一个用 700 行 shell 脚本写成的[密码管理器](https://passwordstore.org)，也可能是只用一大块混淆过的 Ruby 实现的 [Web 微框架](https://github.com/camping/camping)。

这些教程的共同点，是循序渐进、自己动手地阅读并理解真实开源软件项目的代码。如果有一种像乐高那样、拼装的不是实体结构而是*程序*的玩具，我觉得 "snaptoken" 会是个很棒的名字。这正是我想通过这类教程营造的体验。

## 如何贡献

欢迎各种贡献，无论是文字、代码还是 HTML/CSS 的修改。

正文位于 [kilo-tutorial](https://github.com/snaptoken/kilo-tutorial) 仓库的 `doc/` 目录，每章是一个 Markdown（`.md`）文件。

HTML/CSS 位于 `doc/html_in/` 目录。

代码位于 `steps.diff`，不宜手工编辑，它由名为 [leg](https://github.com/yjerem/leg) 的程序生成。

如果你要对正文做较大改动，大概需要生成最终的静态 HTML 文件来预览效果。用 `leg` 生成 HTML 输出的方法如下：

1. 需要安装 [Ruby](https://www.ruby-lang.org/en/documentation/installation/)。
2. 运行 `gem install snaptoken` 安装 `leg` 可执行文件（可能需要 `sudo`）。
3. 在 `kilo-tutorial` 仓库中运行 `leg doc`，即可在 `doc/html_out/` 和 `doc/html_offline/` 中生成静态 HTML 文件。
4. 运行 `leg doc` 时，每一步的 diff 会缓存到一个隐藏文件中，因此只要只改动 `doc/` 目录下的文件，就可以运行 `leg doc -c` 使用缓存的 diff，大幅加快 HTML 生成速度。

如果只是对文字做一点小修正，不必走这一整套流程，直接修改对应章节的 Markdown 文件并[提交 pull request](https://github.com/snaptoken/kilo-tutorial/pulls) 即可。

## 致谢

[antirez](https://invece.org/) 是 [kilo](https://github.com/antirez/kilo) 的作者。他写了一篇[博客文章](https://antirez.com/news/108)介绍它，讲述自己如何复用另外两个项目的代码，在几个本已忙碌的周末里花短短几小时拼出了 `kilo`。它不像编程教程里常见的那种一尘不染的代码，但我恰恰喜欢它这个样子。我最初只想把这份教程当成他代码的实验性文档，后来为了阅读体验开始到处改动代码，才逐渐变了味。

我采用了提交到 `kilo` GitHub 页面的许多[补丁](https://github.com/antirez/kilo/pulls)来修复各种 bug；[openemacs](https://github.com/dvwallin/openemacs) 项目（`kilo` 的一个 fork）也作为参考提供了帮助。

我用 [redcarpet](https://github.com/vmg/redcarpet) 把教程的 Markdown 源码渲染成 HTML，并用 [rouge](https://github.com/jneen/rouge) 做语法高亮。

想更多了解作者，可以访问 [viewsourcecode.org](https://viewsourcecode.org)。

## 许可

`kilo` 源代码采用 [BSD 2-Clause](https://github.com/snaptoken/kilo-tutorial/blob/master/steps.diff.LICENSE) 许可发布。

教程的其余部分采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。

[← 上一篇](/posts/kilo-tutorial-part-07/) | [目录](/posts/kilo-tutorial/) | [系列目录 →](/posts/kilo-tutorial/)
