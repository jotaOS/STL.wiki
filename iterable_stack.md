# Basic data
* **Class name:** `iterable_stack`
* **Short description:** `iterable_stack` implements a LIFO list which is iterable. Why? Does it make any sense? No. I just use it for `window`, a `list` would have been better but harder to code. Might change it at some point. You probably will never need this abstract data type.
* **Has iterator:** yes. Goes from the bottom (first pushed element) to the top. That is, in the opposite way of doing pops.

# Template information
`T` is the data type of the elements.

# Methods
Inherits publicly from `stack`, so it has all its methods, plus those written here.

| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `begin()` | `iterator` | NO | Returns an iterator to the bottom of the stack. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end()` | `iterator` | NO | Returns an iterator to past the top. | _O(1)_ | _O(1)_ | _O(1)_ |
| `begin()` | `const_iterator` | YES | Returns an iterator to the bottom of the stack. | _O(1)_ | _O(1)_ | _O(1)_ |
| `end()` | `const_iterator` | YES | Returns an iterator to past the top. | _O(1)_ | _O(1)_ | _O(1)_ |
| `cbegin()` | `const_iterator` | YES | Returns an iterator to the bottom of the stack. | _O(1)_ | _O(1)_ | _O(1)_ |
| `cend()` | `const_iterator` | YES | Returns an iterator to past the top. | _O(1)_ | _O(1)_ | _O(1)_ |