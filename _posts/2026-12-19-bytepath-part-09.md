---
title: 构建一款完整的游戏：BYTEPATH 教程：第 9 部分 - 导演与游戏流程
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 10/16 部分：导演与游戏流程）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 10/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

本文我们会以最少的内容完成整个游戏的基础实现。我们讲 Director，也就是处理敌人和资源生成的代码。然后讲玩家死亡后如何重启游戏。之后处理一个基础的分数系统，以及一些基础 UI，让玩家能知道自己的各项属性。

<br>

#### Director

Director 是控制游戏中敌人、攻击和资源创建的那段代码。游戏的目标是尽可能活得久、拿到尽可能高的分数，而挑战来自不断增多、不断变难的敌人。这个难度完全由我们现在开始写的这段代码控制。

Director 要遵循的规则有点简单：

1.  每 22 秒难度上升一次；

2.  在每个难度持续期间，敌人基于一个点数系统生成：

    *   每个难度（或每一轮）都有一定数量的可用点数；
    *   敌人消耗固定数量的点数（越难的敌人消耗越多）；
    *   难度越高可用点数越多；
    *   在这一轮的持续时间内，随机选择敌人生成，直到点数用完。

3.  每 16 秒生成一个资源（HP、SP 或 Boost）；

4.  每 30 秒生成一个攻击。

<br>

我们先创建 `Director` 对象，它只是个普通对象（不是那种继承自 GameObject、要在 Area 里使用的对象），我们把代码放在里面：

```lua
Director = Object:extend()

function Director:new(stage)
    self.stage = stage
end

function Director:update(dt)
  
end
```

创建后我们可以这样在 Stage 房间里实例化它：

```lua
function Stage:new()
    ...
    self.director = Director(self)
end

function Stage:update(dt)
    self.director:update(dt)
    ...
end
```

我们希望 Director 对象持有对 Stage 房间的引用，因为我们需要它来生成敌人和资源，而唯一的方法是通过 `stage.area`。Director 也有计时需求，所以需要相应地被 update。

先处理规则 1，我们可以只定义一个简单的 `difficulty` 属性，再加几个额外属性来处理这个属性何时上升的计时。这段计时代码和我们对玩家 boost 或周期机制所做的完全一样。

```lua
function Director:new(...)
    ...

    self.difficulty = 1
    self.round_duration = 22
    self.round_timer = 0
end

function Director:update(dt)
    self.round_timer = self.round_timer + dt
    if self.round_timer > self.round_duration then
        self.round_timer = 0
        self.difficulty = self.difficulty + 1
        self:setEnemySpawnsForThisRound()
    end
end
```

这样 `difficulty` 每 22 秒上升一次，符合我们对规则 1 的描述。另外这里我们还调用了一个叫 `setEnemySpawnsForThisRound` 的函数，规则 2 基本上就是在那里实现的。

规则 2 的第一部分是每个难度都有一定数量的点数可用。这里我们要弄清的第一件事是游戏要有多少个难度，以及这些点数是手动定义还是通过某个公式定义。我决定用后者，让游戏本质上是无限的、越来越难，直到玩家再也应付不了。所以为此我决定游戏有 1024 个难度，因为这是个足够大的数，几乎不可能有人打到那里。

每个难度点数的数量通过一个简单公式定义，这个公式是我通过试错、看什么感觉最好得出的。同样，这类东西更偏设计方面，所以我不想在我的推理上花太多时间，但如果你觉得自己能做得更好，应该在这里试试自己的想法。

我决定的做法是通过这个公式：

*   难度 1 有 16 点；
*   从难度 2 起按 4 步为一个周期遵循以下公式：
    *   难度 *i* 有难度 *i-1* 的点数 + 8
    *   难度 *i+1* 有难度 *i* 的点数
    *   难度 *i+2* 有难度 *(i+1)/1.5*
    *   难度 *i+3* 有难度 *(i+2)\*2*

写成代码像这样：

