---
title: 构建一款完整的游戏：BYTEPATH 教程：第 11 部分 - 被动技能
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 12/16 部分：被动技能）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 12/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

在这篇文章里，我们将过一遍游戏中所有被动技能的实现。总共约有 120 种不同的东西要实现，而这些足以构成一棵非常大的技能树（举例说，我做的那棵树大约有 900 个节点）。

这篇文章里会布满标记为 content 的练习，运作方式是：我先给你演示怎么做某件事，然后给你一堆练习，让你把同样的做法应用到其他属性上。比如，我会演示如何实现一个 HP 乘数——这是一个把玩家 HP 按某个百分比相乘的属性——然后练习会要求你实现 Ammo 和 Boost 乘数。实际情况会比这稍微复杂一些，但基本思路就是这样。

等我们实现完这篇文章里的所有东西，游戏的大部分内容基本就都实现了，接下来只剩下收尾一些小细节，比如用我们实现的被动技能搭出那棵巨大的技能树。:-D

<br>

#### 属性的类型

在开始实现一切之前，我们首先要决定游戏会有哪些种类的被动值。我已经决定了想做什么，所以就照着它来，但你可以自由地偏离这个方案，想出自己的想法。

游戏会有三种主要的被动值类型：资源、属性乘数和几率。

*   资源是 HP、Boost 和 Ammo。这些值由一个 `max_value` 变量和一个 `current_value` 变量描述。以 HP 为例，我们有玩家的最大 HP，也有当前的数量。
*   属性乘数是应用到游戏里各种数值上的乘数。当玩家在技能树里四处走、拾取节点时，他会拿到类似"移动速度提高 10%"这样的东西，于是在他这么做并开始新一局后，我们会把玩家选的所有节点打包进那些乘数值里，然后在游戏中应用它们。所以如果玩家选的节点加起来让移动速度提高了 50%，那么移动速度乘数会被应用到 `max_v` 变量上，于是某个 `mvspd_multiplier` 变量会是 1.5，我们的最大速度会乘以 1.5（也就是提高 50%）。
*   几率就是字面意思，某件事发生的概率。玩家也将能够拾取在某些不同情境下某些事件发生的额外几率。比如"循环时有 5% 的额外几率触发弹幕"，意思是每当一个循环结束（我们实现的那个 5 秒周期），玩家有 5% 的概率发射一阵弹幕。如果玩家拾取了大量这样的节点，几率就会变高，弹幕就会更频繁地发生。

游戏还会有一种额外的节点和一种额外的机制：卓越节点和临时增益。

*   卓越节点是以某种方式改变游戏逻辑的节点（尽管并非总是如此）。比如，有一个节点会用能量护盾替换你的 HP。有了 ES，你会受到双倍伤害，你的 ES 会在一段时间不受伤后重新充能，你的无敌时间会减半。这类节点没有其他节点那么多，但它们可能非常强大，而且能用有趣的方式组合。
*   临时增益是对你属性的临时提升。有时你会获得一个临时增益，比如说，在 4 秒内把你的攻击速度提高 50%。

----

知道这些之后我们就可以开始了。回顾一下，我们代码库里当前的资源属性应该长这样：

```lua
function Player:new(...)
    ...
  
    -- Boost
    self.max_boost = 100
    self.boost = self.max_boost
    ...

    -- HP
    self.max_hp = 100
    self.hp = self.max_hp

    -- Ammo
    self.max_ammo = 100
    self.ammo = self.max_ammo
  
    ...
end
```

移动代码的值应该长这样：

```lua
function Player:new(...)
    ...
  	
    -- Movement
    self.r = -math.pi/2
    self.rv = 1.66*math.pi
    self.v = 0
    self.base_max_v = 100
    self.max_v = self.base_max_v
    self.a = 100
	
    ...
end
```

而循环的值应该长这样（为了一致性，我把之前所有对 "tick" 一词的引用都改名成了 "cycle"）：

```lua
function Player:new(...)
    ...
  
    -- Cycle
    self.cycle_timer = 0
    self.cycle_cooldown = 5

    ...
end
```

<br>

##### HP 乘数

那我们从 HP 乘数开始。基本上我们要做的就是定义一个叫 `hp_multiplier` 的变量，初始值 1，然后我们把来自技能树的加成应用到这个变量上，并在某个时刻把它乘以 `max_hp`。所以先做第一件事：

```lua
function Player:new(...)
    ...
  	
    -- Multipliers
    self.hp_multiplier = 1
end
```

现在第二件事是，我们必须假设自己从技能树获得了 HP 加成。为此我们必须假设这些加成会如何传入、如何定义。这里我得稍微作弊一下（因为我已经把游戏写完过一遍了），说技能树节点会按下面的格式定义：

```lua
tree[2] = {'HP', {'6% Increased HP', 'hp_multiplier', 0.06}}
```

这意味着第 2 号节点名为 `HP`，描述为 `6% Increased HP`，并对 `hp_multiplier` 变量产生 0.06（6%）的影响。有一个叫 `treeToPlayer` 的函数，它接收全部约 900 个这样的节点定义，然后把它们应用到玩家对象上。重要的是，节点定义里使用的变量名必须和玩家对象里定义的名字相同，否则事情就行不通。我认为这是一种链接非常薄弱、容易出错的方法，但正如我在上一篇文章里说的，因为是自己在写代码，这种事你是可以蒙混过关的。

现在最后一个问题是：我们什么时候把 `hp_multiplier` 乘以 `max_hp`？自然的选项是在构造函数里做，因为那正是创建新玩家的时候，而每当一个新的 Stage 房间被创建时就会创建新玩家，那也正是新一局开始的时候。不过，我们会在构造函数的最末尾、在所有资源、乘数和几率都定义好之后再做这件事：

```lua
function Player:new(...)
    ...
  
    -- treeToPlayer(self)
    self:setStats()
end
```

于是我们在 `setStats` 函数里可以这样做：

```lua
function Player:setStats()
    self.max_hp = self.max_hp*self.hp_multiplier
    self.hp = self.max_hp
end
```

所以如果你把 `hp_multiplier` 设为比如 1.5 然后运行游戏，你会注意到玩家现在有 150 HP，而不是默认的 100。

注意这里我们还必须假设 `treeToPlayer` 函数存在，并把玩家对象传给那个函数。等我们最终写出技能树代码、实现那个函数时，它要做的是根据树上来的加成设置所有乘数的值，然后在那些值设置好后我们调用 `setStats` 来用它们改变玩家的属性。

<br>

**123. (CONTENT)** 实现 `ammo_multiplier` 变量。

**124. (CONTENT)** 实现 `boost_multiplier` 变量。

<br>

##### 固定值 HP

现在来看一个固定值的属性。固定值属性是对某个属性的直接增加，而不是基于百分比的。我们对 HP 的做法是定义一个 `flat_hp` 变量，它会被加到 `max_hp` 上（在乘以乘数之前）：

```lua
function Player:new(...)
    ...
  	
    -- Flats
    self.flat_hp = 0
end
```

```lua
function Player:setStats()
    self.max_hp = (self.max_hp + self.flat_hp)*self.hp_multiplier
    self.hp = self.max_hp
end
```

和之前一样，每当我们在树里定义一个节点时，我们想把它链接到相关变量，所以比如一个增加固定 HP 的节点可以长这样：

```lua
tree[15] = {'Flat HP', {'+10 Max HP', 'flat_hp', 10}}
```

<br>

**125. (CONTENT)** 实现 `flat_ammo` 变量。

**126. (CONTENT)** 实现 `flat_boost` 变量。

**127. (CONTENT)** 实现 `ammo_gain` 变量，它增加玩家拾取 Ammo 时获得的弹药量。相应地修改 `addAmmo` 函数里的计算。

<br>

##### 追踪投射物

我们要实现的下一个被动是"拾取 Ammo 时发射追踪投射物的几率"，但目前我们只专注于追踪投射物这一部分。玩家将拥有的攻击之一就是追踪投射物，所以我们现在也把它实现了。

