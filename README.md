# Redstone Bench 3D

![Status](https://img.shields.io/badge/status-BETA-orange)
![Version](https://img.shields.io/badge/version-0.9.0--beta-7FD4FF)
![Made by](https://img.shields.io/badge/made%20by-TeamNERDs-1B212B)

A 3D redstone circuit simulator for Minecraft Bedrock builders. Build on a 24 x 14 x 24 grid, flip levers, press buttons, watch signals move tick by tick, and script whole builds with `setblock` and `fill` commands. It runs in the browser, works with touch, and needs no install.

**Play it:** https://arjunku826-afk.github.io/redstone-bench-3d/

> **Beta notice.** This is an early version. The redstone model is a simplified approximation of Minecraft, not an exact copy. Expect bugs, and please report them (see [Feedback](#feedback)).

---

## Features

- **Touch first.** Drag to orbit, pinch to zoom, tap to place. You can orbit all the way underneath and build from below.
- **150+ blocks** with Minecraft style pixel textures:
  - Redstone parts: dust, torch, lever, repeater, comparator, piston, sticky piston, observer, redstone lamp, redstone block, target, daylight sensor, note block, chest, hopper, dropper, dispenser, string and tripwire hook.
  - 13 buttons, 15 pressure plates (wood, stone, blackstone, light weighted, heavy weighted), 12 doors and 12 trapdoors.
  - Planks, concrete, wool, slabs, glass, slime, honey, metal blocks and more.
- **Five tools:** Build, Break, Use, Turn and Info. Info shows the live state of any block and can pick it for building.
- **Pull-up block bar** with icons and five rows, plus a Menu with block search.
- **Command script** with a half screen mode so you can watch the build while you type.
- **Undo and redo**, save and load in the browser, and Share to copy your build as text.
- **Menu options:** tick speed, pause and step, day and night cycle, layer slicer (hide everything above a height), signal numbers over dust, top / front / back / bottom camera views, shadows, grid, vibration, sound and auto-save.

## Redstone behavior

| Behavior | How it works here |
| --- | --- |
| Dust | Strength 15 drops by 1 per block. Climbs over glass, slabs and other see-through blocks. Powers the block it points at. |
| Torch | Inverts. Burns out after 8 flips in 3 seconds (can be turned off). |
| Repeater | 1 to 4 tick delay. A powered repeater into its side locks it (can be turned off). |
| Comparator | Compare and subtract modes. Reads chests, hoppers and droppers. |
| Piston | Pushes up to 12 blocks. Sticky pistons pull one block back. |
| Buttons | Wood stays pressed 1.5 s, stone 1 s. |
| Pressure plates | Wood and stone give 15. Light weighted gives 1 per entity. Heavy weighted gives 1 per 10 entities. |
| Doors and trapdoors | Open with power. Wood also opens by hand. Iron needs redstone. |
| Tripwire | Two hooks facing each other, up to 40 blocks apart, with string between. |
| Lamp | Stays on 2 ticks after power drops (can be turned off). |
| Hopper | 1 item every 4 ticks. Power locks it. |

Entities are simulated by tapping: in **Use** mode, tap a pressure plate or tripwire to put something on it.

## Command script

Tap **Menu > Script** (or the Script button in the menu). One command per line. Lines starting with `#` are comments.

```
# place one block
setblock 2 1 2 lever[powered=true]

# fill a region: replace (default), hollow, outline or keep
fill 2 0 2 9 0 2 stone
fill 3 1 2 8 1 2 redstone_wire

# set what ~ means, then use relative coordinates
origin 4 0 4
setblock ~1 ~0 ~0 oak_door[facing=east,open=true]

# run redstone ticks, or wipe the build
tick 20
clear
```

- Block names are Minecraft names, for example `redstone_wire`, `sticky_piston`, `oak_pressure_plate`, `light_blue_concrete`, `oak_slab`.
- Supported states: `facing`, `delay`, `mode=subtract`, `powered`, `open`, `note`, `lit`, `half`.
- Coordinates are absolute inside the build area. The floor is `y = 0`.
- **Run** adds to your build. **Clear and run** wipes it first.
- `facing` for repeaters and comparators is a best guess. If one points the wrong way, use the Turn tool.

## Controls

| Action | Touch | Mouse |
| --- | --- | --- |
| Orbit | Drag | Drag |
| Zoom | Pinch | Scroll wheel |
| Place or use | Tap | Click |

## Known limitations (Beta)

- The simulation is a simplified model, not Minecraft's real redstone engine. Timing, quasi-connectivity, block updates and some edge cases will differ.
- No stairs, fences, rails, TNT or slime and honey chain pushing yet.
- Hoppers, droppers and chests move generic items only.
- The build area is fixed at 24 x 14 x 24.
- Saving uses browser storage, so clearing site data deletes it. Use **Share** to keep a copy of important builds.
- Note block sounds are simple synthesized tones, not Minecraft sounds.
- Mobile browsers vary. Tested mostly on Chrome for Android.

## Run it yourself

It is a single static file.

```
git clone https://github.com/arjunku826-afk/redstone-bench-3d.git
cd redstone-bench-3d
# open index.html in a browser
```

Three.js (r128) and the Chakra Petch font load from public CDNs, so you need an internet connection.

## Deploy with GitHub Pages

1. Create a new repository named `redstone-bench-3d`.
2. Upload `index.html`, `README.md` and `.nojekyll` to the root of the `main` branch.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then save.
5. Wait a minute or two. Your site will be at `https://YOUR-USERNAME.github.io/redstone-bench-3d/`.

## Feedback

Found a bug or want a block added? Open an issue on this repository and include a screenshot and the steps to reproduce it.

## Roadmap

- Stairs and more block shapes
- Real item types for hoppers and droppers
- Copy, paste and mirror tools
- Bigger build area
- More accurate Bedrock timing

## Credits

Made by **TeamNERDs**.

Redstone Bench 3D is a fan made tool and is not affiliated with Mojang or Microsoft. Minecraft is a trademark of Mojang Synergies AB.
