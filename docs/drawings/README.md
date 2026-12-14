# Drawings

The Lightkeeper plate: the bedside display drawn apart, and what feeds it, in the manner of an antique patent drawing. The standard is in `constitution/DOCUMENTATION.md`, "Drawings". For the precise picture, see `docs/ARCHITECTURE.md`, `docs/ASSEMBLY.md` and `hardware/enclosure/bedside.scad`.

![Plate: the bedside display's five layers and screws drawn apart along one axis, above the path a reading takes from Nightscout through the read-only fetch and the rules to the drawn screen](plate.svg)

A decorative plate. It is not a patent or a patent application.

Solid lines are parts that are modelled in `hardware/enclosure/bedside.scad`, bought, or written and tested. The dashed line is a part that is not written yet. Modelled does not mean made: the repository records no printed enclosure and no panel on the bench (`docs/TEST_PLAN.md`, GAP-001). The plate is not to scale and is not a build drawing. Nothing on it sends anything to a pump or a sensor (`docs/SAFETY.md`).

## Key

One row per reference numeral on the plate. Numerals go up in twos so a part can be added later without renumbering.

| No. | Part |
| --- | --- |
| 10 | Front bezel, which holds the glass in a pocket, with the plinth that leans the display back 15 degrees. Printed part (`bezel` in `hardware/enclosure/bedside.scad`) |
| 12 | The e-paper glass of the Waveshare 2.9 inch Touch e-Paper HAT |
| 14 | The HAT's driver board, bonded to the back of the glass |
| 16 | Raspberry Pi Zero 2 WH, which hangs from the HAT's 40-pin header |
| 18 | Back cover, with vents, the cable notch and posts that press the HAT forward. Printed part (`back`) |
| 20 | Case screws, four, M2.5 self-tapping, back cover to bezel |
| 22 | The panel driver, which would put the drawn screen on the glass. Planned: not written; it waits for the hardware |
| 24 | Nightscout, the self-hosted glucose record. Not part of this repository |
| 26 | The read-only fetch: the newest entries, asked for with a readable token (`src/lightkeeper/infrastructure/nightscout.py`) |
| 28 | The rules: a reading is parsed and classified, and an old or future-dated one is STALE before anything else (`src/lightkeeper/domain/glucose.py`, `src/lightkeeper/domain/status.py`) |
| 30 | The drawn screen, one bit per pixel, pinned by `spec/panel_vectors.json` (`src/lightkeeper/infrastructure/epaper_bitmap.py`, `src/lightkeeper/infrastructure/panel_layout.py`) |

Left off the plate: the therapy half (sensor, phone, Trio, pod), Home Assistant, the desktop window, the iOS and Android apps, the pocket display firmware, the power supply, the cable and the memory card.

## How it is made

`plate.svg` is drawn by hand as SVG: there is no generator in this repository. It loads no external fonts, images, or scripts. When a part the plate shows is added, removed, or renamed, edit the figure and the key in the same change.

```bash
bash constitution/scripts/check_drawings.sh .
```

## Drawing set

None yet. This repository holds CAD: the OpenSCAD model `hardware/enclosure/bedside.scad` and the two STL files under `hardware/enclosure/stl/`. The standard asks for a dimensioned drawing set generated from that CAD (`constitution/DOCUMENTATION.md`, "The Drawing Set"), and it has not been made. Until it is, `check_drawings.sh` reports one `physical` finding, and fails on it with `--strict`. The open item is in `TODO.md`.
