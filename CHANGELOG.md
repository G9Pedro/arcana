# Changelog

## 0.0.2

A safety update for people who are sensitive to flashing light.

**On a server that still has 0.0.1, flashes can be full, even if you chose reduced flashes at home.** The server's version is the one that runs there, so your own update doesn't help. If flashing light is a risk for you, don't play on a server before it has 0.0.2.

**Update the server and all players to 0.0.2, the server first.** The fix only protects players when the server has it too.

Use the same Marrow version as the server, best 0.3.9 for everyone. With different versions you usually can't join. 0.0.1 will be withdrawn from the registry once 0.0.2 is there for Windows, Linux and macOS. After that, a server that still sends 0.0.1 can turn players away.

**0.0.1 doesn't update itself.** As soon as 0.0.2 is in the registry, run `marrow play arcana --prism` again. If you added Arcana with `marrow add`, run `marrow update arcana --apply` in that folder instead.

- Fixed: on a server, your own answer about flashing light might not count. Even with reduced flashes turned on at home, you could get full flashes there after pressing `R` in the notice. If the server's own `config/arcana.bcfg` said the notice had been seen, it didn't come up at all.
- If Arcana can't find your own answer on a server, flashes now stay reduced there until you press `J` in the notice for full flashes. That answer may count for that server only, or also at home and on other servers.
- If you chose reduced flashes, they stay reduced on servers with Arcana 0.0.2 until you press `J` there. If you chose full flashes, Arcana may ask you again on a server.
- When a server sends you its mods, Arcana can't see your answer from home. The last answer you gave on that server counts there.
- Fixed: when you went straight from one server to another, Arcana could go on with your answer from the first one without looking at the settings that count on the second. It now looks them up again in every new world.
- Spells, runes and pictures are the same as in 0.0.1.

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
