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
| Filament | `PETG - Hi - Hot` | Generic PETG @System | Hot first layer (250 °C), 230 °C after, earlier fan |

## Installation

### Before you start
These profiles build on OrcaSlicer's own Creality Hi presets, so Orca needs those first. If you haven't set up a Creality Hi in Orca yet:
1. Open the printer drop-down and click the edit (✎) icon next to **Printer** (or run **Setup Wizard** from the Help menu).
2. Under **Creality**, tick **Creality Hi 0.4 nozzle** and finish the wizard.

### Option A: import (recommended)
1. Download this repo: green **Code** button → **Download ZIP**, then unzip it.
2. In OrcaSlicer, go to **File → Import → Import Configs…**
3. Go into the unzipped `profiles` folder and select all 7 `.json` files from `machine`, `process` and `filament` (one folder at a time works too; do `machine` first).
4. Orca confirms how many presets it imported.
5. In the printer drop-down, pick **Creality Hi 0.4 - Custom**.
6. Pick a process (**Hi - Standard / Quality / Super Quality 0.12 / Strength**) and a filament (**PETG - Hi** or **PETG - Hi - Hot**). They're listed under **User presets**.

### Option B: copy the files by hand
1. Close OrcaSlicer.
2. Copy the three folders inside `profiles` into Orca's user preset folder, merging with what's there:
   - Windows: `%APPDATA%\OrcaSlicer\user\default\`
   - macOS: `~/Library/Application Support/OrcaSlicer/user/default/`
   - Linux: `~/.config/OrcaSlicer/user/default/`

   If you're signed in to an Orca account, use the numbered folder next to `default` instead.
3. Start OrcaSlicer and pick the presets as in steps 5–6 above.

### After installing
- **Network printing:** no IP address or API key is included. Add your printer's address under **Printer settings → Connection** (the Wi-Fi icon next to the printer drop-down).
- **Updating:** import the new files again. Presets with the same name are replaced.
- **Removing:** select the preset and click the delete (🗑) icon next to it.

### Troubleshooting
- **Presets don't appear after import:** the Creality Hi system preset isn't installed. Do *Before you start*, then import again.
- **Filament or process presets are greyed out or missing:** make sure **Creality Hi 0.4 - Custom** is the selected printer.

## What's changed from stock Orca

Every value below was checked against OrcaSlicer 2.5.1's stock presets that these profiles inherit from. Anything not listed is left at Orca's stock value.

### Printer: `Creality Hi 0.4 - Custom` (vs. stock *Creality Hi 0.4 nozzle*)

**Start G-code, rewritten.** Stock switches the heaters off and leaves everything to `START_PRINT`. This version:
1. Starts heating the bed straight away and preheats the nozzle to 170 °C (warm, but too cool to ooze) while homing X/Y.
2. Runs `NOZ_CLEAR` (nozzle clean) and `PRINT_PREPARED` from the Hi's firmware.
3. Releases the extruder motor, homes Z and runs a **fresh bed mesh** before every print.
4. Heats to print temperature, calls `START_PRINT`, and waits until the bed is actually at temperature.
5. Lays a **two-layer prime line**: one pass at Z 0.2 along the left and front edges, then a second pass back over it at Z 0.4. Stock does one pass at Z 0.2.
6. Primes at a fixed 30 mm/s with 2000 mm/s² acceleration. Stock primes at your filament's max volumetric speed.
7. Parks at X160 Y5, Z 1.5, and restores 8000 mm/s² acceleration before the print starts.

| Setting | Stock | These |
|---|---|---|
| Retraction minimum travel | 0.5 mm | 2 mm (fewer retractions on short moves, less PETG stringing and grinding) |
| Filament change G-code | spiral lift + move to X260 Y180 | empty (these profiles are for single-colour printing) |

### Process profiles

**All four** change these from stock:

| Setting | Stock | These |
|---|---|---|
| Supports | off, normal | **on, tree (auto)** |
| Brim | auto | none |
| Skirt | none | 2 loops, 2 layers high |
| Wall loops | 2 | **3** (Strength: **5**) |
| Infill pattern | grid | crosshatch (Strength: gyroid) |
| First layer speed | 60 mm/s | **22 mm/s** |
| First layer infill speed | 60 mm/s | 33 mm/s (Quality/Super Quality: 22 mm/s) |
| Output filename | `name_filament_time` | `plate-name_filament_time` |

Each profile's own changes:

| Setting | Stock | Standard | Quality | Super Quality 0.12 | Strength |
|---|---|---|---|---|---|
| Based on | — | 0.20mm Standard | 0.16mm Optimal | 0.16mm Optimal | 0.20mm Standard |
| Layer height | 0.20 / 0.16 | 0.20 | 0.16 | **0.12** | 0.20 |
| Outer wall speed | 150 mm/s | **100** | **50** | **50** | 150 |
| Outer wall acceleration | 5000 mm/s² | **3500** | **2000** | **2000** | 5000 |
| Inner wall acceleration | 6000 mm/s² | 6000 | 6000 | **3000** | 6000 |
| Default acceleration | 6000 mm/s² | 6000 | 6000 | **4000** | 6000 |
| Infill density | 15% | **8%** | 15% | 15% | **33%** |
| Extra perimeters on overhangs | off | off | **on** | **on** | **on** |
| Support threshold angle | 30° | **25°** | 30° | 30° | **25°** |
| Skirt distance from part | 2 mm | 11 mm | 22 mm | 5 mm | 11 mm |
| Skirt speed | 50 mm/s | 33 | 22 | 22 | 33 |

Speeds and accelerations not in these tables (inner walls, infill, travel) stay at Orca's stock Creality Hi values. The slower outer walls are where most of the surface-quality gain comes from.

**`Hi - Quality` supports** are set up to snap off cleanly:
- build plate only (no supports on the model);
- 0.24 mm top Z gap (stock 0.2);
- 1 mm XY gap to the model (stock 0.35);
- 0.6 mm gap above the first layer.

**`Hi - Super Quality 0.12`** also turns off the prime tower (stock on).

All four also set raft first-layer expansion to 9 mm (stock 2 mm). It only matters if you enable a raft.

### Filament profiles (vs. stock *Generic PETG*)

| Setting | Stock | PETG - Hi | PETG - Hi - Hot |
|---|---|---|---|
| Nozzle temperature | 255 °C | **240 °C** | **230 °C** |
| First layer nozzle temperature | 255 °C | 255 °C | **250 °C** |
| Pressure advance | not set (off) | **on, K = 0.06** | **on, K = 0.06** |
| Overhang fan threshold | 95% | **10%** (full fan on almost any overhang) | **10%** |
| Fan cooling layer time | 20 s | **30 s** (more fan on small, fast layers) | **30 s** |
| Fan off for first … layers | 3 | 3 | **1** |
| Minimum fan speed | 20% | 20% | **30%** |

**Pressure advance:** stock Orca leaves PA off for Generic PETG. These profiles write K = 0.06 into every G-code file, so it's applied whatever the printer had set. That value is tuned for the Hi's direct-drive extruder with PETG; run Orca's PA calibration for your own filament.

**PETG - Hi - Hot**, despite the name, runs cooler than stock on the main layers. It prints the first layer hot (250 °C) for adhesion and the rest at 230 °C, with the fan coming on from layer 2.

## Compatibility
- Built and tested on OrcaSlicer 2.3.x (one profile was last saved in 2.4.x).
- Creality Hi with the stock 0.4 mm nozzle.

## Related
- [creality-hi-tool](https://github.com/jperry004/creality-hi-tool): GUI for Creality Hi fixes, diagnostics and pressure advance tuning
- [creality-hi-ramming](https://github.com/jperry004/creality-hi-ramming): automatic part removal, with its own OrcaSlicer start/end G-code

## License
MIT. Use them, change them, share them.
