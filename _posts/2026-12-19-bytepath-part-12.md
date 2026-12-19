---
title: 构建一款完整的游戏：BYTEPATH 教程：第 12 部分 - 更多被动技能
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 13/16 部分：更多被动技能）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 13/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

##### Blast

我们要开始把剩下的攻击都实现了。第一个是 Blast 攻击，它看起来像这样：

<p align="center">
<img src="https://i.imgur.com/Yx191mU.gif" alt="教程配图">
</p>

多枚投射物像霰弹枪一样射出，它们的速度各不相同，然后很快消失。所有颜色都取自 `negative_colors` 表，且每枚投射物的伤害都比普通投射物低。下面是攻击表的样子：

```lua
attacks['Blast'] = {cooldown = 0.64, ammo = 6, abbreviation = 'W', color = default_color}
```

而投射物的创建过程像这样：

```lua
function Player:shoot()
    ...
  	
    elseif self.attack == 'Blast' then
        self.ammo = self.ammo - attacks[self.attack].ammo
        for i = 1, 12 do
            local random_angle = random(-math.pi/6, math.pi/6)
            self.area:addGameObject('Projectile', 
      	        self.x + 1.5*d*math.cos(self.r + random_angle), 
      	        self.y + 1.5*d*math.sin(self.r + random_angle), 
            table.merge({r = self.r + random_angle, attack = self.attack, 
          	v = random(500, 600)}, mods))
        end
        camera:shake(4, 60, 0.4)
    end

    ...
end
```

这里我们创建了 12 枚投射物，每枚相对玩家朝向的角度在 -math.pi/8 到 +math.pi/8 之间随机。我们还把速度在 500 到 600 之间随机化（正常值是 200），意味着这些投射物大约比正常快 3 倍。

不过只做这些还得不到我们想要的行为，因为我们还希望投射物相当快地消失。做法是像这样：

```lua
function Projectile:new(...)
    ...
  	
    if self.attack == 'Blast' then
        self.damage = 75
        self.color = table.random(negative_colors)
        self.timer:tween(random(0.4, 0.6), self, {v = 0}, 'linear', function() self:die() end)
    end
  	
    ...
end
```

这里发生了三件事。第一件是我们把伤害设为 75。第二件是让投射物的颜色从 `negative_colors` 表里随机取。第三件是在 0.4 到 0.6 秒之间的随机时长内，把速度 tween 到 0，这会让投射物在耗尽动量时消失。

而所有这些给我们带来了想要的行为，表面上看似乎完成了。然而，还有一件事要做，那就是确保我们添加的东西与上一篇文章里实现的所有被动技能配合良好。比如，上一篇文章里我们做的最后一件事是添加护盾投射物效果。Blast 攻击的问题在于它和护盾投射物效果根本合不来，因为 Blast 投射物会在 0.4-0.6 秒内消失，这使它成为非常糟糕的护盾投射物。

解决这个问题的办法之一是把有问题的那个被动（本例中是护盾）单独挑出来，为每种情况应用不同的逻辑。在投射物的 `shield` 为 true 的情况下，无论怎样这个投射物都会持续 6 秒。在所有其他情况下，由相应攻击设置的持续时间生效。看起来是这样：

```lua
function Projectile:new(...)
    ...
  	
    if self.attack == 'Blast' then
        self.damage = 75
        self.color = table.random(negative_colors)
    	if not self.shield then
            self.timer:tween(random(0.4, 0.6), self, {v = 0}, 'linear', function() 
                self:die() 
            end)
      	end
    end
  
    if self.shield then
        ...
        self.timer:after(6, function() self:die() end)
    end
  	
    ...
end
```

这看起来像是个权宜之计，而且你很容易想象，随着越来越多被动技能被加入、我们需要加越来越多条件来 delineate 在这样或那样的情况下该发生什么，它会变得越来越复杂。但根据我的经验，这样做是目前为止最简单、最不容易出错的方式。另一种选择是试图用某种通用方案解决这个问题，而那些方案通常会有意想不到的后果。也许针对这个问题有个我想不到的更好的通用解法，但既然我还没想到，那退而求其次的就是做最简单的事，也就是用一堆条件句说明什么该发生、什么不该发生。无论如何，现在我们每添加一个会改变投射物持续时间的攻击，都必须以 `if not self.shield` 作为前缀。

<br>

**172. (CONTENT)** 实现 `projectile_duration_multiplier` 被动。记得把它用在 Projectile 类里所有基于持续时间的行为上。

<br>

##### Spin

我们要实现的下一个攻击是 Spin。它看起来像这样：

<p align="center">
<img src="https://i.imgur.com/vJw8308.gif" alt="教程配图">
</p>

这些投射物只是让它们的角度持续改变一个固定量，而不是直线飞行。我们可以这样实现：加一个 `rv` 变量，表示角度的变化率，然后每帧把这个量加到 `r` 上：

```lua
function Projectile:new(...)
    ...
  	
    self.rv = table.random({random(-2*math.pi, -math.pi), random(math.pi, 2*math.pi)})
end

function Projectile:update(dt)
    ...
  	
    if self.attack == 'Spin' then
    	self.r = self.r + self.rv*dt
    end
  	
    ...
end
```

我们在 -2\*math.pi 到 -math.pi 之间、或 math.pi 到 2\*math.pi 之间选择的原因，是我们不想要任何绝对值低于 math.pi 或高于 2\*math.pi 的值。绝对值低意味着投射物画的圆更大，而绝对值高意味着圆更小。我们希望圆的大小在两个方向上都有一个不错的限制，所以这样说得通。同样清楚的是，负值或正值的区别在于圆旋转的方向。

我们还可以给 Spin 投射物加一个持续时间，因为我们不想让它们永远留着：

```lua
function Projectile:new(...)
    ...
  	
    if self.attack == 'Spin' then
        self.timer:after(random(2.4, 3.2), function() self:die() end)
    end
end
```

