---
title: Enum
description: Every enum and its items.
---

## Summary

The `Enum` global holds every enum, such as `Enum.KeyCode` and `Enum.Material`. Each enum is an [`Enum`](../datatypes/enum.md), and each item is an [`EnumItem`](../datatypes/enumitem.md). `tostring` of an item returns `Enum.<enum>.<item>`.

```luau
part.Material = Enum.Material.Neon
print(Enum.KeyCode:FromName("Space"))
```

## Enums

### AccessoryType

`Back`, `Face`, `Front`, `Hair`, `Hat`, `Neck`, `Shoulder`, `Unknown`, `Waist`

### ActuatorRelativeTo

`Attachment0`, `Attachment1`, `World`

### ActuatorType

`Motor`, `None`, `Servo`

### AlphaMode

`Overlay`, `Transparency`

### AnimationPriority

`Action`, `Action2`, `Action3`, `Action4`, `Core`, `Idle`, `Movement`

### ApplyStrokeMode

`Border`, `Contextual`

### AspectType

`FitWithinMaxSize`, `ScaleWithParentSize`

### AssetFetchStatus

`Failure`, `Success`, `TimedOut`

### AssetType

`Face`, `FaceAccessory`, `Hair`, `Hat`, `Other`, `Pants`, `Shirt`

### AssetTypeVerification

`Always`, `ClientOnly`, `Default`

### AutomaticCanvasSize

`None`, `X`, `XY`, `Y`

### AutomaticSize

`None`, `X`, `XY`, `Y`

### AvatarAnimation

`Climb`, `Fall`, `Idle`, `Jump`, `Sit`, `Swim`, `SwimIdle`, `Walk`

### Axis

`X`, `Y`, `Z`

### BodyType

`Female`, `Male`

### CameraMode

`Classic`, `LockFirstPerson`

### CameraType

`Attach`, `Custom`, `Fixed`, `Follow`, `Orbital`, `Scriptable`, `Track`, `Watch`

### CollisionFidelity

`Box`, `Default`, `Hull`, `PreciseConvexDecomposition`, `Tunable`

### ConsumableDecision

`Granted`, `NotProcessedYet`

### ControlMode

`Classic`, `MouseLockSwitch`

### DataStoreRequestType

`GetAsync`, `GetSortedAsync`, `GetVersionAsync`, `ListAsync`, `OnUpdate`, `OrderedList`, `OrderedRead`, `OrderedRemove`, `OrderedWrite`, `RemoveVersionAsync`, `SetIncrementAsync`, `SetIncrementSortedAsync`, `StandardList`, `StandardRead`, `StandardRemove`, `StandardWrite`, `UpdateAsync`

### DominantAxis

`Height`, `Width`

### EasingDirection

`In`, `InOut`, `Out`

### EasingStyle

`Back`, `Bounce`, `Circular`, `Cubic`, `Elastic`, `Exponential`, `Linear`, `Quad`, `Quart`, `Quint`, `Sine`

### ExplosionType

`Craters`, `CratersAndDebris`, `NoCraters`

### FillDirection

`Horizontal`, `Vertical`

### Font

`Bangers`, `Figtree`, `Fredoka`, `Lora`, `Mono`, `Oswald`, `Pacifico`, `PressStart2P`, `Roboto`

### FontStyle

`Italic`, `Normal`

### FontWeight

`Bold`, `ExtraBold`, `ExtraLight`, `Heavy`, `Light`, `Medium`, `Regular`, `SemiBold`, `Thin`

### GradientInterpolation

`Perceptual`, `Rgb`

### HighlightDepthMode

`AlwaysOnTop`, `Occluded`

### HorizontalAlignment

`Center`, `Left`, `Right`

### HumanoidDisplayDistanceType

`None`, `Subject`, `Viewer`

### HumanoidHealthDisplayType

`AlwaysOff`, `AlwaysOn`, `DisplayWhenDamaged`

### HumanoidStateType

`Climbing`, `Dead`, `FallingDown`, `Flying`, `Freefall`, `GettingUp`, `Jumping`, `Landed`, `None`, `Physics`, `PlatformStanding`, `Ragdoll`, `Running`, `RunningNoPhysics`, `Seated`, `StrafingNoPhysics`, `Swimming`

### InfoType

`Asset`, `Consumable`, `GamePass`, `Product`

### KeyCode

