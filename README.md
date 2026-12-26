# VarXRD

Variable-dependent powder X-ray diffraction visualization and publication-quality scientific figures for Windows and Linux/WSL2.

**Author:** Dr. Volodymyr Levytskyi, Institute of Experimental Physics, TU Bergakademie Freiberg, Germany ([ORCID](https://orcid.org/0000-0003-0874-8833)).

## Stable version 1.0.3 — 26 December 2026

Download the full source distribution from [Releases](https://github.com/Levytskyi2026/VarXRD/releases). An identical Windows source ZIP is also retained in this repository. Extract it before running or editing the program. For Linux/WSL2, use the [TAR.GZ source distribution](VarXRD_v1.0.3_Stable_Linux_WSL2_Source.tar.gz). Both include the application source, synthetic examples, tests, icons, Batch Renamer, installation and executable build scripts, and detailed documentation. No precompiled native executables are supplied.

- [Source distribution (ZIP)](VarXRD_v1.0.3_Stable_Windows_Source.zip)
- [Release notes](RELEASE_NOTES.md) · [Scientific manual](SCIENTIFIC_MANUAL.md) · [Linux/WSL2 instructions](README_WSL2.md)
- [Software note with DOI](VarXRD_v1.0.3_Software_Note.pdf) · [SHA-256 checksums](VarXRD_v1.0.3_Stable_SHA256.txt)
- [Test results](TEST_RESULTS_v1.0.3.txt) · [Changelog](CHANGELOG.md)

VarXRD supports numerical series (e.g. temperature, pressure, composition or time) and categorical series (e.g. samples or compounds), sortable editable metadata, heatmaps, linked diffraction patterns, standalone cascade and waterfall views, mixed-wavelength conversion, flexible scientific formatting, and configurable publication exports.

The author confirmed Windows and WSL2 Ubuntu operation for the stable release on 26 December 2026. 113 automated tests passed. Only synthetic examples are included; experimental data remain private.

## Citation and acknowledgments

Levytskyi, V. (2026). *VarXRD* (version 1.0.3) [Computer software]. [Citation metadata](CITATION.cff).

### Related technical report

Levytskyi, V. (2026). *VarXRD: An open-source tool for multidimensional visualization and comparative presentation of powder X-ray diffraction series* (v1.0.3). Technical report, December 2026. [DOI: 10.13140/RG.2.2.32791.82086](https://doi.org/10.13140/RG.2.2.32791.82086). The DOI identifies the technical report, not a software DOI.

VarXRD builds on the original [ThermoXRD](https://github.com/Levytskyi2026/ThermoXRD) software, which remains a separate temperature-focused project. The original ThermoXRD technical report is referenced in the citation metadata; its DOI is not a VarXRD DOI.

[MIT license](LICENSE) · [AI-assisted development](DEVELOPMENT.md) · [Acknowledgments](ACKNOWLEDGMENTS.md) · [Data notice](DATA_NOTICE.md).

## Latest improvements

**Stable release 1.0.3 (26 December 2026).** The author confirmed successful hands-on operation on Windows and Ubuntu/WSL2. Resizable lower panels and automatic intensity scaling for individual patterns; adjustable manual intensity bounds and reset camera. Mouse-resizable ROI selection automatically highlights eligible files while manually selected subsets control lower cascade/waterfall curves independently. Direct tracking lines attach to projected 3D geometry with text clearance. Curve labels can use temperature, filename or custom text and mathematical notation. Independent X-axis title spacing and improved rotated tick/title positioning. Standalone cascade/waterfall intensity limits and Lock current limits work independently of the series range; 3D traces are visually clipped at manual limits. Fixed-size standalone waterfall exports fill the selected page without cropping when trim is disabled. 113 automated tests passed; see [test results](TEST_RESULTS_v1.0.3.txt), [updated workflow](LOWER_PANEL_UPDATE.md) and [validation](ROI_VALIDATION.md). Historical candidate validation is retained in EXTENDED_VALIDATION.md.
