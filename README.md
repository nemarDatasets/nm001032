[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001032-blue)](https://doi.org/10.82901/nemar.nm001032)

# Parenting stress is associated with greater stimulus-oriented brain synchrony in father-child dyads

BIDS-formatted FNIRS dataset prepared for open release on NEMAR under **CC-BY-NC-4.0**.


## Citation and contact

Esposito, Gianluca, Azhari, Atiqah. "Parenting stress is associated with greater stimulus-oriented brain synchrony in father-child dyads". https://researchdata.ntu.edu.sg/citation?persistentId=doi:10.21979/N9/PFHB88. This deposit is a signal-identical BIDS conversion of that release.

## Source & Attribution

- **Source URL:** https://researchdata.ntu.edu.sg/citation?persistentId=doi:10.21979/N9/PFHB88
- **Source DOI:** 10.21979/N9/PFHB88 (version 1.3)
- **License:** CC-BY-NC-4.0

## Ethics Approval

> All procedures were abided by relevant guidelines and were approved by the Institutional Review Board of Nanyang Technological University (IRB NTU-IRB-2018-06-016). (exa_primary:https://doi.org/10.1101/2020.10.30.361592)

## Overlap, identical recordings and missing values (checked 2026-11-28)
- Shared recordings with NEMAR dataset nm000887 (DR-NTU 10.21979/N9/35DNCW ('Dataset of parent-child hyperscanning fNIRS recordings', 2022)): 107 of the 115 fNIRS recordings in this dataset hold the same data values as 57 recordings of nm000887 (compared over all files by hashing the stored time series, 2026-11-28; 57 are identical arrays, the rest have the same channel columns in a different order). The two datasets come from separate upstream records; the pairs are listed in code/shared_recordings_nm000887.tsv.
- Identical recordings inside this dataset: 50 groups (100 files) hold exactly the same data values under different labels (for example sub-01_task-nirs_run-05 = sub-01_task-nirs_run-06; sub-01_task-nirs_run-19 = sub-01_task-nirs_run-20; sub-02_task-nirs_run-05 = sub-02_task-nirs_run-06); all groups are listed in code/identical_recordings.tsv. Some groups differ only in the order of the channel columns. Whether the release itself holds these recordings more than once or the conversion of this copy duplicated them was not established; they were not removed here.
- Missing values: 15 of the 115 recordings contain NaN, in whole channels in 2 files and parts of channels in 13 files; up to 55% of the values of a recording. NaN values are kept as NaN (not replaced by zero, not interpolated). They are in the released files: the same arrays, NaN included, are in NEMAR dataset nm000887, which was converted independently from the DR-NTU collection record.
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 115 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Overview

- Study (DR-NTU description; Azhari et al., bioRxiv doi:10.1101/2020.10.30.361592, the linked author study): 29 father-child dyads (11 girls, 18 boys; fathers' mean age 38.1 years, children's 42.2 months) watched three 1-min excerpts of animation shows together (Brave, Peppa Pig, The Incredibles) in pseudo-random order, with a 5-s fixation cross before the first clip and 10-s fixation crosses between clips, while both wore a NIRSport (NIRx; 20-channel prefrontal montage, 8 sources, 7 detectors; 760 and 850 nm; 7.81 Hz). Fathers' parenting stress was measured with the Parenting Stress Index-Short Form.
- Source release: DR-NTU (Data) doi:10.21979/N9/PFHB88, version 1.3 (2020-06-01), CC BY-NC 4.0: 29 father-child dyad zip archives (e.g. FCS01V.zip; each holds a folder per dyad member, such as child and father subfolders, with a NIRx raw set and a Homer .nirs copy of the recording), plus 4 tables, 3 animation videos, an R script and a text file.
- This copy: 29 father-child dyads (58 individuals: 29 fathers and 29 children), represented as 29 BIDS `sub-*` folders (one BIDS ID per dyad archive; see `participants.json`) and 115 SNIRF recordings (`sub-<NN>/nirs/sub-<NN>_task-nirs_run-<NN>_nirs.snirf`; 4 runs for 28 dyads and 3 runs for `sub-19`), raw CW amplitude, 40 channels (20 channels x 2 wavelengths), 7.8125 Hz. The animation videos, tables and script of the release are not converted.
- The overlap and missing-value disclosures above are unchanged.

## Conversion

- Dyad-level BIDS organisation: each of the 29 BIDS IDs in `participants.tsv` (`sub-01`..`sub-17`, `sub-19`..`sub-23`, `sub-25`..`sub-30`, `sub-32`) corresponds to one father-child dyad archive from the pinned DR-NTU v1.3 release (`doi:10.21979/N9/PFHB88`), not a single individual.
- Recording mapping and father/child role status: within each dyad archive of the pinned source release, each member's recording is shipped both as a NIRx raw set and as a Homer `.nirs` copy, which accounts for the 50 identical-signal run pairs (100 of 115 recordings) documented in `code/identical_recordings.tsv` (15 remaining runs are unpaired within this deposit). However, the BIDS run labels (`run-02`..`run-20`) and sidecars retained in this deposit do not preserve which dyad member (father vs child) or source format each run originated from. Rather than guessing, all 115 runs are catalogued in `code/recording_mapping.tsv` with their dyad ID, identical-signal pair group, and `member_role` explicitly marked `unresolved`.
- Signal fidelity: raw CW amplitude values were converted to SNIRF without filtering, resampling, scaling, or NaN imputation.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-NC-4.0 (matching the CC BY-NC 4.0 licence stated on the pinned DR-NTU version 1.3 source record, doi:10.21979/N9/PFHB88).
- Ethics approvals recorded in dataset_description.json: All procedures were abided by relevant guidelines and were approved by the Institutional Review Board of Nanyang Technological University (IRB NTU-IRB-2018-06-016). (exa_primary:https://doi.org/10.1101/2020.10.30.361592).

## At a glance

- 29 father-child dyads (29 BIDS dyad IDs, one per dyad archive; 58 individuals total: 29 fathers and 29 children); 115 SNIRF recording(s) (father/child role explicitly marked `unresolved` in `code/recording_mapping.tsv`); task(s): nirs; device (sidecar): NIRx Medizintechnik GmbH NIRSport 8x8 Tandem; sampling 7.8125 Hz (conversion is signal-identical; details in Conversion above).