```lua
function Director:new(...)
    ...
  
    self.difficulty_to_points = {}
    self.difficulty_to_points[1] = 16
    for i = 2, 1024, 4 do
        self.difficulty_to_points[i] = self.difficulty_to_points[i-1] + 8
        self.difficulty_to_points[i+1] = self.difficulty_to_points[i]
        self.difficulty_to_points[i+2] = math.floor(self.difficulty_to_points[i+1]/1.5)
        self.difficulty_to_points[i+3] = math.floor(self.difficulty_to_points[i+2]*2)
    end
end
```

比如，前 14 个难度的点数数量看起来像这样：

```lua
Difficulty - Points
1 - 16
2 - 24
3 - 24
4 - 16
5 - 32
6 - 40
7 - 40
8 - 26
9 - 56
10 - 64
11 - 64
12 - 42
13 - 84
```

所以发生的是：一开始某个点数水平持续大约 3 轮，然后下降 1 轮，接着在下一轮大幅跃升，成为持续约 3 轮的新高原，然后这样永远重复。这形成了一个不错的“常态化 → 松弛 → 强化”循环，玩起来感觉还行。

点数增长的方式也遵循一个相当严苛而快速的规则，比如在难度 40 时一轮大约由 400 点组成。由于敌人消耗固定点数、而每一轮必须花光给定的点数，游戏很快变得压倒性的难，所以在某个点上玩家再也赢不了，不过没关系，因为我们就是这么设计游戏的，而且这本质上就是个在这样条件下争取最高分的游戏。

现在这个理清了，我们可以尝试规则 2 的第二部分，也就是定义每个敌人应该消耗多少。目前我们只实现了两个敌人，所以这相当简单，但等我们实现了更多敌人，会在另一篇文章里回来把它填充得更完整。它现在可以像这样：

```lua
function Director:new(...)
    ...
    self.enemy_to_points = {
        ['Rock'] = 1,
        ['Shooter'] = 2,
    }
end
```

这是张简单的表，给定一个敌人名字，我们就得到生成它要消耗的点数。

规则 2 的最后一部分和 `setEnemySpawnsForThisRound` 函数的实现有关。不过在讲到它之前，我必须先介绍一个非常重要的构造，我们在整个游戏里只要涉及机会和概率就会用到它。

<br>

##### ChanceList

假设你想让 X 有 25% 的概率发生、Y 有 25% 的概率发生、Z 有 50% 的概率发生。通常你会用像 `love.math.random` 这样的函数，让它生成 1 到 100 之间的一个值，然后看这个数落在哪里。如果低于 25 就说 X 事件发生，如果在 25 到 50 之间就说 Y 事件发生，如果高于 50 就说 Z 事件发生。

但这样做有个大问题：比如我们无法确定如果运行 `love.math.random` 100 次，X 实际上会发生 25 次。如果运行 10000 次也许会接近那个 25% 的概率，但我们常常希望对局面有远比这更多的控制。所以一个简单的解决办法是创建我所谓的 `chanceList`。

chanceList 的工作方式是：你生成一张包含 1 到 100 之间数值的列表。然后每当你想在这张列表上取一个随机值时，调用一个叫 `next` 的函数。这个函数会给你里面的一个随机数，假设它给你 28。这意味着 Y 事件发生了。区别在于，一旦我们调用那个函数，我们还会把选中的那个随机数从列表里移除。这本质上意味着 28 再也不会出现，而 Y 事件现在发生的概率比另外两个事件略低。随着我们越来越多地调用 `next`，列表会越来越空，当它完全空的时候我们就重新生成那 100 个数。

这样我们就能确保 X 事件恰好发生 25 次、Y 事件恰好发生 25 次、Z 事件恰好发生 50 次。我们也能让它不生成 100 个数，而是生成 20 个。那样的话 X 事件会发生 5 次、Y 发生 5 次、Z 发生 10 次。

这个想法的接口用起来相当简单，看起来像这样：

```lua
events = chanceList({'X', 25}, {'Y', 25}, {'Z', 50})
for i = 1, 100 do
    print(events:next()) --> will print X 25 times, Y 25 times and Z 50 times
end
```

