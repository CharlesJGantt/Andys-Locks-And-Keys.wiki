# Lockpicking and Brute Force

## Lockpicking

Aim a lockpick at someone else's locked entrance or container. You do not need to crouch.

- Success: `The lock clicked open` — an entrance opens once; a container grants three seconds to interact and open the vanilla inventory. The lock stays.
- Failure: `The lock holds` — still spends one attempt.
- Owner: you cannot pick your own lock. For solo testing, stand in or look at the lock and run `/scriptevent andylocks:engine guest`. Give it back with `/scriptevent andylocks:engine mine`.

### Attempts

| Pick | Attempts |
|---|---:|
| Wood | 2 |
| Copper | 4 |
| Gold | 5 |
| Iron | 6 |
| Diamond | 9 |
| Netherite | 12 |

### Pick chance

| Lock | Chance |
|---|---:|
| Wood | 18% |
| Copper | 12% |
| Gold | 10% |
| Iron | 7% |
| Diamond | 3% |
| Netherite | 1.5% |

Mending on the lock: chance / 3.

Reinforced and Advanced locks reject wood, copper, and gold picks. Those picks snap immediately.

## Brute force

Vanilla mining never breaks a locked block. Smash is a separate countdown.

Crouch in **Survival** with a **Netherite Pickaxe** and keep swinging at a **Simple** lock for a random **30–50 seconds**. Stop swinging, stand up, look away, or switch items and the attempt resets from zero.

No other pickaxe, tool, or empty hand advances brute force. Creative cannot smash.

The pickaxe wears like mining obsidian (about 3–5 uses; Unbreaking on the pickaxe applies). Hitting the padlock or the protected block counts.

The smashed lock stays attached. The block still cannot be broken until you remove the lock in settings. Repair from settings (iron nuggets + iron ingot). Crouch-use the lock to open that menu.

Reinforced, Advanced, and Unbreaking III locks cannot be smashed this way.

![Brute-forcing a locked chest](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExd2FhNGY2Ymt4ODFtMWpoMW10dGc2Ymg4OHEyaGhxeW13YWR3dXZ1byZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/lUBKztwuU1bTm04zUC/giphy.gif)

![Smashed lock still attached](https://raw.githubusercontent.com/CharlesJGantt/Andys-Locks-And-Keys/main/images/smash-lock-complete.png)