`A`, `B`, `BackSlash`, `Backquote`, `Backspace`, `C`, `Comma`, `D`, `Delete`, `Down`, `E`, `Eight`, `Equals`, `Escape`, `F`, `F1`, `F10`, `F11`, `F12`, `F2`, `F3`, `F4`, `F5`, `F6`, `F7`, `F8`, `F9`, `Five`, `Four`, `G`, `H`, `I`, `J`, `K`, `L`, `Left`, `LeftAlt`, `LeftBracket`, `LeftControl`, `LeftShift`, `LeftSuper`, `M`, `Minus`, `N`, `Nine`, `O`, `One`, `P`, `Period`, `Q`, `Quote`, `R`, `Return`, `Right`, `RightAlt`, `RightBracket`, `RightControl`, `RightShift`, `RightSuper`, `S`, `Semicolon`, `Seven`, `Six`, `Slash`, `Space`, `T`, `Tab`, `Three`, `Two`, `U`, `Unknown`, `Up`, `V`, `W`, `X`, `Y`, `Z`, `Zero`

### LineJoinMode

`Bevel`, `Miter`, `Round`

### Material

`Brick`, `Carpet`, `Concrete`, `DiamondPlate`, `ForceField`, `Glass`, `Grass`, `Ice`, `Metal`, `Neon`, `Paint`, `Plastic`, `Sand`, `Satin`, `Smooth`, `Water`, `Wood`

### MouseBehavior

`Default`, `LockCenter`, `LockCurrentPosition`

### NormalId

`Back`, `Bottom`, `Front`, `Left`, `Right`, `Top`

### PartType

`Ball`, `Block`, `CornerWedge`, `Cylinder`, `Wedge`

### ParticleEmitterShape

`Box`, `Cylinder`, `Disc`, `Sphere`

### ParticleEmitterShapeInOut

`InAndOut`, `Inward`, `Outward`

### ParticleEmitterShapeStyle

`Surface`, `Volume`

### ParticleFlipbookLayout

`Grid2x2`, `Grid4x4`, `Grid8x8`, `None`

### ParticleFlipbookMode

`Loop`, `OneShot`, `PingPong`, `Random`

### ParticleOrientation

`FacingCamera`, `FacingCameraWorldUp`, `VelocityParallel`, `VelocityPerpendicular`

### PlaybackState

`Begin`, `Cancelled`, `Completed`, `Delayed`, `Paused`, `Playing`

### PreferredTextSize

`Large`, `Larger`, `Largest`, `Medium`

### ProductPurchaseDecision

`NotProcessedYet`, `PurchaseGranted`

### ProximityPromptExclusivity

`AlwaysShow`, `OneGlobally`, `OnePerButton`

### ProximityPromptInputType

`Gamepad`, `Keyboard`, `Touch`

### ProximityPromptStyle

`Custom`, `Default`

### PurchaseResult

`Cancelled`, `Expired`, `InsufficientFunds`, `Owned`, `PriceChanged`, `Purchased`, `Unavailable`

### RaycastFilterType

`Exclude`, `Include`

### ResamplerMode

`Default`, `Pixelated`

### RotationType

`CameraRelative`, `MovementRelative`

### ScaleType

`Crop`, `Fit`, `Slice`, `Stretch`, `Tile`

### ScrollingDirection

`X`, `XY`, `Y`

### SortOrder

`Custom`, `LayoutOrder`, `Name`

### StartCorner

`BottomLeft`, `BottomRight`, `TopLeft`, `TopRight`

### SurfaceGuiSizingMode

`FixedSize`, `PixelsPerStud`

### SurfaceType

`Inlet`, `Smooth`, `Studs`

### TerrainMaterial

`Air`, `Asphalt`, `Basalt`, `Cobblestone`, `Concrete`, `CrackedLava`, `Glacier`, `Grass`, `Ground`, `Ice`, `LeafyGrass`, `Limestone`, `Mud`, `Pavement`, `Rock`, `Salt`, `Sand`, `Sandstone`, `Slate`, `Snow`, `Water`, `WoodPlanks`

### TextFilterContext

`PrivateChat`, `PublicChat`

### TextTruncate

`AtEnd`, `None`

### TextXAlignment

`Center`, `Left`, `Right`

### TextYAlignment

`Bottom`, `Center`, `Top`

### TextureMode

`Static`, `Stretch`, `Wrap`

### UserInputState

`Begin`, `Cancel`, `Change`, `End`, `None`

### UserInputType

`Accelerometer`, `Focus`, `Gamepad1`, `Gamepad2`, `Gamepad3`, `Gamepad4`, `Gamepad5`, `Gamepad6`, `Gamepad7`, `Gamepad8`, `Gyro`, `InputMethod`, `Keyboard`, `MouseButton1`, `MouseButton2`, `MouseButton3`, `MouseMovement`, `MouseWheel`, `None`, `TextInput`, `Touch`

### VerticalAlignment

`Bottom`, `Center`, `Top`

### ZIndexBehavior

`Global`, `Sibling`

## Methods

- `Enum:GetEnums(): { Enum }` - returns every enum. The methods of each enum are on the [`Enum`](../datatypes/enum.md) page.
