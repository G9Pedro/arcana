# Arcana

Draw a rune in the air with your eyes, and it becomes a spell. A mod for [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 26.4.1.

This is version 0.0.2, an early one. It is not an official Marrow mod.

> **Warning: bright, flashing light.** The spells make bright and fast light effects. If you or someone who watches is sensitive to flashing light, turn on `reduce_flashes` before you play, or don't use this mod. The option lowers the risk, but it can't rule it out.

![Dawnfall's seal, fully charged, at sunset](media/arcana-dawnfall.webp)

## Play

Hold `R` or left `Alt`, draw a shape with your view, and let go. Hold longer to charge it, up to four stages. Sneak for the other form.

| Draw | Spell | Sneaking |
|---|---|---|
| a line | Lumen Lance, a beam of light | Prism |
| a spiral | Quietfall, a hole that takes the light | Undertow |
| a circle | Inkward, a lantern of glass around you | Mend |
| a triangle | Cindercrest, fire that runs over the ground | Hearth |
| a wedge | Skystep, a leap | Blink |
| a Z | Stormcall, lightning | Static |
| a star | Dawnfall, a sun that falls | Noon |

Point at a hostile creature and Stormcall, Quietfall and Dawnfall go to it. Point at the ground and they go there.

In creative all runes are open. In survival you learn them:

- **Start:** hold an amethyst shard and open the ring once.
- **Learn a rune:** draw it with its item in your hand: an amethyst shard (line), a feather (wedge), a gold ingot (circle), a copper ingot (Z), blaze powder (triangle), an ender pearl (spiral), a nether star (star).
- **Get better:** each rune grows as you use it and has four ranks. The next rank wants a gift: a diamond, netherite scrap, then a nether star.
- **Ink:** every spell costs ink. It comes back in the light, quickly in the sun and slowly in the dark.

Undertow pulls dropped items and experience close to you and puts the items down a few blocks away, for you to walk over and collect. It doesn't move creatures.

## What spells break

**A strong spell can ruin a base, and nothing brings it back.** Try them in a world you can lose, or turn it off: set `break_blocks=false` in `config/arcana.bcfg` and start the game again. Spells then hurt, push and look the same, but take no block. In multiplayer the server's file counts, not yours.

- **They dig real holes:** Dawnfall at every charge, Quietfall and Lumen Lance from the second, Skystep's landing from the third, and Stormcall at the fourth.
- **What is gone:** walls, floors, glass, doors, beds, crafting tables, torches, fences and crops. A Lumen Lance at the second or third charge drops what it digs. All other holes drop only ores, and the rest is lost.
- **What stays:** every block that keeps something inside, like chests, barrels, furnaces, shulker boxes, hoppers and signs, with its contents. Blocks of other mods too, if they store their data the way chests do. Bedrock and other unbreakable blocks stay as well. A chest can be left hanging in the air.
- **All other spells break no blocks.** Fire from Cindercrest and Hearth burns creatures, not the land.
- **`mob_griefing` changes nothing:** the holes come from a player, not from a creature. To protect one place only, use spawn protection or Adventure mode. In Adventure mode spells still hurt, but break nothing.

## Fewer flashes

Before your first rune, Arcana shows a short notice about bright light. Press `K` there to turn on reduced flashes. While it is on the screen, Arcana draws no magic at all, not even that of other players. If the HUD is hidden, the notice can't be shown, so magic is drawn with reduced flashes until it can. The same goes if you don't answer for 30 seconds.

To change it later, set `reduce_flashes=true` or `reduce_flashes=false` in `config/arcana.bcfg` and start the game again. Arcana creates the file when you first enter a world. `1`, `yes` and `on` work too, and the log says whether the option is on.

**On a server,** all of this needs Arcana 0.0.2 there too. The settings can be other ones than at home, and the server can send its own. Those never answer for you. If you chose reduced flashes, they stay reduced on servers with Arcana 0.0.2 until you press `J` there. If you chose full flashes, Arcana may ask you again on a server. If Arcana can't find your own answer there, it shows the notice again and keeps flashes reduced until you press `J`. That answer may count for that server only, or also at home and on other servers.

If a server sends you its mods, Arcana can't see your answer from home. The last answer you gave on that server counts there.

With the option on, light rises slowly, seals don't pulse, and the camera doesn't shake. Several spells at once, other mods and shader looks can still flash.

## Multiplayer

**On a server that still has 0.0.1, flashes can be full, even if you chose reduced flashes at home.** The server's version is the one that runs there, so your own update doesn't help. If flashing light is a risk for you, don't play on a server before it has 0.0.2.

Best with the same Marrow version for everyone. If they differ, the server must not be newer than its players: a newer server refuses older games.

**Update the server and all players to Arcana 0.0.2, the server first.** The fix only protects players when the server has it too.

**For server owners:** Ask your players to update Marrow first: a newer server refuses older games. Then stop the server and open a terminal in its folder.

**Marrow 0.3.11 or newer on the server:** run `marrow update arcana --apply`. It puts the new file into `mods` and prints a `-Dmarrow.clot=` line. Start the server with that line. If you also load mods that Marrow didn't install, add their files to it.

**Marrow 0.3.7 to 0.3.10 on the server:**

- **Arcana is your only mod:** run `marrow play arcana --instance .`, and name `mods/arcana.clot` in `-Dmarrow.clot`.
- **You have other mods:** run `marrow update arcana --apply`, then `marrow play arcana --instance arcana-0.0.2`. In `-Dmarrow.clot`, replace the path of the old Arcana file with `arcana-0.0.2/mods/arcana.clot`. Leave the paths of the other mods as they are.
- `marrow update` alone is not enough here: the server goes on loading the old file.

**Check before you start the server:** run `marrow inspect` on the Arcana file named in `-Dmarrow.clot`, for example `marrow inspect mods/arcana.clot`. 0.0.2 shows `required_pack_hash: 0xaa8ce70acb9e43ca`, 0.0.1 shows `0x30355d34d71eafe3`.

**All mods fused into one file?** These steps don't cover that. Fuse the file again with Arcana 0.0.2.

Arcana belongs on the server and on each player's game. The server decides what a spell does, and others see your seal while you draw it. On a server without Arcana your spells are only light: they hurt nobody and break nothing, and a short line tells you so.

**Still on Marrow 0.3.7?** If Arcana is the server's only mod, only players with the same version of Arcana can join. If the server also has a mod with blocks or items, others can join too and play the server's version. If that is 0.0.1, flashes can be full, even for someone who chose reduced flashes at home. Arcana can also be missing in singleplayer after you leave a server that sends its mods, or after joining fails, if it's your only mod. Restart the game and it is back, with your settings.

## State

- An early version. It works in singleplayer and on dedicated servers. It has not been tested yet with several players at once.
- Tested in the game only on Windows.
- It needs Marrow 0.3.7 or newer. A pack that is still on an older Marrow has to be switched to a newer one first.
- If you let go of a spell in the same moment you change dimension, it can go off in the dimension you arrive in. Dawnfall then digs its crater there. Until this is fixed, wait until your spell has gone off before you step into a portal, and don't go through one with a finished seal.
- On a server, Blink can leave a `moved too quickly` line in the log. You still arrive where you aimed.

## Build and test

You need a checkout of Marrow, 0.3.7 or newer, next to this one, and its `marrow` command on your path.

```sh
marrow test . --sdk ../marrow
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.4.1 -o arcana.clot
```

## License

[MIT](LICENSE). The pictures are captures of the game.
