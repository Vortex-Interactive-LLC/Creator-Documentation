---
title: ServerScriptService
description: The service that holds server scripts.
---

## Summary

`ServerScriptService` holds [`Script`](./script.md) objects that run on the server. Its contents are not sent to clients, so a client sees it empty.

```luau
local ServerScriptService = game:GetService("ServerScriptService")
for _, script in ServerScriptService:GetChildren() do
	print(script.Name)
end
```

## Notes

- A `Script` runs while it is in `ServerScriptService` or the `Workspace`. A `LocalScript` does not run here;
- [`ModuleScript`](./modulescript.md) objects here can be required only by server scripts;
- It has the properties and methods of an [`Instance`](./instance.md).
