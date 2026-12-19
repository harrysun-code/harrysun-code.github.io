---
title: 构建一款完整的游戏：BYTEPATH 教程：第 4 部分 - 练习
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 5/16 部分：练习）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 5/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

在前三篇教程里，我们讲了大量与游戏本身没有直接关系的代码。这些代码都可以独立于你正在制作的游戏而使用，所以我在脑子里把它叫作 `engine`（引擎）代码，尽管它其实算不上真正的引擎。随着游戏开发不断推进，我会持续加入更多属于这一类、可以跨多个游戏复用的代码。如果说这些教程里有什么东西值得你带走，那一定就是这部分代码，而且随着时间推移，它对我自己也非常有用。

在进入下一部分、开始讲游戏本身之前，你需要对前几篇教程教过的一些概念感到熟练，所以这里再给一些练习。

<br>

#### 练习

**52.** 在 `Area` 类中创建一个 `getGameObjects` 函数，工作方式如下：

```lua
-- Get all game objects of the Enemy class
all_enemies = area:getGameObjects(function(e)
    if e:is(Enemy) then
        return true
    end
end)

-- Get all game objects with over 50 HP
healthy_objects = area:getGameObjects(function(e)
    if e.hp and e.hp >= 50 then
        return true
    end
end)
```

它接收一个函数，该函数接受一个游戏对象并对它做某种测试。如果测试结果为 true，那么这个游戏对象就会被加入 `getGameObjects` 运行完毕后返回的表中。

**53.** `a`、`b`、`c`、`d`、`e`、`f` 和 `g` 的值分别是什么？

```lua
a = 1 and 2
b = nil and 2
c = 3 or 4
d = 4 or false
e = nil or 4
f = (4 > 3) and 1 or 2
g = (3 > 4) and 1 or 2
```

**54.** 创建一个名为 `printAll` 的函数，它接收数量不定的参数，并把它们全部打印到控制台。例如，`printAll(1, 2, 3)` 会把 1、2、3 打印到控制台，而 `printAll(1, 2, 3, 4, 5, 6, 7, 8, 9)` 会把 1 到 9 打印到控制台。传入的参数数量未知，而且会变化。

**55.** 和上一题类似，创建一个名为 `printText` 的函数，它接收数量不定的字符串，把它们全部拼接成一个字符串，然后把这单个字符串打印到控制台。

**56.** 如何触发一次垃圾回收周期？

**57.** 如何查看你的 Lua 程序当前占用了多少内存？

**58.** 如何触发一个错误，让程序停止执行并打印出自定义的错误信息？

**59.** 创建一个名为 `Rectangle` 的类，它在被创建的位置绘制一个具有一定宽高的矩形。在屏幕的随机位置创建这个类的 10 个实例，宽高也随机。按下 `d` 键时，应随机删除一个实例。当剩余实例数降为 0 时，再次在屏幕的随机位置创建 10 个新的实例，宽高同样随机。

**60.** 创建一个名为 `Circle` 的类，它在被创建的位置绘制一个具有一定半径的圆。在屏幕的随机位置、以随机半径创建这个类的 10 个实例，并且每创建两个实例之间间隔 0.25 秒。所有实例创建完成后（也就是 2.5 秒后），开始每隔 [0.5, 1] 秒（0.5 到 1 之间的一个随机数）随机删除一个实例。所有实例被删除后，重复整个重新创建这 10 个实例并最终删除它们的过程。这个过程应该永远重复下去。

**61.** 在 `Area` 类中创建一个 `queryCircleArea` 函数，工作方式如下：

```lua
-- Get all objects of class 'Enemy' and 'Projectile' in a circle of 50 radius around point 100, 100
objects = area:queryCircleArea(100, 100, 50, {'Enemy', 'Projectile'})
```

它接收一个 `x`、`y` 位置、一个 `radius`（半径），以及一个包含目标类名称的字符串列表。然后返回所有属于这些类、并且位于以 `x, y` 为圆心、`radius` 为半径的圆内的对象。

**62.** 在 `Area` 类中创建一个 `getClosestGameObject` 函数，工作方式如下：

```lua
-- Get the closest object of class 'Enemy' in a circle of 50 radius around point 100, 100
closest_object = area:getClosestObject(100, 100, 50, {'Enemy'})
```

它接收与 `queryCircleArea` 函数相同的参数，但只返回一个对象（最近的那一个）。

**63.** 在调用一个对象上的方法之前，你会如何检查它是否存在？又如何在使用某个属性的值之前检查它是否存在？

**64.** 只用一个 `for` 循环，如何把一张表的内容写入另一张表？

---

[← 上一篇](/posts/bytepath-part-03/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-05/)
