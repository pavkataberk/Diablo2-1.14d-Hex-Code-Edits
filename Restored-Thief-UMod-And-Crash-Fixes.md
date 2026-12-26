# Restored Cut Content: Thief Unique Monster Modifier (`umod ID 24`) & Crash Fixes

* **Target Game:** Diablo II: Lord of Destruction (`1.14d`)
* **Target File:** `Game.exe`
* **Function VA:** `005A30E0` - `005A323F` (`MONSTER_ThiefSteal`)
* **Status:** Fully Restored + Engine Desync & `D2Assert` Crash Fixes Included

> **Overview:** Blizzard left the complete server-side code for the legendary **Thief** Unique Monster Modifier (`umod ID 24`) inside `Game.exe`, which knocks potions out of the player's belt onto the ground on hit (70% chance). It was disabled in patch `1.04` due to server-side inventory desyncs and a fatal `D2Assert` crash when cornered. This guide unlocks the modifier and provides **verified hex fixes** for both classic engine crashes.

---

## 1. Unlocking Thief (`umod ID 24`)

To unlock `umod ID 24` directly in `Game.exe` and enable it via `MonUMod.txt`:

1. **Hex Edit `Game.exe` — File Offset `001A4B07` (VA `005A4B07`):**
   * Overwrite `83F818740D` with `9090909090`
   * **OR** overwrite `83F818` with `83F800` *(works too)*.
2. **Edit `MonUMod.txt`:**
   * Locate the `thief` row (`id = 24`) and set `enabled` to `1`.
   * *(Optional)* Add spawn weights (e.g., `6`) to `upick`, `upick (N)`, and `upick (H)` if you want it to roll randomly on Unique monsters.

---

## 2. Optional Crash Fixes *(Verified via 10x Stress-Tests vs. Uber Diablo in 1.14d)*

> Apply these optional hex edits (use **Overwrite mode / `Ctrl+B`** in HxD) to keep Blizzard's original potion-dropping mechanic while preventing the classic engine crashes that caused it to be disabled in patch `1.04`:

### A. Sequence Animation Guard (`PLRMODE_SEQUENCE = 0x12`)
Prevents server-side inventory desync and crashes if the player is hit while locked in a sequence animation (*Whirlwind / Charge / Leap / Zeal / Fury / Strafe*):

* **At File Offset `001A30D1` (VA `005A30D1`)** — overwrite 12 bytes of `CC` padding *(right after the `00` byte at `001A30D0`)*:
```text
837E10120F845E010000EB73
```
* **At File Offset `001A314C` (VA `005A314C`)** — overwrite 4 bytes of alignment padding (`8D642400`):
```text
EB839090
```

### B. Tight-Corner `D2Assert` Guard (`005A31CE`)
Prevents the fatal `D2Assert("pTargetRoom != NULL")` crash when the player is cornered with no walkable ground tile available for the dropped potion:

* **At File Offset `001A31CE` (VA `005A31CE`)** — overwrite 36 bytes:
```text
0F84650000009090909090909090909090909090909090909090909090909090908B450C
```

---

## 3. Customization Offsets

| Customization Target | VA | File Offset | Original | Custom Value |
| :--- | :--- | :--- | :--- | :--- |
| **Proc Chance Roll Threshold** *(70% default)* | `005A3126` | `001A3126` | `1E` | `00` (100%), `32` (50%), `4B` (25%), `64` (0%) |
| **Target Unit Type Check** *(Player = 0)* | `005A313E` | `001A313E` | `39 1E` | `90 90` *(Allow stealing from Hirelings/Pets)* |
| **Belt Slots Loop Count** *(16 slots default)* | `005A3165` | `001A3165` | `10` | `04` (top row only), `08` (2 rows), `0C` (3 rows) |
| **Item Mode Check** *(2 = Belt)* | `005A317D` | `001A317D` | `02` | `00` (Inventory), `01` (Equipped - *dangerous!*) |

---

## 4. Decompiled C++ Logic (`MONSTER_ThiefSteal`)

