The library inserts some helpful functions into the default string metatable, meaning you don't have to do anything to get them.

## Functions

```lua
string.randomString(length: number, chars: nil|string[]) -> string
```

Creates a random string of given length

#### Parameters
- `length`: `number` - Length of string
- `chars`: `nil|string[]` - Optional. Charset for random characters, if not provided uses default: `0-9,a-z,A-Z`

#### Returns
- `string` `str` - Random string of length from charset

---

```lua
string.cont(_str1, _str2) -> boolean
```
Checks if <code class=var>_str1</code> contains <code class=var>_str2</code>

#### Parameters
- `_str1`: `string` - String to check in
- `_str2`: `string` -  String to check for

#### Returns
- `boolean` `contains` - If <code class=var>_str2</code> is in <code class=var>_str1</code>

---

```lua
string.split(_str1, _sep) -> string[]
```

Splits <code class=var>_str1</code> on every occurrence of <code class=var>_sep</code>

#### Parameters
- `_str1`: `string` - String to split
- `_sep`: `string` - String to split on

#### Returns
- `string[]` `sections` - Sections of <code class=var>_str1</code> split around <code class=var>_sep</code>

---

```lua
string.start(_str1, _str2) -> boolean
```

Checks if <code class=var>_str1</code> starts with <code class=var>_str2</code>

#### Parameters
- `_str1`: `string` - String to check in
- `_str2`: `string` - String to check for

#### Returns
- `boolean` `starts` - If <code class=var>_str1</code> starts with <code class=var>_str2</code>

---

```lua
string.ends(_str1, _str2) -> boolean
```

Checks if <code class=var>_str1</code> ends with <code class=var>_str2</code>

#### Parameters
- `_str1`: `string` String to check in
- `_str2`: `string` String to check for

#### Returns
- `boolean` `ends` - If <code class=var>_str1</code> ends with <code class=var>_str2</code>