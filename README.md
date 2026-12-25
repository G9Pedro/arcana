# Arcana

Draw a rune in the air with your eyes, and it becomes a spell. A mod for [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 26.4.1.

This is version 0.0.1, an early one. It is not an official Marrow mod.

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

With the option on, light rises slowly, seals don't pulse, and the camera doesn't shake. Several spells at once, other mods and shader looks can still flash.

## Multiplayer

Arcana belongs on the server and on each player's game. The server decides what a spell does, and others see your seal while you draw it. On a server without Arcana your spells are only light: they hurt nobody and break nothing, and a short line tells you so.

## State

- An early version. It works in singleplayer and on dedicated servers. It has not been tested yet with several players on Marrow 0.3.7.
- Tested in the game only on Windows.
- It needs Marrow 0.3.7 or newer. A pack that is still on an older Marrow has to be switched to 0.3.7 first.
- On a server, Blink can leave a `moved too quickly` line in the log. You still arrive where you aimed.

## Build and test

You need a Marrow 0.3.7 checkout next to this one, and its `marrow` command on your path.

```sh
marrow test . --sdk ../marrow
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.4.1 -o arcana.clot
```

## License

[MIT](LICENSE). The pictures are captures of the game.
