---
title: 构建一款完整的游戏：BYTEPATH 教程：第 5 部分 - 游戏基础
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 6/16 部分：游戏基础）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 6/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

在这一部分，我们开始讲解游戏本身。首先概览游戏在玩法上的结构，然后聚焦一些对游戏各个部分都通用的基础东西：像素化的外观、摄像机，以及物理模拟。之后我们会讲玩家的基础移动，最后看看垃圾回收，以及应该如何留意可能发生的对象泄漏。

<br>

#### 玩法结构

游戏本身只分成 3 个不同的房间（Room）：`Stage`、`Console` 和 `SkillTree`。

Stage 房间是所有实际玩法发生的地方，里面会有玩家、敌人、投射物、资源、增益道具等对象。玩法非常类似 [Bit Blaster XL](https://store.steampowered.com/app/433950/)，而且其实相当简单。我选择这么简单的玩法，是因为它能让我把精力更集中地放在游戏的另一个方面（巨大的技能树）上，而不是把玩法做得更复杂。

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41510107-e6fdafc6-7234-11e8-91d2-7bc4ab622f57.gif" alt="教程配图"/>
</p>

Console 房间是所有“菜单”类事情发生的地方：调整声音和画面设置、查看成就、选择用哪一艘飞船游玩、进入技能树，等等。与其创建一堆各不相同的菜单，对于一款有着这种计算机风格外观的游戏（也叫作“懒程序员美术”xD）来说，更合理的做法就是这样做——因为控制台模拟的是一个终端，而设定就是你（玩家）只是在某个终端上玩这款游戏。

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41510105-e6aeee2c-7234-11e8-8dd7-5a0b2bb8d159.gif" alt="教程配图"/>
</p>

SkillTree 房间是可以获取所有被动技能的地方。在 Stage 房间里，你可以获得随机出现或在击杀敌人后掉落的 SP（技能点），然后等你死亡后，就可以用这些技能点购买被动技能。我的想法是尝试做一个像[《流放之路》的被动技能树](https://www.pathofexile.com/passive-skill-tree)那样庞大的东西，我觉得我算是小有成功。我建的技能树有 600 到 800 个节点，我觉得这就足够好了。

我会详细讲解这三个房间里每一个的创建过程，包括技能树里的所有技能。不过，我强烈建议你尽可能偏离我所写的内容。我在玩法方面做的很多决定，基本上只是我个人的偏好，而你可能更喜欢别的东西。

举例来说，你可能更喜欢一个巨大的职业系统，像[《救世主之树》](https://www.tosbase.com/game/classes/)那样允许大量组合，而不是一个巨大的技能树。那么你可以不按我的方式搭建被动技能树，而是照样实现所有被动技能，然后自己搭建一个使用这些被动技能的职业系统，而不是搭建技能树。

这只是其中一种思路，还有很多不同的方面都可以做类似的改动。我之所以把这些教程写成带练习的形式，其中一个原因就是鼓励大家自己去钻研材料，而不是只是照着做，因为我觉得这样人们学得更好。所以，每当你看到一个可以用不同方式来做的地方，我都强烈建议你去试一试。

<br>

#### 游戏尺寸

现在从 Stage 开始。我们想要的第一个东西（这对所有房间都成立，不只是 Stage）是让它有一种低分辨率的像素化外观。比如，看这个圆：

<p align="center">
<img src="https://i.imgur.com/YWdZ8y3.png" alt="教程配图"/>
</p>

再看看这个：

<p align="center">
<img src="https://i.imgur.com/EYuRWab.png" alt="教程配图"/>
</p>

我想要第二个。原因纯粹是审美和我个人的偏好。有不少游戏并不追求像素化外观，但仍然使用简单的形状和颜色来获得非常漂亮的观感，比如[这个](https://www.youtube.com/watch?v=4iLW0X69mfo)。所以这只是取决于你喜欢哪种风格，以及你能把它打磨到什么程度。不过这个游戏我会采用像素化的外观。

实现方法是先定义一个非常小的默认分辨率，最好能正好放大到目标分辨率 `1920x1080`。这个游戏我会用 `480x270`，因为它是目标分辨率 `1920x1080` 除以 4。要把游戏的默认尺寸设成这样，我们需要使用 [`conf.lua`](https://love2d.org/wiki/Config_Files) 文件，正如我在前一篇文章里解释过的，它是一个配置文件，定义了关于 LÖVE 项目的一堆默认设置，包括窗口启动时的分辨率。

除此之外，在那个文件里我还定义了两个全局变量 `gw` 和 `gh`，对应基础分辨率的宽和高，以及 `sx` 和 `sy`，对应要应用到基础分辨率上的缩放比例。`conf.lua` 文件应该和 `main.lua` 放在同一个文件夹里，它应该长这样：

```lua
gw = 480 
gh = 270 
sx = 1
sy = 1

function love.conf(t)
    t.identity = nil                   -- The name of the save directory (string)
    t.version = "0.10.2"                -- The LÖVE version this game was made for (string)
    t.console = false                  -- Attach a console (boolean, Windows only)
 
    t.window.title = "BYTEPATH" -- The window title (string)
    t.window.icon = nil                -- Filepath to an image to use as the window's icon (string)
    t.window.width = gw -- The window width (number)
    t.window.height = gh -- The window height (number)
    t.window.borderless = false        -- Remove all border visuals from the window (boolean)
    t.window.resizable = true          -- Let the window be user-resizable (boolean)
    t.window.minwidth = 1              -- Minimum window width if the window is resizable (number)
    t.window.minheight = 1             -- Minimum window height if the window is resizable (number)
    t.window.fullscreen = false        -- Enable fullscreen (boolean)
    t.window.fullscreentype = "exclusive" -- Standard fullscreen or desktop fullscreen mode (string)
    t.window.vsync = true              -- Enable vertical sync (boolean)
    t.window.fsaa = 0                  -- The number of samples to use with multi-sampled antialiasing (number)
    t.window.display = 1               -- Index of the monitor to show the window in (number)
    t.window.highdpi = false           -- Enable high-dpi mode for the window on a Retina display (boolean)
    t.window.srgb = false              -- Enable sRGB gamma correction when drawing to the screen (boolean)
    t.window.x = nil                   -- The x-coordinate of the window's position in the specified display (number)
    t.window.y = nil                   -- The y-coordinate of the window's position in the specified display (number)
 
    t.modules.audio = true -- Enable the audio module (boolean)
    t.modules.event = true             -- Enable the event module (boolean)
    t.modules.graphics = true          -- Enable the graphics module (boolean)
    t.modules.image = true             -- Enable the image module (boolean)
    t.modules.joystick = true -- Enable the joystick module (boolean)
    t.modules.keyboard = true          -- Enable the keyboard module (boolean)
    t.modules.math = true              -- Enable the math module (boolean)
    t.modules.mouse = true             -- Enable the mouse module (boolean)
    t.modules.physics = true -- Enable the physics module (boolean)
    t.modules.sound = true -- Enable the sound module (boolean)
    t.modules.system = true            -- Enable the system module (boolean)
    t.modules.timer = true             -- Enable the timer module (boolean), Disabling it will result 0 delta time in love.update
    t.modules.window = true            -- Enable the window module (boolean)
    t.modules.thread = true            -- Enable the thread module (boolean)
end
```

如果你现在运行游戏，应该会看到一个比之前更小的窗口。

接下来，要在放大窗口时实现像素化的外观，我们需要做一些额外的工作。如果你现在在屏幕中心（`gw/2, gh/2`）画一个圆，像这样：

<p align="center">
<img src="https://i.imgur.com/zzYGaxn.png" alt="教程配图"/>
</p>

然后直接通过调用 [`love.window.setMode`](https://love2d.org/wiki/love.window.setMode)，把宽度设为 `3*gw`、高度设为 `3*gh` 来放大屏幕，你会得到类似这样的结果：

<p align="center">
<img src="https://i.imgur.com/VYpYkWG.png" alt="教程配图"/>
</p>

如你所见，圆并没有跟着屏幕一起放大，它仍然只是一个小圆。而且它也没有保持在屏幕中央，因为放大 3 倍后，`gw/2` 和 `gh/2` 就不再是屏幕中心了。我们想要的是：能以 `480x270` 的基础分辨率画一个小圆，然后当屏幕放大到适配普通显示器时，圆也按比例（并且以像素化的方式）一起放大，位置也按比例保持不变。做到这一点最简单的办法是使用 [`Canvas`](https://love2d.org/wiki/Canvas)，它在其他引擎里也叫作帧缓冲（framebuffer）或渲染目标（render target）。首先，我们在 `Stage` 类的构造函数里创建一个具有基础分辨率的 canvas：

```lua
function Stage:new()
    self.area = Area(self)
    self.main_canvas = love.graphics.newCanvas(gw, gh)
end
```

这会创建一个尺寸为 `480x270` 的 canvas，我们可以往上面绘制：

```lua
function Stage:draw()
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
        love.graphics.circle('line', gw/2, gh/2, 50)
        self.area:draw()
    love.graphics.setCanvas()
end
```

往 canvas 上绘制的方式，基本上就是照着 [Canvas](https://love2d.org/wiki/Canvas) 页面上的例子来。根据那个页面，当我们想往 canvas 上画东西时，需要调用 [`love.graphics.setCanvas`](https://love2d.org/wiki/love.graphics.setCanvas)，它会把所有的绘制操作重定向到当前设置的 canvas 上。然后我们调用 [`love.graphics.clear`](https://love2d.org/wiki/love.graphics.clear)，清除这个 canvas 在当前帧的内容，因为它上一帧也被绘制过，而每一帧我们都想从头开始画所有东西。之后我们画上想画的内容，并再次使用 `setCanvas`，但这次不传任何参数，这样目标 canvas 就被取消设置，绘制操作不再被重定向到它上面。

如果我们到这里就停下，屏幕上什么都不会出现。这是因为我们画的所有东西都进了 canvas，但我们并没有真正把 canvas 本身画出来。所以现在我们需要把这个 canvas 本身画到屏幕上，看起来像这样：

```lua
function Stage:draw()
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
        love.graphics.circle('line', gw/2, gh/2, 50)
        self.area:draw()
    love.graphics.setCanvas()

    love.graphics.setColor(255, 255, 255, 255)
    love.graphics.setBlendMode('alpha', 'premultiplied')
    love.graphics.draw(self.main_canvas, 0, 0, 0, sx, sy)
    love.graphics.setBlendMode('alpha')
end
```

我们简单地用 [`love.graphics.draw`](https://love2d.org/wiki/love.graphics.draw) 把 canvas 画到屏幕上，并且用一些 [`love.graphics.setBlendMode`](https://love2d.org/wiki/love.graphics.setBlendMode) 调用把它包起来，根据 LÖVE wiki 的 Canvas 页面，这是为了防止不正确的混合。如果你现在运行它，应该就能看到圆被画出来了。

注意，我们用 `sx` 和 `sy` 来放大 Canvas。这两个变量现在是 1，但如果你把它们改成 3，会发生这样的事：

<p align="center">
<img src="https://i.imgur.com/mxGWvom.png" alt="教程配图"/>
</p>

你什么也看不见！但这是因为现在位于 `480x270` canvas 中央的圆，变成了位于一个 `1440x810` canvas 的中央。由于屏幕本身只有 `480x270`，你看不到这个比屏幕大的 Canvas 的完整内容。要解决这个问题，我们可以在 `main.lua` 里创建一个叫 `resize` 的函数，它在被调用时同时改变 `sx` 和 `sy` 以及屏幕尺寸本身：

```lua
function resize(s)
    love.window.setMode(s*gw, s*gh) 
    sx, sy = s, s
end
```

所以如果我们在 `love.load` 里调用 `resize(3)`，应该会发生这样的事：

<p align="center">
<img src="https://i.imgur.com/Cez4VsK.png" alt="教程配图"/>
</p>

这大致就是我们想要的效果了。不过只剩一个问题：这个圆看起来有点模糊，而不是我们希望的清晰的像素化效果。

原因是，在 LÖVE 里无论什么时候放大或缩小东西，都会使用一个 [FilterMode](https://love2d.org/wiki/FilterMode)，而这个过滤模式默认是 `'linear'`（线性）。因为我们想让游戏有像素化的外观，应该把它改成 `'nearest'`（最近邻）。在 `love.load` 开头用 `'nearest'` 参数调用 [`love.graphics.setDefaultFilter`](https://love2d.org/wiki/love.graphics.setDefaultFilter) 就能解决这个问题。另一件要做的事是把 [LineStyle](https://love2d.org/wiki/LineStyle) 设为 `'rough'`。因为它默认是 `'smooth'`，LÖVE 的图元绘制时会有一些抗锯齿，这不利于像素化的外观。如果你做完这一切再运行代码，它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/EL04dbd.png" alt="教程配图"/>
</p>

它看起来清脆又像素化，正是我们想要的！最重要的是，现在我们可以只围绕一个分辨率来构建整个游戏。如果想在屏幕中心生成一个对象，我们可以说它的 `x, y` 位置应该是 `gw/2, gh/2`，那么无论需要适配什么分辨率，那个对象永远都在屏幕中央。这极大地简化了流程，意味着我们只需要考虑一次游戏的外观，以及各种东西在屏幕上的分布。

<br>

##### 游戏尺寸练习

**65.** 看看 [Steam 硬件调查](https://store.steampowered.com/hwsurvey/)的主要分辨率部分。最受欢迎的分辨率、Steam 上接近一半用户使用的是 `1920x1080`。这个游戏的基础分辨率正好能整数倍放大到它。但第二受欢迎的分辨率是 `1366x768`，而 `480x270` 完全不能整数倍放大到这个分辨率。当游戏全屏进入玩家的显示器后，有哪些办法可以处理这些奇怪的分辨率？

**66.** 选一款你拥有的、使用了和我们这里相同或类似技术（把小的基础分辨率放大）的游戏。通常像素艺术游戏都会这么做。那款游戏的基础分辨率是多少？它是如何处理那些不能正好匹配基础分辨率的奇怪分辨率的？改变你桌面的分辨率，用不同的分辨率多运行几次游戏，看看有什么变化，以及它是如何应对差异的。

<br>

#### 摄像机

所有三个房间都会用到摄像机，所以现在把它过一遍是合理的。从本系列第二篇文章开始，我们使用了一个叫 [hump](https://github.com/vrld/hump) 的库来做计时器。这个库也有一个很有用的摄像机模块，我们也会用到。不过，我用的是一个稍微修改过的版本，它还带有屏幕震动功能。你可以在[这里](https://github.com/SSYGEN/ModifiedCamera)下载这些文件。把 `camera.lua` 文件放到 hump 库的目录里（覆盖已经存在的 `camera.lua`），然后在 `main.lua` 里 require 这个摄像机模块。再把 `Shake.lua` 文件放到 `objects` 文件夹里。

（另外，你也可以使用[这个库](https://github.com/SSYGEN/STALKER-X)，我写的，它已经包含了所有这些功能。我是在写完整个教程之后才写这个库的，所以教程会装作它不存在一样继续讲。如果你确实选择用这个库，你可以照着教程做，只是把它们“翻译”成使用这个库里的函数。）

加入摄像机后你会需要的一个函数是这样的：

```lua
function random(min, max)
    local min, max = min or 0, max or 1
    return (min > max and (love.math.random()*(min - max) + max)) or (love.math.random()*(max - min) + min)
end
```

这个函数让你能在任意两个数之间得到一个随机数。它是必需的，因为 `Shake.lua` 文件会用到它。在 `utils.lua` 里定义这个函数后，试试这样的代码：

```lua
function love.load()
    ...
    camera = Camera()
    input:bind('f3', function() camera:shake(4, 60, 1) end)
    ...
end

function love.update(dt)
    ...
    camera:update(dt)
    ...
end
```

然后在 `Stage` 类上：

```lua
function Stage:draw()
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
  	camera:attach(0, 0, gw, gh)
        love.graphics.circle('line', gw/2, gh/2, 50)
        self.area:draw()
  	camera:detach()
    love.graphics.setCanvas()

    love.graphics.setColor(255, 255, 255, 255)
    love.graphics.setBlendMode('alpha', 'premultiplied')
    love.graphics.draw(self.main_canvas, 0, 0, 0, sx, sy)
    love.graphics.setBlendMode('alpha')
end
```

你会看到按下 `f3` 时屏幕会像这样震动：

<p align="center">
<img src="https://i.imgur.com/bgd8rwa.gif" alt="教程配图"/>
</p>

这个震动函数基于[这篇文章](https://jonny.morrill.me/blog/view/14)里描述的那一个，它接收一个振幅（以像素为单位）、一个频率和一个持续时间。屏幕会以衰减的方式震动，从振幅开始，持续 duration 秒，并以某个频率震动。频率越高，屏幕在两端（振幅、-振幅）之间振荡得越剧烈；频率越低则相反。

关于摄像机，另一个需要注意的重要事情是，它现在没有锚定到某个特定位置，所以当它震动时会被甩向各个方向，导致震动结束时它的位置跑到了别的地方，正如你在上面那个 gif 里看到的那样。

解决这个问题的一种方法是把它居中，这可以通过 [camera:lockPosition](https://hump.readthedocs.io/en/latest/camera.html#camera:lockPosition) 函数来实现。在我修改过的摄像机模块版本里，我把所有摄像机移动函数都改成首先接收一个 `dt` 参数。所以代码会像这样：

```lua
function Stage:update(dt)
    camera.smoother = Camera.smooth.damped(5)
    camera:lockPosition(dt, gw/2, gh/2)

    self.area:update(dt)
end
```

摄像机的 smoother 被设置为 `damped`，值为 `5`。这是通过试错得出的，但基本上它让摄像机以一种平滑而舒服的方式聚焦到目标点。我把这段代码放在 Stage 房间里的原因是，目前我们正在处理 Stage 房间，而它恰好就是那个需要让摄像机居中于中间、并且除了屏幕震动之外从不真正移动的房间。于是结果就是这样：

<p align="center">
<img src="https://i.imgur.com/zGBT2Y8.gif" alt="教程配图"/>
</p>

整个游戏我们会使用一个全局摄像机，因为没有真正的必要给每个房间实例化一个单独的摄像机。Stage 房间除了屏幕震动之外不会以任何方式使用摄像机，所以我目前就讲到这里。Console 和 SkillTree 房间会更多地使用摄像机，不过等我们讲到那里再说。

<br>

#### 玩家物理

现在我们拥有了开始做真正游戏所需的一切，我们从 Player 对象开始。在 `objects` 文件夹里创建一个名为 `Player.lua` 的新文件，内容如下：

```lua
Player = GameObject:extend()

function Player:new(area, x, y, opts)
    Player.super.new(self, area, x, y, opts)
end

function Player:update(dt)
    Player.super.update(self, dt)
end

function Player:draw()

end
```

这是游戏中新建一个游戏对象类的默认方式。它们都将继承自 `GameObject`，并且构造函数、update 和 draw 函数都拥有相同的结构。现在我们可以在 Stage 房间里实例化这个 Player 对象，像这样：

```lua
function Stage:new()
    ...
    self.area:addGameObject('Player', gw/2, gh/2)
end
```

要测试实例化是否成功、Player 对象是否正被 `Area` 更新和绘制，我们可以简单地让它在自己的位置画一个圆：

```lua
function Player:draw()
    love.graphics.circle('line', self.x, self.y, 25)
end
```

这应该会在屏幕中央给你一个圆。值得注意的是，`addGameObject` 调用会返回被创建的对象，所以我们可以把玩家的引用保存在 Stage 的 `self.player` 里，然后如果愿意，可以用一个按键绑定触发 Player 对象的死亡：

```lua
function Stage:new()
    ...
    self.player = self.area:addGameObject('Player', gw/2, gh/2)
    input:bind('f3', function() self.player.dead = true end)
end
```

如果你按下 `f3` 键，Player 对象应该会被杀死，也就是说那个圆不再被绘制。这是由于我们在前一篇文章里设置 `Area` 对象代码的方式造成的结果。同样重要的是要注意，如果你决定像这样保留 `addGameObject` 返回的引用，而你没有把持有引用的变量设为 `nil`，那个对象将永远不会被回收。所以要记住，如果你想让一个对象真正从内存中被移除（除了把它的 `dead` 属性设为 true 之外），一定要把引用置为 `nil`（在这个例子里就是写 `self.player = nil`）。

---

现在来讲物理。Player（以及敌人、投射物和各种资源）将会是物理对象。我会使用 LÖVE 对 box2d 的集成来做这件事，但说真的，这对这个游戏来说并不是必需的，因为它完全不会从使用 box2d 这样完整的物理引擎中获益。我用它的原因只是我习惯用它。但我强烈建议你尝试要么自己写碰撞例程（对于这样的游戏来说非常容易），要么使用一个替你处理这些的库。

我将会使用、教程也将遵循的是一个叫 [windfield](https://github.com/SSYGEA/windfield) 的库，是我创建的，它让在 LÖVE 里使用 box2d 比原本容易得多。其他同样在 LÖVE 里处理碰撞的库还有 [HardonCollider](https://vrld.github.io/HardonCollider/index.html) 或 [bump.lua](https://github.com/kikito/bump.lua)。

我强烈建议你自己做碰撞，或者使用这两个其它库之一，而不是教程里用的这个。这是因为这会让你锻炼一系列需要不断练习的能力，比如在各种不同的解决方案之间做选择，看看哪个最符合你的需求和思考方式，以及自己想出问题的解决方案，而不是只照着教程做。

再说一遍，教程里设置练习的主要原因之一，就是为了让人们积极地参与到材料里，从而真正学到东西，而这又是一次这样的机会。如果你只是照着教程做，却不学着独自面对自己不知道的东西，那你永远无法真正学会。所以我*认真地*建议你在这里偏离教程，自己完成游戏的物理/碰撞部分。

无论如何，你可以下载 `windfield` 库并在 `main.lua` 文件里 require 它。根据它的文档，有两个主要概念：`World` 和 `Collider`。World 是模拟发生的物理世界，Collider 是在那个世界里被模拟的物理对象。所以我们的游戏需要一个物理世界，而玩家将是这个世界里的一个 collider。

我们将在 `Area` 类里通过添加一个 `addPhysicsWorld` 调用来创建一个世界：

```lua
function Area:addPhysicsWorld()
    self.world = Physics.newWorld(0, 0, true)
end
```

这会把该 area 的 `.world` 属性设置为包含这个物理世界。如果存在的话，我们还需要更新那个世界（并且可以选择绘制它用于调试）：

```lua
function Area:update(dt)
    if self.world then self.world:update(dt) end

    for i = #self.game_objects, 1, -1 do
        ...
    end
end

function Area:draw()
    if self.world then self.world:draw() end
    for _, game_object in ipairs(self.game_objects) do game_object:draw() end
end
```

我们在更新所有游戏对象之前先更新物理世界，因为我们希望游戏对象使用最新的信息，而这只有在这一帧的物理模拟完成后才会发生。如果我们先更新游戏对象，它们就会使用上一帧的物理信息，这在某种程度上打破了帧的边界。就我所能看出的而言，这并不真的改变事物运作的方式，但在概念上更令人困惑。

我们通过 `addPhysicsWorld` 调用来添加世界，而不是直接把它加到 Area 的构造函数里，是因为我们不希望所有 Area 都拥有物理世界。比如，Console 房间也会使用一个 Area 对象来处理它的实体，但它并不需要给那个 Area 附加一个物理世界。所以通过一个函数调用让它变成可选的是合理的。我们可以这样在 Stage 的 Area 里实例化物理世界：

```lua
function Stage:new()
    self.area = Area(self)
    self.area:addPhysicsWorld()
    ...
end

```

那么现在我们有了世界，可以把 Player 的 collider 加进去了：

```lua
function Player:new(area, x, y, opts)
    Player.super.new(self, area, x, y, opts)

    self.x, self.y = x, y
    self.w, self.h = 12, 12
    self.collider = self.area.world:newCircleCollider(self.x, self.y, self.w)
    self.collider:setObject(self)
end
```

注意，玩家拥有一个指向 Area 的引用在这里派上了用场，因为这样我们就能访问 Area 的 World 来向它添加新的 collider。这种模式（访问 Area 内部的东西）会反复出现很多次，这就是为什么我让所有 `GameObject` 对象都拥有相同的构造函数，接收一个指向它们所属 `Area` 对象的引用。

总之，在 Player 的构造函数里，我们通过 `w` 和 `h` 属性把它的宽和高定义为 12。然后我们添加一个新的 [`CircleCollider`](https://github.com/SSYGEA/windfield#newcirclecolliderx-y-r)，半径设置为宽度。现在把 collider 做成圆形同时却定义了宽和高，似乎没什么意义，但将来会有意义，因为随着我们添加玩家可以变身的不同飞船类型，视觉上飞船会有不同的宽高，但物理上 collider 将始终是一个圆形，这样不同飞船之间才公平，手感也可预测。

添加 collider 后，我们调用 [`setObject`](https://github.com/SSYGEA/windfield#setobjectobject) 函数，把 Player 对象绑定到我们刚创建的 Collider 上。这很有用，因为当两个 Collider 碰撞时，我们得到的信息是以 Collider 为单位的，而不是以对象为单位的。比如，如果 Player 与 Projectile 碰撞，我们手里会有代表 Player 和 Projectile 的两个 collider，但可能拿不到对象本身。使用 `setObject`（和 `getObject`）让我们可以设置并取出一个 Collider 所属的对象。

最后，现在我们可以根据 Player 的尺寸来绘制它：

```lua
function Player:draw()
    love.graphics.circle('line', self.x, self.y, self.w)
end
```

如果你现在运行游戏，应该会看到一个小圆，那就是 Player：

<p align="center">
<img src="https://i.imgur.com/T7uznSj.png" alt="教程配图"/>
</p>

<br>

##### 玩家物理练习

如果你选择自己做碰撞，或者决定用其它库做碰撞/物理，那么这些练习你不需要做。

**67.** 把物理世界的 y 方向重力改成 512。Player 对象会发生什么？

**68.** `.newWorld` 调用的第三个参数是做什么的？如果把它设为 false 会发生什么？把它设为 true/false 有什么优点/缺点？分别是什么？

<br>

#### 玩家移动

在这个游戏里，玩家移动的方式是：你以一个恒定的速度移动，而角度可以通过按住左或右来改变。要让它工作，我们需要几个变量：

```lua
function Player:new(area, x, y, opts)
    Player.super.new(self, area, x, y, opts)

    ...

    self.r = -math.pi/2
    self.rv = 1.66*math.pi
    self.v = 0
    self.max_v = 100
    self.a = 100
end
```

这里我把 `r` 定义为玩家正在朝向的角度。它一开始是 `-math.pi/2`，也就是朝上。在 LÖVE 里角度是按顺时针方式工作的，也就是说 `math.pi/2` 是朝下，`-math.pi/2` 是朝上（而 0 是朝右）。接着，`rv` 变量表示用户按左或右时角度变化的速度。然后是 `v`，表示玩家的速度；再然后是 `max_v`，表示可能的最大速度。最后一个属性是 `a`，表示玩家的加速度。这些都是通过试错得出的。

要用所有这些变量更新玩家的位置，我们可以这样做：

```lua
function Player:update(dt)
    Player.super.update(self, dt)

    if input:down('left') then self.r = self.r - self.rv*dt end
    if input:down('right') then self.r = self.r + self.rv*dt end

    self.v = math.min(self.v + self.a*dt, self.max_v)
    self.collider:setLinearVelocity(self.v*math.cos(self.r), self.v*math.sin(self.r))
end
```

前两行定义了当用户按下左键或右键时会发生什么。重要的是，注意根据我们使用的 Input 库，这些绑定必须事先定义好，而我在 `main.lua` 里已经这么做了（因为我们将用一个全局 Input 对象处理所有输入）：

```lua
function love.load()
    ...
    input:bind('left', 'left')
    input:bind('right', 'right')
    ...
end
```

所以每当用户按下左或右时，对应玩家角度的 `r` 属性就会朝相应的方向改变 `1.66*math.pi` 弧度。这里要注意的一件重要事情是，这个值乘上了 `dt`，本质上意味着这个值是以“每秒”为单位运作的。所以角度变化的速度是每秒 `1.66*math.pi` 弧度。这是我们在第一篇文章里讲过的游戏循环工作方式的结果。

在这之后，我们设置 `v` 属性。这个稍微复杂一点，但如果你用其它语言做过类似的事，应该会觉得熟悉。原本的计算是 `self.v = self.v + self.a*dt`，也就是用加速度增加速度。在这里，我们每秒增加 100。但我们还定义了 `max_v` 属性，它应该限制允许的最大速度。如果我们不限制最大速度，`self.v = self.v + self.a*dt` 就会永远不断地增加 `v`，永无止境，玩家会变成索尼克。我们可不想要那样！所以防止这种情况发生的一种办法是这样的：

```lua
function Player:update(dt)
    ...

    self.v = self.v + self.a*dt
    if self.v >= self.max_v then
        self.v = self.max_v
    end

    ...
end
```

这样，每当 `v` 超过 `max_v` 时，它就会被截断在那个值，而不是越过去。另一种简写方式是使用 [`math.min`](https://pgl.yoyo.org/luai/i/math.min) 函数，它返回传给它的所有参数里的最小值。这里我们传入的是 `self.v + self.a*dt` 的结果和 `self.max_v`，这意味着如果相加的结果超过了 `max_v`，`math.min` 就会返回 `max_v`，因为它比相加的结果小。这是 Lua（以及其它语言）里非常常见且有用的模式。

最后，我们用 [`setLinearVelocity`](https://love2d.org/wiki/Body:setLinearVelocity) 把 Collider 的 x 和 y 速度设置为 `v` 属性乘以根据对象角度算出的相应分量。一般来说，每当你想沿某个方向移动某样东西，而你有角度可用时，你会用 `cos` 沿 x 轴移动它，用 `sin` 沿 y 轴移动它。这也是 2D 游戏开发中非常常见的模式。我会假设你在学校里学过为什么这样是有道理的（如果你没学过，就去 Google 上查查基础三角函数）。

我们可以做的最后一处改动是在 `GameObject` 类里，而且很简单。因为我们使用了物理引擎，某些变量（比如位置和速度）本质上我们拥有两份表示。我们有通过 `x, y` 和 `v` 属性表示的玩家位置和速度，也有通过 [`getPosition`](https://love2d.org/wiki/Body:getPosition) 和 [`getLinearVelocity`](https://love2d.org/wiki/Body:getLinearVelocity) 表示的 Collider 位置和速度。让这两种表示保持同步是个好主意，而自动实现这种同步的一种方法是修改所有游戏对象的父类：

```lua
function GameObject:update(dt)
    if self.timer then self.timer:update(dt) end
    if self.collider then self.x, self.y = self.collider:getPosition() end
end
```

所以这里我们只是说，如果对象定义了 `collider` 属性，那么 `x` 和 `y` 就会被设置为那个 collider 的位置。于是每当 collider 的位置变化时，对象自身对这个位置的表示也会相应变化。

如果你现在运行程序，应该会看到这样的画面：

<p align="center">
<img src="https://i.imgur.com/TI3ewJ4.gif" alt="教程配图"/>
</p>

你可以看到 Player 对象正常地四处移动，并在按下左右方向键时改变方向。这里一个重要细节是，被绘制的是通过 Area 对象里 `world:draw()` 调用画出的 Collider。我们并不真的只想画 collider，所以把那行注释掉、直接绘制 Player 对象是合理的：

```lua
function Player:draw()
    love.graphics.circle('line', self.x, self.y, self.w)
end
```

最后一件有用的事是把玩家正在朝向的方向可视化。这只需要从玩家的位置画一条指向他朝向方向的线即可：

```lua
function Player:draw()
    love.graphics.circle('line', self.x, self.y, self.w)
    love.graphics.line(self.x, self.y, self.x + 2*self.w*math.cos(self.r), self.y + 2*self.w*math.sin(self.r))
end
```

看起来像这样：

<p align="center">
<img src="https://i.imgur.com/zoxMXuc.gif" alt="教程配图"/>
</p>

这又是基础三角函数，用的和我刚才讲过的思路一样。一般来说，当你想得到一个距离位置 `A` 为 `distance` 个单位的位置 `B`，并且 `B` 相对于 `A` 位于某个特定的 `angle` 上时，模式大致是：`bx = ax + distance*math.cos(angle)`，`by = ay + distance*math.sin(angle)`。这样做在 2D 游戏开发中非常非常常见（至少在我的经验里是这样），所以对它的工作原理形成一种直觉是很有用的。

<br>

##### 玩家移动练习

**69.** 把下面的角度在脑子里换算成度数，并说出它们属于哪个象限（左上、右上、左下还是右下）。注意，在 LÖVE 里角度是按顺时针计数的，而不是你在学校学的逆时针。

```lua
math.pi/2
math.pi/4
3*math.pi/4
-5*math.pi/6
0
11*math.pi/12
-math.pi/6
-math.pi/2 + math.pi/4
3*math.pi/4 + math.pi/3
math.pi
```

**70.** 加速度属性 `a` 需要存在吗？如果它不存在，玩家的 update 函数会是什么样？它存在到底有什么好处？

**71.** 如果要使用的角度是 `-math.pi/4`、距离是 `100`，求从位置 `A` 出发的点 `B` 的 `(x, y)` 位置。

<p align="center">
<img src="https://i.imgur.com/DJveW9a.png" alt="教程配图"/>
</p>

**72.** 如果要使用的角度是 `math.pi/4`、距离是 `50`，求从位置 `B` 出发的点 `C` 的 `(x, y)` 位置。位置 `A` 和 `B`，以及它们之间的距离和角度都和上一题相同。

<p align="center">
<img src="https://i.imgur.com/9xZziTI.png" alt="教程配图"/>
</p>

**73.** 基于前两道练习，当你需要从点 `A` 走到某个点 `C`，而你能用的只是一些中间点、并且每个中间点都可以通过角度和距离到达时，其中的通用模式是什么？

**74.** 前面提到 Player 属性和 Collider 属性的同步时，说的是位置和速度，但旋转呢？collider 有一个可以通过 [`getAngle`](https://love2d.org/wiki/Body:getAngle) 访问的旋转角度。为什么不也把它同步到 `r` 属性上？

<br>

#### 垃圾回收

现在我们已经加入了物理引擎代码和一些移动代码，可以专注于一件我一直忽略到现在的重要事情，那就是处理内存泄漏。在任何编程环境里都可能发生的一种情况是：你泄漏了内存，而这可能带来各种各样的坏影响。在像 Lua 这样的托管语言里，这可能是一个更烦人、更难处理的问题，因为比起你自己完全掌控内存，这些事情更多地隐藏在黑箱之后。

垃圾回收器的工作方式是：当不再有引用指向一个对象时，它最终会被回收。所以如果你有一张表只被变量 `a` 引用，一旦你写下 `a = nil`，垃圾回收器就会明白被引用过的这张表已经没有任何东西引用它了，于是在未来的某个垃圾回收周期里，这张表就会从内存中被移除。问题出现在当一个对象被多次引用，而你在所有这些地方都忘了解除引用的时候。

例如，当我们用 `addGameObject` 创建一个新对象时，发生的事情是这个对象被加入 `.game_objects` 列表。这算作一个指向该对象的引用。而那个函数里我们还会返回对象本身。之前我们做过类似 `self.player = self.area:addGameObject('Player', ...)` 的事，这意味着除了在 Area 对象内部的列表里持有对该对象的引用之外，我们还在 `self.player` 变量里持有了对它的引用。也就是说，当我们写下 `self.player.dead`、Player 对象被从 Area 对象的游戏对象列表里移除时，它仍然不会被回收，因为 `self.player` 还指向它。所以在这个例子里，要真正把 Player 对象从内存中移除，我们必须既把 `dead` 设为 true，然后又写下 `self.player = nil`。

这只是它可能如何发生的一个例子，但这个问题到处都可能发生，使用别人的库时尤其要小心。比如，我写的物理库里有一个 `setObject` 函数，你把对象传进去，让 Collider 持有对它的引用。如果那个对象死掉了，它会从内存中被移除吗？不会，因为 Collider 仍然持有对它的引用。同样的问题，只是场景不同。解决这个问题的一种方式是显式地销毁对象，给它们一个 `destroy` 函数，由它负责解除引用。

所以，我们可以给所有对象加上这个：

```lua
function GameObject:destroy()
    self.timer:destroy()
    if self.collider then self.collider:destroy() end
    self.collider = nil
end
```

现在所有对象都有了这样一个默认的 `destroy` 函数。这个函数会调用 EnhancedTimer 对象的 `destroy` 函数以及 [Collider 的对应函数](https://github.com/SSYGEA/windfield#destroy-1)。这些函数做的事情，本质上就是解除那些用户很可能希望从内存中移除的东西的引用。比如，在 `Collider:destroy` 内部，发生的事情之一就是调用了 `self:setObject(nil)`，因为如果我们想销毁这个对象，就不希望 Collider 再持有对它的引用。

然后我们还可以像这样修改 Area 的 update 函数：

```lua
function Area:update(dt)
    if self.world then self.world:update(dt) end

    for i = #self.game_objects, 1, -1 do
        local game_object = self.game_objects[i]
        game_object:update(dt)
        if game_object.dead then 
            game_object:destroy()
            table.remove(self.game_objects, i) 
        end
    end
end
```

如果一个对象的 `dead` 属性被设为 true，那么除了把它从游戏对象列表里移除之外，我们还会调用它的 destroy 函数，这会清除掉对它的大部分引用。我们可以进一步扩展这个概念，意识到物理世界本身也有一个 [World:destroy](https://github.com/SSYGEA/windfield#destroy)，所以在销毁 Area 对象时我们可能也想用它：

```lua
function Area:destroy()
    for i = #self.game_objects, 1, -1 do
        local game_object = self.game_objects[i]
        game_object:destroy()
        table.remove(self.game_objects, i)
    end
    self.game_objects = {}

    if self.world then
        self.world:destroy()
        self.world = nil
    end
end
```

销毁一个 Area 时，我们先销毁它里面的所有对象，然后如果存在物理世界的话再销毁它。现在我们可以修改 Stage 房间来适应这一点：

```lua
function Stage:destroy()
    self.area:destroy()
    self.area = nil
end
```

然后我们还可以修改 `gotoRoom` 函数：

```lua
function gotoRoom(room_type, ...)
    if current_room and current_room.destroy then current_room:destroy() end
    current_room = _G[room_type](...)
end
```

我们检查 `current_room` 是不是一个存在的变量、并且是否包含 `destroy` 属性（基本上就是在问它是否持有一个真正的房间），如果是的话就调用 destroy 函数。然后我们继续进行切换到目标房间的操作。

同样重要的是要记住，现在有了 destroy 函数之后，所有对象都必须遵循下面这个模板：

```lua
NewGameObject = GameObject:extend()

function NewGameObject:new(area, x, y, opts)
    NewGameObject.super.new(self, area, x, y, opts)
end

function NewGameObject:update(dt)
    NewGameObject.super.update(self, dt)
end

function NewGameObject:draw()

end

function NewGameObject:destroy()
    NewGameObject.super.destroy(self)
end
```

现在，这一切都很好，但我们要如何测试自己是否真的把东西从内存里移除了呢？我喜欢的一篇回答这个问题的博客文章是[这一篇](https://bitsquid.blogspot.com.br/2011/08/fixing-memory-issues-in-lua.html)，它提供了一个相对简单的追踪泄漏的方案：

```lua
function count_all(f)
    local seen = {}
    local count_table
    count_table = function(t)
        if seen[t] then return end
            f(t)
	    seen[t] = true
	    for k,v in pairs(t) do
	        if type(v) == "table" then
		    count_table(v)
	        elseif type(v) == "userdata" then
		    f(v)
	        end
	end
    end
    count_table(_G)
end

function type_count()
    local counts = {}
    local enumerate = function (o)
        local t = type_name(o)
        counts[t] = (counts[t] or 0) + 1
    end
    count_all(enumerate)
    return counts
end

global_type_table = nil
function type_name(o)
    if global_type_table == nil then
        global_type_table = {}
            for k,v in pairs(_G) do
	        global_type_table[v] = k
	    end
	global_type_table[0] = "table"
    end
    return global_type_table[getmetatable(o) or 0] or "Unknown"
end
```

我不打算逐行讲这段代码做了什么，因为文章里有解释，但把它加到 `main.lua` 里，然后在 `love.load` 里加上这个：

```lua
function love.load()
    ...
    input:bind('f1', function()
        print("Before collection: " .. collectgarbage("count")/1024)
        collectgarbage()
        print("After collection: " .. collectgarbage("count")/1024)
        print("Object count: ")
        local counts = type_count()
        for k, v in pairs(counts) do print(k, v) end
        print("-------------------------------------")
    end)
    ...
end
```

它的作用是：每当你按下 `f1`，它会显示一次垃圾回收周期之前的内存量和之后的内存量，还会显示内存里有哪些对象类型。这很有用，因为现在我们可以比如创建一个装满对象的全新 Stage，删掉它，然后看看内存是否保持在 Stage 创建之前的水准（或者至少是可接受地接近，嘿嘿xD）。如果保持不变，说明我们没有泄漏内存；如果没有，那就说明我们泄漏了，需要找出原因。

<p align="center">
<img src="https://i.imgur.com/cOIeD6h.png" alt="教程配图"/>
</p>

<br>

##### 垃圾回收练习

**75.** 绑定 `f2` 键，通过 `gotoRoom` 调用创建并激活一个新的 Stage。

**76.** 绑定 `f3` 键来销毁当前房间。

**77.** 按几次 `f1` 键查看使用的内存量。之后快速交替按几次 `f2` 和 `f3` 键来创建和销毁新房间。然后再按几次 `f1` 键查看使用的内存量。它和最初的内存量一样，还是更多了？

**78.** 让 Stage 房间生成 100 个 Player 对象，而不是只有 1 个，做法类似这样：

```lua
function Stage:new()
    ...
    for i = 1, 100 do 
        self.area:addGameObject('Player', gw/2 + random(-4, 4), gh/2 + random(-4, 4))
    end
end
```

同时修改 Player 的 update 函数，让 Player 对象不再移动（把移动代码注释掉）。现在重复上一题的过程。使用的内存量有变化吗？总体结果变了吗？

<br>

---

* ### [BYTEPATH on Steam](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [Tutorial files](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-04/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-06/)