```lua
events = chanceList({'X', 5}, {'Y', 5}, {'Z', 10})
for i = 1, 20 do
    print(events:next()) --> will print X 5 times, Y 5 times and Z 10 times
end
```

```lua
events = chanceList({'X', 5}, {'Y', 5}, {'Z', 10})
for i = 1, 40 do
    print(events:next()) --> will print X 10 times, Y 10 times and Z 20 times
end
```

我们要在 `utils.lua` 里创建 `chanceList` 函数，在其中会用到第 2 篇教程讲过的一些 Lua 特性。确保你对那些内容还是熟悉的！

我们首先要意识到的是，这个函数会返回某种对象，我们应该能在它上面调用 `next` 函数。最简单的办法就是让那个对象是一张简单的表，像这样：

```lua
function chanceList(...)
    return {
        next = function(self)

        end
    }
end
```

这里我们把所有可能的取值和机会的定义作为 `...` 接收，稍后会更详细处理它们。然后我们返回一张表，里面有个叫 `next` 的函数。这个函数接收 `self` 作为它唯一的参数，因为如我们所知，用 `:` 调用函数会把自身作为第一个参数传进去。所以本质上，在 `next` 函数内部，`self` 指的是 `chanceList` 返回的那张表。

在定义 `next` 函数里面做什么之前，我们可以先定义这张表会有的几个属性。第一个是真正的 `chance_list`，它将包含 `next` 要返回的值：

```lua
function chanceList(...)
    return {
    	chance_list = {},
        next = function(self)

        end
    }
end
```

这张表一开始是空的，会在 `next` 函数里被填充。比如在这个例子中：

```lua
events = chanceList({'X', 3}, {'Y', 3}, {'Z', 4})
```

`chance_list` 属性看起来会像这样：

```lua
.chance_list = {'X', 'X', 'X', 'Y', 'Y', 'Y', 'Z', 'Z', 'Z', 'Z'}
```

我们需要的另一个属性叫 `chance_definitions`，它保存传给 `chanceList` 函数的所有取值和机会：

```lua
function chanceList(...)
    return {
    	chance_list = {},
    	chance_definitions = {...},
        next = function(self)

        end
    }
end
```

这就是我们需要的全部了。现在可以进入 `next` 函数。我们希望这个函数有两个行为：根据 `chance_definitions` 里描述的机会返回一个随机值，以及当内部 `chance_list` 到达 0 个元素时重新生成它。假设列表里已经填好了元素，我们可以这样处理前一个行为：

```lua
next = function(self)
    return table.remove(self.chance_list, love.math.random(1, #self.chance_list))
end
```

我们只是在 `chance_list` 表里随机选一个元素然后返回它。由于元素在里面的排布方式，我们之前对它应该如何工作的所有约束都被遵守了。

现在是最重要的部分：我们实际上如何构建 `chance_list` 表。事实证明，我们可以用同一段代码在最初构建这张列表，以及在它因反复使用而清空时重建。看起来像这样：

```lua
next = function(self)
    if #self.chance_list == 0 then
        for _, chance_definition in ipairs(self.chance_definitions) do
      	    for i = 1, chance_definition[2] do 
                table.insert(self.chance_list, chance_definition[1]) 
      	    end
    	end
    end
    return table.remove(self.chance_list, love.math.random(1, #self.chance_list))
end
```

我们在这里做的是先弄清 `chance_list` 的大小是不是 0。当我们第一次调用 `next` 时，以及在我们多次调用把它清空后，这个条件都会为真。如果为真，我们就开始遍历 `chance_definitions` 表，它包含一些我们叫 `chance_definition` 的表，里面有取值和该值的机会。所以如果我们这样调用 `chanceList` 函数：

```lua
events = chanceList({'X', 3}, {'Y', 3}, {'Z', 4})
```

`chance_definitions` 表看起来像这样：

