---
title: 构建一款完整的游戏：BYTEPATH 教程：第 13 部分 - 技能树
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 14/16 部分：技能树）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 14/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

在这篇文章里我们将专注于技能树的创建。[这是技能树目前的样子](https://streamable.com/9bj59)。我们不会一个一个手动摆放每个节点之类（那会留作练习），但我们会讲完让技能树落地并按预期工作所需的一切。

首先我们会专注于如何定义每个节点，然后是如何读取这些定义、创建必要的对象并把合适的被动效果应用到玩家身上。接着我们会转向主要对象（Node 和 Line），之后会讲树的保存与加载。最后我们要做的是实现让玩家能够花费技能点的功能。

<br>

#### 技能树

定义技能树有很多不同的方法，各有优劣。大致有三种可选方案：

*   创建一个技能树编辑器，以可视化方式放置、链接节点并定义每个节点的属性；
*   创建一个技能树编辑器，以可视化方式放置和链接节点，但把每个节点的属性定义在文本文件里；
*   全部在文本文件里定义。

我喜欢保持实现的简单，也不怕做大量手动而枯燥的工作，这意味着我通常会以这种方式解决问题。对上面的选项来说，这意味着我会选第三种。

前两种方案要求我们构建一个可视化的技能树编辑器。要理解这具体意味着什么，我们应该试着列出可视化技能树编辑器会具备的高层特性：

*   放置新节点
*   把节点链接起来
*   删除节点
*   移动节点
*   用于定义每个节点属性的文本输入

这些差不多是我最初能想到的全部高层特性，而它们又隐含了一些其他事情：

*   节点很可能需要以某种方式相互对齐，这意味着我们需要某种对齐系统。也许节点只能按照某种网格系统来放置。
*   链接、删除和移动节点意味着我们需要能选中某些节点并对它们执行这些操作。也就是说节点选中是我们必须实现的另一个特性。
*   如果选择连属性也以可视化方式定义，那么文本输入就是必需的。在 LÖVE 里用少量工作让一个像样的 TextInput 元素跑起来有很多办法（https://github.com/keharriso/love-nuklear），所以我们只需要加上文本输入元素何时出现、以及写入后如何从中读取信息的逻辑。

如你所见，与我们到目前为止做过的事情相比，加一个技能树编辑器似乎不算多大的工作量。所以如果你想走那条路也完全可行，也许会让构建技能树的过程对你来说更舒服。但就像我说的，我一般不怕做大量手动而枯燥的工作，所以把所有东西定义在文本文件里对我来说毫无障碍。因此在这篇文章里我们不会做任何技能树编辑器的事情，而是把整个技能树定义在一个文本文件里。

<br>

#### 树的定义

那么要开始定义树，我们需要想想一个节点由哪些东西构成：

*   被动的文本：
    *   名称
    *   它修改的属性（6% Increased HP、+10 Max Ammo 等）
*   位置
*   链接的节点
*   节点类型（normal、medium 或 big）

举例来说，下面 gif 中展示的"4% Increased HP"节点：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41511105-eb6d8aec-7246-11e8-9153-fa14e5f79e98.gif" alt="教程配图">
</p>

可以有这样一个定义：

```lua
tree[10] = {
    name = 'HP', 
    stats = {
        {'4% Increased HP', 'hp_multiplier' = 0.04}
    }
    x = 150, y = 150,
    links = {4, 6, 8},
    type = 'Small',
}
```

我们假设 `(150, 150)` 是个合理的位置，并且与它链接的节点在 `tree` 表中的位置是 4、6、8（它自己的位置是 10，因为它定义在 `tree[10]` 里）。这样，我们就可以轻松地定义树中全部数百个节点，把这个巨大的表传给某个函数，由它读取所有内容、创建 Node 对象并相应地链接它们，然后我们就可以对树施加任何想要的逻辑了。

<br>

#### 节点与摄像机

既然我们对树文件的样子有了概念，就可以从它开始构建了。第一件事是创建一个新的 `SkillTree` 房间，然后在游戏开始时用 `gotoRoom` 进入它（因为目前我们要在这里工作）。这个房间的基础应当与 Stage 房间完全一样，所以我假设你不需要指引也能做到。

我们会在 `tree.lua` 文件里定义两个节点，但暂时只定义它们的位置。我们的目标是从那个文件里读取这些节点并在 SkillTree 房间里创建它们。可以这样定义：

```lua
tree = {}
tree[1] = {x = 0, y = 0}
tree[2] = {x = 32, y = 0}
```

可以这样读取它们：

```lua
function SkillTree:new()
    ...

    self.nodes = {}
    for _, node in ipairs(tree) do table.insert(self.nodes, Node(node.x, node.y)) end
end
```

这里我们假设 SkillTree 的所有对象都不放在 Area 里，这意味着我们不必用 `addGameObject` 往环境里添加新的游戏对象，也意味着我们要自己跟踪已存在的对象。这里我们在 `nodes` 表中做这件事。`Node` 对象可以是这样的：

```lua
Node = Object:extend()

function Node:new(x, y)
    self.x, self.y = x, y
end

function Node:update(dt)
    
end

function Node:draw()
    love.graphics.setColor(default_color)
    love.graphics.circle('line', self.x, self.y, 12)
end
```

所以这是一个完全不从 GameObject 扩展的简单对象。目前我们只把它在自己位置上画成一个圆。如果我们遍历 `nodes` 列表并对其中每个节点调用 update/draw，假设我们把摄像机锁定在位置 `0, 0`（不同于 Stage 里锁定在 `gw/2, gh/2`），那么应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/OKiTQju.png" alt="教程配图">
</p>

正如预期，我们在树文件里定义的两个节点都显示在这里。

<br>

##### 摄像机

要让技能树正常工作，我们得稍微改变摄像机的工作方式。现在我们应该有与 Stage 房间相同的行为，也就是说摄像机只是锁定在一个位置而不做任何有趣的事。但在 SkillTree 里我们希望摄像机可以用鼠标移动，并且玩家能够缩小（也能放大回来），以便一次看到更多树。

要移动它，我们想让玩家按住鼠标左键并拖动屏幕时，画面朝相反方向移动。所以如果玩家按住按钮并把鼠标向上移动，我们就想让摄像机向下移动。实现这一点的基本方法是同时记录鼠标在上一帧和这一帧的位置，然后让摄像机朝 `当前帧位置 - 上一帧位置` 向量的反方向移动。全部代码如下：

```lua
function SkillTree:update(dt)
    ...
  
    if input:down('left_click') then
        local mx, my = camera:getMousePosition(sx, sy, 0, 0, sx*gw, sy*gh)
        local dx, dy = mx - self.previous_mx, my - self.previous_my
        camera:move(-dx, -dy)
    end
    self.previous_mx, self.previous_my = camera:getMousePosition(sx, sy, 0, 0, sx*gw, sy*gh)
end
```

如果你试一下，它应该表现得符合预期。注意 `camera:getMousePosition` 与[默认实现](https://hump.readthedocs.io/en/latest/camera.html#camera:mousePosition)略有不同，这是因为我们处理画布的方式与库的预期不同。这是很久很久以前改的，我已经不记得为什么会是这样了，所以就照此办理。但如果你好奇，应该更仔细地研究一下它是否需要这样，或者是否存在某种我没想明白的、不加改动就能使用默认摄像机模块的方法。

至于放大/缩小，只要在用户按下滚轮上/下时适当地改变摄像机的 `scale` 即可：

```lua
function SKillTree:update(dt)
    ...
  	
    if input:pressed('zoom_in') then 
        self.timer:tween('zoom', 0.2, camera, {scale = camera.scale + 0.4}, 'in-out-cubic') 
    end
    if input:pressed('zoom_out') then 
        self.timer:tween('zoom', 0.2, camera, {scale = camera.scale - 0.4}, 'in-out-cubic') 
    end
end
```

这里我们用了 timer，让缩放更柔和、更好看。我们还把两个 tween 放在同一个 `'zoom'` id 下，因为我们想在开始另一个 tween 时让前一个停下。这段代码里剩下要做的事是给 scale 的上下限加约束，比如我们不想让它低于 0。

<br>

#### 链接与属性

有了前面的代码，我们应该能够添加节点并在树里移动了。现在我们要专注于把节点链接起来并显示它们的属性。

要把节点链接起来，我们会创建一个 `Line` 对象，这个 Line 对象在构造函数里接收它所链接的两个节点的 `id`。`id` 表示某个节点在 `tree` 对象中的索引。所以从 `tree[2]` 创建的节点会有 `id = 2`。我们可以这样改 Node 对象：

```lua
function Node:new(id, x, y)
    self.id = id
    self.x, self.y = x, y
end
```

而 Line 对象可以这样创建：

```lua
Line = Object:extend()

function Line:new(node_1_id, node_2_id)
    self.node_1_id, self.node_2_id = node_1_id, node_2_id
    self.node_1, self.node_2 = tree[node_1_id], tree[node_2_id]
end

function Line:update(dt)
    
end

function Line:draw()
    love.graphics.setColor(default_color)
    love.graphics.line(self.node_1.x, self.node_1.y, self.node_2.x, self.node_2.y)
end
```

这里我们用传入的 id 取出相关节点并存储在 `node_1` 和 `node_2` 里。然后我们简单地在这些节点的位置之间画一条线。

回到 SkillTree 房间，我们现在需要基于树中每个节点的 `links` 表来创建 Line 对象。假设现在我们有一棵这样的树：

```lua
tree = {}
tree[1] = {x = 0, y = 0, links = {2}}
tree[2] = {x = 32, y = 0, links = {1, 3}}
tree[3] = {x = 32, y = 32, links = {2}}
```

我们想让节点 1 链接到节点 2，节点 2 链接到 1 和 3，节点 3 链接到节点 2。在实现上，我们想遍历每个节点及其每个链接，然后基于这些链接创建 Line 对象。

```lua
function SkillTree:new()
    ...
  
    self.nodes = {}
    self.lines = {}
    for id, node in ipairs(tree) do table.insert(self.nodes, Node(id, node.x, node.y)) end
    for id, node in ipairs(tree) do 
        for _, linked_node_id in ipairs(node.links) do
            table.insert(self.lines, Line(id, linked_node_id))
        end
    end
end
```

最后还可以做的一件事是用 `'fill'` 模式画节点，否则我们的线会压在它们上面，看起来不太对：

```lua
function Node:draw()
    love.graphics.setColor(background_color)
    love.graphics.circle('fill', self.x, self.y, self.r)
    love.graphics.setColor(default_color)
    love.graphics.circle('line', self.x, self.y, self.r)
end
```

做完所有这些之后应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/7DxssVN.png" alt="教程配图">
</p>

---

至于属性，假设我们有这样一棵树：

```lua
tree[1] = {
    x = 0, y = 0, stats = {
    '4% Increased HP', 'hp_multiplier', 0.04, 
    '4% Increased Ammo', 'ammo_multiplier', 0.04
    }, links = {2}
}
tree[2] = {x = 32, y = 0, stats = {'6% Increased HP', 'hp_multiplier', 0.04}, links = {1, 3}}
tree[3] = {x = 32, y = 32, stats = {'4% Increased HP', 'hp_multiplier', 0.04}, links = {2}}
```

我们想实现这个效果：

<p align="center">
<img src="https://i.imgur.com/GusEHlM.gif" alt="教程配图">
</p>

无论放大还是缩小，只要用户把鼠标悬停在一个节点上，我们都想在一个小矩形里显示它的属性。

我们首先可以专注的是判断玩家是否悬停在节点上。最简单的办法是直接检查鼠标位置是否在每个节点定义的矩形之内：

```lua
function Node:update(dt)
    local mx, my = camera:getMousePosition(sx*camera.scale, sy*camera.scale, 0, 0, sx*gw, sy*gh)
    if mx >= self.x - self.w/2 and mx <= self.x + self.w/2 and 
       my >= self.y - self.h/2 and my <= self.y + self.h/2 then 
      	self.hot = true
    else self.hot = false end
end
```

每个节点都定义了宽和高，然后我们检查鼠标位置 `mx, my` 是否在这个宽高定义的矩形之内。如果是，就把 `hot` 设为 true，否则设为 false。所以 `hot` 就是一个告诉我们节点是否被悬停的布尔值。

接下来是画矩形。我们想让这个矩形画在屏幕上其他所有东西之上，所以在 Node 类里做不行，因为每个节点是依次绘制的，这意味着我们的矩形有时会落在一个或另一个节点后面。所以我们直接在 SkillTree 房间里做。而且也许更重要的是，我们会在 `camera:attach` 和 `camera:detach` 块之外做，因为我们想让这个矩形的大小无论放大缩小多少都保持不变。

它的基础形态如下：

```lua
function SkillTree:draw()
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
        ...
        camera:detach()

        -- Stats rectangle
        local font = fonts.m5x7_16
        love.graphics.setFont(font)
        for _, node in ipairs(self.nodes) do
            if node.hot then
                -- Draw rectangle and stats here
            end
        end
        love.graphics.setColor(default_color)
    love.graphics.setCanvas()
    ...
end
```

在画矩形之前我们需要弄清楚它的宽和高。宽度基于最长那条属性文本的尺寸，因为矩形按定义必须比它更大。为此我们可以尝试这样写：

```lua
function SkillTree:draw()
    ...
        for _, node in ipairs(self.nodes) do
            if node.hot then
                local stats = tree[node.id].stats
                -- Figure out max_text_width to be able to set the proper rectangle width
                local max_text_width = 0
                for i = 1, #stats, 3 do
                    if font:getWidth(stats[i]) > max_text_width then
                        max_text_width = font:getWidth(stats[i])
                    end
                end
            end
        end
    ...
end
```

`stats` 变量保存当前节点的属性列表。所以如果我们遍历的是节点 `tree[2]`，`stats` 就是 `{'4% Increased HP', 'hp_multiplier', 0.04, '4% Increased Ammo', 'ammo_multiplier', 0.04}`。属性表始终以 3 个元素为一组划分。首先是属性的可视化描述，然后是它要改变 Player 对象上的哪个变量，接着是效果的大小。我们只想要可视化描述，这意味着我们应该以步长 3 遍历这个表，这正是上面 for 循环在做的。

完成之后，我们要用正在使用的字体找出这个字符串的宽度，为此我们会用 [`font:getWidth`](https://love2d.org/wiki/Font:getWidth)。所有属性中的最大宽度会存进 `max_text_width` 变量，然后我们就可以从那里开始画矩形：

```lua
function SkillTree:draw()
    ...
        for _, node in ipairs(self.nodes) do
            if node.hot then
                ...
                -- Draw rectangle
                local mx, my = love.mouse.getPosition() 
                mx, my = mx/sx, my/sy
                love.graphics.setColor(0, 0, 0, 222)
                love.graphics.rectangle('fill', mx, my, 16 + max_text_width, 
        		font:getHeight() + (#stats/3)*font:getHeight())  
            end
        end
    ...
end
```

我们想在鼠标位置画矩形，只是现在不必用 `camera:getMousePosition`，因为我们不在摄像机变换下绘制。但我们也不能直接用 `love.mouse.getPosition`，因为我们的画布被 `sx, sy` 缩放，这意味着一旦游戏的比例不再是 1，LÖVE 函数返回的鼠标位置就不对了。所以我们必须把这个位置除以缩放比来得到合适的值。

拿到正确位置后，我们可以画一个宽度为 `16 + max_text_width`（两侧各约 8 像素边框）、高度为 `font:getHeight() + (#stats/3)*font:getHeight()` 的矩形。这个计算里的第一个元素（`font:getHeight()`）与宽度计算里的 16 目的相同，就是充当边框的某个值。这里矩形的上下边框是 `font:getHeight()/2`。第二部分就是每行属性文本所占的高度。由于属性按三个一组，把每条属性计为 `#stats/3` 再乘上行高是合理的。

最后要做的是画文本。我们知道所有文本的 x 位置会是 `8 + mx`，因为我们决定两侧各留 8 像素边框。我们还知道第一条文本的 y 位置会是 `my + font:getHeight()/2`，因为我们决定上下各留 `font:getHeight()/2` 边框。剩下要弄清的只是如何画多行，而这一点我们也已经知道了，因为我们决定矩形的高度是 `(#stats/3)*font:getHeight()`。这意味着每行分别画在 `1*font:getHeight()`、`2*font:getHeight()` 等处。全部代码如下：

```lua
function SkillTree:draw()
    ...
        for _, node in ipairs(self.nodes) do
            if node.hot then
                ...
                -- Draw text
                love.graphics.setColor(default_color)
                for i = 1, #stats, 3 do
                    love.graphics.print(stats[i], math.floor(mx + 8), 
          			math.floor(my + font:getHeight()/2 + math.floor(i/3)*font:getHeight()))
                end
            end
        end
    ...
end
```

这应该能得到我们想要的结果。顺便提一句，如果你把这段代码当整体看，它是这样的：

```lua
function SkillTree:draw()
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
        ...
  
        -- Stats rectangle
        local font = fonts.m5x7_16
        love.graphics.setFont(font)
        for _, node in ipairs(self.nodes) do
            if node.hot then
                local stats = tree[node.id].stats
                -- Figure out max_text_width to be able to set the proper rectangle width
                local max_text_width = 0
                for i = 1, #stats, 3 do
                    if font:getWidth(stats[i]) > max_text_width then
                        max_text_width = font:getWidth(stats[i])
                    end
                end
                -- Draw rectangle
                local mx, my = love.mouse.getPosition() 
                mx, my = mx/sx, my/sy
                love.graphics.setColor(0, 0, 0, 222)
                love.graphics.rectangle('fill', mx, my, 
        		16 + max_text_width, font:getHeight() + (#stats/3)*font:getHeight())
                -- Draw text
                love.graphics.setColor(default_color)
                for i = 1, #stats, 3 do
                    love.graphics.print(stats[i], math.floor(mx + 8), 
          			math.floor(my + font:getHeight()/2 + math.floor(i/3)*font:getHeight()))
                end
            end
        end
        love.graphics.setColor(default_color)
    love.graphics.setCanvas()
  
    ...
end
```

我知道如果几年前我看到这样的代码会非常难受。它看起来丑陋、杂乱，也许还令人困惑，但根据我的经验，这就是典型的游戏开发绘制代码。到处都是细小而看似随机的数字、像素级调整、各种不同的关注点混杂在一起而不是整体上连贯，等等。我已经非常习惯这类代码，它不再困扰我，我也建议你习惯它，因为根据我的经验，试图让它"更干净"只会带来更令人困惑、更不直观的东西。

<br>

#### 游戏性

现在我们能放置节点并把它们链接起来了，接下来要编写购买节点背后的逻辑。树会有一个或多个"入口"，玩家从那里开始购买节点，之后他只能购买与自己已购买节点相邻的节点。举例来说，按我自己设置树的方式，有一个不提供任何加成的中心起始节点，然后从它向外连出 4 个节点开始展开这棵树：

<p align="center">
<img src="https://i.imgur.com/Pbfilrh.png" alt="教程配图">
</p>

现在假设我们有一棵初始状态如下的树：

```lua
tree = {}
tree[1] = {x = 0, y = 0, links = {2}}
tree[2] = {x = 48, y = 0, stats = {'4% Increased HP', 'hp_multiplier', 0.04}, links = {3}}
tree[3] = {x = 96, y = 0, stats = {'6% Increased HP', 'hp_multiplier', 0.06}, links = {4}}
tree[4] = {x = 144, y = 0, stats = {'4% Increased HP', 'hp_multiplier', 0.04}}
```

<p align="center">
<img src="https://i.imgur.com/lA8fGhR.png" alt="教程配图">
</p>

我们想做的第一件事是让节点 #1 已经激活而其他节点没有。我所说的节点被激活，是指它已被玩家购买，其效果会在游戏过程中生效。由于节点 #1 没有效果，这样我们就可以创造一个树向外扩展的"初始节点"。

我们的做法是通过一个叫 `bought_node_indexes` 的全局表，它只包含一堆数字，指向树中哪些节点已被购买。这里我们只需要把 `1` 加进去，就意味着 `tree[1]` 会处于激活状态。我们还需要在视觉上稍微改变节点和链接，以便更容易看出哪些是激活的。目前我们简单地用灰色（alpha = 32 而非 255）来显示未解锁的节点，而不是白色：

```lua
function Node:update(dt)
    ...

    if fn.any(bought_node_indexes, self.id) then self.bought = true
    else self.bought = false end
end

function Node:draw()
    local r, g, b = unpack(default_color)
    love.graphics.setColor(background_color)
    love.graphics.circle('fill', self.x, self.y, self.w)
    if self.bought then love.graphics.setColor(r, g, b, 255)
    else love.graphics.setColor(r, g, b, 32) end
    love.graphics.circle('line', self.x, self.y, self.w)
    love.graphics.setColor(r, g, b, 255)
end
```

链接部分则是：

```lua
function Line:update(dt)
    if fn.any(bought_node_indexes, self.node_1_id) and 
       fn.any(bought_node_indexes, self.node_2_id) then 
      	self.active = true 
    else self.active = false end
end

function Line:draw()
    local r, g, b = unpack(default_color)
    if self.active then love.graphics.setColor(r, g, b, 255)
    else love.graphics.setColor(r, g, b, 32) end
    love.graphics.line(self.node_1.x, self.node_1.y, self.node_2.x, self.node_2.y)
    love.graphics.setColor(r, g, b, 255)
end
```

只有一条线的两个节点都被购买时它才会激活，这是合理的。如果我们在 SkillTree 房间的构造函数里设 `bought_node_indexes = {1}`，现在就会得到这样的画面：

<p align="center">
<img src="https://i.imgur.com/7tYdIG4.png" alt="教程配图">
</p>

如果我们设 `bought_node_indexes = {1, 2}`，就会得到这样：

<p align="center">
<img src="https://i.imgur.com/GISHDm8.png" alt="教程配图">
</p>

这正如我们预期的那样工作。现在我们要做的是加上必要的逻辑，让我们点击某个节点时，只要它连接到另一个已购买的节点就会被购买。判断玩家是否有足够的技能点购买某个节点，或在真正购买前加一个确认步骤，会留作练习。

在实现"只有连接到已购买节点的节点才能被购买"之前，我们必须先修复定义树的方式里的一个小问题。这是我们现在的定义：

```lua
tree = {}
tree[1] = {x = 0, y = 0, links = {2}}
tree[2] = {x = 48, y = 0, stats = {'4% Increased HP', 'hp_multiplier', 0.04}, links = {3}}
tree[3] = {x = 96, y = 0, stats = {'6% Increased HP', 'hp_multiplier', 0.06}, links = {4}}
tree[4] = {x = 144, y = 0, stats = {'4% Increased HP', 'hp_multiplier', 0.04}}
```

这个定义的问题之一是它是单向的。这是可以预期的，因为如果它是单向的，我们就得像这样在多个节点上重复定义连接：

```lua
tree = {}
tree[1] = {x = 0, y = 0, links = {2}}
tree[2] = {x = 48, y = 0, stats = {'4% Increased HP', 'hp_multiplier', 0.04}, links = {1, 3}}
tree[3] = {x = 96, y = 0, stats = {'6% Increased HP', 'hp_multiplier', 0.06}, links = {2, 4}}
tree[4] = {x = 144, y = 0, stats = {'4% Increased HP', 'hp_multiplier', 0.04, links = {3}}}
```

虽然这样做没有大问题，但我们可以做到只定义一次连接（任一方向），然后用一个操作自动把连接也定义到相反的方向上。

做法是遍历所有节点的列表，然后对每个节点遍历它的链接。对找到的每个链接，我们走到那个节点并把当前节点加进它的链接。举例来说，如果我们在节点 1 上看到它链接到 2，那么我们走到节点 2 并把 1 加进它的链接列表。这样我们就能确保凡是单向定义的连接在另一个方向上也成立。用代码表示如下：

```lua
function SkillTree:new()
    ...
    self.tree = table.copy(tree)
    for id, node in ipairs(self.tree) do
        for _, linked_node_id in ipairs(node.links or {}) do
            table.insert(self.tree[linked_node_id], id)
        end
    end
    ...
end
```

这里首先要注意的是，我们现在不再使用全局 `tree` 变量，而是把它复制到本地的 `self.tree` 属性，然后改用这个属性。在 SkillTree、Node 和 Line 对象的所有地方，我们都应该把对全局 `tree` 的引用改为 SkillTree 本地的 `tree` 属性。我们需要这样做，因为我们即将通过给某些节点的 links 表加数字来改变树的定义，而一般来说（正如我在第 10 篇文章里概述的），我们不希望以那种方式改变全局变量。这意味着每次进入 SkillTree 房间，我们都会把全局定义复制到本地并使用本地的那份。

有了这个，我们现在按前面说的遍历树中所有节点并把节点互相反链接。在 `ipairs` 调用里使用 `node.links or {}` 很重要，因为有些节点可能没有定义 links 表。还要注意我们在创建 Node 和 Line 对象之前做这件事，尽管严格来说并非必须。

这里还能做的一件事是注意到 `links` 表有时会有重复的值。取决于我们如何定义 `tree` 表，有时我们会双向放置节点，这意味着它们已经在所有应该出现的地方了。这本身不是问题，只是可能导致创建多个 Line 对象。为避免这一点，我们可以再遍历一次树，让所有 `links` 表只包含唯一的值：

```lua
function SkillTree:new()
    ...
    for id, node in ipairs(self.tree) do
        if node.links then
            node.links = fn.unique(node.links)
        end
    end
    ...
end
```

现在剩下要做的，就是让每次点击节点时检查它是否链接到某个已购买的节点：

```lua
function Node:update(dt)
    ...
    if self.hot and input:pressed('left_click') then
        if current_room:canNodeBeBought(self.id) then
            if not fn.any(bought_node_indexes, self.id) then
                table.insert(bought_node_indexes, self.id)
            end
        end
    end
    ...
end
```

这意味着如果一个节点正被悬停且玩家按下左键，我们会通过 SkillTree 的 `canNodeBeBought` 函数（还需要实现）检查这个节点能否被购买，如果能买就把它加进全局的 `bought_node_indexes` 表。这里我们也注意不把同一个节点加两次。不过即使加多次也不会真正改变什么或引发 bug。

`canNodeBeBought` 函数的工作方式是遍历传入节点的链接节点，看它们中是否有任何一个在 `bought_node_indexes` 表内。如果为真，说明这个节点连接到了已购买的节点，可以购买：

```lua
function SkillTree:canNodeBeBought(id)
    for _, linked_node_id in ipairs(self.tree[id]) do
        if fn.any(bought_node_indexes, linked_node_id) then return true end
    end
end
```

这应该会如预期般工作：

<p align="center">
<img src="https://i.imgur.com/T0kLsiQ.gif" alt="教程配图">
</p>

我们要讲的最后一个想法是如何把选中的节点应用到玩家身上。这比看起来简单，因为我们决定在第 11 和 12 篇文章里以特定方式组织一切。现在树定义看起来是这样：

```lua
tree = {}
tree[1] = {x = 0, y = 0, links = {2}}
tree[2] = {x = 48, y = 0, stats = {'4% Increased HP', 'hp_multiplier', 0.04}, links = {3}}
tree[3] = {x = 96, y = 0, stats = {'6% Increased HP', 'hp_multiplier', 0.06}, links = {4}}
tree[4] = {x = 144, y = 0, stats = {'4% Increased HP', 'hp_multiplier', 0.04}}
```

如果你注意一下，会发现第二个属性值是一个字符串，应该指向 Player 对象里定义的某个变量。这里这个变量是 `hp_multiplier`。如果回到 Player 对象里找 `hp_multiplier` 被用在哪里，我们会找到这个：

```lua
function Player:setStats()
    self.max_hp = (self.max_hp + self.flat_hp)*self.hp_multiplier
    self.hp = self.max_hp
    ...
end
```

它在 `setStats` 函数里作为我们基础 HP 加上某个固定 HP 值后的乘数使用，正如我们所预期。我们想从树得到的行为是：对 `bought_node_indexes` 里的所有节点，把它们的属性应用到玩家对应的变量上。所以如果那个表里有节点 2、3、4，那么玩家的 `hp_multiplier` 应该等于 1.14（0.04+0.06+0.04 加上基准值 1）。我们可以相当简单地这样做：

```lua
function treeToPlayer(player)
    for _, index in ipairs(bought_node_indexes) do
        local stats = tree[index].stats
        for i = 1, #stats, 3 do
            local attribute, value = stats[i+1], stats[i+2]
            player[attribute] = player[attribute] + value
        end
    end
end
```

我们把 `treeToPlayer` 这个函数定义在 `tree.lua` 里。正如预期，我们遍历所有已购买的节点，再遍历它们的所有属性。对每条属性我们取出属性名（`'hp_multiplier'`）和值（0.04、0.06）并应用到玩家身上。在我们讲的例子里，`player[attribute] = player[attribute] + value` 这一行会被解析为 `player.hp_multiplier = player.hp_multiplier + 0.04` 或 `player.hp_multiplier = player.hp_multiplier + 0.06`，取决于当前循环到哪个节点。这意味着到外层 for 结束时，我们会把买到的所有被动都应用到玩家的变量上。

要注意的是，不同的被动需要以略微不同的方式处理。有些被动是布尔值，有些应该应用到作为 Stat 对象的变量上，等等。所有这些差异都需要在这个函数内部处理。

<br>

**224.（CONTENT）** 实现技能点。我们有一个全局的 `skill_points` 变量，保存玩家拥有的技能点数。玩家每次在技能树里购买新节点时这个变量应当减 1。玩家没有技能点时不允许再购买节点。玩家最多可以购买 100 个节点。如果觉得有必要，你也可以把这些数字调整一下。举例来说，在我的游戏里每个节点的花费会基于玩家已购买的节点数而增加。

**225.（CONTENT）** 在购买节点之前实现一个步骤，让玩家可以取消自己的选择。也就是说玩家可以像要购买那样点击节点，但要确认购买必须按下"Apply Points"按钮。如果他改点"Cancel"按钮，所有选中的节点都可以被取消。它看起来像这样：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41511103-eb209372-7246-11e8-982b-5dbbd14a0d04.gif" alt="教程配图">
</p>

**226.（CONTENT）** 实现技能树。你可以把技能树实现成你认为合适的任何规模，但显然它越大可能的交互越多，也越有趣。这是我的树，供参考：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41511104-eb46ceca-7246-11e8-8345-efff87ebfeab.gif" alt="教程配图">
</p>

别忘了在 `treeToPlayer` 函数里为每种不同类型的被动添加相应的行为！

<br>

#### 结束

这样我们就结束了这篇文章。下一篇文章将专注于 Console 房间，再下一篇就是最后一篇。在最后一篇里我们会讲一些内容，其中之一是保存与加载。技能树有一个我们没谈到的方面，就是保存玩家购买的节点。我们希望这些节点在整个游玩过程中乃至玩家关闭游戏之后都保持已购买状态，所以在最后一篇文章里我们会更详细地讨论这一点。

就像我之前多次说过的，如果你不想做，你并不需要实现一棵技能树。如果你一路跟着做下来，你已经有了第 11 和 12 篇文章里实现的全部被动，你可以用任何你认为合适的方式把它们呈现给玩家。我选了树这种形式，但如果你觉得手动做一棵大树不划算，也完全可以选别的。

<br>

---

* ### [Steam 上的 BYTEPATH](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [教程文件](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-12/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-14/)
