---
title: 构建一款完整的游戏：BYTEPATH 教程：第 3 部分 - 房间与区域
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一款完整的游戏：BYTEPATH 教程]
toc: true
description: 用 Lua 与 LÖVE 从零制作一款完整游戏的中文教程合集。（第 4/16 部分：房间与区域）
---

> 本文是《构建一款完整的游戏：BYTEPATH 教程》系列第 4/16 部分，译自 [BYTEPATH 教程系列](https://github.com/a327ex/blog/issues/30) [返回目录](/posts/bytepath/)

#### 简介

本文我们会介绍在真正进入游戏之前需要的一些结构性代码。我们会探讨 `Rooms`（房间）的概念，它相当于其他引擎里所说的场景。然后我们会探讨 `Area` 的概念，这是一种可以放在 Room 内部的对象管理结构。和前两篇教程一样，本文仍然没有针对游戏本身的代码，而是聚焦于更高层次的架构决策。

<br>

#### Room

Room 这个想法来自 [GameMaker 的文档](https://docs.yoyogames.com/source/dadiospice/002_reference/rooms/index.html)。当我想要弄清楚该如何解决一个游戏架构问题时，我喜欢做的一件事是看看别人是怎么解决的。在这个例子里，尽管我从未用过 GameMaker，但他们对 Room 的想法以及围绕它的那些函数给了我一些非常好的启发。

正如那里的描述所说，Room 是游戏里一切发生的地方。所有游戏对象都会在 Room 中被创建、更新和绘制，而且你可以在不同 Room 之间切换。这些 Room 也是普通对象，我会把它们放在 `rooms` 文件夹里。一个叫 `Stage` 的房间看起来像这样：

```lua
Stage = Object:extend()

function Stage:new()

end

function Stage:update(dt)

end

function Stage:draw()

end
```

<br>

#### 简单的 Rooms

最简单的形式下，这个系统只需要多一个变量和多一个函数就能工作：

```lua
function love.load()
    current_room = nil
end

function love.update(dt)
    if current_room then current_room:update(dt) end
end

function love.draw()
    if current_room then current_room:draw() end
end

function gotoRoom(room_type, ...)
    current_room = _G[room_type](...)
end
```

首先在 `love.load` 中定义了一个全局 `current_room` 变量。思路是任何时候只能有一个房间处于激活状态，所以这个变量保存当前激活房间对象的引用。然后在 `love.update` 和 `love.draw` 中，如果当前有任何房间处于激活状态，就对它进行更新和绘制。这意味着所有房间都必须定义 update 和 draw 函数。

`gotoRoom` 函数用于在不同房间之间切换。它接收一个 `room_type`，这只是一个字符串，表示要切换到的房间的类名。例如，如果有一个 `Stage` 类被定义为房间，那就意味着可以传入 `'Stage'` 字符串。这依赖于上一篇教程里设置的类自动加载机制，它把所有类都加载为全局变量。

在 Lua 中，全局变量保存在一个叫 `_G` 的全局环境表里，这意味着可以像访问普通表里的任何变量一样访问它们。如果 `Stage` 全局变量包含 Stage 类的定义，那么你可以在程序任何地方直接写 `Stage` 来访问它，也可以写 `_G['Stage']` 或 `_G.Stage`。因为我们希望能加载任意房间，所以接收 `room_type` 字符串然后通过全局表访问类定义是合理的。

所以最后，如果 `room_type` 是字符串 `'Stage'`，`gotoRoom` 函数里的那一行会解析成 `current_room = Stage(...)`，这意味着一个新的 `Stage` 房间正在被实例化。这也意味着每次切换到新房间时，新房间都是从零创建的，而前一个房间会被删除。在 Lua 中的运作方式是：当一张表不再被任何变量引用时，垃圾回收器最终会回收它。因此当前一个房间的实例不再被 `current_room` 变量引用时，它最终就会被回收。

这种设置显然有局限。例如，很多时候你并不希望在切换到新房间时把旧房间删掉，也不希望每次切换到某个房间时都从头创建它。在这种设置下无法避免这些情况。

不过对于这个游戏，我会就用这种方式。游戏只会有 3 到 4 个房间，而且这些房间彼此之间不需要连续性，也就是说它们可以从零创建，并且在你在它们之间切换时随时删除，完全没问题。

---

我们来看一个把这个系统映射到现实游戏的小例子。看看《Nuclear Throne》：

<p align="center">
<img src="https://i.imgur.com/tdw0003.png" alt="教程配图"/>
</p>

观看[这个视频](https://www.youtube.com/watch?v=SsD6oRQWM6k)的第 1 分钟左右，直到那个人死一次，就能大致了解这游戏是什么样。

游戏循环相当简单，而且对于这个简单的房间设置来说非常契合，因为没有任何房间需要与之前的房间保持连续性（例如你不能回到之前的地图）。你看到的第一个画面是主菜单：

<p align="center">
<img src="https://i.imgur.com/Pe6KH6n.png" alt="教程配图"/>
</p>

我会把它做成一个 `MainMenu` 房间，并在其中放上让这个菜单工作所需的所有逻辑：背景、五个选项、选中新选项时的效果、屏幕边缘的小闪电等等。然后每当玩家选择一个选项时，我会调用 `gotoRoom(option_type)`，把当前房间切换成为那个选项创建的房间。所以在这个例子里，还会有额外的 `Play`、`CO-OP`、`Settings` 和 `Stats` 房间。

另一种做法是只用一个 `MainMenu` 房间来处理所有这些额外选项，不需要拆成多个房间。很多时候，把所有东西放在同一个房间里、在内部处理一些转场，比通过外部系统来处理更好。这取决于具体情况，而在这个例子里没有足够细节来判断哪种更好。

不管怎样，视频里接下来发生的是玩家选择了 play 选项，画面像这样：

<p align="center">
<img src="https://i.imgur.com/HJM0VDe.png" alt="教程配图"/>
</p>

出现了新的选项，你可以在普通、每日或每周模式之间选择。据我所记，这些只改变关卡生成的种子，所以在这个例子里我们不需要为每个选项都设置新房间（只需在 `gotoRoom` 调用里传入不同的种子即可）。玩家选择普通选项后，出现这个画面：

<p align="center">
<img src="https://i.imgur.com/dgKEvQD.png" alt="教程配图"/>
</p>

我会把它叫做 `CharacterSelect` 房间，和其他房间一样，它会有让这个画面出现所需的一切：背景、背景中的角色、在选项间移动时发生的效果、选项本身以及实现这些所需的所有逻辑。角色选定后，出现加载画面：

<p align="center">
<img src="https://i.imgur.com/DtOV7DJ.png" alt="教程配图"/>
</p>

然后是游戏本体：

<p align="center">
<img src="https://i.imgur.com/plqsP6k.png" alt="教程配图"/>
</p>

当玩家完成当前关卡时，在过渡到下一关之前会弹出这个画面：

<p align="center">
<img src="https://i.imgur.com/0GHjaoT.png" alt="教程配图"/>
</p>

玩家从上一个画面选完一个被动技能后，会再次显示加载画面。然后又是另一关的游戏。接着当玩家死亡时，会出现这个：

<p align="center">
<img src="https://i.imgur.com/XBNFiSc.png" alt="教程配图"/>
</p>

所有这些都是不同的画面，如果按我到目前为止遵循的逻辑，我会把它们都做成不同的房间：`LoadingScreen`、`Game`、`MutationSelect` 和 `DeathScreen`。但仔细想想，其中有些变得多余。

例如，没有必要让 `LoadingScreen` 成为一个独立于 `Game` 的房间。正在进行的加载很可能与关卡生成有关，而关卡生成很可能会在 `Game` 房间里发生，所以把它拆到另一个房间是没有意义的，因为那样加载就必须在 `LoadingScreen` 房间里而不是 `Game` 房间里进行，然后前一个房间里创建的数据还得传给后一个房间。在我看来这是不必要的过度复杂化。

另一个是死亡画面，它只是覆盖在背景中游戏（仍在运行）之上的一层，这意味着它很可能也和游戏发生在同一个房间里。我认为最终真正能成为独立房间的只有 `MutationSelect` 画面。

这意味着，就房间而言，视频里展示的《Nuclear Throne》游戏循环大致是：`MainMenu` -> `Play` -> `CharacterSelect` -> `Game` -> `MutationSelect` -> `Game` -> ……。然后每当死亡发生时，你要么回到一个新的 `MainMenu`，要么重试并重新开始一个新的 `Game`。所有这些过渡都可以通过那个简单的 `gotoRoom` 函数实现。

<br>

#### 持久化的 Rooms

为了完整性，虽然这个游戏不会使用这种设置，我还是讲一种能支持更多情况的做法：

```lua
function love.load()
    rooms = {}
    current_room = nil
end

function love.update(dt)
    if current_room then current_room:update(dt) end
end

function love.draw()
    if current_room then current_room:draw() end
end

function addRoom(room_type, room_name, ...)
    local room = _G[room_type](room_name, ...)
    rooms[room_name] = room
    return room
end

function gotoRoom(room_type, room_name, ...)
    if current_room and rooms[room_name] then
        if current_room.deactivate then current_room:deactivate() end
        current_room = rooms[room_name]
        if current_room.activate then current_room:activate() end
    else current_room = addRoom(room_type, room_name, ...) end
end
```

在这种情况下，除了提供一个 `room_type` 字符串，现在还会传入一个 `room_name` 值。这是因为在这里我希望房间能通过某种标识符被引用，这意味着每个 `room_name` 必须是唯一的。这个 `room_name` 可以是字符串也可以是数字，其实无所谓，只要唯一就行。

这套新设置的运作方式是：现在有一个 `addRoom` 函数，它只是实例化一个房间并把它存进一张表里。然后 `gotoRoom` 函数不再每次都实例化一个新房间，而是可以查表看房间是否已经存在；如果存在，就直接取出来，否则从头创建一个新的。

这里的另一个不同点是 `activate` 和 `deactivate` 函数的使用。每当一个房间已经存在、而你通过调用 `gotoRoom` 要求再次切换到它时，首先当前房间会被停用，然后当前房间被切换到目标房间，最后目标房间被激活。这些调用在很多情况下都有用，比如把数据保存到磁盘或从磁盘加载数据、取消变量的引用（以便它们能被回收）等等。

无论如何，这套新设置带来的是房间可以持久化，即使不处于激活状态也会留在内存里。因为它们始终被 `rooms` 表引用，所以当 `current_room` 切换到另一个房间时，前一个不会被垃圾回收，因此以后还能取回来。

---

我们来看一个很适合这套新系统的例子，这次是《以撒的结合》：

<p align="center">
<img src="https://i.imgur.com/2us6v5y.png" alt="教程配图"/>
</p>

看[这个视频](https://www.youtube.com/watch?v=e0C14deMcrY)的第 1 分钟左右。这次我会跳过菜单之类的东西，主要聚焦在实际玩法上。它的玩法是在房间之间移动、杀敌、找道具。你可以回到之前的房间，那些房间会保留你之前在那里时发生的事情，所以如果你杀了敌人、砸碎了一个房间里的石头，回去时那里就没有敌人也没有石头了。这非常适合这套系统。

我的设置方式会是：有一个 `Room` 房间，其中发生一个房间里的所有游戏逻辑。然后有一个通用的 `Game` 房间，在更高层次上协调事物。例如，在 `Game` 房间里运行关卡生成算法，并根据结果通过 `addRoom` 调用创建多个 `Room` 实例。每个实例都有自己唯一的 ID，游戏开始时用 `gotoRoom` 激活其中一个。随着玩家四处移动、进一步探索地牢，会不断调用 `gotoRoom`，并根据玩家移动来激活/停用已经创建好的 `Room` 实例。

《以撒》里发生的一件事是，当你从一个房间移动到另一个房间时，会有一个像这样的小转场：

<p align="center">
<img src="https://user-images.githubusercontent.com/409773/41510036-07fcb218-7234-11e8-8b05-378f73ab06a5.gif" alt="教程配图"/>
</p>

我在《Nuclear Throne》的例子里也没提到这点，但它同样在房间之间有一些转场。处理这些转场有多种方式，但就《以撒》而言，这意味着两个房间需要同时绘制，所以只用一个 `current_room` 变量其实行不通。我不打算讲如何改代码来修复这个问题，但我觉得值得提一句：我提供的代码并不是全部，我稍微简化了一些东西。等我进入实际游戏并实现转场时，会更详细地讲这一点。

<br>

##### Room 练习

**44.** 创建三个房间：`CircleRoom` 在屏幕中心画一个圆；`RectangleRoom` 在屏幕中心画一个矩形；`PolygonRoom` 在屏幕中心画一个多边形。绑定 `F1`、`F2` 和 `F3` 键来切换到各个房间。

**45.** 在以下引擎中，与 room 最接近的对应概念是什么：[Unity](https://docs.unity3d.com/Manual/index.html)、[GODOT](https://docs.godotengine.org/en/stable/index.html)、[HaxeFlixel](https://haxeflixel.com/documentation/)、[Construct 2](https://www.scirra.com/manual/1/construct-2) 和 [Phaser](https://phaser.io/docs/2.6.2/index)。浏览它们的文档并试着找出来。也试着看看那些对象有哪些方法，以及如何从一个房间切换到另一个。

**46.** 选两款单机游戏，像我对《Nuclear Throne》和《以撒》所做的那样，按房间把它们拆解开。试着现实地思考，真正想清楚某样东西是否应该单独成为一个房间。并试着明确 `addRoom` 或 `gotoRoom` 调用究竟会在什么时候发生。

**47.** 一般来说，Lua 中的垃圾回收器是如何工作的？（如果你不知道垃圾回收器是什么，就先去读一读。）Lua 中内存泄漏是怎么发生的？有哪些方法可以防止这些情况发生，或检测到它们正在发生？

<br>

#### Areas

现在来看 `Area` 的概念。房间里通常需要发生的事情之一是管理各种对象。所有对象都需要被更新和绘制，也需要在死亡时被加入房间和从房间移除。有时你还需要查询某个区域内的对象（比如发生爆炸时，你需要对周围所有对象造成伤害，这意味着要取得一个圆内的所有对象并对它们造成伤害），以及对它们施加某些通用操作，比如根据图层深度排序以便按特定顺序绘制。这些功能在我做过的多个房间和多个游戏中都是一样的，所以我把它们浓缩成了一个叫 `Area` 的类：

```lua
Area = Object:extend()

function Area:new(room)
    self.room = room
    self.game_objects = {}
end

function Area:update(dt)
    for _, game_object in ipairs(self.game_objects) do game_object:update(dt) end
end

function Area:draw()
    for _, game_object in ipairs(self.game_objects) do game_object:draw() end
end
```

思路是这个对象会在房间内部被实例化。上面这段代码一开始只有一个潜在游戏对象的列表，这些游戏对象在被更新和绘制。游戏中的所有游戏对象都会继承同一个 `GameObject` 类，这个类有几个游戏中所有对象共有的属性。这个类看起来像这样：

```lua
GameObject = Object:extend()

function GameObject:new(area, x, y, opts)
    local opts = opts or {}
    if opts then for k, v in pairs(opts) do self[k] = v end end

    self.area = area
    self.x, self.y = x, y
    self.id = UUID()
    self.dead = false
    self.timer = Timer()
end

function GameObject:update(dt)
    if self.timer then self.timer:update(dt) end
end

function GameObject:draw()

end
```

构造函数接收 4 个参数：一个 `area`、`x, y` 位置，以及一个包含额外可选参数的 `opts` 表。首先做的是取出这个额外的 `opts` 表，并把它所有属性赋给这个对象。例如，如果我们像这样创建一个 `GameObject`：`game_object = GameObject(area, x, y, {a = 1, b = 2, c = 3})`，那么 `for k, v in pairs(opts) do self[k] = v` 这一行本质上就是把 `a = 1`、`b = 2` 和 `c = 3` 这些声明复制到这个新创建的实例上。到现在你应该能理解这是怎么工作的了，如果不理解，就再读读上一篇文章的 OOP 部分以及 Lua 中表的运作方式。

接下来，传入的 area 实例引用被存进 `self.area`，位置存进 `self.x, self.y`。然后为这个游戏对象定义一个 ID。这个 ID 对每个对象都应该是唯一的，这样我们才能无冲突地识别哪个对象是哪个。对于这个游戏，一个简单的 UUID 生成函数就够了。这样的函数存在于一个叫 [lume](https://github.com/rxi/lume) 的库里，具体是 [`lume.uuid`](https://github.com/rxi/lume#lumeuuid)。我们不打算用这个库，只用这一个函数，所以更合理的做法是直接拿这一个函数，而不是安装整个库：

```lua
function UUID()
    local fn = function(x)
        local r = math.random(16) - 1
        r = (x == "x") and (r + 1) or (r % 4) + 9
        return ("0123456789abcdef"):sub(r, r)
    end
    return (("xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx"):gsub("[xy]", fn))
end
```

我把这段代码放在一个叫 `utils.lua` 的文件里。这个文件会包含一堆不太适合放在别处的工具函数。这个函数吐出的是一个像 `'123e4567-e89b-12d3-a456-426655440000'` 这样的字符串，实际上它一定是唯一的。

有一点要注意：这个函数使用了 `math.random` 函数。如果你试着用 `print(UUID())` 看它生成什么，你会发现每次运行项目它都会生成相同的 ID。这个问题是因为使用的种子总是一样的。一种修复方式是在程序启动时根据时间随机化种子，也就是写成 `math.randomseed(os.time())`。

不过我的做法是直接用 `love.math.random` 代替 `math.random`。如果你还记得本系列的第一篇文章，`love.run` 函数里第一个调用的函数就是 `love.math.randomSeed(os.time())`，它做的正是随机化种子的工作，只不过是针对 LÖVE 的随机数生成器。因为我用的是 LÖVE，一般规则是只要需要随机功能就用它的函数而不是 Lua 的。一旦你在 `UUID` 函数里做了这个改动，就会看到它开始生成不同的 ID 了。

回到游戏对象，`dead` 变量被定义了。思路是每当 `dead` 变成 true，这个游戏对象就会从游戏中移除。然后每个游戏对象也会被赋予一个 `Timer` 类的实例。我发现几乎每个对象都会用到计时函数，所以把它作为所有对象的默认配置是合理的。最后，计时器在 `update` 函数里被更新。

鉴于这些，`Area` 类应该改成这样：

```lua
Area = Object:extend()

function Area:new(room)
    self.room = room
    self.game_objects = {}
end

function Area:update(dt)
    for i = #self.game_objects, 1, -1 do
        local game_object = self.game_objects[i]
        game_object:update(dt)
        if game_object.dead then table.remove(self.game_objects, i) end
    end
end

function Area:draw()
    for _, game_object in ipairs(self.game_objects) do game_object:draw() end
end
```

update 函数现在考虑到了 `dead` 变量并据此行动。首先正常更新游戏对象，然后检查它是否死亡。如果是，就简单地把它从 `game_objects` 列表里移除。这里有一点很重要：循环是反向进行的，从列表末尾往开头走。这是因为如果你在 Lua 表中正向移动时删除元素，最终会跳过一些元素，正如[这场讨论](https://stackoverflow.com/questions/12394841/safely-remove-items-from-an-array-table-while-iterating)所示。

最后，还要加上一个东西，那就是 `addGameObject` 函数，它会把一个新游戏对象加入 `Area`：

```lua
function Area:addGameObject(game_object_type, x, y, opts)
    local opts = opts or {}
    local game_object = _G[game_object_type](self, x or 0, y or 0, opts)
    table.insert(self.game_objects, game_object)
    return game_object
end
```

调用方式像这样：`area:addGameObject('ClassName', 0, 0, {optional_argument = 1})`。`game_object_type` 变量的工作方式和 `gotoRoom` 函数里的字符串一样，也就是它们是要创建的对象的类名。`_G[game_object_type]` 在上面的例子中会解析成 `ClassName` 全局变量，其中包含 `ClassName` 类的定义。无论如何，目标类的一个实例会被创建、加入 `game_objects` 列表，然后返回。现在这个实例就会每帧被更新和绘制。

目前这个类大概就是这样运作的。随着游戏的构建，这个类会被改动很多次，但这应该涵盖了它应有的基本行为（添加、移除、更新和绘制对象）。

<br>

##### Area 练习

**48.** 创建一个内部有 `Area` 的 `Stage` 房间。然后创建一个继承自 `GameObject` 的 `Circle` 对象，并每 2 秒在 `Stage` 房间的随机位置添加该对象的一个实例。`Circle` 实例应该在 2 到 4 秒之间的随机时间后自杀。

**49.** 创建一个内部没有 `Area` 的 `Stage` 房间。创建一个不继承自 `GameObject` 的 `Circle` 对象，并每 2 秒在 `Stage` 房间的随机位置添加该对象的一个实例。`Circle` 实例应该在 2 到 4 秒之间的随机时间后自杀。

**50.** 练习 1 的解答引入了 `random` 函数。增强这个函数，让它只接收一个值而不是两个，并且在只接收一个参数的情况下生成 0 到该值之间的随机实数。同时增强它，使 `min` 和 `max` 值可以颠倒，也就是说第一个值可以比第二个大。

**51.** `addGameObject` 函数里 `local opts = opts or {}` 的作用是什么？

<br>

---

* ### [BYTEPATH 在 Steam 上](https://store.steampowered.com/app/760330/BYTEPATH/)

* ### [教程配套文件](https://github.com/a327ex/BYTEPATH/tree/master/tutorial)

---

[← 上一篇](/posts/bytepath-part-02/) | [目录](/posts/bytepath/) | [下一篇 →](/posts/bytepath-part-04/)
