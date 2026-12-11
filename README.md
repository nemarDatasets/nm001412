# RITHM Dataset : Robotic Inductive Tasks to monitor Human Mental state

Continuous, non-epoched, unfiltered scalp EEG BIDS recordings from the RITHM human-robot interaction dataset (`https://doi.org/10.5281/zenodo.18385846`, Version `1`, `CC-BY-4.0`).

## Scope
- 30 human participants across two experimental sessions (`ses-001`, `ses-002`), continuous EDF EEG recordings (`task-RITHM`) with event markers.
- Directory entity prefixes harmonized (`sub-P001/ses-S001` -> `sub-001/ses-001`) to match the upstream BIDS filename entities.
- Non-EEG LSL `.xdf` streams and separate `beh/`, `ecg/`, `eda/`, and `ppg/` modality folders omitted from this EEG-BIDS subset.
