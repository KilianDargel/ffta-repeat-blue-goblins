# Repeat Blue Goblins

A mod for FFTA DE-ReBuild: a repeatable hunt for a single blue goblin, on the map **Adventurer's Rest** ported from
Final Fantasy Tactics A2.

In the original game goblins stop appearing at some point. A Blue Mage who hasn't learned Goblin Punch by then never
will, and a Hunter can't capture one anymore. This mission fixes that.

**This is an alpha.** It was tried on Windows, not through the whole story.

**It needs [FFTA DE-ReBuild](https://github.com/DragonautMk/FFTA-DE-ReBuild/releases) 1.4.0 or later**.

## What it adds

- **Mission "Rare Blue Goblin"** in the pubs, from the start: "A rare blue goblin specimen has been spotted!"
- One goblin with **Goblin Punch** and **Counter**, at your clan's average level.
- **Repeatable** right away. It costs **600 gil** and gives **no rewards**.
- **Adventurer's Rest** from FFTA2 as the battle map, with its heights, blocked cells and front layer taken from
  the FFTA2 map itself.
- Texts in English and German; the other languages show English for now.

## Disclaimer

The mod API has no room for new missions or maps yet, so the mod uses slots that the original game leaves unused:

| Kind | Slot | Original | Now |
|---|---|---|---|
| Event | 0173 | Start of the pub missions | Adds the start of "Rare Blue Goblin" and of "Sky Pirate Vaan"; other missions take the original path |
| Event | 0174 | The loser's last words in pub missions | The goblin says nothing; other missions take the original path |
| Map | 0146 | Unused copy of the common field | Adventurer's Rest |
| Mission | 0027 | Unused ("dummy") | "Rare Blue Goblin", description in `archive_15` 0026 |
| Scene | 0171 | Unused | Scene of the mission |
| Battle | 0330 | Unused (map 0068) | One goblin on map 0146, to defeat all enemies; its 8 other units become character 0056 and are taken away at the start |

**Another mod that changes event 0173** does not work together with this one.
[FFTA2: Sky Pirate Vaan](https://github.com/KilianDargel/ffta-sky-pirate-vaan) 0.5 and later is the exception: both
mods carry the same event 0173 with the start of both missions, so they work together in any order.

## Install

Copy this folder into your mods folder and restart. Or open **System > Mods** in the game and add the link of this
repository.

## License

[MIT](LICENSE). It covers the files of this mod, not Final Fantasy Tactics Advance or Final Fantasy Tactics A2, whose
characters, pictures and maps belong to Square Enix.
The map is read from an FFTA2 ROM with the [FFTA2 tools](https://github.com/DragonautMk/FFTA-DE-ReBuild/releases/tag/v1.5.0) of FFTA DE-ReBuild, which build on
[itsporkchopper's FFTA2 decompilation](https://github.com/itsporkchopper/ffta2-decomp-public) (CC0).
Version 0.1 used a rip by [The Spriters Resource](https://www.spriters-resource.com/ds_dsi/ffta2/), credits to them.
