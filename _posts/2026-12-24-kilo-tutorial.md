---
title: 构建你自己的文本编辑器
date: 2026-12-24
categories: [build-your-own-x]
tags: [构建你自己的文本编辑器]
toc: false
description: 用 C 语言分 184 步从零实现一个文本编辑器（antirez 的 kilo）的完整中文译文，涵盖原始模式、终端输入输出、滚动、搜索与语法高亮。
---

译自 [snaptoken/kilo-tutorial](https://github.com/snaptoken/kilo-tutorial)
欢迎！这是一本带你用 C 语言从零编写文本编辑器的小册子。

我们构建的编辑器是 [antirez 的 kilo](https://antirez.com/news/108)，并做了一些改动。它只有单个文件、约 1000 行 C 代码、无任何依赖，却实现了极简编辑器应有的全部基本功能，还带有语法高亮和搜索功能。

本小册子会带你分 **184 步**完成它。每一步只添加、修改或删除几行代码，大多数步骤之后你都能立刻编译运行，*亲眼看到改动的效果*。

每一步我都会详细讲解，有时讲得相当细致。大可略读或跳过文字说明，因为重点是：**你要亲手从零构建出一个文本编辑器**！途中顺带学到的东西都是额外收获，光是照着敲入改动、观察结果，就已经能学到很多。

关于教程本身（包括卡住时怎么办、去哪里求助），见[附录](/posts/kilo-tutorial-part-08/)。

准备好就开始吧，前往[第 1 章](/posts/kilo-tutorial-part-01/)！

## 目录

1. [第 1 章 环境搭建](/posts/kilo-tutorial-part-01/)
2. [第 2 章 进入原始模式](/posts/kilo-tutorial-part-02/)
3. [第 3 章 原始输入与输出](/posts/kilo-tutorial-part-03/)
4. [第 4 章 文本查看器](/posts/kilo-tutorial-part-04/)
5. [第 5 章 文本编辑器](/posts/kilo-tutorial-part-05/)
6. [第 6 章 搜索](/posts/kilo-tutorial-part-06/)
7. [第 7 章 语法高亮](/posts/kilo-tutorial-part-07/)
8. [第 8 章 附录](/posts/kilo-tutorial-part-08/)
