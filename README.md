[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001412-blue)](https://doi.org/10.82901/nemar.nm001412)

# RITHM Dataset : Robotic Inductive Tasks to monitor Human Mental state

Continuous, non-epoched, unfiltered scalp EEG BIDS recordings from the RITHM human-robot interaction dataset (`https://doi.org/10.5281/zenodo.18385846`, Version `1`, `CC-BY-4.0`).

## Scope
- 30 human participants across two experimental sessions (`ses-001`, `ses-002`), continuous EDF EEG recordings (`task-RITHM`) with event markers.
- Directory entity prefixes harmonized (`sub-P001/ses-S001` -> `sub-001/ses-001`) to match the upstream BIDS filename entities.
- Non-EEG LSL `.xdf` streams and separate `beh/`, `ecg/`, `eda/`, and `ppg/` modality folders omitted from this EEG-BIDS subset.

## Ethics Approval
This protocol has received approval from the institutional ethics review board of the University of Toulouse (project n°2024_839), as reported in the accompanying paper (`https://doi.org/10.1007/s12369-025-01353-z`).

## Citation
- Accompanying publication: Rihet et al. (2026), *International Journal of Social Robotics*, `https://doi.org/10.1007/s12369-025-01353-z`
- Upstream dataset: `https://doi.org/10.5281/zenodo.18385846` (Version `1`, `CC-BY-4.0`)
