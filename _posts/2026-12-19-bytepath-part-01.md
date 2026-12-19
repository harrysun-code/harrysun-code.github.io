---
title: 构建一款完整的游戏：BYTEPATH 教程：第 1 部分 - 游戏循环
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 2/16 部分：游戏循环）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 2/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 开始

首先，你需要在系统上安装 LÖVE，并弄清楚如何运行 LÖVE 项目。我们将使用的 LÖVE 版本是 0.10.2，可以在[这里](https://love2d.org/)下载。如果你看到这篇文章时已经发布了新版本，可以从[这里](https://bitbucket.org/rude/love/downloads/)获取 0.10.2。更多细节可以参考[这个页面](https://love2d.org/wiki/Getting_Started)的步骤。完成后，在项目文件夹中创建一个 `main.lua` 文件，内容如下：

```lua
function love.load()

end

function love.update(dt)

end

function love.draw()

end
```

如果运行它，你应该会弹出一个窗口并显示黑屏。在上面的代码中，LÖVE 项目运行后，`love.load` 函数会在程序开始时运行一次，而 `love.update` 和 `love.draw` 则每帧都会运行。举例来说，如果你想加载一张图片并绘制它，可以这样写：

```lua
function love.load()
    image = love.graphics.newImage('image.png')
end

function love.update(dt)

end

function love.draw()
    love.graphics.draw(image, 0, 0)
end
```

[`love.graphics.newImage`](https://love2d.org/wiki/love.graphics.newImage) 把图片纹理加载到 `image` 变量中，然后每一帧都把它绘制在 0, 0 的位置。要确认 `love.draw` 确实每帧都在绘制图片，可以试试这样：

```lua
love.graphics.draw(image, love.math.random(0, 800), love.math.random(0, 600))
```

窗口的默认大小是 `800x600`，所以这段代码的效果应该是非常快速地在屏幕各处随机绘制这张图片：

<p align="center">
<img src="https://i.imgur.com/CPL6enK.gif" alt="教程配图">
</p>

注意，每帧之间屏幕都会被清空，否则你随机绘制的图片会慢慢铺满整个屏幕。这是因为 LÖVE 为项目提供了一个默认游戏循环，它会在每帧结束时清屏。接下来我会讲这个游戏循环，以及现在你可以如何修改它。

<br>

#### 游戏循环

LÖVE 使用的默认游戏循环可以在 [`love.run`](https://love2d.org/wiki/love.run) 页面找到，看起来像这样：

```lua
function love.run()
    if love.math then
	love.math.setRandomSeed(os.time())
    end

    if love.load then love.load(arg) end

    -- We don't want the first frame's dt to include time taken by love.load.
    if love.timer then love.timer.step() end

    local dt = 0

    -- Main loop time.
    while true do
        -- Process events.
        if love.event then
	    love.event.pump()
	    for name, a,b,c,d,e,f in love.event.poll() do
	        if name == "quit" then
		    if not love.quit or not love.quit() then
		        return a
		    end
	        end
		love.handlers[name](a,b,c,d,e,f)
	    end
        end

	-- Update dt, as we'll be passing it to update
	if love.timer then
	    love.timer.step()
	    dt = love.timer.getDelta()
	end

	-- Call update and draw
	if love.update then love.update(dt) end -- will pass 0 if love.timer is disabled

	if love.graphics and love.graphics.isActive() then
	    love.graphics.clear(love.graphics.getBackgroundColor())
	    love.graphics.origin()
            if love.draw then love.draw() end
	    love.graphics.present()
	end

	if love.timer then love.timer.sleep(0.001) end
    end
end
```

程序启动时先运行 `love.run`，之后一切都从这里发生。这个函数里的注释写得相当清楚，每个函数的作用你都可以在 LÖVE wiki 上查到。不过我还是先讲一下基础：

```lua
if love.math then
    love.math.setRandomSeed(os.time())
end
```

在第一行里，我们检查 `love.math` 是否不为 nil。在 Lua 中，所有值都为真，只有 false 和 nil 除外，所以只要 `love.math` 被定义成任何值，`if love.math` 条件就为真。在 LÖVE 中，这些变量是在 [`conf.lua`](https://love2d.org/wiki/Config_Files) 文件里设置启用或禁用的。你现在还不用关心这个文件，但我提一下是因为正是在这个文件中你可以启用或禁用像 `love.math` 这样的独立系统，所以在使用某个系统的函数之前，才会先检查它是否启用。

一般来说，在 Lua 中如果一个变量没有被定义而你以任何方式引用它，它会返回 nil 值。所以如果你写 `if random_variable`，除非你之前定义过它（例如 `random_variable = 1`），否则结果都是 false。

无论如何，如果 `love.math` 模块是启用的（默认就是启用的），它的随机种子就会根据当前时间设置。参见 [`love.math.setRandomSeed`](https://love2d.org/wiki/love.math.setRandomSeed) 和 [`os.time`](https://www.lua.org/pil/22.1.html)。完成这一步后，`love.load` 函数会被调用：

```lua
if love.load then love.load(arg) end
```

`arg` 是运行项目时传给 LÖVE 可执行文件的命令行参数。如你所见，[`love.load`](https://love2d.org/wiki/love.load) 之所以只运行一次，是因为它只被调用一次；而更新和绘制函数则在循环中被多次调用（循环的每一次迭代对应一帧）。

```lua
-- We don't want the first frame's dt to include time taken by love.load.
if love.timer then love.timer.step() end

local dt = 0
```

在调用 `love.load` 并且该函数完成所有工作之后，我们确认 `love.timer` 已定义，然后调用 [`love.timer.step`](https://love2d.org/wiki/love.timer.step)，它测量最近两帧之间经过的时间。正如注释所解释的，`love.load` 可能需要较长时间来处理（比如加载各种图片和声音），而这些时间不应该成为游戏第一帧时 [`love.timer.getDelta`](https://love2d.org/wiki/love.timer.getDelta) 返回的首个值。

`dt` 在这里也被初始化为 0。Lua 中的变量默认是全局变量，所以用 `local dt` 把它限定在当前代码块（这里是 `love.run` 函数）的局部作用域内。更多关于代码块的内容见[这里](https://www.lua.org/pil/4.2.html)。

```lua
-- Main loop time.
while true do
    -- Process events.
    if love.event then
        love.event.pump()
        for name, a,b,c,d,e,f in love.event.poll() do
            if name == "quit" then
                if not love.quit or not love.quit() then
                    return a
                end
            end
            love.handlers[name](a,b,c,d,e,f)
        end
    end
end
```

主循环从这里开始。每帧要做的第一件事是处理事件。[`love.event.pump`](https://love2d.org/wiki/love.event.pump) 把事件推入事件队列，根据它的描述，这些事件是由用户以某种方式产生的，比如按键、鼠标点击、窗口大小改变、窗口失去/获得焦点等等。使用 [`love.event.poll`](https://love2d.org/wiki/love.event.poll) 的循环会遍历事件队列并处理每个事件。`love.handlers` 是一个函数表，用于调用相关的回调。举例来说，`love.handlers.quit` 会在 `love.quit` 存在时调用它。

LÖVE 的一个特点是，你可以在 `main.lua` 文件中定义回调，当事件发生时它们就会被调用。所有回调的完整列表见[这里](https://love2d.org/wiki/love)。我后面会更详细地讲回调，但整个过程大致就是这样。你看到的传给 `love.handlers[name]` 的 `a, b, c, d, e, f` 参数，是相关函数可能用到的所有参数。例如，[`love.keypressed`](https://love2d.org/wiki/love.keypressed) 接收的参数是按下的键、它的 scancode，以及这次按键事件是否为重复。所以在 `love.keypressed` 的情况下，`a, b, c` 会被赋成某些值，而 `d, e, f` 是 nil。

```lua
-- Update dt, as we'll be passing it to update
if love.timer then
    love.timer.step()
    dt = love.timer.getDelta()
end

-- Call update and draw
if love.update then love.update(dt) end -- will pass 0 if love.timer is disabled
```

[`love.timer.step`](https://love2d.org/wiki/love.timer.step) 测量最近两帧之间的时间，并改变 [`love.timer.getDelta`](https://love2d.org/wiki/love.timer.getDelta) 的返回值。所以这里 `dt` 包含的是上一帧运行所花的时间。这很有用，因为这个值会被传给 `love.update` 函数，随后可以在游戏中用它来定义恒定速度，而不受帧率变化影响。

```lua
if love.graphics and love.graphics.isActive() then
    love.graphics.clear(love.graphics.getBackgroundColor())
    love.graphics.origin()
    if love.draw then love.draw() end
    love.graphics.present()
end
```

调用 `love.update` 之后，`love.draw` 被调用。但在此之前，我们先确认 `love.graphics` 模块存在，并且可以通过 [`love.graphics.isActive`](https://love2d.org/wiki/love.graphics.isActive) 绘制到屏幕上。屏幕通过 [`love.graphics.clear`](https://love2d.org/wiki/love.graphics.clear) 清成设定的背景色（初始为黑色），通过 [`love.graphics.origin`](https://love2d.org/wiki/love.graphics.origin) 重置变换，然后终于调用 `love.draw`，最后用 [`love.graphics.present`](https://love2d.org/wiki/love.graphics.present) 把 `love.draw` 中绘制的所有内容推到屏幕上。最后是：

```lua
if love.timer then love.timer.sleep(0.001) end
```

我一直没弄明白为什么 [`love.timer.sleep`](https://love2d.org/wiki/love.timer.sleep) 需要放在帧末，不过[这里给出的某位 LÖVE 开发者的解释](https://love2d.org/forums/viewtopic.php?f=4&t=76998&p=198629&hilit=love.timer.sleep#p160881)听上去挺有道理。

这样 `love.run` 函数就结束了。`while true` 循环里发生的一切被称为一帧，也就是说 `love.update` 和 `love.draw` 每帧各调用一次。整个游戏基本上就是在非常快速地重复这个循环的内容（比如每秒 60 帧），请习惯这个想法。我记得刚开始时，自己花了不少时间才凭直觉理解它的工作方式。

如果你想深入了解这个函数，[LÖVE 论坛](https://love2d.org/forums/viewtopic.php?t=83578)上有一场很有帮助的讨论。

总之，开始时你不必理解全部内容，但如果你能比较自如地修改游戏循环的工作方式，并想清楚自己希望它如何工作，会很有帮助。有一篇很棒的文章讲了不同的游戏循环技术，并把每一种都解释得很好，你可以在[这里](https://gafferongames.com/game-physics/fix-your-timestep/)找到它。

<br>

##### 游戏循环练习

**1.** Vsync 在游戏循环中扮演什么角色？它默认是启用的，你可以通过调用 [`love.window.setMode`](https://love2d.org/wiki/love.window.setMode) 并把 `vsync` 属性设为 false 来禁用它。

**2.** 通过修改 `love.run`，实现 Fix Your Timestep 一文中的 `Fixed Delta Time` 循环。

**3.** 通过修改 `love.run`，实现 Fix Your Timestep 一文中的 `Variable Delta Time` 循环。

**4.** 通过修改 `love.run`，实现 Fix Your Timestep 一文中的 `Semi-Fixed Timestep` 循环。

**5.** 通过修改 `love.run`，实现 Fix Your Timestep 一文中的 `Free the Physics` 循环。

<br>

---

* ### [BYTEPATH 在 Steam 上](https://store.steampowered.com/app/760330/BYTEPATH/)

* ### [教程配套文件](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-00/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-02/)
