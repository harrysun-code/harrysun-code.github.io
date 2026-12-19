---
title: 构建一款完整的游戏：BYTEPATH 教程：第 0 部分 - 简介
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 1/16 部分：简介）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 1/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

本教程系列将带你用 [Lua](https://www.lua.org/) 和 [LÖVE](https://love2d.org/) 从零制作一款完整的游戏。它面向有一定编程经验、但刚接触游戏开发的程序员，也适合已有其他语言或框架经验、想更好理解 Lua 和 LÖVE 的游戏开发者。

我们要做的游戏是 [Bit Blaster XL](https://store.steampowered.com/app/433950/) 与[《流放之路》的天赋树](https://www.pathofexile.com/passive-skill-tree)的混合体。它足够简单，能用若干篇文章讲完而不会拖得太长；但也包含足够多的内容，足以让初学者面对代码时感到吃力，甚至在完成之前就放弃。

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41509911-caf3c20a-7231-11e8-96b9-d70596f753f5.gif" alt="教程配图">
</p>

它的复杂度也处在一个多数游戏开发教程不会覆盖的层级。初学者在游戏开发起步时遇到的多数问题都和范围有关。通常的建议是从小项目做起、逐步进阶；这固然是个好主意，但如果你感兴趣的项目类型没法再缩小，那么能引导你解决其中问题的资源就非常少了。

就我而言，我一直对包含大量物品/被动技能/技能的游戏感兴趣，所以在刚入门时，很难想出一个好的代码结构，让自己不至于迷失。希望这些教程能在这一点上帮到一些人。

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41509912-cb151f9a-7231-11e8-8da7-1e8ec671bfaa.gif" alt="教程配图">
</p>

<br>

#### 前置要求

开始之前，你需要具备一些编程知识：

* 编程基础，例如变量、循环、条件判断、基本数据结构等；

* 面向对象编程基础，例如理解类、实例、属性和方法是什么；

* 以及最基础的 Lua 知识，[这份快速教程](https://learnxinyminutes.com/docs/lua/)应该就够了。

也就是说，这篇教程并不适合完全刚学编程的人。另外，本系列会包含练习。如果你曾经遇到“读完教程却不知道下一步该做什么”的情况，那很可能是因为教程没有练习；如果你不想在这里重蹈覆辙，我建议至少试着做一做。

<p align="center">
<img src="https://i.imgur.com/9E8Stns.gif" alt="教程配图">
</p>

<br>

---

* ### [BYTEPATH 在 Steam 上](https://store.steampowered.com/app/760330/BYTEPATH/)

* ### [教程配套文件](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

##### [r/programming 上的讨论](https://www.reddit.com/r/programming/comments/7xip6o/i_wrote_a_tutorial_on_how_to_make_a_complete_game/)

##### [Hacker News 上的讨论](https://news.ycombinator.com/item?id=16404230)

##### [r/gamedev 上的讨论](https://www.reddit.com/r/gamedev/comments/7ximye/i_wrote_a_tutorial_on_how_to_make_a_complete_game/)

---

[目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-01/)
