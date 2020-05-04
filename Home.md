This wiki contains the whole documentation for all abstract datatypes from jotaOS' STL

Please head straight to the right sidebar to see the implemented abstract data types.

# Notes
* All the iterators in a data type are subclasses. That is, the iterator for `list` is `list::iterator`, and the constant iterator is `list::const_iterator`.
* All classes with iterators, unless specified otherwise (like in `bintree`), use:
    * `iterator begin()`
    * `const_iterator begin() const`
    * `iterator end()`
    * `const_iterator end() const`