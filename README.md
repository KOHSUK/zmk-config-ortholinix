# Ortholinix

English | [日本語](README.ja.md)

<p align="center">
  <img src="docs/images/ortholinix.jpg" alt="Ortholinix split keyboard with a transparent case and white keycaps" width="900">
</p>

Ortholinix is a wireless split DIY keyboard.

This repository contains ZMK firmware, KiCad PCB design files, and FreeCAD case design files.

> [!NOTE]
> This is a personal hardware project. Before manufacturing or assembling it, check the PCB files, component orientations, case dimensions, and other details against your own setup.

## Features

- Split layout with 48 keys (24 per half)
- Seeed Studio XIAO nRF52840 (`seeeduino_xiao_ble`) on each half
- Bluetooth connectivity powered by ZMK
- Hot-swap sockets compatible with Kailh Choc V2
- Two rotary encoders with push buttons (one per half)
- ZMK Studio support (left half / central)
- Battery level reporting, including proxy reporting for the right half
- Separate left and right PCB files in KiCad 9 format
- FreeCAD source file and STEP files for each half and component

## Repository Structure

```text
.
├── .github/workflows/build.yml       # Automated ZMK builds
├── boards/shields/ortholinix/        # Shield definitions, keymap, and per-half settings
├── build.yaml                        # GitHub Actions build targets
├── cases/
│   ├── ortholinix.FCStd              # FreeCAD case design source
│   └── models/                       # Case, switches, and knobs (STEP)
├── config/west.yml                   # ZMK / west manifest
└── kicad/
    ├── left/                         # Left-half schematic, PCB, and libraries
    └── right/                        # Right-half schematic, PCB, and libraries
```

## Firmware

### Building with GitHub Actions

The `.github/workflows/build.yml` workflow runs on pushes to `main`, pull requests, and manual triggers.

1. Open the **Actions** tab on GitHub.
2. Open the latest successful **Build ZMK firmware** run.
3. Download the firmware from **Artifacts**.
4. Extract the ZIP file and use the UF2 file for each half.

`build.yaml` builds the following combinations:

| Purpose | Board | Shield |
| --- | --- | --- |
| Right half | `seeeduino_xiao_ble` | `ortholinix_right` |
| Left half (central) | `seeeduino_xiao_ble` | `ortholinix_left` |
| Settings reset | `seeeduino_xiao_ble` | `settings_reset` |

The regular firmware builds for both halves use the `studio-rpc-usb-uart` snippet.

### Flashing

1. Connect the XIAO nRF52840 to your computer via USB.
2. Press RESET twice quickly to enter bootloader mode.
3. Copy the appropriate `.uf2` file to the USB drive that appears.
4. Flash both halves, then power-cycle them.
5. Pair with `Ortholinix` over Bluetooth from your computer.

The left half acts as the central and handles the connection to the computer.

To clear pairing information, flash the `settings_reset` UF2 to the relevant half, then flash its regular firmware again. To reset the connection between the halves, do this on both halves.

### Changing the Keymap

The keymap is in [`boards/shields/ortholinix/ortholinix.keymap`](boards/shields/ortholinix/ortholinix.keymap). Edit it and push your changes to generate new firmware through GitHub Actions.

The current keymap defines a base layer and seven Fn layers. The left rotary encoder sends up/down arrow keys, while the right encoder controls volume.

## PCB Files

The KiCad projects are separate for each half.

- Left half: [`kicad/left/ortholinix_left.kicad_pro`](kicad/left/ortholinix_left.kicad_pro)
- Right half: [`kicad/right/ortholinix_right.kicad_pro`](kicad/right/ortholinix_right.kicad_pro)

Each directory includes the schematic, PCB, and symbol/footprint libraries used by the project. The files use KiCad 9 format.

Gerber files and a BOM are not included in this repository. Before ordering, run KiCad's design rule checks and export the files according to your PCB manufacturer's requirements.

## Case Files

Use [`cases/ortholinix.FCStd`](cases/ortholinix.FCStd) to edit the case. The `cases/models/` directory contains printable STEP files matching the configuration shown in the photo.

- `ortholinix-TopCover_left.step` / `ortholinix-TopCover_right.step`
- `ortholinix-BackPlate_left.step` / `ortholinix-BackPlate_right.step`
- `ortholinix-Switch.step` ×2 (same part for both halves)
- `ortholinix-Encoder_knob.step` ×2 (same part for both halves)

Before printing, check clearances against your printer, material, switches, screws, and actual PCB dimensions.

## Main Files for Customization

| Change | Files |
| --- | --- |
| Key layout and layers | `boards/shields/ortholinix/ortholinix.keymap` |
| GPIO and encoders | `boards/shields/ortholinix/ortholinix.dtsi` and each half's `.overlay` |
| Bluetooth, ZMK Studio, and battery settings | Each half's `.conf` |
| Build targets | `build.yaml` |
| PCB | `kicad/left/`, `kicad/right/` |
| Case | `cases/ortholinix.FCStd` |

## Credits and License

Copyright (c) 2026 KOHSUK

The original work in this repository (including the PCBs, case, and ZMK configuration) is released under [GNU GPL v3.0](LICENSE) (`GPL-3.0-only`), without warranty. Third-party material is subject to its respective licenses and copyright notices.

The KiCad footprints use the following public libraries. Copyright belongs to the respective authors and rights holders.

| Source | Author | License Text |
| --- | --- | --- |
| [roBa / pcb](https://github.com/kumamuk-git/roBa/tree/main/pcb) | kumamuk-git | [GPL v3](LICENSES/roBa-GPL-3.0.txt) |
| [KiCAD_FootPrint](https://github.com/Salicylic-acid3/KiCAD_FootPrint) | Salicylic_acid3 and others | [MIT](LICENSES/KiCAD_FootPrint-MIT.txt) |

See [THIRD_PARTY.md](THIRD_PARTY.md) for details on the files and their sources.

## Related Links

- [ZMK Firmware](https://zmk.dev/)
- [ZMK Studio](https://zmk.dev/docs/features/studio)
- [Seeed Studio XIAO nRF52840](https://wiki.seeedstudio.com/XIAO_BLE/)
- [KiCad](https://www.kicad.org/)
- [FreeCAD](https://www.freecad.org/)