每当 `attack` 属性被设为 `'Homing'` 时，投射物的追踪功能就会激活。实际执行追踪的代码会和我们用于 Ammo 资源的代码一样：

```lua
function Projectile:update(dt)
    ...
    self.collider:setLinearVelocity(self.v*math.cos(self.r), self.v*math.sin(self.r))

    -- Homing
    if self.attack == 'Homing' then
    	-- Move towards target
        if self.target then
            local projectile_heading = Vector(self.collider:getLinearVelocity()):normalized()
            local angle = math.atan2(self.target.y - self.y, self.target.x - self.x)
            local to_target_heading = Vector(math.cos(angle), math.sin(angle)):normalized()
            local final_heading = (projectile_heading + 0.1*to_target_heading):normalized()
            self.collider:setLinearVelocity(self.v*final_heading.x, self.v*final_heading.y)
        end
    end
end
```

我们唯一要做得不同的是定义 `target` 变量。对于 Ammo 对象，`target` 变量指向玩家对象，但对投射物来说它应该指向附近的一个敌人。要获得附近的敌人，我们可以使用 Area 类里定义的 `getAllGameObjectsThat` 函数，并用一个只选择敌人且足够近的对象的过滤器。为此我们必须先定义哪些对象是敌人、哪些不是，而最简单的办法就是准备一张叫 `enemies` 的全局表，里面包含敌人类名字的字符串列表。所以在 `globals.lua` 里我们可以加上如下定义：

```lua
enemies = {'Rock', 'Shooter'}
```

随着我们往游戏里加入更多敌人，也相应地把它们的字符串加进这张表。现在既然我们知道哪些对象类型是敌人，就能轻松选中它们：

```lua
local targets = self.area:getAllGameObjectsThat(function(e)
    for _, enemy in ipairs(enemies) do
    	if e:is(_G[enemy]) then
            return true
        end
    end
end)
```

我们用 `_G[enemy]` 这一行来访问当前循环到的那个字符串所对应的类定义。所以 `_G['Rock']` 会返回包含 `Rock` 类定义的那张表。我们在多篇文章里讲过这个，所以现在应该清楚它为什么能起作用。

现在对于另一个条件，我们只想选中在这个投射物一定半径内的敌人。通过反复试验我得出大约 400 单位的半径，这既不会因为太小而让投射物永远没有合适的目标，也不会因为太大而让投射物过多地试图命中屏幕外的敌人：

```lua
local targets = self.area:getAllGameObjectsThat(function(e)
    for _, enemy in ipairs(enemies) do
    	if e:is(_G[enemy]) and (distance(e.x, e.y, self.x, self.y) < 400) then
            return true
        end
    end
end)
```

`distance` 是我们可以定义在 `utils.lua` 里的一个函数，它返回两个位置之间的距离：

```lua
function distance(x1, y1, x2, y2)
    return math.sqrt((x1 - x2)*(x1 - x2) + (y1 - y2)*(y1 - y2))
end
```

于是在这之后我们应该把敌人放进 `targets` 列表了。之后我们要做的就是随机取其中一个，把它作为投射物要朝之移动的 `target`：

```lua
self.target = table.remove(targets, love.math.random(1, #targets))
```

而整体看起来应该是这样：

```lua
function Projectile:update(dt)
    ...

    self.collider:setLinearVelocity(self.v*math.cos(self.r), self.v*math.sin(self.r))

    -- Homing
    if self.attack == 'Homing' then
        -- Acquire new target
        if not self.target then
            local targets = self.area:getAllGameObjectsThat(function(e)
                for _, enemy in ipairs(enemies) do
                    if e:is(_G[enemy]) and (distance(e.x, e.y, self.x, self.y) < 400) then
                        return true
                    end
                end
            end)
            self.target = table.remove(targets, love.math.random(1, #targets))
        end
        if self.target and self.target.dead then self.target = nil end

        -- Move towards target
        if self.target then
            local projectile_heading = Vector(self.collider:getLinearVelocity()):normalized()
            local angle = math.atan2(self.target.y - self.y, self.target.x - self.x)
            local to_target_heading = Vector(math.cos(angle), math.sin(angle)):normalized()
            local final_heading = (projectile_heading + 0.1*to_target_heading):normalized()
            self.collider:setLinearVelocity(self.v*final_heading.x, self.v*final_heading.y)
        end
    end
end
```

在获取新目标那块代码的末尾还有额外一行，以防目标被击杀就把 `self.target` 设为 nil。这使得每当这个投射物的目标不再存在时，`self.target` 会被设为 nil 并获取一个新目标，因为条件 `not self.target` 会被满足，然后整个过程会重复。还有一点重要的是，一旦获取了目标我们就不再做任何计算，所以没必要太担心 `getAllGameObjectsThat` 的性能，这是一个朴素地遍历游戏里当前所有存活对象的函数。

我们还要做的一件事是改变投射物在不追踪时或没有目标时的行为。凭直觉，先用 `setLinearVelocity` 设置一次投射物速度、然后在 `if self.attack == 'Homing'` 循环里再次使用它似乎说得通，因为只有在投射物确实追踪且存在目标时速度才会改变。但出于某种原因这么做会导致各种问题，所以我们必须确保只调用一次 `setLinearVelocity`，这意味着要写成类似这样：

```lua
-- Homing
if self.attack == 'Homing' then
    ...
-- Normal movement
else self.collider:setLinearVelocity(self.v*math.cos(self.r), self.v*math.sin(self.r)) end
```

这比之前的设置稍微让人困惑一点，但它能起作用。如果我们测试这一切并创建一个 `attack` 属性设为 `'Homing'` 的投射物，它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/vVDxXsX.gif" alt="教程配图">
</p>

<br>

**128. (CONTENT)** 实现 `Homing` 攻击。它在攻击表里的定义长这样：

```lua
attacks['Homing'] = {cooldown = 0.56, ammo = 4, abbreviation = 'H', color = skill_point_color}
```

而攻击本身看起来像这样：

<p align="center">
<img src="https://i.imgur.com/MI5MY54.gif" alt="教程配图">
</p>

注意这个攻击的投射物（以及后面要来的其他攻击的投射物）略有不同。它是一个菱形，一半白色、一半攻击的颜色（本例中是 `skill_point_color`），而且它还有一条和玩家一样的拖尾。

<br>

##### 拾取 Ammo 时发射追踪投射物的几率

现在我们可以转向真正想实现的东西了，也就是这种几率型被动。它会在我们拾取 Ammo 资源时有几率触发。我们把这个几率保存在 `launch_homing_projectile_on_ammo_pickup_chance` 变量里，然后每当拾取 Ammo 资源时，我们调用一个函数来处理这件事发生的几率判定。

但在那之前我们需要指定如何处理这些几率。正如我在另一篇文章里介绍的，这里我们也使用 `chanceList` 的概念。如果一个事件有 5% 的发生概率，那我们想确保它确实大致遵循这个 5%，所以用 chanceLists 是合理的。

我们的做法是：在玩家的构造函数里调用 `setStats` 之后，再调用一个叫 `generateChances` 的函数，它会创建我们将在整个游戏里用到的所有 chanceList。因为会有很多很多不同事件需要做几率判定，我们把所有 chanceList 放进一张叫 `chances` 的表里，并把事情组织成：每当我们需要为某事发生做几率判定时，可以这样做：

```lua
if self.chances.launch_homing_projectile_on_ammo_pickup_chance:next() then
    -- launch homing projectile
end
```

我们可以手动设置 `chances` 表，这样每当我们添加一个保存某事件发生几率的 `_chance` 型变量时，我们也在 `generateChances` 函数里添加并生成它的 chanceList。但这里我们可以聪明一点，决定所有处理几率的变量都以 `_chance` 结尾，然后我们就能利用这一点：

```lua
function Player:generateChances()
    self.chances = {}
    for k, v in pairs(self) do
        if k:find('_chance') and type(v) == 'number' then
      
        end
    end
end
```

