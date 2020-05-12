# Basic data
* **Class name:** `map`
* **Short description:** `map` implements an ordered map, sorted by key, which performs insertion, deletion and search in _O(log n)_.
* **Has iterator:** yes, from the smallest value to the greatest.

# Template information
- `T` is the data type of the key.
- `Q` is the data type of the values.
- `Compare` is the functor for comparisons. Defaults to `less<pair<T, Q>>`.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `size()` | `size_t` | YES | Returns the number of elements inserted. | _O(1)_ | _O(1)_ | _O(1)_ |
| `empty()` | `bool` | YES | Whether the tree is empty or not. | _O(1)_ | _O(1)_ | _O(1)_ |
| `clear()` | NO | NO | Destroys all the elements leaving an empty map. | _O(n)_ | _O(n)_ | _O(1)_ |
| `insert(const pair<T, Q>& e)` | NO | NO | Inserts the pair _(key, value)_ `e`. | _O(log n)_ | _O(log n)_ | _O(1)_ |
| `erase(const pair<T, Q>& e)` | `bool` | NO | Erases the pair `e`. All iterators pointing to it will become invalid. | _O(log n)_ | _O(log n)_ | _O(1)_ |
| `erase(iterator it)` | `iterator` | NO | Erases the pair at `it`, which will become invalid, and returns a new iterator to the next pair. | _O(log n)_ | _O(log n)_ | _O(1)_ |
| `find(const pair<T, Q>& e)` | `iterator` | NO | Returns an iterator pointing to `e`. If it doesn't exist, returns `end()`. | _O(log n)_ | _O(log n)_ | _O(1)_ |
| `find(const pair<T, Q>& e)` | `const_iterator` | YES | Same as above. | _O(log n)_ | _O(log n)_ | _O(1)_ |
| `operator[](const T& t)` | `Q&` | NO | Returns a reference to the value of the key `t`. If it doesn't exist, inserts it with the default value of `Q`, and returns a valid reference to it.| _O(log n)_ | _O(log n)_ | _O(1)_ |