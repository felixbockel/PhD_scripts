# Public repository review — privacy, safety and release checklist

This repository concerns medical-physics research and may involve clinical imaging and treatment-planning data. Only material cleared for public release should be present.

## Finding from sampled source review

A sampled Bash workflow contains a machine-specific local path with a patient-identifying name. Do not reproduce that path in public documentation. Review the original script and remove or replace the identifying component before promoting the repository.

This is one observed example, not evidence that every script contains the same issue. A complete repository-wide scan remains necessary.

## Patient and clinical information
- [ ] Search filenames, contents, comments and commit history for patient names and identifiers.
- [ ] Check DICOM headers and image metadata, not only visible labels.
- [ ] Check screenshots, plots, exported tables and example files.
- [ ] Remove patient-level datasets unless public release is explicitly authorised.
- [ ] Confirm institutional and ethics requirements for research data and derived outputs.

## Local environment information
- [ ] Replace absolute workstation paths with configurable paths.
- [ ] Remove internal server names, usernames, network shares and private directory structures.
- [ ] Remove credentials, tokens, passwords and private keys.
- [ ] Check for hard-coded patient-specific paths and filenames.

## Git history

Deleting sensitive text in a new commit does not remove it from earlier commits. If sensitive information has already been committed, assess whether the repository should temporarily be made private, follow the relevant institutional process, remove the content from history using an appropriate procedure, rotate exposed credentials and consider forks/cached copies.

## Research integrity and clinical use
- [ ] Preserve study methods and parameter definitions accurately.
- [ ] Distinguish original study findings from general conclusions.
- [ ] Do not present research scripts as clinically validated software.
- [ ] Independently verify calculations and QA measurements before reuse.
- [ ] Confirm third-party software, data and code may be redistributed.

This is a targeted review checklist informed by limited inspection of the repository and a sampled script. It is not a complete privacy audit, security assessment, ethics review or institutional approval.
