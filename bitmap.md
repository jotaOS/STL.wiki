# Basic data
* **Class name:** `bitmap`
* **Short description:** `bitmap` implements... Well... A bitmap.
* **Has iterator:** no.

The bit 0 of the bitmap is the MSB. It is mainly used in the kernel for JOTAFS.

# Template information
This data type is not abstract. It is not a template, so it's arguable why this is in the STL, where T stands for template. It might be commonly used though.

# Methods
| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `bitmap(size_t sz, uint8_t* data)` | NO | NO | Creates a bitmap of `sz` bits linked to the array `data`. It does not copy the contents, but acts directly on them. |
| `set(size_t idx, bool v)` | NO | NO | Sets the `idx`-th bit `v`. | _O(1)_ | _O(1)_ | _O(1)_ |
| `get(size_t idx)` | `bool` | YES | Gets the `idx`-th bit. | _O(1)_ | _O(1)_ | _O(1)_ |
| `getFirstZero()` | `size_t` | YES | Returns the index of the first zero. If there isn't, returns an impossible value, `sz`. | _O(n)_ | _O(n)_ | _O(1)_ |
| `getFirstZeroAndFlip()` | `size_t` | NO | Returns the index of the first zero, which, in case there is, is turned into a one. | _O(n)_ | _O(n)_ | _O(1)_ |
| `getAllOne()` | `bool` | YES | Whether all the bits are 1. Returns `false` at the first mismatch. | _O(n)_ | _O(n)_ | _O(1)_ |