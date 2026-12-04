[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000417-blue)](https://doi.org/10.82901/nemar.nm000417)

# Video-EEG Encoding-Decoding Dataset KU Leuven

Neural-only open BIDS release; third-party copyrighted stimulus videos (`stimuli/*.mp4`/`*.avi`) and derived video features (`derivatives/video-features/`) were removed prior to public release on NEMAR.

## Overview

64-channel EEG plus 4 EOG channels (BioSemi, 2048 Hz) from 19 participants watching 13 muted single-shot YouTube videos (dancing, miming, acrobatics, or magic; 63 min total), plus a 24-minute muted *Mr. Bean* excerpt for 9 participants.


## Citation and contact

Yuanyuan Yao, Axel Stebner, Tinne Tuytelaars, Simon Geirnaert, Alexander Bertrand. "Video-EEG Encoding-Decoding Dataset KU Leuven". https://zenodo.org/records/10512414. This deposit is a signal-identical BIDS conversion of that release.

## Source & Paper

- **Primary paper:** Yao, Y., Stebner, A., Tuytelaars, T., Geirnaert, S., & Bertrand, A. (2024). Identifying temporal correlations between natural single-shot videos and EEG signals. *Journal of Neural Engineering*, 21(1), 016018. DOI: [10.1088/1741-2552/ad2333](https://doi.org/10.1088/1741-2552/ad2333)
- **Source deposit:** Zenodo [10.5281/zenodo.10512414](https://doi.org/10.5281/zenodo.10512414) (CC-BY-4.0).
- **Conversion:** Converted from the released EEGLAB segments (already aligned to first video frame via photodiode) into BIDS BrainVision format with one task per video (`task-<video id>`, e.g., `task-01Dance1`, `task-MrBean`).

## Stimuli & Events

- Third-party copyrighted stimulus videos (`stimuli/*.mp4`) and derived video features (`derivatives/video-features/`) are omitted from this public NEMAR release.
- Stimulus provenance metadata (YouTube IDs, cut points, duration, frame rate, and checksums) are retained in `stimuli/stimuli.tsv` (columns documented in `stimuli/stimuli.json`).
- Each `*_events.tsv` contains one `video` row per recording (`onset=0`, `stim_file=n/a`, `stim_onset_s=0`, and `stim_id` referencing `stimuli/stimuli.tsv`).

## License

- **License:** CC-BY-4.0 (matching the upstream Zenodo 10512414 neural data deposit). Please cite the primary paper and source deposit listed in `dataset_description.json`.

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study was approved by the KU Leuven Social and Societal Ethics Committee, and before participating, all participants provided their informed consent by signing a consent form. (Yao et al. 2024, J. Neural Eng.).

## At a glance

- 19 participant(s); task(s): 01Dance1, 03Acrob1, 04Magic1, 05Dance2, 06Mime2, 07Acrob2, 08Magic2, 09Dance3, 12Magic3, 13Dance4, 14Mime3, 15Dance5, 16Mime6, MrBean (conversion is signal-identical).
