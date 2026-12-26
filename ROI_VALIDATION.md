# Candidate 6 — ROI validation (26 December 2026)

- VarXRD: 106 automated regression tests passed (96 application tests and 10 Batch Renamer tests).
- Private experimental series: 17 original XY patterns, including eight measured scans in a closely spaced series interval. All eight were automatically marked in the data table; selecting three preserved all 17 upper heatmap measurements. The lower plots contained exactly the three selected measured curves. A simulated mouse drag translated the narrow ROI, preserved its size and refreshed file eligibility. The original source archive and pattern bytes were unchanged.
- 72 real-data export cases for VarXRD, all passed. The combined ThermoXRD/VarXRD run covered 108 cases: both overview cascade and overview waterfall, plus VarXRD standalone cascade and waterfall, six formats × three DPI values for each program/mode combination.
- All raster dimensions and DPI metadata, file signatures, vector page dimensions and renderability were checked; PDF selectable text, SVG editable text, TIFF compression and raster-boundary checks were also verified. EPS does not support partial transparency; the renderer may render transparent artists opaque.
- The previous candidate-5 validation matrix is retained separately as historical evidence.

## Maximum measured output sizes, across both applications and all tested plot modes

Fixed 180 × 120 mm, default lossless LZW RGB TIFF and lossless Flate EPS, 1.5 mm export border:

| Format | 150 DPI | 300 DPI | 600 DPI |
|---|---:|---:|---:|
| PNG | 131.6 kB | 317.2 kB | 736.3 kB |
| TIFF | 345.4 kB | 1,231.3 kB | 4,565.6 kB |
| SVG | 94.8 kB | 128.2 kB | 190.9 kB |
| PDF | 39.9 kB | 54.8 kB | 86.7 kB |
| EPS | 108.4 kB | 140.3 kB | 222.1 kB |
| JPG | 80.2 kB | 234.1 kB | 701.4 kB |

Largest output: 4,565,618 bytes (4.57 MB decimal; 4.35 MiB), 600 DPI overview waterfall TIFF. At 300 DPI the largest output was 1,231,292 bytes (1.23 MB), also TIFF. These are observed maxima, not software-imposed limits. File size depends on physical dimensions, DPI, compression, plot complexity and format; vector curves and text have no fixed DPI except embedded raster layers. Uncompressed RGB at 600 DPI and 180 × 120 mm would require approximately 36.1 MB of raw pixel data.

## Test environment and privacy

Linux headless Agg: Python 3.12.16, Matplotlib 3.10.8, NumPy 2.3.5, Pillow 13.0.0. Mouse events were simulated through Matplotlib and the table callbacks exercised with a Treeview model; native interactive Windows/WSL2 testing and native Windows executable compilation remain for the author. All private dataset bytes and private exported figures are excluded from the software archives. Only synthetic example data are distributed.


## Candidate 6 layout-only revision

- Two additional fixed-size standalone waterfall tests: complete visible content fits within the physical page, and trimming remains optional. Total: 108 automated application/renamer tests.
- Private experimental dataset, selected three measured curves: 30/30 actual export checks passed at 180 × 105 mm. PNG, TIFF, SVG, PDF, EPS and JPEG were verified at 150, 300 and 600 DPI for the default camera, plus two additional 300 DPI camera/title combinations. PDF/SVG/EPS physical page dimensions and raster dimensions/DPI were checked; the figures were rendered to check for clipping.
- Example measured content at default camera, no title: width coverage improved from 78.4% to 94.6%; height coverage from 81.3% to 95.9%. No new experimental data or generated experimental figures are included.
- The compact fixed-size layout applies to standalone waterfall exports with Fit 3D lower plot enabled and Trim margins disabled. Other plot modes and the ROI editor remain the TEST6 baseline. Extreme angles or a mismatched physical aspect ratio can still produce unused space.
- Headless Linux verification only; interactive Windows/WSL2 operation and native compilation have not been retested.

## TEST6 labels revision validation

