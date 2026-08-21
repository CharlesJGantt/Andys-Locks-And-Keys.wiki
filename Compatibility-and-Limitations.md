# Compatibility and Limitations

## Compatibility

- Minecraft Bedrock **26.30+**
- Stable Script APIs only
- Standard graphics and Vibrant Visuals (`pbr` on the Resource Pack)
- Overworld, Nether, and End
- Single-player, multiplayer, Realms, and supported Bedrock servers
- No experiments, no extra dependencies

## Known limitations

- Security Mode cannot cancel redstone in the engine. A door may flash open for a tick. A lever left on can flicker.
- Key uses are not vanilla durability bars. Mending is handled by the add-on when you gain XP.
- Hasps from older test builds can sit on the wrong 3/16. Break the door, place it again, and lock it fresh.
- The hasp snaps with the click rather than interpolating along the vanilla door swing.
- `/clone` and structure blocks can desync lock records. Cleanup removes orphans.
- Pistons and explosions are cleaned up after the fact, not fully prevented.
- Owner identity is a world-local player id, not Xbox/XUID.
- Hoppers can still insert or extract items from locked chests and barrels. The stable Script API has no cancellable hopper-transfer event.
- Chest boats, chest minecarts, and shulker boxes cannot be locked.
