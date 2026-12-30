# Dragon Warrior Monsters — Quality of Life Edition V4
**Release candidate documentation — for review, not a published release**

A fan-made enhancement of the original US Game Boy Color Dragon Warrior Monsters. Retains the original story, monsters, graphics, and music while adding convenience and optional post-game activities.

## Highlights
- Adjustable walking, text, battle speed, and encounter frequency.
- Remote farm, item bank, egg evaluation, breeding and hatching after unlocking services.
- Breeding preview and in-game breeding calculator; monster sorting and habitat information.
- Inventory grouping, bulk transactions, bag/vault quantity displays, and overflow to vault when supported.
- Recruitment chance estimates and repeat battle commands.
- 31 selectable character appearances, favorite/lock protection, 10-character monster nicknames.
- Relearn skills forgotten from V4 onward; expanded monster storage with two sleeping boxes.
- Ember (12 floors), Frost (24 floors), Classic (99 floors) post-game trials and 14 supported boss rematches.

## Compatibility and installation
Target: clean, unmodified **USA Game Boy Color** ROM, 2,097,152 bytes. Verify its MD5 or SHA-256 against PATCH_VERIFICATION.txt before applying the included IPS. V2/V3 or other regions are not valid patch bases.
Planned public distribution: a **patch only**, not a ROM.
1. Keep a backup of your original game and saves.
2. Extract the IPS from this ZIP. Choose your own clean USA ROM as the source and the included IPS as the patch in an IPS-compatible patching utility.
3. Save a separate output named Dragon Warrior Monsters - QoL V4.gbc; verify its SHA-256 against PATCH_VERIFICATION.txt if possible.
4. Open the output in your emulator. On iPhone, keep the ROM in Files and open it through RetroArch with your usual GBC core. The original and V4 are separate files.

The included IPS has been independently applied to the exact clean US base and the resulting bytes match the private V4 build. No ROM or save is included. This is a private review package, still awaiting approval and remaining checks.

## Save files
Back up your existing ROM and battery save (.srm). V4 uses 32 KB SRAM versus earlier 8 KB saves. An earlier save may need migration/padding depending on the emulator. Do not use old emulator save states or downgrade a V4 save containing monsters in the extra sleeping boxes. Use in-game Journal saves.

## Limitations
Bag and vault physical capacities remain 20 and 40 items, respectively, even though identical items are grouped visually. Long nicknames may be abbreviated in narrow legacy panels. Skill history before V4 cannot be reconstructed. Some reward paths do not support automatic vault overflow. Expanded farm storage is up to 58 total including party with a one-monster party; sleeping monsters must be awakened to breed or gain XP. Recruitment rates are estimates for supported encounters; only 14 gate bosses support rematches. Ember/Frost are post-ending trials; carry a WarpWing. See the existing V1–V4 Player Guide for full controls.

Unofficial fan modification; not affiliated with or endorsed by the original rights holders.
