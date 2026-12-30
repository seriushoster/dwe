# My Minecraft Mod: Incursion (Forge 1.20.1)

## To play
- Minecraft Java 1.20.1
- Forge 47.4.0 for 1.20.1 (47.2.0 or newer)
- Java 17
- No other mods needed

Put the built jar in your `mods` folder. For multiplayer it goes on the server and every client.
Start with a NEW test world.

## To build the jar
**No setup (GitHub):** push this folder to a repository (include the hidden `.github` folder),
open the Actions tab, wait for "Build mod", then download `mod-jar`.

**On your PC:** install JDK 17 and Gradle 8.8, run `gradle build` in this folder.
The jar is in `build/libs/`. `gradle runClient` starts a test game. The first run downloads a lot.

## How to win
1. The countdown is at the top of the screen. The other Earth grows in the sky.
2. Get an elytra (craftable here: 4 phantom membranes, 1 stick, 2 leather; or find one in an End city).
3. Glide with fireworks above Y=320 to cross to Mirror Earth, and the same way back.
4. In BOTH worlds, place a Plasmic Cannon at exactly 0 0 0.
5. In BOTH worlds, place a Transmitting Tower block with 3 iron bars stacked on top.
6. Right-click the tower on the far side so it says RECEIVE. Leave the other on TRANSMIT.
7. Far side: run redstone from the receiving tower to that cannon.
8. Near side: run one lever to BOTH the near cannon and the transmitting tower.
9. Pull the lever. Both cannons must power up within 2 seconds of each other, then stay on for 5.

After Day 30 ends, a 12 second collision plays and survival players die. They stay spectators,
even in non-hardcore worlds.

## Recipes (crafting table, left to right, top to bottom; _ = empty)
- Plasmic Cannon: `A E A / R C R / A E A` (A amethyst shard, E eye of ender, R redstone block, C netherite ingot)
- Transmitting Tower: `_ C _ / R E R / _ C _` (C copper block, R redstone dust, E ender pearl)
- Elytra: `P S P / P _ P / L _ L` (P phantom membrane, S stick, L leather)

## Test commands (cheats on)
- `/incursion setday 30` jump to the last day (also revives spectators)
- `/incursion status` shows cannons, link and state
- `/incursion reset` restart at day 1
- `/time add 24000` advance one day

## Test checklist
Earth visible and growing; rift both ways; cannon at 0 0 0 animates; tower receiver lights up;
victory fires beams; `setday 30` then `/time add 24000` plays the collision.

## Limits
- Another mod's shaders may hide or distort the sky planet.
- The other Earth is a drawn sphere, not a live view of that world.