这里我们遍历玩家对象里的所有键值对，每当发现一个属性名字里包含 `_chance` 子字符串、且是数字时返回 true。如果这两件事都成立，那么根据我们自己的约定这就是一个处理某事发生几率的变量。所以现在我们要做的就是创建 chanceList 并把它加进 `chances` 表：

```lua
function Player:generateChances()
    self.chances = {}
    for k, v in pairs(self) do
        if k:find('_chance') and type(v) == 'number' then
      	    self.chances[k] = chanceList({true, math.ceil(v)}, {false, 100-math.ceil(v)})
      	end
    end
end
```

这样会创建一个含 100 个值的 chanceList，其中 `v` 个为 true，`100-v` 个为 false。所以如果我们在玩家对象里定义的唯一几率型变量是 `launch_homing_projectile_on_ammo_pickup_chance`，且它的值是 5（表示这件事发生的概率是 5%），那么 chanceList 会有 5 个 true 值和 95 个 false 值，这正是我们想要的。

于是如果我们在玩家的构造函数里调用 `generateChances`：

```lua
function Player:new(...)
    ...
  
    -- treeToPlayer(self)
    self:setStats()
    self:generateChances()
end
```

那么一切就应该正常工作了。我们现在可以定义 `launch_homing_projectile_on_ammo_pickup_chance` 变量：

```lua
function Player:new(...)
    ...
  	
    -- Chances
    self.launch_homing_projectile_on_ammo_pickup_chance = 0
end
```

如果你想测试判定系统是否起作用，可以把它设成比如 50 这样的值，然后调用几次 `:next()` 看看会发生什么。

实际发射的实现会通过 `onAmmoPickup` 函数进行，每当 Ammo 被拾取时就会调用它：

```lua
function Player:update(dt)
    ...
    if self.collider:enter('Collectable') then
        ...
    
        if object:is(Ammo) then
            object:die()
            self:addAmmo(5)
            self:onAmmoPickup()
      	...
    end
end
```

那个函数则长这样：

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

最终整体看起来像这样：

<p align="center">
<img src="https://i.imgur.com/nntV72i.gif" alt="教程配图">
</p>

<br>

**129. (CONTENT)** 实现 `regain_hp_on_ammo_pickup_chance` 被动。恢复的 HP 量是 25，应当用 `addHP` 函数加上，该函数把给定的 HP 量加到 `hp` 值上，并确保它不超过 `max_hp`。此外，应创建一个 `InfoText` 对象，文字为 `hp_color` 色的 `'HP Regain!'`。

**130. (CONTENT)** 实现 `regain_hp_on_sp_pickup_chance` 被动。恢复的 HP 量是 25，应当用 `addHP` 函数加上。应创建一个 `InfoText` 对象，文字为 `hp_color` 色的 `'HP Regain!'`。此外，应给 Player 类添加一个 `onSPPickup` 函数，并在其中完成所有这些工作（就像我们对 `onAmmoPickup` 函数所做的那样）。

<br>

##### 加速区域

我们接下来想实现的被动是"拾取 HP 时生成加速区域的几率"和"拾取 SP 时生成加速区域的几率"。"在拾取资源时"这部分我们已经知道怎么做了，所以现在专注于"加速区域"。加速区域就是一个圆圈，只要玩家在里面就会提升他的攻击速度。这个攻击速度提升会作为乘数应用，所以我们有必要先实现攻击速度乘数。

<br>

##### ASPD 乘数

我们可以把 ASPD 乘数简单定义为 `aspd_multiplier` 变量，然后把这个变量乘到我们的射击冷却上：

```lua
function Player:new(...)
    ...
  	
    -- Multipliers
    self.aspd_multiplier = 1
end
```

```lua
function Player:update(dt)
    ...
  
    -- Shoot
    self.shoot_timer = self.shoot_timer + dt
    if self.shoot_timer > self.shoot_cooldown*self.aspd_multiplier then
        self.shoot_timer = 0
        self:shoot()
    end
end
```

这个乘数特别之处在于，较低的值比较高的值更好。一般来说，如果一个乘数值是 0.5，那就意味着把它所应用的属性减半。所以对 HP、移动速度和几乎所有其他东西这都是坏事。然而对攻击速度来说较低的值更好，这可以简单地用上面的代码解释。因为我们把乘数应用到 `shoot_cooldown` 变量上，较低的值意味着冷却更短，也就意味着玩家射得更快。接下来创建 `HasteArea` 对象时我们会用到这个知识。

<br>

##### 加速区域

现在我们有了 ASPD 乘数，可以回到这件事上。我们要做的是创建一个圆形区域，只要玩家在里面就会把 `aspd_multiplier` 降低一定量。为此我们会创建一个叫 `HasteArea` 的新对象，它负责判断玩家是否在里面、如果在就设置相应的值。这个对象的基本结构长这样：

```lua
function HasteArea:new(...)
    ...
  
    self.r = random(64, 96)
    self.timer:after(4, function()
        self.timer:tween(0.25, self, {r = 0}, 'in-out-cubic', function() self.dead = true end)
    end)
end

function HasteArea:update(dt)
    ...
end

function HasteArea:draw()
    love.graphics.setColor(ammo_color)
    love.graphics.circle('line', self.x, self.y, self.r + random(-2, 2))
    love.graphics.setColor(default_color)
end
```

对于应用实际效果的逻辑，我们必须跟踪玩家何时进入/离开区域，然后在那发生时修改 `aspd_multiplier` 值。做法大致如下：

```lua
function HasteArea:update(dt)
    ...
  	
    local player = current_room.player
    if not player then return end
    local d = distance(self.x, self.y, player.x, player.y)
    if d < self.r and not player.inside_haste_area then -- Enter event
        player:enterHasteArea()
    elseif d >= self.r and player.inside_haste_area then -- Leave event
    	player:exitHasteArea()
    end
end
```

我们用一个叫 `inside_haste_area` 的变量来跟踪玩家是否在区域内。这个变量在 `enterHasteArea` 里被设为 true，在 `exitHasteArea` 里被设为 false，意味着这些函数只会在 HasteArea 对象检测到事件发生时被调用一次。在 Player 类里，这两个函数只是应用必要的修改：

```lua
function Player:enterHasteArea()
    self.inside_haste_area = true
    self.pre_haste_aspd_multiplier = self.aspd_multiplier
    self.aspd_multiplier = self.aspd_multiplier/2
end

function Player:exitHasteArea()
    self.inside_haste_area = false
    self.aspd_multiplier = self.pre_haste_aspd_multiplier
    self.pre_haste_aspd_multiplier = nil
end
```

这样每当玩家进入区域时他的攻击速度会翻倍，每当他离开时就会恢复正常。这里一个容易忽略的重点是，很容易想把所有这些逻辑放进 `HasteArea` 对象里，而不是通过 `inside_haste_area` 变量把它关联回玩家。我们不能这么做的原因是，如果这么做，玩家进出多个区域时就会出问题。就目前的实现而言，`inside_haste_area` 变量的存在意味着我们只会应用一次增益，即使玩家站在 3 个重叠的 HasteArea 对象之上。

<br>

**131. (CONTENT)** 实现 `spawn_haste_area_on_hp_pickup_chance` 被动。应创建一个文字为 `'Haste Area!'` 的 `InfoText` 对象。此外，应给 Player 类添加 `onHPPickup` 函数。

**132. (CONTENT)** 实现 `spawn_haste_area_on_sp_pickup_chance` 被动。应创建一个文字为 `'Haste Area!'` 的 `InfoText` 对象。

<br>

##### 循环时生成 SP

接下来要做的是 `spawn_sp_on_cycle_chance`。这个我们基本上已经知道怎么完整实现了。"onCycle" 部分和 "onResourcePickup" 非常相似，唯一区别是我们在新循环发生时调用 `onCycle` 函数，而不是在资源被拾取时。"生成 SP" 部分就是创建一个新的 SP 资源，这也是我们已经会做的。

所以对于第一部分，我们要进入 `cycle` 函数调用 `onCycle`：

```lua
function Player:cycle()
    ...
    self:onCycle()
end
```

然后我们把 `spawn_sp_on_cycle_chance` 变量加到 Player 上：

