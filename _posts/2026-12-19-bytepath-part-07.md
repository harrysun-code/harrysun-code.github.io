---
title: 构建一款完整的游戏：BYTEPATH 教程：第 7 部分 - 玩家属性与攻击
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 8/16 部分：玩家属性与攻击）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 8/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

本篇教程我们专注于把玩家侧更多的基础玩法敲定。首先加上最基础的属性：弹药（ammo）、加速（boost）、HP 和技能点。这些属性会贯穿整个游戏，是玩家做一切事情所要用到的主要资源。之后我们专注于创建 Resource（资源）对象，也就是玩家可以拾取、里面含有刚才说的那些属性的对象。最后再给玩家加上攻击系统以及几种不同的攻击。

<br>

#### 绘制顺序

在进入本文主要部分之前，有个重要的东西我上一篇忘了提，那就是设置游戏的绘制顺序，现在补上。

绘制顺序决定哪些对象画在上面、哪些画在后面。比如现在当某件事发生时会画出一堆特效。如果这些特效画在玩家之类的其它对象后面，它们要么看不见，要么看起来不对。所以我们要确保特效永远画在所有东西之上，为此需要在对象之间定义某种绘制顺序。

我们的设置方式比较直接。在 `GameObject` 类里定义一个 `depth` 属性，所有实体初始都是 50。然后，在每个类的构造函数定义里，如果需要，我们可以自己为那类对象定义 `depth` 属性。思路是：depth 较高的对象画在前面，depth 较低的对象画在后面。所以比如我们想让所有特效画在其它一切之前，只要把它们的 `depth` 属性设成 75 左右即可。

```lua
function TickEffect:new(area, x, y, opts)
    TickEffect.super.new(self, area, x, y, opts)
    self.depth = 75

    ...
end
```

它内部的工作方式是：每一帧我们都根据每个对象的 `depth` 属性对 `game_objects` 列表排序：

```lua
function Area:draw()
    table.sort(self.game_objects, function(a, b) 
        return a.depth < b.depth
    end)

    for _, game_object in ipairs(self.game_objects) do game_object:draw() end
end
```

这里在绘制之前，我们简单地用 `table.sort` 根据实体的 `depth` 属性排序。depth 较低的实体被排到表的前面，因此先被绘制（在所有东西后面）；depth 较高的实体被排到表的后面，因此最后被绘制（在所有东西前面）。如果你试着给不同类型的对象设置不同的 depth 值，应该会看到效果很好。

不过这种方式有个小问题：有些对象会有相同的 depth，当这种情况发生时，根据 `game_objects` 表随时间排序的方式，可能会出现闪烁。闪烁之所以发生，是因为如果两个对象 depth 相同，某一帧某个对象可能被排在另一个前面，但另一帧又可能被排在它后面。这不太可能发生，但确实可能，我们应该加以防范。

一种解决办法是：在对象 depth 相同时定义另一个排序参数。这里我选择的另一个参数是对象的创建时间：

```lua
function Area:draw()
    table.sort(self.game_objects, function(a, b) 
        if a.depth == b.depth then return a.creation_time < b.creation_time
        else return a.depth < b.depth end
    end)

    for _, game_object in ipairs(self.game_objects) do game_object:draw() end
end
```

所以如果 depth 相等，那么较早创建的对象会较早绘制，较晚创建的会较晚绘制。这是个合理的方案，你测试一下会发现它同样有效！

<br>

##### 绘制顺序练习

**93.** 让 depth 较高的对象画在后面、depth 较低的对象画在前面。如果对象 depth 相同，则按创建时间排序：较早创建的最后绘制，较晚创建的最先绘制。

**94.** 在像下面 gif 里这种略带俯视的 2.5D 游戏中，要保证实体按合适顺序绘制，你要做的事之一是按它们的 `y` 位置排序。y 位置较高（意味着更靠近屏幕底部）的实体应该最后绘制，y 位置较低的应该先绘制。这种情况下排序函数该怎么写？

<p align="center">
<img src="https://i.imgur.com/fW3uRVp.gif" alt="教程配图">
</p>

<br>

#### 基础属性

现在我们开始搭建属性。第一个要处理的属性是 boost。它现在的工作方式是：玩家按上或下时飞船会根据按下的键获得不同速度。它应有的工作是：在这个基础功能之上，它还应是一种会随使用而消耗、不用时随时间回复的资源。要使用的具体数值和规则如下：

1.  玩家初始有 100 点 boost
2.  玩家 boost 时每秒消耗 50 点 boost
3.  任何时候每秒都会生成 10 点 boost
4.  每当 boost 到达 0，在再次使用前有 2 秒冷却
5.  只有在冷却结束且 boost 资源大于 0 时才能 boost

这些听起来有点复杂，其实不然。前三条只是数值规定，后两条是为了防止 boost 永无止境。资源到达 0 后会相当稳定地回复到 1，这可能导致你基本上能永远用 boost，所以必须加一个冷却来防止这种情况。

现在把它写成代码：

```lua
function Player:new(...)
    ...
    self.max_boost = 100
    self.boost = self.max_boost
end

function Player:update(dt)
    ...
    self.boost = math.min(self.boost + 10*dt, self.max_boost)
    ...
end
```

这样我们就处理了规则 1 和 3。我们让 `boost` 从 `max_boost`（也就是 100）开始，然后每秒给 `boost` 加 10，同时确保它不超过 `max_boost`。规则 2 也很容易实现，只要玩家 boost 时每秒减 50 即可：

```lua
function Player:update(dt)
    ...
    if input:down('up') then
    	self.boosting = true
    	self.max_v = 1.5*self.base_max_v
    	self.boost = self.boost - 50*dt
    end
  	if input:down('down') then
    	self.boosting = true
    	self.max_v = 0.5*self.base_max_v
    	self.boost = self.boost - 50*dt
    end
    ...
end
```

这段代码有一部分之前就在这里了，所以我们真正加的行只有 `self.boost -= 50*dt` 那些。现在检查规则 4，我们要确保 `boost` 到达 0 时启动一个 2 秒冷却，之后玩家才能再次 boost。这稍微复杂一些，因为涉及更多活动部件，但看起来像这样：

```lua
function Player:new(...)
    ...
    self.can_boost = true
    self.boost_timer = 0
    self.boost_cooldown = 2
end
```

