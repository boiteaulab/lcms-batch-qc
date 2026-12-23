# LC-MS batch QC

A browser tool for quality control of a batch of LC-MS runs using internal standards. Drop in the
batch's Thermo Orbitrap `.raw` or mzML files, choose the standards that were spiked in, and get
per-run retention time, peak width, peak area and mass error, with outliers flagged, plots and
exportable reports.

Everything runs in your browser. Data files are read on your own computer and are never uploaded.

## Two ways to use it

**Online:** open https://boiteaulab.github.io/lcms-batch-qc/ in Chrome, Edge, Firefox or Safari.

**On your own computer:** download `index.html` from this repository (open the file, then use the
download button) and double-click it. It is a single file with nothing to install. It works
offline, except that the PDF report needs an internet connection the first time it is made (the
PDF library loads from cdnjs).

## How to use it

1. **Add files.** Drop a whole batch of `.raw` or `.mzML` files on the page, or press Choose files.
   Files of any size work: only the MS1 scans inside each standard's retention-time window are read.
   Not sure yet? Press *Load synthetic demo batch* to try it with made-up data.
2. **Choose the ionization mode** (positive or negative).
3. **Set up the internal standards.** Enter each standard's neutral formula and ion type, and the
   m/z is calculated for you, or type an m/z directly. Set a mass tolerance (± ppm) and a retention
   time window that contains the whole peak. Tick the standards that are in this batch. The page
   remembers your standards in this browser.
4. **Press Run QC.**

## What you get, for each standard and run

- **Peak RT and maximum intensity**, from the extracted ion chromatogram (EIC).
- **FWHM** (peak width at half maximum).
- **Peak area**, integrated over ±3σ of the peak, with σ measured separately on each side so
  tailing peaks are handled.
- **Observed m/z and mass error** (ppm).
- **Outlier flags** for RT, mass error and area, using the interquartile-range rule (k = 1.5 by
  default, adjustable).

Plots: overlaid EICs, box plots, trends over the run order (with blanks marked), total ion
chromatograms, and, when the `.raw` files recorded it, LC pump pressure over time. Drag a box
on any plot to zoom; double-click to reset. Click a run in a plot, legend or table to highlight it
everywhere.

Exports: a CSV table, an HTML report and a PDF report.

The full list of processing steps is shown at the bottom of the page.

## Run order and blanks

Runs are ordered by the acquisition time stored in each file by default; you can switch to the
injection number at the end of the file name (`…_12.raw`) or the order the files were added.
Files whose names contain a chosen text (for example `blank`) are treated as blanks; they can be
left out of the outlier statistics.

## Supported files

- Thermo `.raw` files, format versions 57–66 (LTQ-FT, Orbitrap, Q Exactive, Exploris, Orbitrap
  IQ-X and other Tribrid instruments).
- mzML files with centroided spectra (zlib-compressed or uncompressed).

## Credits

Developed by the Boiteau lab (University of Minnesota). Thermo RAW parsing follows the OpenTFRaw
format specification (Apache-2.0, https://github.com/Sigilweaver/OpenTFRaw).