109 automated tests passed, including independent X-axis title spacing, two camera angles, annotation placement, and custom labels in projects and SVG. 30 further private-data exports passed: PNG, TIFF, SVG, PDF, EPS and JPEG. The real scans are not distributed. Raster sizes and DPI and vector page dimensions were verified, with separate visual rendering checks; native Windows and interactive WSL2 remain untested.

Standalone tests include 180 × 105 mm at 150, 300 and 600 DPI and a rotated 300-DPI camera. Exact physical page dimensions were retained with trim disabled.

| View | DPI | File format | Size (bytes) |
|---|---:|---|---:|
| Heatmap + waterfall | 300 | PNG | 397,610 |
| Heatmap + waterfall | 300 | TIFF | 1,467,206 |
| Heatmap + waterfall | 300 | SVG | 188,230 |
| Heatmap + waterfall | 300 | PDF | 78,443 |
| Heatmap + waterfall | 300 | EPS | 195,601 |
| Heatmap + waterfall | 300 | JPG | 283,889 |
| Standalone | 150 | PNG | 165,870 |
| Standalone | 150 | TIFF | 160,222 |
| Standalone | 150 | SVG | 144,513 |
| Standalone | 150 | PDF | 64,293 |
| Standalone | 150 | EPS | 155,459 |
| Standalone | 150 | JPG | 69,259 |
| Standalone | 300 | PNG | 409,985 |
| Standalone | 300 | TIFF | 402,040 |
| Standalone | 300 | SVG | 144,513 |
| Standalone | 300 | PDF | 64,293 |
| Standalone | 300 | EPS | 155,459 |
| Standalone | 300 | JPG | 190,833 |
| Standalone | 600 | PNG | 979,457 |
| Standalone | 600 | TIFF | 1,059,326 |
| Standalone | 600 | SVG | 144,513 |
| Standalone | 600 | PDF | 64,293 |
| Standalone | 600 | EPS | 155,459 |
| Standalone | 600 | JPG | 543,617 |
| Standalone | 300 | PNG | 386,087 |
| Standalone | 300 | TIFF | 316,916 |
| Standalone | 300 | SVG | 100,903 |
| Standalone | 300 | PDF | 48,632 |
| Standalone | 300 | EPS | 115,468 |
| Standalone | 300 | JPG | 153,867 |

## TEST6 direct-connectors revision validation

110 automated tests passed, including direct projected connector endpoints at multiple camera angles, grid-off mode, resize/DPI changes and text clearance, independent X-axis title spacing and custom curve labels. 42 further private-data exports passed: PNG, TIFF, SVG, PDF, EPS and JPEG. The real scans are not distributed. Raster sizes and DPI and vector page dimensions were verified, with separate visual rendering checks; native Windows and interactive WSL2 remain untested.

Overview tests include 180 × 140 mm at 150, 300 and 600 DPI. Standalone tests include 180 × 105 mm at 150, 300 and 600 DPI and a rotated 300-DPI camera. Exact physical page dimensions were retained with trim disabled.

