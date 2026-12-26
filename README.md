# Diablo II: Lord of Destruction (`1.14d`) — Standalone Engine Hex Overhauls
**Pure `Game.exe` (3,618,792 bytes) Code Edits — Zero `.txt` Edits / Zero External DLLs / 100% Compatible**

A curated collection of standalone, verified machine-code modifications for **Diablo II: LoD 1.14d**. All three modules below are isolated in separate `.rdata` zero-padding regions and can be applied individually or combined together in the same `Game.exe` without a single byte of overlap.

---

## Featured Standalone Overhauls

1. **[Full Mercenaries - Dual-Wield Weapon Overhaul](./Full-Mercenaries-Dual-Wield-Overhaul.md)** *(426 bytes / 385 bytes Unified)*
   - **Act 1 Rogue (`0x10F`):** Bow (Main Hand) + Dagger (Off-Hand).
   - **Act 2 Desert Mercenary (`0x152`):** 2H Spear/Polearm (Main Hand) + 1H Javelin (Off-Hand), or Dual 1H Javelins.
   - **Act 3 Iron Wolf (`0x167`):** Both 1H and 2H Swords alongside a Shield.
   - **Act 5 Barbarian (`0x230 / 0x231`):** Full Dual-Wield (`1H + 1H`, `2H + 1H`, `1H + 2H`, or `2H + 2H` Swords) with Save & Exit anti-deletion protection.

   - **Alternative Relocated & Unified Setup:** Merged into a single continuous cave at `002CB5C0` - `002CB71F` (**385 bytes** total) for 100% compatibility with *All-in-One Hireling Overhaul* setups.

2. **[Full Merc Gear + Dual Rings + Amazon Weapons (Relocated Setup)](./Full-Merc-Gear-Dual-Rings-Relocated.md)** *(291 bytes)*
   - Unlocks **Gloves, Belt, Boots, Amulet, Dual Rings (Left + Right)**, and **Amazon Class Weapons** across all hirelings.
   - Relocated to `002CBDB0 - 002CBE88` for 100% compatibility with the Full Mercenaries Dual-Wield Overhaul.

3. **[Zy-El Style `/players 1 - 32` (HP Only — Vanilla XP, Drops & Bosses)](./Zy-El-Style-Players-1-32-Balanced.md)** *(55 bytes)*
   - Raises the `/players` command cap from `8` to `32` while locking **XP** and **NoDrop** to `/players 1`.
   - Includes the `MonStats.txt` `boss` bit (`0x40`) isolation hook at `002CBED8` so Act Bosses and Ubers keep their vanilla HP pools.

---

## Restored Cut Content & Engine Fixes

1. **[Restored Thief Unique Monster Modifier (`umod ID 24`) & Crash Fixes](./Restored-Thief-UMod-And-Crash-Fixes.md)** *(57 bytes total)*
   - Unlocks Blizzard's hidden **Thief** (`umod ID 24`) modifier in `Game.exe` (`001A4B07`) and `MonUMod.txt` (70% chance on hit to knock potions out of the player's belt onto the ground).
   - Includes **Sequence Animation Guard** (`001A30D1` / `001A314C`) to prevent server-side inventory desyncs during skills like *Whirlwind, Zeal, Fury, and Strafe*.
   - Includes **Tight-Corner `D2Assert` Guard** (`001A31CE`) to prevent the fatal `pTargetRoom != NULL` crash when cornered with no walkable tiles.
   - Includes full C++ decompilation, OllyDbg assembly breakdown, and customization offsets.

2. **[Restored Rage Unique Monster Modifier (`umod ID 13 / 0x0D`) & Custom Display Name](./Restored-Rage-UMod-And-Custom-Label.md)** *(9 bytes core / 27 bytes embedded label)*
   - Unlocks Blizzard's hidden **Rage** (`umod ID 13`) modifier in `Game.exe` (`001A0675` / `0033C1FC`) and `MonUMod.txt` (75% chance on-damaged to cast **Amplify Damage** onto the attacker).
   - Includes optional **27-byte Code Cave** at `002CBFA0` (`002CBFA0` - `002CBFBA`) to embed the original UTF-16LE 
 
---

## Memory Map (Zero Overlaps)

| File Offset Range | Module |
| :--- | :--- |
| `002CBA00 - 002CBAB9` | Act 1 Rogue Dual-Wield & Protection |
| `002CBDB0 - 002CBE88` | Full Mercenary Equipment, Dual Rings & Amazon Weapons |
| `002CBED8 - 002CBFED` | `/players 1 - 32` Boss & Uber HP Exclusion |
| `002CBF00 - 002CBFCE` | Act 2, Act 3 & Act 5 Ultimate Dual-Wield & Protection |

> **Usage Note:** Always apply hex edits in **Overwrite mode (`Ctrl + B`)** using HxD on a clean backup of `1.14d Game.exe` (3,618,792 bytes).
