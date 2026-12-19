---
title: 构建一款完整的游戏：BYTEPATH 教程：第 14 部分 - 控制台
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 15/16 部分：控制台）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 15/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

在这篇文章里我们会讲 Console 房间。与我们目前做的其他所有东西相比，Console 的实现要容易得多，因为归根结底它就是在屏幕上打印一些文本。

Console 房间将由 3 种不同类型的对象构成：行（line）、输入行（input line）和模块（module）。行就是出现在屏幕上的普通彩色文本行。比如在上面的示例里，":: running BYTEPATH..." 就是一行。作为数据结构，它只是一个保存行的位置及其文本和颜色的表。

输入行是玩家可以向其中键入内容的行。在上面的示例里，它们是带"arch"的那些。在输入行里键入特定命令会触发这些命令，通常它们会创建更多的行和模块。作为数据结构，它与行一样，只是多了一些额外逻辑：当添加到房间的最后一行是输入行时读取输入。

最后，模块是一种特殊对象，让用户能做一些比单纯键入命令更复杂的事情。比如玩家选择飞船时出现的整套东西就是其中一个模块。很多命令都会生成这类对象，举例来说，如果玩家想改变游戏的音量，他会键入"volume"，然后 Volume 模块会出现，让玩家选择想要的音量等级。这些模块都是独立的对象，Console 房间会在合适的时候负责创建和删除它们。

<br>

#### 行

那么我们从行开始。定义一行的基本方式如下：

```lua
{
    x = x, y = y, 
    text = love.graphics.newText(font, {boost_color, 'blue text', default_color, 'white text'}
}
```

