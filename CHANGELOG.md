# 1.0.3 — stable (2026-12-26)

- Resizable lower panels and automatic intensity scaling for individual patterns; adjustable manual intensity bounds and reset camera. Mouse-resizable ROI selection automatically highlights eligible files while manually selected subsets control lower cascade/waterfall curves independently. Direct tracking lines attach to projected 3D geometry with text clearance. Curve labels can use temperature, filename or custom text and mathematical notation. Independent X-axis title spacing and improved rotated tick/title positioning. Standalone cascade/waterfall intensity limits and Lock current limits work independently of the series range; 3D traces are visually clipped at manual limits. Fixed-size standalone waterfall exports fill the selected page without cropping when trim is disabled.
- Author confirmed Windows and WSL2 Ubuntu operation. 113 automated tests passed.

## Development history

# 1.0.3 — test candidate 6 standalone-intensity-limits revision

- Apply manual intensity bounds and Lock current limits in Cascade only and Waterfall only; standalone 3D traces are geometrically clipped within manual bounds without modifying original data.

- Direct waterfall connectors track rendered axis/grid vertices and avoid text; the default X-axis title clearance is now 5 pt.

- UI-only cleanup: removed Edit box and Move box buttons and updated ROI guidance. Resizing, selection, data processing and export behavior remain unchanged.

- Independent adjustable 3D X-title clearance from projected tick labels, including on rotation and export.
- Optional direct curve labels (automatic series value, filename or custom text), endpoint, size, spacing and label stride. Custom text is independent of sample/series metadata and stored in projects.

- Standalone waterfall fixed-size export: uniformly enlarge and center the measured projection and all tick/title extents; preserve actual page dimensions, selected curves, camera and font size. Trim margins remains optional; the TEST6 ROI editor is unchanged.
- ROI membership automatically highlights all eligible measured files; persistent pale-blue row marks distinguish ROI membership from the manually highlighted subset. Selection does not change the overview heatmap.
- Three new regression tests per application for selection, reordering/restoration and narrow-box movement.
- Projected tick-label spacing and collision avoidance: retain chemical formulas, stagger crowded labels, and omit only crowded numerical labels when necessary.
- Optional manual curve selection from highlighted file-table rows in ROI cascade/waterfall; overview remains unchanged, selection is included in exported figures and projects.
- Existing ROI rectangles can be resized at their corners/edges or moved with the mouse; edit handles persist across overview redraws and are excluded from exports.
- Standalone waterfall fits the rectangular canvas with reduced margins.
- Waterfall titles follow their projected axes, with measured tick-label clearance shared by preview and export. Optional 3D title gap in points. Long title wrapping; independent series/intensity titles; decimal X/series tick formatting.
- Standalone Pattern mode uses visible-range Y-axis autoscaling and the same manual intensity locks as linked patterns. Toolbar navigation refits Y after changing the visible range.
- One-click Reset 3D view: restore the default camera without altering ROI, axis limits or panel sizing.
- Responsive lower 3D panel fitting; optional previous square projection.
- Visible-range intensity autoscaling for linked/ROI patterns, including uncertainties.
- Manual lower intensity bounds and lock/auto-scale actions for pattern, cascade and waterfall.
- Project/preset persistence and new regression tests.

# Release notes

## 1.0.2 — stable source release

- WSL/Linux file-dialog PNG default workaround: explicit format choice precedes the filename dialog on all platforms.
- Selected format specifies file extension and encoder; mismatch and overwrite confirmation, correct format in status bar.
- Added six automated regression tests, including signature verification for six file types. The author approved the corrected release on 25 December 2026.

## 1.0.1 — stable source release (25 December 2026)

- Default export resolution 300 DPI; quick DPI presets and custom DPI retained.
- TIFF LZW/Deflate/raw/JPEG options, RGB/RGBA/grayscale modes, pre-export raw size estimate and actual output size.
- EPS lossless Flate/ASCII85 compression of embedded raster data; vector elements unchanged. Standard uncompressed EPS remains available.
- Prior project/preset DPI is preserved. New compression regression tests and updated manuals.
- Author reported successful hands-on operation on Windows and WSL2 Ubuntu, including shared ThermoXRD functionality. All 71 automated tests passed; lossless TIFF and EPS pixel preservation verified on synthetic heatmaps. Native executable builds are not independently validated.
- Application code frozen at the tested v1.0.1 revision; only documentation and release packaging were finalized afterwards.

## VarXRD 1.0.0 — first independent test build (not yet published)

- Derived from ThermoXRD’s temperature-dependent visualization engine; independent application title, version, original icon, Windows and Linux launch/build identities, documentation and citation metadata.
- Generalized coordinates: temperature, pressure (GPa), arbitrary numeric property, categorical sample label and measurement index.
- Standalone offset cascade and 3D waterfall with editable labels, titles and vector export, plus shared heatmap, ROI, linked pattern and mixed-wavelength features.
- Sortable measurement table and Batch Renamer with exact-filename matching, retained numeric ID mode, presets, contextual help, preview and byte-preserving copies.
- Writes .vxrd projects; opens legacy ThermoXRD projects, including the combined development draft; preserves original bytes.
- Automated tests are included. Manual VarXRD testing was pending at v1.0.0; the author subsequently reported successful operation of v1.0.1 on both platforms.
