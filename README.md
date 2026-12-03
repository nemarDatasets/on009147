[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.on009147-blue)](https://doi.org/10.82901/nemar.on009147)

# Production effect in a remember/know paradigm: continuous EEG during study (aloud vs. silent reading) and recognition test

Continuous 31-channel EEG (actiCHamp, Brain Products; online reference Fp1, ground AFz) from
38 participants performing a production-effect study phase (reading words aloud vs. silently,
cued by ink colour) followed by a remember/know recognition test with 240 old and 120 new words.
The study and test phase of each participant are in a single continuous recording
(sub-XX/eeg/sub-XX_task-productioneffect_eeg.vhdr). Trial information (word, condition, response, RT,
subsequent memory, signal-detection outcome) is in the *_events.tsv files.

Associated article: Kulin, A., Jahn, K.-A., Canda, A., & Herzmann, G. (submitted). Production
modulates neural correlates of memory encoding but not retrieval: ERP subsequent-memory and
remember/know evidence for the production effect.

## Participants
38 right/left-handed undergraduate participants (participants.tsv). The ERP analyses in the
article are based on 28 participants; the 10 excluded recordings are included here with the
reason for exclusion (participants.tsv: included_in_analysis, exclusion_reason).

## Recording
* Brain Products actiCHamp with active electrodes in an EasyCap cap at Fp1 (reference), Fp2, F7,
  F3, Fz, F4, F8, FT9, FC5, FC1, FC2, FC6, FT10, T7, C3, Cz, C4, T8, TP9, CP5, CP1, CP2, CP6, TP10,
  P7, P3, Pz, P4, P8, O1, Oz, O2; ground AFz; impedances below 15 kOhm (per-channel values at the
  start of the session are in channels.tsv). No dedicated EOG was recorded; Fp1/Fp2 were used for
  ocular correction in the article.
* Sampling rate 500 Hz for all participants. sub-01 to sub-25 were recorded in June/July 2025
  with the actiCHamp PyCorder software (base unit 5001; online band-pass 0.01-100 Hz as
  reported in the article); sub-26 to sub-38 were recorded in January/February 2026 with
  BrainVision Recorder 1.27 (actiCHamp base unit 5002; hardware DC-140 Hz, software filters
  0.01-100 Hz as stored in the header). The per-file settings are in each eeg.json.
* For some of the later sessions only a BrainVision Analyzer ASCII export of the raw-data
  node was available; these were written back to binary IEEE_FLOAT_32 by the conversion
  script (values in microvolts with three decimals). Each such file says so in its eeg.json
  (SoftwareVersions) and in code/conversion_log.tsv (eeg_file_handling).
* Electrode positions were not digitised; use the standard 10-20 positions for the labels.
* Recording dates and clock times were removed from the BrainVision headers; the marker file
  keeps all original markers (see below). Amplifier serial numbers are given in eeg.json.

## Markers (in the .vmrk files)
Each word is followed by three markers: the word code S101-S220 at word onset (value =
100 + position of the word in its stimulus list), a condition marker about 50 ms later
(S5 aloud, S6 silent, S7 new) and a phase marker about 100 ms later (S11 study, S12 test).
Test-phase key presses are S3, S4, S9 and S10 for keys 2, 3, 8 and 9. The key-to-judgement
mapping was counterbalanced (participants.tsv: response_key_mapping). events.tsv resolves all
of this into plain-language columns and keeps only the word-onset and response markers.

## Task timing
Study trial: fixation 500 ms, word 2000 ms (yellow or blue ink = read aloud or silently,
counterbalanced), blank 500 ms; 4 blocks of 60 words with self-paced breaks. Test trial:
fixation 500 ms, word 2000 ms in black ink, then the remember/know/new options replaced the word
and stayed until the key press, blank 500 ms; 6 blocks of 60 words.

## Files
* sub-XX/eeg/        BrainVision data + eeg.json, channels.tsv, events.tsv/json
* sourcedata/        de-identified E-Prime trial exports (tab-separated) for every participant
* stimuli/           word lists with lexical norms; practice words
* code/              conversion script and per-participant conversion log
* derivatives/       (if present) trial counts, behavioural measures and ERP mean amplitudes used
                     in the article

## Ethics and licence
The College of Wooster Human Subjects Research Committee, protocol 2025/06/1. Participants gave
written informed consent to the sharing of de-identified data. The dataset is released under CC0.

## Known issues
* In some BrainVision Recorder sessions the response markers carried other values than S3/S4/S9/S10; they were identified trial by trial against the E-Prime log and are resolved in the response_key / response columns of events.tsv: sub-31 (S72=key 8, S73=key 9, S80=key 2); sub-33 (S3=key 2, S72=key 8, S73=key 9); sub-34 (S72=key 8, S73=key 9, S80=key 2).
* For sub-35 the E-Prime log of the recorded run was not available; events.tsv was built from the EEG markers alone (word identity from the participant's list assignment, responses and response times from the response markers; no block numbers) and no E-Prime export is provided in sourcedata/.
* Incomplete session: sub-38 (240 study and 182 test trials recorded).