这是 `shoot` 函数的样子：

```lua
function Player:shoot()
    ...
  
    elseif self.attack == 'Spin' then
        self.ammo = self.ammo - attacks[self.attack].ammo
        self.area:addGameObject('Projectile', 
    	self.x + 1.5*d*math.cos(self.r), self.y + 1.5*d*math.sin(self.r), 
    	table.merge({r = self.r, attack = self.attack}, mods))
    end  	
end
```

这是攻击表的样子：

```lua
attacks['Spin'] = {cooldown = 0.32, ammo = 2, abbreviation = 'Sp', color = hp_color}
```

所有这些应该能得到我们想要的行为。不过，还有一件事要做，那就是投射物上的拖尾。和 Homing 投射物不同——它用的是我们给玩家飞船用的那种拖尾——这个拖尾遵循投射物的形状和颜色，但会慢慢变得透明直到完全消失。我们可以用和其他拖尾对象一样的方式实现它，只是要考虑到那些差异：

```lua
ProjectileTrail = GameObject:extend()

function ProjectileTrail:new(area, x, y, opts)
    ProjectileTrail.super.new(self, area, x, y, opts)

    self.alpha = 128
    self.timer:tween(random(0.1, 0.3), self, {alpha = 0}, 'in-out-cubic', function() 
    	self.dead = true 
    end)
end

function ProjectileTrail:update(dt)
    ProjectileTrail.super.update(self, dt)
end

function ProjectileTrail:draw()
    pushRotate(self.x, self.y, self.r) 
    local r, g, b = unpack(self.color)
    love.graphics.setColor(r, g, b, self.alpha)
    love.graphics.setLineWidth(2)
    love.graphics.line(self.x - 2*self.s, self.y, self.x + 2*self.s, self.y)
    love.graphics.setLineWidth(1)
    love.graphics.setColor(255, 255, 255, 255)
    love.graphics.pop()
end

function ProjectileTrail:destroy()
    ProjectileTrail.super.destroy(self)
end
```

这看起来相当标准，唯一值得注意的是我们有一个 `alpha` 变量，把它 tween 到 0，让投射物在 0.1 到 0.3 秒的随机时长内慢慢消失，然后我们像绘制投射物一样绘制拖尾。重要的是，我们使用了父投射物的 `r`、`s` 和 `color` 变量，这意味着创建它时我们需要把这些都传下去：

```lua
function Projectile:new(...)
    ...
  
    if self.attack == 'Spin' then
        self.rv = table.random({random(-2*math.pi, -math.pi), random(math.pi, 2*math.pi)})
        self.timer:after(random(2.4, 3.2), function() self:die() end)
        self.timer:every(0.05, function()
            self.area:addGameObject('ProjectileTrail', self.x, self.y, 
            {r = Vector(self.collider:getLinearVelocity()):angle(), 
            color = self.color, s = self.s})
        end)
    end

    ...
end
```

这应该能得到我们想要的结果。

<br>

**173. (CONTENT)** 实现 `Flame` 攻击。攻击表长这样：

```lua
attacks['Flame'] = {cooldown = 0.048, ammo = 0.4, abbreviation = 'F', color = skill_point_color}
```

攻击看起来是这样：

<p align="center">
<img src="https://i.imgur.com/5CM8fgh.gif" alt="教程配图">
</p>

投射物应存活 0.6 到 1 秒之间的随机时长，并且像 Blast 投射物一样，在这段时长内速度应被 tween 到 0。这些投射物也像 Spin 投射物那样使用 ProjectileTrail 对象。Flame 投射物的伤害也降低到每枚 50。

<br>

##### Bounce

Bounce 投射物撞到墙时会反弹，而不是被墙摧毁。默认情况下，一枚 Bounce 投射物在再次撞墙被摧毁前可以反弹 4 次。我们可以通过在 `shoot` 函数里用 `opts` 表设置它来定义这一点：

```lua
function Player:shoot()
    ...
  	
    elseif self.attack == 'Bounce' then
        self.ammo = self.ammo - attacks[self.attack].ammo
        self.area:addGameObject('Projectile', 
    	self.x + 1.5*d*math.cos(self.r), self.y + 1.5*d*math.sin(self.r), 
    	table.merge({r = self.r, attack = self.attack, bounce = 4}, mods))
    end
end
```

于是 `bounce` 变量会包含这个投射物剩余的反弹次数。我们可以用它来在每次撞墙时把它减 1：

```lua
function Projectile:update(dt)
    ...
  
    -- Collision
    if self.bounce and self.bounce > 0 then
        if self.x < 0 then
            self.r = math.pi - self.r
            self.bounce = self.bounce - 1
        end
        if self.y < 0 then
            self.r = 2*math.pi - self.r
            self.bounce = self.bounce - 1
        end
        if self.x > gw then
            self.r = math.pi - self.r
            self.bounce = self.bounce - 1
        end
        if self.y > gh then
            self.r = 2*math.pi - self.r
            self.bounce = self.bounce - 1
        end
    else
        if self.x < 0 then self:die() end
        if self.y < 0 then self:die() end
        if self.x > gw then self:die() end
        if self.y > gh then self:die() end
    end
  
    ...
end
```

这里除了减少剩余反弹次数，我们还根据撞到哪面墙改变投射物的方向。也许有一个通用且更好的办法来做这件事，但我只能想到这个方案：分别考虑每一面墙，然后做必要的数学运算来正确地反射/镜像投射物的角度。注意当 `bounce` 为 0 时，第一个条件会失败，然后我们会走到之前正常的路径，最终杀死投射物。

同样重要的是把所有这段碰撞代码放在调用 `setLinearVelocity` 之前，否则我们的反弹根本不起作用——我们会延迟一帧才转动投射物，而仅仅反转角度并不会让它回来。为了保险起见，我们也可以在转动角度的同时用 `setPosition` 强制把投射物位置设到屏幕边缘，但我发现没有必要这么做。

