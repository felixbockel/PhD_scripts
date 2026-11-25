# Research overview

This repository presents computational work associated with two medical-physics research themes:

1. **Penile bulb sparing and adaptive radiotherapy in prostate cancer**, including dose/contour processing and analysis of positioning and motion.
2. **Automated MRI quality assurance**, using an ACR phantom and MATLAB image-analysis scripts.

## Prostate radiotherapy research

The repository README describes patients with intermediate- and high-risk prostate cancer treated at University Hospital Erlangen between July 2015 and September 2016. The work considered penile bulb visibility on CT and MRI, dosimetric implications of CT- versus MRI-based contours, positioning uncertainty, prostate motion and adaptive radiotherapy.

The source README reports that dose accumulation from external radiotherapy and brachytherapy indicated a reduced risk of radiation-induced erectile dysfunction with MRI-based contours. It also reports that the clinical margins considered were sufficient to cover the investigated uncertainties. These are descriptions of the original study findings, not independent validation or general conclusions for other cohorts or techniques.

The adaptive workflow considered CBCT and fluoroscopic images during early treatment to assess relationships between fiducial markers, the endorectal balloon and anterior rectal wall. Where a major offset from planning CT was identified, the described process involved repeat planning CT, updated contours and an adapted plan. The README reports a reduction in systematic and random errors in left-right and superior-inferior directions.

## MRI quality assurance

The repository describes monthly MRI QA using an ACR phantom and a defined MR protocol. `matlab_mri_qa_main` is identified as the main script; other MATLAB scripts are described as supporting functions. Their names indicate image-centre detection, geometry, image profiles, filtering, low-contrast analysis, uniformity and signal-to-noise analysis.

## Research-software contribution

The scripts demonstrate a multi-language workflow: Bash for data transformation, R for dosimetric/DVH and motion analysis, and MATLAB for automated image and phantom analysis.

## Evidence boundaries

This overview is based on the repository README, visible file/folder names and limited inspection of representative scripts. It is not a re-analysis of clinical data, a complete audit of every script or independent verification of the scientific findings.