```lua
function Player:new(...)
    ...
  	
    -- Chances
    self.spawn_sp_on_cycle_chance = 0
end
```

有了这个，我们也自动添加了一个新的 chanceList 来表示这个变量的几率。正因为如此，我们可以把所需的功能加到 `onCycle` 函数里：

```lua
function Player:onCycle()
    if self.chances.spawn_sp_on_cycle_chance:next() then
        self.area:addGameObject('SkillPoint')
        self.area:addGameObject('InfoText', self.x, self.y, 
      	{text = 'SP Spawn!', color = skill_point_color})
    end
end

```

这应该如预期般起作用：

<p align="center">
<img src="https://i.imgur.com/dE4cBsH.gif" alt="教程配图">
</p>

<br>

##### 击杀时弹幕

下一个是 `barrage_on_kill_chance`。这里我们真正不知道怎么做的只有"Barrage"这部分。在击杀时触发事件和上一个类似，只不过不是在循环发生时，而是在敌人死亡时调用玩家的 `onKill` 函数。

所以首先我们把 `barrage_on_kill_chance` 变量加到 Player 上：

```lua
function Player:new(...)
    ...
  	
    -- Chances
    self.barrage_on_kill_chance = 0
end
```

然后我们创建 `onKill` 函数并在敌人死亡时调用它。有两个办法在敌人死亡时调用 `onKill`。第一个是直接从每个敌人的 `die` 或 `hit` 函数里调用它。问题在于随着我们添加新敌人，我们需要给所有敌人都加上同样这段调用 `onKill` 的代码。另一个选项是每当 Projectile 对象与敌人碰撞时调用 `onKill`。问题在于有些投射物会撞到敌人但不杀死它们（因为敌人 HP 更高或投射物伤害更低），所以我们需要想办法判断敌人是否真的死了。事实证明搞清楚这一点相当容易，所以我就采用这个方案：

```lua
function Projectile:update(dt)
    ...
  	
    if self.collider:enter('Enemy') then
        ...

        if object then
            object:hit(self.damage)
            self:die()
            if object.hp <= 0 then current_room.player:onKill() end
        end
    end
end
```

所以我们要做的就是在调用敌人的 `hit` 函数之后，简单地检查敌人的 HP 是否为 0。如果是就意味着它死了，于是我们可以调用 `onKill`。

现在来看弹幕本身。我们的写法是：默认情况下，8 个投射物会在彼此相隔 0.05 秒内被射出，角度在玩家朝向角度的 -math.pi/8 到 +math.pi/8 之间。弹幕投射物也会带有玩家拥有的攻击。所以如果玩家有追踪投射物，那么所有弹幕投射物也会是追踪的。所有这些翻译成代码就是：

```lua
function Player:onKill()
    if self.chances.barrage_on_kill_chance:next() then
        for i = 1, 8 do
            self.timer:after((i-1)*0.05, function()
                local random_angle = random(-math.pi/8, math.pi/8)
                local d = 2.2*self.w
                self.area:addGameObject('Projectile', 
            	self.x + d*math.cos(self.r + random_angle), 
            	self.y + d*math.sin(self.r + random_angle), 
            	{r = self.r + random_angle, attack = self.attack})
            end)
        end
        self.area:addGameObject('InfoText', self.x, self.y, {text = 'Barrage!!!'})
    end
end
```

这里大部分应该相当直白。唯一值得注意的是我们在 for 循环里用 `after` 来把投射物的创建彼此间隔 0.05 秒。除此之外我们只是按给定的约束创建投射物。整体应该像这样：

<p align="center">
<img src="https://i.imgur.com/q8FKc9i.gif" alt="教程配图">
</p>

<br>

对于接下来的练习（以及之后每一个练习），别忘了创建带合适颜色的 `InfoText` 对象，这样玩家才能知道发生了什么事。

**133. (CONTENT)** 实现 `spawn_hp_on_cycle_chance` 被动。

**134. (CONTENT)** 实现 `regain_hp_on_cycle_chance` 被动。恢复的 HP 量是 25。

**135. (CONTENT)** 实现 `regain_full_ammo_on_cycle_chance` 被动。

**136. (CONTENT)** 实现 `change_attack_on_cycle_chance` 被动。新攻击随机选择。

**137. (CONTENT)** 实现 `spawn_haste_area_on_cycle_chance` 被动。

**138. (CONTENT)** 实现 `barrage_on_cycle_chance` 被动。

**139. (CONTENT)** 实现 `launch_homing_projectile_on_cycle_chance` 被动。

**140. (CONTENT)** 实现 `regain_ammo_on_kill_chance` 被动。恢复的 Ammo 量是 20。

**141. (CONTENT)** 实现 `launch_homing_projectile_on_kill_chance` 被动。

**142. (CONTENT)** 实现 `regain_boost_on_kill_chance` 被动。恢复的 Boost 量是 40。

**143. (CONTENT)** 实现 `spawn_boost_on_kill_chance` 被动。

<br>

##### 击杀时获得 ASPD 增益

我们之前已经用 `HasteArea` 对象实现过一个类似"ASPD 增益"的被动。现在我们想实现另一个：每当击杀敌人时有机会获得攻击速度增益。不过，如果我们试着用实现上一个 ASPD 增益的同样方式来实现它，很快就会遇到问题。回顾一下，我们在 `HasteArea` 里是这样实现增益的：

```lua
function HasteArea:update(dt)
    HasteArea.super.update(self, dt)

    local player = current_room.player
    if not player then return end
    local d = distance(self.x, self.y, player.x, player.y)
    if d < self.r and not player.inside_haste_area then player:enterHasteArea()
    elseif d >= self.r and player.inside_haste_area then player:exitHasteArea() end
end
```

然后 `enterHasteArea` 和 `exitHasteArea` 长这样：

```lua
function Player:enterHasteArea()
    self.inside_haste_area = true
    self.pre_haste_aspd_multiplier = self.aspd_multiplier
    self.aspd_multiplier = self.aspd_multiplier/2
end

function Player:exitHasteArea()
    self.inside_haste_area = false
    self.aspd_multiplier = self.pre_haste_aspd_multiplier
    self.pre_haste_aspd_multiplier = nil
end
```

如果我们试着用类似方式实现 `aspd_boost_on_kill_chance` 被动，它大概会长这样：

```lua
function Player:onKill()
    ...
    if self.chances.aspd_boost_on_kill_chance:next() then
        self.pre_boost_aspd_multiplier = self.aspd_multiplier
    	self.aspd_multiplier = self.aspd_multiplier/2
    	self.timer:after(4, function()
      	    self.aspd_multiplier = self.pre_boost_aspd_multiplier
            self.pre_boost_aspd_multiplier = nil
      	end)
    end
end
```

这里我们只是照做对 HasteArea 增益所做的事。我们保存当前的攻击速度乘数，把它减半，然后在一段设定时长（本例中 4 秒）之后把它恢复到原值。这么做的问题会在我们想要把这些增益叠加起来时出现。

考虑这种情况：玩家进入了一个 HasteArea，然后在击杀时获得了一个 ASPD 增益。问题在于，如果玩家在增益的 4 秒时长结束之前离开了 HasteArea，那么他的 `aspd_multiplier` 变量会被恢复到 ASPD 增益之前的水平，意味着离开区域会抹掉所有其他现存的攻击速度增益。

然后再考虑这种情况：玩家有一个 ASPD 增益正在生效，然后进入了一个 HasteArea。每当增益时长结束时，HasteArea 的效果也会被抹掉，因为 `pre_boost_aspd_multiplier` 会把 `aspd_multiplier` 恢复到一个没有考虑来自 HasteArea 的攻击速度增益的值。但更令人担忧的是，每当玩家离开 HasteArea 时，他现在会永久性地提高攻击速度，因为他进入时保存的攻击速度是那个已经被 ASPD 增益提升过的。

所以我们修复这个问题的主要办法是引入几个变量：

```lua
function Player:new(...)
    ...
  	
    self.base_aspd_multiplier = 1
    self.aspd_multiplier = 1
    self.additional_aspd_multiplier = {}
end
```

