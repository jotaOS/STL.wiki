# Basic data
* **Class name:** `BST`
* **Short description:** `BST` implements a binary search tree.
* **Has iterator:** yes, from the smallest value to the greatest.

# Template information
This template receives two data types.
- `T` is the data type of the tags (values).
- `_node` is the node implementation. It's set by default to `_regular_bintree_node<T>`, which is what's commonly used. Some uses, such as AVL or Red-Black, requires their own node type, so `BST` gives the option to manage them accordingly.
- `Compare` is the functor for comparisons. Defaults to `less<T>`.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `size()` | `size_t` | YES | Returns the number of elements inserted. | _O(1)_ | _O(1)_ | _O(1)_ |
| `empty()` | `bool` | YES | Whether the BST is empty or not. | _O(1)_ | _O(1)_ | _O(1)_ |
| `clear()` | NO | NO | Destroys all the elements leaving an empty BST. | _O(n)_ | _O(n)_ | _O(1)_ |
| `insert(const T& e)` | NO | NO | Inserts the element `e`. | _O(n)_ | _O(n)_ | _O(1)_ |
| `erase(const T& e)` | `bool` | NO | Erases the element `e`. All iterators pointing to it will become invalid. | _O(n)_ | _O(n)_ | _O(1)_ |
| `erase(iterator it)` | `iterator` | NO | Erases the element at `it`, which will become invalid, and returns a new iterator to the next element. | _O(n)_ | _O(1)_ | _O(1)_ |
| `find(const T& e)` | `iterator` | NO | Returns an iterator pointing to `e`. If it doesn't exist, returns `end()`. | _O(n)_ | _O(n)_ | _O(1)_ |
| `find(const T& e)` | `const_iterator` | YES | Same as above. | _O(n)_ | _O(n)_ | _O(1)_ |