接下来，Bounce 投射物的颜色像 Spread 一样随机，只是取自 `default_colors` 表。这意味着我们需要在 `Projectile:draw` 函数里单独处理它：

```lua
function Projectile:draw()
    ...
    if self.attack == 'Bounce' then love.graphics.setColor(table.random(default_colors)) end
    ...
end
```

攻击表长这样：

```lua
attacks['Bounce'] = {cooldown = 0.32, ammo = 4, abbreviation = 'Bn', color = default_color}
```

整体看起来是这样：

<p align="center">
<img src="https://i.imgur.com/LHkdrbX.gif" alt="教程配图">
</p>

<br>

**174. (CONTENT)** 实现 `2Split` 攻击。它看起来是这样：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41510964-4d39f786-7244-11e8-91a0-1990d320895b.gif" alt="教程配图">
</p>

它看起来和 Homing 投射物完全一样，只是用的是 `ammo_color`。

每当它撞到敌人时，投射物会分裂成两个（创建两枚新投射物），角度在它原本飞行方向的 +-45 度。如果投射物撞到墙，那么会创建 2 枚投射物，要么对着墙的反射角度（所以如果撞到上面的墙，会创建指向 math.pi/4 和 3\*math.pi/4 的 2 枚投射物），要么对着投射物的反射角度，这完全由你选择。这是攻击表的样子：

```lua
attacks['2Split'] = {cooldown = 0.32, ammo = 3, abbreviation = '2S', color = ammo_color}
```

**175. (CONTENT)** 实现 `4Split` 攻击。它看起来是这样：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41510962-4ce7d960-7244-11e8-98a3-df41efa04927.gif" alt="教程配图">
</p>

它的行为和 2Split 攻击完全一样，只是创建 4 枚投射物而不是 2 枚。这些投射物指向从中心出发的所有 45 度角，即 math.pi/4、3\*math.pi/4、-math.pi/4 和 -3\*math.pi/4。攻击表长这样：

```lua
attacks['4Split'] = {cooldown = 0.4, ammo = 4, abbreviation = '4S', color = boost_color}
```

<br>

##### Lightning

这是 Lightning 攻击的样子：

<p align="center">
<img src="https://i.imgur.com/wXkZedE.gif" alt="教程配图">
</p>

每当玩家与敌人接近到一定距离内，就会创建一道闪电，对敌人造成伤害。这里大部分工作在于创建闪电本身，所以我们先专注于这个。我们会通过创建一个叫 `LightningLine` 的对象来做，它是我们闪电的视觉表现：

```lua
LightningLine = GameObject:extend()

function LightningLine:new(area, x, y, opts)
    LightningLine.super.new(self, area, x, y, opts)
  	
    ...
    self:generate()
end

function LightningLine:update(dt)
    LightningLine.super.update(self, dt)
end

-- Generates lines and populates the self.lines table with them
function LightningLine:generate()
    
end

function LightningLine:draw()

end

function LightningLine:destroy()
    LightningLine.super.destroy(self)
end
```

