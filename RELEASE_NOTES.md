# VarXRD v1.0.2 — Stable source release

VarXRD is an independent open-source desktop application for visualization and comparative presentation of powder X-ray diffraction (PXRD) series. It builds on the original ThermoXRD temperature-visualization engine and extends it to pressure, arbitrary numerical properties, sample categories and standalone comparative plots.

## Scientific features

- Temperature, pressure (GPa), custom numeric coordinates with names and units, sample labels and measurement-index axes.
- Sortable metadata table, per-pattern sample names, standalone offset cascades and three-axis waterfalls.
- Heatmaps, selected regions, individual patterns with reported uncertainties, customizable palettes and major/minor grids, scientific annotations, mixed-wavelength coordinate conversion, masking, normalization and interpolation.
- Batch Renamer with exact filename and numeric-ID/regular-expression matching, presets, preview, unit confirmation and original-byte-preserving copies.
- 300 DPI default export; lossless LZW or Deflate TIFF, lossless compressed EPS raster data, vector curves and axes, custom size and DPI, output-size information, PNG, SVG, PDF and JPEG exports, numerical exports and style presets.
- Independent .vxrd projects, with import of existing ThermoXRD .txrd projects. The source files are preserved.

## Export format fix

Choose the file format before the native filename dialog. The selected format dictates the extension and encoder; correction of an incorrect extension requires confirmation. This addresses the VarXRD WSL PNG-default issue while preserving Windows compatibility.

## Verification

On 25 December 2026 Dr. Volodymyr Levytskyi reported successful hands-on operation of VarXRD v1.0.1 on Windows and WSL2 Ubuntu, including functionality shared with ThermoXRD. All 77 automated tests passed for the corrective patch, including generalized coordinates, standalone plots and renaming. Lossless TIFF pixel preservation and pixel-identical EPS rendering in Ghostscript at 300 DPI were verified on synthetic datasets. The previous author-tested version is retained; the author approved the corrective patch on 25 December 2026.

This release provides Python source, launchers, local executable build scripts, documentation, tests, synthetic examples and the Batch Renamer. No precompiled or signed executable is included. Native executable compilation has not been independently validated.

## Installation

- Windows: extract the Windows source ZIP and run `Install_and_Run.bat`. See README.md for requirements and optional local executable compilation.
- Linux/WSL2 Ubuntu: extract the Linux source TAR.GZ and follow README_WSL2.md. Use `bash install.sh` and `bash launch.sh`.

Older projects retain their saved export DPI. Set 300 DPI in the Export tab if desired.

## Attribution and data

Author: Dr. Volodymyr Levytskyi, Institut für Experimentelle Physik, TU Bergakademie Freiberg, Germany. ORCID: https://orcid.org/0000-0003-0874-8833. MIT license. OpenAI ChatGPT was used as an AI-assisted development tool; see DEVELOPMENT.md and ACKNOWLEDGMENTS.md. All distributed examples and illustrations are synthetic, with no private experimental data.

The independent VarXRD software technical report accompanies this version. The previously published ThermoXRD report DOI (10.13140/RG.2.2.31245.17120) identifies that earlier report, not this software or VarXRD report. No VarXRD DOI is assigned here.
