---
title: Asset Privacy
description: Control who can use your models, images, and sounds, and archive or delete them.
---
Models, images, and sounds you upload are private to you by default. You can use them in any game you can edit, and other creators can't use them until you share them.

## Sharing an asset

Open the asset on [Vortex Create](https://create.playvortex.io) and use **Shared with** to add:

- A user, by their user id. You can only add friends;
- A group, by its group id. You need permission to edit games in that group. Anyone who can edit the group's games can then use the asset.

Removing a user or group stops them from adding the asset to new games.

## Letting anyone use an asset

Turn on **Anyone can use this in their games** to let every creator use the asset. This can't be turned off later.

Assets uploaded before December 2026 already have this turned on.

## Games keep access

When a game is published with an asset in it, that game keeps access to the asset. It keeps working even if you later remove the person or group who added it.

A script can set an asset id at runtime, for example `sound.SoundId = 1234`. The asset only loads if the game has access to it.

## Group assets

To upload an asset for a group, pick the group in the owner menu on the Models, Images, or Sounds page before uploading. The asset then belongs to the group, not to you:

- Anyone who can edit the group's games can use it in those games and in Studio. It can't be used in your own games unless it's shared with you;
- Group roles control who can manage it. **Upload models, images, and sounds** lets a member upload for the group, and **Manage models, images, and sounds** lets them rename, share, archive, and delete the group's assets;
- Uploading a sound is paid from the group's Volts if you can spend them. Turn on **Use my own Volts** to pay yourself;
- Each group has its own limits, separate from yours.

Group asset changes show in the group's audit log. A group can't be deleted while it still owns assets, so delete them first.

## Review

Every upload is reviewed. Until it's approved, you can use it in Studio, but it doesn't load in games. You get a message when it's approved or rejected. Rejected assets never load. Staff can also remove an asset that breaks the rules, which stops it from loading anywhere.

## Archiving and deleting

- **Archive** hides the asset and stops it from loading in every game, including yours. You can restore it at any time;
- **Delete** removes the asset for good. It stops loading in every game, and deleting a model also deletes its texture. Volts paid to upload a sound are not refunded.

Archived and deleted assets don't count toward your limits. Each account and each group can have up to 200 models, 500 images, and 300 sounds, sharing 512 MB of storage.
