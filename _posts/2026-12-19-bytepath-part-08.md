---
title: 构建一款完整的游戏：BYTEPATH 教程：第 8 部分 - 敌人
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 9/16 部分：敌人）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 9/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

本文我们讲几个敌人的创建，以及 `EnemyProjectile` 类——这是一种某些敌人可以发射、用来伤害玩家的投射物。本文会比其它篇短一些，因为我们现在不专注于创建所有敌人，只讲大部分敌人共有的基础行为。

<br>

#### 敌人

这个游戏里的敌人工作方式和上一篇创建的资源类似：它们会在屏幕左侧或右侧的随机 y 位置生成，然后缓慢向内移动。实现它们用的代码和我们实现的每种资源完全一样。

我们从第一个敌人开始，它叫 `Rock`。它看起来像这样：

<p align="center">
<img src="https://i.imgur.com/4dFYYth.gif" alt="教程配图">
</p>

这个对象的构造函数代码和 `Boost` 非常相似，只有几处小区别：

```lua
function Rock:new(area, x, y, opts)
    Rock.super.new(self, area, x, y, opts)

    local direction = table.random({-1, 1})
    self.x = gw/2 + direction*(gw/2 + 48)
    self.y = random(16, gh - 16)

    self.w, self.h = 8, 8
    self.collider = self.area.world:newPolygonCollider(createIrregularPolygon(8))
    self.collider:setPosition(self.x, self.y)
    self.collider:setObject(self)
    self.collider:setCollisionClass('Enemy')
    self.collider:setFixedRotation(false)
    self.v = -direction*random(20, 40)
    self.collider:setLinearVelocity(self.v, 0)
    self.collider:applyAngularImpulse(random(-100, 100))
end
```

这里对象没有使用 RectangleCollider，而是用了 PolygonCollider。我们用 `createIrregularPolygon` 函数创建这个多边形的顶点，这个函数会定义在 `utils.lua` 里。它应该返回一个组成不规则多边形的顶点列表。我说的不规则多边形，是指某种类似圆的东西，但每个顶点离中心可能稍近或稍远，顶点之间的角度也可能有点随机。

首先我们可以说这个函数接收两个参数：`size` 和 `point_amount`。第一个指圆的半径，第二个指组成多边形的点的数量：

```lua
function createIrregularPolygon(size, point_amount)
    local point_amount = point_amount or 8
end
```

这里我们还说，如果 `point_amount` 没定义，就默认是 8。

接下来我们可以开始定义所有的点。做法是从 1 走到 `point_amount`，每次迭代基于一个角度间隔定义下一个顶点。比如要定义第二个点的位置，我们可以说它的角度大约在 `2*angle_interval` 附近，其中 `angle_interval` 是 `2*math.pi/point_amount` 这个值。在这个例子里大约是 90 度。这在代码里可能更清楚，所以：

```lua
function createIrregularPolygon(size, point_amount)
    local point_amount = point_amount or 8
    local points = {}
    for i = 1, point_amount do
        local angle_interval = 2*math.pi/point_amount
        local distance = size + random(-size/4, size/4)
        local angle = (i-1)*angle_interval + random(-angle_interval/4, angle_interval/4)
        table.insert(points, distance*math.cos(angle))
        table.insert(points, distance*math.sin(angle))
    end
    return points
end
```

