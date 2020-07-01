# Basic data
* **Class name:** `AllocationVector`
* **Header:** `vector`
* **Short description:** `AllocationVector` implements a random access container with index recycling.
* **Has iterator:** no.

# Template information
`T` is the data type of the elements.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `size()` | `size_t` | YES | Returns the number of inserted elements. | _O(1)_ | _O(1)_ | _O(1)_ |
| `empty()` | `bool` | YES | Whether the container is empty or not. | _O(1)_ | _O(1)_ | _O(1)_ |
| `alloc()` | `size_t` | NO | Allocates an element and returns index. | _O(n)_ | _O(1)_ | _O(1)_ |
| `free(size_t idx)` | NO | NO | Frees an element, leaving it available for further allocations. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator[](size_t idx)` | `T&` | NO | Returns the element at position idx. | _O(1)_ | _O(1)_ | _O(1)_ |
| `operator[](size_t idx)` | `const T&` | NO | Returns the element at position idx. | _O(1)_ | _O(1)_ | _O(1)_ |