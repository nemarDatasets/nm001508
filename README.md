# HUP Interictal iEEG Atlas

## Overview
NEMAR redistribution of Pennsieve Discover dataset 179, version 1 ("HUP Interictal iEEG Atlas", doi:10.26275/lzhy-ox20;
Penn CNT, The University of Pennsylvania; published 2021-11). Release description (verbatim): "A dataset containing
interictal intracranial EEG clips of patients with drug-resistant epilepsy." Release readme (verbatim): "Dataset for
'Normative intracranial EEG maps epileptogenic tissues in focal epilepsy' by Bernabei, Sinha, et al."
Paper: Bernabei JM, Sinha N, Arnold TC, et al. Brain 2022;145(6):1949-1961, doi:10.1093/brain/awab480.

**This is a processed-data (derivative) dataset.** The signals are the authors' 60-s wake clips, bipolar montage,
filtered 0.5-80 Hz and sampled at 200 Hz (release description, Supplementary Table 2 of the paper). No raw recordings
are part of the release.

## Contents
- 60 patients (sub-P01 ... numbered by the release field patient_no), 3431 bipolar channels in total
  (1853 depth/SEEG, 1578 subdural/ECoG by the release field depth_elecs), one 60-s wake clip per patient
  (`sub-P<nn>/ieeg/sub-P<nn>_task-wake_ieeg.vhdr`), 60 min in total.
- Channel names `B<nnnn>` are the 1-based column of `wake_clip` in the release file; the release gives no contact names.
- `_channels.tsv`: type (SEEG/ECOG from depth_elecs), seizure-onset-zone flag (soz_ch), resected/ablated flag
  (resected_ch), estimated spikes per 24 h (spike_24h; the authors defined the irritative zone as spike_24h > 24).
- `_electrodes.tsv`: MNI-152 coordinates of each bipolar centroid as released (template variant not stated, so the
  coordinate system is written as `Other`), plus an AAL3v1 label and a coarse region computed for NEMAR from these MNI
  coordinates (atlas lookup, not part of the release; see electrodes.json).

## Units
The release does not state the signal units (channels.tsv: n/a). Values are written as IEEE float32 (float32 cast of the
upstream float64 values); the amplitude range is consistent with microvolts, and BrainVision readers apply their default
(microvolts).

## Changes made for NEMAR
This release contains the BrainVision IEEE **float32** conversion of the upstream Pennsieve v1 `.mat` matrix, split per
patient (every written value equals the float32 cast of the upstream float64 value, verified across all channels). The
original float64 `.mat` file (`sourcedata/`) is **not bundled** in this revision. Researchers requiring the original
float64 `.mat` data can obtain it directly from the pinned Pennsieve Discover v1 source record
(`https://discover.pennsieve.io/datasets/179/version/1`, `doi:10.26275/lzhy-ox20`) under the source ODC-By-1.0 terms.

## Patient overlap with other public datasets
The release identifies patients only by `patient_no` (1-60) and gives no HUP or IEEG.org identifiers, so patient-level
overlap with other public Penn datasets cannot be determined from the release. Same centre (Hospital of the University of
Pennsylvania) and period, so overlap is likely with: OpenNeuro ds004100 / NEMAR on004100 (HUP iEEG epilepsy dataset,
(Pennsieve 326, HUP064-HUP191). The clips here (one 60-s processed wake clip per patient with MNI centroids) are not part
of those datasets as released.

## Privacy
No names, hospital numbers or recording dates exist in the release; patients are numbered 1-60.

## Ethics

Human recordings (60 HUP subjects, presurgical iEEG). Ethics approval (verbatim from Bernabei et al. Brain 2022 doi:10.1093/brain/awab480, PMC9630716, Patients and methods): "All subjects consented to data collection and sharing, and we performed all research through protocols approved by the Institutional Review Board of the University of Pennsylvania."

## Licence
Open Data Commons Attribution License v1.0 (`ODC-By-1.0`), matching the pinned Pennsieve Discover v1 record (Pennsieve licence field: "Open Data Commons Attribution"; see `LICENSE` and `dataset_description.json`). Reuse and adaptation are permitted under ODC-By-1.0 with attribution: cite the dataset DOI (`doi:10.26275/lzhy-ox20`) and the associated paper (`doi:10.1093/brain/awab480`).

## Desikan labels and region_coarse fix (added 2026-10-08)

Each `electrodes.tsv` has a new column `atlas_label_Desikan`: the Desikan-Killiany label at the release's MNI-152 centroid (FreeSurfer fsaverage aparc+aseg; nearest cortical parcel within 8 mm for white-matter voxels), a derived label computed for NEMAR, not part of the release. In `region_coarse`, 141 virtual electrodes whose AAL3v1 label is ParaHippocampal_L/R were changed from `hippocampus` to `mtl_ctx`; coordinates and `atlas_label_AAL3v1` are unchanged.

## Citation and contact

John Bernabei, Brian Litt. "HUP Interictal iEEG Atlas". https://discover.pennsieve.io/datasets/179/version/1. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Licence and ethics status (2026-12-16)

- Licence recorded for this deposit: `ODC-By-1.0` (Open Data Commons Attribution License v1.0), matching the pinned Pennsieve Discover v1 source record (`https://discover.pennsieve.io/datasets/179/version/1`, `doi:10.26275/lzhy-ox20`) and `LICENSE`.
- Ethics approvals recorded in dataset_description.json: All subjects consented to data collection and sharing, and we performed all research through protocols approved by the Institutional Review Board of the University of Pennsylvania.

## At a glance

- 60 participant(s); task(s): wake (conversion is preserving BIDS structure).
