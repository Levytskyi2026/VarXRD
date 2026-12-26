# VarXRD scientific manual

## Import and metadata

Use Import files/folder or the synthetic examples. Files may contain two numeric columns (2θ, intensity) or three (2θ, intensity, reported intensity uncertainty), whitespace/comma/semicolon separators, common leading headers and decimal-point scientific notation. GDF supports the tested G670 text layout: angle start/end/step immediately before the scan-settings line, control lines 3 and 1, one intensity per line; PRO supports start/step first, whitespace-separated intensities, terminal E. Other vendor variants are not verified. Unsupported formats fail rather than guess. GDF/PRO uncertainties are unavailable (NaN). Equivalent same-stem profiles are not duplicated.

Temperature may be read from explicit filename suffixes such as 25K_synthetic.xy or Sample_-20C.dat. Assign missing absolute temperature and K/C in Data. Use Ctrl+A or Select all for bulk metadata changes. Click a heatmap row to select and reveal the corresponding measured file; interpolated rows select the nearest actual pattern. A lone unassigned profile can be viewed in Pattern mode. Never assume room temperature or wavelength. The program prompts for missing or incompatible wavelength metadata and for missing temperature in Temperature coordinate mode. Non-temperature modes do not require temperatures. Different instruments require a common coordinate, not original 2θ.

## Coordinates and numerical policy

K = °C + 273.15; Q = 4π sin(θ)/λ; d = 2π/Q; converted 2θ = 2 asin(Q λref / 4π). Impossible angular conversions are masked; d=∞ is omitted. No Lorentz/polarization, absorption, instrument broadening or flux corrections are performed. Normalization (raw, peak maximum or trapezoidal area in the displayed coordinate) does not make different instruments quantitatively equivalent. Multipliers apply after normalization.

Matching grids are kept exactly at default resolution. Different grids are resampled linearly on a uniform union grid; no extrapolation beyond each measured x range. Internal gaps represented by NaNs remain masked, but large gaps between consecutive finite x points are linearly bridged. Set a custom grid point count for finer/coarser data. Temperature mode sorts by absolute temperature; pressure and custom property modes sort by their numerical values; measured bands have midpoint boundaries, and do not signify extra measurements. Interpolation along the selected numeric property is off by default. When enabled, it is linear, preserves measured rows, and can blank separations exceeding Max gap. Repeated numerical coordinates require measurement-index or sample-label mode, preserving the current table order and heating/cooling scans. No averaging of repeated scans.

Log scale masks nonpositive values; square root masks negative values. These choices do not change raw data. Raw source bytes are retained in projects; processed exports are separate files. Uncertainty bands scale with the intensity multiplier/normalization denominator; uncertainty in the denominator is not propagated. Matrix export does not interpolate uncertainty.

## Series coordinate and table ordering (v1.0.1)

Data headings toggle ascending/descending; numeric temperatures are sorted in absolute Kelvin regardless of stored units. Missing values are last. Name and label sorts use natural numeric chunks. Horizontal scrolling reveals Pressure, Custom and Sample label columns. Table ordering also sets the order for Measurement rows and Sample labels; use Move up/down for manual ordering. Temperature, Pressure and Custom property plots always use increasing physical coordinates, regardless of table sort: reversing the table does not reverse a physical axis.

| Axes → Y coordinate | Data → Edit selected | Rows |
|---|---|---|
| Temperature | Temperature and K/C | Physical temperature (select display K/C) |
| Pressure | Pressure (GPa) | Physical pressure; enter values in GPa |
| Custom property | Custom value; set name/unit in Axes | Single arbitrary numerical variable; e.g., time in seconds, concentration in mol %, magnetic field in T |
| Sample labels | Optional Sample label | Equally spaced categorical rows, ordered by table; filename stem as fallback |
| Measurement rows | None required | Equally spaced row index; temperature displayed if available |

Pressure is stored in GPa; unit conversions for pressure or arbitrary variables are not automatic. Convert manually before entry or use Custom property with the chosen consistent unit. The custom property has one numeric field per scan, not a multi-variable database. Entering sample labels does not change original names or bytes. The Data metadata dialog supports individual or bulk edits (blank means unchanged in multi-selection). Old project files get blank values for the newly added fields; projects created here store these fields and the selected view and property. VarXRD opens legacy ThermoXRD .txrd projects and writes new .vxrd projects. ThermoXRD rejects advanced VarXRD projects; save a separate copy. No extra sample-temperature observations are inferred.