首先引入 3 个变量。`can_boost` 用来表示何时可以 boost。默认设为 true，因为游戏开始时玩家应该能 boost。一旦 `boost` 到达 0 它会被设为 false，然后在 `boost_cooldown` 秒后重新设为 true。`boost_timer` 变量负责记录距 `boost` 到达 0 已经过了多久，如果这个变量超过 `boost_cooldown`，我们就把 `can_boost` 设为 true。

```lua
function Player:update(dt)
    ...
    self.boost = math.min(self.boost + 10*dt, self.max_boost)
    self.boost_timer = self.boost_timer + dt
    if self.boost_timer > self.boost_cooldown then self.can_boost = true end
    self.max_v = self.base_max_v
    self.boosting = false
    if input:down('up') and self.boost > 1 and self.can_boost then 
        self.boosting = true
        self.max_v = 1.5*self.base_max_v 
        self.boost = self.boost - 50*dt
        if self.boost <= 1 then
            self.boosting = false
            self.can_boost = false
            self.boost_timer = 0
        end
    end
    if input:down('down') and self.boost > 1 and self.can_boost then 
        self.boosting = true
        self.max_v = 0.5*self.base_max_v 
        self.boost = self.boost - 50*dt
        if self.boost <= 1 then
            self.boosting = false
            self.can_boost = false
            self.boost_timer = 0
        end
    end
    self.trail_color = skill_point_color 
    if self.boosting then self.trail_color = boost_color end
end
```

这看起来复杂，但它只是顺着我们想达成的目标写出来的。我们不是只用 `input:down` 检查某个键是否被按下，还额外确保 `boost` 大于 1（规则 5）且 `can_boost` 为 true（规则 5）。每当 `boost` 到达 0，我们把 `boosting` 和 `can_boost` 设为 false，然后把 `boost_timer` 重置为 0。由于 `boost_timer` 每帧加 `dt`，2 秒后它会把 `can_boost` 设为 true，我们就能再次 boost（规则 4）。

上面的代码也是 boost 机制现在完整状态下的样子。有一点要注意：你可能会觉得这看起来丑、没条理，或有一堆毛病。但这就是很多处理玩法某些方面的代码的样子。它是在同时遵循多条规则，而这些规则某种程度上必须在同一个地方被遵循。在我看来，习惯这样的代码很重要。

总之，在基础属性里，boost 是唯一逻辑比较复杂的。还有两个重要属性：弹药和 HP，但都简单得多。弹药会在玩家攻击时消耗、在玩法中拾取到资源时恢复；HP 会在玩家被击中时消耗、也在拾取到资源时恢复。现在我们可以像 boost 那样把它们加为基础属性：

```lua
function Player:new(...)
    ...
    self.max_hp = 100
    self.hp = self.max_hp

    self.max_ammo = 100
    self.ammo = self.max_ammo
end
```

<br>

#### 资源

我所说的资源是这样一些小对象：它们会影响我们刚讲过的某一个主要基础属性。游戏里总共会有 5 种这类对象，工作方式如下：

*   弹药资源给玩家恢复 5 点弹药，在敌人死亡时生成
*   Boost 资源给玩家恢复 25 点 boost，由 Director 随机生成
*   HP 资源给玩家恢复 25 点 HP，由 Director 随机生成
*   技能点资源给玩家增加 1 点技能点，由 Director 随机生成
*   攻击资源改变玩家当前的攻击，由 Director 随机生成

Director 是一段代码，负责处理敌人以及资源的生成。我这么叫它，是因为其它游戏（比如 L4D）这么叫，而且感觉挺贴切。因为我们还不会做那部分代码，现在先把每种资源的创建绑定到某个按键上，只为测试它能否工作。

<br>

##### 弹药资源

我们开始做弹药。最终效果应该是这样：

<p align="center">
<img src="https://i.imgur.com/wuHnRk2.gif" alt="教程配图">
</p>

那些绿色小矩形就是弹药资源。当玩家用身体撞到其中一个时，资源被销毁，玩家获得 5 点弹药。我们可以创建一个叫 `Ammo` 的新类，先做些定义：

```lua
function Ammo:new(...)
    ... 
    self.w, self.h = 8, 8
    self.collider = self.area.world:newRectangleCollider(self.x, self.y, self.w, self.h)
    self.collider:setObject(self)
    self.collider:setFixedRotation(false)
    self.r = random(0, 2*math.pi)
    self.v = random(10, 20)
    self.collider:setLinearVelocity(self.v*math.cos(self.r), self.v*math.sin(self.r))
    self.collider:applyAngularImpulse(random(-24, 24))
end

function Ammo:draw()
    love.graphics.setColor(ammo_color)
    pushRotate(self.x, self.y, self.collider:getAngle())
    draft:rhombus(self.x, self.y, self.w, self.h, 'line')
    love.graphics.pop()
    love.graphics.setColor(default_color)
end
```

