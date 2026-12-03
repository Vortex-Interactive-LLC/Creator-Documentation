---
title: Sound
description: Plays an uploaded audio asset, globally or from a position in the world.
---

## Summary

A `Sound` plays an uploaded audio asset. Inside a [`Part`](./part.md) in the `Workspace`, it plays from the part's position and gets quieter with distance. Elsewhere in the `Workspace`, in a `PlayerGui`, or in `SoundService`, it plays at the same volume everywhere. Anywhere else, it is silent.

```luau
local sound = Instance.new("Sound")
sound.SoundId = 1234
sound.Volume = 0.8
sound.Parent = workspace.Speaker

sound.Loaded:Wait()
print("length:", sound.TimeLength)
sound:Play()
```

## Properties

- `SoundId` - `number`, the id of the sound asset. A string such as `"vortex://1234"` is also accepted. `0` plays nothing. Defaults to `0`;
- `Volume` - `number` from `0` to `10`, the loudness. Defaults to `0.5`;
- `PlaybackSpeed` - `number` from `0.01` to `20`, the playback speed, which also changes the pitch. Defaults to `1`;
- `Looped` - `boolean`, whether the sound starts again when it reaches the end. Defaults to `false`;
- `Playing` - `boolean`, whether the sound is playing. Setting it to `true` resumes the sound, and `false` pauses it. Defaults to `false`;
- `IsPlaying` - `boolean`, read-only, the same as `Playing`;
- `TimePosition` - `number`, the playback position in seconds. Setting it jumps to that position;
- `TimeLength` - `number`, read-only, the length of the sound in seconds. `0` until the sound is loaded;
- `IsLoaded` - `boolean`, read-only, whether the length of the sound is known;
- `RollOffMinDistance` - `number` from `0` to `1000000`, the distance in studs within which a positional sound plays at full volume. Defaults to `10`;
- `RollOffMaxDistance` - `number` from `0` to `1000000`, the distance in studs beyond which a positional sound is silent. Defaults to `10000`;
- `Name`, `ClassName`, `Parent`.

## Methods

- `Play()` - starts the sound from the beginning, even if it is already playing;
- `Pause()` - pauses the sound;
- `Resume()` - continues a paused sound;
- `Stop()` - stops the sound and returns to the beginning.

## Signals

- `Loaded()` - fires when the length of the sound becomes known;
- `Played()` - fires when the sound starts from the beginning;
- `Paused()` - fires when the sound is paused;
- `Resumed()` - fires when a paused sound continues;
- `Stopped()` - fires when the sound is stopped;
- `Ended()` - fires when a sound that is not looped reaches its end. `Playing` becomes `false`.

## Notes

- Sounds are uploaded on the Sounds page of the creator dashboard. MP3, WAV, OGG, FLAC, and M4A files up to 20 MB and 5 minutes are accepted, and each upload costs Volts based on its length. Sounds are reviewed when you publish a game that uses them;
- A sound can be used before it is reviewed, but a game can be published only when every sound in it is approved. See also [`ContentProvider`](./content-provider.md).
