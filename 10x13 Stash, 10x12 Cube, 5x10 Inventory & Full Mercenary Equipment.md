# 10x13 Stash, 10x12 Cube, 5x10 Inventory & Full Mercenary Equipment

Here is a standalone 10x13 Stash, 10x12 Horadric Cube, 5x10 Inventory, and Full Mercenary Equipment setup built directly into *1.14d Game.exe* (with pre - configured .txt and .dc6 files attached), plus optional gold limits!
**Note on Resolutions:** Tested and aligned for standard Diablo II resolutions (640x480 and 800x600, including wrappers like *D2DX* or *Glide*). To keep the 10x13 / 10x12 grids clean, the close (X) buttons are moved off - screen using coordinates tailored for 640x480 and 800x600. If you use a native *MultiRes / HD UI mod* (e.g. 1280x720 or 1920x1080), those off - screen coordinates may become visible and will need adjustment.

**How it works:**
* **Expanded Grids** (10x13 Stash / 10x12 Cube / 5x10 Inventory): Clean layout without overlapping buttons or visual glitches in both 640x480 and 800x600.
* **Ready for Full Mercenary Equipment:** all equipment slots for hirelings (Helm, Armor, Weapon, Shield, Gloves, Belt, Boots, Rings, Amulet).
* **Ready - to - Use Files Attached:** All required *.txt* and *.dc6* files are pre - configured and attached below - no manual *.txt* editing needed.

**Note:** Everything has been double checked before uploading, and verified once more after upload. Inventory.txt coordinates have 0 pixel offset / misalignment - everything is aligned to the exact pixel for both 640x480 and 800x600.

### Hex Edits (1.14d Game.exe - Overwrite Mode Ctrl + B)
**1. Stash & Cube UI Check - Offset 00086B07 | 1 byte**

```text
Original: 75
New (Modded): EB
```


**2. Stash & Cube UI Coordinates (Part A) - Offset 00086B25 | 1 byte**

```text
Original: 44
New (Modded): 54
```


**3. Stash & Cube UI Coordinates (Part B) - Offset 00088223 | 1 byte**

```text
Original: 48
New (Modded): 46
```


**4. Stash & Cube UI Coordinates (800x600 - Part A) - Offset 00089957 | 1 byte**

```text
Original: 96
New (Modded): 61
```


**5. Stash & Cube UI Coordinates (800x600 - Part B) - Offset 000899ED | 1 byte**

```text
Original: 7E
New (Modded): EB
```


**6. Close Button Off - Screen Coordinates (Part A) - Offset 0008A027 | 6 bytes**

```text
Original: B40821FFFFFF
New (Modded): 7408A2909090
```


**7. Close Button Off - Screen Coordinates (Part B) - Offset 0008A032 | 6 bytes**

```text
Original: 840849FFFFFF
New (Modded): 4408C7909090
```


**8. Stash Gold Button Offset - Offset 0008F021 | 1 byte**

```text
Original: 44
New (Modded): C2
```


**9. Cube Transmute Button Offset (Part A) - Offset 0008F147 | 1 byte**

```text
Original: 21
New (Modded): A0
```


**10. Cube Transmute Button Offset (Part B) - Offset 0008F2C7 | 1 byte**

```text
Original: 61
New (Modded): 33
```


**11. UI Panel Page Check (Merged) - Offset 000AB552 | 56 bytes**

```text
Original: FFFFFFFF...FFFFFF00
New (Modded): 6BFFFFFF750CC705E04C7200FFFFFFFF742681FF24FFFFFF750CC705E04C7200FFFFFFFF741281FFCFFEFFFF740AC705E04C7200FFFFFFFF
```


**12. Panel Offset Adjustment (Part A) - Offset 000AB654 | 4 bytes**

```text
Original: 8D5C01C1
New (Modded): 90909090
```


**13. Panel Offset Adjustment (Part B) - Offset 000AB6D7 | 4 bytes**

```text
Original: 8D5C01C1
New (Modded): 90909090
```


**14. Panel Offset Adjustment (Part C) - Offset 000AB74B | 4 bytes**

```text
Original: 8D5C01C1
New (Modded): 90909090
```


**15. Inventory Gold Limit - Offset 00222E82 | 3 bytes**

```text
Original: 102700
New (Modded): A08601
```


**16. Stash Gold Limit - Offset 00223461 | 4 bytes**

```text
Original: A0252600
New (Modded): 40787D01
```


**17. UI Coordinate Table (.rdata - Merged) - Offset 00324CE8 | 82 bytes**

```text
Original: 6BFFFFFF...CFFE
New (Modded): FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF
```


**Optional Add - on + Clean Skill Tree Backgrounds & Extra Skill Icons (.dc6):**
Includes cleaned Skill Tree backgrounds and +1 extra skill icon per class for modders: skltree_a_back, skltree_b_back, skltree_d_back, skltree_i_back, skltree_n_back, skltree_p_back, skltree_s_back, AmSkillicon, AsSkillicon, BaSkillicon, DrSkillicon, NeSkillicon, PaSkillicon, SoSkillicon.

**Note:** External link used due to forum attachment limits; full inventory + optional files for modders.

https://www.mediafire.com/file/pvsjeg5vy43amtr/data_personal.zip/file

**Note:** buysell.DC6 is attached separately here because it cannot be included inside data_inv_noSkillTree.zip. It is optional, though color - matched to this inventory.
