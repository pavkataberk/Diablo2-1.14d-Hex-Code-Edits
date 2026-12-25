# [1.14d] Full Merc Gear + Dual Rings + Amazon Weapons (Relocated Setup)
**(Zero `.txt` Edits / 100% Compatible with Full Mercenaries Dual-Wield Weapon Overhaul)**

- **Game Version:** Diablo II: Lord of Destruction `1.14d` (`Game.exe` — 3,618,792 bytes)
- **Type:** Code Editing (Hex / OllyDbg — Overwrite Mode `Ctrl + B`)
- **Status:** Tested & Working *(All Mercenary Classes, Full Gear, Dual Rings & Amazon Class Weapons)*
- **Gallery:** [Relocated support with Ultimate Dual-Wield Weapon Overhaul on Imgur](https://imgur.com/a/VxQI8Fe)

> **Note:** Every single byte in this relocated setup has been entered and verified in-game across all mercenary classes, full gear, dual rings, Amazon class weapons, and combat — both standalone and combined with **Full Mercenaries - Dual-Wield Weapon Overhaul**.

---

## SETUP 1'A (GREEN - RELOCATED): Full Merc Gear + Dual Rings + Amazon Weapons

### 1. Dual-Ring Server Hook - Offset `0014CF64` (VA `0054CF64`) | 10 bytes
- **Orig:** `0FB655FE8B5DF48955F4`
```text
E847EE17009090909090
```

### 2. Dual-Ring Code Cave - Offset `002CBDB0` (VA `006CBDB0`) | 39 bytes
- **Orig:** `00` zero-padding
```text
8BC30FB655FE8B5DF48955F485DB7416506A0AFF750CE8E5DDF5FF85C05874068BD8C645F407C3
```

### 3. Unlock Amazon Class Weapons (2x 1-byte edits)
*Unlocks Amazon Bows for Act 1 Rogue and 2H Amazon Spears & Amazon Javelins for Act 2 Mercenary (while keeping Bows blocked on Act 2) — no extra weapon-type overrides needed.*
- **Offset `0022ED0E`** *(Orig: `04`)* -> **`00`**
- **Offset `0022ED1F`** *(Orig: `C6`)* -> **`C0`**

### 4. Client UI Equip & Unequip Fixes (2x 9-byte edits)
- **Offset `0008B9CB`** *(Orig: `568D7DF4E8BCF8FFFF`)* -> **`908D7DF4B801000000`**
- **Offset `0008BA0E`** *(Orig: `568D7DF4E879F8FFFF`)* -> **`908D7DF4B801000000`**

### 5. Full Gear Server Redirect - Offset `0014D2BC` (VA `0054D2BC`) | 26 bytes
- **Orig:** `6A035633FFE8EAC80D0085C0750C6A2556E8DEC80D0085C07405`
```text
33FFE815EB170085C07414BF0100000090909090909090909090
```

### 6. Full Gear Server Code Cave - Offset `002CBDD8` (VA `006CBDD8`) | 81 bytes
- **Orig:** `00` zero-padding
```text
6A0356E8D0DDF5FF85C075446A2556E8C4DDF5FF85C075386A0A56E8B8DDF5FF85C0752C6A0C56E8ACDDF5FF85C075206A0F56E8A0DDF5FF85C075146A1056E894DDF5FF85C075086A1356E888DDF5FFC3
```

### 7. Full Gear Client Redirect - Offset `0008B2DF` (VA `0048B2DF`) | 24 bytes
- **Orig:** `6A0353E8C9E8190085C0750F6A2553E8BDE8190085C07407`
```text
E8450B240085F6750FEB1490909090909090909090909090
```

### 8. Full Gear Client Code Cave - Offset `002CBE29` (VA `006CBE29`) | 96 bytes
- **Orig:** `00` zero-padding *(ends at `002CBE88`)*
```text
33F685DB74596A0353E879DDF5FF85C075486A2553E86DDDF5FF85C0753C6A0A53E861DDF5FF85C075306A0C53E855DDF5FF85C075246A0F53E849DDF5FF85C075186A1053E83DDDF5FF85C0750C6A1353E831DDF5FF85C07405BE01000000C3
```
