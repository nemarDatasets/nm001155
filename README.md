[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001155-blue)](https://doi.org/10.82901/nemar.nm001155)

# EEG/EOG/EMG data from a cross sectional study on psychophysiological insomnia and normal sleep subjects

## Dataset overview

Overnight polysomnographic (PSG) recordings (`DatasetType: "raw"`) from 22 adults — 11 patients with psychophysiological insomnia (`sub-insomnia01`..`sub-insomnia11`) and 11 healthy sleepers (`sub-normal01`..`sub-normal11`), comprising 14 females and 8 males aged 18–63 years (normal: `42.36 ± 15.74` years; insomnia: `44.00 ± 13.27` years) — recorded at the Sleep Disorders Research Center (SDRC), Kermanshah University of Medical Sciences (KUMS), Kermanshah, Iran:

- Upstream deposit: Mohammad Rezaei, Hiwa Mohammadi, and Habibolah Khazaie, https://data.mendeley.com/datasets/3hx58k232n/4 (`10.17632/3hx58k232n.4`, `CC-BY-4.0`, 28 root files)
- Data descriptor: Rezaei et al. (2017), *Data in Brief* 15:314–319, https://doi.org/10.1016/j.dib.2017.09.033
- Companion analysis paper: Rezaei et al. (2019), *Journal of Medical Signals & Sensors* 9(1):1–10, https://doi.org/10.4103/jmss.jmss_51_18

Total duration across all 22 EDF recordings (`task-sleep`) is `176.44 hours` (`635,176.0 s`) measured directly from the EDF headers.

## Participant cohort and `participants.tsv`

Although one sentence of the Mendeley abstract says '60 subjects', both companion articles (Rezaei et al. 2017 *Data in Brief* sec. 1.1 and Rezaei et al. 2019 *JMSS*) and all 22 EDF recordings in the Mendeley v4 archive comprise 22 participants (11 insomnia + 11 normal sleep; 14 females, 8 males, ages 18–63 years).

For de-identification, `participants.tsv` and `participants.json` in this BIDS release include only `participant_id` (`sub-insomnia01`..`sub-insomnia11`, `sub-normal01`..`sub-normal11`) and `group` (`insomnia` or `normal`). Individual-level demographic, questionnaire, date, and clinical summary columns from the upstream workbook `PSG_Psycho_Normal.xlsx` are omitted from this release.

## Acquisition, instrument filtering, and channel referencing

Signals were recorded at `256.0 Hz` (`50 Hz` mains) with a `SOMNOmedics SOMNOscreen plus` PSG system (`SOMNOmedics GmbH, Germany`) using Ag/AgCl 10–20 electrodes. Every EDF file contains 24 channels at `256 Hz` in `uV` (`0` flatline channels across all 528 traces): 14 EEG channels (`F3`, `F4`, `C3`, `C4`, `A1`, `A2`, `O1`, `O2`, `C4A1`, `C3A2`, `F3A2`, `F4A1`, `O1A2`, `O2A1`), 6 EOG channels (`EOG1`, `EOG2`, `EOG1A1`, `EOG2A1`, `EOG1A2`, `EOG2A2`), 3 EMG channels (`EMG`, `EMG1`, `EMG2`), and 1 ECG channel (`ECGII`).

- **Channel referencing (`EEGReference`):** `A1` and `A2` are active unipolar signals in each EDF (`std ≈ 5–6 uV`), and linear check confirms `corr(C3 - A2, C3A2) = 0.999998` and `corr(EOG1 - A1, EOG1A1) = 0.999896`. Thus `F3`, `F4`, `C3`, `C4`, `O1`, `O2`, `A1`, `A2`, `EOG1`, and `EOG2` are unipolar channels referenced to the common SOMNOscreen amplifier reference, whereas `F3A2`, `F4A1`, `C3A2`, `C4A1`, `O1A2`, `O2A1`, `EOG1A1`, `EOG2A1`, `EOG1A2`, and `EOG2A2` are pre-derived mastoid-referenced derivations.
- **Instrument export filtering (`HardwareFilters`):** Rezaei et al. (2017, Section 1.2) state: *"The EEG data was filtered using the band pass method between 0.1 Hz and 35 Hz. It should be noted that signal filtering was done by SOMNOscreen™plus instrument and the filtered data was exported only, and not completely raw data."* (Downstream ICA artifact removal described later in Section 1.2 applies to the authors' MATLAB spectral feature matrices `PSD_*.zip`, whereas these 22 SOMNOscreen EDF exports retain ocular blinks/REMs, ECG, and EMG.) Because the EDF `prefiltering` header field is blank across all 22 files, `low_cutoff` and `high_cutoff` in `*_channels.tsv` are `n/a`, while `HardwareFilters` in `*_eeg.json` records the `0.1–35 Hz` SOMNOscreen export bandpass (consistent with observed PSD `<0.2 Hz` slow activity and steep `>35 Hz` attenuation). Sample values in the EDF data records are identical to upstream; only EDF header patient/recording identifiers and start date/time (`01.01.85` / `00.00.00`) were anonymized.

## Scored sleep stages and microstructure events (`PSG_Outputs.rar`)

All 22 subject folders in upstream `PSG_Outputs.rar` (`Sleep Profile.txt`, `Arousal.txt`, `REM.txt`, and `Spindle  K.txt`) were converted into `sub-*/eeg/*_task-sleep_events.tsv` and documented in `task-sleep_events.json` (`53,572` total event rows across the 22 recordings: `21,185` 30 s sleep-stage epochs across `Wake`, `Stage 1`–`Stage 4`, `Rem`, `Movement`, and initial pre-lights-off code `A`; `3,413` `Arousal EEG` / `Arousal EMG` events; `9,502` `REM` / `Blink` events; and `19,472` `Spindle` / `K-Complex` events). Event onsets are relative to each recording start (`t = 0 s`) and boundary 30 s `Sleep Profile.txt` epochs are clipped to `[0, RecordingDuration]`.

## File Layout

- `sub-insomnia01/`..`sub-insomnia11/` and `sub-normal01/`..`sub-normal11/`: per-participant directories containing `sub-*_scans.tsv` at each subject root (`filename` and `acq_time=n/a`, 22 files total) and `eeg/` subdirectories with `*_task-sleep_eeg.edf`, `*_task-sleep_eeg.json`, `*_task-sleep_channels.tsv`, and `*_task-sleep_events.tsv`.
- Root metadata: `dataset_description.json`, `participants.tsv`, `participants.json`, `task-sleep_events.json`, `CHANGES`, `LICENSE`, and `README`.
- `sourcedata/README`: manifest summarizing upstream Mendeley v4 files converted or omitted from this release.
- `derivatives/neuralreport/`: automated BIDS quality-control summary (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not part of the upstream Mendeley deposit.

## Upstream files omitted from BIDS (`sourcedata/README`)

As cataloged in `sourcedata/README`, non-BIDS derived files and individual-level workbook tables from Mendeley v4 remain at `10.17632/3hx58k232n.4` and are omitted here: `PSD_Normal_Subjects.zip`, `PSD_Psycophysiological_Insomnia.zip`, `Poincare_Result.xlsx`, `Matlab_Codes.rar`, continuous derived band-power/reliability exports inside `PSG_Outputs.rar` (`Alpha+Beta FFT.txt`, `Delta FFT.txt`, `Sigma FFT.txt`, `Sleep Profile Reliability.txt`), and `PSG_Psycho_Normal.xlsx`.

## Licence and ethics approvals

- Licence: `CC-BY-4.0` (matching the upstream Mendeley Data v4 record; see `LICENSE`).
- Ethics approval (from Rezaei et al., 2019, https://doi.org/10.4103/jmss.jmss_51_18, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "Ethical approval for this work was done by the Ethics Committee of Kermanshah University of Medical Sciences (KUMS), and informed consent was completed all individuals."

## Verified File Counts
- **Participants:** 22
- **EEG Recordings:** 22