{% raw %}
```lua
.chance_definitions = {{'X', 3}, {'Y', 3}, {'Z', 4}}
```
{% endraw %}

所以每当我们遍历这张列表，`chance_definitions[1]` 指的是取值，`chance_definitions[2]` 指的是该值在 `chance_list` 里出现的次数。知道了这些，要填满列表我们只要把 `chance_definition[1]` 往 `chance_list` 里插入 `chance_definition[2]` 次即可。我们对 `chance_definitions` 里的所有表都这么做。

所以如果我们现在试一下，会看到它有效：

```lua
events = chanceList({'X', 2}, {'Y', 2}, {'Z', 4})
for i = 1, 16 do
    print(events:next())
end
```

<br>

##### Director

现在回到 Director，我们想实现规则 2 的最后一部分，也就是 `setEnemySpawnsForThisRound` 的实现。为此我们要做的第一件事是定义每个敌人的生成机会。不同难度会有不同的生成机会，我们要至少手动定义前几个难度。之后的难度会 somewhat 随机地定义，因为它们点数太多，反正玩家都会被压垮。

所以前几个难度可以像这样：

```lua
function Director:new(...)
    ...
    self.enemy_spawn_chances = {
        [1] = chanceList({'Rock', 1}),
        [2] = chanceList({'Rock', 8}, {'Shooter', 4}),
        [3] = chanceList({'Rock', 8}, {'Shooter', 8}),
        [4] = chanceList({'Rock', 4}, {'Shooter', 8}),
    }
end
```

这些不是最终数值，只是个例子。所以在第一难度只会生成 Rock，第二难度也会生成 Shooter 但数量比 Rock 少，第三难度两者大致相同，最后第四难度生成的 Shooter 比 Rock 多。

对于难度 5 到 1024，我们可以给每个敌人分配有点随机的概率，像这样：

```lua
function Director:new(...)
    ...
    for i = 5, 1024 do
        self.enemy_spawn_chances[i] = chanceList(
      	    {'Rock', love.math.random(2, 12)}, 
      	    {'Shooter', love.math.random(2, 12)}
    	)
    end
end
```

当我们实现更多敌人时，会手动做前 16 个难度，难度 17 之后就有点随机地做。一般来说，一个技能树完全点满的玩家不会经常打到难度 16 之后，所以这是个不错的停止点。

现在来看 `setEnemySpawnsForThisRound` 函数。我们要做的第一件事是根据 `enemy_spawn_chances` 表在列表里创建敌人，直到这个难度的点数用完。可以像这样：

```lua
function Director:setEnemySpawnsForThisRound()
    local points = self.difficulty_to_points[self.difficulty]

    -- Find enemies
    local enemy_list = {}
    while points > 0 do
        local enemy = self.enemy_spawn_chances[self.difficulty]:next()
        points = points - self.enemy_to_points[enemy]
        table.insert(enemy_list, enemy)
    end
end
```

这样局部的 `enemy_list` 表会根据当前难度的概率被 `Rock` 和 `Shooter` 字符串填满。我们把它放在一个 while 循环里，当剩余点数到 0 时停止。

在这之后，我们需要决定在这一轮 22 秒的持续时间内，`enemy_list` 表里这些敌人各自什么时候生成。可以像这样：

```lua
function Director:setEnemySpawnsForThisRound()
    ...
  
    -- Find enemies spawn times
    local enemy_spawn_times = {}
    for i = 1, #enemy_list do 
    	enemy_spawn_times[i] = random(0, self.round_duration) 
    end
    table.sort(enemy_spawn_times, function(a, b) return a < b end)
end
```

这里我们让 `enemy_list` 里的每个敌人都被分配一个 0 到 `round_duration` 之间的随机数，并存进 `enemy_spawn_times` 表。我们进一步对这张表排序，让值按顺序排列。所以如果我们的 `enemy_list` 表看起来像这样：

```lua
.enemy_list = {'Rock', 'Shooter', 'Rock'}
```

我们的 `enemy_spawn_times` 表会像这样：

