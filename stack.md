# Basic data
* **Class name:** `stack`
* **Short description:** `stack` implements a LIFO list.
* **Has iterator:** no.

# Template information
`T` is the data type of the elements.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `size()` | `size_t` | YES | Returns the number of pushed elements. | _O(1)_ | _O(1)_ | _O(1)_ |
| `empty()` | `bool` | YES | Whether the stack is empty or not. | _O(1)_ | _O(1)_ | _O(1)_ |
| `push(T e)` | NO | NO | Pushes `e`. | _O(1)_ | _O(1)_ | _O(1)_ |
| `top()` | `T&` | NO | Returns the element at the top. | _O(1)_ | _O(1)_ | _O(1)_ |
| `top()` | `const T&` | YES | Returns the element at the top. | _O(1)_ | _O(1)_ | _O(1)_ |
| `pop()` | NO | NO | Pops the element at the top. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator==(const stack<T>& other)` | `bool` | YES | Compares each element individually. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(1)_ |
| `operator!=(const stack<T>& other)` | `bool` | YES | Compares each individual element. Returns at the first mismatch. | _O(n)_ | _O(n)_ | _O(1)_ |