Numeric property rows require finite values and cannot repeat; missing values are identified by filename and must be assigned or excluded. Changing Y coordinate resets the Y range; categorical modes disable interpolation. Numeric interpolation uses measured rows only as anchors, masks excessive gaps and never invents uncertainty. Categorical rows are spaced by index, not physical distance or composition. For categorical labels use the sample-name axis, not an interpolation of chemical identity. The matrix CSV records numerical row coordinates (index for categorical modes); original sample labels are retained in the project.

## Visualization

- Palette: move intensity boundary sliders or enter precise values; choose a visual gradient or custom multiple stops using native color chooser and HEX/RGB, endpoint colors, under/over/missing colors, reversal and discrete colors.
- Grid: independently style horizontal/vertical major/minor lines, spacing, origin, width, opacity and style. Format text, frame and ticks; use scientific intensity styles.
- Marks: reference lines, regions and annotations. Coordinates use current units. Review them after conversion; they are not transformed automatically.
- View modes: heatmap; heatmap + selected pattern with shared X-axis and uncertainty; overview plus ROI detail, ROI pattern, offset cascade or waterfall; pattern alone; Cascade only and Waterfall only. Draw box selects X and series-coordinate bounds, Select X range selects horizontal range, Clear range resets. Disable pan/zoom before ROI selection.
- Tracking lines denote the magnified region. Lower panel: scroll wheel over the plot to resize by five percentage points, 25–75%; Reset panel size restores automatic split. Axes > Panel layout permits exact percentage. Waterfall: measured native X coordinates, measured numeric property (or categorical/index coordinate), intensity. Offset cascade uses successive offsets, not a physical temperature axis. No uncertainty bands in cascade/waterfall; use individual patterns. Marks controls width factor, viewing angles, projection, stride and editable waterfall title (blank by default), editable cascade title and intensity-axis title. Camera rotation is saved; ordinary toolbar pan/zoom is not copied into export. Use explicit Axes limits for reproducible figures.

### Standalone cascade / waterfall for a compound series

1. Import all profiles, choose a common diffraction axis if wavelengths differ, then choose Sample labels in Axes. You can also use Pressure or Custom property for a numeric coordinate.
2. In Data, edit each Sample label using ordinary text or MathText (e.g., `LaRhC$_2$`, `CeRhC$_2$`). Select the order with a sortable heading or Move up/down. The same custom label can also annotate curves in a numeric 2D cascade.
3. Choose Cascade only for successive intensity offsets (not physical intensity changes); choose Waterfall only for 3D diffraction coordinate, series coordinate and intensity.
4. Use Marks to change the offset (% of shared intensity span), Every Nth scan (stride), line colors/width, 3D width, elevation/azimuth/roll, projection, grid and plot title. Text → X/Y-axis title controls the diffraction and 3D series titles; Marks → Intensity axis title overrides the cascade/waterfall intensity title. Sample ticks use assigned labels when categorical. Very long or numerous labels can overlap; reduce font size, use stride or export wider figures. The cascade automatically skips some curve labels for large series.
5. Axes: enter xmin/xmax and optional ymin/ymax (numeric series coordinate or row index) to select a reproducible range. The mouse Draw box tool needs a heatmap; standalone plots use explicit ranges or toolbar zoom for temporary exploration. Heatmap annotations and connectors apply to heatmaps, not standalone views. The standalone figure has no colorbar and no heatmap, and exports lines/axes as vectors in SVG/PDF. Export the same view as PNG/TIFF/SVG/PDF/EPS/JPEG.

## Mathematical notation (LaTeX-style MathText)

Enter literal text below in the title, axis/colorbar labels or annotations. Dollar signs delimit math. This is Matplotlib MathText, not a full TeX engine; no separate LaTeX installation is required.

| Intended notation | Text to enter |
|---|---|
| LaRhC₂ | `LaRhC$_2$` |
| La₁₋ₓSrₓ | `La$_{1-x}$Sr$_x$` |
| Q (Å⁻¹) | `Q ($\mathrm{\AA}^{-1}$)` |
| d (Å) | `d ($\mathrm{\AA}$)` |
| 10⁵ | `$10^5$` |
| T with subscript c | `T$_c$` |
| Cu Kα₁ | `Cu K$\alpha_1$` |
| 2θ (°) | `$2\theta$ (°)` |
| λ = 0.61996 Å | `$\lambda = 0.61996\,\mathrm{\AA}$` |