| View | DPI | File format | Size (bytes) |
|---|---:|---|---:|
| Heatmap + waterfall | 150 | PNG | 164,166 |
| Heatmap + waterfall | 150 | TIFF | 416,692 |
| Heatmap + waterfall | 150 | SVG | 156,685 |
| Heatmap + waterfall | 150 | PDF | 63,912 |
| Heatmap + waterfall | 150 | EPS | 162,724 |
| Heatmap + waterfall | 150 | JPG | 93,435 |
| Heatmap + waterfall | 300 | PNG | 391,363 |
| Heatmap + waterfall | 300 | TIFF | 1,461,712 |
| Heatmap + waterfall | 300 | SVG | 188,148 |
| Heatmap + waterfall | 300 | PDF | 78,402 |
| Heatmap + waterfall | 300 | EPS | 195,412 |
| Heatmap + waterfall | 300 | JPG | 283,211 |
| Heatmap + waterfall | 600 | PNG | 740,151 |
| Heatmap + waterfall | 600 | TIFF | 5,243,662 |
| Heatmap + waterfall | 600 | SVG | 224,135 |
| Heatmap + waterfall | 600 | PDF | 101,372 |
| Heatmap + waterfall | 600 | EPS | 262,500 |
| Heatmap + waterfall | 600 | JPG | 780,444 |
| Standalone | 150 | PNG | 165,899 |
| Standalone | 150 | TIFF | 160,288 |
| Standalone | 150 | SVG | 144,513 |
| Standalone | 150 | PDF | 64,292 |
| Standalone | 150 | EPS | 155,460 |
| Standalone | 150 | JPG | 69,270 |
| Standalone | 300 | PNG | 410,168 |
| Standalone | 300 | TIFF | 402,194 |
| Standalone | 300 | SVG | 144,513 |
| Standalone | 300 | PDF | 64,292 |
| Standalone | 300 | EPS | 155,460 |
| Standalone | 300 | JPG | 190,963 |
| Standalone | 600 | PNG | 979,638 |
| Standalone | 600 | TIFF | 1,060,200 |
| Standalone | 600 | SVG | 144,513 |
| Standalone | 600 | PDF | 64,292 |
| Standalone | 600 | EPS | 155,460 |
| Standalone | 600 | JPG | 543,592 |
| Standalone | 300 | PNG | 386,006 |
| Standalone | 300 | TIFF | 316,994 |
| Standalone | 300 | SVG | 100,903 |
| Standalone | 300 | PDF | 48,630 |
| Standalone | 300 | EPS | 115,468 |
| Standalone | 300 | JPG | 153,887 |

## TEST6 standalone-intensity-limits validation

113 automated tests passed. 36 actual-data exports at 180 × 105 mm, 150/300/600 DPI, all six formats, using manually limited standalone cascade and waterfall. Raw data and scientific matrix unchanged. Visual clips preserve exact line intersections and gaps; no artificial plateaus. Native Windows and interactive WSL2 remain untested.

| View | DPI | File format | Bytes |
|---|---:|---|---:|
| Waterfall only | 150 | PNG | 242,703 |
| Waterfall only | 150 | TIFF | 330,924 |
| Waterfall only | 150 | SVG | 226,225 |
| Waterfall only | 150 | PDF | 95,074 |
| Waterfall only | 150 | EPS | 231,546 |
| Waterfall only | 150 | JPG | 98,456 |
| Waterfall only | 300 | PNG | 587,429 |
| Waterfall only | 300 | TIFF | 804,820 |
| Waterfall only | 300 | SVG | 226,225 |
| Waterfall only | 300 | PDF | 95,074 |
| Waterfall only | 300 | EPS | 231,546 |
| Waterfall only | 300 | JPG | 293,072 |
| Waterfall only | 600 | PNG | 1,385,762 |
| Waterfall only | 600 | TIFF | 1,945,236 |
| Waterfall only | 600 | SVG | 226,225 |
| Waterfall only | 600 | PDF | 95,074 |
| Waterfall only | 600 | EPS | 231,546 |
| Waterfall only | 600 | JPG | 844,672 |
| Cascade only | 150 | PNG | 162,069 |
| Cascade only | 150 | TIFF | 205,892 |
| Cascade only | 150 | SVG | 238,177 |
| Cascade only | 150 | PDF | 101,157 |
| Cascade only | 150 | EPS | 247,606 |
| Cascade only | 150 | JPG | 89,450 |
| Cascade only | 300 | PNG | 381,259 |
| Cascade only | 300 | TIFF | 508,980 |
| Cascade only | 300 | SVG | 238,177 |
| Cascade only | 300 | PDF | 101,157 |
| Cascade only | 300 | EPS | 247,606 |
| Cascade only | 300 | JPG | 255,675 |
| Cascade only | 600 | PNG | 905,400 |
| Cascade only | 600 | TIFF | 1,242,080 |
| Cascade only | 600 | SVG | 238,177 |
| Cascade only | 600 | PDF | 101,157 |
| Cascade only | 600 | EPS | 247,606 |
| Cascade only | 600 | JPG | 718,677 |
