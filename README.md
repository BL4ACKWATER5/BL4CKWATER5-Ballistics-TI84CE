BL4CKWATER5 BALLISTICS 
Created by STILLW4TER5 | MIT License

Self-contained TI-BASIC ballistics and DOPE calculator built for 2015/2016 TI-84 Plus CE calculators (also works on newer CE and CE Python models). Runs from a single file with no extra picture files or apps required.

Compatibility
- Supported: TI-84 Plus CE and CE Python (color 26x10 screen, 8-9 item menus)
- Not supported: monochrome TI-83, TI-84 Plus, or Silver Edition

Features
- 15 rifle presets plus a custom profile (Rimfire/AR-15, Short Action/Brush, Long Action/Magnum, Standard/High Velocity) with editable zero range and sight height.
- .22 LR, .22 WMR, .17 HMR, 5.56 NATO / .223 Rem, .300 BLK, .243 Win, 6.5 Creedmoor, .308 Win, .350 Legend, .45-70 Gov't, .270 Win, .30-06 Springfield, 7mm Rem Mag, .300 Win Mag, .338 Lapua Mag, Custom
- 4 firing modes: Single Shot, Shot Angle (10-60 deg presets or custom 0-89 deg), Moving Lead, and paged Range Table
- Atmosphere (ENV) solver using Mach-scaled piecewise G1 drag, air density ratio, and speed of sound for altitude (0-20,000 ft) and temp (-60F to 140F)
- 4-page Field Guide covering speed status, clicks, wind clock angles, shot angles, and moving leads (press CLEAR to exit from any page)

Install
1. Pre-compiled .8xp (easiest): Drag the .8xp file from dist/ onto your calculator in TI Connect CE Calculator Explorer.
2. From source (.txt): Open blackwater_ballistics_v5.txt in Notepad or plain-text TextEdit, paste into a new program in TI Connect CE Program Editor (8-character max name, like BWBALLIS), check that →, ≤, ≥, ≠, and θ step as single tokens, and send it to your calculator.

Use QUIT from the main menu to restore your default graph settings (AxesOn, FnOn, ZStandard, and background).

Controls
- ENTER: select / return to menu
- Left arrow: back to range setup
- Right arrow: re-enter wind
- Up arrow: change angle (Shot Angle mode)
- CLEAR: exit Field Guide
- "-1" / "0": cancel or go back at prompts

Disclaimers
- Firearm safety is your responsibility. Follow the basic firearm safety rules, know your target and what is beyond it, and follow all applicable laws.
- Preset velocities, BCs, and zeros are just starting references. Always verify your own chronograph data, zero, and DOPE on target before hunting or competing.
- This uses a piecewise G1 drag model with wind-lag drift and the Improved Rifleman's Rule. It does not account for spin drift or Coriolis effect.
- Provided as is under the MIT License for reference and educational use, with no warranty or liability.