我们现在不再只有 `aspd_multiplier` 变量，而是还会有 `base_aspd_multiplier` 和 `additional_aspd_multiplier`。`aspd_multiplier` 将保存受所有增益影响的当前乘数。`base_aspd_multiplier` 将保存只受百分比加成影响的初始乘数。所以如果我们从技能树获得 50% 攻击速度提升，它会在构造函数里（在 `setStats` 中）被应用到 `base_aspd_multiplier` 上。然后 `additional_aspd_multiplier` 将包含所有增益的增加值。所以如果我们在 HasteArea 里，我们会把相应的值加进这张表，然后每帧把它的和乘以 base。比如我们的 update 函数会像这样：

```lua
function Player:update(dt)
    ...
  	
    self.additional_aspd_multiplier = {}
    if self.inside_haste_area then table.insert(self.additional_aspd_multiplier, -0.5) end
    if self.aspd_boosting then table.insert(self.additional_aspd_multiplier, -0.5) end
    local aspd_sum = 0
    for _, aspd in ipairs(self.additional_aspd_multiplier) do
        aspd_sum = aspd_sum + aspd
    end
    self.aspd_multiplier = self.base_aspd_multiplier/(1 - aspd_sum)
end
```

这样每帧我们都会基于 base 和增益重新计算 `aspd_multiplier` 变量。有几个乘数会用到非常类似的功能，所以我就为它创建一个通用对象，因为每次都用不同的变量名重复它会很累。

`Stat` 对象长这样：

```lua
Stat = Object:extend()

function Stat:new(base)
    self.base = base

    self.additive = 0
    self.additives = {}
    self.value = self.base*(1 + self.additive)
end

function Stat:update(dt)
    for _, additive in ipairs(self.additives) do self.additive = self.additive + additive end

    if self.additive >= 0 then
        self.value = self.base*(1 + self.additive)
    else
        self.value = self.base/(1 - self.additive)
    end

    self.additive = 0
    self.additives = {}
end

function Stat:increase(percentage)
    table.insert(self.additives, percentage*0.01)
end

function Stat:decrease(percentage)
    table.insert(self.additives, -percentage*0.01)
end
```

而我们把它用在攻击速度问题上的方式是这样：

```lua
function Player:new(...)
    ...
  	
    self.aspd_multiplier = Stat(1)
end

function Player:update(dt)
    ...
  
    if self.inside_haste_area then self.aspd_multiplier:decrease(100) end
    if self.aspd_boosting then self.aspd_multiplier:decrease(100) end
    self.aspd_multiplier:update(dt)
  
    ...
end
```

我们能在 `aspd_multiplier:update` 被调用后的任意时刻通过说 `aspd_multiplier.value` 来访问攻击速度乘数，它会根据 base 以及所有可能应用的增益返回正确的结果。为此我们需要改变 `aspd_multiplier` 变量的使用方式：

```lua
function Player:update(dt)
    ...
  
    -- Shoot
    self.shoot_timer = self.shoot_timer + dt
    if self.shoot_timer > self.shoot_cooldown*self.aspd_multiplier.value then
        self.shoot_timer = 0
        self:shoot()
    end
end
```

这里我们只是把 `self.shoot_cooldown*self.aspd_multiplier` 改成 `self.shoot_cooldown*self.aspd_multiplier.value`，因为不这么做事就行不通。另外，我们还能在这里改点别的东西。现在我们的 `aspd_multiplier` 变量的工作方式和游戏里其他每个变量都相反。当我们说获得 10% HP 提升时，我们知道 `hp_multiplier` 是 1.1，但当我们说获得 10% ASPD 提升时，`aspd_multiplier` 却是 0.9。我们可以非常简单地改变这一点，让 `aspd_multiplier` 和其他变量行为一致，办法是用除法而不是乘法把它应用到 `shoot_cooldown` 上：

```lua
if self.shoot_timer > self.shoot_cooldown/self.aspd_multiplier.value then
```

这样，如果我们获得 100% ASPD 提升，它的值会是 2，而我们会把射击间隔减半，这正是我们想要的。此外我们需要改变应用增益的方式，不再对它们调用 `decrease`，而是调用 `increase`：

```lua
function Player:update(dt)
    ...
  
    if self.inside_haste_area then self.aspd_multiplier:increase(100) end
    if self.aspd_boosting then self.aspd_multiplier:increase(100) end
    self.aspd_multiplier:update(dt)
end
```

要记住的另一件事是，因为 `aspd_multiplier` 是一个 `Stat` 对象而不只是数字，每当我们实现技能树并把它的值导入玩家对象时，都需要区别对待它们。所以我前面提到的 `treeToPlayer` 函数也必须考虑到这一点。

无论如何，用这种方式我们就能轻松地正确实现"击杀时获得 ASPD 增益"：

```lua
function Player:new(...)
    ...
  
    -- Chances
    self.gain_aspd_boost_on_kill_chance = 0
end
```

```lua
function Player:onKill()
    ...
  	
    if self.chances.gain_aspd_boost_on_kill_chance:next() then
        self.aspd_boosting = true
        self.timer:after(4, function() self.aspd_boosting = false end)
        self.area:addGameObject('InfoText', self.x, self.y, 
      	{text = 'ASPD Boost!', color = ammo_color})
    end
end
```

我们还可以删掉 `enterHasteArea` 和 `exitHasteArea` 函数，并稍微改变 HasteArea 对象的工作方式：

```lua
function HasteArea:update(dt)
    HasteArea.super.update(self, dt)

    local player = current_room.player
    if not player then return end
    local d = distance(self.x, self.y, player.x, player.y)
    if d < self.r then player.inside_haste_area = true
    elseif d >= self.r then player.inside_haste_area = false end
end
```

我们不再像之前那样做任何复杂逻辑，只是根据玩家是否在区域内把玩家的 `inside_haste_area` 属性设为 true 或 false，然后由于我们实现 `Stat` 对象的方式，来自 HasteArea 的攻击速度增益的应用会自动完成。

<br>

**144. (CONTENT)** 实现 `mvspd_boost_on_cycle_chance` 被动。"MVSPD Boost" 给玩家 50% 移动速度提升，持续 4 秒。同时实现 `mvspd_multiplier` 变量并在合适的位置乘上它。

**145. (CONTENT)** 实现 `pspd_boost_on_cycle_chance` 被动。"PSPD Boost" 给玩家创建的投射物 100% 移动速度提升，持续 4 秒。同时实现 `pspd_multiplier` 变量并在合适的位置乘上它。

**146. (CONTENT)** 实现 `pspd_inhibit_on_cycle_chance` 被动。"PSPD Inhibit" 让玩家创建的投射物移动速度降低 50%，持续 4 秒。

<br>

##### Boost 期间

接下来我们要实现的这些被动是"事件触发几率"型的最后一批。到目前为止我们专注的都是某事件发生时某事发生的几率（击杀时、循环时、拾取资源时……），这些也不例外，它们会是 Boost 期间某事发生的几率。

我们先做 `launch_homing_projectile_while_boosting_chance`。它的运作方式是：有一个正常的发射追踪投射物的几率，每当我们在 Boost 时以 0.2 秒的间隔判定一次。这意味着如果我们 Boost 1 秒，我们会判定 5 次这个几率。

一个好办法是定义两个新函数：`onBoostStart` 和 `onBoostEnd`，然后在 Boost 开始时做我们想做的激活被动的事，在结束时停用它。要添加这两个函数我们需要稍微改一下 Boost 代码：

```lua
function Player:update(dt)
    ...
  
    -- Boost
    ...
    if self.boost_timer > self.boost_cooldown then self.can_boost = true end
    ...
    if input:pressed('up') and self.boost > 1 and self.can_boost then self:onBoostStart() end
    if input:released('up') then self:onBoostEnd() end
    if input:down('up') and self.boost > 1 and self.can_boost then 
        ...
        if self.boost <= 1 then
            self.boosting = false
            self.can_boost = false
            self.boost_timer = 0
            self:onBoostEnd()
        end
    end
    if input:pressed('down') and self.boost > 1 and self.can_boost then self:onBoostStart() end
    if input:released('down') then self:onBoostEnd() end
    if input:down('down') and self.boost > 1 and self.can_boost then 
        ...
        if self.boost <= 1 then
            self.boosting = false
            self.can_boost = false
            self.boost_timer = 0
            self:onBoostEnd()
        end
    end
    ...
end
```

