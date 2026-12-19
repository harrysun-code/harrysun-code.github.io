---
title: 构建一款完整的游戏：BYTEPATH 教程：第 15 部分 - 完结
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 16/16 部分：完结）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 16/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

在这最后一篇文章里，我们会讲一些不适合放进之前任何一篇、但对一款完整的游戏又有些必要的主题。按顺序，我们将涵盖：数据的保存与加载、成就、着色器和音频。

##### 保存与加载

因为这款游戏不需要我们保存任何类型的关卡数据，保存与加载变得非常非常简单。我们会用一个叫 [bitser](https://github.com/gvx/bitser/) 的库来做，以及它的两个函数：[`dumpLoveFile`](https://github.com/gvx/bitser/blob/master/USAGE.md#dumplovefile) 和 [`loadLoveFile`](https://github.com/gvx/bitser/blob/master/USAGE.md#loadlovefile)。这些函数会使用 [`love.filesystem`](https://love2d.org/wiki/love.filesystem) 把我们传入的任何数据保存到文件或从文件加载。如链接所述，文件会根据你的操作系统保存到不同的目录。如果你在 Windows 上，文件会保存在 `C:\Users\user\AppData\Roaming\LOVE`。我们可以用 [`love.filesystem.setIdentity`](https://love2d.org/wiki/love.filesystem.setIdentity) 改变保存位置。如果我们把 identity 设为 `BYTEPATH`，那么存档文件就会保存在 `C:\Users\user\AppData\Roaming\BYTEPATH`。

无论如何，我们只需要两个函数：`save` 和 `load`。它们会定义在 `main.lua` 里。先从 save 函数开始：

```lua
function save()
    local save_data = {}
    -- Set all save data here
    bitser.dumpLoveFile('save', save_data)
end
```

save 函数相当直白。我们会创建一个新的 `save_data` 表，把所有想保存的数据放进去。比如，如果我们想保存玩家有多少技能点，就写 `save_data.skill_points = skill_points`，这意味着 `save_data.skill_points` 会包含我们 `skill_points` 全局变量所包含的值。所有其他类型的数据也是一样。不过重要的是要限定自己只保存值和值的表。保存完整的对象、图片以及其他更复杂的数据类型多半不会工作。

无论如何，在我们把所有想保存的东西加进 `save_data` 之后，只需调用 `bitser.dumpLoveFile`，把所有数据保存到 `'save'` 文件。这会在 `C:\Users\user\AppData\Roaming\BYTEPATH` 里创建一个叫 `save` 的文件，一旦这个文件存在，我们关心保存的所有信息就都保存了。我们可以在游戏关闭时或每一轮结束时调用这个函数，完全由你决定。我唯一能想到的、只在游戏结束时调用它的问题是：如果游戏崩溃了，玩家的进度多半不会被保存，所以这可能是个问题。

现在看 load 函数：

```lua
function load()
    if love.filesystem.exists('save') then
        local save_data = bitser.loadLoveFile('save')
	-- Load all saved data here
    else
        first_run_ever = true
    end
end
```

load 函数的工作方式非常相似，只是方向相反。我们用保存文件的名字（`save`）调用 `bitser.loadLoveFile`，然后把所有数据放进一个本地的 `save_data` 表。一旦所有保存的数据都在这个表里，我们就可以把它们赋给合适的变量。比如，现在如果想加载玩家的技能点，就写 `skill_points = save_data.skill_points`，也就是把保存的技能点赋给我们的全局技能点变量。

另外，load 函数需要一点额外逻辑才能正常工作。如果玩家是第一次运行游戏，存档文件不会存在，这意味着当我们试图加载它时会崩溃。为了防止这一点，我们用 [`love.filesystem.exists`](https://love2d.org/wiki/love.filesystem.exists) 检查它是否存在，只有存在才加载。如果不存在，就把全局变量 `first_run_ever` 设为 true。这个变量很有用，因为一般来说，如果是玩家第一次运行游戏，我们想做几件不同的事，比如运行某种教程，或显示某种只有初次玩家才需要的消息。load 函数会在 `love.load` 里、游戏加载时被调用一次。重要的是这个函数要在 `globals.lua` 文件加载之后被调用，因为我们会在其中覆盖全局变量。

保存/加载的内容就到此为止。真正需要保存和加载什么会留作练习，因为这取决于你决定实现什么。比如，如果你完全按照第 13 篇文章实现技能树，那么你多半想保存和加载 `bought_node_indexes` 表，因为它包含玩家购买的所有节点。

<br>

##### 成就

由于游戏的简单性，成就也非常容易实现（至少与其他所有东西相比是如此 xD）。我们要做的是简单地建一个叫 `achievements` 的全局表。这个表会以代表成就名称的键和代表该成就是否解锁的值来填充。举例来说，如果我们有一个叫 `'50K'` 的成就，当玩家在一轮里达到 50,000 分时解锁，那么 `achievements['50K']` 在这个成就已解锁时为 true，否则为 false。

为了示范它如何工作，我们来创建 `10K Fighter` 成就，当玩家用 Fighter 飞船达到 10,000 分时解锁。要做到这一点，我们只需要在每一轮结束时，如果分数超过 10K 且玩家当前使用的飞船是 'Fighter'，就把 `achievements['10K Fighter']` 设为 true。看起来如下：

```lua
function Stage:finish()
    timer:after(1, function()
        gotoRoom('Stage')

        if not achievements['10K Fighter'] and score >= 10000 and device = 'Fighter' then
            achievements['10K Fighter'] = true
            -- Do whatever else that should be done when an achievement is unlocked
        end
    end)
end
```

如你所见，这是很小的一段代码。我们唯一要确保的是每个成就只触发一次，做法是先检查那个成就是否已经解锁。如果还没有，我们就继续。

我还不知道 Steam 的成就系统是如何工作的，但我假设我们可以调用某个函数或一组函数来为玩家解锁成就。如果是这样，我们就会在我们把 `achievements['10K Fighter']` 设为 true 的地方调用这个函数。最后要记住的一点是，成就需要被保存和加载，所以在 `save` 和 `load` 函数里加回相应的代码很重要。

<br>

##### 着色器

到目前为止的游戏里我用了大约 3 个着色器，而我们只讲其中一个。不过由于其他的都使用同样的"框架"，它们可以用类似的方式应用到屏幕上，尽管每个着色器的内容差异很大。另外，我不是着色器大神，所以我肯定做了很多非常愚蠢的事情，而且有更好的方式来做我接下来要说的所有事。学习着色器可能是我游戏开发路上最难的部分，我对它们的熟悉程度仍然达不到对自己代码库其余部分的水平。

说完这些，我们要实现一个简单的 RGB 偏移着色器，并只把它应用到游戏中少数几个选定的实体上。像素着色器工作的基本方式是：我们写一些代码，这段代码会被应用到传入着色器的纹理中的所有像素上。你可以在[这里](https://love2d.org/wiki/Shader)阅读更多关于基础的内容。

我在尝试把这个像素着色器应用到游戏中不同对象时发现的问题之一是：你不能直接在那个对象的代码里应用它。出于某种原因（懂行的人能在这里给你确切的原因），每当我们使用线条、矩形等基本图元时，像素着色器都不会被正确应用。而且即使我们用的是精灵而不是基本形状，RGB 偏移着色器也不会按我们想要的方式应用，因为这个效果需要超出精灵边界。但由于像素着色器只应用于纹理中的像素，当我们试图应用它时，它只会读取精灵边界内的像素，所以效果不生效。

为了解决这个问题，我默认的做法是：把想应用效果 X 的对象画到一个新的画布上，然后把像素着色器应用到整个画布。在这款绘制顺序基本无关紧要的游戏里，这几乎没有任何缺点。然而在绘制顺序更重要的游戏里（比如 2.5D 俯视类游戏），这样做会变得更复杂，所以它不是什么通用方案。

<br>

###### rgb_shift.frag

在开始为这一切编码之前，先把真正的像素着色器解决了，因为它非常简单：

```lua
extern vec2 amount;
vec4 effect(vec4 color, Image texture, vec2 tc, vec2 pc) {
    return color*vec4(Texel(texture, tc - amount).r, Texel(texture, tc).g, 
    Texel(texture, tc + amount).b, Texel(texture, tc).a);
}
```

我把它放在 `resources/shaders` 里一个叫 `rgb_shift.frag` 的文件里，并在 `Stage` 房间用 [`love.graphics.newShader`](https://love2d.org/wiki/love.graphics.newShader) 加载它。所有像素着色器的入口是 `effect` 函数。这个函数接收一个 `color` 向量，即用 `love.graphics.setColor` 设置的那个，只是它的范围不是 0-255，而是 0-1。所以如果当前颜色被设为 255, 255, 255, 255，那么这个 vec4 的值就是 1.0, 1.0, 1.0, 1.0。它接收的第二样东西是要应用着色器的 `texture`。这个纹理可以是画布、精灵，或 LÖVE 里任何可绘制的对象。像素着色器会自动遍历这个纹理中的所有像素，把 `effect` 函数内的代码应用到每个像素上，用返回值替换它的像素值。像素值始终是 vec4 对象，对应红、绿、蓝、alpha 4 个分量。

第三个参数 `tc` 表示纹理坐标。纹理坐标的范围是 0 到 1，表示当前像素在纹理中的位置。左上角是 `0, 0`，右下角是 `1, 1`。我们会把它与 [`texture2D`](https://www.shaderific.com/glsl-functions/) 函数（在 LÖVE 里叫 `Texel`）一起使用，来获取当前像素的内容。第四个参数 `pc` 表示屏幕空间中的像素坐标。这个着色器我们不会用到它。

最后，在深入 effect 函数之前我们需要知道的最后一件事是：我们可以给着色器传值，以某种方式操纵它。这里我们传入一个叫 `amount` 的 vec2，它控制 RGB 偏移效果的大小。值可以用 [`send`](https://love2d.org/wiki/Shader:send) 函数传入。

现在，构成整个效果的那一行代码如下：

```lua
return color*vec4(
    Texel(texture, tc - amount).r, 
    Texel(texture, tc).g, 
    Texel(texture, tc + amount).b, 
    Texel(texture, tc).a);
```

我们在这里做的是用 `Texel` 函数查找像素。但我们不想只查找当前位置的像素，我们还想查找相邻位置的像素，这样才能真正做到 RGB 偏移。这个效果的原理是把不同的通道（这里是红和蓝）朝不同方向偏移，让一切看起来充满故障感。所以我们本质上是在查找位置 `tc - amount` 和 `tc + amount` 处的像素，然后取那个像素的红、蓝值，连同原始像素的绿值一起输出。这里其实可以做个小优化，因为我们取了两次同一个位置（绿色和 alpha 分量），但对这么简单的东西来说无所谓。

<br>

###### 选择性绘制

既然我们只想把这个像素着色器应用到少数几个特定实体上，我们需要想办法只绘制特定实体。最简单的办法是给每个实体打上一个标签，然后在 `Area` 对象里创建一个替代的 `draw` 函数，只绘制带该标签的对象。定义标签如下：

```lua
function TrailParticle:new(area, x, y, opts)
    TrailParticle.super.new(self, area, x, y, opts)
    self.graphics_types = {'rgb_shift'}
    ...
end
```

然后创建一个只绘制带特定标签对象的新 draw 函数，如下：

```lua
function Area:drawOnly(types)
    table.sort(self.game_objects, function(a, b) 
        if a.depth == b.depth then return a.creation_time < b.creation_time
        else return a.depth < b.depth end
    end)

    for _, game_object in ipairs(self.game_objects) do 
        if game_object.graphics_types then
            if #fn.intersection(types, game_object.graphics_types) > 0 then
                game_object:draw() 
            end
        end
    end
end
```

这与普通的 `Area:draw` 函数完全一样，只是多了一些额外逻辑。我们用 [`intersection`](https://github.com/Yonaba/Moses/blob/master/doc/tutorial.md#intersection-array-) 判断对象的 `graphics_types` 表与我们传入的 `types` 表之间是否有共同元素。举例来说，如果我们决定只想绘制 `rgb_shift` 类型的对象，就调用 `area:drawOnly({'rgb_shift'})`，于是我们传入的这个表会与每个对象的 `graphics_types` 比对。如果它们之间有任何相同元素，`#fn.intersection` 就会大于 0，也就是说可以绘制该对象。

类似地，我们还会想实现一个 `Area:drawExcept` 函数，因为每当我们把一个对象画到一个画布上时，我们不想再把它画到另一个上，这意味着我们需要在某个时刻把某些类型的对象排除在绘制之外。它看起来如下：

```lua
function Area:drawExcept(types)
    table.sort(self.game_objects, function(a, b) 
        if a.depth == b.depth then return a.creation_time < b.creation_time
        else return a.depth < b.depth end
    end)

    for _, game_object in ipairs(self.game_objects) do 
        if not game_object.graphics_types then game_object:draw() 
        else
            if #fn.intersection(types, game_object.graphics_types) == 0 then
                game_object:draw()
            end
        end
    end
end
```

所以这里如果对象没有定义 `graphics_types` 就绘制它，以及当它与 `types` 表的交集为 0 时也绘制它，也就是说它的图形类型不属于调用者指定的那些。

<br>

###### 画布 + 着色器

有了这些认识，现在我们可以真正实现这个效果了。目前我们只在 `TrailParticle` 对象上实现它，这意味着玩家和投射物产生的轨迹会被 RGB 偏移。把 RGB 偏移只应用到 TrailParticle 这类对象上的主要方式如下：

```lua
function Stage:draw()
    ...
    love.graphics.setCanvas(self.rgb_shift_canvas)
    love.graphics.clear()
    	camera:attach(0, 0, gw, gh)
    	self.area:drawOnly({'rgb_shift'})
    	camera:detach()
    love.graphics.setCanvas()
    ...
end
```

这看起来与我们平常绘制东西的方式类似，只是现在我们不是画到 `main_canvas`，而是画到新建的 `rgb_shift_canvas`。更重要的是，我们只绘制带 `'rgb_shift'` 标签的对象。这样这个画布就会包含我们需要的所有对象，供我们稍后应用像素着色器。我在绘制 [`Shockwave`](https://kpulv.com/309/Dev_Log__Shader_Follow_Up/) 和 [`Downwell`](https://github.com/SSYGEN/blog/issues/9) 效果时用了类似的思路。

画完所有各自的效果画布之后，我们可以把主游戏画到 `main_canvas` 上，排除那些我们已经在其他画布上画过的东西。也就是这样：

```lua
function Stage:draw()
    ...
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
        camera:attach(0, 0, gw, gh)
        self.area:drawExcept({'rgb_shift'})
        camera:detach()
	love.graphics.setCanvas()
  	...
end
```

然后最后我们可以应用想要的效果。做法是把 `rgb_shift_canvas` 画到另一个叫 `final_canvas` 的画布上，但这次应用 RGB 偏移像素着色器。看起来如下：

```lua
function Stage:draw()
    ...
    love.graphics.setCanvas(self.final_canvas)
    love.graphics.clear()
        love.graphics.setColor(255, 255, 255)
        love.graphics.setBlendMode("alpha", "premultiplied")
  
        self.rgb_shift:send('amount', {
      	random(-self.rgb_shift_mag, self.rgb_shift_mag)/gw, 
      	random(-self.rgb_shift_mag, self.rgb_shift_mag)/gh})
        love.graphics.setShader(self.rgb_shift)
        love.graphics.draw(self.rgb_shift_canvas, 0, 0, 0, 1, 1)
        love.graphics.setShader()
  
  	love.graphics.draw(self.main_canvas, 0, 0, 0, 1, 1)
  	love.graphics.setBlendMode("alpha")
  	love.graphics.setCanvas()
  	...
end
```

用 `send` 函数我们可以把 `amount` 变量的值改成我们想让着色器施加的偏移量。因为像素着色器里的纹理坐标介于 0 和 1 之间，所以我们要把传入的量除以 `gw` 和 `gh`。举例来说，如果我们想要 2 像素的偏移，`rgb_shift_mag` 会是 2，但传入的值会是 2/gw 和 2/gh，因为在像素着色器内部，左右 2 像素是由那个小数值表示的，而不是实际的 2。我们还把主画布画到 final 画布上，因为 final 画布应该包含所有我们想画的东西。

最后，在这个之外我们可以把这个 final 画布画到屏幕上：

```lua
function Stage:draw()
    ...
    love.graphics.setColor(255, 255, 255)
    love.graphics.setBlendMode("alpha", "premultiplied")
    love.graphics.draw(self.final_canvas, 0, 0, 0, sx, sy)
    love.graphics.setBlendMode("alpha")
    love.graphics.setShader()
end
```

我们本可以把所有东西直接画到屏幕上而不是先画到 `final_canvas`，但如果我们想对最终画面再应用一个全屏着色器，比如这个 [`distortion`](https://www.shadertoy.com/view/ldXGW4)，那么在一切被妥善装进一个画布之后再做会更容易。

于是所有这些最终会看起来像这样：

<p align="center">
<img src="https://i.imgur.com/DXDN7bH.gif" alt="教程配图">
</p>

正如预期，只有轨迹被 RGB 偏移，并像我们想要的那样带点故障感。

<br>

##### 音频

我对音频并不太在行，所以虽然有很多非常有趣且复杂的事情可做，我还是坚持自己知道的，就是在合适的时候播放声音。我们可以用 [ripple](https://github.com/tesselode/ripple) 来做到。

这个库的 API 相当简单，本质上归结为：用 `ripple.newSound` 加载声音，然后对返回的对象调用 `:play` 来播放。比如，如果我们想在玩家射击时播放射击音效，可以这样做：

```lua
-- in globals.lua
shoot_sound = ripple.newSound('resources/sounds/shoot.ogg')
```

```lua
function Player:shoot()
    local d = 1.2*self.w
    self.area:addGameObject('ShootEffect', ...
    shoot_sound:play()
    ...
end
```

于是用这种非常简单的方式，我们想要某个声音发生时就可以调用 `:play`。这个库还有其他好东西，比如改变声音的音调、循环播放声音、创建标签以便你可以改变所有带某标签声音的属性，等等。在实际游戏里我在此之上又额外做了一些事情，但这里不会一一展开。如果你购买了本教程，可以在 `sound.lua` 文件里看到全部内容。

<br>

#### 结束

本教程到此结束。我们绝没有讲完关于这款游戏可以讲的一切，但我们走过了最重要的部分。如果你一路跟随到现在，你应该对代码库有了良好的掌握，能够理解其中大部分内容；而如果你购买了本教程，你应该能带着对那里实际发生的事情更好的理解去阅读完整的源代码。

希望这篇教程对你有帮助，让你对制作一款游戏究竟意味着什么、以及如何从零走到最终结果有一些概念。理想情况下，既然你已经完成了这一切，你应该用从中学到的东西去做你自己的游戏，而不只是改这一个，因为那是一个好得多的练习，会检验你"从零开始"的能力。通常我开一个新项目时，基本上是把一堆我已知在多个项目间有用的代码复制粘贴过来，一般就是我们在第 1 到第 5 篇文章里讲过的那批"引擎"代码。

总之，我不知道该怎么收尾了……那就再见吧！

<br>

---

* ### [Steam 上的 BYTEPATH](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [教程文件](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-14/) | [目录](/posts/bytepath/)
