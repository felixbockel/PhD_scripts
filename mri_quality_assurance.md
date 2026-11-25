# Automated MRI quality assurance

The repository contains a MATLAB workflow for monthly MRI quality assurance using an ACR phantom. The README states that images were acquired using a specific MR protocol and analysed automatically.

The main entry point is `matlab_mri_qa_main`; the other MATLAB scripts are described as functions called by the main script.

Function names indicate components for image-centre detection, geometric analysis, image filtering, image-profile extraction/analysis, low-contrast object analysis, percent image uniformity, signal-to-noise ratio testing and phantom-specific analysis. These are filename-based descriptions; exact measurement definitions, acceptance criteria, calculations and output formats must be verified against the source and study protocol.

Recommended workflow documentation:
1. Image acquisition: scanner, coil, phantom, protocol and sequence parameters.
2. Input selection: image format, series selection and directory structure.
3. Pre-processing: filtering, cropping, masking, segmentation or normalisation, if used.
4. Measurement functions: purpose and calculation method for each metric.
5. Outputs: numerical results, plots, reports and intermediate data.
6. Quality controls: checks for missing slices, incorrect series, unexpected dimensions and invalid measurements.
7. Review: comparison with baseline or reference measurements.

Document MATLAB release, required toolboxes, image format/metadata, function dependencies, output definitions and units. This research code is not established as a clinically validated acceptance test, routine QA decision tool or medical device.