```lua
.enemy_spawn_times = {2.5, 8.4, 14.8}
```

这意味着一个 Rock 会在这一轮开始后 2.5 秒生成，一个 Shooter 在 8.4 秒生成，另一个 Rock 在 14.8 秒生成。

最后，现在我们必须真正用 `timer:after` 调用来设置敌人生成：

```lua
function Director:setEnemySpawnsForThisRound()
    ...

    -- Set spawn enemy timer
    for i = 1, #enemy_spawn_times do
        self.timer:after(enemy_spawn_times[i], function()
            self.stage.area:addGameObject(enemy_list[i])
        end)
    end
end
```

这应该相当直观。我们遍历 `enemy_spawn_times` 列表，根据里面的数字设置 `enemy_list` 里的敌人生成。最后要做的是在游戏开始时调用这个函数一次：

```lua
function Director:new(...)
    ...
    self:setEnemySpawnsForThisRound()
end
```

如果我们不这么做，敌人只会在 22 秒后才开始生成。我们也可以在开始时加一个 Attack 资源的生成，让玩家从一开始就有机换攻击，不过这不是必须的。总之，如果你现在运行一切，应该会像我们预期的那样工作！

Director 就先讲到这里，等我们给游戏加了更多内容后，会在以后的文章里再回来！

<br>

##### Director 练习

**116. (CONTENT)** 实现规则 3。它的工作方式应该和规则 1 一样，只不过不是难度上升，而是生成列出的 3 种资源之一。每种资源生成的机会应该遵循这个定义：

```lua
function Director:new(...)
    ...
    self.resource_spawn_chances = chanceList({'Boost', 28}, {'HP', 14}, {'SkillPoint', 58})
end
```

**117. (CONTENT)** 实现规则 4。它的工作方式应该和规则 1 一样，只不过不是难度上升，而是生成一个随机攻击。

**118.** 那个负责找要生成的敌人的 while 循环有个大问题：它可能无限期地卡在死循环里。比如考虑只剩 1 点、而消耗 1 点的敌人（如 Rock）又因为该难度不生成 Rock 而无法再被生成的情况。在不改变敌人消耗、不改变一个难度的点数、也不假设敌人生成概率会处理此事（即不让所有难度总是生成 Rock 这种低消耗敌人）的前提下，找出一个通用的修复办法。

<br>

#### 游戏循环

现在讲游戏循环。我们在这里要做的是确保玩家能一遍遍玩游戏：每当玩家死亡时就从头重新开始一轮。在最终游戏里循环会稍有不同，因为一轮结束后你会被扔回 Console 房间，但由于我们现在还没做好 Console 房间，就直接重启一个 Stage 房间。这也是检查内存问题的好地方，因为我们会一遍遍重启 Stage 房间、而游戏已经被彻底玩过一遍了。

由于我们组织代码的方式，做这件事出奇地简单。我们会在 Stage 类里定义一个 `finish` 函数，它负责用 `gotoRoom` 切换到另一个 Stage 房间。这个函数看起来像这样：

```lua
function Stage:finish()
    timer:after(1, function()
        gotoRoom('Stage')
    end)
end
```

`gotoRoom` 会负责销毁之前的 Stage 实例并创建新的，所以我们不用在这里手动到处销毁对象。唯一要操心的是在 Stage 类的 destroy 函数里把 `player` 属性设为 `nil`，否则 Player 对象不会被正确回收。

`finish` 函数可以在玩家死亡时由 Player 对象自己调用：

```lua
function Player:die()
    ...
    current_room:finish()
end
```

我们知道 `current_room` 是个持有当前激活房间的全局变量，而当玩家的 `die` 函数被调用时，唯一可能激活的房间就是 Stage，所以这样很合适。如果你运行这一切，会看到它像预期那样工作。玩家死亡后，1 秒后新的 Stage 房间开始，你可以立刻继续玩。

