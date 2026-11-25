# Image-guided radiotherapy and motion analysis

The prostate radiotherapy research described in the repository includes patient setup and prostate-motion analysis using CBCT and fluoroscopic imaging.

The original README describes evaluation of relationships between fiducial markers, the endorectal balloon, anterior rectal wall and planning CT reference. The purpose was to understand setup relationships and how substantial offsets from planning CT could inform an adaptive process.

The described computational workflow uses Bash scripts to transform raw research data and R scripts to analyse the transformed data. R filenames indicate analysis of marker motion, CBCT versus X-ray marker comparisons, inter-/intrafractional motion and CBCT reproducibility.

For each analysis, document the imaging modality/time point, coordinate system and sign convention, anatomical or marker reference, shift calculations, grouping of repeated measurements, statistical definitions, missing-data handling, exclusion criteria and outputs. Do not infer coordinate conventions or statistical definitions from filenames.

The README describes repeat planning CT, updated contours and an adapted plan where a major offset was identified. It reports reduced systematic and random errors in left-right and superior-inferior directions. This does not establish that the same workflow is appropriate for other services or protocols.
