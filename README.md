# Will Of The Master: Sickle Fix

**Check out [EzSpawn](https://ezspawn.com), AI-managed game server hosting.**

A patched `ThrallLife.pak` for **Conan Exiles Enhanced** that changes how thralls behave on a Sickle (fiber) order.

**Version 2.0.2**

- Thralls target only harvestable plants (and trees and ore). They skip decorative plants such as Bog Myrtle and Highland Fern.
- New orders in the Gathering wheel (emote wheel, Will Of The Master, Gathering), each with its own icon:
  - **Highland Berries**: picks highland berry bushes and gives Highland Berries.
  - **Desert Berries**: picks desert berry bushes and gives Desert Berries.
  - **Aloe**: cuts aloe vera plants and gives Aloe Leaves.
- Amounts scale with the Master's Sickle tier like the other tools (about 1x, 2x, 3x, 4.5x). Aloe gives 51, 102, 163 and 230 per cut, matching what a steel sickle gives a player by hand. Highland and Desert Berries are scaled the same way and give 85, 170, 272 and 391 per pick (estimates, not measured).
- Elderberry bushes are not covered by the new orders.
- Thralls still give up on any plant that yields nothing, as in version 1.0.
- Thralls need a Master's Sickle in their own inventory and must be set to follow you, as before.

Tested in single player: thralls harvest the right resource for each new order and carry on across several plants, with a short pause between berry bushes.

- File: `ThrallLife.pak` (1,890,401 bytes)
- SHA-256: `82c4d40a042db614cd14e7eca2d34f8e09710b92d20908c875b841d4a7710577`
- Download: the zip on the [Releases page](../../releases/latest). It holds the pak and install steps (`send-to-friend.txt`).

The server must run this exact file, so clients need to match it.

## Credit
This is a modified copy of the **ThrallLife / Will Of The Master** mod by Deadlayn (Steam Workshop ID 3788127149). All credit for the original mod goes to its author. This repo only carries a bug fix and is not affiliated with them. If the author objects, it will be taken down.

Steam Workshop updates will not touch the patched file. If the original mod updates, a new patched copy is needed.
