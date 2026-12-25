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