这样我们像前面说的那样定义了 `angle_interval`，同时还把 `distance` 定义为圆的半径附近的值，但带有 `-size/4` 到 `+size/4` 之间的随机偏移。这意味着每个顶点不会正好在圆的边缘上，而是在它附近。我们还把角度间隔稍微随机化以产生同样的效果。最后我们把 x 和 y 分量都加到点列表里再返回。注意多边形是在局部空间里创建的（假定中心是 0, 0），这意味着我们必须用 [`setPosition`](https://love2d.org/wiki/Body:setPosition) 把对象放到它该在的位置。

这个对象构造函数的另一处区别是使用了 `Enemy` 碰撞类。和所有其它碰撞类一样，这个类要先定义才能使用：

```lua
function Stage:new()
    ...
    self.area.world:addCollisionClass('Enemy')
    ...
end
```

一般来说，应该为彼此碰撞行为不同的对象类型添加新的碰撞类。比如敌人物理上会忽略玩家，但不会物理上忽略投射物。因为游戏里没有其它对象类型遵循这种行为，我们就需要加一个新的碰撞类来做这件事。如果 Projectile 碰撞类只忽略玩家、而不也忽略其它投射物，那么敌人也可以把它的碰撞类设成 Projectile。

关于 Rock 对象最后要说的是它的绘制。因为它只是一个多边形，我们可以简单地用 [`love.graphics.polygon`](https://love2d.org/wiki/love.graphics.polygon) 画出它的点：

```lua
function Rock:draw()
    love.graphics.setColor(hp_color)
    local points = {self.collider:getWorldPoints(self.collider.shapes.main:getPoints())}
    love.graphics.polygon('line', points)
    love.graphics.setColor(default_color)
end
```

我们首先用 [`PolygonShape:getPoints`](https://love2d.org/wiki/PolygonShape:getPoints) 得到它的点。这些点是以局部坐标返回的，但我们想要全局坐标，所以必须用 [`Body:getWorldPoints`](https://love2d.org/wiki/Body:getWorldPoints) 把局部坐标转成全局坐标。完成后我们就可以直接画这个多边形，它会如预期那样工作。注意，因为我们直接从 collider 取点，而 collider 是一个正在旋转的多边形，我们不需要像 Boost 对象那样用 `pushRotate` 来旋转对象，因为我们取到的点已经把对象的旋转考虑在内了。

如果你做完这一切，应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/jZzAvXg.gif" alt="教程配图">
</p>

<br>

##### 敌人练习

**110.** 完成以下任务：

*   给 Rock 类加一个叫 `hp` 的属性，初始设为 100
*   给 Rock 类加一个叫 `hit` 的函数。这个函数应该做这些事：
    *   它接收一个 `damage` 参数，如果没传则默认为 100
    *   `damage` 会从 `hp` 里减去，如果 `hp` 到达 0 或更低，Rock 对象就死亡
    *   如果 `hp` 没有到达 0 或更低，一个叫 `hit_flash` 的属性会被设为 true，0.2 秒后再设回 false。在 Rock 对象的 draw 函数里，每当 `hit_flash` 为 true 时，对象颜色要设为 `default_color` 而不是 `hp_color`

**111.** 创建一个叫 `EnemyDeathEffect` 的新类。每当敌人死亡时创建这个特效，它的行为和 `ProjectileDeathEffect` 对象完全一样，只是根据 Rock 对象的尺寸更大一些。每当 Rock 对象的 `hp` 属性到达 0 或更低时，应该创建这个特效。

**112.** 实现 Projectile 碰撞类的对象与 Enemy 碰撞类的对象之间的碰撞事件。这里在 Projectile 类的 update 函数里实现。每当投射物撞到 Enemy 类的对象时，它应该用这个投射物造成的伤害量调用敌人的 `hit` 函数（默认情况下，投射物有一个叫 `damage` 的属性，初始设为 100）。每次命中时投射物也应该调用自己的 `die` 函数。

**113.** 给 Player 类加一个叫 `hit` 的函数。这个函数应该做以下事情：

*   它接收一个 `damage` 参数，如果没定义则默认为 10
*   每当 `invincible` 属性为 true 时，这个函数不应做任何事
*   应该生成 4 到 8 个 `ExplodeParticle` 对象
*   `addHP`（如果你决定加的话则是 `removeHP` 函数）应该接收 `damage` 属性并用它从 Player 移除 HP。在 `addHP`（或 `removeHP`）函数内部，应该有一种方式来处理 `hp` 到达或低于 0、玩家死亡的情况

另外，以下条件操作应该成立：

*   如果受到的伤害大于等于 30，则 `invincible` 属性应设为 true，2 秒后设回 false。除此之外，摄像机应以 6 的强度震动 0.2 秒，屏幕应闪 3 帧，游戏应减速到 0.25 持续 0.5 秒。最后，在 `invincible` 为 true 的持续时间内，`invisible` 属性应每 0.04 秒在 true 和 false 之间切换，并且 Player 的 draw 函数在 `invisible` 为 true 时不应画任何东西
*   如果受到的伤害低于 30，则摄像机应以 6 的强度震动 0.1 秒，屏幕应闪 2 帧，游戏应减速到 0.75 持续 0.25 秒

每当 Player 与 Enemy 碰撞时应调用这个 `hit` 函数。敌人碰撞时玩家应受到 30 点伤害。

---

完成这 4 道练习后，你应该就完成了 Player、Projectile 和 Rock 敌人之间交互所需的一切，让它们在游戏中像应该的那样工作。这些交互对其它敌人也成立且类似。所有这一切应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/FAsUlVO.gif" alt="教程配图">
</p>

<br>

#### EnemyProjectile

现在我们可以专注于做敌人的另一部分：创建能发射投射物的敌人。有少数敌人能做到这一点，所以我们需要创建一个对象，像 Projectile 那样，但由敌人使用。为此我们创建 `EnemyProjectile` 对象。

这个对象一开始可以只是复制 `Projectile` 的代码再稍作修改。这两个对象会共享大量相同的代码。我们可以想办法把它们抽象成一个具有共同行为的通用投射物对象，但其实没必要，因为这是游戏里仅有的两种投射物。复制完成后我们要改的东西如下：

```lua
function EnemyProjectile:new(...)
    ...
    self.collider:setCollisionClass('EnemyProjectile')
end
```

EnemyProjectile 的碰撞类也应该是 EnemyProjectile。我们希望 EnemyProjectiles 对象忽略其它 EnemyProjectiles、Projectiles 和 Player。所以我们必须这样添加碰撞类以满足目的：

```lua
function Stage:new()
    ...
    self.area.world:addCollisionClass('EnemyProjectile', 
    {ignores = {'EnemyProjectile', 'Projectile', 'Enemy'}})
end
```

我们要改的另一个主要东西是伤害。玩家发射的普通投射物造成 100 点伤害，但敌人发射的投射物应该造成 10 点伤害：

```lua
function EnemyProjectile:new(...)
    ...
    self.damage = 10
end
```

另一件事是我们希望敌人发射的投射物与 Player 碰撞、但不与其它敌人碰撞。所以我们可以拿 Projectile 对象用的碰撞代码，把它转到 Player 上：

```lua
function EnemyProjectile:update(dt)
    ...
    if self.collider:enter('Player') then
        local collision_data = self.collider:getEnterCollisionData('Player')
	...
    end
```

最后，我们希望这个对象看起来完全红色，而不是半红半白，好让玩家能区分敌人发射的投射物和自己发射的投射物：

```lua
function EnemyProjectile:draw()
    love.graphics.setColor(hp_color)
    ...
    love.graphics.setColor(default_color)
end
```

经过所有这些小改动，我们就成功创建了 EnemyProjectile 对象。现在我们需要创建一个会使用它的敌人！

<br>

#### Shooter

这是 Shooter 敌人的样子：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41510689-70d04b0a-723f-11e8-975e-4dfba31741f0.gif" alt="教程配图">
</p>

如你所见，先出现一个小特效，然后发射出一发投射物。这发投射物看起来和玩家的差不多，只不过全是红色。

我们可以通过复制 Rock 对象的代码开始做这个敌人。这个敌人（以及所有敌人）会有共同的属性：从屏幕左或右侧生成然后缓慢向内移动，而 Rock 对象已经把那部分代码处理好了，我们可以从那里开始。完成后我们要改一些东西：

```lua
function Shooter:new(...)
    ...
    self.w, self.h = 12, 6
    self.collider = self.area.world:newPolygonCollider(
    {self.w, 0, -self.w/2, self.h, -self.w, 0, -self.w/2, -self.h})
end
```

Shooter 敌人的宽、高和顶点和 Rock 不同。对于 Rock 我们只是创建了一个不规则多边形，但这里我们需要敌人有一个轮廓分明、尖尖的形状，好让玩家凭直觉就能判断它会从哪来。这里顶点的设置和我们设计飞船时类似，所以如果你想，可以改变这个敌人的外观，让它看起来更酷。

```lua
function Shooter:new(...)
    ...
    self.collider:setFixedRotation(false)
    self.collider:setAngle(direction == 1 and 0 or math.pi)
    self.collider:setFixedRotation(true)
end
```

我们要改的另一件事是，和 Rock 不同，光设置对象速度还不够。我们还必须设置它的角度，让物理 collider 指向正确的方向。为此我们要先禁用它的固定旋转（否则设置角度不起作用），改变角度，然后再把固定旋转设回 true。之所以重新设为固定旋转，是因为我们不希望 collider 在被什么东西撞到时旋转，我们希望它保持指向它移动的方向。

`direction == 1 and math.pi or 0` 这一行基本上就是 Lua 里做三元运算符的方式。在其它语言里会写成 `(direction == 1) ? math.pi : 0`。我想第 2 篇和第 4 篇的练习里详细讲过这个，但本质上发生的是：如果 `direction` 是 1（从右侧来、指向左边），那么第一个条件判断为 true，剩下 `true and math.pi or 0`。由于 `and` 和 `or` 之间的优先级，`true and math.pi` 先算，剩下 `math.pi or 0`，它会返回 math.pi，因为当两者都为真时 `or` 返回第一个元素。另一方面，如果 `direction` 是 -1，那么第一个条件判断为 false，我们得到 `false and math.pi or 0`，它会解析成 `false or 0`，再解析成 0，因为当第一个为假时 `or` 返回第二个元素。

有了这些，我们可以生成 Shooter 对象，它们应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/XFPyOLt.gif" alt="教程配图">
</p>

现在我们需要创建攻击前特效。通常在大多数游戏里，每当敌人要攻击时，都会发生某件事告诉玩家这个敌人要攻击了。大多数时候是个动画，但也可以是特效。我们这里会用一个简单的“蓄力”特效：一群粒子持续被吸向投射物将要从那里发出的点，直到释放发生。

在高层次上我们会这样做：

```lua
function Player:new(...)
    ...
  	
    self.timer:every(random(3, 5), function()
        -- spawn PreAttackEffect object with duration of 1 second
        self.timer:after(1, function()
            -- spawn EnemyProjectile
        end)
    end)
end
```

这意味着每个 Shooter 敌人会以 3 到 5 秒之间的间隔发射一发新投射物。这会在 `PreAttackEffect` 特效持续 1 秒后发生。

这类和粒子有关的特效的基本工作方式是：和拖尾一样，每一帧或隔一帧生成某种类型的粒子，这样就形成了效果。这里我们要生成叫 `TargetParticle` 的粒子。这些粒子会朝我们定义为 target 的点移动，然后在一段时间后或到达该点时死亡。

```lua
function TargetParticle:new(area, x, y, opts)
    TargetParticle.super.new(self, area, x, y, opts)

    self.r = opts.r or random(2, 3)
    self.timer:tween(opts.d or random(0.1, 0.3), self, 
    {r = 0, x = self.target_x, y = self.target_y}, 'out-cubic', function() self.dead = true end)
end

function TargetParticle:draw()
    love.graphics.setColor(self.color)
    draft:rhombus(self.x, self.y, 2*self.r, 2*self.r, 'fill')
    love.graphics.setColor(default_color)
end
```

这里每个粒子会在 `d` 这段时间（或 0.1 到 0.3 秒之间的随机值）内被 tween 向 `target_x, target_y`，到达那个位置时粒子就死亡。粒子也被画成菱形（像我们之前做的一个特效那样），但它可以画成圆形或矩形，因为它足够小、并且在 tween 期间会变小。

我们在 `PreAttackEffect` 里创建这些对象的方式如下：

```lua
function PreAttackEffect:new(...)
    ...
    self.timer:every(0.02, function()
        self.area:addGameObject('TargetParticle', 
        self.x + random(-20, 20), self.y + random(-20, 20), 
        {target_x = self.x, target_y = self.y, color = self.color})
    end)
end
```

所以这里我们每 0.02 秒（几乎每帧）生成一个粒子，位置在它自身位置周围随机，然后把 `target_x, target_y` 属性设为特效自身的位置（会在飞船尖端）。

在 `Shooter` 里，我们这样创建 PreAttackEffect：

```lua
function Shooter:new(...)
    ...
    self.timer:every(random(3, 5), function()
        self.area:addGameObject('PreAttackEffect', 
        self.x + 1.4*self.w*math.cos(self.collider:getAngle()), 
        self.y + 1.4*self.w*math.sin(self.collider:getAngle()), 
        {shooter = self, color = hp_color, duration = 1})
        self.timer:after(1, function()
         
        end)
    end)
end
```

我们设置的初始位置应该在 Shooter 对象的尖端，所以我们可以用目前一直在用的通用 math.cos 和 math.sin 模式来达成，并兼顾两种可能的角度（0 和 math.pi）。我们还传了一个 `duration` 属性，它控制 PreAttackEffect 对象存活多久。在那里我们可以这样做：

```lua
function PreAttackEffect:new(...)
    ...
    self.timer:after(self.duration - self.duration/4, function() self.dead = true end)
end
```

我们这里不直接用 `duration` 的原因，是因为这个对象是我脑子里所谓的控制器对象。比如它的 draw 函数里什么都没有，所以我们在游戏里从来看不到它。我们看到的是它指挥生成的 `TargetParticle` 对象。那些对象各自有 0.1 到 0.3 秒之间的随机持续时间，这意味着如果我们想让最后的粒子正好在投射物发射时结束，这个对象必须比它的 1 秒持续时间早 0.1 到 0.3 秒死亡。作为通用处理我决定设成 0.75（duration - duration/4），不过它也可以是更接近 0.9 的另一个数。

总之，如果你现在运行一切，应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/nfF8K1D.gif" alt="教程配图">
</p>

这样已经够用了。但如果你仔细看，会发现粒子的目标位置（PreAttackEffect 对象的位置）是静止的，而不是跟随 Shooter。我们可以用修复玩家 ShootEffect 对象的同样方式来解决。我们已经有 `shooter` 属性指向创建 PreAttackEffect 的 Shooter 对象，所以我们可以根据这个 `shooter` 父对象的位置来更新 PreAttackEffect 的位置：

```lua
function PreAttackEffect:update(dt)
    ...
    if self.shooter and not self.shooter.dead then
        self.x = self.shooter.x + 1.4*self.shooter.w*math.cos(self.shooter.collider:getAngle())
    	self.y = self.shooter.y + 1.4*self.shooter.w*math.sin(self.shooter.collider:getAngle())
    end
end
```

这样每帧我们都把它的位置更新到创建它的 Shooter 对象的尖端。如果你运行它，看起来会像这样：

<p align="center">
<img src="https://i.imgur.com/PWSXDvo.gif" alt="教程配图">
</p>

上面这段更新代码里一件重要的事是 `not self.shooter.dead` 这部分。当我们像这样在对象之间互相引用时，可能发生的一种情况是一个对象死了，而另一个还持有对它的引用。比如，PreAttackEffect 对象持续 0.75 秒，但在它被创建到消亡之间，创建它的 Shooter 对象可能被玩家杀掉，如果发生这种情况就可能出问题。

在这个例子里问题在于我们必须访问 Shooter 的 `collider` 属性，而 Shooter 对象死亡时这个属性会被销毁。如果那个对象被销毁了，我们真的没法对它做什么，因为它不再存在，所以当我们试图对它 `getAngle` 时游戏就会崩溃。我们可以设计一套通用系统来解决这个问题，但我觉得其实没必要。现在我们只需要在像这样引用对象时小心，确保不访问可能已经死了的对象。

现在是最后一部分，也就是创建 EnemyProjectile 对象的地方。目前我们用相对简单的方式处理：像生成任何其它对象那样生成它，只是带一些特定属性：

```lua
function Shooter:new(...)
    ...
    self.timer:every(random(3, 5), function()
        ...
        self.timer:after(1, function()
            self.area:addGameObject('EnemyProjectile', 
            self.x + 1.4*self.w*math.cos(self.collider:getAngle()), 
            self.y + 1.4*self.w*math.sin(self.collider:getAngle()), 
            {r = math.atan2(current_room.player.y - self.y, current_room.player.x - self.x), 
             v = random(80, 100), s = 3.5})
        end)
    end)
end
```

这里我们在和创建 PreAttackEffect 相同的位置创建投射物，然后把它的速度设为 80 到 100 之间的随机值，尺寸设为比默认值略大。最重要的部分是我们把它的角度（`r` 属性）设为指向玩家。一般来说，每当你想让某个东西获得从 `source` 到 `target` 的角度时，你应该这样做：

```lua
angle = math.atan2(target.y - source.y, target.x - source.x)
```

我们这里做的就是这件事。对象生成后会把自身朝向玩家并往那边移动。它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/LLdcFOF.gif" alt="教程配图">
</p>

如果你把这个和本节开头的 gif 比较，会发现看起来有点不同。那里的投射物有一段时间是慢慢转向玩家，而不是直接朝他出来。这用的是我们将来要加的追踪被动技能同一段代码，所以我留到后面再讲。

EnemyProjectile 对象会发生的一件事是：最终它会被塞满大量功能，好让它能服务于很多不同敌人的目的。不过所有这些功能会先在 Projectile 对象里实现，因为它会作为玩家的被动技能。比如，有个被动技能让投射物绕着玩家转。一旦我们实现了它，就可以把那段代码复制到 EnemyProjectile 对象，然后实现一个利用这个思路、让投射物绕它自己转的敌人。很多敌人都会以这种方式创建，所以那些留到我们给玩家实现被动技能时再作为练习。

目前我们就先保留这两个敌人（Rock 和 Shooter）以及现状的 EnemyProjectile 对象，继续做别的东西，但将来随着我们给游戏加入更多功能，会回来创建更多敌人。

<br>

##### EnemyProjectile/Shooter 练习

**114.** 实现 Projectile 和 EnemyProjectile 之间的碰撞事件。在 EnemyProjectile 类里，让它每当撞到 Projectile 类的对象时，两个对象的 `die` 函数都会被调用、两者都被销毁。

**115.** Shooter 类里 `direction` 属性这样的命名会不会让人困惑？如果会，可以改成什么名字？如果不会，为什么不困惑？

<br>

---

* ### [BYTEPATH on Steam](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [Tutorial files](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-07/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-09/)