这里我们加上 `input:pressed` 和 `input:released`，它们只在那两个事件发生时返回 true，有了它我们就能确保 `onBoostStart` 和 `onBoostEnd` 只在这些事件发生的时候各被调用一次。我们还在 `input:down` 条件里加上 `onBoostEnd`，以防玩家没有松开按键、但可用 Boost 量耗尽因而 Boost 也随之结束。

现在来看 `launch_homing_projectile_while_boosting_chance` 部分：

```lua
function Player:new(...)
    ...
  
    -- Chances
    self.launch_homing_projectile_while_boosting_chance = 0
end

function Player:onBoostStart()
    self.timer:every('launch_homing_projectile_while_boosting_chance', 0.2, function()
        if self.chances.launch_homing_projectile_while_boosting_chance:next() then
            local d = 1.2*self.w
            self.area:addGameObject('Projectile', 
          	self.x + d*math.cos(self.r), self.y + d*math.sin(self.r), 
                {r = self.r, attack = 'Homing'})
            self.area:addGameObject('InfoText', self.x, self.y, {text = 'Homing Projectile!'})
        end
    end)
end

function Player:onBoostEnd()
    self.timer:cancel('launch_homing_projectile_while_boosting_chance')
end
```

这里每当 Boost 开始时我们调用 `timer:every` 来每 0.2 秒判定一次发射追踪投射物的几率，然后每当 Boost 结束时我们取消那个计时器。如果这个事件发生的几率是 100%，看起来会是这样：

<p align="center">
<img src="https://i.imgur.com/M3sgxIg.gif" alt="教程配图">
</p>

<br>

**147. (CONTENT)** 实现 `cycle_speed_multiplier` 变量。这个变量根据它的值让循环速度变快或变慢。比如，如果 `cycle_speed_multiplier` 是 2 而我们默认循环时长是 5 秒，那么应用它后循环时长会变成 2.5。

**148. (CONTENT)** 实现 `increased_cycle_speed_while_boosting` 被动。这个变量应当是一个布尔值，表示玩家 Boost 时是否应当提高循环速度。这个提升应当是对循环速度乘数增加 200%。

**149. (CONTENT)** 实现 `invulnerability_while_boosting` 被动。这个变量应当是一个布尔值，表示玩家 Boost 时是否应当无敌。利用已经存在、用于让玩家无敌的 `invincible` 属性。

<br>

##### Boost 期间提升幸运值

我们要实现的最后一个"Boost 期间"型被动是"Boost 期间提升幸运值"。不过在实现它之前我们需要实现 `luck_multiplier` 属性。幸运是游戏的主要属性之一，它的作用是提高有利事件发生的几率。比如说你有 10% 的几率在击杀时发射追踪投射物。如果 `luck_multiplier` 是 2，那么这个几率会变成 20%。

事实证明实现它的方式非常简单。所有"几率"型被动都会经过 `generateChances` 函数，所以我们直接在那里实现就好：

```lua
function Player:generateChances()
    self.chances = {}
    for k, v in pairs(self) do
        if k:find('_chance') and type(v) == 'number' then
      	    self.chances[k] = chanceList(
            {true, math.ceil(v*self.luck_multiplier)}, 
            {false, 100-math.ceil(v*self.luck_multiplier)})
        end
    end
end
```

这里我们只是把 `v` 乘以我们的 `luck_multiplier`，它就应该如预期般起作用。有了这个我们就可以继续实现 `increased_luck_while_boosting` 被动，像这样：

```lua
function Player:onBoostStart()
    ...
    if self.increased_luck_while_boosting then 
    	self.luck_boosting = true
    	self.luck_multiplier = self.luck_multiplier*2
    	self:generateChances()
    end
end

function Player:onBoostEnd()
    ...
    if self.increased_luck_while_boosting and self.luck_boosting then
    	self.luck_boosting = false
    	self.luck_multiplier = self.luck_multiplier/2
    	self:generateChances()
    end
end
```

这里我们像最初对 `HasteArea` 对象所做的那样实现它。我们现在能这么做，是因为不会有任何其他被动给玩家幸运增益，这意味着我们不必担心多个增益可能互相覆盖。如果我们有多个被动给幸运加成，那我们就需要把它做成一个 `Stat` 对象，就像我们对 `aspd_multiplier` 所做的那样。

同样重要的是，每当我们改变幸运乘数时也要再次调用 `generateChances`，否则我们的幸运增益不会真正影响任何东西。这有个缺点，就是所有列表都会被重置，所以如果某个列表随机选出了一堆不走运的结果然后在这里被重置，它可能会再次选出一堆不走运的结果，而不是遵循 chanceList 的属性——随时间推移更不容易选出更多不走运的结果。但这是个很小的问题，我个人并不太担心。

<br>

##### HP 生成几率乘数

现在我们来看 `hp_spawn_chance_multiplier`，它提高"每当导演生成一个新资源时，那个资源是 HP"的几率。如果我们记得导演是怎么工作的，这是个相当直接的实现：

```lua
function Player:new(...)
    ...
  	
    -- Multipliers
    self.hp_spawn_chance_multiplier = 1
end
```

```lua
function Director:new(...)
    ...
  
    self.resource_spawn_chances = chanceList({'Boost', 28}, 
    {'HP', 14*current_room.player.hp_spawn_chance_multiplier}, {'SkillPoint', 58})
end
```

在第 9 篇文章里我们讲过每种资源被生成几率的计算。`resource_spawn_chances` 这个 chanceList 保存着那些几率，所以我们要做的就是确保用 `hp_spawn_chance_multiplier` 来按乘数提高 HP 资源被生成的几率。

这里还有一点重要的是要在 Stage 房间里先初始化 Director 再初始化 Player，因为 Director 依赖 Player 拥有的变量，而 Player 完全不依赖 Director。

<br>

**150. (CONTENT)** 实现 `spawn_sp_chance_multiplier` 被动。

**151. (CONTENT)** 实现 `spawn_boost_chance_multiplier` 被动。

<br>

鉴于我们目前实现的一切，接下来这些练习可以看作挑战。它们大部分方面的实现我都没讲过，但和到目前为止我们做过的一切相比它们相当简单，所以应该很直接。

<br>

**152. (CONTENT)** 实现 `drop_double_ammo_chance` 被动。每当敌人死亡时，它有机会创建两个 Ammo 对象而不是一个。

**153. (CONTENT)** 实现 `attack_twice_chance` 被动。每当玩家攻击时，有机会调用 `shoot` 函数两次。

**154. (CONTENT)** 实现 `spawn_double_hp_chance` 被动。每当 Director 生成一个 HP 资源时，有机会创建两个 HP 对象而不是一个。

**155. (CONTENT)** 实现 `spawn_double_sp_chance` 被动。每当 Director 生成一个 SkillPoint 资源时，有机会创建两个 SkillPoint 对象而不是一个。

**156. (CONTENT)** 实现 `gain_double_sp_chance` 被动。每当玩家收集一个 SkillPoint 资源时，有机会获得两个技能点而不是一个。

<br>

##### 敌人生成速率

`enemy_spawn_rate_multiplier` 将控制 Director 多快改变难度。默认是每 22 秒一次，但如果 `enemy_spawn_rate_multiplier` 是 2，那么会变成每 11 秒一次。这是另一个相当直接的实现：

```lua
function Player:new(...)
    ...
  	
    -- Multipliers
    self.enemy_spawn_rate_multiplier = 1
end
```

```lua
function Director:update(dt)
    ...
  	
    -- Difficulty
    self.round_timer = self.round_timer + dt
    if self.round_timer > self.round_duration/self.stage.player.enemy_spawn_rate_multiplier then
        ...
    end
end
```

