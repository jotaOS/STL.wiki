# Basic data
* **Class name:** `dlist`
* **Short description:** `dlist` implements a doubly linked list.
* **Has iterator:** yes.

This abstract data type has no use in jotaOS at the time of writing this. Therefore, it has not been deeply test and may contain bugs.

# Template information
`T` is the data type of the elements.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `dlist()` | N/A | NO | Default constructor. Initializes an empty list. | _O(1)_ | _O(1)_ | _O(1)_ |
| `dlist(const dlist<T>& other)` | N/A | NO | Copy constructor. Constructs the list as a copy from another one. | _O(n)_ | _O(n)_ | _O(n)_ |
| `dlist(dlist<T>&& other)` | N/A | NO | Moves a `dlist` to the created object, leaving the other one unusable. | _O(1)_ | _O(1)_ | _O(1)_ |
| `~dlist` | N/A | NO | Destructor. | _O(n)_ | _O(n)_ | _O(n)_ |
| `size()` | `size_t` | YES | Returns the number of inserted elements. | _O(1)_ | _O(1)_ | _O(1)_ |
| `clear()` | NO | NO | Clears the list, leaving it a zero elements. | _O(n)_ | _O(n)_ | _O(n)_ |
| `insert(iterator it, T e)` | `iterator` | NO | Inserts the element `e` at `it`. If `it` is `end()`, it pushes back. If it is `begin()`, it pushes front. Otherwise, `it` will be the next of `e`. Returns an iterator to the inserted element. |
| `remove(iterator it)` | `iterator` | NO | Removes the element at `it`. Returns an iterator to the next element, and the passed as parameter becomes unusable. |
| `push_back(T e)` | NO | NO | Appends an element at the end. | _O(1)_ | _O(1)_ | _O(1)_ |
| `pop_back()` | NO | NO | Removes the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `back()` | `T&` | NO | Returns the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `back()` | `const T&` | YES | Returns the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `push_front(T e)` | NO | NO | Inserts an element at the beginning. | _O(1)_ | _O(1)_ | _O(1)_ |
| `pop_front()` | NO | NO | Removes the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `front()` | `T&` | NO | Returns the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `front()` | `const T&` | YES | Returns the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator=(const dlist<T>& other)` | `dlist<T>&` | NO | Assignment operator. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator=(dlist<T>&& other)` | `dlist<T>&` | NO | Move operator. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator==(const dlist<T>& other)` | `bool` | YES | Compares each element individually. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(1)_ |
| `operator!=(const dlist<T>& other)` | `bool` | YES | Compares each individual element. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(1)_ |
| `begin()` | `iterator` | NO | Returns an `iterator` pointing to the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end` | `iterator` | NO | Returns an `iterator` pointing past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `begin()` | `const_iterator` | YES | Returns an `iterator` pointing to the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end()` | `const_iterator` | YES | Returns an `iterator` pointing past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `cbegin()` | `const_iterator` | YES | Returns an `iterator` pointing to the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `cend()` | `const_iterator` | YES | Returns an `iterator` pointing past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |