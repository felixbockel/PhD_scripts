# Development roadmap

## Phase 1 — Public-release hygiene
- [ ] Search all files and commit history for patient names, identifiers and identifiable metadata.
- [ ] Remove clinical images, DICOM data, patient-level exports and identifiable screenshots unless explicitly authorised.
- [ ] Replace workstation paths with configurable settings.
- [ ] Check for credentials, private server names and internal network paths.
- [ ] Confirm ownership and redistribution permissions.

## Phase 2 — Navigation and documentation
- [ ] Replace the root README with the professional overview.
- [ ] Add a purpose statement to every script.
- [ ] Identify entry points and called scripts/functions.
- [ ] Document inputs, outputs, dependencies and execution steps.
- [ ] Clarify filename abbreviations.

## Phase 3 — Reproducibility
- [ ] Add verified R dependency information.
- [ ] Record MATLAB release and toolboxes.
- [ ] Document external tools and versions.
- [ ] Add safe synthetic fixtures and basic input validation.
- [ ] Separate configuration from analysis logic.

## Phase 4 — Code quality
- [ ] Refactor repeated path/file handling.
- [ ] Add useful error messages.
- [ ] Add tests for calculations that can be isolated from clinical data.
- [ ] Make output naming deterministic and avoid accidental overwrites.
- [ ] Review statistical methods and coordinate conventions against the research protocol.

## Phase 5 — Portfolio presentation
- [ ] Add a concise GitHub description and relevant topics.
- [ ] Add non-identifiable example outputs where permitted.
- [ ] Include selected technical contributions in the README.
- [ ] Link to public publications or thesis material where appropriate.

**Priority:** public-release hygiene first, followed by README and script-level documentation. Refactoring should follow once dependencies and script relationships are understood.
