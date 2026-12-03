# svg-to-dxf-laser-test-fixtures

Small, hand-written SVG files that reproduce the problems people hit when they send an SVG to a laser cutter, CNC router or plasma table as a DXF: **wrong size, open contours, doubled cut lines, dust segments, and curves the controller does not understand.**

Every file is tiny and readable. The header comment of each SVG states the expected size at 96 DPI and at 72 DPI and what a correct importer or checker should report. Use them to test your own export settings, your CAM or laser software, or any SVG-to-DXF script.

- Plain SVG, no external fonts or images.
- `viewBox` user units are millimetres unless a file says otherwise.
- Released under CC0-1.0. Copy, modify, redistribute.

## Contents

| File | What it is | What it tests |
|---|---|---|
| `01-plate-100x50mm-40mm-hole-authored-96dpi.svg` | 100 × 50 mm plate, Ø40 mm hole, 10 mm blank margin on a 120 × 70 mm page | 96 DPI authoring; measuring the page instead of the artwork |
| `01b-plate-100x50mm-40mm-hole-authored-72dpi.svg` | Same plate, authored at 72 DPI | The "imported 25% too small" case |
| `02-nameplate-arcs-bezier-ellipse-slot.svg` | 90 × 40 mm nameplate with arcs, a cubic Bézier edge and an elliptical slot | Curve handling; old DXF versions have no SPLINE entity |
| `03-square-looks-closed-0.4mm-gap.svg` | 50 mm square that stops 0.40 mm short of closing | Open-path detection |
| `04-plate-duplicate-overlap-edges.svg` | 60 × 40 mm coupon, bottom edge exported three times (one copy 0.02 mm off) | Overlapping / duplicate cut lines |
| `05-contour-with-dust-segments.svg` | 50 × 30 mm plate with a 0.05 mm nick and two detached 0.08 / 0.04 mm fragments | Very short segments |
| `06-nameplate-text-not-outlined.svg` | 80 × 30 mm label, border is a path, lettering is live `<text>` | Text that is not converted to outlines |
| `07-clean-50mm-square-coupon.svg` | Clean 50 mm closed square | Control: should cut as-is |
| `08-nested-transforms-mixed-units.svg` | 80 × 40 mm coupon with nested transforms and one inch-based viewBox | Size must not change when you flip 96/72 DPI |
| `09-plate-2in-x-1in-imperial.svg` | 2 × 1 in plate, 0.5 in hole | Inch vs millimetre mix-ups (exactly 25.4×) |

## 1. Why the size comes out wrong: 96 DPI vs 72 DPI

An SVG stores lengths in pixels, but a laser or CNC program needs real millimetres or inches. The conversion depends on how many pixels the file assumes per inch.

- Browsers and Inkscape (0.92 and newer) treat 1 inch as **96** px.
- Adobe Illustrator and PDF-style point units treat 1 inch as **72** units.

If the file was drawn at one value and read at the other, the whole part is scaled by 96 / 72 = 1.3333 or 72 / 96 = 0.75.

| Real part width | Drawn at | Read as | Result | Error |
|---|---|---|---|---|
| 100 mm | 96 DPI | 72 DPI | **133.3 mm** | +33.3% (too big) |
| 100 mm | 72 DPI | 96 DPI | **75.0 mm** | −25% (too small) |

Using fixtures `01` and `01b`:

| File | Drawn at | Read at 96 DPI | Read at 72 DPI |
|---|---|---|---|
| `01-…-authored-96dpi.svg` | 96 | 100.000 × 50.000 mm, hole Ø40.000 | 133.333 × 66.667 mm, hole Ø53.333 |
| `01b-…-authored-72dpi.svg` | 72 | 75.000 × 37.500 mm, hole Ø30.000 | 100.000 × 50.000 mm, hole Ø40.000 |

Two more ways to get the wrong size:

