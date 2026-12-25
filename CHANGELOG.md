# Changelog

## 0.0.1

The first release, for Minecraft 26.4.1 and Marrow 0.3.7 or newer.

- Seven runes to draw in the air, each with a second form for a player who sneaks.
- Four stages of charge. Each has its own ring around the rune.
- Spells cast light on the world around them.
- Strong spells dig real holes, and most blocks in them are lost, beds and doors too. Chests and other blocks with contents stay. `break_blocks=false` in `config/arcana.bcfg` turns all digging off; on a server its own file counts.
- In survival, runes are learned with an item in the hand, grow with use and rise through four ranks. Ink comes back in light.
- Works in singleplayer and on servers that have Arcana. Other players see your seals and spells.
- A notice about bright, flashing light before the first rune, with a key that turns on reduced flashes. The option is `reduce_flashes` in `config/arcana.bcfg`. It lowers the risk for sensitive people, but can't rule it out.
- Stormcall's lightning is Arcana's own and not Minecraft's. So it doesn't light up the whole sky, power lightning rods, clean copper, alert sculk sensors as a lightning strike, or count for the lightning advancement. It still hurts, pushes, sets creatures on fire and thunders. It never charged creepers or set blocks on fire.
- Cindercrest and Hearth set creatures on fire, but no blocks. The cracks they leave glow and cool, and can't hurt anyone who walks over them later.
