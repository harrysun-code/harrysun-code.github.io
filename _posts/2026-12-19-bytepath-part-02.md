---
title: 构建一款完整的游戏：BYTEPATH 教程：第 2 部分 - 库
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 3/16 部分：库）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 3/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

本文中我们会介绍几个项目必需的 Lua/LÖVE 库，同时也会探讨一些 Lua 特有的、你应当逐渐习惯的思路。到本文结束时一共会用到 4 个库，目标之一就是让你习惯于下载别人写的库、阅读它们的文档、弄清楚它们如何工作，以及如何在自己的游戏里使用。Lua 和 LÖVE 本身并不自带大量功能，所以下载别人写的代码并使用它们是一件非常常见且必要的事。

<br>

#### 面向对象

这里我首先要讲的是面向对象。在 Lua 中实现面向对象有非常多种方式，但我打算直接用一个库。我最喜欢的 OOP 库是 [rxi/classic](https://github.com/rxi/classic)，因为它小巧而有效。安装它只需下载下来，把 `classic` 文件夹丢进项目文件夹即可。通常我会建一个 `libraries` 文件夹，把所有库都放在那里。

完成后，你可以在 `main.lua` 顶部这样把库导入游戏：

```lua
Object = require 'libraries/classic/classic'
```

正如它的 GitHub 页面所说，你可以用这个库做所有常规的 OOP 操作，而且都能正常工作。创建新类时我通常在单独的文件里做，并把文件放在 `objects` 文件夹中。例如，创建一个 `Test` 类并实例化一次，看起来像这样：

```lua
-- in objects/Test.lua
Test = Object:extend()

function Test:new()

end

function Test:update(dt)

end

function Test:draw()

end
```

```lua
-- in main.lua
Object = require 'libraries/classic/classic'
require 'objects/Test'

function love.load()
    test_instance = Test()
end
```

所以当 `main.lua` 中调用 `require 'objects/Test'` 时，`Test.lua` 文件里定义的一切都会发生，也就是说 `Test` 全局变量现在包含了 Test 类的定义。对于这个游戏，每个类定义都会这样做，这意味着类名必须唯一，因为它们绑定到全局变量。如果你不想这么做，可以改成下面这样：

```lua
-- in objects/Test.lua
local Test = Object:extend()
...
return Test
```

```lua
-- in main.lua
Test = require 'objects/Test'
```

通过在 `Test.lua` 中把 `Test` 变量定义为 local，它就不会绑定到全局变量，这意味着在 `main.lua` 中 require 它时，你可以把它绑定成任意名字。在 `Test.lua` 脚本末尾返回这个局部变量，于是在 `main.lua` 中声明 `Test = require 'objects/Test'` 时，Test 类的定义就被赋给了全局变量 `Test`。

有时候，比如给别人写库时，这是更好的做法，这样你就不会用自己库里的变量污染别人的全局状态。classic 也是这么做的，所以你必须通过把它赋给 `Object` 变量来初始化它。这样做有一个好处：既然我们是把库赋给一个变量，如果你愿意，完全可以把 `Object` 命名为 `Class`，这样类定义就会写成 `Test = Class:extend()`。

我做的最后一件事是把所有类的 require 过程自动化。要把一个类加入环境，你需要输入 `require 'objects/ClassName'`。问题在于类会有很多个，每个都手打一遍很累。所以可以像下面这样做来自动化这个过程：

```lua
function love.load()
    local object_files = {}
    recursiveEnumerate('objects', object_files)
end

function recursiveEnumerate(folder, file_list)
    local items = love.filesystem.getDirectoryItems(folder)
    for _, item in ipairs(items) do
        local file = folder .. '/' .. item
        if love.filesystem.isFile(file) then
            table.insert(file_list, file)
        elseif love.filesystem.isDirectory(file) then
            recursiveEnumerate(file, file_list)
        end
    end
end
```

我们来拆解一下。`recursiveEnumerate` 函数递归枚举给定文件夹内的所有文件，并把它们作为字符串添加到一张表里。它使用了 [LÖVE 的 filesystem 模块](https://love2d.org/wiki/love.filesystem)，其中包含很多做这类事情的有用函数。

循环内的第一行列出给定文件夹中的所有文件和文件夹，并通过 [`love.filesystem.getDirectoryItems`](https://love2d.org/wiki/love.filesystem.getDirectoryItems) 以字符串表的形式返回。接着，它遍历所有这些项，通过把 `folder` 字符串和 `item` 字符串拼接起来（Lua 中的字符串拼接使用 `..`）得到每一项的完整路径。

假设 folder 字符串是 `'objects'`，而 `objects` 文件夹里只有一个名为 `GameObject.lua` 的文件。那么 `items` 列表看起来会是 `items = {'GameObject.lua'}`。遍历这个列表时，`local file = folder .. '/' .. item` 这一行会解析成 `local file = 'objects/GameObject.lua'`，也就是该文件的完整路径。

然后，这个完整路径被用来通过 [`love.filesystem.isFile`](https://love2d.org/wiki/love.filesystem.isFile) 和 [`love.filesystem.isDirectory`](https://love2d.org/wiki/love.filesystem.isDirectory) 函数判断它是文件还是目录。如果是文件，就简单加入调用方传进来的 `file_list` 表；否则再次调用 `recursiveEnumerate`，不过这次把这个路径作为 `folder` 变量。运行完成后，`file_list` 表里就装满了对应 `folder` 内所有文件路径的字符串。在我们的例子里，`object_files` 变量会是一张装满字符串的表格，对应 `objects` 文件夹中的所有类。

还差一步，那就是取出所有这些路径并 require 它们：

```lua
function love.load()
    local object_files = {}
    recursiveEnumerate('objects', object_files)
    requireFiles(object_files)
end

function requireFiles(files)
    for _, file in ipairs(files) do
        local file = file:sub(1, -5)
        require(file)
    end
end
```

这要直接得多。它只是遍历这些文件并对它们调用 `require`。唯一要做的就是去掉字符串末尾的 `.lua`，因为如果留着它，`require` 函数会报错。完成这件事的是 `local file = file:sub(1, -5)` 这一行，它使用了 Lua 内置的[字符串函数](https://lua-users.org/wiki/StringLibraryTutorial)之一。这样做完之后，`objects` 文件夹里定义的所有类都能自动加载。`recursiveEnumerate` 函数后面还会被用来自动加载其他资源，比如图片、声音和着色器。

<br>

##### 面向对象练习

**6.** 创建一个 `Circle` 类，它的构造函数接收 `x`、`y` 和 `radius` 三个参数，具有 `x`、`y`、`radius` 和 `creation_time` 属性，并且有 `update` 和 `draw` 方法。`x`、`y`、`radius` 应该设置为传入的参数，而 `creation_time` 应设置为实例创建时经过的时间（见 [love.timer](https://love2d.org/wiki/love.timer)）。`update` 方法应该接收一个 `dt` 参数，`draw` 函数应该画一个以 `x, y` 为圆心、`radius` 为半径的白色填充圆（见 [love.graphics](https://love2d.org/wiki/love.graphics)）。这个 `Circle` 类的一个实例应该在 400, 300 的位置以半径 50 创建，并且应该被更新和绘制到屏幕上。屏幕看起来应该像这样：

<p align="center">
<img src="https://i.imgur.com/DVWMmIc.png" alt="教程配图"/>
</p>

**7.** 创建一个继承自 `Circle` 类的 `HyperCircle` 类。`HyperCircle` 和 `Circle` 一样，只是它的外围还会画一个外环。它的构造函数额外接收 `line_width` 和 `outer_radius` 两个参数。这个 `HyperCircle` 类的一个实例应该在 400, 300 的位置以半径 50、线宽 10、外半径 120 创建。屏幕看起来应该像这样：

<p align="center">
<img src="https://i.imgur.com/9yC6Aq2.png" alt="教程配图"/>
</p>

**8.** Lua 中 `:` 运算符的作用是什么？它和 `.` 有什么不同，什么时候该用哪一个？

**9.** 假设我们有如下代码：

```lua
function createCounterTable()
    return {
        value = 1,
        increment = function(self) self.value = self.value + 1 end,
    }
end

function love.load()
    counter_table = createCounterTable()
    counter_table:increment()
end
```

`counter_table.value` 的值是多少？为什么 `increment` 函数会接收一个名为 `self` 的参数？这个参数能换成别的名字吗？在这个例子里 `self` 代表的是什么变量？

**10.** 创建一个函数，返回一个包含 `a`、`b`、`c` 和 `sum` 属性的表。`a`、`b`、`c` 分别初始化为 1、2、3，`sum` 应该是一个把 `a`、`b`、`c` 加在一起的函数。求和的最终结果应存储在表的 `c` 属性中（也就是说，做完这一切后，表里的 `c` 属性值为 6）。

**11.** 如果一个类有一个名为 `someMethod` 的方法，它是否还能有一个同名的属性？如果不能，为什么？

**12.** Lua 中的全局表是什么？

**13.** 按照我们让类自动加载的方式，每当一个类继承自另一个类时，我们的代码看起来像这样：

```lua
SomeClass = ParentClass:extend()
```

当这一行被处理时，是否有保证 `ParentClass` 变量已经定义？换句话说，是否有保证 `ParentClass` 在 `SomeClass` 之前被 require？如果有，这种保证是什么？如果没有，可以做什么来修复这个问题？

**14.** 假设所有类文件都不把类定义为全局，而是定义为局部，像这样：

```lua
local ClassName = Object:extend()
...
return ClassName
```

那么 `requireFiles` 函数需要怎么修改，才能让我们依然能自动加载所有类？

<br>

#### 输入

现在来看如何处理输入。在 LÖVE 里默认做法是通过几个回调。当这些回调函数被定义后，相关事件发生时它们就会被调用，然后你可以在里面接入游戏逻辑，做任何你想做的事：

```lua
function love.load()

end

function love.update(dt)

end

function love.draw()

end

function love.keypressed(key)
    print(key)
end

function love.keyreleased(key)
    print(key)
end

function love.mousepressed(x, y, button)
    print(x, y, button)
end

function love.mousereleased(x, y, button)
    print(x, y, button)
end
```

所以在这种情况下，每当你按下一个键或点击屏幕上的任何地方，相关信息都会被打印到控制台。我一直以来对这种做法最大的不满在于，它迫使你把所有需要接收输入的操作都围绕这些回调来组织。

举个例子，假设你有一个 `game` 对象，它内部有一个 `level` 对象，而 level 内部有一个 `player` 对象。要让 player 对象接收键盘输入，这三个对象都需要定义那两个键盘相关的回调，因为在顶层你只想在 `love.keypressed` 里调用 `game:keypressed`，因为你不想让下层知道 level 或 player 的存在。所以我创建了[一个库](https://github.com/adonaac/boipushy)来解决这个问题。你可以像安装前面那个库一样下载并安装它。下面是几个用法示例：

```lua
function love.load()
    input = Input()
    input:bind('mouse1', 'test')
end

function love.update(dt)
    if input:pressed('test') then print('pressed') end
    if input:released('test') then print('released') end
    if input:down('test') then print('down') end
end
```

这个库所做的是：不再依赖回调函数来处理输入，而是简单地询问某个键在这一帧是否被按下，并得到 true 或 false 的回答。在上面的例子里，在你按下 `mouse1` 按钮的那一帧，`pressed` 会被打印到屏幕上；在你松开它的那一帧，`released` 会被打印。在其他所有没有发生按下动作的帧里，`input:pressed` 或 `input:released` 调用都会返回 false，因此条件语句里的内容不会执行。`input:down` 函数也类似，只不过它在按钮被按住的每一帧都返回 true，否则返回 false。

很多时候，你希望某个按键被按住时以特定间隔重复触发某种行为，而不是每帧都发生。为此你可以这样使用 `down` 函数：

```lua
function love.update(dt)
    if input:down('test', 0.5) then print('test event') end
end
```

所以在这个例子里，一旦绑定到 `test` 动作的键被按住，每 0.5 秒 `test event` 就会被打印到控制台。

<br>

##### 输入练习

**15.** 假设我们有如下代码：

```lua
function love.load()
    input = Input()
    input:bind('mouse1', function() print(love.math.random()) end)
end
```

按下 `mouse1` 时会发生什么？松开时呢？按住时呢？

**16.** 把小键盘的 `+` 键绑定到一个名为 `add` 的动作，然后在 `add` 动作键被按住时，每 `0.25` 秒把名为 `sum` 的变量（初始为 0）加 1。每次 `sum` 增加时都把它的值打印到控制台。

**17.** 能把多个键绑定到同一个动作吗？如果不能，为什么？能把多个动作绑定到同一个键吗？如果不能，为什么？

**18.** 如果你有游戏手柄，把它的方向键（fup、fdown 等）绑定到 `up`、`left`、`right` 和 `down` 动作，然后在每次按下按钮时把动作名称打印到控制台。

**19.** 如果你有游戏手柄，把它的一个扳机键（l2、r2）绑定到一个名为 `trigger` 的动作。扳机键返回的是 0 到 1 之间的值，而不是表示是否被按下的布尔值。你会怎么取得这个值？

**20.** 重复上一题，但换成左右摇杆的水平与垂直位置。

<br>

#### 计时器

接下来另一块关键代码是通用的计时函数。这里我会用 [hump](https://github.com/vrld/hump)，更具体地说是 [hump.timer](https://hump.readthedocs.io/en/latest/timer.html)。

```lua
Timer = require 'libraries/hump/timer'

function love.load()
    timer = Timer()
end

function love.update(dt)
    timer:update(dt)
end
```

根据文档，它既可以直接通过 `Timer` 变量使用，也可以实例化出一个新的计时器。我决定采用后者。我会用这个全局 `timer` 变量处理全局计时器，而当对象内部（比如 Player 类里）需要计时器时，它会实例化一个自己的局部计时器。

整个游戏中使用最多的计时函数是 [`after`](https://hump.readthedocs.io/en/latest/timer.html#Timer.after)、[`every`](https://hump.readthedocs.io/en/latest/timer.html#Timer.every) 和 [`tween`](https://hump.readthedocs.io/en/latest/timer.html#Timer.tween)。虽然我个人不用 [`script`](https://hump.readthedocs.io/en/latest/timer.html#Timer.script) 函数，但有些人可能觉得它有用，所以也值得一提。我们逐个来看：

```lua
function love.load()
    timer = Timer()
    timer:after(2, function() print(love.math.random()) end)
end
```

`after` 非常直观。它接收一个数字和一个函数，并在该数字秒数之后执行这个函数。在上面的例子里，游戏运行 2 秒后会有一个随机数打印到控制台。`after` 一个很酷的用法是可以把多个 `after` 串起来，比如：

```lua
function love.load()
    timer = Timer()
    timer:after(2, function()
        print(love.math.random())
        timer:after(1, function()
            print(love.math.random())
            timer:after(1, function()
                print(love.math.random())
            end)
        end)
    end)
end
```

在这个例子里，开始 2 秒后会打印一个随机数，然后 1 秒后再打印一个（距开始 3 秒），最后再过 1 秒打印一个（距开始 4 秒）。这有点类似 `script` 函数做的事，所以你可以选自己更喜欢的方式。

```lua
function love.load()
    timer = Timer()
    timer:every(1, function() print(love.math.random()) end)
end
```

在这个例子里，每 1 秒会打印一个随机数。和 `after` 函数一样，它接收一个数字和一个函数，并在该数字秒数之后执行函数。它还可以选择接收第三个参数，表示脉冲的次数，例如：

```lua
function love.load()
    timer = Timer()
    timer:every(1, function() print(love.math.random()) end, 5)
end
```

这只会打印 5 个数字，在前 5 次脉冲时各打印一个。让 `every` 函数停止脉冲而不指定运行次数的方法之一，是让它返回 false。这在停止条件不固定、或者在调用 `every` 时还不知道的情况下很有用。

另一种获得 `every` 函数行为的方式是通过 `after` 函数，像这样：

```lua
function love.load()
    timer = Timer()
    timer:after(1, function(f)
        print(love.math.random())
        timer:after(1, f)
    end)
end
```

我从没研究过它内部是怎么实现的，但这个库的作者决定这么做，并把它写进了说明文档，所以我就直接照用 ^^。用这种方式获得 `every` 功能的好处是，我们可以通过改变第一个 `after` 里第二个 `after` 调用的值，来改变每次脉冲之间的间隔：

```lua
function love.load()
    timer = Timer()
    timer:after(1, function(f)
        print(love.math.random())
        timer:after(love.math.random(), f)
    end)
end
```

所以在这个例子里，每次脉冲之间的间隔是可变的（在 0 和 1 之间，因为 [love.math.random](https://love2d.org/wiki/love.math.random) 默认返回这个范围内的值），这是默认用 `every` 函数做不到的。可变脉冲在很多情况下都非常有用，所以知道怎么做是件好事。接下来看 `tween` 函数：

```lua
function love.load()
    timer = Timer()
    circle = {radius = 24}
    timer:tween(6, circle, {radius = 96}, 'in-out-cubic')
end

function love.update(dt)
    timer:update(dt)
end

function love.draw()
    love.graphics.circle('fill', 400, 300, circle.radius)
end
```

`tween` 函数是最难上手的，因为参数太多，但它接收的是秒数、主体表、目标表和一个 tween 模式。然后它对主体表执行 tween，使其值向目标表中的值变化。在上面的例子里，表 `circle` 有一个键 `radius`，初始值为 24。在 6 秒的过程中，这个值会用 `in-out-cubic` 的 tween 模式变成 96。（这里有一份[所有缓动模式的有用列表](https://easings.net/)）听起来复杂，但效果像这样：

<p align="center">
  <img src="https://i.imgur.com/HsO9jdu.gif" alt="教程配图"/>
</p>

`tween` 函数还可以在 tween 模式之后接收一个额外参数，也就是 tween 结束时调用的函数。这可以用于很多目的，但接着上面的例子，我们可以用它让圆在扩张完成后缩回原状：

```lua
function love.load()
    timer = Timer()
    circle = {radius = 24}
    timer:after(2, function()
        timer:tween(6, circle, {radius = 96}, 'in-out-cubic', function()
            timer:tween(6, circle, {radius = 24}, 'in-out-cubic')
        end)
    end)
end
```

效果像这样：

<p align="center">
  <img src="https://i.imgur.com/aMHBUDy.gif" alt="教程配图"/>
</p>

这三个函数 —— `after`、`every` 和 `tween` —— 是我代码库里最有用的一组函数。它们非常通用，能实现很多东西。所以一定要确保自己对它们在做什么有直觉上的理解！

---

计时器库有一点很重要：每一次这样的调用都会返回一个句柄。这个句柄可以配合 `cancel` 调用来取消某个特定的计时器：

```lua
function love.load()
    timer = Timer()
    local handle_1 = timer:after(2, function() print(love.math.random()) end)
    timer:cancel(handle_1)
```

所以在这个例子里，发生的事情是：我们先调用 `after`，让 2 秒后把一个随机数打印到控制台，并把这个计时器的句柄存进 `handle_1` 变量。然后我们以 `handle_1` 为参数调用 `cancel`，取消那次调用。能这么做极其重要，因为我们经常会遇到基于某些事件创建定时调用的情况。比如说，当有人按下 `r` 键时，我们希望 2 秒后把一个随机数打印到控制台：

```lua
function love.keypressed(key)
    if key == 'r' then
        timer:after(2, function() print(love.math.random()) end)
    end
end
```

如果你把上面的代码加入 `main.lua` 并运行项目，按下 `r` 后应该会延迟出现一个随机数。如果你反复多次按 `r`，多个数字会接连延迟出现。但有时我们希望的行为是：如果事件重复发生，就重置计时器、从 0 重新开始计数。这意味着每次按下 `r` 时，我们都要取消过去由这个事件创建的所有计时器。一种做法是想办法把所有创建的句柄存到某处，把它们绑定到某种事件标识符上，然后对这个事件标识符调用某个取消函数，取消所有与该事件关联的计时器句柄。这个方案看起来像这样：

```lua
function love.keypressed(key)
    if key == 'r' then
        timer:after('r_key_press', 2, function() print(love.math.random()) end)
    end
end
```

我创建了一个对当前计时器模块的增强版本，它支持添加事件标签。所以在这个例子里，事件 `r_key_press` 被附加到每次按下 `r` 键时创建的计时器上。如果键被反复多次按下，模块会自动发现这个事件已经有其他计时器注册，并默认取消之前的那些计时器，这正是我们想要的。如果不使用标签，它就退回到模块的普通行为。

你可以在[这里](https://github.com/SSYGEN/EnhancedTimer)下载这个增强版本，并把 `main.lua` 里的计时器导入从 `libraries/hump/timer` 改成你最终放置 `EnhancedTimer.lua` 文件的位置，我个人把它放在 `libraries/enhanced_timer/EnhancedTimer`。这也假设 `hump` 库被放在了 `libraries` 文件夹里。如果你的文件夹命名不同，就必须修改 `EnhancedTimer` 文件顶部的路径。另外，你也可以用[我写的这个库](https://github.com/SSYGEN/chrono)，它的功能和 hump.timer 一样，同时也按我描述的方式处理事件标签。

<br>

##### 计时器练习

**21.** 只使用一个 `for` 循环，并在循环里只声明一次 `after` 函数，把 10 个随机数打印到屏幕上，每次打印间隔 0.5 秒。

**22.** 假设我们有如下代码：

```lua
function love.load()
    timer = Timer()
    rect_1 = {x = 400, y = 300, w = 50, h = 200}
    rect_2 = {x = 400, y = 300, w = 200, h = 50}
end

function love.update(dt)
    timer:update(dt)
end

function love.draw()
    love.graphics.rectangle('fill', rect_1.x - rect_1.w/2, rect_1.y - rect_1.h/2, rect_1.w, rect_1.h)
    love.graphics.rectangle('fill', rect_2.x - rect_2.w/2, rect_2.y - rect_2.h/2, rect_2.w, rect_2.h)
end
```

只使用 `tween` 函数，用 `in-out-cubic` tween 模式在 1 秒内对第一个矩形的 `w` 属性做 tween。完成后，用 `in-out-cubic` 模式在 1 秒内对第二个矩形的 `h` 属性做 tween。完成后，用 `in-out-cubic` 模式在 2 秒内把两个矩形都 tween 回原来的属性。效果应该像这样：

<p align="center">
<img src="https://i.imgur.com/QOPt4Jc.gif" alt="教程配图"/>
</p>

**23.** 这个练习你要创建一个 HP 条。每当用户按下 `d` 键时，HP 条模拟受到伤害。效果应该像这样：

<p align="center">
<img src="https://i.imgur.com/Y9okWl1.gif" alt="教程配图"/>
</p>

如你所见，这个 HP 条有两层，每受到伤害时，上面那层移动得更快，而背景那层会滞后一会儿。

**24.** 以上面那个扩张和收缩的圆为例，它扩张一次再收缩一次。你会怎么修改代码，让它永远持续扩张和收缩？

**25.** 只用 `after` 函数实现上一题的结果。

**26.** 绑定 `e` 键在按下时扩张圆，绑定 `s` 键在按下时收缩圆。每次新按键都应取消仍在进行的扩张或收缩。

**27.** 假设我们有如下代码：

```lua
function love.load()
    timer = Timer()
    a = 10  
end

function love.update(dt)
    timer:update(dt)
end
```

只使用 `tween` 函数，并且不把 `a` 变量放进另一张表里，你要如何用 `linear` tween 模式在 1 秒内把它的值 tween 到 20？

<br>

#### 表函数

最后要讲的库是 [Yonaba/Moses](https://github.com/Yonaba/Moses/)，它包含一堆让你在 Lua 中更轻松处理表的函数。它的文档可以在[这里](https://github.com/Yonaba/Moses/blob/master/doc/tutorial.md)找到。到现在你应该已经能自己阅读文档、弄清楚怎么安装和使用它了。

不过在直接开始练习之前，你应该知道如何把一张表打印到控制台并检查它的值：

```lua
for k, v in pairs(some_table) do
    print(k, v)
end
```

<br>

##### 表练习

所有练习都假设你定义了下面这些表：

```lua
a = {1, 2, '3', 4, '5', 6, 7, true, 9, 10, 11, a = 1, b = 2, c = 3, {1, 2, 3}}
b = {1, 1, 3, 4, 5, 6, 7, false}
c = {'1', '2', '3', 4, 5, 6}
d = {1, 4, 3, 4, 5, 6}
```

另外，除非特别说明，每道练习都要求你只使用库中的一个函数。

**28.** 使用 `each` 函数把 `a` 表的内容打印到控制台。

**29.** 统计 `b` 表里值为 1 的数量。

**30.** 使用 `map` 函数把 `d` 表里所有值都加 1。

**31.** 使用 `map` 函数对 `a` 表应用以下变换：如果值是数字，就把它翻倍；如果值是字符串，就给它接上 `'xD'`；如果值是布尔值，就翻转它的值；最后，如果值是一张表，就把它省略掉。

**32.** 把 `d` 列表里所有值加起来，结果应该是 23。

**33.** 假设你有如下代码：

```lua
if _______ then
    print('table contains the value 9')
end
```

空格处应该使用库里的哪个函数来验证 `b` 表是否包含值 9？

**34.** 找出值 7 在 `c` 表中第一次出现的索引。

**35.** 过滤 `d` 表，只保留小于 5 的数字。

**36.** 过滤 `c` 表，只保留字符串。

**37.** 检查 `c` 表和 `d` 表里的所有值是否都是数字。第一个应返回 false，第二个应返回 true。

**38.** 随机打乱 `d` 表。

**39.** 反转 `d` 表。

**40.** 从 `d` 表中移除所有值为 1 和 4 的项。

**41.** 把 `b`、`c` 和 `d` 表合并成一个没有重复项的组合。

**42.** 找出 `b` 表和 `d` 表的公共值。

**43.** 把 `b` 表追加到 `d` 表后面。

<br>

---

* ### [BYTEPATH 在 Steam 上](https://store.steampowered.com/app/760330/BYTEPATH/)

* ### [教程配套文件](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-01/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-03/)
