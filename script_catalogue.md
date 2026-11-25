# Script catalogue

This catalogue groups visible repository entries by likely purpose. Groupings based on filenames are suggestions, not verified descriptions of every operation.

## Bash — data transformation

| Entry | Suggested grouping | Notes |
|---|---|---|
| `bash_analyse_dvh_kontur_shift` | Dose and contour processing | Sampled source indicates dose/contour transformation using external imaging tools and displacement input. Review paths and dependencies. |
| `bash_analyse_dvh_rect` | DVH / rectal structure workflow | Confirm exact operations from source. |
| `bash_analysis_marker_shifts` | Marker-shift data processing | Confirm inputs and outputs. |
| `bash_run_files_data_transform_analysis` | Data transformation / orchestration | Confirm execution order and external dependencies. |

## R — DVH and dosimetric analysis

| Entry | Suggested grouping |
|---|---|
| `r_script_analyse_cbct_dvh` | CBCT-related DVH analysis |
| `r_script_analyse_cbct_dvh_0shift` | CBCT DVH / zero-shift scenario; verify definition |
| `r_script_analyse_cbct_dvh_inter_intra` | DVH analysis involving inter-/intrafractional conditions |
| `r_script_iplan_dvh` | Treatment-planning DVH analysis |

## R — marker motion and reproducibility

| Entry | Suggested grouping |
|---|---|
| `r_script_analyse_marker_cbct_vs_xray` | CBCT versus X-ray marker analysis |
| `r_script_ifmm_marker_motion` | Interfractional marker-motion analysis; verify abbreviation |
| `r_script_interfrac_marker_motion` | Interfractional marker-motion analysis |
| `r_script_ifpp_reproducibility_cbct` | CBCT reproducibility analysis; verify abbreviation |

## MATLAB — MRI QA

The README identifies `matlab_mri_qa_main` as the main entry point and describes the other MATLAB scripts as functions called by it.

| Entry | Suggested functional area |
|---|---|
| `matlab_mri_qa_main` | Main MRI QA workflow |
| `matlab_mri_qa_func_find_img_centre` | Image-centre detection |
| `matlab_mri_qa_func_geometry` | Geometric analysis |
| `matlab_mri_qa_func_hcsr` | QA function; exact meaning to confirm |
| `matlab_mri_qa_func_hcsr_get_image_profile` | Image-profile extraction |
| `matlab_mri_qa_func_img_filter` | Image filtering |
| `matlab_mri_qa_func_lcod` | Low-contrast object analysis |
| `matlab_mri_qa_func_lcod_analyse_profile` | Low-contrast profile analysis |
| `matlab_mri_qa_func_lcod_fit_substract` | Profile fitting/subtraction; confirm operation |
| `matlab_mri_qa_func_piu_min_max_small_circle` | Percent image uniformity-related analysis |
| `matlab_mri_qa_func_protocol` | Protocol-related function |
| `matlab_mri_qa_func_psg` | QA function; exact meaning to confirm |
| `matlab_mri_qa_func_snr_test` | Signal-to-noise ratio test |
| `matlab_mri_qa_func_spa_segment_box_analysis` | Segmented box analysis; confirm metric |
| `matlab_mri_qa_func_sta` | QA function; exact meaning to confirm |

Before moving scripts into new folders, map relative paths, script calls, working-directory assumptions and external tool references. Add inputs, outputs, dependencies, execution commands and validation status to each entry.
