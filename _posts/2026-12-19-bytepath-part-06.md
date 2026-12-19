---
title: 构建一款完整的游戏：BYTEPATH 教程：第 6 部分 - 玩家基础
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 7/16 部分：玩家基础）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 7/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

在这一节，我们专注于给 Player 类添加更多功能。首先我们关注玩家的攻击和 Projectile 对象。之后关注玩家会拥有的两个主要属性：Boost（加速）和 Cycle/Tick（周期）。最后我们开始着手加入游戏中的第一块内容，也就是不同的玩家飞船。从这一节开始，我们也只关注与玩法相关的内容，而前 5 篇大多是在为一切做铺垫。

<br>

#### 玩家攻击

在这个游戏里，玩家的攻击方式是：每隔 `n` 秒自动触发并执行一次攻击。最终会有 16 种攻击类型，但几乎全部都和朝玩家所面对的方向发射投射物有关。比如，这一发会发射追踪投射物：

<p align="center">
<img src="https://i.imgur.com/GN0HGzr.gif" alt="教程配图"/>
</p>

而这一发以更快的频率发射投射物，但角度有些随机：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41510287-44baaac6-7238-11e8-9d56-768d33833a2b.gif" alt="教程配图"/>
</p>

攻击和投射物会有各种各样的不同属性，也会受到不同事物的影响，但它们的核心始终是一样的。

要做到这一点，我们首先需要让玩家每 `n` 秒攻击一次。`n` 是一个会根据攻击而变化的数字，但默认值是 `0.24`。用前一节讲过的 timer 库，我们可以轻松做到：

```lua
function Player:new()
    ...
    self.timer:every(0.24, function()
        self:shoot()
    end)
end
```

这样我们就会每 0.24 秒调用一次叫 `shoot` 的函数，而在这个函数里我们会放入真正创建投射物对象的代码。

现在我们可以定义 shoot 函数里会发生什么。首先，每次开火我们都会有一个小特效，用来表示有一次射击发生了。我有一条经验法则：每当一个实体在游戏里被创建或删除时，都应该伴随出现一个特效，因为它能掩盖一个实体刚刚凭空出现在屏幕上或凭空消失的事实，总体上让事情感觉更好。

要创建这个新特效，首先我们需要创建一个新的游戏对象，叫 `ShootEffect`（现在你应该已经知道怎么做了）。这个特效只是一个小方块，在投射物将被创建的位置附近持续极短的一段时间。最简单的实现方式大概是这样：

```lua
function Player:shoot()
    self.area:addGameObject('ShootEffect', self.x + 1.2*self.w*math.cos(self.r), 
    self.y + 1.2*self.w*math.sin(self.r))
end
```

```lua
function ShootEffect:new(...)
    ...
    self.w = 8
    self.timer:tween(0.1, self, {w = 0}, 'in-out-cubic', function() self.dead = true end)
end

function ShootEffect:draw()
    love.graphics.setColor(default_color)
    love.graphics.rectangle('fill', self.x - self.w/2, self.y - self.w/2, self.w, self.w)
end
```

看起来像这样：

<p align="center">
<img src="https://i.imgur.com/4zAJeEc.gif" alt="教程配图"/>
</p>

特效的代码相当直观。它只是一个宽度为 8 的方块，持续 0.1 秒，在这段时间里宽度被 tween 到 0。现在这种做法的一个问题是，特效的位置是静态的，不会跟随玩家。这看起来是个小细节，因为特效的持续时间很短，但试着把它改成 0.5 秒或更长，你就明白我的意思了。

解决这个问题的一种方法是把 Player 对象作为引用传给 ShootEffect 对象，这样 ShootEffect 对象就能让自己的位置和 Player 对象保持同步：

```lua
function Player:shoot()
    local d = 1.2*self.w

    self.area:addGameObject('ShootEffect', self.x + d*math.cos(self.r), 
    self.y + d*math.sin(self.r), {player = self, d = d})
end
```

```lua
function ShootEffect:update(dt)
    ShootEffect.super.update(self, dt)
    if self.player then 
    	self.x = self.player.x + self.d*math.cos(self.player.r) 
    	self.y = self.player.y + self.d*math.sin(self.player.r) 
  	end
end

function ShootEffect:draw()
    pushRotate(self.x, self.y, self.player.r + math.pi/4)
    love.graphics.setColor(default_color)
    love.graphics.rectangle('fill', self.x - self.w/2, self.y - self.w/2, self.w, self.w)
    love.graphics.pop()
end
```

ShootEffect 对象的 `player` 属性是在玩家的 shoot 函数里通过 `opts` 表设为 `self` 的。这意味着在 ShootEffect 对象里可以通过 `self.player` 访问到指向 Player 对象的引用。通常这就是我们在对象之间互相传递引用的方式，因为对象往往是在另一个对象的函数内部被创建的，这意味着传 `self` 就能达到我们想要的效果。另外，我们把 `d` 属性设为特效应该出现在距 Player 对象中心多远的地方。这也是通过 `opts` 表完成的。

