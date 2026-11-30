---
title: ModuleScript
description: Code that other scripts load with require.
---

## Summary

A `ModuleScript` holds code that runs when a script calls [`require`](../globals/require.md) on it. The value the module returns is given to the caller. See [ModuleScripts](../../guides/modulescripts.md).

```luau
-- ModuleScript named Greeter in ReplicatedStorage
local Greeter = {}

function Greeter.greet(name)
	return "Hello, " .. name
end

return Greeter
```

```luau
local Greeter = require(game:GetService("ReplicatedStorage").Greeter)
print(Greeter.greet("Vortex"))
```

## Properties

- `Name`, `ClassName`, `Parent`.

## Notes

- `Source` cannot be read or set from a script, so a `ModuleScript` created with `Instance.new` has no code.