弹药资源会是一些物理矩形，以某个随机且较小的速度和旋转开始，初始值由 `setLinearVelocity` 和 `applyAngularImpulse` 设置。这个对象还用 [`draft`](https://github.com/pelevesque/draft) 库来绘制。这是个很小的库，能让你比自己动手更轻松地画出各种形状。对于这个例子，你想把它画成矩形也行，但我选择用它。我也会假定你已经能自己安装这个库、并阅读文档搞清它能做什么、不能做什么。另外，我们还通过在 `pushRotate` 里使用 [`getAngle`](https://love2d.org/wiki/Body:getAngle) 的结果，把物理对象的旋转也考虑进去了。

要测试这一切，我们可以把创建这样一个对象绑定到某个键：

```lua
function Stage:new()
    ...
    input:bind('p', function() 
        self.area:addGameObject('Ammo', random(0, gw), random(0, gh)) 
    end)
end
```

如果你现在运行游戏、多按几次 p，应该会看到这些对象生成出来并四处移动/旋转。

接下来我们要做的是创建玩家和资源之间的碰撞交互。这种交互对所有资源都成立，而且基本都一样。我们要做的第一件事是确保能捕获玩家物理对象与弹药物理对象碰撞的事件。最简单的办法是使用 [`碰撞类`](https://github.com/SSYGEA/windfield#create-collision-classes)。首先我们可以为已经存在的对象定义 3 个碰撞类：Player、投射物和资源。

```lua
function Stage:new()
    ...
    self.area = Area(self)
    self.area:addPhysicsWorld()
    self.area.world:addCollisionClass('Player')
    self.area.world:addCollisionClass('Projectile')
    self.area.world:addCollisionClass('Collectable')
    ...
end
```

然后在各自的文件里（Player、Projectile 和 Ammo），我们可以用 [`setCollisionClass`](https://github.com/SSYGEA/windfield#setcollisionclasscollision_class_name) 设置 collider 的碰撞类（其它文件重复下面的代码）：

```lua
function Player:new(...)
    ...
    self.collider:setCollisionClass('Player')
    ...
end
```

这本身不会改变什么，但它给了我们一个基础，用来工作并捕获物理对象之间的碰撞事件。比如，如果我们把 `Collectable` 碰撞类改成忽略 `Player`，像这样：

```lua
self.area.world:addCollisionClass('Collectable', {ignores = {'Player'}})
```

那么再运行游戏时你会注意到玩家现在物理上会忽略弹药资源对象。这不是我们最终想做的，但它很好地示范了用碰撞类能做什么。我们实际想让这 3 个碰撞类遵循的规则如下：

1.  Projectile 忽略 Projectile
2.  Collectable 忽略 Collectable
3.  Collectable 忽略 Projectile
4.  Player 与 Collectable 产生碰撞事件

规则 1、2、3 可以通过对 `addCollisionClass` 调用做小改动来满足：

```lua
function Stage:new()
    ...
    self.area.world:addCollisionClass('Player')
    self.area.world:addCollisionClass('Projectile', {ignores = {'Projectile'}})
    self.area.world:addCollisionClass('Collectable', {ignores = {'Collectable', 'Projectile'}})
    ...
end
```

要注意的是，碰撞类声明的顺序很重要。比如如果我们交换 Projectile 和 Collectable 声明的顺序，就会出一个 bug，因为 Collectable 碰撞类引用了 Projectile 碰撞类，但那时 Projectile 碰撞类还没定义，于是出错。

规则 4 可以通过使用 [`enter`](https://github.com/SSYGEA/windfield#enterother_collision_class_name) 调用来满足：

```lua
function Player:update(dt)
    ...
    if self.collider:enter('Collectable') then
        print(1)
    end
end
```

如果你运行这个，会看到每次玩家撞到弹药资源时控制台都会打印 1。

我们需要给 `Ammo` 类加的另一个行为是：它需要稍微朝玩家移动。一个简单的办法是给它加上 [Seek Behavior（寻找行为）](https://gamedevelopment.tutsplus.com/tutorials/understanding-steering-behaviors-seek--gamedev-849)。我的寻找行为版本基于《[Programming Game AI by Example](https://www.ai-junkie.com/books/toc_pgaibe.html)》一书，里面关于转向行为的章节写得非常好。我不打算详细解释它，因为老实说我不记得它是怎么工作的了，所以我就假定你好奇的话会自己搞明白 :D

```lua
function Ammo:update(dt)
    ...
    local target = current_room.player
    if target then
        local projectile_heading = Vector(self.collider:getLinearVelocity()):normalized()
        local angle = math.atan2(target.y - self.y, target.x - self.x)
        local to_target_heading = Vector(math.cos(angle), math.sin(angle)):normalized()
        local final_heading = (projectile_heading + 0.1*to_target_heading):normalized()
        self.collider:setLinearVelocity(self.v*final_heading.x, self.v*final_heading.y)
    else self.collider:setLinearVelocity(self.v*math.cos(self.r), self.v*math.sin(self.r)) end
end
```

所以这里弹药资源如果有 `target` 就会朝它前进，否则就继续朝最初设定的方向移动。`target` 包含一个指向玩家的引用，它是在 `Stage` 里这样设置的：

```lua
function Stage:new()
    ...
    self.player = self.area:addGameObject('Player', gw/2, gh/2)
end
```

最后，唯一剩下的事就是弹药资源被收集时发生什么。从上面的 gif 你能看到播放了一个小特效（类似投射物死亡时的那种），还有一些粒子，然后玩家还得到 +5 弹药。

先从特效开始。这个特效和 `ProjectileDeathEffect` 对象的逻辑完全一样：先白色闪一下，然后特效真正的颜色出现。这里唯一的区别是我们要画一个菱形而不是方块，也就是画弹药资源本身用的那个形状。我把这个新对象叫 `AmmoEffect`，不详细讲了，因为它和 `ProjectileDeathEffect` 一样。不过调用它的方式像这样：

```lua
function Ammo:die()
    self.dead = true
    self.area:addGameObject('AmmoEffect', self.x, self.y, 
    {color = ammo_color, w = self.w, h = self.h})
    for i = 1, love.math.random(4, 8) do 
    	self.area:addGameObject('ExplodeParticle', self.x, self.y, {s = 3, color = ammo_color}) 
    end
end
```

这里我们创建一个 `AmmoEffect` 对象，然后创建 4 到 8 个 `ExplodeParticle` 对象，后者我们之前做玩家死亡特效时用过。Ammo 对象上的 `die` 函数会在它与玩家碰撞时被调用：

```lua
function Player:update(dt)
    ...
    if self.collider:enter('Collectable') then
        local collision_data = self.collider:getEnterCollisionData('Collectable')
        local object = collision_data.collider:getObject()
        if object:is(Ammo) then
            object:die()
        end
    end
end
```

这里首先我们用 [`getEnterCollisionData`](https://github.com/SSYGEA/windfield#getentercollisiondataother_collision_class_name) 获取指定标签最近一次进入碰撞事件所产生的碰撞数据。之后我们用 [`getObject`](https://github.com/SSYGEN/windfield#getobject) 访问附着在这次碰撞事件所涉 collider 上的对象，它可能是 Collectable 碰撞类的任何对象。这个例子里我们只需考虑 Ammo 对象，但如果还有其它对象，这里就是我们放置区分它们的代码的地方。我们确实这么做了：为了确认从 `getObject` 得到的对象确实是 `Ammo` 类的，我们用了 classic 的 [`is`](https://github.com/rxi/classic#checking-an-objects-type) 函数。如果它确实是 Ammo 类的对象，我们就调用它的 `die` 函数。所有这些看起来像这样：

<p align="center">
<img src="https://i.imgur.com/vpvdKSy.gif" alt="教程配图">
</p>

我们忘了做的最后一件事，是每次收集弹药资源时真正给玩家加 +5 弹药。为此我们定义一个 `addAmmo` 函数，它简单地把一定数量加到 `ammo` 变量上，并检查不超过 `max_ammo`：

```lua
function Player:addAmmo(amount)
    self.ammo = math.min(self.ammo + amount, self.max_ammo)
end
```

然后我们只要在刚加的碰撞代码里 `object:die()` 之后调用它即可。

<br>

##### Boost 资源

现在做 boost。最终效果应该像这样：

<p align="center">
<img src="https://i.imgur.com/x1lB1Yc.gif" alt="教程配图">
</p>

如你所见，思路几乎和弹药资源一样，只不过 boost 资源的移动稍有不同、外观不太一样，收集时发生的视觉效果也不同。

先从基础开始。除弹药之外的每种资源，都会在屏幕左侧或右侧生成，然后以非常慢的速度沿直线移向另一边。敌人也一样。这给玩家足够的时间，如果想拾取就有时间朝资源移动。

`Boost` 类的基础初始设置和 `Ammo` 差不多，看起来像这样：

```lua
function Boost:new(...)
    ...

    local direction = table.random({-1, 1})
    self.x = gw/2 + direction*(gw/2 + 48)
    self.y = random(48, gh - 48)

    self.w, self.h = 12, 12
    self.collider = self.area.world:newRectangleCollider(self.x, self.y, self.w, self.h)
    self.collider:setObject(self)
    self.collider:setCollisionClass('Collectable')
    self.collider:setFixedRotation(false)
    self.v = -direction*random(20, 40)
    self.collider:setLinearVelocity(self.v, 0)
    self.collider:applyAngularImpulse(random(-24, 24))
end

function Boost:update(dt)
    ...

    self.collider:setLinearVelocity(self.v, 0) 
end
```

不过有几处不同。构造函数里前三行是选取这个对象的初始位置。`table.random` 函数在 `utils.lua` 里定义如下：

```lua
function table.random(t)
    return t[love.math.random(1, #t)]
end
```

如你所见，它所做的就是从一张表里随机选一个元素。这里我们要么选 -1 要么选 1，表示对象生成时朝哪个方向。如果选到 -1，对象生成在屏幕左侧；选到 1 则生成在右侧。更确切地说，选中的位置会是 `-48` 或 `gw+48`，也就是稍微在屏幕外但离边缘足够近。

之后我们基本像 Ammo 一样定义对象，同样只在速度上有几处不同。如果对象生成在右边，我们想让它往左走；生成在左边则往右走。所以它的速度设为 20 到 40 之间的随机值，还要乘以 `-direction`，因为如果对象在右边，`direction` 是 1，想让它往左移动，速度就必须为负（另一边反过来）。对象的速度总是把 `v` 设在 x 分量、y 分量设为 0。我们希望对象无论怎样都保持沿水平线移动，把 y 速度设为 0 就能做到。

最后一个主要不同是它的绘制方式：

```lua
function Boost:draw()
    love.graphics.setColor(boost_color)
    pushRotate(self.x, self.y, self.collider:getAngle())
    draft:rhombus(self.x, self.y, 1.5*self.w, 1.5*self.h, 'line')
    draft:rhombus(self.x, self.y, 0.5*self.w, 0.5*self.h, 'fill')
    love.graphics.pop()
    love.graphics.setColor(default_color)
end
```

这里不是只画一个菱形，而是画内外两个，用来当作某种轮廓。显然你可以用任何方式画这些对象，但这是我个人的选择。

现在讲特效。这里用到两个特效：一个类似 `AmmoEffect`（不过稍微复杂些），另一个用于 `+BOOST` 文字。我们先从类似 AmmoEffect 的那个开始，叫它 `BoostEffect`。

这个特效有两部分：带白色闪光的中心，以及消失前的闪烁效果。中心的工作方式和 `AmmoEffect` 一样，唯一区别是每个阶段的时间不同：第一阶段从 0.1 改成 0.2，第二阶段从 0.15 改成 0.35：

```lua
function BoostEffect:new(...)
    ...
    self.current_color = default_color
    self.timer:after(0.2, function() 
        self.current_color = self.color 
        self.timer:after(0.35, function()
            self.dead = true
        end)
    end)
end
```

效果的另一部分是它死前的闪烁。这可以通过创建一个叫 `visible` 的变量来实现：设为 true 时绘制特效，设为 false 时不绘制。非常快速地在 false 和 true 之间切换这个变量，就能得到想要的效果：

```lua
function BoostEffect:new(...)
    ...
    self.visible = true
    self.timer:after(0.2, function()
        self.timer:every(0.05, function() self.visible = not self.visible end, 6)
        self.timer:after(0.35, function() self.visible = true end)
    end)
end
```

这里我们用 `every` 调用在可见与不可见之间切换 6 次，每次间隔 0.05 秒，结束后把它设为可见。反正特效会在 0.55 秒后死亡（因为设置当前颜色时我们在 0.55 秒后把 `dead` 设为 true），所以最后设成可见并不是特别重要。总之，然后我们可以这样画它：

```lua
function BoostEffect:draw()
    if not self.visible then return end

    love.graphics.setColor(self.current_color)
    draft:rhombus(self.x, self.y, 1.34*self.w, 1.34*self.h, 'fill')
    draft:rhombus(self.x, self.y, 2*self.w, 2*self.h, 'line')
    love.graphics.setColor(default_color)
end
```

我们只是以不同尺寸画内外两个菱形。确切的数字（1.34、2）基本是靠试错、根据什么最好看来得出的。

这个特效最后要做的是让外菱形的轮廓在对象生命周期内扩张。我们可以这样做：

```lua
function BoostEffect:new(...)
    ...
    self.sx, self.sy = 1, 1
    self.timer:tween(0.35, self, {sx = 2, sy = 2}, 'in-out-cubic')
end
```

然后像这样更新 draw 函数：

```lua
function BoostEffect:draw()
    ...
    draft:rhombus(self.x, self.y, self.sx*2*self.w, self.sy*2*self.h, 'line')
    ...
end
```

这样 `sx` 和 `sy` 变量会在 0.35 秒内增长到 2，意味着轮廓菱形也在这 0.35 秒内增长到之前的两倍。最终结果像这样（我假定你已经像弹药资源那样，把这个对象的 `die` 函数和与玩家的碰撞事件关联起来了）：

<p align="center">
<img src="https://i.imgur.com/txA1K9r.gif" alt="教程配图">
</p>

---

现在讲效果的另一部分，也就是那串花哨的文字。这个文字特效几乎在整个游戏里到处都会用到，所以我们确保把它做对。再看一下效果的样子：

<p align="center">
<img src="https://i.imgur.com/x1lB1Yc.gif" alt="教程配图">
</p>

先把这个效果拆成几个部分。首先要注意的是，它一开始只是把一串字符串画到屏幕上，但接近尾声时开始像 `BoostEffect` 对象那样闪烁。那部分闪烁用到的逻辑和 BoostEffect 完全一样，所以那部分我们已经有了。

不过还会发生的是：字符串里的字母开始随机变成其它字母，每个字符的背景也会随机变色。这说明这个效果在内部是逐字符处理，而不是操作单个字符串，这大概意味着我们得做类似这样的事：把所有字符保存在一张 `characters` 表里，对这张表进行操作，然后把表里每个字符连同它所有的修改和效果画到屏幕上。

所以带着这个思路，我们可以定义 `InfoText` 类的基础。调用它的方式像这样：

```lua
function Boost:die()
    ...
    self.area:addGameObject('InfoText', self.x, self.y, {text = '+BOOST', color = boost_color})
end
```

这样 `text` 属性就包含我们的字符串。然后类的基础定义可以像这样：

```lua
function InfoText:new(...)
    ...
    self.depth = 80
  	
    self.characters = {}
    for i = 1, #self.text do table.insert(self.characters, self.text:utf8sub(i, i)) end
end
```

这里我们只是定义这个对象的 depth 为 80（比所有其它对象都高，所以画在所有东西前面），然后把初始字符串按字符拆到一张表里。我们用一个 [`utf8`](https://gist.github.com/markandgo/5776124) 库来做这件事。总的来说，用支持各种字符的库来操作字符串是个好主意，对这个对象来说尤其重要，我们很快会看到原因。

总之，这些字符的绘制也应该逐个进行，因为如前所述，每个字符都有自己的、可以随机变化的背景，所以很可能我们要逐个画每个字符。

逐个绘制字符所用的逻辑，基本上是遍历字符表，把每个字符画在这样一个 x 位置上：它是它之前所有字符宽度的总和。比如，画 `+BOOST` 里第一个 `O`，就是画在类似 `initial_x_position + widthOf('+B')` 的位置。这里的问题是得到 `+B` 的宽度取决于所用字体，因为我们要用 [`Font:getWidth`](https://love2d.org/wiki/Font:getWidth) 函数，而现在我们还没设置任何字体。不过这很容易解决！

这个效果使用的字体是 [Daniel Linssen 的 m5x7](https://managore.itch.io/m5x7)。我们可以把这个字体放到 `resources/fonts` 文件夹里再加载它。加载所需的代码留作练习，因为它和 `objects` 文件夹里加载类定义的代码有点类似（练习 14）。加载过程结束后，我们应该有一个叫 `fonts` 的全局表，里面以 `fontname_fontsize` 的格式保存所有已加载字体。这里我们用 `m5x7_16`：

```lua
function InfoText:new(...)
    ...
    self.font = fonts.m5x7_16
    ...
end
```

绘制代码看起来像这样：

```lua
function InfoText:draw()
    love.graphics.setFont(self.font)
    for i = 1, #self.characters do
        local width = 0
        if i > 1 then
            for j = 1, i-1 do
                width = width + self.font:getWidth(self.characters[j])
            end
        end

        love.graphics.setColor(self.color)
        love.graphics.print(self.characters[i], self.x + width, self.y, 
      	0, 1, 1, 0, self.font:getHeight()/2)
    end
    love.graphics.setColor(default_color)
end
```

首先我们用 [`love.graphics.setFont`](https://love2d.org/wiki/love.graphics.setFont) 设置接下来的绘制操作要用的字体。之后我们遍历每个字符并绘制它。但首先要算出它的 x 位置，也就是它之前所有字符宽度的总和。那个在变量 `width` 上累加的内循环做的就是这件事：它从 1（字符串开头）走到 i-1（当前字符之前的那个），把每个字符的宽度加到最终的总 `width` 上。之后我们用 [`love.graphics.print`](https://love2d.org/wiki/love.graphics.print) 把每个单独的字符画在合适的位置上。我们还把每个字符向上偏移字体高度的一半（让字符以我们定义的 y 位置为中心）。

如果现在测试这一切，看起来像这样：

<p align="center">
<img src="https://i.imgur.com/LqK4wmQ.gif" alt="教程配图">
</p>

看起来差不多对了！

现在我们可以让文字在消失前稍微闪烁一下。这用和 BoostEffect 对象一样的逻辑，所以基本可以照搬：

```lua
function InfoText:new(...)
    ...
    self.visible = true
    self.timer:after(0.70, function()
        self.timer:every(0.05, function() self.visible = not self.visible end, 6)
        self.timer:after(0.35, function() self.visible = true end)
    end)
    self.timer:after(1.10, function() self.dead = true end)
end
```

如果你运行这个，应该会看到文字先正常保持一会儿，然后开始闪烁，接着消失。

现在是难的部分：让每个字符随机变化，同时它的前景色和背景色也变化。这种变化大约在字符开始闪烁的同一时间开始，所以我们把这段代码放在上面定义的那个 0.7 秒 `after` 调用里。做法是：每 0.035 秒运行一个过程，它有机会把某个字符改成另一个随机字符。看起来像这样：

```lua
self.timer:after(0.70, function()
    ...
    self.timer:every(0.035, function()
    	for i, character in ipairs(self.characters) do
            if love.math.random(1, 20) <= 1 then
            	-- change character
            else
            	-- leave character as it is
            end
       	end
    end)
end)
```

所以每 0.035 秒，每个字符有 5% 的概率被改成别的东西。我们可以通过加一个叫 `random_characters` 的变量来补全：它是个字符串，包含某个字符可能变成的所有字符，然后当需要改变字符时，从这个字符串里随机选一个：

```lua
self.timer:after(0.70, function()
    ...
    self.timer:every(0.035, function()
        local random_characters = '0123456789!@#$%¨&*()-=+[]^~/;?><.,|abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWYXZ'
    	for i, character in ipairs(self.characters) do
            if love.math.random(1, 20) <= 1 then
            	local r = love.math.random(1, #random_characters)
                self.characters[i] = random_characters:utf8sub(r, r)
            else
                self.characters[i] = character
            end
       	end
    end)
end)
```

如果你现在运行它，应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/eZiBDnz.gif" alt="教程配图">
</p>

我们可以用这里同样的逻辑来改变字符的颜色以及它们的背景色。为此我们定义两张表：`background_colors` 和 `foreground_colors`。每张表大小和 `characters` 表一样，只保存每个字符的背景色和前景色。如果某个字符在这些表里没有设置颜色，那么前景色默认用默认前景色（`boost_color`），背景默认透明。

```lua
function InfoText:new(...)
    ...
    self.background_colors = {}
    self.foreground_colors = {}
end

function InfoText:draw()
    ...
    for i = 1, #self.characters do
    	...
    	if self.background_colors[i] then
      	    love.graphics.setColor(self.background_colors[i])
      	    love.graphics.rectangle('fill', self.x + width, self.y - self.font:getHeight()/2,
      	    self.font:getWidth(self.characters[i]), self.font:getHeight())
      	end
    	love.graphics.setColor(self.foreground_colors[i] or self.color or default_color)
    	love.graphics.print(self.characters[i], self.x + width, self.y, 
      	0, 1, 1, 0, self.font:getHeight()/2)
    end
end
```

对于背景色，如果 `background_colors[i]`（当前字符的背景色）定义了，我们就简单地在合适位置画一个当前字符大小的矩形。至于前景色，我们直接用 `setColor` 设置绘制当前字符所用的颜色。如果 `foreground_colors[i]` 没定义，就默认是 `self.color`，对这个对象来说它应该始终是 `boost_color`，因为我们从 Boost 对象调用它时传的就是这个。但如果 `self.color` 也没定义，就默认成白色（`default_color`）。这段代码本身不会真的做什么，因为我们还没在 `background_colors` 或 `foreground_colors` 表里定义任何值。

为此我们可以用和随机改字符一样的逻辑：

```lua
self.timer:after(0.70, function()
    ...
    self.timer:every(0.035, function()
    	for i, character in ipairs(self.characters) do
            ...
            if love.math.random(1, 10) <= 1 then
                -- change background color
            else
                -- set background color to transparent
            end
          
            if love.math.random(1, 10) <= 2 then
                -- change foreground color
            else
                -- set foreground color to boost_color
            end
       	end
    end)
end)
```

改变字符颜色的代码要在一组颜色里挑选。我们全局定义了 6 种颜色，可以把它们全放进一张表，然后用 `table.random` 随机选。我们要做的是这样，但还在此基础上再定义 6 种颜色，它们是原来 6 种的反色。比如你原来的颜色是 `232, 48, 192`，我们可以把它的反色定义成 `255-232, 255-48, 255-192`。

```lua
function InfoText:new(...)
    ...
    local default_colors = {default_color, hp_color, ammo_color, boost_color, skill_point_color}
    local negative_colors = {
        {255-default_color[1], 255-default_color[2], 255-default_color[3]}, 
        {255-hp_color[1], 255-hp_color[2], 255-hp_color[3]}, 
        {255-ammo_color[1], 255-ammo_color[2], 255-ammo_color[3]}, 
        {255-boost_color[1], 255-boost_color[2], 255-boost_color[3]}, 
        {255-skill_point_color[1], 255-skill_point_color[2], 255-skill_point_color[3]}
    }
    self.all_colors = fn.append(default_colors, negative_colors)
    ...
end
```

这里我们定义两张包含各颜色合适值的表，然后用 [`append`](https://github.com/Yonaba/Moses/blob/master/doc/tutorial.md#append-array-other) 函数把它们拼在一起。现在我们可以写类似 `table.random(self.all_colors)` 这样的话，从那两张表里定义的 10 种颜色里随机取一种，也就是说我们可以这样做：

```lua
self.timer:after(0.70, function()
    ...
    self.timer:every(0.035, function()
    	for i, character in ipairs(self.characters) do
            ...
            if love.math.random(1, 10) <= 1 then
                self.background_colors[i] = table.random(self.all_colors)
            else
                self.background_colors[i] = nil
            end
          
            if love.math.random(1, 10) <= 2 then
                self.foreground_colors[i] = table.random(self.all_colors)
            else
                self.background_colors[i] = nil
            end
       	end
    end)
end)
```

如果你现在运行游戏，应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/bwjK7QH.gif" alt="教程配图">
</p>

就这样。后面我们还会继续改进它（在练习里也会），但目前这样够了。最后我们要做的事是确保每次收集 boost 资源时真正给玩家加 +25 boost。这和弹药资源的做法完全一样，所以我跳过。

<br>

##### 资源练习

**95.** 让 Projectile 碰撞类忽略 Player 碰撞类。

**96.** 修改 `addAmmo` 函数，让它支持加负值，并且不让 `ammo` 属性低于 0。对 `addBoost` 和 `addHP` 函数做同样的事（加 HP 资源是下面定义的练习）。

**97.** 承接上一题，在同一个函数里处理正值和负值更好，还是分成 `addResource` 和 `removeResource` 函数更好？

**98.** 在 `InfoText` 对象里，把字符被改变的概率改成 20%，前景色被改变的概率改成 5%，背景色被改变的概率改成 30%。

**99.** 把 `default_colors`、`negative_colors` 和 `all_colors` 表定义成全局的，而不是在 `InfoText` 里定义成局部的。

**100.** 把 `InfoText` 对象的位置随机化，让它的 x 分量生成在 `-self.w` 到 `self.w` 之间，y 分量在 `-self.h` 到 `self.h` 之间。`w` 和 `h` 属性指的是生成 InfoText 的 Boost 对象的。

**101.** 假设有下面这个函数：

```lua
function Area:getAllGameObjectsThat(filter)
    local out = {}
    for _, game_object in pairs(self.game_objects) do
        if filter(game_object) then
            table.insert(out, game_object)
        end
    end
    return out
end
```

它返回 Area 里所有通过某个过滤函数的游戏对象。然后假设它在 InfoText 的构造函数里被这样调用：

```lua
function InfoText:new(...)
    ...
    local all_info_texts = self.area:getAllGameObjectsThat(function(o) 
        if o:is(InfoText) and o.id ~= self.id then 
            return true 
        end 
    end)
end
```

它返回所有存在且存活、并且不是它自己的 InfoText 对象。现在要让这个 InfoText 对象在视觉上不与任何其它 InfoText 对象重叠，也就是说，它不和另一个对象占据屏幕上的同一块地方、导致文字不可读。只要能达成目标，你想怎么做都行。

**102. (CONTENT)** 加上 HP 资源及其全部功能和视觉效果。它用的逻辑和 Boost 资源完全一样，只不过改成给 HP 加 +25。资源和特效看起来像这样：

<p align="center">
<img src="https://i.imgur.com/0p9d6Fi.gif" alt="教程配图">
</p>

**103. (CONTENT)** 加上 SP 资源及其全部功能和视觉效果。它用的逻辑和 Boost 资源完全一样，只不过改成给 SP 加 +1。SP 资源现在也应该定义成全局变量，而不是 Player 对象内部的。资源和特效看起来像这样：

<p align="center">
<img src="https://i.imgur.com/FOXsHrG.gif" alt="教程配图">
</p>

<br>

#### 攻击

好了，现在讲攻击。在做任何事之前，第一件我们要做的是改变投射物的绘制方式。现在它们被画成圆形，但我们想要线。可以这样实现：

```lua
function Projectile:draw()
    love.graphics.setColor(default_color)

    pushRotate(self.x, self.y, Vector(self.collider:getLinearVelocity()):angle()) 
    love.graphics.setLineWidth(self.s - self.s/4)
    love.graphics.line(self.x - 2*self.s, self.y, self.x, self.y)
    love.graphics.line(self.x, self.y, self.x + 2*self.s, self.y)
    love.graphics.setLineWidth(1)
    love.graphics.pop()
end
```

在 `pushRotate` 函数里我们使用投射物的速度，这样就能把它旋转到它移动的角度。在里面我们用 [`love.graphics.setLineWidth`](https://love2d.org/wiki/love.graphics.setLineWidth) 把它设成一个和 `s` 属性成比例但稍小的值。这意味着 `s` 更大的投射物一般会更粗。然后我们用 [`love.graphics.line`](https://love2d.org/wiki/love.graphics.line) 画投射物，重要的是，我们画一条从 `-2*self.s` 到中心的线，再画一条从中心到 `2*self.s` 的线。我们这么做是因为每次攻击会有不同的颜色，而我们要做的是只改其中一条线的颜色、不改另一条。比如，如果我们这样做：

```lua
function Projectile:draw()
    love.graphics.setColor(default_color)

    pushRotate(self.x, self.y, Vector(self.collider:getLinearVelocity()):angle()) 
    love.graphics.setLineWidth(self.s - self.s/4)
    love.graphics.line(self.x - 2*self.s, self.y, self.x, self.y)
    love.graphics.setColor(hp_color) -- change half the projectile line to another color
    love.graphics.line(self.x, self.y, self.x + 2*self.s, self.y)
    love.graphics.setLineWidth(1)
    love.graphics.pop()
end
```

看起来会像这样：

<p align="center">
<img src="https://i.imgur.com/ReHAVBN.gif" alt="教程配图">
</p>

这样我们就能让每次攻击都有自己的颜色，帮助玩家更好地理解屏幕上发生的事。

---

游戏最终会有 16 种攻击，但现在只讲其中几种。攻击系统的工作方式非常简单，规则如下：

1.  攻击（除了 Neutral）每次射击都消耗弹药；
2.  当弹药降到 0，当前攻击变为 Neutral；
3.  新的攻击可以通过随机生成的资源获得；
4.  获得新攻击时，移除当前攻击并把弹药完全回满；
5.  每种攻击消耗不同数量的弹药，并具有不同属性。

我们要做的第一件事是定义一张表，保存每种攻击的信息，比如它们的冷却、弹药消耗和颜色。我们把它定义在 `globals.lua` 里，现在看起来像这样：

```lua
attacks = {
    ['Neutral'] = {cooldown = 0.24, ammo = 0, abbreviation = 'N', color = default_color},
}
```

我们已经定义的普通攻击叫 `Neutral`，它只是拥有目前游戏里那个攻击的属性。现在我们可以定义一个叫 `setAttack` 的函数，用来从一种攻击切换到另一种，并使用这张全局攻击表：

```lua
function Player:setAttack(attack)
    self.attack = attack
    self.shoot_cooldown = attacks[attack].cooldown
    self.ammo = self.max_ammo
end
```

然后我们可以这样调用它：

```lua
function Player:new(...)
    ...
    self:setAttack('Neutral')
    ...
end
```

这里我们只是改了一个叫 `attack` 的属性，它包含当前攻击的名字。这个属性会在 `shoot` 函数里用来检查当前激活的是哪种攻击、以及该如何进行投射物的创建。

我们还改了一个叫 `shoot_cooldown` 的属性。这是个我们还没创建的属性，但和 `boost_timer`、`boost_cooldown` 属性的工作方式类似，它们用来控制某件事多久能发生一次，在这里就是攻击多久发生一次。我们会移除这一行：

```lua
function Player:new(...)
    ...
    self.timer:every(0.24, function() self:shoot() end)
    ...
end
```

改为像这样手动控制攻击的计时：

```lua
function Player:new(...)
    ...
    self.shoot_timer = 0
    self.shoot_cooldown = 0.24
    ...
end

function Player:update(dt)
    ...
    self.shoot_timer = self.shoot_timer + dt
    if self.shoot_timer > self.shoot_cooldown then
        self.shoot_timer = 0
        self:shoot()
    end
    ...
end
```

最后，在 `setAttack` 函数末尾我们还回复弹药资源。这样我们就处理了规则 4。接下来我们可以稍微改一下 `shoot` 函数，开始考虑到存在不同攻击这个事实：

```lua
function Player:shoot()
    local d = 1.2*self.w
    self.area:addGameObject('ShootEffect', 
    self.x + d*math.cos(self.r), self.y + d*math.sin(self.r), {player = self, d = d})

    if self.attack == 'Neutral' then
        self.area:addGameObject('Projectile', 
      	self.x + 1.5*d*math.cos(self.r), self.y + 1.5*d*math.sin(self.r), {r = self.r})
    end
end
```

在发射投射物之前，我们用 `if self.attack == 'Neutral'` 条件检查当前攻击。这个函数会随着我们添加全部 16 种攻击、基于这样一条大的条件链不断变长。

---

那么开始加一个真正的攻击看看是什么样。我们要加的攻击叫 `Double`，看起来像这样：

<p align="center">
<img src="https://i.imgur.com/zyae7SS.gif" alt="教程配图">
</p>

如你所见它一次射出 2 发有角度的投射物，而不是 1 发。首先我们要把这个攻击的描述加到全局攻击表里。这个攻击冷却 0.32、消耗 2 点弹药、颜色是 `ammo_color`（这些数值是通过试错得出的）：

```lua
attacks = {
    ...
    ['Double'] = {cooldown = 0.32, ammo = 2, abbreviation = '2', color = ammo_color},
}
```

现在我们可以把它也加到 `shoot` 函数里：

```lua
function Player:shoot()
    ...
    elseif self.attack == 'Double' then
        self.ammo = self.ammo - attacks[self.attack].ammo
        self.area:addGameObject('Projectile', 
    	self.x + 1.5*d*math.cos(self.r + math.pi/12), 
    	self.y + 1.5*d*math.sin(self.r + math.pi/12), 
    	{r = self.r + math.pi/12, attack = self.attack})
        
        self.area:addGameObject('Projectile', 
    	self.x + 1.5*d*math.cos(self.r - math.pi/12),
    	self.y + 1.5*d*math.sin(self.r - math.pi/12), 
    	{r = self.r - math.pi/12, attack = self.attack})
    end
end
```

这里我们创建了两个投射物而不是一个，每个都以 math.pi/12 弧度（也就是 15 度）的角度偏移指向。我们还让投射物接收 `attack` 属性作为攻击的名字。对每种投射物类型我们都会这么做，因为它能帮我们识别这个投射物属于哪种攻击。这有助于设置它合适的颜色，以及在必要时改变它的行为。Projectile 对象现在看起来像这样：

```lua
function Projectile:new(...)
    ...
    self.color = attacks[self.attack].color
    ...
end

function Projectile:draw()
    pushRotate(self.x, self.y, Vector(self.collider:getLinearVelocity()):angle()) 
    love.graphics.setLineWidth(self.s - self.s/4)
    love.graphics.setColor(self.color)
    love.graphics.line(self.x - 2*self.s, self.y, self.x, self.y)
    love.graphics.setColor(default_color)
    love.graphics.line(self.x, self.y, self.x + 2*self.s, self.y)
    love.graphics.setLineWidth(1)
    love.graphics.pop()
end
```

在构造函数里我们把 `color` 设为全局 `attacks` 表里为这个攻击定义的颜色。然后在 draw 函数里我们把线的一部分用 `color` 属性作颜色来画，另一部分用 `default_color`。对大多数投射物类型来说这个绘制设置都成立。

我们忘了做的最后一件事是让这个攻击遵守规则 1，也就是忘了加让它消耗应消耗弹药量的代码。这很好修：

```lua
function Player:shoot()
    ...
    elseif self.attack == 'Double' then
        self.ammo = self.ammo - attacks[self.attack].ammo
        ...
    end
end
```

这样规则 1（对 Double 攻击而言）就被遵守了。我们还可以加上让规则 2 成立的代码，也就是当 `ammo` 降到 0 时把当前攻击改成 `Neutral`：

```lua
function Player:shoot()
    ...
    if self.ammo <= 0 then 
        self:setAttack('Neutral')
        self.ammo = self.max_ammo
    end
end
```

这必须放在 `shoot` 函数的末尾，因为我们不想让玩家弹药归零后还能多射一次。

如果你做完这一切并运行，应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/DAFq6Jj.gif" alt="教程配图">
</p>

<br>

##### 攻击练习

**104. (CONTENT)** 实现 `Triple` 攻击。它在攻击表里的定义如下：

```lua
attacks['Triple'] = {cooldown = 0.32, ammo = 3, abbreviation = '3', color = boost_color}
```

攻击本身看起来像这样：

<p align="center">
<img src="https://i.imgur.com/9fkhTh8.gif" alt="教程配图">
</p>

投射物的角度和 `Double` 完全一样，只是中间还多生成一发投射物（角度与 `Neutral` 投射物相同）。按照做 Double 攻击的同样步骤创建这个攻击。

**105. (CONTENT)** 实现 `Rapid` 攻击。它在攻击表里的定义如下：

```lua
attacks['Rapid'] = {cooldown = 0.12, ammo = 1, abbreviation = 'R', color = default_color}
```

攻击本身看起来像这样：

<p align="center">
<img src="https://i.imgur.com/sSx6BhC.gif" alt="教程配图">
</p>

**106. (CONTENT)** 实现 `Spread` 攻击。它在攻击表里的定义如下：

```lua
attacks['Spread'] = {cooldown = 0.16, ammo = 1, abbreviation = 'RS', color = default_color}
```

攻击本身看起来像这样：

<p align="center">
<img src="https://i.imgur.com/kU9zwj5.gif" alt="教程配图">
</p>

射击所用角度是 -math.pi/8 到 +math.pi/8 之间的随机值。这个攻击投射物的颜色也稍有不同：不是只有一种颜色，而是每一帧（或隔一帧，看你觉得哪个最好）随机变成 `all_colors` 列表里的一种。

**107. (CONTENT)** 实现 `Back` 攻击。它在攻击表里的定义如下：

```lua
attacks['Back'] = {cooldown = 0.32, ammo = 2, abbreviation = 'Ba', color = skill_point_color}
```

攻击本身看起来像这样：

<p align="center">
<img src="https://i.imgur.com/MHJETbE.gif" alt="教程配图">
</p>

**108. (CONTENT)** 实现 `Side` 攻击。它在攻击表里的定义如下：

```lua
attacks['Side'] = {cooldown = 0.32, ammo = 2, abbreviation = 'Si', color = boost_color}
```

攻击本身看起来像这样：

<p align="center">
<img src="https://i.imgur.com/H4VatMH.gif" alt="教程配图">
</p>

**109. (CONTENT)** 实现 `Attack` 资源。和 `Boost`、`SkillPoint` 资源一样，Attack 资源从屏幕左侧或右侧的随机 y 位置生成，然后非常缓慢地向内移动。当玩家接触到 Attack 资源时，用 `setAttack` 函数把他的攻击改成该资源所含的攻击。

Attack 资源的外观和 Boost 或 SkillPoint 资源有点不同，但其背后的思路和效果基本一样。每种不同攻击所用颜色和它投射物用的颜色相同，用于标识的名字就是我们在 `attacks` 表里叫 `abbreviation` 的那个。它们看起来像这样：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41510322-d0a2e76a-7238-11e8-8e3b-61f02ab32583.gif" alt="教程配图">
</p>

玩家每次收集到新攻击时别忘了创建 InfoText 对象！

<br>

---

* ### [BYTEPATH on Steam](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [Tutorial files](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-06/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-08/)
