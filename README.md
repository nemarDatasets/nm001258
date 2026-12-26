[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001258-blue)](https://doi.org/10.82901/nemar.nm001258)

# EEG-XR: A Cross-Reality EEG Dataset for Neuroergonomic Analysis Across Desktop, Virtual, and Mixed Reality

## What this dataset is
Raw EEG in BIDS (BrainVision). Seventeen healthy adult participants performed the same 6 x 6 row-column visual-stimulation (P300 speller) task on a 24-inch desktop monitor, an Oculus Quest 2 virtual-reality headset and a Microsoft HoloLens 2 mixed-reality headset, in two measurement sessions. 16 channels (F3, Fz, F4, FC1, FC2, C3, Cz, C4, CP1, CP2, P3, Pz, P4, O1, Oz, O2), 500 Hz, right-mastoid reference, forehead ground. 17 subjects, 204 recordings, 20.1 h.

## Source
Upstream record: https://doi.org/10.17632/gs3j33khbf.3 (https://data.mendeley.com/datasets/gs3j33khbf/3), CC-BY-4.0. Authors: Syed Muhammad Umair Arif, Adai Shomanov, Min-Ho Lee. This conversion uses version 3; the upstream record has since published version 4 (2026-12-17), which was not used.

## Labels
Task = display condition and target string:

| task | display | target string |
|---|---|---|
| descs | desktop monitor | COMPUTER_SCIENCE |
| deswu | desktop monitor | WORLD_UNIVERSITY |
| vrcs | virtual reality | COMPUTER_SCIENCE |
| vrwu | virtual reality | WORLD_UNIVERSITY |
| mrcs | mixed reality | COMPUTER_SCIENCE |
| mrwu | mixed reality | WORLD_UNIVERSITY |

Measurement session: files without a run entity are upstream session 1; files with `run-2` are upstream session 2. The run entity here marks the session, not a repeated run within one session. Upstream modality order was desktop, VR, MR in session 1 and desktop, MR, VR in session 2, with COMPUTER_SCIENCE before WORLD_UNIVERSITY. Subject `sub-NN` is upstream participant code SNN.

## Events
Marker codes, as given in the upstream methods: 4, 8, 12, 16, 20, 24 flash rows and 2, 6, 10, 14, 18, 22 flash columns (`Stimulus/S  N` in `trial_type`). The `value` column of `events.tsv` is an integer index assigned by the conversion software, not the marker code; use `trial_type`. The target character of each flash is not coded in the markers.

## Data quality
The upstream description reports 203 complete recordings and one partial session-1 VR recording of participant S06. By file size this is `sub-06_task-vrwu` (session 1).

## What was converted and left out
All 204 BrainVision recordings are included; signal files are byte-identical to upstream. File names and the references between header, marker and data files were changed, and the date field of the `New Segment` marker was replaced with a placeholder. Upstream per-recording .json files, inventories, preprocessing configurations and code are not included. No demographics are provided in this deposit.

## Ethics
The methods text of the source record (https://doi.org/10.17632/gs3j33khbf.3) says: "Recruit adult participants with normal or corrected-to-normal vision and obtain written informed consent under an approved institutional ethics protocol."

A 2025 article by two of the dataset authors and other coauthors (https://doi.org/10.1007/s10055-025-01286-y) describes the same three displays, target strings, 16-channel montage and two-session design, and says: "The P300 Speller experimental study was reviewed and approved by the Institutional Review Board at Nazarbayev University." That article recruited 21 participants and analysed the EEG of 13, while this dataset has 17. Neither source says that the two cohorts are the same, so the article's approval is reported here as related information only. `EthicsApprovals` is left unset.

## License
CC-BY-4.0, matching the source record. See LICENSE.

## Citation
Arif, S. M. U., Shomanov, A., Lee, M.-H. EEG-XR: A Cross-Reality EEG Dataset for Neuroergonomic Analysis Across Desktop, Virtual, and Mixed Reality. Mendeley Data, V3. https://doi.org/10.17632/gs3j33khbf.3
