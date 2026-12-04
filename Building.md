# Building

Say what you want, for example "build a stone cottage by the river" or "make a watchtower here, 10 high". One helper will:

1. Design it, or pick a ready-made design.
2. Choose a spot and count the materials.
3. Ask you.
4. Build it block by block, from the bottom up.

## Ready-made designs

`cottage`, `tower`, `wall`, `bridge` and `castle`, in the styles `stone`, `wood`, `brick`, `sandstone` or `dark`, with different sizes and roofs.

The AI can also draw its own design from simple shapes (boxes, floors, walls, roofs, cylinders, doors, windows), up to 48 wide and deep and 64 high.

## Materials

- Materials come from the helper's inventory and a chest. Name one, or the nearest chest or barrel within 8 blocks is used.
- If something runs out, the helper stops and says exactly what it needs ("I need 12 more stone"). It can gather or craft it, then carries on when you say "start the build".

## Safety

- Nothing is forced. Occupied or protected spots are skipped and reported. Blocks are never broken to make room.
- Builds bigger than 64 blocks, or on a site with occupied spots, ask you first.
- A build survives a restart. It waits until you say "start the build".

## Useful orders

- "show me the saved designs"
- "how is the build going?"
- "pause the build" / "start the build" / "cancel the build"

Designs are saved in your world, in `<world>/villaging/blueprints/`.

## Bigger builds

A [[Teams|team]] can build one structure together, each member doing a slice.

## Coming later

Saving and sharing your own builds, importing structure files, previews and nicer designs.