注意这之所以这么简单，是因为我们用 Rooms 和 Areas 的概念组织了游戏。如果我们以不同方式组织代码，这会难得多，而我认为这正是很多人在用 LÖVE 做游戏时迷失的地方。因为你可以用任何方式组织代码，所以很容易采用一种让重置玩法这类事情并不简单的做法。所以理解我们如何架构一切所扮演的角色很重要。

<br>

#### 分数

游戏的主要目标是拿到尽可能高的分数，所以我们需要一个分数系统。和我们已经做的其它一切相比，这个也相当简单。目前我们要做的就是在 Stage 类里创建一个 `score` 属性，记录我们这一轮做得多好。游戏结束后这个分数会被存到别的地方，然后我们就能把它和历史最高分比较。现在我们跳过比较分数这第二部分，只专注于把基础打好。

```lua
function Stage:new()
    ...
    self.score = 0
end
```

然后每当有该加分的事情发生我们就增加分数。目前所有的分数规则如下：

1.  收集一个弹药资源加 50 分
2.  收集一个 boost 资源加 150 分
3.  收集一个技能点资源加 250 分
4.  收集一个攻击资源加 500 分
5.  击杀一个 Rock 加 100 分
6.  击杀一个 Shooter 加 150 分

所以规则 1 的做法会像这样：

```lua
function Player:addAmmo(amount)
    self.ammo = math.min(self.ammo + amount, self.max_ammo)
    current_room.score = current_room.score + 50
end
```

我们只要去事件发生时最明显的地方（这里是 `addAmmo` 函数），然后把改变分数的代码加在那里。和 `finish` 函数一样，这里我们可以通过 `current_room` 访问 Stage 房间，因为这种情况下唯一可能激活的就是 Stage 房间。

##### 分数练习

**119. (CONTENT)** 实现规则 2 到 6。它们都是很简单的实现，应该和给出的示例一样。

<br>

#### UI

现在讲 UI。在最终游戏里它看起来像这样：

<p align="center">
<img src="https://i.imgur.com/emabgYF.png" alt="教程配图">
</p>

左上角是你拥有的技能点数量，右上角是你的分数，然后屏幕上下中间是玩家的基础属性。我们从分数开始。这里我们要做的就是把一个数字打印到屏幕右上角。可以像这样：

```lua
function Stage:draw()
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
        ...
  		
        love.graphics.setFont(self.font)

        -- Score
        love.graphics.setColor(default_color)
        love.graphics.print(self.score, gw - 20, 10, 0, 1, 1,
    	math.floor(self.font:getWidth(self.score)/2), self.font:getHeight()/2)
        love.graphics.setColor(255, 255, 255)
    love.graphics.setCanvas()
  
    ...
end
```

我们希望把 UI 画在其它一切之上，基本上有两种做法。要么创建一个叫 UI 之类的对象并设置它的 `depth` 属性，让它画在所有东西之上；要么就直接把所有东西画在 Stage 房间使用的 `main_canvas` 上、盖在 Area 之上。我决定用后者，但两种都行。

