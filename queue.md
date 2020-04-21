# Basic data
* **Class name:** `queue`
* **Short description:** `queue` implements a FIFO list.
* **Has iterator:** no.

# Template information
`T` is the data type of the elements.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `size()` | `size_t` | YES | Returns the number of pushed elements. | _O(1)_ | _O(1)_ | _O(1)_ |
| `empty()` | `bool` | YES | Whether the queue is empty or not. | _O(1)_ | _O(1)_ | _O(1)_ |
| `push(T e)` | NO | NO | Pushes `e`. | _O(1)_ | _O(1)_ | _O(1)_ |
| `front()` | `T&` | NO | Returns the element at the front. | _O(1)_ | _O(1)_ | _O(1)_ |
| `front()` | `const T&` | YES | Returns the element at the front. | _O(1)_ | _O(1)_ | _O(1)_ |
| `back()` | `T&` | NO | Returns the element at the back. | _O(1)_ | _O(1)_ | _O(1)_ |
| `back()` | `const T&` | YES | Returns the element at the back. | _O(1)_ | _O(1)_ | _O(1)_ |
| `pop()` | NO | NO | Pops the element at the front. | _O(1)_ | _O(1)_ | _O(1)_ |
| `frontpop()` | `T` | NO | Pops and returns the element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator==(const queue<T>& other)` | `bool` | YES | Compares each element individually. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(1)_ |
| `operator!=(const queue<T>& other)` | `bool` | YES | Compares each individual element. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(1)_ |
