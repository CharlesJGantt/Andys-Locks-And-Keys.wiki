# Chests and Barrels

Version **0.11.2** extends the lock system to vanilla chests and barrels. Door, trapdoor, and fence-gate hasp orientation is unchanged.

![Locked chests, copper chests, trapped chests, and barrels](https://raw.githubusercontent.com/CharlesJGantt/Andys-Locks-And-Keys/main/images/chests-locked.jpg)

## Supported containers

- Normal chests, single and double
- Trapped chests, single and double
- Copper chests, including double, exposed, weathered, oxidized, and every waxed variant
- Ender chests
- Barrels

Not supported: chest boats, chest minecarts, shulker boxes.

## How they lock

Crouch-use a lock item on the container, same as a door. You become the owner. Unauthorized players cannot open the inventory or break the block in Survival or Creative.

Double chests share one lock. Interact with or attack either half and it is the same lock. The padlock sits on the front seam. If you lock a single chest and later place a matching chest beside it so vanilla forms a double, the new half joins the existing lock and the padlock moves to the seam.

Barrel padlocks sit on the **exact face you clicked** when installing: north, south, east, west, top, or bottom. That face is remembered across save and reload.

Container padlocks are 20% smaller than entrance padlocks and use a compact one-sided model so they sit on the latch or barrel face instead of clipping through the block.

## Opening, picking, and smash

Owners open the container normally. Bound keys, sharing, groups, Public access, Master Keys, and operator Master Keys use the same rules as doors.

A successful lockpick does not force the vanilla inventory open. It grants **three seconds** of access. Switch off the lockpick and use the container in that window. If the window expires, the container is locked again.

Brute force is the same as doors: Survival, crouched, vanilla Netherite Pickaxe only, keep swinging 30–50 seconds. Stop and the attempt resets. The smashed lock stays on the container until you repair or remove it.

![Smashing a locked chest](https://raw.githubusercontent.com/CharlesJGantt/Andys-Locks-And-Keys/main/images/smash-lock.png)

## Hoppers

Player clicks, breaking, and explosions are protected. Hoppers can still insert or extract items. The stable Bedrock Script API has no cancellable hopper-transfer event. Inventory polling is not used because it can race with legitimate changes and risk item duplication or loss.

Trapped Chests still output redstone when an authorized player opens them. Denied interactions never open them.