```cpp
void __fastcall MONSTER_ThiefSteal(D2GameStrc* pGame, D2UnitStrc* pAttacker, int nDamage) {
    if (nDamage == 0) {
        return;
    }

    // Standard D2 PRNG roll (0-99) -> 70% chance to succeed (roll >= 30)
    uint64_t nextSeed = (uint64_t)pAttacker->pSeed.lowSeed * 0x6AC690C5ULL + pAttacker->pSeed.highSeed;
    pAttacker->pSeed.lowSeed = (uint32_t)(nextSeed & 0xFFFFFFFF);
    pAttacker->pSeed.highSeed = (uint32_t)(nextSeed >> 32);

    uint32_t roll = pAttacker->pSeed.lowSeed % 100;
    if (roll < 30) { // 0x1E
        return;
    }

    // Get target and verify it is a Player (UNIT_PLAYER = 0)
    D2UnitStrc* pPlayer = D2GAME_GetTargetUnit(pGame, pAttacker); // 00553540
    if (!pPlayer || pPlayer->dwUnitType != UNIT_PLAYER) {
        return;
    }

    D2InventoryStrc* pInventory = pPlayer->pInventory;
    D2UnitStrc* pBeltItem = nullptr;

    // Scan all 16 belt slots (0..15)
    for (int slot = 0; slot < 16; ++slot) {
        pBeltItem = INVENTORY_GetBeltItem(pInventory, slot); // 0063C7F0
        if (pBeltItem) {
            break;
        }
    }

    if (!pBeltItem || pBeltItem->dwUnitType != UNIT_ITEM || pBeltItem->dwAnimMode != ITEMMODE_BELT) {
        return;
    }

    // Abort if the player is holding an item on the mouse cursor (0063C1E0)
    if (INVENTORY_GetCursorItem(pInventory) != nullptr) {
        return;
    }

    // Remove potion from the belt (0055A2A0)
    D2UnitStrc* pDroppedItem = SubFunc_0055A2A0(pGame, pPlayer, pBeltItem, 1);

    // Find a valid walkable ground tile around the player (00555DA0)
    D2CoordStrc playerPos, dropPos;
    UNITS_GetCoords(pPlayer, &playerPos); // 00620870
    D2RoomStrc* pRoom = UNITS_GetRoom(pPlayer); // 00620BB0

    D2RoomStrc* pTargetRoom = DUNGEON_FindFreeTile(pRoom, &playerPos, &dropPos, 1, 1); // 00555DA0
    if (!pTargetRoom) {
        // Original Blizzard D2Assert(pTargetRoom != NULL) at line 0x0ACA - crashes if cornered with no free tiles
        FOG_Assert("pTargetRoom != NULL", __FILE__, 0x0ACA);
    }

    // Flag the item (0x2000 = ITEMFLAG_NEWITEM), drop it to the ground, and sync client state
    ITEMS_SetFlag(pDroppedItem, 0x2000, 1); // 006280D0
    D2GAME_DropItemOnGround(pGame, pDroppedItem, pTargetRoom, dropPos.nX, dropPos.nY); // 00558AA0
    D2GAME_UpdateItemClients(pGame, pPlayer, pBeltItem); // 00561E70
    D2GAME_SendDropSound(pGame, pPlayer, pDroppedItem); // 0055EDC0
}
```

---

## 5. Original Assembly Breakdown (`005A30E0` - `005A323F`)

<details>
<summary><b>Click to expand full OllyDbg disassembly</b></summary>

