---
title: 构建一个简单的数据库
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一个简单的数据库]
toc: false
description: 用 C 语言从零开始编写一个 SQLite 克隆的完整译文：REPL、SQL 编译器、虚拟机、B 树与拆分实现。
---

译自 [cstack/db_tutorial](https://github.com/cstack/db_tutorial)

- 数据是以什么格式保存的？（在内存中和在磁盘上）
- 数据什么时候从内存移到磁盘？
- 为什么每张表只能有一个主键？
- 事务回滚是怎么实现的？
- 索引是以什么格式组织的？
- 全表扫描在什么时候、以什么方式发生？
- 预编译语句（prepared statement）以什么格式保存？

简而言之，数据库到底是怎么**工作**的？

我用 C 语言从零开始编写一个 [sqlite](https://www.sqlite.org/arch.html) 的克隆，以便理解其中的原理，并把过程记录下来。


> "凡我不能创造的，我就不能理解。" —— [理查德·费曼](https://en.m.wikiquote.org/wiki/Richard_Feynman)

![sqlite 架构 (https://www.sqlite.org/arch.html)](/assets/img/db-tutorial/arch2.gif)
*图：sqlite 架构 (https://www.sqlite.org/arch.html)*


## 目录

1. [第 1 部分 - 简介与搭建 REPL](/posts/db-tutorial-part-01/)
2. [第 2 部分 - 世界上最简 SQL 编译器与虚拟机](/posts/db-tutorial-part-02/)
3. [第 3 部分 - 内存中的、仅追加的、单表数据库](/posts/db-tutorial-part-03/)
4. [第 4 部分 - 我们的首批测试（以及 Bug）](/posts/db-tutorial-part-04/)
5. [第 5 部分 - 持久化到磁盘](/posts/db-tutorial-part-05/)
6. [第 6 部分 - 游标抽象](/posts/db-tutorial-part-06/)
7. [第 7 部分 - B 树入门](/posts/db-tutorial-part-07/)
8. [第 8 部分 - B 树叶节点格式](/posts/db-tutorial-part-08/)
9. [第 9 部分 - 二分查找与重复键](/posts/db-tutorial-part-09/)
10. [第 10 部分 - 拆分叶节点](/posts/db-tutorial-part-10/)
11. [第 11 部分 - 递归搜索 B 树](/posts/db-tutorial-part-11/)
12. [第 12 部分 - 扫描多层 B 树](/posts/db-tutorial-part-12/)
13. [第 13 部分 - 拆分后更新父节点](/posts/db-tutorial-part-13/)
14. [第 14 部分 - 拆分内部节点](/posts/db-tutorial-part-14/)
15. [第 15 部分 - 接下来去哪里](/posts/db-tutorial-part-15/)
