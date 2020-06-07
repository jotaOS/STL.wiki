# Basic data
* **Class name:** `string`
* **Short description:** `string` implements... Well... A string.
* **Has iterator:** yes.

# Template information
No template. This is non-STL.

# Methods
String inherits from `vector<char>`. Telling this breaks encapsulation, I don't care. All methods of vector work plus those described here.

| Name | Returns | Const | Description | Efficiency (worst case) | Efficiency (mid case) | Efficiency (best case) |
| --- | --- | --- | --- | --- | --- | --- |
| `string(const char* other)` | N/A | NO | Initializes a string from a `char` array. | _O(n)_ | _O(n)_ | _O(n)_ |
| `length()` | `size_t` | YES | Returns the length of the string. | _O(1)_ | _O(1)_ | _O(1)_ |
| `isNatural()` | `bool` | YES | Whether the string contains a natural number (`[0-9]*`). | _O(n)_ | _O(n)_ | _O(1)_ |
| `append(const string& other)` | NO | NO | Appends a string at the end of this one. | _O(n)_ | _O(n)_ | _O(n)_ |
| `appendb(const string& other)` | NO | NO | Appends a string at the beginning of this one. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator=(const char* other)` | `string&` | NO | I think you can tell. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator+(const string& other)` | `string` | YES | Concatenates two strings. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator+=(const string& other)` | `string&` | NO | Same behavior as `append`. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator+=(char c)` | `string&` | NO | Appends a character at the end. | _O(n)_ | _O(1)_ | _O(1)_ |
| `split(char c)` | `list<string>` | YES | Splits a string using `c` as delimiter. | _O(n)_ | _O(n)_ | _O(n)_ |
| `operator<(const string& other)` | `bool` | YES | Lexicographical order. | _O(n)_ | _O(n)_ | _O(1)_ |
| `operator>(const string& otehr)` | `bool` | YES | Lexicographical order. | _O(n)_ | _O(n)_ | _O(1)_ |