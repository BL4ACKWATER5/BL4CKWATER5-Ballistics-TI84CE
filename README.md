# BL4KWTR5 Ballistics (TI-84 Plus CE)

Multi-caliber rifle ballistics calculator written in TI-84 Plus CE TI-BASIC, featuring a custom color splash screen, preset cartridges, custom rifle setup, single-shot/angle/moving-lead solvers, stepped range tables, and a 4-page field guide.

## Requirements
- **Hardware:** TI-84 Plus CE (color OS; uses CE color/style parameters in `Line(`, `Circle(`, `TextColor(`)
- **Transfer Tool:** TI Connect CE (or TILP)

## Features
- **Preset Cartridges:** Rimfire/AR-15 (`.22 LR SV/HV`, `.223 Rem 55/77gr`, `.300 BLK 110/220gr`), Short Action/Brush (`7.62x39`, `.30-30`, `.243 Win`, `6.5 CM`, `.308 Win`), and Long Action/Magnum (`.270 Win`, `.30-06`, `7mm Rem Mag`, `.300 WM`).
- **Custom Rifle Profile:** Enter custom muzzle velocity (`V`), G1 BC (`B`), sight height (`H`), and zero range (`Z`).
- **Solvers:** Single Shot, Shot Angle (slant range + preset/custom degrees), Moving Lead, and Stepped Range Table.
- **Field Guide:** 4-page quick reference (mach regimes, MOA/MIL clicks, clock wind angles, hold/dial rules, slope & lead cues).

## Installation
1. Connect your TI-84 Plus CE via USB and open **TI Connect CE**.
2. Send `dist/BL4KWTR5.8xp` to Calculator RAM (or Archive, then run from RAM if needed).
3. Run `prgmBL4KWTR5` from the Home screen.

## Variable Usage & Notes
The program modifies global TI-BASIC variables (`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`, `O`, `P`, `Q`, `R`, `S`, `T`, `U`, `V`, `W`, `X`, `Y`, `Z`, `Str1`) and graph window settings (`Xmin`/`Xmax`/`Ymin`/`Ymax`, `Degree`, `Func`). Back up existing data before running.

## Disclaimer
For educational, physics, and preliminary range-estimation use only. Ballistic drag curves, atmospheric assumptions, and zero approximations may diverge from actual flight; always verify DOPE with a chronograph and live-fire range testing, and follow all applicable laws and firearm safety rules.
