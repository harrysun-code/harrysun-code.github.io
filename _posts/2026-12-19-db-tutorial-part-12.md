---
title: 构建一个简单的数据库：第 12 部分 - 扫描多层 B 树
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一个简单的数据库]
toc: true
description: 用 C 语言从零开始编写一个 SQLite 克隆的完整译文：REPL、SQL 编译器、虚拟机、B 树与拆分实现。（第 12/15 部分：扫描多层 B 树）
---

> 本文是《构建一个简单的数据库》系列第 12/15 部分，译自 [cstack/db_tutorial](https://github.com/cstack/db_tutorial) [返回目录](/posts/db-tutorial/)

我们现在支持构造多层 B 树了，但在这个过程中把 `select` 语句弄坏了。下面这个测试用例插入 15 行，然后尝试把它们打印出来。

```diff
+  it 'prints all rows in a multi-level tree' do
+    script = []
+    (1..15).each do |i|
+      script << "insert #{i} user#{i} person#{i}@example.com"
+    end
+    script << "select"
+    script << ".exit"
+    result = run_script(script)
+
+    expect(result[15...result.length]).to match_array([
+      "db > (1, user1, person1@example.com)",
+      "(2, user2, person2@example.com)",
+      "(3, user3, person3@example.com)",
+      "(4, user4, person4@example.com)",
+      "(5, user5, person5@example.com)",
+      "(6, user6, person6@example.com)",
+      "(7, user7, person7@example.com)",
+      "(8, user8, person8@example.com)",
+      "(9, user9, person9@example.com)",
+      "(10, user10, person10@example.com)",
+      "(11, user11, person11@example.com)",
+      "(12, user12, person12@example.com)",
+      "(13, user13, person13@example.com)",
+      "(14, user14, person14@example.com)",
+      "(15, user15, person15@example.com)",
+      "Executed.", "db > ",
+    ])
+  end
```

但现在我们运行这个测试时，实际发生的是：

```
db > select
(2, user1, person1@example.com)
Executed.
```

真奇怪。它只打印了一行，而且那一行看起来是损坏的（注意 id 和 username 对不上）。

奇怪的原因在于 `execute_select()` 从表的开头开始，而我们目前对 `table_start()` 的实现返回的是根节点的 cell 0。但现在树的根是一个内部节点，里面不含任何行。打印出来的数据肯定是根节点以前还是叶节点时残留的。`execute_select()` 真正应该返回的是最左侧叶节点的 cell 0。

所以去掉旧的实现：

```diff
-Cursor* table_start(Table* table) {
-  Cursor* cursor = malloc(sizeof(Cursor));
-  cursor->table = table;
-  cursor->page_num = table->root_page_num;
-  cursor->cell_num = 0;
-
-  void* root_node = get_page(table->pager, table->root_page_num);
-  uint32_t num_cells = *leaf_node_num_cells(root_node);
-  cursor->end_of_table = (num_cells == 0);
-
-  return cursor;
-}
```

换成一个新的实现，搜索键 0（可能的最小键）。即使表中不存在键 0，这个方法也会返回最小 id 的位置（也就是最左侧叶节点的开头）。

```diff
+Cursor* table_start(Table* table) {
+  Cursor* cursor =  table_find(table, 0);
+
+  void* node = get_page(table->pager, cursor->page_num);
+  uint32_t num_cells = *leaf_node_num_cells(node);
+  cursor->end_of_table = (num_cells == 0);
+
+  return cursor;
+}
```

做了这些改动后，它仍然只打印出一个节点那么多的行：

```
db > select
(1, user1, person1@example.com)
(2, user2, person2@example.com)
(3, user3, person3@example.com)
(4, user4, person4@example.com)
(5, user5, person5@example.com)
(6, user6, person6@example.com)
(7, user7, person7@example.com)
Executed.
db >
```

有 15 条记录时，我们的 B 树由一个内部节点和两个叶节点组成，大致长这样：

![我们 B 树的结构](/assets/img/db-tutorial/btree3.png)
*图：我们 B 树的结构*

要扫描整张表，我们需要在到达第一个叶节点末尾时跳到第二个叶节点。为此，我们要在叶节点头部里保存一个新字段，叫做 "next_leaf"，它存放该叶节点右侧兄弟节点的页号。最右边的叶节点的 `next_leaf` 值为 0，表示没有兄弟节点（反正第 0 页是留给表的根节点的）。

更新叶节点头部格式，加入这个新字段：

```diff
 const uint32_t LEAF_NODE_NUM_CELLS_SIZE = sizeof(uint32_t);
 const uint32_t LEAF_NODE_NUM_CELLS_OFFSET = COMMON_NODE_HEADER_SIZE;
-const uint32_t LEAF_NODE_HEADER_SIZE =
-    COMMON_NODE_HEADER_SIZE + LEAF_NODE_NUM_CELLS_SIZE;
+const uint32_t LEAF_NODE_NEXT_LEAF_SIZE = sizeof(uint32_t);
+const uint32_t LEAF_NODE_NEXT_LEAF_OFFSET =
+    LEAF_NODE_NUM_CELLS_OFFSET + LEAF_NODE_NUM_CELLS_SIZE;
+const uint32_t LEAF_NODE_HEADER_SIZE = COMMON_NODE_HEADER_SIZE +
+                                       LEAF_NODE_NUM_CELLS_SIZE +
+                                       LEAF_NODE_NEXT_LEAF_SIZE;
 
 ```

加一个访问新字段的方法：
```diff
+uint32_t* leaf_node_next_leaf(void* node) {
+  return node + LEAF_NODE_NEXT_LEAF_OFFSET;
+}
```

初始化新叶节点时，把 `next_leaf` 默认设为 0：

```diff
@@ -322,6 +330,7 @@ void initialize_leaf_node(void* node) {
   set_node_type(node, NODE_LEAF);
   set_node_root(node, false);
   *leaf_node_num_cells(node) = 0;
+  *leaf_node_next_leaf(node) = 0;  // 0 represents no sibling
 }
```

每次拆分叶节点时，更新兄弟指针。旧叶节点的兄弟变成新叶节点，而新叶节点的兄弟变成旧叶节点原来的兄弟。

```diff
@@ -659,6 +671,8 @@ void leaf_node_split_and_insert(Cursor* cursor, uint32_t key, Row* value) {
   uint32_t new_page_num = get_unused_page_num(cursor->table->pager);
   void* new_node = get_page(cursor->table->pager, new_page_num);
   initialize_leaf_node(new_node);
+  *leaf_node_next_leaf(new_node) = *leaf_node_next_leaf(old_node);
+  *leaf_node_next_leaf(old_node) = new_page_num;
```

新增一个字段会改变几个常量：
```diff
   it 'prints constants' do
     script = [
       ".constants",
@@ -199,9 +228,9 @@ describe 'database' do
       "db > Constants:",
       "ROW_SIZE: 293",
       "COMMON_NODE_HEADER_SIZE: 6",
-      "LEAF_NODE_HEADER_SIZE: 10",
+      "LEAF_NODE_HEADER_SIZE: 14",
       "LEAF_NODE_CELL_SIZE: 297",
-      "LEAF_NODE_SPACE_FOR_CELLS: 4086",
+      "LEAF_NODE_SPACE_FOR_CELLS: 4082",
       "LEAF_NODE_MAX_CELLS: 13",
       "db > ",
     ])
```

现在，每当我们要把游标推进到叶节点末尾之后时，就可以检查这个叶节点是否有兄弟节点。如果有，就跳过去。否则，我们就到了表的末尾。

```diff
@@ -428,7 +432,15 @@ void cursor_advance(Cursor* cursor) {
 
   cursor->cell_num += 1;
   if (cursor->cell_num >= (*leaf_node_num_cells(node))) {
-    cursor->end_of_table = true;
+    /* Advance to next leaf node */
+    uint32_t next_page_num = *leaf_node_next_leaf(node);
+    if (next_page_num == 0) {
+      /* This was rightmost leaf */
+      cursor->end_of_table = true;
+    } else {
+      cursor->page_num = next_page_num;
+      cursor->cell_num = 0;
+    }
   }
 }
```

这些改动之后，我们真的打印出了 15 行……
```
db > select
(1, user1, person1@example.com)
(2, user2, person2@example.com)
(3, user3, person3@example.com)
(4, user4, person4@example.com)
(5, user5, person5@example.com)
(6, user6, person6@example.com)
(7, user7, person7@example.com)
(8, user8, person8@example.com)
(9, user9, person9@example.com)
(10, user10, person10@example.com)
(11, user11, person11@example.com)
(12, user12, person12@example.com)
(13, user13, person13@example.com)
(1919251317, 14, on14@example.com)
(15, user15, person15@example.com)
Executed.
db >
```

……但其中一行看起来损坏了
```
(1919251317, 14, on14@example.com)
```

调试了一阵后，我发现这是因为我们拆分叶节点的方式里有个 bug：

```diff
@@ -676,7 +690,9 @@ void leaf_node_split_and_insert(Cursor* cursor, uint32_t key, Row* value) {
     void* destination = leaf_node_cell(destination_node, index_within_node);
 
     if (i == cursor->cell_num) {
-      serialize_row(value, destination);
+      serialize_row(value,
+                    leaf_node_value(destination_node, index_within_node));
+      *leaf_node_key(destination_node, index_within_node) = key;
     } else if (i > cursor->cell_num) {
       memcpy(destination, leaf_node_cell(old_node, i - 1), LEAF_NODE_CELL_SIZE);
     } else {
```

记住，叶节点里的每个 cell 是先键后值：

![原始的叶节点格式](/assets/img/db-tutorial/leaf-node-format.png)
*图：原始的叶节点格式*

我们之前把新行（值）写进了 cell 的开头，也就是本该放键的位置。这意味着 username 的一部分跑到了 id 的区域（于是出现了那个大得离谱的 id）。

修好这个 bug 后，我们终于按预期打印出了整张表：

```
db > select
(1, user1, person1@example.com)
(2, user2, person2@example.com)
(3, user3, person3@example.com)
(4, user4, person4@example.com)
(5, user5, person5@example.com)
(6, user6, person6@example.com)
(7, user7, person7@example.com)
(8, user8, person8@example.com)
(9, user9, person9@example.com)
(10, user10, person10@example.com)
(11, user11, person11@example.com)
(12, user12, person12@example.com)
(13, user13, person13@example.com)
(14, user14, person14@example.com)
(15, user15, person15@example.com)
Executed.
db >
```

呼！一个 bug 接一个 bug，但我们确实在前进。

下次见。

---

[← 上一篇](/posts/db-tutorial-part-11/) | [目录](/posts/db-tutorial/) | [下一篇 →](/posts/db-tutorial-part-13/)
