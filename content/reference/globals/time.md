---
title: time
description: Functions that return the current time.
---

## Summary

`tick`, `time`, and `elapsedTime` return the time as a number of seconds.

```luau
local start = time()
task.wait(1)
print(time() - start) --> about 1
print(tick()) -- seconds since 1 January 1970
```

## Functions

- `tick(): number` - returns the seconds since 1 January 1970 (UTC), with a fraction. This is kept for older scripts. Use `os.time()` or `workspace:GetServerTimeNow()` in new ones;
- `time(): number` - returns the seconds since the game started running;
- `elapsedTime(): number` - the same as `time()`.
