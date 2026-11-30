---
title: Instance
description: The base class of every object in the game.
---

## Summary

Every class inherits the properties, methods, and signals of `Instance`. New instances are made with [`Instance.new`](../globals/instance-new.md).

```luau
local folder = Instance.new("Folder")
folder.Name = "Coins"
folder.Parent = workspace

for _, child in workspace:GetChildren() do
	print(child:GetFullName(), child.ClassName)
end
```

## Properties

- `Name` - `string`, the name of the instance;
- `ClassName` - `string`, read-only, the class of the instance;
- `Parent` - [`Instance`](./instance.md) | `nil`, the parent in the hierarchy, or `nil` when it has none;
- `Archivable` - `boolean`, whether the instance is saved with the place and copied by `Clone`. Defaults to `true`. A `Player` cannot be made archivable;
- `Id` - `number`, read-only, the number that identifies the instance.

## Methods

- `Clone(): Instance?` - returns a copy of the instance and its archivable descendants, with no parent. Returns `nil` when `Archivable` is `false`;
- `Destroy()` - sets `Parent` to `nil`, disconnects the instance's connections, and destroys its descendants. A destroyed instance cannot be used again;
- `GetChildren(): { Instance }` - returns the direct children;
- `GetDescendants(): { Instance }` - returns the children, their children, and so on;
- `FindFirstChild(name: string, recursive: boolean?): Instance?` - returns the first child named `name`, or `nil`. When `recursive` is `true`, every descendant is searched;
- `FindFirstChildOfClass(className: string): Instance?` - returns the first child whose class is exactly `className`, or `nil`;
- `FindFirstChildWhichIsA(className: string, recursive: boolean?): Instance?` - returns the first child whose class is `className` or inherits from it, or `nil`. When `recursive` is `true`, every descendant is searched;
- `FindFirstAncestor(name: string): Instance?` - returns the closest ancestor named `name`, or `nil`;
- `FindFirstAncestorOfClass(className: string): Instance?` - returns the closest ancestor whose class is exactly `className`, or `nil`;
- `FindFirstAncestorWhichIsA(className: string): Instance?` - returns the closest ancestor whose class is `className` or inherits from it, or `nil`;
- `WaitForChild(name: string, timeout: number?): Instance?` - returns the child named `name`, yielding until it exists. Returns `nil` if `timeout` seconds pass first;
- `IsA(className: string): boolean` - returns whether the class is `className` or inherits from it;
- `GetFullName(): string` - returns the names of the instance and its ancestors joined with `.`, starting below `game`, such as `Workspace.Model.Part`;
- `GetAttribute(name: string): any` - returns the attribute `name`, or `nil`;
- `GetAttributes(): { [string]: any }` - returns every attribute, keyed by name;
- `SetAttribute(name: string, value: any)` - sets the attribute `name`. `nil` removes it;
- `GetAttributeChangedSignal(name: string): Signal` - returns a signal that fires when the attribute `name` changes;
- `GetPropertyChangedSignal(property: string): Signal` - returns a signal that fires when `property` changes. Raises an error if the class has no such property;
- `AddTag(tag: string)` - adds `tag`. Adding a tag the instance already has does nothing;
- `RemoveTag(tag: string)` - removes `tag`. Removing a tag the instance does not have does nothing;
- `HasTag(tag: string): boolean` - returns whether the instance has `tag`;
- `GetTags(): { string }` - returns the tags in the order they were added.

## Signals

- `ChildAdded(child: Instance)` - fires when an instance becomes a direct child;
- `ChildRemoved(child: Instance)` - fires when a direct child is reparented or destroyed;
- `Changed(property: string)` - fires when a property changes, with the property name. On [value objects](../../guides/values.md), it passes the new `Value` instead;
- `AttributeChanged(name: string)` - fires when an attribute is set, changed, or removed.

## Notes

- An attribute value can be a `boolean`, `number`, `string`, [`Vector3`](../datatypes/vector3.md), [`Vector2`](../datatypes/vector2.md), [`CFrame`](../datatypes/cframe.md), [`Color3`](../datatypes/color3.md), [`UDim`](../datatypes/udim.md), [`UDim2`](../datatypes/udim2.md), [`Rect`](../datatypes/rect.md), [`NumberRange`](../datatypes/number-range.md), or `EnumItem`. Other values raise an error;
- An attribute name is 1 to 100 characters of letters, digits, `_`, `.`, `-`, and `/`, and cannot start with `VRTX`. The attributes of one instance can use at most 1 MB in total;
- `WaitForChild` without a `timeout` writes an "Infinite yield possible" warning to the output after 5 seconds of waiting;
- A tag is 1 to 255 bytes of text with no control characters, and an instance can have at most 100 tags. See [Tags](../../guides/tags.md);
- `GetPivot`, `PivotTo`, and `MoveTo` are on [`Part`](./part.md) and [`Model`](./model.md).
