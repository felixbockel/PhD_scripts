# Prostate radiotherapy research

The PhD research described in the repository concerns penile bulb sparing and adaptive radiotherapy for prostate cancer. The README describes a cohort of intermediate- and high-risk patients treated at University Hospital Erlangen between July 2015 and September 2016.

Research themes include:
- MRI-based versus CT-based delineation of the penile bulb;
- dosimetric implications of the contours;
- positioning uncertainty and prostate motion affecting the clinical PTV;
- use of early-treatment imaging to inform an adaptive process.

The repository includes Bash and R scripts associated with dose/contour processing and DVH analysis. The README describes Bash as the data-transformation stage and R as the analysis stage. Script names suggest workflows involving contour shifts, rectal structures, CBCT-related DVH analysis and treatment-planning DVHs. Exact inputs, dose conventions, transformations and outputs must be confirmed from each script.

The research description also discusses fiducial markers, the endorectal balloon and anterior rectal wall as observed using CBCT and fluoroscopic images. R filenames indicate analysis of inter-/intrafractional marker motion, CBCT/X-ray comparisons and CBCT reproducibility.

The original README reports reduced risk of radiation-induced erectile dysfunction in its dose-accumulation analysis using MRI-based contours, margins sufficient for the uncertainties investigated, and reduced systematic/random errors in left-right and superior-inferior directions following the adaptive process. These findings should not be generalised beyond the original study without further evidence.

For each script, document the research question, input files, expected columns/metadata, processing steps, adjustable parameters, outputs, dependencies, data-quality checks and limitations.
