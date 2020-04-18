# Basic data
* **Class name:** `window`
* **Short description:** `window` is a made up data type that behaves like an open book.
* **Has iterator:** yes.

# Deep explanation
`window` behaves like an open book. Contains a state in which are the currently two open pages. Given a `window` with 3 elements, possible states can be:
* 0 elements at the left, 3 at the right.
* 1 elements at the left, 2 at the right.
* 2 elements at the left, 1 at the right.
* 3 elements at the left, 0 at the right.

Going one page to the left and one to the right is _O(1)_, and it's more efficient in memory than a doubly linked list.

`window` has a special iterator whose `begin` depends on the state. `*begin()` would be the element at the right, and `*end()` the last one.

This data type is not my own, but one that showed up in an exercise for Data Structures at my university. I asked the professor whether this is an actual used data type, as I couldn't find any information about it in the internet. Turns out it's made up. I use it in jotaOS for the keyboard buffer.

# Template information
`T` is the data type of the elements.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `size()` | `size_t` | YES | Returns the number of inserted elements. | _O(1)_ | _O(1)_ | _O(1)_ |
| `get()` | `T&` | NO | Gets the element currently at the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `get()` | `const T&` | YES | Gets the element currently at the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `put(T e)` | NO | NO | Inserts an element on top of the one currently at the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `remove()` | NO | NO | Removes the element currently at the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `clear()` | NO | NO | Removes all the elements, leaving an empty `window`. | _O(n)_ | _O(n)_ | _O(n)_ |
| `left()` | NO | NO | Goes to the left. That is, the element currently at the left goes to the right. | _O(1)_ | _O(1)_ | _O(1)_ |
| `right()` | NO | NO | Goes to the right. That is, the element currently at the right goes to the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `nleft()` | `size_t` | YES | Returns the number of elements at the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `nright()` | `size_t` | YES | Returns the number of elements at the right. | _O(1)_ | _O(1)_ | _O(1)_ |
| `isBeginning()` | `bool` | YES | Whether there are no pages at the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `isFirst()` | `bool` | YES | Whether there is exactly one page at the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `isLast()` | `bool` | YES | Whether there are no pages at the right. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator++()` | `window<T>&` | NO | Goes to the right. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator++(int)` | `window<T>&` | NO | Goes to the right. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator--()` | `window<T>&` | NO | Goes to the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator--(int)` | `window<T>&` | NO | Goes to the left. | _O(1)_ | _O(1)_ | _O(1)_ |
| `begin()` | `iterator` | NO | Returns an iterator to the first element at the right. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end()` | `iterator` | NO | Returns an iterator past the last element. | _O(1)_ | _O(1)_ | _O(1)_ |
| `begin()` | `iterator` | YES | Returns an iterator to the first element at the right. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end()` | `iterator` | YES | Returns an iterator to the last element. | _O(1)_ | _O(1)_ | _O(1)_ |