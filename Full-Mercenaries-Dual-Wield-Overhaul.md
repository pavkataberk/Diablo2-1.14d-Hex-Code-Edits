# [1.14d] Full Mercenaries - Dual-Wield Weapon Overhaul
**(426 Bytes Total / Zero `.txt` Edits)**

- **Game Version:** Diablo II: Lord of Destruction `1.14d` (`Game.exe` — 3,618,792 bytes)
- **Type:** Code Editing (Hex / OllyDbg)
- **Status:** Tested & Working *(Act 1 Bow + Dagger, Act 2 Hybrid 2H + 1H / 1H + 1H, Act 3 1H / 2H Swords + Shield, Act 5 Full Dual-Wield 1H / 2H, Anti-Deletion Protected)*
- **Gallery:** [Support with (Relocated - SETUP GREEN 1A) -> All-in-One Hireling Overhaul on Imgur](https://imgur.com)

> 💡 **Note:** Need the consolidated single-cave version (`002CB5C0` - `002CB71F` / 385 bytes) compatible with *All-in-One Hireling Overhaul*? **[Jump to the Relocated & Unified Setup](#alternative-relocated--unified-setup-offset-002cb5c0---002cb71f--385-bytes-total)**

---

## Overview & Key Features

- **Act 1 Rogue Dual-Wield (`0x10F`):** Allows Act 1 Rogue Mercenaries to equip a **Bow in the Main Hand** alongside a **Dagger in the Off-Hand** simultaneously (isolated at `002CBA00 - 002CBAB9` for 100% compatibility).
- **Act 5 Barbarian Full Dual-Wield (`0x230 / 0x231`):** Allows Act 5 Barbarian Mercenaries to equip any combination of one- and two-handed swords simultaneously: **1H + 1H**, **2H + 1H**, **1H + 2H**, or **Dual 2H (2H + 2H)**.
- **Act 2 Desert Mercenary Hybrid Dual-Wield (`0x152`):** Allows Act 2 Desert Mercenaries to equip a **2H Spear or Polearm in the Main Hand** alongside a **1H Javelin in the Off-Hand**, or **Dual 1H Javelins (1H + 1H)**.
- **Act 3 Iron Wolf 1H & 2H Swords + Shield (`0x167`):** Unlocks *1 or 2 handed* sword behavior for Act 3 Iron Wolves, allowing them to wield **both 1H Swords and 2H Swords alongside a Shield**.
- **Class-Specific Isolation & Anti-Deletion Protection:** Applies strictly to Act 1 (`0x10F`), Act 2 (`0x152`), Act 3 (`0x167`), and Act 5 (`0x230 / 0x231`) mercenaries. All player classes remain 100% vanilla. Prevents item deletion or automatic off-hand unequipping across all four mercenaries.
- **Compatibility & Safety Note:** Uses zero-padding at `002CBA00 - 002CBAB9` (Act 1) and `002CBF00 - 002CBFCE` (Act 2-3-5), leaving `002CBDB0 - 002CBE88` completely free for **Relocated SETUP GREEN 1A (Full Mercenary Equipment + Dual Rings)**. Always use **Overwrite mode (`Ctrl + B`)** in HxD on a clean backup of `1.14d Game.exe`.

---

## MAIN SETUP: Act 1 + Act 2 + Act 3 + Act 5 Unified Weapon Overhaul (426 Bytes Total)
*Combines Act 1 Bow + Dagger, Act 5 Full Dual-Wield (1H / 2H), Act 2 Hybrid Dual-Wield (2H + 1H / 1H + 1H) and Act 3 1H / 2H Swords + Shield without altering any original logic or overwriting adjacent functions.*

### 1. Act 1 Rogue Client UI ItemType Hook - Offset `0008B31B` (VA `0048B31B`) / 7 bytes
- **Orig:** `2D0F010000751B`
```text
E9600724009090
```

### 2. Act 3 Client UI Allow 2H Swords - Offset `0008B373` (VA `0048B373`) / 1 byte
- **Orig:** `74`
```text
EB
```

### 3. Act 1 Rogue Server ItemType Hook - Offset `0014D303` (VA `0054D303`) / 5 bytes
- **Orig:** `3D0F010000`
```text
E948E71700
```

### 4. Act 3 Server Allow 2H Swords - Offset `0014D356` (VA `0054D356`) / 1 byte
- **Orig:** `74`
```text
EB
```

### 5. Unified Server Equip Slot Redirect (Left-Hand Hook) - Offset `0014CF41` (VA `0054CF41`) / 9 bytes
- **Orig:** `817F04670100008BD8`
```text
8BD8E9B8EA17009090
```

### 6. Act 1 Rogue Equip, ItemType & Isolated Protection Cave - Offset `002CBA00` (VA `006CBA00`) / 186 bytes
- **Orig:** `00` zero-padding
```text
8B47043D670100007505E93D15E8FF3D0F0100000F85F50400006A20FF750CE88CE1F5FF85C07512FF750CE890CFF5FF85C0750B837DF4007405E91C15E8FFE92015E8FF0000000000000000000000003D0F010000740A3D67010000E9A718E8FF6A1B56E847E1F5FF85C0750A6A2056E83BE1F5FF85C0E90119E8FF000000002D0F010000751B6A1B53E821E1F5FF85C0750A6A2053E815E1F5FF85C0E999F8DBFFE97BF8DBFF00668178040F017505E98AE7F5FFE9DC040000
```

### 7. Act 2, Act 3 & Act 5 Equip & Protection Code Cave - Offset `002CBF00` (VA `006CBF00`) / 207 bytes
- **Orig:** `00` zero-padding
```text
8B47043D670100007505E93D10E8FF2D3002000083F8017734FF750CE89FCAF5FF85C090908B45F485C0741750E88ECAF5FF85C09090E92010E8FF9090909090909090E91C10E8FFE9C710E8FF8B47043D52010000753A8B45F485C0743350E85CCAF5FF85C07516FF750CE850CAF5FF85C0751DE9E20FE8FF9090909090FF750CE83ACAF5FF85C07507E9CC0FE8FF9090E9CE0FE8FF6681780452017505E99CE2F5FF6681780467017505E98FE2F5FF6681780430027505E982E2F5FF6681780431027505E975E2F5FFE979E2F5FF
```

### 8. Dual-Wield Slot Validation Bypass - Offset `0023DC8F` (VA `0063DC8F`) / 2 bytes
- **Orig:** `7765`
```text
EB26
```

### 9. Two-Handed + Off-Hand Protection (Hook) - Offset `0022A217` (VA `0062A217`) / 5 bytes
- **Orig:** `833800752C`
```text
E985000000
```

### 10. Player Return Trampoline - Offset `0022A269` (VA `0062A269`) / 5 bytes
- **Orig:** `CCCCCCCCCC`
```text
E9AEFFFFFF
```

### 11. Two-Handed + Off-Hand Protection (Trampoline to Act 1 -> Act 2-3-5 Caves) - Offset `0022A2A1` (VA `0062A2A1`) / 10 bytes
- **Orig:** `CCCCCCCCCCCCCCCCCCCC`
```text
83380074C3E9FD170A00
```
## ALTERNATIVE RELOCATED & UNIFIED SETUP (Offset `002CB5C0` - `002CB71F` / 385 Bytes Total)

> **100% Tested & Compatible:** Use this consolidated single-cave version **instead of Steps 1 - 11 above** if you want all four mercenaries (Act 1 + Act 2 + Act 3 + Act 5) merged into one continuous zero-padding block at **`002CB5C0` - `002CB71F`** (352 bytes). Preserves 100% of the exact same logic and Anti-Deletion protection while reducing total size to **385 bytes** and leaving **`002CBA00` - `002CBFFF`** completely untouched for *All-in-One Hireling Overhaul* setups:

---

### 1 (Alt). Act 1 Rogue Client UI ItemType Hook
* **Offset:** `0008B31B` (VA `0048B31B`) | **Size:** 7 bytes
* **Orig:** `2D0F010000751B`

```text
E9930324009090
```

### 2 (Alt). Act 3 Client UI Allow 2H Swords
* **Offset:** `0008B373` (VA `0048B373`) | **Size:** 1 byte
* **Orig:** `74`

```text
EB
```

### 3 (Alt). Act 1 Rogue Server ItemType Hook
* **Offset:** `0014D303` (VA `0054D303`) | **Size:** 5 bytes
* **Orig:** `3D0F010000`

```text
E97FE31700
```

### 4 (Alt). Act 3 Server Allow 2H Swords
* **Offset:** `0014D356` (VA `0054D356`) | **Size:** 1 byte
* **Orig:** `74`

```text
EB
```

### 5 (Alt). Unified Server Equip Slot Redirect (Left-Hand Hook)
* **Offset:** `0014CF41` (VA `0054CF41`) | **Size:** 9 bytes
* **Orig:** `817F04670100008BD8`

```text
8BD8E978E617009090
```

### 6 (Alt). Unified All-Mercenaries Equip, ItemType & Protection Code Cave
* **Offset:** `002CB5C0` (VA `006CB5C0`) | **Size:** 352 bytes
* **Orig:** `00` zero-padding from `002CB5C0` to `002CB71F`

```text
8B47043D670100007505E97D19E8FF3D0F010000752A6A20FF750CE8D0E5F5FF85C07512FF750CE8D4D3F5FF85C0750B837DF4007405E96019E8FFE96419E8FF2D3002000083F8017734FF750CE8AED3F5FF85C090908B45F485C0741750E89DD3F5FF85C09090E92F19E8FF9090909090909090E92B19E8FFE9D619E8FF8B47043D52010000753A8B45F485C0743350E86BD3F5FF85C07516FF750CE85FD3F5FF85C0751DE9F118E8FF9090909090FF750CE849D3F5FF85C07507E9DB18E8FF9090E9DD18E8FF3D0F010000740A3D67010000E9701CE8FF6A1B56E810E5F5FF85C0750A6A2056E804E5F5FF85C0E9CA1CE8FF2D0F010000751B6A1B53E8EEE4F5FF85C0750A6A2053E8E2E4F5FF85C0E966FCDBFFE948FCDBFF668178040F017505E958EBF5FF6681780452017505E94BEBF5FF6681780467017505E93EEBF5FF6681780430027505E931EBF5FF6681780431027505E924EBF5FFE928EBF5FF
```

### 7 (Alt). Dual-Wield Slot Validation Bypass
* **Offset:** `0023DC8F` (VA `0063DC8F`) | **Size:** 2 bytes
* **Orig:** `7765`

```text
EB26
```

### 8 (Alt). Two-Handed + Off-Hand Protection (Hook)
* **Offset:** `0022A217` (VA `0062A217`) | **Size:** 5 bytes
* **Orig:** `833800752C`

```text
E985000000
```

### 9 (Alt). Player Return Trampoline
* **Offset:** `0022A269` (VA `0062A269`) | **Size:** 5 bytes
* **Orig:** `CCCCCCCCCC`

```text
E9AEFFFFFF
```

### 10 (Alt). Two-Handed + Off-Hand Protection (Trampoline to Unified Cave)
* **Offset:** `0022A2A1` (VA `0062A2A1`) | **Size:** 10 bytes
* **Orig:** `CCCCCCCCCCCCCCCCCCCC`

```text
83380074C3E92F140A00
```
