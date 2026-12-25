# [1.14d] Zy-El Style /players 1 - 32 (HP Only — Vanilla XP, Drops & Bosses)
**Engine Hex Patch (`Game.exe` 1.14d — Zero `.txt` Edits)**

In vanilla **1.14d**, the `/players 1 - 8` command scales three separate mechanics simultaneously: monster HP, monster XP, and item drop rates (*NoDrop*), while capping the player count at **8**. Inspired by the classic *Zy-El* mod philosophy, this patch unlocks **`/players 1 - 32`** (allowing any value such as `/players 16`, `/players 24`, or `/players 32`) while locking both **XP** and **NoDrop** to **`/players 1`** — increasing only monster durability without inflating leveling speed or loot drops.

> Designed as a direct counterbalance for high-DPS engine mods (such as **All Classes Dual Wield**, **Full Equipment + Dual Wield Hirelings**, and **Ethereal 2x Multiplier**).

---

## How It Works in `1.14d`

1. **Chat Parser & Server Cap (`0047C4E9` / `00535780`):** Raises the allowed `/players` input range from **1 - 8** to **1 - 32** (`0x20`) on both the client parser and server setter (`00883D70`). Any value from **1** to **32** can be entered in-game (to set a different cap such as **16** or **24**, simply change `20` to `10` or `18` at those two spots).
2. **HP Scaling Formula (`005738FD`):** For `n >= 9`, the engine calculates bonus HP as `(n - 2) * 50%` on top of the 100% base HP — resulting in **8x HP** at `/players 16` (+700%), **12x HP** at `/players 24` (+1100%), and **16x HP** at `/players 32` (+1500%), capped at the engine's built-in `0x7FFFFF` (8,388,607) base HP limit at `00573FA7`.
3. **Monster Scaling Structure (`0057398C` / `00573994`):** Inside *D2MonsterScaleStrc* initialization (`00573930`), the HP bonus multiplier (`[ESI+0x00]`) scales normally with `/players`, while the XP bonus (`[ESI+0x04]`) is zeroed out and the drop player count (`[ESI+0x10]`) is locked to **1**.
4. **Boss & Uber HP Exclusion Hook (`00573F94 -> 006CBED8`):** Before applying the `/players` HP bonus (`[EBP-0x24]`) to the monster's base HP, the Code Cave checks bit 6 (`0x40`, the *boss* flag) at `[EBX+0x0C]` in *MonStats.txt*. If set, the HP bonus is zeroed out (`XOR EDX, EDX`), leaving all Act Bosses and Ubers at vanilla HP.

---

## Part 1: HP Scaling Only (`/players 1 - 32`, Vanilla XP & Drops — `Game.exe` 1.14d)

### 1. Client Chat Parser Limit (32) — Offset `0007C4E9` (VA `0047C4E9`) | 15 bytes
- **Original:** `83FE017C4883FE087E05BE08000000`
```text
83FE017C4883FE207E05BE20000000
```

### 2. Server Player Count Limit (32) — Offset `00135780` (VA `00535780`) | 3 bytes
- **Original:** `83F908` *(CMP ECX, 8)*
```text
83F920
```

### 3. Disable Bonus XP (Lock to `/players 1`) — Offset `0017398C` (VA `0057398C`) | 5 bytes
- **Original:** `E87FFFFFFF` *(CALL 00573910)*
```text
31C0909090
```

### 4. Disable Bonus Drops / NoDrop (Lock to `/players 1`) — Offset `00173994` (VA `00573994`) | 5 bytes
- **Original:** `894E10EB07` *(MOV [ESI+10], ECX / JMP SHORT)*
```text
EB03909090
```

---

## Part 2: Optional Boss & Uber Exclusion Add-On (Keep Act Bosses & Ubers at Vanilla HP)
*Apply **Part 1** plus the following detour hook and Code Cave:*

### 5. Detour Hook (Skip HP Bonus for Bosses) — Offset `00173F94` (VA `00573F94`) | 5 bytes
- **Original:** `8B55DC8BF8` *(MOV EDX, [EBP-24] / MOV EDI, EAX)*
```text
E93F7F1500
```

### 6. Code Cave Routine (*MonStats.txt* `'boss'` Flag Check) — Offset `002CBED8` (VA `006CBED8`) | 22 bytes
- **Original:** `00000000000000000000000000000000000000000000`
```text
F6430C4075078B55DC8BF8EB0433D28BF8E9AB80EAFF
```

### Disassembly (`006CBED8`)
```asm
006CBED8 | F6430C40   | TEST BYTE PTR DS:[EBX+0C], 40  ; Check 'boss' bit flag
006CBEDC | 7507       | JNE SHORT 006CBEE5             ; If Boss / Uber -> 0% HP bonus
006CBEDE | 8B55DC     | MOV EDX, DWORD PTR SS:[EBP-24] ; Normal mob -> /players HP bonus
006CBEE1 | 8BF8       | MOV EDI, EAX                   ; Restore base HP into EDI
006CBEE3 | EB04       | JMP SHORT 006CBEE9             ; Return
006CBEE5 | 33D2       | XOR EDX, EDX                   ; Boss / Uber -> 0% HP bonus (vanilla)
006CBEE7 | 8BF8       | MOV EDI, EAX                   ; Restore base HP into EDI
006CBEE9 | E9AB80EAFF | JMP 00573F99                   ; Resume normal HP calculation
```

---

## Result In-Game
Verified directly in-game at **`/players 32`** across regular monster packs and Act Bosses. Regular mobs and packs gain massive HP pools while granting standard **`/players 1`** XP and drops, while all Bosses and Ubers (`boss` bit `0x40`) retain their exact vanilla HP right alongside them.
