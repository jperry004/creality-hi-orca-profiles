# Creality Hi – OrcaSlicer Profiles

Tuned OrcaSlicer profiles for the **Creality Hi** (0.4 mm nozzle). These are the profiles behind daily production printing of PETG collectibles and functional parts on a small Creality Hi print farm.

All profiles are thin overrides on top of OrcaSlicer's built-in Creality Hi system presets, so you get the stock settings plus only the changes listed below.

## What's included

| Type | Profile | Based on | What it's for |
|---|---|---|---|
| Printer | `Creality Hi 0.4 - Custom` | Creality Hi 0.4 nozzle | Custom start G-code with a two-layer prime line |
| Process | `Hi - Standard` | 0.20mm Standard @Creality Hi | Fast, everyday prints |
| Process | `Hi - Quality` | 0.16mm Optimal @Creality Hi | Cleaner surfaces, slower outer walls |
| Process | `Hi - Super Quality 0.12` | 0.16mm Optimal @Creality Hi | 0.12 mm layers for detailed models |
| Process | `Hi - Strength` | 0.20mm Standard @Creality Hi | 5 walls, 33% gyroid infill for functional parts |
| Filament | `PETG - Hi` | Generic PETG @System | Everyday PETG |
| Filament | `PETG - Hi - Hot` | Generic PETG @System | Hotter PETG for problem spools / better layer adhesion |

## Installation

1. Download this repo (green **Code** button → **Download ZIP**) and unzip it.
2. In OrcaSlicer, go to **File → Import → Import Configs…**
3. Select all the `.json` files in `profiles/machine`, `profiles/process` and `profiles/filament`.
4. Pick **Creality Hi 0.4 - Custom** as your printer, then choose a process and filament profile.

> Import the printer profile first (or all at once) so the process and filament profiles have a printer to attach to.

To send prints over the network, add your printer's IP address under **Printer settings → Connection** after importing. No network settings are included.

## Profile details

### Printer – `Creality Hi 0.4 - Custom`
- Start G-code heats the bed first and preheats the nozzle to 170 °C while homing X/Y, so it doesn't ooze.
- Homes Z, then runs a fresh bed mesh before every print.
- Lays down a **two-layer prime line** along the front-left corner (Z 0.2, then back over it at Z 0.4) for a reliable first extrusion.
- Retraction minimum travel set to 2 mm.

The start G-code calls the Creality Hi's stock firmware macros (`NOZ_CLEAR`, `PRINT_PREPARED`, `START_PRINT`), so it works on a stock Hi with no extra macros installed.

### Process profiles
All process profiles share these settings:
- Tree (auto) supports enabled by default. Turn off per print if you don't need them.
- No brim, but a 2-loop, 2-layer-high skirt.
- Slow first layer (22 mm/s).
- Output filenames include plate number, model name, filament type and print time.

| Setting | Standard | Quality | Super Quality 0.12 | Strength |
|---|---|---|---|---|
| Layer height | 0.20 | 0.16 | 0.12 | 0.20 |
| Wall loops | 3 | 3 | 3 | 5 |
| Infill | 8% crosshatch | default %, crosshatch | default %, crosshatch | 33% gyroid |
| Outer wall speed | 100 mm/s | 50 mm/s | 50 mm/s | default |
| Outer wall accel | 3500 | 2000 | 2000 | default |
| Extra perimeters on overhangs | – | ✓ | ✓ | ✓ |
| Support threshold angle | 25° | default | default | 25° |

`Hi - Quality` also uses build-plate-only supports with extra clearance (0.24 mm top Z gap, 1 mm XY gap), so supports pop off cleanly.

### Filament profiles
| Setting | PETG - Hi | PETG - Hi - Hot |
|---|---|---|
| Nozzle temp | 240 °C | 230 °C (250 °C first layer) |
| Pressure advance | 0.06 | 0.06 |
| Fan cooling layer time | 30 s | 30 s |
| Overhang fan threshold | 10% | 10% |
| Other | – | Fan off for first layer, 30% minimum fan |

These are starting points. Every PETG brand is a little different, so run a temperature tower and a pressure advance test for your own spools.

## Compatibility
- Built and tested on OrcaSlicer 2.3.x (one profile was last saved in 2.4.x).
- Creality Hi with the stock 0.4 mm nozzle.

## Related
- [creality-hi-tool](https://github.com/jperry004/creality-hi-tool): GUI for Creality Hi fixes, diagnostics and pressure advance tuning
- [creality-hi-ramming](https://github.com/jperry004/creality-hi-ramming): automatic part removal, with its own OrcaSlicer start/end G-code

## License
MIT. Use them, change them, share them.
