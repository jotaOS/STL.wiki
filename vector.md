# Basic data
* **Class name:** `vector`
* **Short description:** `vector` implements a dynamic array which autoresizes.
* **Has iterator:** yes.

# Template information
`T` is the data type of the elements.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `vector()` | N/A | NO | Default constructor. Initializes an empty array. | _O(1)_ | _O(1)_ | _O(1)_ |
| `vector(const vector<T>& other)` | N/A | NO | Copy constructor. Constructs the vector as a copy from another one. | _O(n)_ | _O(n)_ | _O(n)_ |
| `vector(vector<T>&& other)` | N/A | NO | Moves a `vector` to the created object, leaving the other one unusable. | _O(1)_ | _O(1)_ | _O(1)_ |
| `~vector()` | N/A | NO | Destructor. | _O(1)_ | _O(1)_ | _O(1)_ |
| `size()` | `size_t` | YES | Returns the number of inserted elements. | _O(1)_ | _O(1)_ | _O(1)_ |
| `disp_right(size_t idx, size_t count)` | NO | NO | Displaces `count` elements to the right, starting from `idx`. Might overwrite. | _O(n²)_ | _O(n)_ | _O(n)_ |
| `disp_left(size_t idx, size_t count)` | NO | NO | Displaces `count` elements to the left, starting from `idx`. Might overwrite. | _O(n)_ | _O(n)_ | _O(n)_ |
| `push_back(T e)` | NO | NO | Appends an element at the end, reallocating if necessary. | _O(n)_ | _O(1)_ | _O(1)_ |
| `push_back(const vector<T>& other)` | NO | NO | Appends the elements of `other` at the end, reallocating if necessary. | _O(n³)_ | _O(n²)_ | _O(n²)_ |
| `pop_back()` | NO | NO | Removes the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `back()` | `T&` | NO | Returns the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `back()` | `const T&` | YES | Returns the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `push_front(T e)` | NO | NO | Inserts an element at the beginning. | _O(n²)_ | _O(n)_ | _O(n)_ |
| `pop_front()` | NO | NO | Removes the first element. | _O(n)_ | _O(n)_ | _O(n)_ |
| `front()` | `T&` | NO | Returns the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `front()` | `const T&` | YES | Returns the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `invert()` | NO | NO | Inverts the order of the elements. | _O(n)_ | _O(n)_ | _O(n)_ |
| `clear()` | NO | NO | Leaves the vector empty. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator=(const vector<T>& other)` | `vector<T>&` | NO | Assignment operator. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator=(vector<T>&& other)` | `vector<T>&` | NO | Move operator. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator[](size_t idx)` | `T&` | NO | Returns the element at position idx. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator[](size_t idx)` | `const T&` | NO | Returns the element at position idx. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator==(const vector<T>& other)` | `bool` | YES | Compares each element individually. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator!=(const vector<T>& other)` | `bool` | YES | Compares each individual element. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator+=(const vector<T>& other)` | `vector<T>&` | NO | Equivalent to `push_back(const vector<T>& other)`. | _O(n²)_ | _O(n²)_ | _O(n²)_ |
| `begin()` | `iterator` | NO | Returns an `iterator` pointing to the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end` | `iterator` | NO | Returns an `iterator` pointing past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `begin()` | `const_iterator` | YES | Returns an `iterator` pointing to the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end()` | `const_iterator` | YES | Returns an `iterator` pointing past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `cbegin()` | `const_iterator` | YES | Returns an `iterator` pointing to the first element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `cend()` | `const_iterator` | YES | Returns an `iterator` pointing past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |