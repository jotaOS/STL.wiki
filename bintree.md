# Basic data
* **Class name:** `bintree`
* **Short description:** `bintree` implements a binary tree.
* **Has iterator:** yes, eight of them. These are: `(const_)preorder_iterator`, `(const_)postorder_iterator`, `(const_)inorder_iterator`, `(const_)level_iterator`.

# Template information
This template receives two data types.
- `T` is the data type of the tags.
- `_node` (aliased to `node`) is the node implementation. It's set by default to `_regular_bintree_node<T>`, which is what's commonly used. Some uses, such as Red-Black, requires their specific type of nodes, so `bintree` gives the option to manage them accordingly.

# Node methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `node()` | N/A | NO | Constructs a null node. | _O(1)_ | _O(1)_ | _O(1)_ |
| `node(const T& tag)` | N/A | NO | Constructs a null node with the tag `tag`. | _O(1)_ | _O(1)_ | _O(1)_ |
| `node(const node& other)` | N/A | NO | Shallow copy constructor. | _O(1)_ | _O(1)_ | _O(1)_ |
| `null()` | `bool` | YES | Whether the node is null or not. | _O(1)_ | _O(1)_ | _O(1)_ |
| `parent()` | `node` | YES | Returns the parent node. | _O(1)_ | _O(1)_ | _O(1)_ |
| `left()` | `node` | YES | Returns the left child. | _O(1)_ | _O(1)_ | _O(1)_ |
| `right()` | `node` | YES | Returns the right child. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator*()` | `T&` | NO | Returns the tag. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator*()` | `const T&` | YES | Returns the tag. | _O(1)_ | _O(1)_ | _O(1)_ |
| `remove()` | NO | NO | Removes the node, leaving it null. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator=(const node& other)` | `node&` | NO | Shallow copies the node. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator==(const node& other)` | `bool` | YES | Whether two nodes are the same. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator!=(const node& other)` | `bool` | YES | Whether two nodes are different. | _O(1)_ | _O(1)_ | _O(1)_ |

# Bintree methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `bintree()` | N/A | NO | Creates a `bintree` with no root. | _O(1)_ | _O(1)_ | _O(1)_ |
| `bintree(const T& root_tag)` | N/A | NO | Creates a `bintree` with its root's tag set to `root_tag`. | _O(1)_ | _O(1)_ | _O(1)_ |
| `bintree(const bintree<T, _node>& other)` | N/A | NO | Creates a deep copy of another tree. | _O(n)_ | _O(n)_ | _O(n)_ |
| `bintree(bintree<T, _node>&& other)` | N/A | NO | Movement constructor. | _O(1)_ | _O(1)_ | _O(1)_ |
| `root()` | `node` | YES | Returns the root. | _O(1)_ | _O(1)_ | _O(1)_ |
| `size()` | `size_t` | YES | Returns the number of nodes. | _O(n)_ | _O(n)_ | _O(n)_ |
| `empty()` | `bool` | YES | Whether the tree is empty (has no root). | _O(1)_ | _O(1)_ | _O(1)_ |
| `clear()` | NO | NO | Destroys all the nodes and leaves it empty. | _O(n)_ | _O(n)_ | _O(n)_ |
| `graft_left(node n, bintree<T, _node>& branch)` | NO | NO | Grafts `branch` at the left of `n`, a node of the current tree, leaving `branch` empty. | _O(n)_ | _O(1)_ | _O(1)_ |
| `insert_left(node n, const T& tag)` | NO | NO | Inserts a new node with tag `tag` at the left of `n`. | _O(n)_ | _O(1)_ | _O(1)_ |
| `graft_right(node n, bintree<T, _node>& branch)` | NO | NO | Grafts `branch` at the right of `n`. Leaves `branch` empty. | _O(n)_ | _O(1)_ | _O(1)_ |
| `insert_right(node n, const T& tag)` | NO | NO | Inserts a new node with tag `tag` at the right of `n`. | _O(n)_ | _O(1)_ | _O(1)_ |
| `prune_left(node n, bintree<T, _node>& dest)` | NO | NO | Prunes the left branch of `n`, which becomes a null tree, and moves it to `dest`. | _O(n)_ | _O(1)_ | _O(1)_ |
| `prune_right(node n, bintree<T, _node>& dest)` | NO | NO | Prunes the right branch of `n`, which becomes a null tree, and moves it to `dest`. | _O(n)_ | _O(1)_ | _O(1)_ |
| `assign_subtree(const bintree<T, _node>& tree, node n)` | NO | NO | Replaces `this` with a deep copy of a tree with root `n`. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator=(const bintree<T, _node>& other)` | `bintree<T, _node>&` | NO | Deep copy. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator==(const bintree<T, _node>& other)` | `bool` | YES | Whether two trees are equivalent. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator!=(const bintree<T, _node>& other)` | `bool` | YES | Whether two trees are different. | _O(n)_ | _O(n)_ | _O(n)_ |

**NOTE:** Methods which in worst case are _O(n)_ and in mid case are _O(1)_ are always _O(1)_ if the destination is null. For instance, `insert_right` is always _O(1)_ if `n.right().null()`. In case it's not, it destroys the whole subtree so it is _O(n)_.