所以这里我们只是用 `enemy_spawn_rate_multiplier` 去除 `round_duration` 来得到目标回合时长。

<br>

**157. (CONTENT)** 实现 `resource_spawn_rate_multiplier` 被动。

**158. (CONTENT)** 实现 `attack_spawn_rate_multiplier` 被动。

<br>

这里还有一些被动的练习。它们大多是一些归不进之前讲过的任何被动类别的乘数，但应该很容易实现。

**159. (CONTENT)** 实现 `turn_rate_multiplier` 被动。这是一个提高或降低玩家飞船转向速度的被动。

**160. (CONTENT)** 实现 `boost_effectiveness_multiplier` 被动。这是一个提高或降低 Boost 效果的被动。这意味着如果这个变量的值是 2，Boost 会比之前快一倍或慢一倍。

**161. (CONTENT)** 实现 `projectile_size_multiplier` 被动。这是一个提高或降低投射物尺寸的被动。

**162. (CONTENT)** 实现 `boost_recharge_rate_multiplier` 被动。这是一个提高或降低 Boost 恢复速度的被动。

**163. (CONTENT)** 实现 `invulnerability_time_multiplier` 被动。这是一个提高或降低玩家受击后无敌时长的被动。

**164. (CONTENT)** 实现 `ammo_consumption_multiplier` 被动。这是一个提高或降低所有攻击消耗弹药量的被动。

**165. (CONTENT)** 实现 `size_multiplier` 被动。这是一个提高或降低玩家飞船尺寸的被动。注意所有飞船拖尾的位置，以及投射物被发射时的位置，都需要相应地改变。

**166. (CONTENT)** 实现 `stat_boost_duration_multiplier` 被动。这是一个提高或降低给玩家的临时增益持续时间的被动。

<br>

##### 投射物被动

现在我们专注于几个投射物被动。这些被动会以某种根本性的方式改变我们投射物的行为。同样的思路也可以实现在 `EnemyProjectile` 对象上，然后我们就能创造一些使用其中某些特性的敌人。比如，有一个被动让你的投射物绕着你转而不是直线飞行。后面我们会加一个也有大量投射物绕着它转的敌人，两种情况下背后的技术是一样的。

##### 90 度变向

我们把这个被动叫 `projectile_ninety_degree_change`，它会做的是让投射物的角度周期性地改变 90 度。看起来是这样：

<p align="center">
<img src="https://i.imgur.com/fK7r7pm.gif" alt="教程配图">
</p>

注意投射物大致沿着它被射出时的方向移动，但它的角度每次都快速改变 90 度。这意味着角度改变并不是完全随机决定的，我们必须对此动点脑筋。

我们处理它的基本办法是让 `projectile_ninety_degree_change` 是一个布尔值，当它为 true 时应用这个效果。因为我们要在 `Projectile` 类里应用这个效果，对于如何读取玩家的 `projectile_ninety_degree_change` 变量是否为 true 我们有两个选择：要么在 `shoot` 函数里创建新投射物时通过 `opts` 表传进来，要么通过 `current_room.player` 直接访问玩家读取它。我会选第二种方案，因为它更简单而且没有什么真正的缺点，除了将来我们把这部分代码移到 `EnemyProjectile` 时得把 `current_room.player` 改成别的。整体看起来会是这样：

```lua
function Player:new(...)
    ...
  	
    -- Booleans
    self.projectile_ninety_degree_change = false
end
```

```lua
function Projectile:new(...)
    ...

    if current_room.player.projectile_ninety_degree_change then

    end
end
```

现在我们要在 Projectile 构造函数的条件里做的是每次都把投射物的角度改变 90 度，但同时尊重它的原始方向。我们可以做的是先随机把角度改变 90 度或 -90 度。这看起来是这样：

```lua
function Projectile:new(...)
    ...

    if current_room.player.projectile_ninety_degree_change then
        self.timer:after(0.2, function()
      	    self.ninety_degree_direction = table.random({-1, 1})
            self.r = self.r + self.ninety_degree_direction*math.pi/2
      	end)
    end
end
```

<p align="center">
<img src="https://i.imgur.com/SDjIWHX.gif" alt="教程配图">
</p>

现在我们需要搞清楚怎样让投射物朝另一个方向转，然后再转回来，如此往复。事实证明由于这是一个会永远发生的周期性事件，我们可以用 `timer:every`：

```lua
function Projectile:new(...)
    ...
  	
    if current_room.player.projectile_ninety_degree_change then
        self.timer:after(0.2, function()
      	    self.ninety_degree_direction = table.random({-1, 1})
            self.r = self.r + self.ninety_degree_direction*math.pi/2
            self.timer:every('ninety_degree_first', 0.25, function()
                self.r = self.r - self.ninety_degree_direction*math.pi/2
                self.timer:after('ninety_degree_second', 0.1, function()
                    self.r = self.r - self.ninety_degree_direction*math.pi/2
                    self.ninety_degree_direction = -1*self.ninety_degree_direction
                end)
            end)
      	end)
    end
end
```

一开始我们把投射物转向和最初相反的方向，这意味着它现在朝向原来的角度。然后，仅仅 0.1 秒后，我们再把它朝那个方向转一次，使它朝向和第一次转向时相反的方向。所以，如果它是朝右射出的，发生的事情是：0.2 秒后它转向上，0.25 秒后它转回右，0.1 秒后它转向下，然后 0.25 秒后重复——先转右再转上，再转右再转下，如此循环。

重要的是，在每个 `every` 循环的末尾我们改变它应该转向的方向，否则它不会在上下之间振荡，而会一直往上/往下走而不是走直线。这一切加起来像这样：

<p align="center">
<img src="https://i.imgur.com/aEwGupm.gif" alt="教程配图">
</p>

<br>

**167. (CONTENT)** 实现 `projectile_random_degree_change` 被动，它改为随机改变投射物的角度。和 90 度那个不同，这个里的投射物不需要保持原来的方向。

**168. (CONTENT)** 实现 `angle_change_frequency_multiplier` 被动。这是一个提高或降低前两个被动中角度改变速度的被动。比如，如果 `angle_change_frequency_multiplier` 是 2，那么角度不再是每 0.25 和 0.1 秒改变一次，而是每 0.125 和 0.05 秒改变一次。

<br>

##### 波浪形投射物

我们不用突兀地改变投射物的角度，而是可以用 `timer:tween` 函数柔和地做，这样我们就能得到一种看起来像这样的波浪形投射物效果：

<p align="center">
<img src="https://i.imgur.com/EaOUWxr.gif" alt="教程配图">
</p>

思路几乎和之前的例子一样，只是改用 `timer:tween`：

```lua
function Projectile:new(...)
    ...
  	
    if current_room.player.wavy_projectiles then
        local direction = table.random({-1, 1})
        self.timer:tween(0.25, self, {r = self.r + direction*math.pi/8}, 'linear', function()
            self.timer:tween(0.25, self, {r = self.r - direction*math.pi/4}, 'linear')
        end)
        self.timer:every(0.75, function()
            self.timer:tween(0.25, self, {r = self.r + direction*math.pi/4}, 'linear',  function()
                self.timer:tween(0.5, self, {r = self.r - direction*math.pi/4}, 'linear')
            end)
        end)
    end
end
```

由于 `timer:every` 的工作方式是：在初始时长之前它不会开始执行其函数，所以我们先手动做一次循环迭代，然后之后由 every 循环接管。在第一次迭代里我们还用 math.pi/8 作为初始值而不是 math.pi/4，因为我们只想让投射物 tween 到平时的一半，因为它起点在中间位置（因为它刚从玩家那里射出），而不是在振荡的任一边缘。

<br>

**169. (CONTENT)** 实现 `projectile_waviness_multiplier` 被动。这是一个提高或降低投射物 tween 时应达到的目标角度的被动。比如，如果 `projectile_waviness_multiplier` 是 2，那么它路径的弧会是正常的两倍大。

<br>

##### 加速与减速

