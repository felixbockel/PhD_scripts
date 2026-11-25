# Software design and reproducibility

## Current design pattern

- **Bash:** data transformation and workflow execution.
- **R:** analysis of transformed radiotherapy research data.
- **MATLAB:** automated MRI phantom QA, with a main script calling supporting functions.

The scripts appear to have been developed for specific research tasks rather than as a general-purpose software package.

## Configuration and paths

A representative Bash script contains machine-specific path assumptions. Inspect every script for absolute paths, patient names/identifiers, hard-coded directories, current-working-directory assumptions and dependencies on locally installed applications. Prefer configuration files or command-line arguments. Keep sensitive paths outside the public repository.

## Dependencies

The complete dependency list is not established for every script. Record the operating system/shell, R and package versions, MATLAB release/toolboxes, external tools and versions, expected input formats and any environment variables or licence requirements.

## Reproducibility

Record the input dataset, script revision, parameters, software/package versions, generated outputs and quality-check results. Where patient-level data cannot be shared, use synthetic or appropriately de-identified examples.

Recommended improvements: validate expected files; check image dimensions and metadata; validate tabular columns and types; report excluded records; avoid overwriting source data; write run logs; create synthetic test cases; and compare calculations with independent reference cases.

This package does not claim that the original scripts have been fully tested, refactored or validated.
