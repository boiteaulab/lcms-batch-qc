# LC-MS batch QC

`index.html` is the whole tool: page, plots and the Thermo .raw / mzML reader in one file.
It runs entirely in the visitor's browser; data files are never uploaded anywhere.

**Use it:** https://boiteaulab.github.io/lcms-batch-qc/

## What it does

Drop a batch of Thermo Orbitrap `.raw` (format versions 57–66) or mzML files, choose the
ionization mode and internal standards, and run QC. For each run and standard it reports:

- **Peak RT and max intensity**: highest point of the extracted ion chromatogram (EIC: summed
  MS1 centroid intensity within ±ppm of the standard's m/z, inside its RT window).
- **FWHM**: distance between the half-maximum crossings on either side of the apex, found by
  walking out from the apex to the first scan below half maximum and interpolating linearly
  between scans.
- **Peak area**: trapezoid rule (intensity·s) from apex − 3σ(left) to apex + 3σ(right), where
  each side's σ = half width at half maximum / 1.1774.
- **Observed m/z and mass error (ppm)**: most intense centroid within ±ppm in the apex scan.
- **Outlier flags**: values outside Q1 − k·IQR / Q3 + k·IQR (default k = 1.5) for RT, mass
  error and area separately.

Views: overlaid EICs, results table, box plots, run-order trend plots with blanks marked, and
overlaid total ion chromatograms. Export as CSV, HTML report or PDF report (the PDF library,
jsPDF 2.5.2, loads from cdnjs on first use and needs an internet connection).

## Lab defaults

Internal standards are set by formula and ion type; m/z is calculated from exact masses.

| Mode | Standard | Formula | Ion | m/z | RT window |
|---|---|---|---|---|---|
| Positive | D2-biotin (on) | C10H14D2N2O3S | [M+H]+ | 247.10799 | 5–15 min |
| Positive | Vitamin B12 (off) | C63H88CoN14O14P | [M+2H]2+ | 678.29098 | 5–15 min |
| Negative | D2-biotin (on) | C10H14D2N2O3S | [M−H]− | 245.09344 | 5–15 min |
| Negative | Vitamin B12 (off) | C63H88CoN14O14P | [M−H]− | 1353.56012 | 5–15 min |

Run order comes from the number at the end of the file name (`…_44.raw`) by default; blanks are
files whose name contains `qH2O`. Both can be changed in the page.

## Updating

Upload a new `index.html` to this repository; GitHub Pages publishes it within about a minute.

Thermo RAW parsing follows the OpenTFRaw format specification (Apache-2.0,
https://github.com/Sigilweaver/OpenTFRaw).
