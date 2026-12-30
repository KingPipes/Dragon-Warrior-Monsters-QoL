# Dragon Warrior Monsters: Quality of Life Edition V4 &#40;Beta&#41;

An unofficial enhancement for the original Game Boy Color game\. The original
story, graphics, monsters and core gameplay are preserved, with optional
convenience improvements and post\-game challenges\.

## Download and install

Download the V4 beta ZIP from the repository’s Releases page and extract it\.
Apply the included IPS patch to your own clean, unmodified USA copy of Dragon
Warrior Monsters &#40;GBC&#41;\. Do not apply it to V1–V3 or a different region\.

- Original ROM size: 2,097,152 bytes
- Original MD5: `1ca6579359f21d8e27b446f865bf6b83`
- Original SHA\-256: `137a9bd2b0ab83f0547f12560b1bc5392e5412514645d18ac7d79c607902cc01`

Use an IPS\-compatible patcher: select your original ROM as the source, the
included IPS as the patch, and save a separate output with the \.gbc extension\.
Open that output with a Game Boy Color emulator such as RetroArch &#40;Gambatte&#41;\.
On iPhone, save the ZIP to Files, tap it to extract, then use your preferred
IPS patching utility and open the resulting \.gbc in RetroArch\.

The patch was verified byte\-for\-byte against the tested V4 build\. The
expected output SHA\-256 is:
`78da5425e7e48d1da803046ac2fb47d177d53a7c94f749a5d2266ab518568adc`\.

## Features and controls

- **Settings:** A to open the field menu, OPTN \> SETTINGS\. Independently
  adjust walking, battle and text speed, and encounter frequency\.
- **Remote services:** Field A \> SELECT opens farm, item bank, egg evaluation
  and breeding/hatching after visiting their respective NPCs\.
- **Monster management:** SELECT cycles farm sorting\. INFO page 2 shows XP
  remaining and max level; SELECT toggles favorite/lock protection\.
- **Breeding:** Preview starting stats and possible inherited skills\.
  In the Library, START toggles all\-species view and cycles breeding recipes
  on detail pages; SELECT shows available habitat information\.
- **Skill relearning:** INFO page 3 \> START\. Up/Down selects a remembered
  skill, Left/Right selects a current slot, A twice confirms\. Eight equipped
  skills maximum; up to 11 unique skills forgotten from V4 onward remembered\.
- **Storage:** Farm SLEEP 1/2 swaps sleeping boxes with the active farm\.
  Up to 58 total monsters including a one\-monster party\. Dormant monsters
  must be awakened to breed or gain experience\.
- **Inventory:** Identical items grouped visually, quantities displayed,
  bulk trade with SELECT, supported overflow routed to the vault\.
- **Battle:** RATE estimates recruitment for supported encounters; SELECT
  repeats valid prior battle commands\.
- **Customization:** SELECT \+ START in town cycles 31 original appearances\.
- **Challenge gates:** After the original ending, in GreatTree hold B and
  press START to choose Ember &#40;12 floors&#41;, Frost &#40;24 floors&#41; or Classic
  &#40;99 floors&#41;\. Bring a WarpWing\. These are optional post\-game trials\.
- **Boss rematches:** In the original final boss room of a supported cleared
  gate, hold SELECT and press B\. Fourteen supported gates; no duplicate
  story, experience or gold rewards\.

## Saves, compatibility and known limitations

Back up your original ROM and battery save before testing\. Use in\-game
Journal saves, not old emulator save states\. V4 uses 32 KB SRAM; earlier
8 KB saves may migrate in some emulators, but others require padding\.
Do not downgrade a V4 save containing occupied extra storage\. New features
have been tested in an emulator and an older QoL save loaded on iPhone
RetroArch; exhaustive playthroughs and physical cartridge tests are not
claimed\.

Bag and vault still hold 20 and 40 individual items respectively\. Grouped
display is not true expanded stacking\. Monster nicknames support ten
characters, but narrow panels may show only the first four\. Earlier
forgotten skill history is not recoverable\. Some scripted reward paths
do not route excess items to the vault\. Recruitment estimates and rematches
are limited to supported encounters\.

## Feedback

This is a beta release\. Please report reproducible bugs through GitHub Issues,
including emulator/core, operating system, game location, steps, and expected
versus actual results\. Do not attach ROMs or personal save files publicly\.

## Credits

Original Dragon Warrior Monsters game by Enix and TOSE; rights remain with
their respective owners\. This unofficial fan project is not affiliated with
or endorsed by the original rights holders\.

Technical reference: [banner88’s annotated disassembly](https://github.com/banner88/dwm1_disassembly),
based on [Mallos31’s original disassembly](https://github.com/Mallos31/dwm)\.
Enhancement developed with AI\-assisted programming and testing\.

Patch only\. No original or modified ROM, original game assets as standalone
files, or save files are distributed here\. No claim of ownership of the
original game or third\-party code is made\.