它有一个 `x, y` 位置和一个 `text` 属性。这个 text 属性是一个 [Text](https://love2d.org/wiki/Text) 对象。我们用 LÖVE 的 Text 对象是因为它们让我们能轻松定义彩色文本。但在往 Console 房间里加行之前，我们必须先创建它，动手去做吧。它的基础应当与 SkillTree 的一样。

我们会添加一个 `lines` 表来保存所有文本行，然后在 draw 函数里遍历这个表并绘制每一行。我们还会添加一个名为 `addLine` 的函数，它会把新的文本行加入 `lines` 表：

```lua
function Console:new()
    ...
  
    self.lines = {}
    self.line_y = 8
    camera:lookAt(gw/2, gh/2)

    self:addLine(1, {'test', boost_color, ' test'})
end

function Console:draw()
    ...
    for _, line in ipairs(self.lines) do love.graphics.draw(line.text, line.x, line.y) end
    ...
end

function Console:addLine(delay, text)
    self.timer:after(delay, function() 
    	table.insert(self.lines, {x = 8, y = self.line_y, 
        text = love.graphics.newText(self.font, text)}) 
      	self.line_y = self.line_y + 12
    end)
end
```

这里还发生了几件额外的事情。首先是 `line_y` 属性，它跟踪我们下一次应该添加新行的 y 位置。每次调用 `addLine` 它都会加 12，因为我们想让新行加在前一行下面，就像普通终端里发生的那样。

另外 `addLine` 函数带一个延迟。这个延迟很有用，因为当我们往控制台里添加多行时，我们不想让它们在同一时刻全部出现。我们希望每次添加之间有一小段延迟，因为这会让一切感觉更好。我们在这里还能多做一件事：让每一行在带延迟添加的基础上，再逐个字符地添加。这样整行就不是一次性出现，而是每个字符带一点延迟加入，效果会更棒。出于时间考虑我没有做这个，但这是个不错的挑战（而且我们在 InfoText 对象里已经有了它的一部分逻辑）。

所有这些应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/iyuNgce.png" alt="教程配图">
</p>

如果我们添加多行，它也如预期般显示：

<p align="center">
<img src="https://i.imgur.com/QlTB4AY.png" alt="教程配图">
</p>

<br>

#### 输入行

输入行稍微复杂一点，但也没复杂多少。我们想做的第一件事是添加一个 `addInputLine` 函数，它的作用与 `addLine` 函数一样，只是它会添加默认的输入行文本并启用玩家的文本输入。我们使用的默认输入行文本是 `[root]arch~ `，只是一些放在输入前的风味文本，就像普通终端里那样。

```lua
function Console:addInputLine(delay)
    self.timer:after(delay, function()
        table.insert(self.lines, {x = 8, y = self.line_y, 
        text = love.graphics.newText(self.font, self.base_input_text)})
        self.line_y = self.line_y + 12
        self.inputting = true
    end)
end
```

而 `base_input_text` 看起来是这样：

```lua
function Console:new()
    ...
    self.base_input_text = {'[', skill_point_color, 'root', default_color, ']arch~ '}
    ...
end
```

我们还在每次添加新输入行时把 `inputting` 设为 true。这个布尔值用来告诉我们何时应该拾取键盘输入。如果在输入中，我们就把玩家键入的所有字符加进一个列表，把这个列表拼成一个字符串，然后把这个字符串加到我们的 Text 对象上。看起来如下：

```lua
function Console:textinput(t)
    if self.inputting then
        table.insert(self.input_text, t)
        self:updateText()
    end
end

function Console:updateText()
    local base_input_text = table.copy(self.base_input_text)
    local input_text = ''
    for _, character in ipairs(self.input_text) do input_text = input_text .. character end
    table.insert(base_input_text, input_text)
    self.lines[#self.lines].text:set(base_input_text)
end
```

而 `Console:textinput` 会在 `love.textinput` 被调用时被调用，后者在玩家按下按键时发生：

```lua
-- in main.lua
function love.textinput(t)
    if current_room.textinput then current_room:textinput(t) end
end
```

我们最后该做的一件事是确保回车和退格键正常工作。回车键会把 `inputting` 变为 false，并取出 `input_text` 表的内容做相应处理。所以如果玩家键入"help"然后按回车，我们就运行 help 命令。退格键则应该移除 `input_text` 表的最后一个元素：

```lua
function Console:update(dt)
    ...
    if self.inputting then
        if input:pressed('return') then
            self.inputting = false
	    -- Run command based on the contents of input_text here
            self.input_text = {}
        end
        if input:pressRepeat('backspace', 0.02, 0.2) then 
            table.remove(self.input_text, #self.input_text) 
            self:updateText()
        end
    end
end
```

最后，我们还可以模拟一个闪烁的光标作为加分项。基本做法是在 `base_input_text` 与 `input_text` 内容拼接后的宽度之后的位置画一个闪烁的矩形。

```lua
function Console:new()
    ...
    self.cursor_visible = true
    self.timer:every('cursor', 0.5, function() 
    	self.cursor_visible = not self.cursor_visible 
    end)
end
```

这样我们就让闪烁工作起来了，只有 `cursor_visible` 为 true 时才画矩形。接下来是画矩形：

```lua
function Console:draw()
    ...
    if self.inputting and self.cursor_visible then
        local r, g, b = unpack(default_color)
        love.graphics.setColor(r, g, b, 96)
        local input_text = ''
        for _, character in ipairs(self.input_text) do input_text = input_text .. character end
        local x = 8 + self.font:getWidth('[root]arch~ ' .. input_text)
        love.graphics.rectangle('fill', x, self.lines[#self.lines].y,
      	self.font:getWidth('w'), self.font:getHeight())
        love.graphics.setColor(r, g, b, 255)
    end
    ...
end
```

这里变量 `x` 保存光标的位置。我们给它加 8，因为每一行默认都从位置 8 开始画，所以如果不考虑这一点，光标的位置就会不对。我们还认为光标矩形的宽度是当前字体下 'w' 字母的宽度。一般来说 w 是可用的最宽字母，所以我们就用它。但这也可以是任何其他固定数字，比如 10、8 或随便什么。

所有这些应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/bWdGnsV.gif" alt="教程配图">
</p>

<br>

#### 模块

模块是包含特定逻辑、让玩家能在控制台里做某件事的对象。比如我们要实现的 `ResolutionModule` 会让玩家改变游戏的分辨率。我们会把模块与 Console 房间的其余代码分开，因为它们的逻辑可能过于繁杂，所以把它们做成独立对象是个好主意。我们要实现一个看起来像这样的模块：

<p align="center">
<img src="https://i.imgur.com/NyidxUK.gif" alt="教程配图">
</p>

这个特定模块会在玩家在输入行键入"resolution"并按下回车后被创建和添加。一旦激活，它就从控制台接管控制权，并用 `Console:addLine` 添加几行。然后在那些行之上它还有一些选择逻辑，让我们能挑选目标分辨率。一旦选好分辨率并且玩家按下回车，窗口就会改为那个新分辨率，我们用 `Console:addInputLine` 添加一个新的输入行，并停用这个 ResolutionModule 对象的选择功能，把控制权交还给控制台。

所有模块的工作方式都与此大体类似。它们被创建/添加，通过从 Console 房间接管控制权来做自己该做的事，行为完成后把控制权交还。我们可以在 Console 对象上这样实现基础部分：

```lua
function Console:new()
    ...
    self.modules = {}
    ...
end

function Console:update(dt)
    self.timer:update(dt)
    for _, module in ipairs(self.modules) do module:update(dt) end

    if self.inputting then
    ...
end
  
function Console:draw()
    ...
    for _, module in ipairs(self.modules) do module:draw() end
    camera:detach()
    ...
end
```

因为大部分代码都是我们自己写的，所以这里可以省去一些形式。尽管我刚才说我们会在 Console 对象与 Module 对象之间有这种交换玩家输入控制权的规则/接口，但实际上我们只需要把模块加进 `self.modules` 表，然后更新和绘制它们。每个模块会在合适的时候自行激活/停用，这意味着在 Console 这一侧我们其实不用做太多。

现在来创建 ResolutionModule：

```lua
function Console:update(dt)
    ...
    if self.inputting then
        if input:pressed('return') then
            self.line_y = self.line_y + 12
            local input_text = ''
            for _, character in ipairs(self.input_text) do 
                input_text = input_text .. character 
      	    end
            self.input_text = {}

            if input_text == 'resolution' then
                table.insert(self.modules, ResolutionModule(self, self.line_y))
            end
        end
        ...
    end
end
```

这里我们让 `input_text` 变量保存玩家在输入行键入的内容，然后如果这个文本等于"resolution"，就创建一个新的 ResolutionModule 对象并加进 `modules` 列表。大多数模块都需要对控制台的引用以及当前添加行的 y 位置，因为模块会被放在控制台当前已有行的下面。所以为了做到这一点，我们在创建新模块对象时同时传入 `self` 和 `self.line_y`。

ResolutionModule 本身相当直白。对这一个来说，我们要做的只是添加一堆行，加上少量在行之间选择的逻辑。添加这些行我们可以简单地这样做：

```lua
function ResolutionModule:new(console, y)
    self.console = console
    self.y = y

    self.console:addLine(0.02, 'Available resolutions: ')
    self.console:addLine(0.04, '    480x270')
    self.console:addLine(0.06, '    960x540')
    self.console:addLine(0.08, '    1440x810')
    self.console:addLine(0.10, '    1920x1080')
end
```

为了让眼下的事情简单些，我们关心的所有分辨率都是基础分辨率的整数倍，所以我们要做的只是加那 4 行。

完成之后，我们要做的就是加上选择逻辑。这个选择逻辑感觉像是个 hack，但它很好用：我们只是在当前选择项上放一个矩形，玩家按上或下时移动这个矩形。我们需要一个变量来跟踪现在选到第几项（1 到 4），然后基于这个变量在合适的 y 位置画这个矩形。所有这些如下：

```lua
function ResolutionModule:new(console, y)
    ...
    self.selection_index = sx
    self.selection_widths = {
        self.console.font:getWidth('480x270'), self.console.font:getWidth('960x540'),
        self.console.font:getWidth('1440x810'), self.console.font:getWidth('1920x1080')
    }
end
```

`selection_index` 变量跟踪我们当前的选择，初始值为 `sx`。`sx` 根据 `main.lua` 里调用 `resize` 函数时选择的大小是 1、2、3 或 4。`selection_widths` 保存每个选择项上矩形的宽度。由于矩形最终会盖住每个分辨率文本，我们需要基于组成该分辨率字符串的字符尺寸来算出它的大小。

```lua
function ResolutionModule:update(dt)
    ...
    if input:pressed('up') then
        self.selection_index = self.selection_index - 1
        if self.selection_index < 1 then self.selection_index = #self.selection_widths end
    end

    if input:pressed('down') then
        self.selection_index = self.selection_index + 1
        if self.selection_index > #self.selection_widths then self.selection_index = 1 end
    end
    ...
end
```

在 update 函数里我们会处理玩家按上或下时的逻辑。我们只需要增减 `selection_index`，并注意不让它低于 1 或高于 4。

```lua
function ResolutionModule:draw()
    ...
    local width = self.selection_widths[self.selection_index]
    local r, g, b = unpack(default_color)
    love.graphics.setColor(r, g, b, 96)
    local x_offset = self.console.font:getWidth('    ')
    love.graphics.rectangle('fill', 8 + x_offset - 2, self.y + self.selection_index*12, 
    width + 4, self.console.font:getHeight())
    love.graphics.setColor(r, g, b, 255)
end
```

在 draw 函数里我们只是把矩形画在合适的位置。同样，这看起来很糟、到处都是奇怪的数字，但我们需要把矩形放到合适的位置，没有什么"干净"的办法。

现在剩下要做的是确保这个对象只在激活时读取输入，而它只在刚被创建之后、玩家按下回车选择分辨率之前是激活的。玩家按下回车后它应该变为非激活状态，不再读取输入。一个简单的做法是这样：

```lua
function ResolutionModule:new(console, y)
    ...
    self.console.timer:after(0.02 + self.selection_index*0.02, function() 
        self.active = true 
    end)
end

function ResolutionModule:update(dt)
    if not self.active then return end
	...
  	if input:pressed('return') then
    	self.active = false
    	resize(self.selection_index)
    	self.console:addLine(0.02, '')
    	self.console:addInputLine(0.04)
   end
end

function ResolutionModule:draw()
    if not self.active then return end
    ...
end
```

`active` 变量会在模块创建几帧之后被设为 true。这是为了避免在行添加完成之前就画出矩形，因为行之间是带小延迟逐个添加的。如果这个 `active` 变量未激活，update 和 draw 函数都不会运行，这意味着我们既不会为这个对象读取输入，也不会绘制选择矩形。此外，每当我们按下回车，就把 `active` 设为 false，调用 `resize` 函数，然后通过添加一个新的输入行把控制权交还给 Console。这一切为我们带来了正确的行为，现在一切都应该按预期工作。

<br>

##### 练习

**227.（CONTENT）** 当 Console 房间里的行数超过屏幕能容纳的范围时，让摄像机随着行和模块的添加向下滚动。

**228.（CONTENT）** 实现 `AchievementsModule` 模块。它显示所有成就以及解锁它们所需的条件。成就将在下一篇文章里讲到，所以你可以稍后再回来做这个练习！

**229.（CONTENT）** 实现 `ClearModule` 模块。这个模块允许清除所有已保存的数据或清除技能树。数据的保存/加载也将在下一篇文章里讲到，所以你同样可以稍后再回来做这个练习。

**230.（CONTENT）** 实现 `ChooseShipModule` 模块。这个模块让玩家选择并解锁用来游玩游戏的飞船。它看起来是这样的：

**231.（CONTENT）** 实现 `HelpModule` 模块。它显示所有可用命令，并让玩家无需键入任何内容就能选择一个命令。游戏还要支持只用手柄的玩家，所以强迫玩家键入内容并不好。

**232.（CONTENT）** 实现 `VolumeModule` 模块。它让玩家改变音效和音乐的音量。

**233.（CONTENT）** 实现 `mute`、`skills`、`start`、`exit` 和 `device` 命令。`mute` 静音所有声音。`skills` 切换到 SkillTree 房间。`start` 生成一个 ChooseShipModule，然后在玩家选择飞船后开始游戏。`exit` 退出游戏。

<br>

#### 结束

控制台的内容到此为止。只凭这三个想法（行、输入行和模块）我们就能做很多事，并用它们给游戏增添很多风味。下一篇文章是最后一篇，在其中我们会讲一堆此前不适合放进任何文章的零散内容。

<br>

---

* ### [Steam 上的 BYTEPATH](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [教程文件](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-13/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-15/)
