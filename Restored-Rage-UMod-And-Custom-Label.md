# Restored Cut Content: Rage Unique Monster Modifier (`umod ID 13 / 0x0D`) & Custom Display Name

* **Target Game:** Diablo II: Lord of Destruction (`1.14d`)
* **Target File:** `Game.exe`
* **Function VAs:** `005A2530` - `005A25E2` *(On-Damaged Trigger)* & `005A23D0` - `005A2520` *(Curse Callback)*
* **Status:** Fully Restored + Embedded In-Game `"Rage"` Label (`002CBFA0`, 27 bytes) + Curse Presets

> **Important:** The vanilla version of Diablo II does not spawn any random Unique monster with this ability.

---

## 1. History & What "Rage" Actually Does in the Engine

For years, **Rage** (Row 13 / `0x0D` in `MonUMod.txt`) has been considered an unfinished or non-functional unique monster modifier left disabled by Blizzard. After disassembling the `1.14d` server and client tables in `Game.exe`, we confirmed that the complete server-side code for **Rage** is intact and fully functional.

Contrary to the popular rumor that it boosts monster speed/damage at low HP, Blizzard actually coded **Rage (`0x0D`)** as a **75% Chance to Cast Amplify Damage (`Skill ID 0x42 / 66`) On-Damaged** directly onto the attacking player *(with no cast animation, using `slvl = (mlvl / 5) + 1`)*. In fact, Blizzard even left `PUSH 0D` hardcoded for the `brute2` monster class at `005B2228` *(just like Duriel's maggot-spawn on death `PUSH 0B`)*.

### Why it was hidden in Vanilla 1.14d:
* In `MonUMod.txt`, row **13** (`rage`) has `enabled = 0`, zero `pickfreq`, and an internal exclude flag (`[Record + 0x08] != 0`) checked at `005A0671` inside `PickRandomMonUMod`.
* By default, the modifier is internally named **"Rage"**, which has no label entry in the game's string tables. In the client's MonUMod string ID table (`00725188` / File Offset `00325188`), slot `0x0D` (`007251A2`) is set to `0000` (`NULL`), which is why no label displays under the boss's life bar unless patched.

---

## 2. How to Enable It (`1.14d` Binary Patch + `MonUMod.txt`)

### A. Core `Game.exe` Hex Edits (Clean `1.14d`)

| # | Action | VA | File Offset | Original | Modified |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Bypass MonUMod internal exclude flag** | `005A0675` | `001A0675` | `75 3D` | `90 90` |
| **2** | **Hook Rage Skill Func (`ID 13`)** | `0073C1FC` | `0033C1FC` | `00000000` | `30255A00` |
| **3** | **Set custom label for `umod 0x0D`** *(Optional)* | `007251A2` | `003251A2` | `00 00` | `CD0A` (*"Ripper"*) **OR** `F52A` (*"Werewolf"*) |
| **4** | **Remove `brute2` hardcoded `<Default>`** *(if needed)* | `005B2229` | `001B2229` | `0D` | `00` |

> **Author's Note on the Custom Label:** By default, this modifier is *"Rage"* and lacks a visible string in vanilla D2. For my own setup, I chose the label **"Ripper"** (`CD0A`) as a personal tribute to the very first computer virus I ever caught back in my childhood (**Jack_Ripper**). Offset `003251A2` accepts any 2-byte Little-Endian String ID from `string.tbl` — use `CD 0A` for *"Ripper"*, `F52A` for *"Werewolf"*, or leave `0000` if you prefer to keep the modifier hidden.

### B. `MonUMod.txt` Setup (for random Unique Boss spawns via `-direct -txt`)
* Open `MonUMod.txt` and locate row **13** (`rage`).
* Set `enabled = 1`, `version = 0`, `xfer = 1`.
* Set `pickfreq`, `pickfreq (N)`, and `pickfreq (H)` to your desired weight (e.g., `6`).
* Leave `exclude1` and `exclude2` blank.

---

## 3. Optional Add-on: Embedded In-Game Original Name `"Rage"` (No `.tbl` Required)

Since the original **Rage (`0x0D`)** slot in the client string table has no text (`0000`), this patch assigns a `0xFFFF` marker to slot `0x0D` and redirects the client lookup to an embedded UTF-16LE **`"Rage"`** string inside `Game.exe`:

| # | Action | OllyDbg (VA) | Hex Offset | Original | Modified |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Set Rage (`0x0D`) String ID marker to `0xFFFF`** | `007251A2` | `003251A2` | `0000` | `FFFF` |
| **2** | **Redirect String Lookup `CALL` to Code Cave** | `004AE01C` | `000AE01C` | `E80F6A0700` | `E87FDF2100` |
| **3** | **Code Cave: Return `"Rage"` if `CX == 0xFFFF`** | `006CBFA0` | `002CBFA0` | `00`s *(27 B)* | `6683F9FF7405E9858AE5FFB8B1BF6C00C352006100670065000000` |

### How the 27-byte Code Cave works:
* Checks if the requested String ID in `CX` equals `0xFFFF`.
* If it matches, returns a pointer to the embedded Unicode string **"Rage"** (`52006100670065000000`).
* For all other monster modifiers, jumps straight to the original `GetLocaleText` (`00524A30`) function.

> **ATTENTION (Duplicate `"Rage"` Label on `brute2` / Treehead Woodfist):**  
> If you enable **Rage** in the random modifier pool for all monsters in the game, `brute2` (Treehead Woodfist) will occasionally roll a second random **Rage** modifier on top of its hardcoded one, causing the **"Rage"** label to appear twice under its name *(e.g., `Rage Extra Strong ... Rage`)*. To prevent this duplicate label, make sure to disable its hardcoded `0x0D` modifier (`6A0D` -> `6A00` at `001B2229`) as shown in Step 4 above.
> * **In-Game Proof:** [In-Game Duplication Example - Imgur](https://imgur.com)

---

## 4. Custom Curse Replacement (`Amplify Damage` -> `Lower Resist` / `Decrepify` / `Life Tap`)

| Customization Target | VA | File Offset | Original (`0x42`) | Lower Resist (`0x5B`) |
| :--- | :--- | :--- | :--- | :--- |
| **Proc Chance On-Damaged** *(75% default)* | `005A255D` | `001A195D` | `01` | `01` *(keep 75% default)* |
| **Skill ID Check (Callback)** | `005A23F5` | `001A17F5` | `42000000` | `5B000000` |
| **`Skills.txt` Table Offset (Callback)** | `005A240E` | `001A180E` | `78930000` | `54CB0000` |
| **Skill ID for Duration Calc (Callback)** | `005A249B` | `001A189B` | `42` | `5B` |
| **Skill ID for Stat Loop (Callback)** | `005A24F2` | `001A18F2` | `42` | `5B` |
| **Skill ID Check (On-Damaged)** | `005A2595` | `001A1995` | `42` | `5B` |
| **`Skills.txt` Table Offset (On-Damaged)** | `005A259F` | `001A199F` | `78930000` | `54CB0000` |
| **Skill ID for Delay Calc (On-Damaged)** | `005A25AA` | `001A19AA` | `42` | `5B` |

### Ready-to-Use Skill Presets *(for the 7 Skill rows above)*:
* **Lower Resist (`0x5B` / 91):** `NewSkillID = 5B` | `Table Offset = 5CCB0000` *(or `54CB0000`)*
* **Decrepify (`0x57` / 87):** `NewSkillID = 57` | `Table Offset = 6CC20000`
* **Life Tap (`0x52` / 82):** `NewSkillID = 52` | `Table Offset = 08B70000`

---

## 5. Complete Unabridged `1.14d` Disassembly of Rage (`0x0D`)

<details>
<summary><b>Click to expand Part 1 & Part 2 OllyDbg disassembly</b></summary>

### Part 1: On-Damaged Trigger (`005A2530` - `005A25E2`)
```x86asm
005A2530  /$ 55             PUSH EBP
005A2531  |. 8BEC           MOV EBP,ESP
005A2533  |. 837D 0C 00     CMP DWORD PTR SS:[EBP+C],0       ; Check if damage > 0
005A2537  |. 53             PUSH EBX
005A2538  |. 56             PUSH ESI
005A2539  |. 8BF2           MOV ESI,EDX                      ; ESI = pDefender
005A253B  |. 8BD9           MOV EBX,ECX                      ; EBX = pGame
005A253D  |. 0F84 93000000  JE Game.005A25D6
005A2543  |. 8B46 20        MOV EAX,DWORD PTR DS:[ESI+20]    ; Unit RNG Seed Low
005A2546  |. B9 C590C66A    MOV ECX,6AC690C5
005A254B  |. F7E1           MUL ECX
005A254D  |. 8B4E 24        MOV ECX,DWORD PTR DS:[ESI+24]    ; Unit RNG Seed High
005A2550  |. 57             PUSH EDI
005A2551  |. 33FF           XOR EDI,EDI
005A2553  |. 03C1           ADD EAX,ECX
005A2555  |. 13D7           ADC EDX,EDI
005A2557  |. 8946 20        MOV DWORD PTR DS:[ESI+20],EAX
005A255A  |. 24 03          AND AL,3                         ; Roll 0..3
005A255C  |. 3C 01          CMP AL,1                         ; 75% proc chance (1, 2, or 3)
005A255E  |. 8956 24        MOV DWORD PTR DS:[ESI+24],EDX
005A2561  |. 72 72          JB SHORT Game.005A25D5
005A2563  |. 57             PUSH EDI
005A2564  |. 6A 0C          PUSH 0C                          ; Stat 12 (mlvl)
005A2566  |. 56             PUSH ESI
005A2567  |. E8 142F0800    CALL Game.00625480               ; D2COMMON_GetUnitStat
005A256C  |. 8BC8           MOV ECX,EAX
005A256E  |. B8 67666666    MOV EAX,66666667
005A2573  |. F7E9           IMUL ECX
005A2575  |. D1FA           SAR EDX,1
005A2577  |. 8BC2           MOV EAX,EDX
005A2579  |. C1E8 1F        SHR EAX,1F
005A257C  |. 8D7C02 01      LEA EDI,DWORD PTR DS:[EDX+EAX+1] ; slvl = (mlvl / 5) + 1
005A2580  |. 83FF 01        CMP EDI,1
005A2583  |. 7D 05          JGE SHORT Game.005A258A
005A2585  |. BF 01000000    MOV EDI,1
005A258A  |> A1 04437400    MOV EAX,DWORD PTR DS:[744304]
005A258F  |. 83B8 A00B0000 >CMP DWORD PTR DS:[EAX+BA0],42   ; Skill ID 0x42 (Amplify Damage)
005A2596  |. 7E 3D          JLE SHORT Game.005A25D5
005A2598  |. 8B80 980B0000  MOV EAX,DWORD PTR DS:[EAX+B98]
005A259E  |. 05 78930000    ADD EAX,9378                     ; 0x42 * 0x23C
005A25A3  |. 74 30          JE SHORT Game.005A25D5
005A25A5  |. 8B48 64        MOV ECX,DWORD PTR DS:[EAX+64]
005A25A8  |. 57             PUSH EDI
005A25A9  |. 6A 42          PUSH 42
005A25AB  |. 51             PUSH ECX
005A25AC  |. 56             PUSH ESI
005A25AD  |. E8 EE460A00    CALL Game.00646CA0               ; EvalSkillCalc
005A25B2  |. 83F8 01        CMP EAX,1
005A25B5  |. 7E 25          JLE SHORT Game.005A25DC
005A25B7  |. 83F8 28        CMP EAX,28                       ; Cap delay at 40 frames
005A25BA  |. 7C 05          JL SHORT Game.005A25C1
005A25BC  |. B8 28000000    MOV EAX,28
005A25C1  |> 68 D0235A00    PUSH Game.005A23D0               ; Callback: ApplyCurse
005A25C6  |. 50             PUSH EAX
005A25C7  |. 57             PUSH EDI
005A25C8  |. 56             PUSH ESI
005A25C9  |. BA 03000000    MOV EDX,3
005A25CE  |. 8BCB           MOV ECX,EBX
005A25D0  |. E8 EBB5FCFF    CALL Game.0056DBC0               ; D2GAME_AddUnitEvent
005A25D5  |> 5F             POP EDI
005A25D6  |> 5E             POP ESI
005A25D7  |> 5B             POP EBX
005A25D8  |. 5D             POP EBP
005A25D9  |. C2 0800        RETN 8
005A25DC  |> B8 01000000    MOV EAX,1
005A25E1  \.^EB DE          JMP SHORT Game.005A25C1
```

### Part 2: Curse Application Callback (`005A23D0` - `005A2520`)
```x86asm
005A23D0  /. 55             PUSH EBP
005A23D1  |. 8BEC           MOV EBP,ESP
005A23D3  |. 83EC 28        SUB ESP,28
005A23D6  |. 53             PUSH EBX
005A23D7  |. 8B5D 08        MOV EBX,DWORD PTR SS:[EBP+8]     ; Attacker GUID
005A23DA  |. 57             PUSH EDI
005A23DB  |. 8BFA           MOV EDI,EDX                      ; pMonster
005A23DC  |. 53             PUSH EBX
005A23DE  |. 897D FC        MOV DWORD PTR SS:[EBP-4],EDI
005A23E1  |. E8 1A1EFBFF    CALL Game.00554200               ; D2GAME_GetUnitByGUID
005A23E6  |. 85C0           TEST EAX,EAX
005A23E8  |. 0F84 2D010000  JE Game.005A251B
005A23EE  |. 8B0D 04437400  MOV ECX,DWORD PTR DS:[744304]
005A23F4  |. BA 42000000    MOV EDX,42                       ; Skill ID 0x42 (Amplify Damage)
005A23F9  |. 3991 A00B0000  CMP DWORD PTR DS:[ECX+BA0],EDX
005A23FF  |. 0F8E 16010000  JLE Game.005A251B
005A2405  |. 56             PUSH ESI
005A2406  |. 8BB1 980B0000  MOV ESI,DWORD PTR DS:[ECX+B98]
005A240C  |. 81C6 78930000         ADD ESI,9378
005A2412  |. 0F84 02010000         JE Game.005A251A
005A2418  |. 0FB746 54             MOVZX EAX,WORD PTR DS:[ESI+54]
005A241C  |. 66:3D FFFF            CMP AX,0FFFF
005A2420  |. 0F8C F4000000         JL Game.005A251A
005A2426  |. 0FBFC0                MOVSX EAX,AX
005A2429  |. 3B81 D40B0000         CMP EAX,DWORD PTR DS:[ECX+BD4]
005A242F  |. 0F8D E5000000         JGE Game.005A251A
005A2435  |. 0FB786 82000000       MOVZX EAX,WORD PTR DS:[ESI+82]
005A243C  |. 66:85C0               TEST AX,AX
005A243F  |. 0F8C D5000000         JL Game.005A251A
005A2445  |. 0FBFC0                MOVSX EAX,AX
005A2448  |. 3B81 C4000000         CMP EAX,DWORD PTR DS:[ECX+C4]
005A244E  |. 0F8D C6000000         JGE Game.005A251A
005A2454  |. 33C0                  XOR EAX,EAX
005A2456  |. 8945 DC               MOV DWORD PTR SS:[EBP-24],EAX
005A2459  |. 895D DC               MOV DWORD PTR SS:[EBP-24],EBX
005A245C  |. 8B5D 0C               MOV EBX,DWORD PTR SS:[EBP+C]
005A245F  |. 53                    PUSH EBX                                 ; /Arg4
005A2460  |. 8945 D8               MOV DWORD PTR SS:[EBP-28],EAX            ; |
005A2463  |. 8945 E0               MOV DWORD PTR SS:[EBP-20],EAX            ; |
005A2466  |. 8945 E4               MOV DWORD PTR SS:[EBP-1C],EAX            ; |
005A2469  |. 8945 E8               MOV DWORD PTR SS:[EBP-18],EAX            ; |
005A246C  |. 8945 EC               MOV DWORD PTR SS:[EBP-14],EAX            ; |
005A246F  |. 8945 F0               MOV DWORD PTR SS:[EBP-10],EAX            ; |
005A2472  |. 8945 F4               MOV DWORD PTR SS:[EBP-C],EAX             ; |
005A2475  |. 8945 F8               MOV DWORD PTR SS:[EBP-8],EAX             ; |
005A2478  |. 897D D8               MOV DWORD PTR SS:[EBP-28],EDI            ; |
005A247B  |. 8955 E0               MOV DWORD PTR SS:[EBP-20],EDX            ; |
005A247E  |. 895D E4               MOV DWORD PTR SS:[EBP-1C],EBX            ; |
005A2481  |. 8B4E 60               MOV ECX,DWORD PTR DS:[ESI+60]            ; |
005A2484  |. 52                    PUSH EDX                                 ; |Arg3 => 00000042
005A2485  |. 51                    PUSH ECX                                 ; |Arg2
005A2486  |. 57                    PUSH EDI                                 ; |Arg1
005A2487  |. E8 14480A00           CALL Game.00646CA0                       ; \Game.00646CA0
005A248C  |. 8945 E8               MOV DWORD PTR SS:[EBP-18],EAX
005A248F  |. 0FBF56 54             MOVSX EDX,WORD PTR DS:[ESI+54]
005A2493  |. 53                    PUSH EBX                                 ; /Arg4
005A2494  |. 8955 EC               MOV DWORD PTR SS:[EBP-14],EDX            ; |
005A2497  |. 8B46 68               MOV EAX,DWORD PTR DS:[ESI+68]            ; |
005A249A  |. 6A 42                 PUSH 42                                  ; |Arg3 = 00000042
005A249C  |. 50                    PUSH EAX                                 ; |Arg2
005A249D  |. 57                    PUSH EDI                                 ; |Arg1
005A249E  |. E8 FD470A00           CALL Game.00646CA0                       ; \Game.00646CA0
005A24A3  |. 8945 F0               MOV DWORD PTR SS:[EBP-10],EAX
005A24A6  |. 0FBF8E 82000000       MOVSX ECX,WORD PTR DS:[ESI+82]
005A24AC  |. 894D F4               MOV DWORD PTR SS:[EBP-C],ECX
005A24AF  |. 8D4D D8               LEA ECX,DWORD PTR SS:[EBP-28]
005A24B3  |. C745 F8 00000000      MOV DWORD PTR SS:[EBP-8],0
005A24BA  |. E8 B1C4FCFF           CALL Game.0056E970
005A24BF  |. 85C0                  TEST EAX,EAX
005A24C1  |. 8945 0C               MOV DWORD PTR SS:[EBP+C],EAX
005A24C4  |. 74 54                 JE SHORT Game.005A251A
005A24C6  |. 8D7E 56               LEA EDI,DWORD PTR DS:[ESI+56]
005A24C9  |. 83C6 6C               ADD ESI,6C
005A24CC  |. C745 08 05000000      MOV DWORD PTR SS:[EBP+8],5
005A24D3  |> 0FB707                /MOVZX EAX,WORD PTR DS:[EDI]
005A24D6  |. 66:85C0               |TEST AX,AX
005A24D9  |. 7C 33                 |JL SHORT Game.005A250E
005A24DB  |. 0FBFD0                |MOVSX EDX,AX
005A24DE  |. A1 04437400           |MOV EAX,DWORD PTR DS:[744304]
005A24E3  |. 3B90 D40B0000         |CMP EDX,DWORD PTR DS:[EAX+BD4]
005A24E9  |. 7D 23                 |JGE SHORT Game.005A250E
005A24EB  |. 8B0E                  |MOV ECX,DWORD PTR DS:[ESI]
005A24ED  |. 8B55 FC               |MOV EDX,DWORD PTR SS:[EBP-4]
005A24F0  |. 53                    |PUSH EBX                                ; /Arg4
005A24F1  |. 6A 42                 |PUSH 42                                 ; |Arg3 = 00000042
005A24F3  |. 51                    |PUSH ECX                                ; |Arg2
005A24F4  |. 52                    |PUSH EDX                                ; |Arg1
005A24F5  |. E8 A6470A00           |CALL Game.00646CA0                      ; \Game.00646CA0
005A24FA  |. 85C0                  |TEST EAX,EAX
005A24FC  |. 74 10                 |JE SHORT Game.005A250E
005A24FE  |. 8B4D 0C               |MOV ECX,DWORD PTR SS:[EBP+C]
005A2501  |. 6A 00                 |PUSH 0                                  ; /Arg4 = 00000000
005A2503  |. 50                    |PUSH EAX                                ; |Arg3
005A2504  |. 0FBF07                |MOVSX EAX,WORD PTR DS:[EDI]             ; |
005A2507  |. 50                    |PUSH EAX                                ; |Arg2
005A2508  |. 51                    |PUSH ECX                                ; |Arg1
005A2509  |. E8 424C0800           |CALL Game.00627150                      ; \Game.00627150
005A250E  |> 83C6 04               |ADD ESI,4
005A2511  |. 83C7 02               |ADD EDI,2
005A2514  |. 836D 08 01            |SUB DWORD PTR SS:[EBP+8],1
005A2518  |.^75 B9                 \JNZ SHORT Game.005A24D3
005A251A  |> 5E                    POP ESI
005A251B  |> 5F                    POP EDI
005A251C  |. 5B                    POP EBX
005A251D  |. 8BE5                  MOV ESP,EBP
005A251F  |. 5D                    POP EBP
005A2520  . C2 0800               RETN 8
```
</details>
---