我会专注于 draw 函数，而把闪电线条的整个生成过程留给你！[这篇教程](https://drilian.com/2009/02/25/lightning-bolts/)把生成方法讲得非常好，我在这里重复所有内容就多余了。我假设你把所有构成闪电的线放在一张叫 `self.lines` 的表里，且每条线是一张包含 `x1, y1, x2, y2` 键的表。考虑到这一点，我们可以用一个基本的方式画出闪电：

```lua
function LightningLine:draw()
    for i, line in ipairs(self.lines) do 
        love.graphics.line(line.x1, line.y1, line.x2, line.y2) 
    end
end
```

不过，这看起来太简单了。所以我们要做的是先用 `boost_color`、线条宽度设为 2.5 画出所有这些线，然后在此基础上再用 `default_color`、线条宽度设为 1.5 把同样的线画一遍。这应该会让闪电粗一点，也更有点闪电的样子。

```lua
function LightningLine:draw()
    for i, line in ipairs(self.lines) do 
        local r, g, b = unpack(boost_color)
        love.graphics.setColor(r, g, b, self.alpha)
        love.graphics.setLineWidth(2.5)
        love.graphics.line(line.x1, line.y1, line.x2, line.y2) 

        local r, g, b = unpack(default_color)
        love.graphics.setColor(r, g, b, self.alpha)
        love.graphics.setLineWidth(1.5)
        love.graphics.line(line.x1, line.y1, line.x2, line.y2) 
    end
    love.graphics.setLineWidth(1)
    love.graphics.setColor(255, 255, 255, 255)
end
```

这里我还用了一个 `alpha` 属性，它从 255 开始，在闪电线的持续时间（约 0.15 秒）内被 tween 到 0。

现在来看什么时候实际创建这个 LightningLine 对象。我们希望这个攻击的运作方式是：每当玩家在他直接的视线内足够接近某个敌人时，攻击就会被触发并对那个敌人造成伤害。所以首先让我们获取玩家附近的所有敌人。我们可以用手和追踪投射物一样的方式来做——它必须在某个半径内选择一个目标。不过，我们想要的这个圆不能以玩家为中心，因为我们不想让玩家能打到身后的敌人，所以我们会把这个圆的圆心沿玩家朝向略微向前偏移，然后从那里开始。

```lua
function Player:shoot()
    ...
  
    elseif self.attack == 'Lightning' then
        local x1, y1 = self.x + d*math.cos(self.r), self.y + d*math.sin(self.r)
        local cx, cy = x1 + 24*math.cos(self.r), y1 + 24*math.sin(self.r)
        ...
end
```

这里我们定义了 `x1, y1`，这是我们通常发射投射物的位置（就在飞船尖端前方），然后还定义了 `cx, cy`，这是我们将用来寻找附近敌人的半径的圆心。我们把这个圆偏移 24 个单位，这个数字足够大，能防止我们选中玩家身后的敌人。

接下来我们要做的就是复制粘贴我们在 Projectile 对象里用的代码——当我们想让追踪投射物寻找目标时用的那段——但通过把圆的位置改成我们自己的 `cx, cy` 圆心来让它适应这里的需要：

```lua
function Player:shoot()
    ...
  	
    elseif self.attack == 'Lightning' then
        ...
  
        -- Find closest enemy
        local nearby_enemies = self.area:getAllGameObjectsThat(function(e)
            for _, enemy in ipairs(enemies) do
                if e:is(_G[enemy]) and (distance(e.x, e.y, cx, cy) < 64) then
                    return true
                end
            end
        end)
  	...
end
```

在这之后我们会得到一个位于玩家前方 24 个单位、半径 64 单位内的敌人列表。这里我们可以随机选一个敌人，也可以找最近的一个。我选后者，为此我们需要根据每个敌人到圆的距离对表排序：

```lua
function Player:shoot()
    ...
  	
    elseif self.attack == 'Lightning' then
        ...
  
        table.sort(nearby_enemies, function(a, b) 
      	    return distance(a.x, a.y, cx, cy) < distance(b.x, b.y, cx, cy) 
    	end)
        local closest_enemy = nearby_enemies[1]
  	...
end
```

`table.sort` 可以用来实现这个目标。然后就是取排序后表的第一个元素并攻击它：

```lua
function Player:shoot()
    ...
  	
    elseif self.attack == 'Lightning' then
        ...
  
        -- Attack closest enemy
        if closest_enemy then
            self.ammo = self.ammo - attacks[self.attack].ammo
            closest_enemy:hit()
            local x2, y2 = closest_enemy.x, closest_enemy.y
            self.area:addGameObject('LightningLine', 0, 0, {x1 = x1, y1 = y1, x2 = x2, y2 = y2})
            for i = 1, love.math.random(4, 8) do 
      	        self.area:addGameObject('ExplodeParticle', x1, y1, 
                {color = table.random({default_color, boost_color})}) 
    	    end
            for i = 1, love.math.random(4, 8) do 
      	        self.area:addGameObject('ExplodeParticle', x2, y2, 
                {color = table.random({default_color, boost_color})}) 
    	    end
        end
    end
end
```

首先我们确保 `closest_enemy` 不为 nil，因为如果是 nil 我们就不该做任何事，而且大多数时候它会是 nil，因为周围没有敌人。如果不是 nil，我们像其他所有攻击一样移除弹药，并在那个敌人对象上调用 `hit` 函数让它受伤。之后我们生成 LightningLine 对象，其中 `x1, y1, x2, y2` 变量表示闪电射出处（飞船正前方）的位置和敌人的中心。最后，我们生成一堆 ExplodeParticles 来给攻击加点效果。

在所有这些能起作用之前我们需要设置的最后一件事是攻击表：

```lua
attacks['Lightning'] = {cooldown = 0.2, ammo = 8, abbreviation = 'Li', color = default_color}
```

整体应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/eCDjSTK.gif" alt="教程配图">
</p>

<br>

**176. (CONTENT)** 实现 `Explode` 攻击。它看起来是这样：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41510963-4d1232e6-7244-11e8-884c-4f038aab564a.gif" alt="教程配图">
</p>

一次爆炸被创建，摧毁它周围一定半径内的所有敌人。投射物本身看起来像追踪投射物，只是用 `hp_color` 而且稍大一点。攻击表长这样：

```lua
attacks['Explode'] = {cooldown = 0.6, ammo = 4, abbreviation = 'E', color = hp_color}
```

**177. (CONTENT)** 实现 `Laser` 攻击。它看起来是这样：

<p align="center">
<img src="https://i.imgur.com/q06zIsF.gif" alt="教程配图">
</p>

一条巨大的线被创建，摧毁所有穿过它的敌人。这可以直接编程成一条线，也可以为了碰撞检测的目的做成一个旋转的矩形。如果你选择用线，那么最好用 3 条或 5 条彼此稍微分开的线，否则玩家有时会以感觉不公平的方式漏掉敌人。

攻击本身的效果和其他一切都不同，但应该不会太麻烦。中间一条巨大的白线，其宽度随时间 tween 变窄，两侧两条红线，起始时靠近白线，但随着效果结束向外扩散并消失。射击效果是原始 ShootEffect 对象的一个更大的版本，而且也是红色的。攻击表长这样：

```lua
attacks['Laser'] = {cooldown = 0.8, ammo = 6, abbreviation = 'La', color = hp_color}
```

**178. (CONTENT)** 实现 `additional_lightning_bolt` 被动。如果它被设为 true，那么玩家将能同时用两道闪电攻击。在编程上这意味着不再是只寻找最近的敌人，而是寻找两个最近的敌人并攻击两者（如果存在的话）。你可能还想把每次攻击之间用比如 0.5 秒的小间隔分开，因为这样感觉更好。

**179. (CONTENT)** 实现 `increased_lightning_angle` 被动。这个被动提高了闪电攻击可以被触发的角度，意味着它也会打到玩家侧面、有时是身后的敌人。在编程上这意味着如果 `increased_lightning_angle` 为 true，那么我们就不再像之前那样把闪电圆偏移 24 个单位，而是用玩家的中心作为计算的位置中心。

**180. (CONTENT)** 实现 `area_multiplier` 被动。这是一个提高所有基于区域的攻击和效果范围的被动。最近的例子是 Lightning 攻击的闪电圆以及 Explode 攻击的爆炸范围。但它也适用于一般的爆炸和任何基于区域的东西（即用圆来获取信息或应用效果的地方）。

**181. (CONTENT)** 实现 `laser_width_multiplier` 被动。这是一个提高或降低 Laser 攻击宽度的被动。

**182. (CONTENT)** 实现 `additional_bounce_projectiles` 被动。这是一个提高 Bounce 投射物反弹次数的被动。默认情况下，Bounce 攻击投射物可以反弹 4 次。如果 `additional_bounce_projectiles` 是 4，那么 Bounce 攻击投射物总共应该能反弹 8 次。

**183. (CONTENT)** 实现 `fixed_spin_attack_direction` 被动。这是一个布尔被动，使所有 Spin 攻击投射物沿固定方向旋转，也就是它们要么全部只向左转、要么全部只向右转。

**184. (CONTENT)** 实现 `split_projectiles_split_chance` 被动。这是一个给从 2Split 或 4Split 攻击分裂出来的投射物增加再分裂几率的被动。比如，如果这个几率达到 100，那么分裂出的投射物会无限递归地分裂下去（不过我们绝不会在树上允许这种事发生）。

**185. (CONTENT)** 实现 `[attack]_spawn_chance_multiplier` 系列被动，其中 `[attack]` 是每种攻击的名字。这些被动会提高某种特定攻击被生成的几率。目前每当我们生成一个 Attack 资源时，攻击是随机挑选的。不过现在我们想让它们从一个 chanceList 里挑选，这个 chanceList 初始时所有攻击几率相等，但会被 `[attack]_spawn_chance_multiplier` 被动改变。

**186. (CONTENT)** 实现 `start_with_[attack]` 系列被动，其中 `[attack]` 是每种攻击的名字。这些被动会让玩家以那种攻击开局。比如，如果 `start_with_bounce` 为 true，那么玩家每一局都以 Bounce 攻击开局。如果多个 `start_with_[attack]` 被动为 true，那么必须随机选一个。

<br>

##### 额外追踪投射物

`additional_homing_projectiles` 被动会给"发射追踪投射物"型被动增加额外的投射物。一般来说我们发射追踪投射物的方式是这样：

```lua
function Player:onAmmoPickup()
    if self.chances.launch_homing_projectile_on_ammo_pickup_chance:next() then
        local d = 1.2*self.w
        self.area:addGameObject('Projectile', 
      	self.x + d*math.cos(self.r), self.y + d*math.sin(self.r), 
      	{r = self.r, attack = 'Homing'})
        self.area:addGameObject('InfoText', self.x, self.y, {text = 'Homing Projectile!'})
    end
end
```

`additional_homing_projectiles` 是一个数字，告诉我们应当使用多少枚额外投射物。所以要让它起作用我们可以这样做：

```lua
function Player:onAmmoPickup()
    if self.chances.launch_homing_projectile_on_ammo_pickup_chance:next() then
        local d = 1.2*self.w
    	for i = 1, 1+self.additional_homing_projectiles do
            self.area:addGameObject('Projectile', 
      	    self.x + d*math.cos(self.r), self.y + d*math.sin(self.r), 
      	    {r = self.r, attack = 'Homing'})
      	end
        self.area:addGameObject('InfoText', self.x, self.y, {text = 'Homing Projectile!'})
    end
end
```

然后我们剩下要做的就是把它应用到每一个出现某种 `launch_homing_projectile` 被动的地方。

<br>

**187. (CONTENT)** 实现 `additional_barrage_projectiles` 被动。

**188. (CONTENT)** 实现 `barrage_nova` 被动。这是一个布尔值，设为 true 时会让弹幕投射物呈圆形发射，而不是朝着玩家大致朝向的方向。它看起来是这样：

<p align="center">
<img src="https://i.imgur.com/pz3qxJV.gif" alt="教程配图">
</p>

<br>

##### 地雷投射物

地雷投射物是一种停留在它被创建的位置、最终爆炸的投射物。它看起来是这样：

<p align="center">
<img src="https://i.imgur.com/GNG6I7I.gif" alt="教程配图">
</p>

如你所见，它只是像 Spin 攻击投射物那样旋转，但速度快得多。要实现它我们要做的就是：每当一个投射物的 `mine` 属性为 true 时，它的行为就像 Spin 投射物一样，只是旋转速度更高。

```lua
function Projectile:new(...)
    ...
    if self.mine then
        self.rv = table.random({random(-12*math.pi, -10*math.pi), 
        random(10*math.pi, 12*math.pi)})
        self.timer:after(random(8, 12), function()
            -- Explosion
        end)
    end
    ...
end

function Projectile:update(dt)
    ... 	
    -- Spin or Mine
    if self.attack == 'Spin' or self.mine then self.r = self.r + self.rv*dt end
    ...
end
```

这里我们没有把旋转速度限制在绝对值 math.pi 到 2\*math.pi 之间，而是限制在绝对值 10\*math.pi 到 12\*math.pi 之间。这会让投射物转得快得多、覆盖的区域更小，这正是我们想要的那种行为。

此外，在 8 到 12 秒的随机时长后投射物会爆炸。这个爆炸应当用和处理 Explode 投射物爆炸同样的方式来处理。在我的实现里我创建了一个 `Explosion` 对象，但有很多不同的做法，只要能起作用就行。我把它留作练习，因为 Explode 攻击也是个练习。

<br>

**189. (CONTENT)** 实现 `drop_mines_chance` 被动，它给玩家增加一个每 0.5 秒在身后放置一枚地雷投射物的几率。在编程上这通过一个每 0.5 秒运行一次的计时器实现，每次运行时我们判定一次 `drop_mines_chance:next()` 函数。

**190. (CONTENT)** 实现 `projectiles_explode_on_expiration` 被动，它使得每当投射物因为持续时间结束而死亡时，它们也会爆炸。这只应适用于它们持续时间结束的情况。如果投射物接触到敌人或墙，不应因为这个被动被设为 true 而爆炸。

**191. (CONTENT)** 实现 `self_explode_on_cycle_chance` 被动。这个被动给玩家增加一个在每个循环时在自己周围制造爆炸的几率。它看起来是这样：

<p align="center">
<img src="https://i.imgur.com/WQK9Xc7.gif" alt="教程配图">
</p>

所用的爆炸和 Explode 攻击的一样。制造的爆炸的数量、位置和大小留给你根据感觉最佳来决定。

**192. (CONTENT)** 实现 `projectiles_explosions` 被动。如果它被设为 true，那么所有由玩家创建的投射物引发的爆炸都会改为创建多枚投射物，其方式类似于 `barrage_nova` 被动的工作方式。初始创建的投射物数量是 5，且这个数量受 `additional_barrage_projectiles` 被动影响。

<br>

##### 能量护盾

当 `energy_shield` 被动被设为 true 时，玩家的 HP 会变成能量护盾（从现在起简称 ES）。ES 的工作方式和 HP 有下列不同：

*   玩家会受到双倍伤害
*   玩家的 ES 会在一段时间不受伤后重新充能
*   玩家的无敌时间会减半

我们基本可以在 `hit` 函数里实现所有这些：

```lua
function Player:new(...)
    ...
    -- ES
    self.energy_shield_recharge_cooldown = 2
    self.energy_shield_recharge_amount = 1

    -- Booleans
    self.energy_shield = true
    ...
end

function Player:hit(damage)
    ...
  	
    if self.energy_shield then
        damage = damage*2
        self.timer:after('es_cooldown', self.energy_shield_recharge_cooldown, function()
            self.timer:every('es_amount', 0.25, function()
                self:addHP(self.energy_shield_recharge_amount)
            end)
        end)
    end
  
    ...
end
```

我们定义的是：受击后 ES 开始充能的冷却是 2 秒，充能速率是每秒 4 点 ES（`every` 调用里每 0.25 秒 1 点）。我们还把这个条件句放在 hit 函数的顶部，并把 damage 变量翻倍，这个变量会在下面更远处被用来实际对玩家造成伤害。

现在唯一剩下的是确保把无敌时间减半。我们可以在 hit 函数里做，也可以在 `setStats` 函数里做。我选后者，因为我们已经有一阵子没动那个函数了。

```lua
function Player:setStats()
    ...
  
    if self.energy_shield then
        self.invulnerability_time_multiplier = self.invulnerability_time_multiplier/2
    end
end
```

由于 `setStats` 在构造函数末尾、`treeToPlayer` 函数被调用之后调用（意味着它是在我们加载完树上所有被动之后调用的），我们可以确定 `energy_shield` 是否为 true 代表了玩家在树上选择的被动，也可以确定我们只是在对这个乘数的所有来自树的增/减都应用完之后才把无敌计时器减半。最后这点保证对这个被动其实并不必要，因为这里的顺序并不重要，但对其他被动可能就重要，那种情况下在 `setStats` 里应用改动就说得通了。一般来说，如果一个属性的变化来自一个布尔值、且是在整个游戏中永久的变化，那么把它放在 `setStats` 里最合理。

<br>

**193. (CONTENT)** 修改 HP 界面，使每当 `energy_shield` 被设为 true 时它看起来改成这样：

<p align="center">
<img src="https://i.imgur.com/m33VCAp.gif" alt="教程配图">
</p>

**194. (CONTENT)** 实现 `energy_shield_recharge_amount_multiplier` 被动，它提高或降低每秒恢复的 ES 量。

**195. (CONTENT)** 实现 `energy_shield_recharge_cooldown_multiplier` 被动，它提高或降低受击后 ES 开始充能前的冷却时长。

<br>

##### 所有"击杀时"事件的额外几率

比如，如果 `added_chance_to_all_on_kill_events` 是 5，那么所有"击杀时"被动的几率都会提高 5%。这意味着如果原本玩家获得的被动让他的 `launch_homing_projectile_on_kill_chance` 累积到 8，那么他的最终概率不是 8% 而是 13%。这是一个相当 OP 的被动，但从实现角度看它也很有意思。

我们可以通过改变 `generateChances` 函数生成 chanceList 的方式来实现它。由于那个函数会遍历所有以 `_chance` 结尾的被动，按道理我们也可以解析出所有名字里带 `_on_kill` 的被动，这意味着一旦这么做，我们唯一的工作就是把 `added_chance_to_all_on_kill_events` 加到 chanceList 生成的合适位置上。

所以首先让我们把普通被动和名字里带 `on_kill` 的被动分开：

```lua
function Player:generateChances()
    self.chances = {}
    for k, v in pairs(self) do
        if k:find('_chance') and type(v) == 'number' then
            if k:find('_on_kill') and v > 0 then

            else
                self.chances[k] = chanceList({true, math.ceil(v)}, {false, 100-math.ceil(v)})
            end
      	end
    end
end
```

我们用和寻找名字里带 `_chance` 的被动相同的方法，只是把它换成 `_on_kill`。此外，我们还需要确保这个被动有高于 0% 的概率生成它的事件。我们不希望新被动把它的几率加到所有"击杀时"事件上，即使玩家在那个事件上一点都没投入，所以我们只对玩家已经投入了一些几率的事件这么做。

现在我们可以简单地创建 chanceList，但不是单独使用 `v`，而是用 `v+added_chance_to_all_on_kill_events`：

```lua
function Player:generateChances()
    self.chances = {}
    for k, v in pairs(self) do
        if k:find('_chance') and type(v) == 'number' then
            if k:find('_on_kill') and v > 0 then
                self.chances[k] = chanceList(
                {true, math.ceil(v+self.added_chance_to_all_on_kill_events)}, 
                {false, 100-math.ceil(v+self.added_chance_to_all_on_kill_events)})
            else
                self.chances[k] = chanceList({true, math.ceil(v)}, {false, 100-math.ceil(v)})
            end
      	end
    end
end
```

<br>

##### 把 Ammo 增加量转为 ASPD

这个是把一个属性的一部分转换成另一个属性。在本例中我们取对 Ammo 资源的所有增加量，把它们作为额外的攻击速度加进去。我们要做的精确方式遵循这个公式：

```lua
local ammo_increases = self.max_ammo - 100
local ammo_to_aspd = 30
aspd_multiplier:increase((ammo_to_aspd/100)*ammo_increases)
```

这意味着，比如说，如果我们有 130 最大弹药，且我们的 `ammo_to_aspd` 转换率是 30%，那么最终我们的攻击速度会提高 0.3\*30 = 9%。如果我们有 250 最大弹药、转换率相同，那么最终会得到 1.5\*30 = 45%。

要让它起作用我们可以先定义这个属性：

```lua
function Player:new(...)
    ...
  
    -- Conversions
    self.ammo_to_aspd = 0
end
```

然后我们可以把这个转换应用到 `aspd_multiplier` 变量上。因为这个变量是一个 `Stat`，我们需要在 `update` 函数里做。如果这个变量是普通变量，我们就会改在 `setStats` 函数里做。

```lua
function Player:update(dt)
    ...
    -- Conversions
    if self.ammo_to_aspd > 0 then 
        self.aspd_multiplier:increase((self.ammo_to_aspd/100)*(self.max_ammo - 100)) 
    end

    self.aspd_multiplier:update(dt)
    ...
end
```

这应该如我们预期般起作用。

<br>

##### 最后的被动

大约只剩下 20 个被动要实现，其中大部分都有些琐碎，所以将留作练习。它们和我们目前讲过的大多数被动都没有什么密切关系，所以即使它们很琐碎，你也可以把它们当作挑战，看看自己是否真的掌握了代码库以及实际发生的事情。

<br>

**196. (CONTENT)** 实现 `change_attack_periodically` 被动，它每 10 秒改变一次玩家的攻击。新攻击随机选择。

**197. (CONTENT)** 实现 `gain_sp_on_death` 被动，它每当玩家死亡时给他 20SP。

**198. (CONTENT)** 实现 `convert_hp_to_sp_if_hp_full` 被动，它每当玩家收集 HP 资源且 HP 已满时给他 3SP。

**199. (CONTENT)** 实现 `mvspd_to_aspd` 被动，它把移动速度的增加量加到攻击速度上。增加量应当用与 `ammo_to_aspd` 相同的公式加入，意思是如果玩家有 30% 的 MVSPD 提升且 `mvspd_to_aspd` 是 30（表示 30% 转换），那么他的 ASPD 应当提高 9%。

**200. (CONTENT)** 实现 `mvspd_to_hp` 被动，它把移动速度的降低量加到玩家的 HP 上。举个例子，如果玩家有 30% 的 MVSPD 降低且 `mvspd_to_hp` 是 30（表示 30% 转换），那么增加的 HP 应当是 21。

**201. (CONTENT)** 实现 `mvspd_to_pspd` 被动，它把移动速度的增加量加到投射物的速度上。这个和 `mvspd_to_aspd` 的工作方式一样。

**202. (CONTENT)** 实现 `no_boost` 被动，它让玩家没有 Boost（max_boost = 0）。

**203. (CONTENT)** 实现 `half_ammo` 被动，它让玩家的弹药减半。

**204. (CONTENT)** 实现 `half_hp` 被动，它让玩家的 HP 减半。

**205. (CONTENT)** 实现 `deals_damage_while_invulnerable` 被动，它让玩家在无敌时（比如玩家受击时 `invincible` 属性被设为 true）通过接触对敌人造成伤害。

**206. (CONTENT)** 实现 `refill_ammo_if_hp_full` 被动，它每当玩家拾取 HP 资源且 HP 已满时把弹药完全补满。

**207. (CONTENT)** 实现 `refill_boost_if_hp_full` 被动，它每当玩家拾取 HP 资源且 HP 已满时把 Boost 完全补满。

**208. (CONTENT)** 实现 `only_spawn_boost` 被动，它使得能生成的资源只有 Boost。

**209. (CONTENT)** 实现 `only_spawn_attack` 被动，它使得在资源冷却时不生成任何资源，只生成 Attack。这意味着攻击既在资源冷却时生成，也在它们自己的攻击冷却时生成（也就是每 16 秒以及每 30 秒各一次）。

**210. (CONTENT)** 实现 `no_ammo_drop` 被动，它使得敌人从不掉落弹药。

**211. (CONTENT)** 实现 `infinite_ammo` 被动，它使得玩家使用的任何攻击都不消耗弹药。

<br>

就这样我们讲完了所有被动技能。总共我们讲了大约 150 种不同的被动，由于其中很多只是属性升级、而属性升级可以分散在树上或集中在某处，它们会被扩展成大约 900 个节点。

但在进入技能树（我们下一篇会讲）之前，既然现在这些基本都实现了，我们可以在它之上继续实现所有敌人和所有玩家飞船。你可以自由地偏离我在每个练习里给的例子，创造你自己的敌人/飞船。

<br>

##### 敌人

**212. (CONTENT)** 实现 `BigRock` 敌人。这个敌人的行为就像 `Rock`，只是更大，且被击杀时会分裂成 4 个 `Rock` 对象。它默认有 300 HP。

<p align="center">
<img src="https://i.imgur.com/uJYn5kn.gif" alt="教程配图">
</p>

**213. (CONTENT)** 实现 `Waver` 敌人。这个敌人的行为像波浪形投射物，且偶尔从它的前方和后方射出投射物（像 Back 攻击）。它默认有 70 HP。

<p align="center">
<img src="https://i.imgur.com/J2O2EUH.gif" alt="教程配图">
</p>

**214. (CONTENT)** 实现 `Seeker` 敌人。这个敌人的行为像 Ammo 对象，缓慢朝玩家移动。它以固定间隔还会释放地雷，其行为与地雷投射物一样。它默认有 200 HP。

<p align="center">
<img src="https://i.imgur.com/C2S18aZ.gif" alt="教程配图">
</p>

**215. (CONTENT)** 实现 `Orbitter` 敌人。这个敌人的行为像 Rock 或 BigRock 敌人，但有一圈投射物环绕着它。那些投射物的行为就像我们在上一篇文章里实现的护盾投射物。如果 Orbitter 在它的投射物之前死亡，剩下的投射物会在短时间内开始追踪玩家。它默认有 450 HP。

<p align="center">
<img src="https://i.imgur.com/fG0Zojm.gif" alt="教程配图">
</p>

<br>

##### 飞船

我想我们在第 5 或第 6 篇文章里已经讲过所有飞船的外观了，如果我记得没错的话那些也是练习。所以我就假设你已经做好了它们、藏在某处，而且它们有名字什么的。接下来的练习会假设用的是我创建的那些，但由于这主要是运用我们在上一篇和这篇文章里实现的被动技能，你可以根据自己认为最佳的方式创造自己的飞船。这些只是我个人想出来的。

**216. (CONTENT)** 实现 `Crusader` 飞船：

<p align="center">
<img src="https://i.imgur.com/KwozYJ2.gif" alt="教程配图">
</p>

它的属性如下：

*   Boost = 80
*   Boost 效果乘数 = 2
*   移动速度乘数 = 0.6
*   转向速率乘数 = 0.5
*   攻击速度乘数 = 0.66
*   投射物速度乘数 = 1.5
*   HP = 150
*   尺寸乘数 = 1.5

<br>

**217. (CONTENT)** 实现 `Rogue` 飞船：

<p align="center">
<img src="https://i.imgur.com/qq6w83Q.gif" alt="教程配图">
</p>

它的属性如下：

*   Boost = 120
*   Boost 恢复乘数 = 1.5
*   移动速度乘数 = 1.3
*   Ammo = 120
*   攻击速度乘数 = 1.25
*   HP = 80
*   无敌乘数 = 0.5
*   尺寸乘数 = 0.9

<br>

**218. (CONTENT)** 实现 `Bit Hunter` 飞船：

<p align="center">
<img src="https://i.imgur.com/96gOYrR.gif" alt="教程配图">
</p>

它的属性如下：

*   移动速度乘数 = 0.9
*   转向速率乘数 = 0.9
*   Ammo = 80
*   攻击速度乘数 = 0.8
*   投射物速度乘数 = 0.9
*   无敌乘数 = 1.5
*   尺寸乘数 = 1.1
*   幸运乘数 = 1.5
*   资源生成速率乘数 = 1.5
*   敌人生成速率乘数 = 1.5
*   循环速度乘数 = 1.25

<br>

**219. (CONTENT)** 实现 `Sentinel` 飞船：

<p align="center">
<img src="https://i.imgur.com/HexGSCH.gif" alt="教程配图">
</p>

它的属性如下：

*   能量护盾 = true

<br>

**220. (CONTENT)** 实现 `Striker` 飞船：

<p align="center">
<img src="https://i.imgur.com/SGamzQs.gif" alt="教程配图">
</p>

它的属性如下：

*   Ammo = 120
*   攻击速度乘数 = 2
*   投射物速度乘数 = 1.25
*   HP = 50
*   额外弹幕投射物 = 8
*   击杀时弹幕几率 = 10%
*   循环时弹幕几率 = 10%
*   弹幕新星 = true

<br>

**221. (CONTENT)** 实现 `Nuclear` 飞船：

<p align="center">
<img src="https://i.imgur.com/q0FUD6a.gif" alt="教程配图">
</p>

它的属性如下：

*   Boost = 80
*   转向速率乘数 = 0.8
*   Ammo = 80
*   攻击速度乘数 = 0.85
*   HP = 80
*   无敌乘数 = 2
*   幸运乘数 = 1.5
*   资源生成速率乘数 = 1.5
*   敌人生成速率乘数 = 1.5
*   循环速度乘数 = 1.5
*   循环时自爆几率 = 10%

<br>

**222. (CONTENT)** 实现 `Cycler` 飞船：

<p align="center">
<img src="https://i.imgur.com/RCsOFsq.gif" alt="教程配图">
</p>

它的属性如下：

*   循环速度乘数 = 2

<br>

**223. (CONTENT)** 实现 `Wisp` 飞船：

<p align="center">
<img src="https://i.imgur.com/oOyh7iG.gif" alt="教程配图">
</p>

它的属性如下：

*   Boost = 50
*   移动速度乘数 = 0.5
*   转向速率乘数 = 0.5
*   攻击速度乘数 = 0.66
*   投射物速度乘数 = 0.5
*   HP = 50
*   尺寸乘数 = 0.75
*   资源生成速率乘数 = 1.5
*   敌人生成速率乘数 = 1.5
*   护盾投射物几率 = 100%
*   投射物持续时间乘数 = 1.5

<br>

#### 结语

现在我们已经实现了游戏中的所有内容。这最后两篇文章满是练习，大多是关于手动添加这些内容。对某些人来说这可能极其无聊，所以这也是一个很好的指标，能判断你是否喜欢实现这类内容。很多游戏开发就是直接做这样的事，所以如果你真的非常不喜欢它，最好早点了解到这一点。

下一篇文章会专注于技能树，也就是我们打算如何把这些被动技能呈现给玩家。我们会专注于搭建让技能树工作所需的一切，但树本身的构建（比如放置和连接节点）将完全由你决定。这是另一类我们只是手动往游戏里添加内容、不做任何太复杂事情的情况。

<br>

---

* ### [BYTEPATH on Steam](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [Tutorial files](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-11/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-13/)
