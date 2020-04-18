# Basic data
* **Class name:** `list`
* **Short description:** `list` implements a singly linked list.
* **Has iterator:** yes.

# Template information
`T` is the data type of the elements.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `list()` | N/A | NO | Default constructor. Initializes an empty list. | _O(1)_ | _O(1)_ | _O(1)_ |
| `list(const list<T>& other)` | N/A | NO | Copy constructor. Constructs the list as a copy from another one. | _O(n)_ | _O(n)_ | _O(n)_ |
| `list(list<T>&& other)` | N/A | NO | Moves a `list` to the created object, leaving the other one unusable. | _O(1)_ | _O(1)_ | _O(1)_ |
| `~list` | N/A | NO | Destructor. | _O(n)_ | _O(n)_ | _O(n)_ |
| `size()` | `size_t` | YES | Returns the number of inserted elements. | _O(1)_ | _O(1)_ | _O(1)_ |
| `push_back(T e)` | NO | NO | Appends an element at the end. | _O(1)_ | _O(1)_ | _O(1)_ |
| `back()` | `T&` | NO | Returns the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `back()` | `const T&` | YES | Returns the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `push_front(T e)` | NO | NO | Inserts an element at the beginning. | _O(1)_ | _O(1)_ | _O(1)_ |
| `pop_front()` | NO | NO | Removes the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `front()` | `T&` | NO | Returns the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `front()` | `const T&` | YES | Returns the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator=(const list<T>& other)` | `list<T>&` | NO | Assignment operator. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator=(list<T>&& other)` | `list<T>&` | NO | Move operator. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator==(const list<T>& other)` | `bool` | YES | Compares each element individually. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator!=(const list<T>& other)` | `bool` | YES | Compares each individual element. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(n)_ |
| `begin()` | `iterator` | NO | Returns an `iterator` pointing to the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end` | `iterator` | NO | Returns an `iterator` pointing past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `begin()` | `const_iterator` | YES | Returns an `iterator` pointing to the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end()` | `const_iterator` | YES | Returns an `iterator` pointing past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `cbegin()` | `const_iterator` | YES | Returns an `iterator` pointing to the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `cend()` | `const_iterator` | YES | Returns an `iterator` pointing past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |