EEG Band-Power Mini-Pipeline (EEGBCI subject 1)

Goal: To load an EEG, attach montage, light preprocess, compute PSD, make band-power topomaps, and compare alpha (8–12 Hz) between two runs.

Dataset: PhysioNet EEG Motor Movement/Imagery, subject 1, runs 4 & 8 (160 Hz, 64 EEG channels).

How to run:
1. conda activate neurostart
2. jupyter lab → open eeg_bandpower_subject1.ipynb and run all cells.
3. Figures and CSVs are written to the working folder.

Outputs:
- figures/alpha_compare_panel.png (Run 4 vs Run 8 + difference)
- figures/alpha_topomap_jointscale.png
- figures/beta_topomap_jointscale.png
- figures/theta_topomap_jointscale.png
- outputs/alpha_power_channels.csv        (per-channel alpha, linear)
- outputs/alpha_run4_vs_run8_db.csv       (Run4, Run8, diff, dB)

Methods (summary)
- Standardized EEGBCI channel names; applied `standard_1005` montage.  
- Average reference; FIR 1–40 Hz band-pass (MNE defaults; Hamming; ~3.3 s length).  
- Welch PSD; bands: Theta 4–7, Alpha 8–12, Beta 13–30 Hz.  
- Alpha maps plotted in dB with shared color limits; difference map = Run 8 − Run 4 (dB).

Results:
- Alpha is strongest over occipital/parietal sites (O/PO), as expected.  
- Beta weaker, more central.  
- Runs 4 and 8 show similar alpha topographies; small localized differences (see panel).

Environment: (run this in the Anaconda Prompt)
- Python 3.11, MNE 1.10.2. Export:  
  conda env export --no-builds > environment.yml

Data source:
PhysioNet EEG Motor Movement/Imagery (EEGMMI) dataset. Please cite the dataset if you reuse these figures/results.

Author: Marlon Millaqueo — 2025-10-31.  Windows 10, MNE 1.10.2 (conda env `neurostart`).