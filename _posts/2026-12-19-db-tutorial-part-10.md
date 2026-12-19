---
title: 构建一个简单的数据库：第 10 部分 - 拆分叶节点
date: 2026-12-19
categories: [build-your-own-x]
tags: [构建一个简单的数据库]
toc: true
description: 用 C 语言从零开始编写一个 SQLite 克隆的完整译文：REPL、SQL 编译器、虚拟机、B 树与拆分实现。（第 10/15 部分：拆分叶节点）
---

> 本文是《构建一个简单的数据库》系列第 10/15 部分，译自 [cstack/db_tutorial](https://github.com/cstack/db_tutorial) [返回目录](/posts/db-tutorial/)

我们的 B 树只有一个节点，不太像一棵树。要改变这一点，我们需要写一些代码把叶节点一分为二。之后还得创建一个内部节点来充当这两个叶节点的父节点。

基本上，本文的目标是从这样：

![单节点 B 树](/assets/img/db-tutorial/btree2.png)
*图：单节点 B 树*

变成这样：

![两层 B 树](/assets/img/db-tutorial/btree3.png)
*图：两层 B 树*

首先，去掉对叶节点已满的错误处理：

```diff
 void leaf_node_insert(Cursor* cursor, uint32_t key, Row* value) {
   void* node = get_page(cursor->table->pager, cursor->page_num);
 
   uint32_t num_cells = *leaf_node_num_cells(node);
   if (num_cells >= LEAF_NODE_MAX_CELLS) {
     // Node full
-    printf("Need to implement splitting a leaf node.\n");
-    exit(EXIT_FAILURE);
+    leaf_node_split_and_insert(cursor, key, value);
+    return;
   }
```

```diff
ExecuteResult execute_insert(Statement* statement, Table* table) {
   void* node = get_page(table->pager, table->root_page_num);
   uint32_t num_cells = (*leaf_node_num_cells(node));
-  if (num_cells >= LEAF_NODE_MAX_CELLS) {
-    return EXECUTE_TABLE_FULL;
-  }
 
   Row* row_to_insert = &(statement->row_to_insert);
   uint32_t key_to_insert = row_to_insert->id;
```

#### 拆分算法

简单的部分结束了。下面是对我们需要做的事情的描述，来自 [《SQLite Database System: Design and Implementation》](https://play.google.com/store/books/details/Sibsankar_Haldar_SQLite_Database_System_Design_and?id=9Z6IQQnX1JEC&hl=en)

> 如果叶节点上没有空间了，我们就把已有的条目和要插入的新条目分成相等的两半：下半部分和上半部分。（上半部分的键严格大于下半部分的键。）我们分配一个新的叶节点，并把上半部分移进去。

先拿到旧节点的句柄并创建新节点：

```diff
+void leaf_node_split_and_insert(Cursor* cursor, uint32_t key, Row* value) {
+  /*
+  Create a new node and move half the cells over.
+  Insert the new value in one of the two nodes.
+  Update parent or create a new parent.
+  */
+
+  void* old_node = get_page(cursor->table->pager, cursor->page_num);
+  uint32_t new_page_num = get_unused_page_num(cursor->table->pager);
+  void* new_node = get_page(cursor->table->pager, new_page_num);
+  initialize_leaf_node(new_node);
```

接下来，把每个 cell 复制到它的新位置：

```diff
+  /*
+  All existing keys plus new key should be divided
+  evenly between old (left) and new (right) nodes.
+  Starting from the right, move each key to correct position.
+  */
+  for (int32_t i = LEAF_NODE_MAX_CELLS; i >= 0; i--) {
+    void* destination_node;
+    if (i >= LEAF_NODE_LEFT_SPLIT_COUNT) {
+      destination_node = new_node;
+    } else {
+      destination_node = old_node;
+    }
+    uint32_t index_within_node = i % LEAF_NODE_LEFT_SPLIT_COUNT;
+    void* destination = leaf_node_cell(destination_node, index_within_node);
+
+    if (i == cursor->cell_num) {
+      serialize_row(value, destination);
+    } else if (i > cursor->cell_num) {
+      memcpy(destination, leaf_node_cell(old_node, i - 1), LEAF_NODE_CELL_SIZE);
+    } else {
+      memcpy(destination, leaf_node_cell(old_node, i), LEAF_NODE_CELL_SIZE);
+    }
+  }
```

更新两个节点头部里的 cell 数量：

```diff
+  /* Update cell count on both leaf nodes */
+  *(leaf_node_num_cells(old_node)) = LEAF_NODE_LEFT_SPLIT_COUNT;
+  *(leaf_node_num_cells(new_node)) = LEAF_NODE_RIGHT_SPLIT_COUNT;
```

然后我们需要更新这些节点的父节点。如果原节点是根节点，它没有父节点。在这种情况下，创建一个新的根节点作为父节点。另一个分支我暂时先留个空壳：

```diff
+  if (is_node_root(old_node)) {
+    return create_new_root(cursor->table, new_page_num);
+  } else {
+    printf("Need to implement updating parent after split\n");
+    exit(EXIT_FAILURE);
+  }
+}
```

#### 分配新页

回过头来定义几个新的函数和常量。我们创建新叶节点时，把它放到由 `get_unused_page_num()` 决定的页里：

```diff
+/*
+Until we start recycling free pages, new pages will always
+go onto the end of the database file
+*/
+uint32_t get_unused_page_num(Pager* pager) { return pager->num_pages; }
```

目前我们假设一个有 N 页的数据库中，第 0 到 N-1 页都已分配。因此我们总是可以把第 N 页分配给新页。等以后实现了删除，有些页可能会变空，它们的页号就空闲出来了。为了更高效，我们可以重新分配这些空闲页。

#### 叶节点的大小

为了让树保持平衡，我们在两个新节点之间平均分配 cell。如果一个叶节点能装 N 个 cell，那么拆分时需要在两个节点间分配 N+1 个 cell（原来的 N 个加一个新）。我随意选择当 N+1 是奇数时让左边节点多拿一个 cell。

```diff
+const uint32_t LEAF_NODE_RIGHT_SPLIT_COUNT = (LEAF_NODE_MAX_CELLS + 1) / 2;
+const uint32_t LEAF_NODE_LEFT_SPLIT_COUNT =
+    (LEAF_NODE_MAX_CELLS + 1) - LEAF_NODE_RIGHT_SPLIT_COUNT;
```

#### 创建新根

下面是 [《SQLite Database System》](https://play.google.com/store/books/details/Sibsankar_Haldar_SQLite_Database_System_Design_and?id=9Z6IQQnX1JEC&hl=en) 对创建新根节点过程的解释：

> 设 N 为根节点。先分配两个节点，记作 L 和 R。把 N 的下半部分移到 L，上半部分移到 R。此时 N 空了。在 N 中加入 〈L, K, R〉，其中 K 是 L 中最大的键。第 N 页仍然是根节点。注意树的深度增加了一层，但新树仍然保持高度平衡，没有违反任何 B+ 树的性质。

到这一步，我们已经分配好了右子节点并把上半部分移了进去。我们的函数接收右子节点作为输入，再分配一个新页来存放左子节点。

```diff
+void create_new_root(Table* table, uint32_t right_child_page_num) {
+  /*
+  Handle splitting the root.
+  Old root copied to new page, becomes left child.
+  Address of right child passed in.
+  Re-initialize root page to contain the new root node.
+  New root node points to two children.
+  */
+
+  void* root = get_page(table->pager, table->root_page_num);
+  void* right_child = get_page(table->pager, right_child_page_num);
+  uint32_t left_child_page_num = get_unused_page_num(table->pager);
+  void* left_child = get_page(table->pager, left_child_page_num);
```

旧根节点被复制到左子节点，这样我们就能复用根页：

```diff
+  /* Left child has data copied from old root */
+  memcpy(left_child, root, PAGE_SIZE);
+  set_node_root(left_child, false);
```

最后我们把根页初始化成一个有两个子节点的新内部节点。

```diff
+  /* Root node is a new internal node with one key and two children */
+  initialize_internal_node(root);
+  set_node_root(root, true);
+  *internal_node_num_keys(root) = 1;
+  *internal_node_child(root, 0) = left_child_page_num;
+  uint32_t left_child_max_key = get_node_max_key(left_child);
+  *internal_node_key(root, 0) = left_child_max_key;
+  *internal_node_right_child(root) = right_child_page_num;
+}
```

#### 内部节点格式

现在我们终于要创建内部节点了，必须定义它的布局。它先是公共头部，然后是它包含的键的数量，再然后是它最右侧子节点的页号。内部节点的子节点指针总是比键多一个。那多出来的一个子节点指针存在头部里。

```diff
+/*
+ * Internal Node Header Layout
+ */
+const uint32_t INTERNAL_NODE_NUM_KEYS_SIZE = sizeof(uint32_t);
+const uint32_t INTERNAL_NODE_NUM_KEYS_OFFSET = COMMON_NODE_HEADER_SIZE;
+const uint32_t INTERNAL_NODE_RIGHT_CHILD_SIZE = sizeof(uint32_t);
+const uint32_t INTERNAL_NODE_RIGHT_CHILD_OFFSET =
+    INTERNAL_NODE_NUM_KEYS_OFFSET + INTERNAL_NODE_NUM_KEYS_SIZE;
+const uint32_t INTERNAL_NODE_HEADER_SIZE = COMMON_NODE_HEADER_SIZE +
+                                           INTERNAL_NODE_NUM_KEYS_SIZE +
+                                           INTERNAL_NODE_RIGHT_CHILD_SIZE;
```

主体是一个 cell 数组，每个 cell 包含一个子节点指针和一个键。每个键都应该是它左侧子节点中最大的键。

```diff
+/*
+ * Internal Node Body Layout
+ */
+const uint32_t INTERNAL_NODE_KEY_SIZE = sizeof(uint32_t);
+const uint32_t INTERNAL_NODE_CHILD_SIZE = sizeof(uint32_t);
+const uint32_t INTERNAL_NODE_CELL_SIZE =
+    INTERNAL_NODE_CHILD_SIZE + INTERNAL_NODE_KEY_SIZE;
```

基于这些常量，内部节点的布局如下：

![我们的内部节点格式](/assets/img/db-tutorial/internal-node-format.png)
*图：我们的内部节点格式*

注意我们巨大的分支因子。因为每个“子节点指针 / 键”对都很小，每个内部节点能放下 510 个键和 511 个子节点指针。这意味着我们永远不需要遍历很多层树才能找到给定的键！

| 内部节点层数 | 叶节点最大数量   | 所有叶节点的总大小 |
|------------------------|---------------------|------------------------|
| 0                      | 511^0 = 1           | 4 KB                   |
| 1                      | 511^1 = 512         | ~2 MB                   |
| 2                      | 511^2 = 261,121     | ~1 GB                   |
| 3                      | 511^3 = 133,432,831 | ~550 GB                 |

实际上，由于头部、键和浪费空间的开销，我们无法在每个叶节点里存满 4 KB 数据。但我们只需从磁盘加载 4 页，就能搜索大约 500 GB 的数据。这就是为什么 B 树是一种对数据库很有用的数据结构。

下面是读写内部节点的方法：

```diff
+uint32_t* internal_node_num_keys(void* node) {
+  return node + INTERNAL_NODE_NUM_KEYS_OFFSET;
+}
+
+uint32_t* internal_node_right_child(void* node) {
+  return node + INTERNAL_NODE_RIGHT_CHILD_OFFSET;
+}
+
+uint32_t* internal_node_cell(void* node, uint32_t cell_num) {
+  return node + INTERNAL_NODE_HEADER_SIZE + cell_num * INTERNAL_NODE_CELL_SIZE;
+}
+
+uint32_t* internal_node_child(void* node, uint32_t child_num) {
+  uint32_t num_keys = *internal_node_num_keys(node);
+  if (child_num > num_keys) {
+    printf("Tried to access child_num %d > num_keys %d\n", child_num, num_keys);
+    exit(EXIT_FAILURE);
+  } else if (child_num == num_keys) {
+    return internal_node_right_child(node);
+  } else {
+    return internal_node_cell(node, child_num);
+  }
+}
+
+uint32_t* internal_node_key(void* node, uint32_t key_num) {
+  return internal_node_cell(node, key_num) + INTERNAL_NODE_CHILD_SIZE;
+}
```

对于内部节点，最大的键始终是它最右边的那个键。对于叶节点，则是索引最大处的键：

```diff
+uint32_t get_node_max_key(void* node) {
+  switch (get_node_type(node)) {
+    case NODE_INTERNAL:
+      return *internal_node_key(node, *internal_node_num_keys(node) - 1);
+    case NODE_LEAF:
+      return *leaf_node_key(node, *leaf_node_num_cells(node) - 1);
+  }
+}
```

#### 跟踪根节点

我们终于用上了公共节点头里的 `is_root` 字段。回想一下，我们用它来决定如何拆分叶节点：

```c
  if (is_node_root(old_node)) {
    return create_new_root(cursor->table, new_page_num);
  } else {
    printf("Need to implement updating parent after split\n");
    exit(EXIT_FAILURE);
  }
}
```

下面是 getter 和 setter：

```diff
+bool is_node_root(void* node) {
+  uint8_t value = *((uint8_t*)(node + IS_ROOT_OFFSET));
+  return (bool)value;
+}
+
+void set_node_root(void* node, bool is_root) {
+  uint8_t value = is_root;
+  *((uint8_t*)(node + IS_ROOT_OFFSET)) = value;
+}
```


初始化两种节点时都应默认把 `is_root` 设为 false：

```diff
 void initialize_leaf_node(void* node) {
   set_node_type(node, NODE_LEAF);
+  set_node_root(node, false);
   *leaf_node_num_cells(node) = 0;
 }

+void initialize_internal_node(void* node) {
+  set_node_type(node, NODE_INTERNAL);
+  set_node_root(node, false);
+  *internal_node_num_keys(node) = 0;
+}
```

创建表中第一个节点时，我们应该把 `is_root` 设为 true：

```diff
     // New database file. Initialize page 0 as leaf node.
     void* root_node = get_page(pager, 0);
     initialize_leaf_node(root_node);
+    set_node_root(root_node, true);
   }
 
   return table;
```

#### 打印树

为了帮助可视化数据库的状态，我们应该更新 `.btree` 元命令，让它能打印多层树。

我要把现有的 `print_leaf_node()` 函数

```diff
-void print_leaf_node(void* node) {
-  uint32_t num_cells = *leaf_node_num_cells(node);
-  printf("leaf (size %d)\n", num_cells);
-  for (uint32_t i = 0; i < num_cells; i++) {
-    uint32_t key = *leaf_node_key(node, i);
-    printf("  - %d : %d\n", i, key);
-  }
-}
```

换成一个新的递归函数，它接收任意节点，打印该节点及其子节点。它接收一个缩进层级作为参数，每次递归调用时增加。我还加了一个很小的辅助函数来做缩进。

```diff
+void indent(uint32_t level) {
+  for (uint32_t i = 0; i < level; i++) {
+    printf("  ");
+  }
+}
+
+void print_tree(Pager* pager, uint32_t page_num, uint32_t indentation_level) {
+  void* node = get_page(pager, page_num);
+  uint32_t num_keys, child;
+
+  switch (get_node_type(node)) {
+    case (NODE_LEAF):
+      num_keys = *leaf_node_num_cells(node);
+      indent(indentation_level);
+      printf("- leaf (size %d)\n", num_keys);
+      for (uint32_t i = 0; i < num_keys; i++) {
+        indent(indentation_level + 1);
+        printf("- %d\n", *leaf_node_key(node, i));
+      }
+      break;
+    case (NODE_INTERNAL):
+      num_keys = *internal_node_num_keys(node);
+      indent(indentation_level);
+      printf("- internal (size %d)\n", num_keys);
+      for (uint32_t i = 0; i < num_keys; i++) {
+        child = *internal_node_child(node, i);
+        print_tree(pager, child, indentation_level + 1);
+
+        indent(indentation_level + 1);
+        printf("- key %d\n", *internal_node_key(node, i));
+      }
+      child = *internal_node_right_child(node);
+      print_tree(pager, child, indentation_level + 1);
+      break;
+  }
+}
```

然后更新打印函数的调用，传入 0 作为缩进层级。

```diff
   } else if (strcmp(input_buffer->buffer, ".btree") == 0) {
     printf("Tree:\n");
-    print_leaf_node(get_page(table->pager, 0));
+    print_tree(table->pager, 0, 0);
     return META_COMMAND_SUCCESS;
```

下面是新打印功能的测试用例！

```diff
+  it 'allows printing out the structure of a 3-leaf-node btree' do
+    script = (1..14).map do |i|
+      "insert #{i} user#{i} person#{i}@example.com"
+    end
+    script << ".btree"
+    script << "insert 15 user15 person15@example.com"
+    script << ".exit"
+    result = run_script(script)
+
+    expect(result[14...(result.length)]).to match_array([
+      "db > Tree:",
+      "- internal (size 1)",
+      "  - leaf (size 7)",
+      "    - 1",
+      "    - 2",
+      "    - 3",
+      "    - 4",
+      "    - 5",
+      "    - 6",
+      "    - 7",
+      "  - key 7",
+      "  - leaf (size 7)",
+      "    - 8",
+      "    - 9",
+      "    - 10",
+      "    - 11",
+      "    - 12",
+      "    - 13",
+      "    - 14",
+      "db > Need to implement searching an internal node",
+    ])
+  end
```

新格式稍微简化了一些，所以我们需要更新现有的 `.btree` 测试：

```diff
       "db > Executed.",
       "db > Executed.",
       "db > Tree:",
-      "leaf (size 3)",
-      "  - 0 : 1",
-      "  - 1 : 2",
-      "  - 2 : 3",
+      "- leaf (size 3)",
+      "  - 1",
+      "  - 2",
+      "  - 3",
       "db > "
     ])
   end
```

下面是这个新测试单独的 `.btree` 输出：

```
Tree:
- internal (size 1)
  - leaf (size 7)
    - 1
    - 2
    - 3
    - 4
    - 5
    - 6
    - 7
  - key 7
  - leaf (size 7)
    - 8
    - 9
    - 10
    - 11
    - 12
    - 13
    - 14
```

在缩进最少的一层，我们看到了根节点（一个内部节点）。它显示 `size 1`，因为它有一个键。缩进一层后，我们看到一个叶节点、一个键和另一个叶节点。根节点里的键（7）是第一个叶节点中最大的键。所有大于 7 的键都在第二个叶节点里。

#### 一个大问题

如果你一直紧跟思路，可能会注意到我们漏掉了某个重要的东西。看看如果再试着插入一行会发生什么：

```
db > insert 15 user15 person15@example.com
Need to implement searching an internal node
```

哎呀！是谁写的那条 TODO 消息？:P

下次我们会继续这部 B 树史诗，实现在多层树上的搜索。

---

[← 上一篇](/posts/db-tutorial-part-09/) | [目录](/posts/db-tutorial/) | [下一篇 →](/posts/db-tutorial-part-11/)
