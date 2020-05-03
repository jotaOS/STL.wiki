# Basic data
* **Class name:** `AVL`
* **Short description:** `AVL` implements an _Adelson-Velsky and Landis_ tree, which performs insertion, deletion and search in _O(log n)_.
* **Has iterator:** yes, from the smallest value to the greatest.

# Template information
- `T` is the data type of the elements.
- `Compare` is the functor for comparisons. Defaults to `less<T>`.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `size()` | `size_t` | YES | Returns the number of elements inserted. | _O(1)_ | _O(1)_ | _O(1)_ |
| `empty()` | `bool` | YES | Whether the tree is empty or not. | _O(1)_ | _O(1)_ | _O(1)_ |
| `clear()` | NO | NO | Destroys all the elements leaving an empty AVL. | _O(n)_ | _O(n)_ | _O(1)_ |
| `insert(const T& e)` | NO | NO | Inserts the element `e`. | _O(log n)_ | _O(log n)_ | _O(1)_ |
| `erase(const T& e)` | `bool` | NO | Erases the element `e`. All iterators pointing to it will become invalid. | _O(log n)_ | _O(log n)_ | _O(1)_ |
| `erase(iterator it)` | `iterator` | NO | Erases the element at `it`, which will become invalid, and returns a new iterator to the next element. | _O(log n)_ | _O(log n)_ | _O(1)_ |
| `find(const T& e)` | `iterator` | NO | Returns an iterator pointing to `e`. If it doesn't exist, returns `end()`. | _O(log n)_ | _O(log n)_ | _O(1)_ |
| `find(const T& e)` | `const_iterator` | YES | Same as above. | _O(log n)_ | _O(log n)_ | _O(1)_ |