现在我们来做几个改变投射物速度的被动。第一个是"快 -> 慢"，第二个是"慢 -> 快"，意思是投射物以快或慢的速度开始，然后过渡到慢或快的速度。这是"快 -> 慢"的样子：

<p align="center">
<img src="https://i.imgur.com/kbxgfcu.gif" alt="教程配图">
</p>

我们实现它的方式相当直接。对"快 -> 慢"我们快速把速度 tween 到初始值的两倍，然后过一会儿把它 tween 回初始值的一半。对另一个我们只是做相反的事。

```lua
function Projectile:new(...)
    ...
  	
    if current_room.player.fast_slow then
        local initial_v = self.v
        self.timer:tween('fast_slow_first', 0.2, self, {v = 2*initial_v}, 'in-out-cubic', function()
            self.timer:tween('fast_slow_second', 0.3, self, {v = initial_v/2}, 'linear')
        end)
    end

    if current_room.player.slow_fast then
        local initial_v = self.v
        self.timer:tween('slow_fast_first', 0.2, self, {v = initial_v/2}, 'in-out-cubic', function()
            self.timer:tween('slow_fast_second', 0.3, self, {v = 2*initial_v}, 'linear')
        end)
    end
end
```

<br>

**170. (CONTENT)** 实现 `projectile_acceleration_multiplier` 被动。这是一个控制投射物在变成比原值更高的速度时加速快慢的被动。

**171. (CONTENT)** 实现 `projectile_deceleration_multiplier` 被动。这是一个控制投射物在变成比原值更低的速度时减速快慢的被动。

<br>

##### 护盾投射物

这个比其他几个稍微复杂一点，因为它有更多活动部件，但[这是最终结果应该的样子](https://i.imgur.com/I30xsB9.gif)。如你所见，投射物绕着玩家转，还多少继承了它的移动方向。我们实现这个的办法是使用圆的[参数方程](https://mathworld.wolfram.com/ParametricEquations.html)。一般来说，如果我们想让 A 以半径 R 绕 B 转，可以这样做：

```lua
Ax = Bx + R*math.cos(time)
Ay = By + R*math.sin(time)
```

其中 `time` 是一个随时间推移而增长的变量。在实现这个之前我们先把其他东西设置好。`shield_projectile_chance` 将是一个几率型变量而不是布尔值，意味着每次创建新投射物时它都有机会绕着玩家转。

```lua
function Player:new(...)
    ...
  	
    -- Chances
    self.shield_projectile_chance = 0
end

function Player:shoot()
    ...
    local shield = self.chances.shield_projectile_chance:next()
  	
    if self.attack == 'Neutral' then
        self.area:addGameObject('Projectile', self.x + 1.5*d*math.cos(self.r), 
        self.y + 1.5*d*math.sin(self.r), {r = self.r, attack = self.attack, shield = shield})
	...
end
```

这里我们定义 `shield` 变量，用它来判定这个投射物是否应该绕着玩家转，然后我们把它传进 `addGameObject` 调用的 `opts` 表里。这里我们必须对每种攻击类型重复这一步。因为将来我们还得做类似的改动，我们现在不如这样做：

```lua
function Player:shoot()
    ...
  	
    local mods = {
        shield = self.chances.shield_projectile_chance:next()
    }

    if self.attack == 'Neutral' then
        self.area:addGameObject('Projectile', self.x + 1.5*d*math.cos(self.r), 
        self.y + 1.5*d*math.sin(self.r), table.merge({r = self.r, attack = self.attack}, mods))
        ...
end
```

这样以后我们只需要往 `mods` 表里加东西即可。`table.merge` 函数还没定义，但根据我们这里使用它的方式你能猜到它是干什么的。

```lua
function table.merge(t1, t2)
    local new_table = {}
    for k, v in pairs(t2) do new_table[k] = v end
    for k, v in pairs(t1) do new_table[k] = v end
    return new_table
end
```

它只是把两张表连同它们所有的值合并成一张新表然后返回。

现在我们可以开始实现 `shield` 功能了。首先我们想定义几个变量，比如半径、环绕速度等等。目前我先这样定义它们：

```lua
function Projectile:new(...)
    ...
  	
    if self.shield then
        self.orbit_distance = random(32, 64)
        self.orbit_speed = random(-6, 6)
        self.orbit_offset = random(0, 2*math.pi)
    end
end
```

`orbit_distance` 表示绕玩家的半径。`orbit_speed` 会乘以 `time`，这意味着绝对值越大会让它走得越快，越小则越慢。负值会让投射物朝另一个方向转，这增加了一些随机性。`orbit_offset` 是每个投射物会拥有的初始角度偏移。这也增加了一些随机性，并防止所有投射物都从大致相同的位置开始。现在这些都定义好了，我们可以把圆的参数方程应用到投射物的位置上：

```lua
function Projectile:update(dt)
    ...
  
    -- Shield
    if self.shield then
        local player = current_room.player
        self.collider:setPosition(
      	player.x + self.orbit_distance*math.cos(self.orbit_speed*time + self.orbit_offset),
      	player.y + self.orbit_distance*math.sin(self.orbit_speed*time + self.orbit_offset))
    end
  	
    ...
end
```

重要的是把这段放在我们可能进行的任何其他 `setLinearVelocity` 调用之后，否则事情就行不通。我们也别忘了添加全局 `time` 变量并每帧用 `dt` 增加它。如果做得正确，它应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/VhzMvvS.gif" alt="教程配图">
</p>

这样能完成任务但看起来不对。主要问题在于投射物的角度没有考虑绕玩家的旋转。一个修复办法是保存投射物上一帧的位置，然后取"当前位置减上一个位置"所构成的向量的角度。代码胜过千言万语，所以看起来是这样：

```lua
function Projectile:new(...)
    ...
  	
    self.previous_x, self.previous_y = self.collider:getPosition()
end

function Projectile:update(dt)
    ...
  	
    -- Shield
    if self.shield then
        ...
        local x, y = self.collider:getPosition()
        local dx, dy = x - self.previous_x, y - self.previous_y
        self.r = Vector(dx, dy):angle()
    end

    ...
  
    -- At the very end of the update function
    self.previous_x, self.previous_y = self.collider:getPosition()
end
```

这样我们把 `r` 变量设为投射物的角度，同时考虑了它的旋转。因为我们用 `setLinearVelocity` 并使用那个角度，这意味着当我们在 `Projectile:draw` 里绘制投射物、用 `Vector(self.collider:getLinearVelocity()):angle())` 取得方向时，一切都会根据我们设置的 `r` 变量来设定。所以整体看起来像这样：

<p align="center">
<img src="https://i.imgur.com/w9AE35Q.gif" alt="教程配图">
</p>

这看起来差不多了。上面 gif 里能看到的一个小问题是，投射物被射出时，如果它们变成护盾投射物，不会立刻变。有 1-2 帧的延迟，它们看起来像普通投射物，然后消失并出现在绕着玩家转的位置。一个修复办法是让所有护盾投射物隐藏 1-2 帧然后再显示：

```lua
function Projectile:new(...)
    ...
  	
    if self.shield then
        ...
    	self.invisible = true
    	self.timer:after(0.05, function() self.invisible = false end)
    end
end

function Projectile:draw()
    if self.invisible then return end
    ...
end
```

最后，护盾投射物如果能一直待在那里直到撞到敌人会相当 OP，所以我们需要给投射物加一个持续时间，在那段时长结束后投射物会被杀死：

```lua
function Projectile:new(...)
    ...
  	
    if self.shield then
    	...
    	self.timer:after(6, function() self:die() end)
    end
end
```

这样我们的护盾投射物在存在 6 秒后会消失。

<br>

#### 结语

我就写到这里，因为我用来写这篇文章的编辑器已经开始被文章的大小卡住了。下一篇文章我们会继续实现更多被动技能，以及添加所有玩家攻击、敌人和与之相关的被动。下一篇文章也标志着游戏中所有内容的实现结束，而之后的那些将专注于如何把那些内容呈现给玩家（技能树和控制台房间）。

<br>

---

* ### [BYTEPATH on Steam](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [Tutorial files](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-10/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-12/)