For multi-character subscripts and superscripts use `_{}` and `^{}`. Font fallbacks are used when the requested font is missing; MathText glyphs may differ in style from surrounding ordinary text. No proprietary font is included.

## Export and project storage

Configure physical width/height and DPI, then Save image. Choose the desired format in the first dialog and the filename in the second. If a native save dialog supplies an incorrect suffix, confirm the corrected filename and (if necessary) replacement of the actual target. The status bar reports the resulting format, filename and size. New projects default to 300 DPI; the 150/300/600/1200 buttons offer quick presets and any valid custom DPI (72–2400) can be entered. Existing projects and presets retain their saved DPI; click 300 to change it. PNG/TIFF/SVG/PDF/EPS/JPEG supported. The heatmap is rasterized in vector exports; ordinary axes and text remain vector. SVG preserves ordinary editable text, which requires the relevant font on the target system; PDF and EPS embed supported subsets. EPS cannot represent partial opacity; JPEG cannot be transparent. Border is adjustable in millimetres. Trim off preserves dimensions; trim on changes them intentionally. Export checks measured text bounds and reports impossibly small layouts. Compact 3D plots use reduced tick density; for large fonts or extreme camera angles use taller figures. Inspect final exports. Preserve unmodified original bytes in project files or export processed numerical data separately. Presets store reusable visualization preferences, not experimental coordinate limits and annotations.

### Compact TIFF and EPS export

- **TIFF:** LZW (default) and Deflate (ZIP) preserve all pixel values at the chosen color mode and DPI. RGB (default) has three 8-bit channels; RGBA has four and supports transparency; Grayscale uses one channel and intentionally discards color. For transparency, select RGBA and enable Transparent. JPEG (lossy, quality 95) is optional for RGB/grayscale only; it is not appropriate for figures requiring exact pixel preservation. Uncompressed is available for compatibility.
- **EPS:** Lossless (Flate) is the default. It compresses the embedded RGB raster streams using PostScript Level 3 Flate/ASCII85 filters, without changing vector text, lines, fonts or the original image payload. A vector-only EPS has little or no benefit; EPS does not support partial alpha. Standard (uncompressed) mode is available for software that cannot import the compressed EPS or if Matplotlib changes its raster encoding. PNG, PDF, SVG and JPEG export remain available.
- TIFF previews estimate raw pixel payload before encoding. The EPS preview gives a full-canvas RGB equivalent (not an estimate of the actual EPS size); EPS vector paths, fonts, and actual raster coverage vary. Trim margins can alter the final dimensions. A confirmation summarizes the settings before TIFF/EPS output; the status bar reports actual saved size in decimal MB for every image format.
- TIFF compression and EPS raster compression do not alter original diffraction data. Older projects or style presets with no compression fields use the new compression defaults. Review figures and journal requirements before submission. No external Ghostscript installation is required for export; Ghostscript was used only for validation.


## Limitations

This is scientific visualization software, not a certified quantitative diffraction analysis or refinement tool. No automated peak tracking, phase identification, uncertainty propagation through grid interpolation or instrument corrections are implemented. Text styling includes font, size, color, weight, italic, rotation and MathText but not underline, arbitrary background borders, or fully independent tick label axis styles. Annotations use numeric positioning. Very large datasets and high-DPI exports can be slow. Native compiled builds and all OS/font/driver combinations are not independently validated; check output and preserve original data.


## Lower-panel fitting in the test update

See [LOWER_PANEL_UPDATE.md](LOWER_PANEL_UPDATE.md) for scientific interpretation, autoscaling, locking and export instructions.


## Changes in stable 1.0.3

Resizable lower panels and automatic intensity scaling for individual patterns; adjustable manual intensity bounds and reset camera. Mouse-resizable ROI selection automatically highlights eligible files while manually selected subsets control lower cascade/waterfall curves independently. Direct tracking lines attach to projected 3D geometry with text clearance. Curve labels can use temperature, filename or custom text and mathematical notation. Independent X-axis title spacing and improved rotated tick/title positioning. Standalone cascade/waterfall intensity limits and Lock current limits work independently of the series range; 3D traces are visually clipped at manual limits. Fixed-size standalone waterfall exports fill the selected page without cropping when trim is disabled.

See [LOWER_PANEL_UPDATE.md](LOWER_PANEL_UPDATE.md) for precise controls, ROI selection, curve labels, connectors, intensity bounds and exact-size export.
