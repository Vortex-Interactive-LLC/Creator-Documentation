---
title: task
description: Functions that schedule and pause threads.
---

## Summary

The `task` library runs functions later or alongside the current code, and pauses the current thread.

```luau
task.spawn(function()
	print("runs now")
end)

task.delay(2, function()
	print("runs after 2 seconds")
end)

local elapsed = task.wait(1)
print(elapsed)
```

## Functions

- `task.spawn(callback: function | thread, ...: any): thread` - runs `callback` with the arguments right away, before the calling code continues, and returns its thread;
- `task.defer(callback: function | thread, ...: any): thread` - runs `callback` with the arguments later in the same frame, and returns its thread;
- `task.delay(duration: number, callback: function | thread, ...: any): thread` - runs `callback` with the arguments after `duration` seconds, and returns its thread;
- `task.wait(duration: number?): number` - yields for at least `duration` seconds, or until the next frame when `duration` is missing or `0`. Returns the seconds that passed;
- `task.cancel(thread: thread)` - stops a thread so it does not run or resume.

## Notes

- A `duration` must be finite. Negative durations count as `0`;
- The globals `wait`, `delay`, and `spawn` are also available. `wait` and `delay` match `task.wait` and `task.delay`, and `spawn` matches `task.defer`.
