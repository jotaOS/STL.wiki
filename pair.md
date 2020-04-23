# Basic data
* **Class name:** `pair`
* **Short description:** `pair` implements a pair of two objects.
* **Has iterator:** no.

# Template information
`T` is the data type of the first element, `Q` the second's.

# Information
A pair consists in a default constructor, and a `pair(const T& t, const Q& q)`, which creates the pair _(t, q)_. The objects can be accessed and modified without methods: `f` for _first_, `s` for _second_.

`operator<(const pair& other)` is implemented, which is equivalent to `f < other.f`.