- **Measuring the page, not the artwork.** `01` sits on a 120 × 70 mm page; a tool that reads the page size reports 20 mm too much in each direction.
- **Already-physical files.** `08` and `09` carry real `mm` / `in` width and height. Flipping 96/72 DPI must not change them. If it does, the importer is double-scaling (for `09` that wrong result is 67.733 × 33.867 mm instead of 50.800 × 25.400 mm).

**Quick check:** after importing, measure one known edge in your software (a ruler tool or the dimension readout) and compare it with the number you expected. Do this before you cut.

## 2. DXF R12 vs R2000

| | **R12** (`AC1009`) | **R2000** (`AC1015`) |
|---|---|---|
| Typical reason to choose it | An older controller or older CAM package refuses newer files | Newer software, when you want unit information in the file |
| Curves | No SPLINE and no lightweight polyline entity. Curves must be flattened into straight segments (classic `POLYLINE` / `VERTEX` / `SEQEND`) | Supports more entity types, but a controller may still not read them |
| Units | **No official unit metadata.** Set mm or inch yourself after import | Can carry `$INSUNITS` |
| What to check after import | Overall size, closed contours, units | Overall size, closed contours |

Rules of thumb:

- If a machine or program says "unsupported entity" or shows blank space where curves should be, export curves as plain polylines (the `02` fixture is built to test this).
- Never trust units after opening an R12 file. Measure.
- Flattening replaces curves with short straight segments. A tighter tolerance means a smoother curve and more vertices. Pick a tolerance well below your machine's kerf or positioning accuracy.

## 3. Problems that look fine on screen but cut badly

| Problem | Fixture | What happens on the machine | How to fix at the source |
|---|---|---|---|
| **Open contour** that looks closed | `03` | Closed-shape features (fill, offset, inside/outside order) fail; the cut may not meet | Join the end nodes, or close the path; in your editor, snap the endpoints together |
| **Duplicate / overlapping lines** | `04` | The same line is cut two or three times: burn marks, widened kerf, wasted time | Union or combine shapes and break apart, then delete stacked duplicates; many laser programs have a "delete duplicates" function |
| **Dust segments** (tiny stray fragments) | `05` | Jerky motion, extra tiny cuts, closed-contour checks fail | Delete detached fragments; avoid auto-trace or boolean leftovers |
| **Live text** | `06` | Letters are missing from the exported DXF | Convert text to outlines / paths before export |
| **Wrong scale** | `01`, `01b` | Everything is 33.3% too big or 25% too small | See §1 |
| **Curves** | `02` | Blank spots or errors on controllers that cannot read splines | See §2 |
| **Unit mix-up** | `09` | Part is 25.4× too big or too small | Verify units after import |

## 4. How to use the files

1. Download the SVG you want to test.
2. Export it to DXF with your usual workflow (Inkscape, Illustrator, a script, an online converter).
3. Open the DXF in your CAM or laser software.
4. Compare with the header comment: size at the DPI you chose, closed or open, number of lines.
5. If something differs, open an issue with the software name and version, what you did, and the numbers you saw.

## 5. A local check you can use

If you want to look at an SVG before exporting it, [DXFPrep](https://dxfprep.com/) is a browser tool that converts SVG to DXF entirely on your own device (files are not uploaded). It lets you lock 96 DPI, 72 DPI or a real mm / inch size, shows open paths, overlapping cut lines and very short segments without changing your geometry, and exports plain polylines as DXF R12 or R2000. It has a free tier (one clean R2000 download per day); R12 and ZIP batches are paid. SVG and DXF only.

The fixtures in this repository work with any converter. They do not require DXFPrep.

*The author of this repository also makes DXFPrep.*

## Contributing

Pull requests are welcome for small, readable SVG files that reproduce a real problem. Please include: the scenario, the expected size at 96 and 72 DPI, and what a correct importer should report. No copyrighted artwork.

## License

CC0-1.0 — public domain dedication.