然后在 ShootEffect 的 update 函数里，我们把它的位置设为玩家的位置。重要的是，在访问引用之前一定要检查它是否真的被设置了（`if self.player then`），因为如果没有，就会发生错误。而且随着我们做得越来越多，经常会出现这样的情形：某些实体在别处还被引用着的时候就死掉了，然后我们试图访问它的某些值，但因为已经死了，那些值不再存在，于是抛出错误。在以这种方式让实体互相引用时，记住这一点很重要。

最后一个细节是，我让这个方块与玩家的角度同步，并且再把它旋转 45 度，让它看起来更酷。实现这个的函数是 `pushRotate`，看起来像这样：

```lua
function pushRotate(x, y, r)
    love.graphics.push()
    love.graphics.translate(x, y)
    love.graphics.rotate(r or 0)
    love.graphics.translate(-x, -y)
end
```

这是一个简单的函数，把一个变换压入变换栈。本质上它会围绕 `x, y` 点把所有东西旋转 `r`，直到我们调用 [`love.graphics.pop`](https://love2d.org/wiki/love.graphics.pop)。所以在这个例子里我们有一个方块，我们围绕它的中心按玩家的角度加 45 度（pi/4 弧度）来旋转它。为了完整性，这个函数的另一个同时包含缩放的版本看起来像这样：

```lua
function pushRotateScale(x, y, r, sx, sy)
    love.graphics.push()
    love.graphics.translate(x, y)
    love.graphics.rotate(r or 0)
    love.graphics.scale(sx or 1, sy or sx or 1)
    love.graphics.translate(-x, -y)
end
```

这些函数非常有用，会在整个游戏里反复使用，所以一定要自己摆弄一下、好好理解它们！

<br>

##### 玩家攻击练习

**80.** 现在，我们只是在玩家的构造函数里做了一次初始的 timer 调用，告诉 shoot 函数每 0.24 秒被调用一次。假设 Player 里存在一个 `self.attack_speed` 属性，它每 5 秒变化为 1 到 2 之间的一个随机值：

```lua
function Player:new(...)
    ...

    self.attack_speed = 1
    self.timer:every(5, function() self.attack_speed = random(1, 2) end)

    self.timer:every(0.24, function() self:shoot() end)
```

你会如何修改玩家对象，让它不是每 0.24 秒开火一次，而是每 `0.24/self.attack_speed` 秒开火一次？注意，简单地改那个调用 shoot 的 `every` 里的值是行不通的。

**81.** 上一篇文章我们讲了垃圾回收，以及被遗忘的引用可能很危险、会造成泄漏。在这篇文章里我解释了如何通过 Player 和 ShootEffect 对象的例子在对象之间互相引用。在这个例子里，ShootEffect 是一个短命的对象，内部含有一个指向 Player 的引用，我们需要关心解除对 Player 引用的事，好让它最终能被回收吗，还是说没有必要？更一般地说，什么时候我们需要关心像这样互相引用的对象的解除引用？

**82.** 用 `pushRotate` 把玩家围绕自己的中心旋转 180 度。它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/JCObfFU.gif" alt="教程配图"/>
</p>

**83.** 用 `pushRotate` 把那条指向玩家移动方向的线围绕它自己的中心旋转 90 度。它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/Vv2dbQT.gif" alt="教程配图"/>
</p>

**84.** 用 `pushRotate` 把那条指向玩家移动方向的线围绕玩家的中心旋转 90 度。它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/kOvPuKW.gif" alt="教程配图"/>
</p>

**85.** 用 `pushRotate` 把 ShootEffect 对象围绕玩家的中心旋转 90 度（在已经按玩家方向旋转的基础上）。它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/11lYtcP.gif" alt="教程配图"/>
</p>

<br>

#### 玩家投射物

现在射击特效做完了，我们可以继续做真正的投射物。投射物的移动机制和玩家非常相似：它是一个物理对象，有一个角度，然后我们根据那个角度设置它的速度。首先，从 shoot 函数里的调用开始：

```lua
function Player:shoot()
    ...
    self.area:addGameObject('Projectile', self.x + 1.5*d*math.cos(self.r), 
    self.y + 1.5*d*math.sin(self.r), {r = self.r})
end
```

这应该没有什么意外。我们用之前定义的 `d` 变量来设置 Projectile 的初始位置，然后把玩家的角度作为 `r` 属性传进去。注意，和 ShootEffect 对象不同，Projectile 除了被创建时玩家的角度之外不需要更多东西，所以我们不需要把玩家作为引用传进去。

现在是 Projectile 的构造函数。Projectile 对象也会有一个圆形 collider（像 Player 一样）、一个速度，以及它移动所沿的方向：

```lua
function Projectile:new(area, x, y, opts)
    Projectile.super.new(self, area, x, y, opts)

    self.s = opts.s or 2.5
    self.v = opts.v or 200

    self.collider = self.area.world:newCircleCollider(self.x, self.y, self.s)
    self.collider:setObject(self)
    self.collider:setLinearVelocity(self.v*math.cos(self.r), self.v*math.sin(self.r))
end
```

`s` 属性表示 collider 的半径，它不叫 `r` 是因为那个已经被用作移动角度了。通常我会用变量 `w`、`h`、`r` 或 `s` 来表示对象的尺寸。前两个用于对象是矩形的时候，另外两个用于圆形的时候。在 `r` 变量已经被用于表示方向的情况下（比如这里），就用 `s` 表示半径。这些属性大多也是出于视觉目的，因为大多数时候这些对象已经有 collider 在处理所有与碰撞相关的工作了。

我们在这里做的另一件事，我想我在另一篇文章里已经解释过，就是 `opts.attribute or default_value` 这种构造。由于 Lua 里 `or` 的工作方式，我们可以用这个构造作为下面这段代码的快捷写法：

```lua
if opts.attribute then
    self.attribute = opts.attribute
else 
    self.attribute = default_value 
end
```

我们检查某个属性是否存在，然后把某个变量设为那个属性，如果不存在就设为默认值。对于 `self.s`，如果 `opts.s` 定义了就会被设为它，否则设为 `2.5`。`self.v` 同理。最后，我们用 [`setLinearVelocity`](https://love2d.org/wiki/Body:setLinearVelocity) 设置投射物的速度，使用投射物的初速度和从 Player 传进来的角度。这和玩家移动用的是同一个思路，你应该已经理解了。

如果我们像这样更新和绘制投射物：

```lua
function Projectile:update(dt)
    Projectile.super.update(self, dt)
    self.collider:setLinearVelocity(self.v*math.cos(self.r), self.v*math.sin(self.r))
end

function Projectile:draw()
    love.graphics.setColor(default_color)
    love.graphics.circle('line', self.x, self.y, self.s)
end
```

看起来应该像这样：

<p align="center">
<img src="https://i.imgur.com/DRkhap3.gif" alt="教程配图"/>
</p>

<br>

##### 玩家投射物练习

**86.** 在玩家的 shoot 函数里，把创建的投射物的尺寸/半径改成 5、速度改成 150。

**87.** 修改 shoot 函数，让它生成 3 个投射物而不是 1 个，其中两个投射物生成时的角度分别指向玩家角度的正负 30 度。它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/VDFNeZX.gif" alt="教程配图"/>
</p>

**88.** 修改 shoot 函数，让它生成 3 个投射物而不是 1 个，并且两侧投射物的生成位置相对中间那个各偏移 8 像素。它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/rg7h1wX.gif" alt="教程配图"/>
</p>

**89.** 把投射物的初速度改成 100，并让它在创建后 0.5 秒内加速到 400。

<br>

#### 玩家与投射物的死亡

现在 Player 已经能基本地四处移动和攻击了，我们可以开始考虑一些额外的游戏规则。其中一条规则是：如果 Player 撞到游戏区域的边缘，他就会死。投射物也应该如此，因为现在它们被生成出来却从不真正死亡，到了某个时候就会有太多还活着，游戏会明显变慢。

先从 Projectile 对象开始：

```lua
function Projectile:update(dt)
    ...

    if self.x < 0 then self:die() end
    if self.y < 0 then self:die() end
    if self.x > gw then self:die() end
    if self.y > gh then self:die() end
end
```

我们知道游戏区域的中心在 `gw/2, gh/2`，也就是说左上角在 `0, 0`，右下角在 `gw, gh`。所以我们要做的就是在投射物的 update 函数里加几个条件，检查它的位置是否越过了这些边界中的任何一条，如果是就调用 `die` 函数。

同样的逻辑也适用于 Player 对象：

```lua
function Player:update(dt)
    ...

    if self.x < 0 then self:die() end
    if self.y < 0 then self:die() end
    if self.x > gw then self:die() end
    if self.y > gh then self:die() end
end
```

现在来看 `die` 函数。这个函数非常简单，本质上它做的就是把这个实体的 `dead` 属性设为 true，然后生成一些视觉效果。对于投射物，生成的特效叫 `ProjectileDeathEffect`，它和 ShootEffect 一样，是一个持续很短时间然后消失的方块，不过有几处不同。主要区别在于 ProjectileDeathEffect 会先闪烁一会儿，然后变成正常颜色，再消失。这给出了一种微妙但漂亮的爆开效果，我觉得很好看。所以构造函数可以像这样：

```lua
function ProjectileDeathEffect:new(area, x, y, opts)
    ProjectileDeathEffect.super.new(self, area, x, y, opts)

    self.first = true
    self.timer:after(0.1, function()
        self.first = false
        self.second = true
        self.timer:after(0.15, function()
            self.second = false
            self.dead = true
        end)
    end)
end
```

我们定义了两个属性 `first` 和 `second`，它们表示特效处于哪个阶段。在第一阶段，颜色是白色；第二阶段，颜色是它本来的颜色。第二阶段结束后特效就会死亡，也就是把 `dead` 设为 true。这一切发生在 0.25 秒内（0.1 + 0.15），所以这是一个非常短促、快速的效果。至于特效应该怎么画，和 ShootEffect 的画法非常相似：

```lua
function ProjectileDeathEffect:draw()
    if self.first then love.graphics.setColor(default_color)
    elseif self.second then love.graphics.setColor(self.color) end
    love.graphics.rectangle('fill', self.x - self.w/2, self.y - self.w/2, self.w, self.w)
end
```

这里我们只是按阶段设置颜色，如我所说，然后画一个该颜色的矩形。要创建这个特效，我们在 Projectile 对象的 `die` 函数里来做：

```lua
function Projectile:die()
    self.dead = true
    self.area:addGameObject('ProjectileDeathEffect', self.x, self.y, 
    {color = hp_color, w = 3*self.s})
end
```

有一件事我以前忘了提，就是这个游戏会有数量有限的一组颜色。我不是美术，也不想花太多时间思考颜色，所以我只是挑了几个搭配起来好看的颜色，然后到处都用它们。这些颜色定义在 `globals.lua` 里，看起来像这样：

```lua
default_color = {222, 222, 222}
background_color = {16, 16, 16}
ammo_color = {123, 200, 164}
boost_color = {76, 195, 217}
hp_color = {241, 103, 69}
skill_point_color = {255, 198, 93}
```

对于投射物死亡特效，我用 `hp_color`（红色）来展示效果，不过将来正确的做法是用投射物对象自己的颜色。不同的攻击类型会有不同的颜色，因此死亡特效也会根据攻击的不同而有不同的颜色。总之，特效看起来像这样：

<p align="center">
<img src="https://i.imgur.com/hcDnboB.gif" alt="教程配图"/>
</p>

---

现在来看 Player 的死亡特效。我们第一件能做的事就是照搬 Projectile 的 `die` 函数，在 Player 到达屏幕边缘时把 `dead` 设为 true。做完之后，我们可以为它做一些视觉效果。Player 死亡的主要视觉效果是一堆叫 `ExplodeParticle` 的粒子出现，有点像爆炸，但不完全是。一般来说，这些粒子是一些线段，从初始位置朝一个随机的角度移动，并慢慢缩短。一种让它工作的方法大概是这样：

```lua
function ExplodeParticle:new(area, x, y, opts)
    ExplodeParticle.super.new(self, area, x, y, opts)

    self.color = opts.color or default_color
    self.r = random(0, 2*math.pi)
    self.s = opts.s or random(2, 3)
    self.v = opts.v or random(75, 150)
    self.line_width = 2
    self.timer:tween(opts.d or random(0.3, 0.5), self, {s = 0, v = 0, line_width = 0}, 
    'linear', function() self.dead = true end)
end
```

这里我们定义了几个属性，其中大多数都不言自明。另外我们做的是，在 0.3 到 0.5 秒之间的一段时间内，把粒子的尺寸、速度和线宽 tween 到 0，tween 完成后粒子就死亡。粒子的移动代码和 Projectile 以及 Player 类似，所以我跳过它。它只是按自己的速度沿着自己的角度走。

最后粒子被画成一条线：

```lua
function ExplodeParticle:draw()
    pushRotate(self.x, self.y, self.r)
    love.graphics.setLineWidth(self.line_width)
    love.graphics.setColor(self.color)
    love.graphics.line(self.x - self.s, self.y, self.x + self.s, self.y)
    love.graphics.setColor(255, 255, 255)
    love.graphics.setLineWidth(1)
    love.graphics.pop()
end
```

作为一条通用规则，每当你要画某个将被旋转的东西时（这里按粒子的方向角度旋转），要像它处于角度 0（指向右）那样去画它。所以在这个例子里，我们必须从左到右画这条线，中心就是旋转的位置。所以 `s` 实际上是线尺寸的一半，而不是全部。我们还用 [`love.graphics.setLineWidth`](https://love2d.org/wiki/love.graphics.setLineWidth) 让这条线一开始比较粗，然后随着时间推移变细。

这些粒子的创建方式相当简单。只要在 `die` 函数里创建随机数量的粒子：

```lua
function Player:die()
    self.dead = true 
    for i = 1, love.math.random(8, 12) do 
    	self.area:addGameObject('ExplodeParticle', self.x, self.y) 
  	end
end
```

最后一件你可以做的事是绑定一个按键来触发 Player 的 `die` 函数，因为在屏幕边缘看不到完整的效果：

```lua
function Player:new(...)
    ...

    input:bind('f4', function() self:die() end)
end
```

所有这些看起来像这样：

<p align="center">
<img src="https://i.imgur.com/oK8Gv7t.gif" alt="教程配图"/>
</p>

不过这看起来不太有戏剧性。真正让某件事显得有戏剧性的一种办法，是把时间稍微放慢。这是很多人没有注意到的东西，但如果你留心，很多游戏在你被击中或死亡时都会稍微放慢时间。一个很好的例子是 Downwell，[这个视频](https://www.youtube.com/watch?v=kY83H8BdxhI#t=2m04s)展示了它的玩法，我标出了发生击中的时间点，你可以留意自己看看。

我们自己实现这个相当容易。首先我们可以在 `love.load` 里定义一个叫 `slow_amount` 的全局变量，初始值设为 1。这个变量会用来乘我们传给所有 update 函数的 delta。所以每当我们想把时间放慢 50%，比如把 `slow_amount` 设为 0.5。做这个乘法可以像这样：

```lua
function love.update(dt)
    timer:update(dt*slow_amount)
    camera:update(dt*slow_amount)
    if current_room then current_room:update(dt*slow_amount) end
end
```

然后我们需要定义一个函数来触发这项工作。一般来说，我们希望时间变慢在小段时间后恢复正常。所以这个函数除了变慢的程度之外，还应该带一个持续时间，这是合理的：

```lua
function slow(amount, duration)
    slow_amount = amount
    timer:tween('slow', duration, _G, {slow_amount = 1}, 'in-out-cubic')
end
```

所以调用 `slow(0.5, 1)` 意味着游戏一开始会减速到 50% 的速度，然后在 1 秒内回到全速。这里要注意的一件重要事情是，`'slow'` 这个字符串被用在了 tween 函数里。如前一篇文章所解释的，这意味着当调用 slow 函数时，如果另一个 slow 调用的 tween 还在运行，那个 tween 会被取消，新的 tween 从那里继续，防止两个 tween 同时操作同一个变量。

如果我们在玩家死亡时调用 `slow(0.15, 1)`，看起来像这样：

<p align="center">
<img src="https://i.imgur.com/zU4KB3s.gif" alt="教程配图"/>
</p>

另一件我们可以做的事是给它加上屏幕震动。摄像机模块已经有一个 `:shake` 函数，所以我们可以加上这个：

```lua
function Player:die()
    ...
    camera:shake(6, 60, 0.4)
    ...
end
```

最后，另一件我们可以做的事是让屏幕闪几帧。这是很多游戏做的另一件事，你其实不会注意到，但它能非常有效地增强效果。这是一个相当简单的效果：每当我们调用 `flash(n)`，屏幕就会用背景色闪烁 n 帧。一种做法是在 `love.load` 里定义一个初始为 nil 的全局变量 `flash_frames`。当 `flash_frames` 是 nil 时表示特效未激活，不是 nil 时表示激活。flash 函数看起来像这样：

```lua
function flash(frames)
    flash_frames = frames
end
```

然后我们可以在 `love.draw` 函数里设置它：

```lua
function love.draw()
    if current_room then current_room:draw() end

    if flash_frames then 
        flash_frames = flash_frames - 1
        if flash_frames == -1 then flash_frames = nil end
    end
    if flash_frames then
        love.graphics.setColor(background_color)
        love.graphics.rectangle('fill', 0, 0, sx*gw, sy*gh)
        love.graphics.setColor(255, 255, 255)
    end
end
```

首先我们每帧把 `flash_frames` 减 1，如果它到达 `-1` 就把它设为 nil，因为特效结束了。然后只要特效还没结束，我们就简单地画一个覆盖整个屏幕的大矩形，颜色是 `background_color`。像这样把它加到 `die` 函数里：

```lua
function Player:die()
    self.dead = true 
    flash(4)
    camera:shake(6, 60, 0.4)
    slow(0.15, 1)

    for i = 1, love.math.random(8, 12) do 
    	self.area:addGameObject('ExplodeParticle', self.x, self.y) 
  	end
end
```

得到这样的结果：

<p align="center">
<img src="https://i.imgur.com/GZo96KF.gif" alt="教程配图"/>
</p>

非常微妙、几乎难以察觉，但正是这种小细节让事情更有冲击力、观感更好。

<br>

##### 玩家/投射物死亡练习

**90.** 不用 `first` 和 `second` 属性，只用一个新属性 `current_color`，实现 ProjectileDeathEffect 对象颜色变化的另一种方法是什么？

**91.** 修改 `flash` 函数，让它接收以秒为单位的持续时间而不是帧数。哪种更好，还是只是偏好问题？timer 模块的持续时间能否用帧而不是秒？

<br>

#### 玩家 Tick

现在我们来看 Player 另一个关键部分，也就是它的周期机制。游戏的运作方式是：在被动技能树里会有一堆你可以购买的技能，它们有机会在每一个周期被触发。而周期只是一个每 n 秒触发一次的计数器。我们需要把它以基础的方式搭起来。为此我们只要让 `tick` 函数每 5 秒被调用一次：

```lua
function Player:new(...)
    ...

    self.timer:every(5, function() self:tick() end)
end
```

在 tick 函数里，目前我们唯一要做的事就是在每次 tick 发生时加一个叫 `TickEffect` 的小视觉效果。这个特效类似于 Downwell 里的刷新特效（见本文前面提到的 Downwell 视频），它是一个覆盖在 Player 上方的大矩形，会稍微向上升。看起来像这样：

<p align="center">
<img src="https://i.imgur.com/di3aNSl.gif" alt="教程配图"/>
</p>

首先要注意到的是，它是一个覆盖玩家的大矩形，并随着时间变小。但还有一点，和 ShootEffect 一样，它跟随玩家。这意味着我们知道需要把 Player 对象作为引用传给 TickEffect 对象：

```lua
function Player:tick()
    self.area:addGameObject('TickEffect', self.x, self.y, {parent = self})
end
```

```lua
function TickEffect:update(dt)
    ...

    if self.parent then self.x, self.y = self.parent.x, self.parent.y end
end
```

我们还能看到，它是一个随着时间变小的矩形，但只在高度上变小。一个简单的做法是这样：

```lua
function TickEffect:new(area, x, y, opts)
    TickEffect.super.new(self, area, x, y, opts)

    self.w, self.h = 48, 32
    self.timer:tween(0.13, self, {h = 0}, 'in-out-cubic', function() self.dead = true end)
end
```

不过如果你试一下，会看到矩形并没有像应该的那样向上升，而只是在玩家中间变小。解决这个问题的一种办法是引入一个 `y_offset` 属性，它随着时间变大，并从 TickEffect 对象的 y 位置里减去：

```lua
function TickEffect:new(...)
    ...

    self.y_offset = 0
    self.timer:tween(0.13, self, {h = 0, y_offset = 32}, 'in-out-cubic', 
    function() self.dead = true end)
end

function TickEffect:update(dt)
    ...

    if self.parent then self.x, self.y = self.parent.x, self.parent.y - self.y_offset end
end
```

这样我们就能得到想要的效果。目前这就是 tick 函数要做的事。等我们后面加入属性和被动技能，它上面会挂更多的东西。

<br>

#### 玩家 Boost

另一块重要的玩法是 boost。当用户按上时，玩家应该开始移动得更快；当用户按下时，玩家应该开始移动得更慢。这个 boost 机制是玩法的核心部分，和 tick 一样，我们现在专注于它的基础，之后再往上加东西。

首先，让按键起作用。玩家拥有的属性之一是 `max_v`，它设置了玩家可以移动的最大速度。当按下上/下时我们想做的是改变这个值，让它变高/变低。这样做的问题在于，按键松开之后我们需要回到正常值。所以我们需要另一个变量保存基础值，一个变量保存当前值。

每当游戏中某个属性（比如速度）需要被各种修正值改变时，这种“需要一个基础值和一个当前值”的模式非常常见。后面随着我们往游戏里加入更多属性和被动技能，会更详细地讲到它。不过现在我们加一个叫 `base_max_v` 的属性，它保存最大速度的初始/基础值，而普通的 `max_v` 属性保存当前的最大速度，受各种修正值（比如 boost）影响。

```lua
function Player:new(...)
    ...

    self.base_max_v = 100
    self.max_v = self.base_max_v
end

function Player:update(dt)
    ...

    self.max_v = self.base_max_v
    if input:down('up') then self.max_v = 1.5*self.base_max_v end
    if input:down('down') then self.max_v = 0.5*self.base_max_v end
end
```

这样，每一帧我们都把 `max_v` 设为 `base_max_v`，然后检查上或下是否被按下，并相应地改变 `max_v`。重要的是要注意，这意味着使用 `max_v` 的那个 `setLinearVelocity` 调用必须发生在**这之后**，否则一切都会彻底崩溃！

现在基本的 boost 功能能用了，我们可以加一些视觉效果。做法是给玩家对象加上拖尾（trails）。它们看起来会像这样：

<p align="center">
<img src="https://i.imgur.com/t0RX84q.gif" alt="教程配图"/>
</p>

拖尾的创建一般遵循一种模式。我的做法是大约每一帧创建一个新对象，然后在某段时间内把这个对象 tween 变小。随着一帧帧过去、你一个对象接一个对象地创建，它们都会被画在彼此附近，早创建的开始变小，而刚创建的仍然较大；又因为都是从玩家底部创建、而玩家在移动，我们就得到了想要的拖尾效果。

要做到这个，我们可以创建一个叫 `TrailParticle` 的新对象，它本质上只是一个有某个半径的圆，并在某段时间内被 tween 变小：

```lua
function TrailParticle:new(area, x, y, opts)
    TrailParticle.super.new(self, area, x, y, opts)

    self.r = opts.r or random(4, 6)
    self.timer:tween(opts.d or random(0.3, 0.5), self, {r = 0}, 'linear', 
    function() self.dead = true end)
end
```

不同的 tween 模式，比如用 `'in-out-cubic'` 而不是 `'linear'`，会让拖尾有不同的形状。我用的是 linear，因为我个人觉得它最好看，但你的偏好可能不同。它的 draw 函数只是用相应的颜色和半径（`r` 属性）画一个圆。

在 Player 对象这边，我们可以像这样创建新的 TrailParticle：

```lua
function Player:new(...)
    ...

    self.trail_color = skill_point_color 
    self.timer:every(0.01, function()
        self.area:addGameObject('TrailParticle', 
        self.x - self.w*math.cos(self.r), self.y - self.h*math.sin(self.r), 
        {parent = self, r = random(2, 4), d = random(0.15, 0.25), color = self.trail_color}) 
    end)
```

所以每 0.01 秒（基本上就是每一帧），我们就在玩家身后生成一个新的 TrailParticle 对象，半径在 2 到 4 之间随机，持续时间在 0.15 到 0.25 秒之间随机，颜色是 `skill_point_color`，也就是黄色。

我们还可以多做一件事，就是在按下上或下时把粒子的颜色改成蓝色。为此我们必须给 boost 代码加一些逻辑，也就是说，我们需要能判断 boost 是否正在发生，所以我们会加一个 `boosting` 属性。通过这个属性我们就能知道 boost 何时发生，然后相应地改变 `trail_color` 里引用的颜色：

```lua
function Player:update(dt)
    ...

    self.max_v = self.base_max_v
    self.boosting = false
    if input:down('up') then 
        self.boosting = true
        self.max_v = 1.5*self.base_max_v 
    end
    if input:down('down') then 
        self.boosting = true
        self.max_v = 0.5*self.base_max_v 
    end
    self.trail_color = skill_point_color 
    if self.boosting then self.trail_color = boost_color end
end
```

这样我们就得到了想要的效果：当玩家被 boost 时把 `trail_color` 改成 `boost_color`（蓝色）。

<br>

#### 玩家飞船外观

现在讲本文要讲的最后一件事：飞船！游戏里会有多种不同的飞船类型供玩家使用，每一种都有不同的属性、被动技能和外观。现在我们只关注外观部分，加一架飞船，作为练习你需要再加 7 架。

有件事我现在就该说明，它对整个教程都成立，就是关于内容的事情。每当游戏里有内容要加时，比如各种飞船、各种被动技能、菜单中的各种选项、可视化地搭建技能树等等，大部分工作都得你自己做。在教程里我会讲一次怎么做，但一旦讲过、之后只是手动机械地不断添加同样的东西时，就会留作练习。

这一方面是因为把所有细节讲得面面俱到会花非常长的时间，让教程变得无比庞大；另一方面是因为你需要弄清楚自己到底喜不喜欢往游戏里添加内容这种手工活。游戏开发的很大一部分就是添加内容，而不是做什么“新”东西，而根据你性格的不同，你可能会不喜欢有一堆无聊的、可能没那么有趣的工作要做。在这些情况下，你需要早点认清这一点，因为比如那样的话，你最好转而去做那些不需要大量手工活的游戏。不过这个游戏完全不是那种游戏。技能树会有大约 800 个节点，所有这些都得手动设置（如果你想要一棵那么大的树，你就得自己去做了），所以这是了解你是否喜欢这类工作的一个好办法。

不管怎样，我们开始做一架飞船。它看起来像这样：

<p align="center">
<img src="https://i.imgur.com/g1bSnJz.gif" alt="教程配图"/>
</p>

如你所见，它有 3 个部分：一个主体和两个机翼。我们要把它画成一组简单多边形的集合，所以得定义 3 个不同的多边形。我们定义多边形的位置时，要假设它是朝右的（角度 0，如前所述）。大概像这样：

```lua
function Player:new(...)
    ...

    self.ship = 'Fighter'
    self.polygons = {}

    if self.ship == 'Fighter' then
        self.polygons[1] = {
            ...
        }

        self.polygons[2] = {
            ...
        }

        self.polygons[3] = {
            ...
        }
    end
end
```

所以在每个多边形表里，我们会定义这个多边形的顶点。要画这些多边形，我们得做一些工作。首先，需要围绕玩家的中心旋转这些多边形：

```lua
function Player:draw()
    pushRotate(self.x, self.y, self.r)
    love.graphics.setColor(default_color)
    -- draw polygons here
    love.graphics.pop()
end
```

在这之后，我们需要遍历每个多边形：

```lua
function Player:draw()
    pushRotate(self.x, self.y, self.r)
    love.graphics.setColor(default_color)
    for _, polygon in ipairs(self.polygons) do
        -- draw each polygon here
    end
    love.graphics.pop()
end
```

然后画每个多边形：

```lua
function Player:draw()
    pushRotate(self.x, self.y, self.r)
    love.graphics.setColor(default_color)
    for _, polygon in ipairs(self.polygons) do
        local points = fn.map(polygon, function(k, v) 
        	if k % 2 == 1 then 
          		return self.x + v + random(-1, 1) 
        	else 
          		return self.y + v + random(-1, 1) 
        	end 
      	end)
        love.graphics.polygon('line', points)
    end
    love.graphics.pop()
end
```

我们首先要做的是让所有的点都正确排好序。每个多边形都是按局部坐标定义的，也就是说，假定中心是 `0, 0`。这意味着现在每个多边形都不知道自己在游戏世界里的什么位置。

[`fn.map`](https://github.com/Yonaba/Moses/blob/master/doc/tutorial.md#map-t-f-) 函数会遍历一张表里的每个元素，并对它应用一个函数。在这里，这个函数检查元素的索引是奇数还是偶数，如果是奇数就表示它是 x 分量，偶数就表示它是 y 分量。所以在每种情况下，我们只需把玩家的 x 或 y 位置加到顶点上，再加上一个 -1 到 1 之间的随机数，让飞船看起来有点摇晃、更酷一点。最后调用 [`love.graphics.polygon`](https://love2d.org/wiki/love.graphics.polygon) 把所有点画出来。

下面是每个多边形定义的具体样子：

```lua
self.polygons[1] = {
    self.w, 0, -- 1
    self.w/2, -self.w/2, -- 2
    -self.w/2, -self.w/2, -- 3
    -self.w, 0, -- 4
    -self.w/2, self.w/2, -- 5
    self.w/2, self.w/2, -- 6
}

self.polygons[2] = {
    self.w/2, -self.w/2, -- 7
    0, -self.w, -- 8
    -self.w - self.w/2, -self.w, -- 9
    -3*self.w/4, -self.w/4, -- 10
    -self.w/2, -self.w/2, -- 11
}

self.polygons[3] = {
    self.w/2, self.w/2, -- 12
    -self.w/2, self.w/2, -- 13
    -3*self.w/4, self.w/4, -- 14
    -self.w - self.w/2, self.w, -- 15
    0, self.w, -- 16
}
```

第一个是主体，第二个是上机翼，第三个是下机翼。所有顶点都是按逆时针方式定义的，而一对点里的第一个始终是 x 分量，第二个是 y 分量。下面我展示一张图，把每个顶点对应到上面每对点旁边标注的数字：

<p align="center">
<img src="https://i.imgur.com/4ge08Bo.png" alt="教程配图"/>
</p>

如你所见，第一个点在最右边，并且和中心垂直对齐，所以是 `self.w, 0`。下一个稍微靠左、在第一个上方，所以是 `self.w/2, -self.w/2`，以此类推。

最后，加完这些之后我们还能做一件事，就是让拖尾匹配这架飞船。对于这一架，如我之前链接的 gif 里所见，它尾部有两条拖尾，而不是一条：

```lua
function Player:new(...)
    ...

    self.timer:every(0.01, function()
        if self.ship == 'Fighter' then
            self.area:addGameObject('TrailParticle', 
            self.x - 0.9*self.w*math.cos(self.r) + 0.2*self.w*math.cos(self.r - math.pi/2), 
            self.y - 0.9*self.w*math.sin(self.r) + 0.2*self.w*math.sin(self.r - math.pi/2), 
            {parent = self, r = random(2, 4), d = random(0.15, 0.25), color = self.trail_color}) 
            self.area:addGameObject('TrailParticle', 
            self.x - 0.9*self.w*math.cos(self.r) + 0.2*self.w*math.cos(self.r + math.pi/2), 
            self.y - 0.9*self.w*math.sin(self.r) + 0.2*self.w*math.sin(self.r + math.pi/2), 
            {parent = self, r = random(2, 4), d = random(0.15, 0.25), color = self.trail_color}) 
        end
    end)
end
```

这里我们用了“根据角度从一个点走到另一个点”的技巧来到达目标位置。我们想要的目标点在玩家身后（`0.9*self.w` 的后方），但每个都沿与玩家方向垂直的轴偏移一小段（`0.2*self.w`）。

所有这些看起来像这样：

<p align="center">
<img src="https://i.imgur.com/g1bSnJz.gif" alt="教程配图"/>
</p>

<br>

#### 飞船外观练习

补充一句，**(CONTENT)** 标签用来标记那些属于游戏内容本身的练习。带有这种标记的练习没有答案，你需要 100% 自己完成！从现在开始，越来越多的练习都会是这样，因为我们开始进入游戏本身，而它很大一部分只是手动添加内容。

**92. (CONTENT)** 再加 7 种飞船类型。要添加一种新的飞船类型，只需在多边形定义和拖尾定义里都再加一个条件分支 `elseif self.ship == 'ShipName' then`。这是我做的飞船的样子（不过当然，请尽管发挥 100% 的创造力，做你自己的设计）：

<p align="center">
<img src="https://i.imgur.com/3OAgizh.gif" alt="教程配图"/>
</p>

<br>

---

* ### [BYTEPATH on Steam](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [Tutorial files](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-05/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-07/)
