# Development and AI-assisted development statement

VarXRD was developed as an independent extension of ThermoXRD, initiated and scientifically directed by Dr. Volodymyr Levytskyi (Institute of Experimental Physics, TU Bergakademie Freiberg). He defined the scientific requirements and functionality and conducted hands-on testing of preceding ThermoXRD versions on Windows and Linux/WSL2 Ubuntu. VarXRD has its own scope, version and documentation. On 25 December 2026, Dr. Volodymyr Levytskyi separately reported successful hands-on operation of VarXRD v1.0.1 on Windows and WSL2 Ubuntu, including shared ThermoXRD functionality.

OpenAI ChatGPT was used as an AI-assisted development tool to generate and iteratively modify Python source code, tests, documentation and original supporting assets; it is not listed as a human author. The author retains responsibility for scientific review, use, results and interpretation.

The common engine derives from ThermoXRD v1.7.0 and the generalized v1.8.0 development draft. The previous technical report is acknowledged at https://doi.org/10.13140/RG.2.2.31245.17120 (report DOI, not a software DOI). VarXRD has its own automated synthetic regression tests; all 71 passed. Native executable builds have not been independently validated. Application code was frozen after the author's confirmation and only documentation and packaging were finalized. A private dataset was used to verify the shared renamer; no original measurements are distributed.

See ACKNOWLEDGMENTS.md for scientific assistance and facilities. The original experimental data remain private.

After the above author test, a WSL export issue was reported for VarXRD v1.0.1; Windows worked correctly. VarXRD v1.0.2 uses an explicit export-format selector before the save dialog instead of a fixed PNG default. The patch has automated regression coverage; the author approved the corrective release on 25 December 2026.


On 26 December 2026 the author confirmed successful hands-on operation of VarXRD 1.0.3 on Windows and WSL2 Ubuntu. All 113 automated tests passed for the approved candidate. Current release changes are limited to release identifiers, documentation, synthetic illustrations and packaging; the approved core is unchanged. No independent native executable compilation was performed.
