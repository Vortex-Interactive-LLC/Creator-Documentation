---
title: Runtime standard libraries
description: The standard Luau libraries available to scripts.
---

## Summary

Scripts have the standard Luau libraries: `coroutine`, `math`, `string`, `table`, `bit32`, `buffer`, `utf8`, `os`, `debug`, and `vector`. They work the same in a `Script` and a `LocalScript`, and cannot be changed by scripts.

```luau
print(math.clamp(5, 0, 3)) --> 3
print(string.split("a,b", ",")[2]) --> b
print(table.concat({ "a", "b", "c" }, "-")) --> a-b-c
```

## Functions

### coroutine

`close`, `create`, `isyieldable`, `resume`, `running`, `status`, `wrap`, `yield`

### math

`abs`, `acos`, `asin`, `atan`, `atan2`, `ceil`, `clamp`, `cos`, `cosh`, `deg`, `exp`, `floor`, `fmod`, `frexp`, `ldexp`, `lerp`, `log`, `log10`, `map`, `max`, `min`, `modf`, `noise`, `pow`, `rad`, `random`, `randomseed`, `round`, `sign`, `sin`, `sinh`, `sqrt`, `tan`, `tanh`

### string

`byte`, `char`, `find`, `format`, `gmatch`, `gsub`, `len`, `lower`, `match`, `pack`, `packsize`, `rep`, `reverse`, `split`, `sub`, `unpack`, `upper`

### table

`clear`, `clone`, `concat`, `create`, `find`, `foreach`, `foreachi`, `freeze`, `getn`, `insert`, `isfrozen`, `maxn`, `move`, `pack`, `remove`, `sort`, `unpack`

## Notes

- `os` has only `os.time`, `os.clock`, `os.date`, and `os.difftime`. See [`os`](./os.md);
- `shared` is not defined.
