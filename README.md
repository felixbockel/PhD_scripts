# Medical Physics Research & Analysis Software

A combined research and research-software portfolio covering prostate radiotherapy, image-guided radiotherapy analysis and automated MRI quality assurance.

This repository brings together scripts associated with a PhD project on **penile bulb sparing and adaptive radiotherapy in prostate cancer**, alongside MATLAB tools for automated monthly MRI QA using an ACR phantom.

## Technical portfolio

- **Bash:** research-data transformation, including dose and contour processing workflows.
- **R:** DVH analysis, marker motion, CBCT/X-ray comparisons, positioning uncertainty and reproducibility.
- **MATLAB:** automated MRI phantom image analysis and QA functions, orchestrated by `matlab_mri_qa_main`.

The repository communicates both the scientific questions addressed by the research and the computational workflows used to investigate them.

## Research areas

### Prostate radiotherapy
The repository README describes patients with intermediate/high-risk prostate cancer treated at University Hospital Erlangen between July 2015 and September 2016. The research considered CT- and MRI-based penile bulb contours, dose accumulation from external radiotherapy and brachytherapy, positioning uncertainty, prostate motion and adaptive radiotherapy.

### Automated MRI quality assurance
A MATLAB workflow analyses MRI images acquired using a defined protocol and an ACR phantom. The README identifies `matlab_mri_qa_main` as the main entry point, with supporting MATLAB functions.

## Workflow overview

```mermaid
flowchart TD
 A["Research imaging and treatment-planning data"] --> B["Bash data transformation"]
 B --> C["Prepared research datasets"]
 C --> D["R dosimetric and motion analysis"]
 D --> E["Research outputs and interpretation"]
 F["MRI images / ACR phantom protocol"] --> G["MATLAB main workflow"]
 G --> H["Image-analysis functions"]
 H --> I["MRI QA measurements"]
```

Editable diagram: [`diagrams/research_workflows.mmd`](diagrams/research_workflows.mmd).

## Documentation

- [Research overview](docs/research_overview.md)
- [Prostate radiotherapy](docs/prostate_radiotherapy.md)
- [Image-guided radiotherapy](docs/image_guided_radiotherapy.md)
- [Automated MRI QA](docs/mri_quality_assurance.md)
- [Script catalogue](docs/script_catalogue.md)
- [Software and reproducibility](docs/software_and_reproducibility.md)
- [Development roadmap](docs/development_roadmap.md)
- [Public repository review](PUBLIC_REPOSITORY_REVIEW.md)
- [Licence decision](LICENSE_CHOICE.md)

## Getting started

1. Read the research overview and script catalogue.
2. Inspect the selected script's comments, input/output paths and dependencies.
3. Confirm software versions, packages, external tools and expected data formats.
4. Test with synthetic or appropriately de-identified sample data.
5. Record script revision, parameters, software versions and outputs.

The exact dependencies and execution requirements must be confirmed from each script. This repository should not be assumed to be a turnkey package.

## Limitations and intended use

This is a research portfolio and collection of research scripts, not a validated clinical product or medical device. The documentation is based on the repository README, visible script names and limited inspection of representative source files; it is not a complete code audit. Independent review and validation are required before reuse, particularly in any clinical context.

No patient data or clinical images are included in this documentation package. Before public promotion, complete the privacy review in `PUBLIC_REPOSITORY_REVIEW.md`.

## Future improvements

- Document inputs, outputs, dependencies and execution steps for every entry point.
- Replace hard-coded local paths with configurable settings.
- Add verified R and MATLAB environment/dependency information.
- Add safe synthetic examples and tests for key calculations.
- Add input validation, logging and deterministic output handling.
- Add a licence only after confirming ownership and redistribution rights.

## Licence

No licence is included. Public visibility alone does not grant permission to reuse, modify or redistribute the original code. See `LICENSE_CHOICE.md`.