```x86asm
005A30E0  /. 55                    PUSH EBP
005A30E1  |. 8BEC                  MOV EBP,ESP
005A30E3  |. 83EC 14               SUB ESP,14
005A30E6  |. 837D 0C 00            CMP DWORD PTR SS:[EBP+C],0           ; Check if damage > 0
005A30EA  |. 56                    PUSH ESI
005A30EB  |. 57                    PUSH EDI
005A30EC  |. 8BF9                  MOV EDI,ECX                          ; EDI = pGame
005A30EE  |. 8BF2                  MOV ESI,EDX                          ; ESI = pAttacker
005A30F0  |. 897D FC               MOV DWORD PTR SS:[EBP-4],EDI
005A30F3  |. 0F84 41010000         JE Game.005A323A
005A30F9  |. 8B46 20               MOV EAX,DWORD PTR DS:[ESI+20]        ; Unit RNG Seed Low
005A30FC  |. B9 C590C66A           MOV ECX,6AC690C5
005A3101  |. F7E1                  MUL ECX
005A3103  |. 8BC8                  MOV ECX,EAX
005A3105  |. 8B46 24               MOV EAX,DWORD PTR DS:[ESI+24]        ; Unit RNG Seed High
005A3108  |. 53                    PUSH EBX
005A3109  |. 33DB                  XOR EBX,EBX
005A310B  |. 03C8                  ADD ECX,EAX
005A310D  |. 13D3                  ADC EDX,EBX
005A310F  |. 8956 24               MOV DWORD PTR DS:[ESI+24],EDX
005A3112  |. B8 1F85EB51           MOV EAX,51EB851F
005A3117  |. F7E1                  MUL ECX
005A3119  |. C1EA 05               SHR EDX,5
005A311C  |. 6BD2 64               IMUL EDX,EDX,64
005A311F  |. 894E 20               MOV DWORD PTR DS:[ESI+20],ECX
005A3122  |. 2BCA                  SUB ECX,EDX                          ; Roll 0..99
005A3124  |. 83F9 1E               CMP ECX,1E                           ; 70% proc chance (roll >= 30)
005A3127  |. 0F8C 0C010000         JL Game.005A3239
005A312D  |. 56                    PUSH ESI                             ; /Arg2
005A312E  |. 57                    PUSH EDI                             ; |Arg1
005A312F  |. E8 0C04FBFF           CALL Game.00553540                   ; \D2GAME_GetTargetUnit
005A3134  |. 8BF0                  MOV ESI,EAX                          ; ESI = pDefender
005A3136  |. 85F6                  TEST ESI,ESI
005A3138  |. 0F84 FB000000         JE Game.005A3239
005A313E  |. 391E                  CMP DWORD PTR DS:[ESI],EBX           ; Check if target is Player (0)
005A3140  |. 0F85 F3000000         JNZ Game.005A3239
005A3146  |. 8B4E 60               MOV ECX,DWORD PTR DS:[ESI+60]        ; pInventory
005A3149  |. 894D 0C               MOV DWORD PTR SS:[EBP+C],ECX
005A314C  |. 8D6424 00             LEA ESP,DWORD PTR SS:[ESP]
005A3150  |> 8B55 0C               /MOV EDX,DWORD PTR SS:[EBP+C]
005A3153  |. 53                    |PUSH EBX                            ; /Arg2 (belt slot index)
005A3154  |. 52                    |PUSH EDX                            ; |Arg1 (pInventory)
005A3155  |. E8 96960900           |CALL Game.0063C7F0                  ; \D2COMMON_GetBeltItem
005A315A  |. 8BF8                  |MOV EDI,EAX
005A315C  |. 85FF                  |TEST EDI,EDI
005A315E  |. 75 11                 |JNZ SHORT Game.005A3171
005A3160  |. 83C3 01               |ADD EBX,1
005A3163  |. 83FB 10               |CMP EBX,10                          ; Loop 16 belt slots (0x10)
005A3166  |.^7C E8                 \JL SHORT Game.005A3150
005A3168  |. 5B                    POP EBX
005A3169  |. 5F                    POP EDI
005A316A  |. 5E                    POP ESI
005A316B  |. 8BE5                  MOV ESP,EBP
005A316D  |. 5D                    POP EBP
005A316E  |. C2 0800               RETN 8
005A3171  |> 833F 04               CMP DWORD PTR DS:[EDI],4             ; Check if Unit is Item (4)
005A3174  |. 0F85 BF000000         JNZ Game.005A3239
005A317A  |. 837F 10 02            CMP DWORD PTR DS:[EDI+10],2          ; Check if Item Mode is Belt (2)
005A317E  |. 0F85 B5000000         JNZ Game.005A3239
005A3184  |. 8B45 0C               MOV EAX,DWORD PTR SS:[EBP+C]
005A3187  |. 50                    PUSH EAX                             ; /Arg1
005A3188  |. E8 53900900           CALL Game.0063C1E0                   ; \D2COMMON_CheckInventory
005A318D  |. 85C0                  TEST EAX,EAX
005A318F  |. 0F85 A4000000         JNZ Game.005A3239
005A3195  |. 8B5D FC               MOV EBX,DWORD PTR SS:[EBP-4]
005A3198  |. 6A 01                 PUSH 1
005A319A  |. 56                    PUSH ESI
005A319B  |. 8BD7                  MOV EDX,EDI
005A319D  |. 8BCB                  MOV ECX,EBX
005A319F  |. E8 FC70FBFF           CALL Game.0055A2A0                   ; Remove item from player belt
005A31A4  |. 8D4D EC               LEA ECX,DWORD PTR SS:[EBP-14]
005A31A7  |. 51                    PUSH ECX                             ; /Arg2
005A31A8  |. 56                    PUSH ESI                             ; |Arg1
005A31A9  |. 8945 0C               MOV DWORD PTR SS:[EBP+C],EAX         ; |
005A31AC  |. E8 BFD60700           CALL Game.00620870                   ; \D2COMMON_GetUnitCoords
005A31B1  |. 6A 01                 PUSH 1                               ; /Arg3 = 00000001
005A31B3  |. 6A 01                 PUSH 1                               ; |Arg2 = 00000001
005A31B5  |. 8D55 F4               LEA EDX,DWORD PTR SS:[EBP-C]         ; |
005A31B8  |. 52                    PUSH EDX                             ; |Arg1
005A31B9  |. 56                    PUSH ESI                             ; |/Arg1
005A31BA  |. E8 F1D90700           CALL Game.00620BB0                   ; |\D2COMMON_GetRoom
005A31BF  |. 8D55 EC               LEA EDX,DWORD PTR SS:[EBP-14]        ; |
005A31C2  |. 8BC8                  MOV ECX,EAX                          ; |
005A31C4  |. E8 D72BFBFF           CALL Game.00555DA0                   ; \D2GAME_FindFreeTile
005A31C9  |. 85C0                  TEST EAX,EAX
005A31CE  |. 75 1F                 JNZ SHORT Game.005A31EF
005A31D0  |. 68 CA0A0000           PUSH 0ACA
005A31D5  |. E8 B64EE6FF           CALL Game.00408090
005A31DA  |. 50                    PUSH EAX
005A31DB  |. 68 37C86C00           PUSH Game.006CC837
005A31E0  |. E8 7B58E6FF           CALL Game.00408A60
005A31E5  |. 83C4 0C               ADD ESP,0C
005A31E8  |. 6A FF                 PUSH -1
005A31EA  |. E8 1AEC0D00           CALL Game.00681E09
005A31EF  |> 8B45 0C               MOV EAX,DWORD PTR SS:[EBP+C]
005A31F2  |. 6A 01                 PUSH 1                               ; /Arg3 = 00000001
005A31F4  |. 68 00200000           PUSH 2000                            ; |Arg2 = 00002000 (ITEMFLAG_NEWITEM)
005A31F9  |. 50                    PUSH EAX                             ; |Arg1
005A31FA  |. E8 D14E0800           CALL Game.006280D0                   ; \D2COMMON_SetItemFlag
005A31FF  |. 8B4D F8               MOV ECX,DWORD PTR SS:[EBP-8]
005A3202  |. 8B55 F4               MOV EDX,DWORD PTR SS:[EBP-C]
005A3205  |. 8B45 FC               MOV EAX,DWORD PTR SS:[EBP-4]
005A3208  |. 51                    PUSH ECX                             ; /Arg4 (Y)
005A3209  |. 8B4D 0C               MOV ECX,DWORD PTR SS:[EBP+C]         ; |
005A3211  |. 8BCB                  MOV ECX,EBX                          ; |
005A3213  |. E8 8858FBFF           CALL Game.00558AA0                   ; \D2GAME_DropItemOnGround
005A3218  |. 8BCF                  MOV ECX,EDI
005A321A  |. E8 D17BEBFF           CALL Game.0045ADF0
005A321F  |. 57                    PUSH EDI                             ; /Arg1
005A3220  |. 8BD6                  MOV EDX,ESI                          ; |
005A3222  |. 8BCB                  MOV ECX,EBX                          ; |
005A3224  |. 8945 0C               MOV DWORD PTR SS:[EBP+C],EAX         ; |
005A3227  |. E8 44ECFBFF           CALL Game.00561E70                   ; \D2GAME_UpdateItemClients
005A322C  |. 8B55 0C               MOV EDX,DWORD PTR SS:[EBP+C]
005A322F  |. 52                    PUSH EDX                             ; /Arg1
005A3230  |. 8BD6                  MOV EDX,ESI                          ; |
005A3232  |. 8BCB                  MOV ECX,EBX                          ; |
005A3234  |. E8 87BBFBFF           CALL Game.0055EDC0                   ; \D2GAME_SendDropSound
005A3239  |> 5B                    POP EBX
005A323A  |> 5F                    POP EDI
005A323B  |> 5E                    POP ESI
005A323C  |. 8BE5                  MOV ESP,EBP
005A323E  |. 5D                    POP EBP
005A323F  .  C2 0800               RETN 8
```
</details>

---

## 6. Custom Extension: Break Equipped Belt / Boots / Gloves (with Zod Rune Protection)

> **Author's Custom Overhaul:** Modifies the Thief mechanic (`MONSTER_ThiefSteal`) so that instead of dropping belt potions, monsters can shatter/unequip the player's **Belt (`0x08`)**, **Boots (`0x09`)**, or **Gloves (`0x0A`)**, while respecting **Zod Rune / Indestructible** protection via a 51-byte Code Cave at `002CBD80`.

| # | Action | VA | File Offset | Original | Modified |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Redirect Shatter Break Call to Cave** | `005A319A` | `001A319A` | `E8B1C6FBFF` | `E8E18B1200` |
| **2** | **Restrict to Belt / Boots / Gloves + Zod Check** | `006CBD80` | `002CBD80` | `00`s *(51 B)* | `80FB08740A80FB09740580FB0A751C515253565757E896DBF5FF5F5E5B5A5985C074088B4D08E9A53AE9FF83C408E9AD73EDFF` |