上面的代码里我们只是用 [`love.graphics.setFont`](https://love2d.org/wiki/love.graphics.setFont) 设置这个字体：

```lua
function Stage:new()
    ...
    self.font = fonts.m5x7_16
end
```

然后之后我们把分数画在右上角一个合适的位置。我们把它偏移文本宽度的一半，让分数以那个位置为中心、而不是从那里开始，否则当数字太大（>10000）时文本会跑到屏幕外。

技能点文本也遵循类似简单的设置，所以留作练习。

---

现在讲 UI 的另一个主要部分，也就是中间的元素。我们从 HP 开始。我们要画 3 样东西：属性的名字（这里是 "HP"）、一个显示属性填充程度的条，以及更精确显示同样信息的数字。

首先我们开始画条：

```lua
function Stage:draw()
    ...
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
        ...
  
        -- HP
        local r, g, b = unpack(hp_color)
        local hp, max_hp = self.player.hp, self.player.max_hp
        love.graphics.setColor(r, g, b)
        love.graphics.rectangle('fill', gw/2 - 52, gh - 16, 48*(hp/max_hp), 4)
        love.graphics.setColor(r - 32, g - 32, b - 32)
        love.graphics.rectangle('line', gw/2 - 52, gh - 16, 48, 4)
	love.graphics.setCanvas()
end
```

首先，我们画这个矩形的位置是 `gw/2 - 52, gh - 16`，宽度是 `48`，这意味着两个条会围绕屏幕中心绘制、中间有大约 8 像素的小间隔。由此我们还能看出右边那个条的位置是 `gw/2 + 4, gh - 16`。

我们画这个条的方式是：它是一个以 `hp_color` 为颜色的填充矩形，然后在它上面画一个颜色为 `hp_color - 32` 的轮廓。由于我们没法真正从一张表里做减法，我们必须把 `hp_color` 表拆成各个分量，再分别做减法。

唯一会以某种方式改变的是填充的那个条，它会根据 `hp/max_hp` 的比值变化。比如如果 `hp/max_hp` 是 1，表示 HP 满了。如果是 0.5，表示 `hp` 是 `max_hp` 的一半。如果是 0.25，表示是 1/4。所以如果我们把这个比值乘以条应有的宽度，就能得到一个不错的关于玩家 HP 是否充足的可视化。如果你这么做，应该看起来像这样：

<p align="center">
<img src="https://i.imgur.com/v8cBO6p.gif" alt="教程配图">
</p>

你会注意到这里当玩家获得 HP 时，条会相应变化。

现在和画分数数字类似，我们可以画 HP 文本：

```lua
function Stage:draw()
    ...
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
        ...
  
        -- HP
        ...
        love.graphics.print('HP', gw/2 - 52 + 24, gh - 24, 0, 1, 1,
    	math.floor(self.font:getWidth('HP')/2), math.floor(self.font:getHeight()/2))
	love.graphics.setCanvas()
end
```

同样，和分数一样，我们希望这段文本以 `gw/2 - 52 + 24`（也就是条的中心）为中心，所以我们要用这个字体下的文本宽度来偏移它（我们用 `getWidth` 函数做到这一点）。

最后，我们还可以比较简单地在条下面画 HP 数字：

```lua
function Stage:draw()
    ...
    love.graphics.setCanvas(self.main_canvas)
    love.graphics.clear()
        ...
  
        -- HP
        ...
        love.graphics.print(hp .. '/' .. max_hp, gw/2 - 52 + 24, gh - 6, 0, 1, 1,
    	math.floor(self.font:getWidth(hp .. '/' .. max_hp)/2),
    	math.floor(self.font:getHeight()/2))
	love.graphics.setCanvas()
end
```

这里同样的原则适用。我们希望文本居中，所以要按它的宽度偏移。这些位置大多数是通过试错得出的，所以如果你想可以尝试不同的间距。

<br>

##### UI 练习

**120. (CONTENT)** 实现 Ammo 属性的 UI。条的位置是 `gw/2 - 52, 16`。

**121. (CONTENT)** 实现 Boost 属性的 UI。条的位置是 `gw/2 + 4, 16`。

**122. (CONTENT)** 实现 Cycle 属性的 UI。条的位置是 `gw/2 + 4, gh - 16`。

<br>

#### 结语

至此我们完成了游戏第一个主要部分。这是整个游戏的基础骨架，配了最少量的内容。第二部分（接下来大约 5 篇文章）会完全专注于给游戏添加内容。文章的结构也会开始更像这篇：我展示某件事怎么做一次，然后练习就是把同样的思路应用到其它多个东西上。

不过下一篇文章会是一个小插曲，我会讲一些关于编码实践的想法，并试图为我如何架构事物、如何选择摆放所有这些代码的一些决定做出说明。如果你只关心做游戏，可以跳过它，因为它会是一篇更偏观点、和其它篇没那么直接相关于游戏本身的文章。

<br>

---

* ### [BYTEPATH on Steam](https://store.steampowered.com/app/760330/BYTEPATH/)
* ### [Tutorial files](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-08/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-10/)
