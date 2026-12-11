# Unicorn BCI Core-8 EEG Datasets

This repository contains a collection of EEG datasets recorded with the [Unicorn BCI Core-8](https://www.gtec.at/product/unicorn-bci-core-8-eeg-device-for-high-quality/), a wireless 8-channel EEG amplifier. The [Unicorn BCI Core-4 Headband](https://www.gtec.at/product/unicorn-bci-core-4-headband/) uses the exact same amplifier core; only the electrode count, placement, and form factor differ between the two devices.

All datasets were recorded from **8 EEG channels (Fz, C3, Cz, C4, Pz, PO7, POz, PO8) at a sampling rate of 250 Hz**, with the right mastoid used as both the ground (GND) and reference electrode (see [Hardware](#hardware)). The [g.SAHARA Hybrid electrodes](https://www.gtec.at/product/gsahara-hybrid-eeg-electrodes/) were used without gel, and recordings were performed in an office environment.

<p align="center">
  <img src="Images/Misc/Unicorn_BCI_Core-8_LightMode.png#gh-light-mode-only"
       alt="Electrode Montage"
       width="75%">
  <img src="Images/Misc/Unicorn_BCI_Core-8_DarkMode.png#gh-dark-mode-only"
       alt="Electrode Montage"
       width="75%">
</p>


## Contents

- [Hardware](#hardware)
- [Data Format](#data-format)
- [Data Columns](#data-columns)
- [Datasets](#datasets)
- [Resting-State EEG](#resting-state-eeg)
- [Auditory Onset Paradigm (AEPOnset)](#auditory-onset-paradigm-aeponset)
- [Auditory Oddball Paradigm (AEPOddball)](#auditory-oddball-paradigm-aepoddball)
- [Auditory Paired-Click Paradigm (AEPPairedClick)](#auditory-paired-click-paradigm-aeppairedclick)
- [Visual Onset Paradigm (VEPOnset)](#visual-onset-paradigm-veponset)
- [Visual Pattern-Reversal Paradigm (VEPReversal)](#visual-pattern-reversal-paradigm-vepreversal)
- [Visual Spatial Frequency Paradigm (VEPSpatialFrequency)](#visual-spatial-frequency-paradigm-vepspatialfrequency)
- [Motor-Related Cortical Potential Paradigm (MRCPMotorExecution)](#motor-related-cortical-potential-paradigm-mrcpmotorexecution)
- [License](#license)

## Hardware

The [Unicorn BCI Core-8](https://www.gtec.at/product/unicorn-bci-core-8-eeg-device-for-high-quality/) and [Unicorn BCI Core-4 Headband](https://www.gtec.at/product/unicorn-bci-core-4-headband/) are built around the same amplifier, so their core specifications are identical:

- 24-bit resolution, DC-coupled analog inputs
- 250 Hz sampling rate per channel (1000 Hz optional on the Core-8, e.g. for ECG/EMG)
- Bluetooth 5 wireless transmission
- ±150 mV input sensitivity, >1 GΩ input impedance
- 6+ hours of battery life
- Combined GND/reference electrode: GND and reference are shorted internally, so a single physical electrode fulfills both roles (the right mastoid, in this dataset)

They differ only in channel count and form factor:

- **Unicorn BCI Core-8**: 8-channel amplifier (23 g), compatible with hybrid dry/wet electrodes (g.SAHARA) as well as gold-cup electrodes, ~2.7 h full USB charge
- **Unicorn BCI Core-4 Headband**: 4-channel, gel-free headband with dry electrodes positioned over the parietal region for fast, comfortable setup.

Full technical details, assembly instructions, electrode information, and safety notes are available in the official [Unicorn BCI Core-8 user manual](https://github.com/gtec-neurotechnology/unicorn-bci-core-8).

## Data Format

All recordings were captured using the [Unicorn BCI Core Recorder](https://github.com/gtec-neurotechnology/unicorn-bci-core-recorder) and are provided in both **CSV** and **BDF** file formats, each available as:

- **Raw**: no filtering applied; signals are DC-coupled.
- **Preprocessed**: digitally filtered using a 0.5-30 Hz bandpass filter and a cascading 50 Hz notch filter.

Note: the figures throughout this repository instead use a wider 0.5-40 Hz bandpass (with the same cascading 50 Hz notch filter) for visualization. This is intentional, not a typo, and is distinct from the 0.5-30 Hz filtering applied to the preprocessed files provided.

All 8 EEG channels (`EXG 1`-`EXG 8`) are expressed in **microvolts (µV)**, matching the amplifier's ±150 mV input sensitivity (i.e., a physical range of ±150,000 µV, see [Hardware](#hardware)).

## Data Columns

Each CSV/BDF file contains the following columns, in this order:

| Column | Description |
| --- | --- |
| `EXG 1`-`EXG 8` | The 8 EEG channels (Fz, C3, Cz, C4, Pz, PO7, POz, PO8; see [Hardware](#hardware)), in microvolts (µV) |
| `SATURATION` | 8-bit encoded flag indicating which EEG channel(s), if any, are in saturation (one bit per channel). None of the channels are in saturation in any of these datasets. |
| `CNT` | Sample counter, incrementing from 1 to N over the course of the recording |
| `BAT` | Battery level, in percent |
| `VALID` | Validation indicator; normally 1, but drops to 0 for samples affected by data loss due to wireless transmission artifacts |
| `DT` | Time elapsed between consecutively received blocks (bursts) of EEG data, i.e. an indicator of wireless transmission timing/gaps |
| `TRIG` (CSV) / `Status` (BDF) | Trigger/marker channel, sent to the amplifier via UDP at the moment a stimulus was presented to the participant. Normally 0; the meaning of nonzero values is specific to each paradigm and is described in that paradigm's section below. |

## Datasets

| Dataset | Description |
| --- | --- |
| [`rEEGEyesOpen`](#resting-state-eeg) | Resting-state EEG recorded during an eyes-open condition |
| [`rEEGEyesClosed`](#resting-state-eeg) | Resting-state EEG recorded during an eyes-closed condition |
| [`AEPOnset`](#auditory-onset-paradigm-aeponset) | Auditory paradigm in which a 50 ms, 1000 Hz beep is played |
| [`AEPOddball`](#auditory-oddball-paradigm-aepoddball) | Auditory oddball paradigm with target (50 ms, 1000 Hz) and non-target (50 ms, 500 Hz) beeps |
| [`AEPPairedClick`](#auditory-paired-click-paradigm-aeppairedclick) | Auditory paired-click (sensory gating) paradigm with two identical clicks (S1, S2) per pair |
| [`VEPOnset`](#visual-onset-paradigm-veponset) | Visual paradigm in which a checkerboard pattern is shown |
| [`VEPReversal`](#visual-pattern-reversal-paradigm-vepreversal) | Classic visual pattern-reversal paradigm, checkerboard reversing at 1 Hz |
| [`VEPSpatialFrequency`](#visual-spatial-frequency-paradigm-vepspatialfrequency) | Visual paradigm using checkerboards of varying spatial frequency |
| [`MRCPMotorExecution`](#motor-related-cortical-potential-paradigm-mrcpmotorexecution) | Cued wrist dorsiflexion + finger flexion movements |

---

## Resting-State EEG

Both the eyes-open and eyes-closed recordings are 5 minutes long. For visualization, the raw data were filtered from 0.5 to 40 Hz with a cascading 50 Hz notch filter.

As these are resting-state recordings with no stimuli, the trigger channel (`TRIG`/`Status`, see [Data Columns](#data-columns)) contains no markers and remains 0 throughout.

In both Example 1 plots, the trace visibly swings in at the start: this is the filter's step response, an expected transient as it settles in, not a physiological event.

Theta bursts (4-8 Hz) are visible at Fz in both examples: around 3 s in Example 1, and between 294 and 297 s in Example 2. As expected, alpha oscillations (8-12 Hz) are also more abundant during the eyes-closed condition.

<p align="center">
  <img src="Images/EyesOpenClosed/EyesOpen_Example1_LightMode.svg#gh-light-mode-only"
       alt="Eyes Open, Example 1"
       width="90%">
  <img src="Images/EyesOpenClosed/EyesOpen_Example1_DarkMode.svg#gh-dark-mode-only"
       alt="Eyes Open, Example 1"
       width="90%">
</p>

<p align="center">
  <img src="Images/EyesOpenClosed/EyesOpen_Example2_LightMode.svg#gh-light-mode-only"
       alt="Eyes Open, Example 2"
       width="90%">
  <img src="Images/EyesOpenClosed/EyesOpen_Example2_DarkMode.svg#gh-dark-mode-only"
       alt="Eyes Open, Example 2"
       width="90%">
</p>

<p align="center">
  <img src="Images/EyesOpenClosed/EyesClosed_Example1_LightMode.svg#gh-light-mode-only"
       alt="Eyes Closed, Example 1"
       width="90%">
  <img src="Images/EyesOpenClosed/EyesClosed_Example1_DarkMode.svg#gh-dark-mode-only"
       alt="Eyes Closed, Example 1"
       width="90%">
</p>

<p align="center">
  <img src="Images/EyesOpenClosed/EyesClosed_Example2_LightMode.svg#gh-light-mode-only"
       alt="Eyes Closed, Example 2"
       width="90%">
  <img src="Images/EyesOpenClosed/EyesClosed_Example2_DarkMode.svg#gh-dark-mode-only"
       alt="Eyes Closed, Example 2"
       width="90%">
</p>

The power spectrum was computed using Welch's method (5 s window, 0.5 s step size, giving a frequency resolution of 0.2 Hz) on the unfiltered data, and is shown from -10 to 30 dB over 0 to 40 Hz.

At Fz, both theta and alpha (8-12 Hz) activity are present in the eyes-open and eyes-closed conditions. As expected, alpha power is much stronger with eyes closed across all channels, and theta power is likewise increased.

<p align="center">
  <img src="Images/EyesOpenClosed/PowerSpectrum_LightMode.svg#gh-light-mode-only"
       alt="Resting-State Power Spectrum"
       width="85%">
  <img src="Images/EyesOpenClosed/PowerSpectrum_DarkMode.svg#gh-dark-mode-only"
       alt="Resting-State Power Spectrum"
       width="85%">
</p>

---

## Auditory Onset Paradigm (AEPOnset)

- **Stimulus:** 50 ms, 1000 Hz beep
- **Trials:** 50
- **ISI:** 1.15-1.85 s
- **Filtering:** 0.5-40 Hz bandpass with a cascading 50 Hz notch filter, applied zero-phase
- **Epoch:** -0.1 to 0.7 s relative to stimulus onset
- **Averaging:** across all trials
- **Trigger:** `TRIG` (CSV) / `Status` (BDF) is 1 when the auditory beep was played

In auditory paradigms such as this one, the evoked potential is typically recorded at fronto-central electrodes such as Fz or Cz, referenced against the mastoid (the same electrode used as GND, see [Hardware](#hardware)). It consists of a P1-N1-P2 complex, visible below at Fz.

<p align="center">
  <img src="Images/AEPOnset/AEP_Fz_LightMode.svg#gh-light-mode-only"
       alt="AEP Onset, Fz"
       width="65%">
  <img src="Images/AEPOnset/AEP_Fz_DarkMode.svg#gh-dark-mode-only"
       alt="AEP Onset, Fz"
       width="65%">
</p>

This P1-N1-P2 complex is visible across the fronto-central channels Fz, C3, Cz, and C4, as shown in the topography below.

<p align="center">
  <img src="Images/AEPOnset/AEP_Topo_LightMode.svg#gh-light-mode-only"
       alt="AEP Onset, Topography"
       width="85%">
  <img src="Images/AEPOnset/AEP_Topo_DarkMode.svg#gh-dark-mode-only"
       alt="AEP Onset, Topography"
       width="85%">
</p>

---

## Auditory Oddball Paradigm (AEPOddball)

In an oddball paradigm, a frequent "non-target" stimulus is interspersed with a rare "target" stimulus that the participant must attend to. Because the target is infrequent and behaviorally relevant, it evokes an additional late positive component, the P300, on top of the earlier sensory response. The trial window below shows an example of the target and non-target beeps used in this paradigm.

<p align="center">
  <img src="Images/AEPOddball/AEPOddball_Paradigm_LightMode.png#gh-light-mode-only"
       alt="AEP Oddball, Paradigm"
       width="45%">
  <img src="Images/AEPOddball/AEPOddball_Paradigm_DarkMode.png#gh-dark-mode-only"
       alt="AEP Oddball, Paradigm"
       width="45%">
</p>

- **Target:** 50 ms, 1000 Hz beep, 30 trials
- **Non-target:** 50 ms, 500 Hz beep, 210 trials
- **ISI:** 0.4-0.6 s
- **Filtering:** 0.5-40 Hz bandpass with a cascading 50 Hz notch filter, applied zero-phase
- **Epoch:** -0.1 to 0.7 s relative to stimulus onset
- **Averaging:** across all trials, separately for target and non-target
- **Trigger:** `TRIG` (CSV) / `Status` (BDF) is 1 when a target beep was played, and 2 when a non-target beep was played

For an oddball paradigm, the target is expected to evoke the same early P1-N1-P2 complex as the non-target, followed by a P3 (P300) that is much reduced or absent for the non-target. At Fz, this is exactly what is seen below: a clear P3 for the target that is largely missing for the non-target.

<p align="center">
  <img src="Images/AEPOddball/AEPOddball_Fz_LightMode.svg#gh-light-mode-only"
       alt="AEP Oddball, Fz"
       width="65%">
  <img src="Images/AEPOddball/AEPOddball_Fz_DarkMode.svg#gh-dark-mode-only"
       alt="AEP Oddball, Fz"
       width="65%">
</p>

This P3 (P300) response for the target, and its near-absence for the non-target, is visible across the fronto-central channels Fz, C3, Cz, and C4, as shown in the topography below.

<p align="center">
  <img src="Images/AEPOddball/AEPOddball_Topo_LightMode.svg#gh-light-mode-only"
       alt="AEP Oddball, Topography"
       width="85%">
  <img src="Images/AEPOddball/AEPOddball_Topo_DarkMode.svg#gh-dark-mode-only"
       alt="AEP Oddball, Topography"
       width="85%">
</p>

---

## Auditory Paired-Click Paradigm (AEPPairedClick)

The paired-click paradigm (also known as the conditioning-testing or S1-S2 paradigm) is a classical measure of auditory sensory gating: two identical clicks, S1 and S2, are presented in close succession, and having just processed S1 leaves the neural generators transiently refractory, so the response to S2 is normally suppressed. This S1-S2 suppression reflects an early, pre-attentive filtering mechanism that keeps redundant input from overwhelming downstream cortical processing. The trial window below shows an example of the S1/S2 click pair used in this paradigm.

<p align="center">
  <img src="Images/AEPPairedClick/AEPPairedClick_Paradigm_LightMode.png#gh-light-mode-only"
       alt="AEP Paired Click, Paradigm"
       width="45%">
  <img src="Images/AEPPairedClick/AEPPairedClick_Paradigm_DarkMode.png#gh-dark-mode-only"
       alt="AEP Paired Click, Paradigm"
       width="45%">
</p>

Reduced sensory gating has been studied as a marker of dysfunction in several conditions: most consistently in schizophrenia (also seen in unaffected relatives, supporting its use as a candidate endophenotype), and to a lesser extent in bipolar disorder, PTSD, and Alzheimer's disease/other dementias; it can also be transiently disrupted by sleep deprivation in healthy individuals.

- **S1 (First Click):** 50 ms, 1000 Hz beep, 50 trials
- **S2 (Second Click):** 50 ms, 1000 Hz beep, 50 trials
- **ISI:** a fixed 0.5 s gap between the S1 and S2 onset within each pair, and a 3.7-5.7 s gap between successive pairs (i.e., from one S1 onset to the next)
- **Filtering:** 0.5-40 Hz bandpass with a cascading 50 Hz notch filter, applied zero-phase
- **Epoch:** -0.1 to 0.7 s relative to each click onset, baseline-corrected using the 100 ms preceding stimulus onset
- **Averaging:** across all trials, separately for S1 and S2
- **Trigger:** `TRIG` (CSV) / `Status` (BDF) is 1 for S1 and 2 for S2

At Cz, the vertex electrode at which the auditory sensory-gating response is typically most pronounced, S1 evokes the expected P50-N100-P200 complex. For S2, the same sequence of components reoccurs but is attenuated: the P50 is reduced in amplitude, the N100 is reduced and slightly delayed relative to S1, and the P200 is likewise reduced, consistent with normal sensory gating.

<p align="center">
  <img src="Images/AEPPairedClick/AEPPairedClick_Cz_LightMode.svg#gh-light-mode-only"
       alt="AEP Paired Click, Cz"
       width="65%">
  <img src="Images/AEPPairedClick/AEPPairedClick_Cz_DarkMode.svg#gh-dark-mode-only"
       alt="AEP Paired Click, Cz"
       width="65%">
</p>

This gating of the S2 response relative to S1 is visible across the fronto-central channels Fz, C3, Cz, and C4, as shown in the topography below.

<p align="center">
  <img src="Images/AEPPairedClick/AEPPairedClick_Topo_LightMode.svg#gh-light-mode-only"
       alt="AEP Paired Click, Topography"
       width="85%">
  <img src="Images/AEPPairedClick/AEPPairedClick_Topo_DarkMode.svg#gh-dark-mode-only"
       alt="AEP Paired Click, Topography"
       width="85%">
</p>

---

## Visual Onset Paradigm (VEPOnset)

- **Stimulus:** checkerboard pattern shown for 150 ms
- **Trials:** 50
- **ISI:** 0.6-0.8 s
- **Filtering:** 0.5-40 Hz bandpass with a cascading 50 Hz notch filter, applied zero-phase
- **Epoch:** -0.1 to 0.7 s relative to stimulus onset
- **Averaging:** across all trials
- **Trigger:** `TRIG` (CSV) / `Status` (BDF) is 1 when the checkerboard was shown

For pattern-onset paradigms like this one, the evoked potential is expected at more posterior and occipital channels, especially POz or Oz (Oz was not recorded in this montage), and typically consists of a C1 (positive, around 75 ms), C2 (negative, around 100 ms), and C3 (positive, around 200 ms). The image below shows POz, referenced against the right mastoid.

<p align="center">
  <img src="Images/VEPOnset/VEPOnset_POz_LightMode.svg#gh-light-mode-only"
       alt="VEP Onset, POz"
       width="65%">
  <img src="Images/VEPOnset/VEPOnset_POz_DarkMode.svg#gh-dark-mode-only"
       alt="VEP Onset, POz"
       width="65%">
</p>

The potential is typically shown for POz or Oz bipolar referenced against Fz, which is the case in the second image below. This makes the evoked potential more distinct, as can be seen below.

<p align="center">
  <img src="Images/VEPOnset/VEPOnset_POz-Fz_LightMode.svg#gh-light-mode-only"
       alt="VEP Onset, POz-Fz"
       width="65%">
  <img src="Images/VEPOnset/VEPOnset_POz-Fz_DarkMode.svg#gh-dark-mode-only"
       alt="VEP Onset, POz-Fz"
       width="65%">
</p>

The topography plot below is again referenced against the right mastoid, just like the first (POz) image above.

<p align="center">
  <img src="Images/VEPOnset/VEPOnset_Topo_LightMode.svg#gh-light-mode-only"
       alt="VEP Onset, Topography"
       width="85%">
  <img src="Images/VEPOnset/VEPOnset_Topo_DarkMode.svg#gh-dark-mode-only"
       alt="VEP Onset, Topography"
       width="85%">
</p>

---

## Visual Pattern-Reversal Paradigm (VEPReversal)

A checkerboard pattern is shown for 500 ms, then replaced by its contrast-inverted version for another 500 ms, before returning to the original, and so on. Since one full cycle (500 ms + 500 ms) takes 1 second, this is commonly known as 1 Hz pattern-reversal VEP. The image below illustrates one such reversal.

<p align="center">
  <img src="Images/VEPReversal/VEPReversal_Paradigm_LightMode.png#gh-light-mode-only"
       alt="VEP Reversal, Paradigm"
       width="70%">
  <img src="Images/VEPReversal/VEPReversal_Paradigm_DarkMode.png#gh-dark-mode-only"
       alt="VEP Reversal, Paradigm"
       width="70%">
</p>

- **Stimulus:** checkerboard pattern reversing every 500 ms (1 Hz pattern reversal)
- **Trials:** 100 reversals
- **ISI:** none; the checkerboard and its inverse simply alternate continuously
- **Filtering:** 0.5-40 Hz bandpass with a cascading 50 Hz notch filter, applied zero-phase
- **Epoch:** -0.1 to 0.7 s relative to each reversal
- **Averaging:** across all 100 reversals
- **Trigger:** `TRIG` (CSV) / `Status` (BDF) is 1 when the checkerboard reversed (i.e., at each switch)

As with the onset paradigm, the evoked potential for pattern-reversal stimuli is expected at more posterior channels, especially POz or Oz (again, Oz was not recorded in this montage). The image below shows POz, referenced against the right mastoid.

<p align="center">
  <img src="Images/VEPReversal/VEPReversal_POz_LightMode.svg#gh-light-mode-only"
       alt="VEP Reversal, POz"
       width="65%">
  <img src="Images/VEPReversal/VEPReversal_POz_DarkMode.svg#gh-dark-mode-only"
       alt="VEP Reversal, POz"
       width="65%">
</p>

POz is again typically bipolar referenced against Fz, shown in the second image below, which again yields a clearer evoked potential. For pattern-reversal paradigms, this waveform is expected to show an N75 (negative, around 75 ms), P100 (positive, around 100 ms), and N135 (negative, around 135 ms).

<p align="center">
  <img src="Images/VEPReversal/VEPReversal_POz-Fz_LightMode.svg#gh-light-mode-only"
       alt="VEP Reversal, POz-Fz"
       width="65%">
  <img src="Images/VEPReversal/VEPReversal_POz-Fz_DarkMode.svg#gh-dark-mode-only"
       alt="VEP Reversal, POz-Fz"
       width="65%">
</p>

Looking at the POz-Fz waveform above and the topography plot below (again referenced against the right mastoid), the N75-P100-N135 complex is clearly visible. There is also a further response starting at around 600 ms: since the pattern reverses every 500 ms, the next reversal's own P100 begins to emerge as the epoch continues past that point. This later deflection is therefore not a separate phenomenon, but simply the start of the response to the following reversal.

<p align="center">
  <img src="Images/VEPReversal/VEPReversal_Topo_LightMode.svg#gh-light-mode-only"
       alt="VEP Reversal, Topography"
       width="85%">
  <img src="Images/VEPReversal/VEPReversal_Topo_DarkMode.svg#gh-dark-mode-only"
       alt="VEP Reversal, Topography"
       width="85%">
</p>

---

## Visual Spatial Frequency Paradigm (VEPSpatialFrequency)

Five checkerboards differing in spatial frequency were shown in random order for 150 ms each. The image below illustrates the different spatial frequencies used.

<p align="center">
  <img src="Images/VEPSpatialFrequency/VEPSF_Paradigm_LightMode.png#gh-light-mode-only"
       alt="VEP Spatial Frequency, Paradigm"
       width="90%">
  <img src="Images/VEPSpatialFrequency/VEPSF_Paradigm_DarkMode.png#gh-dark-mode-only"
       alt="VEP Spatial Frequency, Paradigm"
       width="90%">
</p>

- **Stimulus:** five checkerboards of differing spatial frequency, shown in random order for 150 ms
- **Trials:** 30 per stimulus (150 total)
- **ISI:** 0.6-0.8 s
- **Filtering:** 0.5-40 Hz bandpass with a cascading 50 Hz notch filter, applied zero-phase
- **Epoch:** -0.1 to 0.7 s relative to stimulus onset
- **Averaging:** across all trials, separately per spatial frequency
- **Trigger:** `TRIG` (CSV) / `Status` (BDF) is 1 to 5, encoding spatial frequency from lowest to highest, when the checkerboard was shown

As with the other visual paradigms, the evoked potential is expected at more posterior channels, especially POz or Oz. The image below shows POz, referenced against the right mastoid.

<p align="center">
  <img src="Images/VEPSpatialFrequency/VEPSF_POz_LightMode.svg#gh-light-mode-only"
       alt="VEP Spatial Frequency, POz"
       width="65%">
  <img src="Images/VEPSpatialFrequency/VEPSF_POz_DarkMode.svg#gh-dark-mode-only"
       alt="VEP Spatial Frequency, POz"
       width="65%">
</p>

Applying a common average reference (CAR) instead reveals something interesting: the N100 and P200 responses increase in amplitude with increasing spatial frequency, as shown below.

<p align="center">
  <img src="Images/VEPSpatialFrequency/VEPSF_POz-CAR_LightMode.svg#gh-light-mode-only"
       alt="VEP Spatial Frequency, POz-CAR"
       width="65%">
  <img src="Images/VEPSpatialFrequency/VEPSF_POz-CAR_DarkMode.svg#gh-dark-mode-only"
       alt="VEP Spatial Frequency, POz-CAR"
       width="65%">
</p>

This effect is highly localized to POz in the common-average-referenced topography plot below, though it would be expected at Oz as well (which was not recorded in this montage), since both channels overlie the primary visual cortex (V1). This spatial-frequency dependence of the N100/P200 amplitude is a well-known phenomenon in visual neuroscience.

<p align="center">
  <img src="Images/VEPSpatialFrequency/VEPSF_Topo_LightMode.svg#gh-light-mode-only"
       alt="VEP Spatial Frequency, Topography"
       width="85%">
  <img src="Images/VEPSpatialFrequency/VEPSF_Topo_DarkMode.svg#gh-dark-mode-only"
       alt="VEP Spatial Frequency, Topography"
       width="85%">
</p>

---

## Motor-Related Cortical Potential Paradigm (MRCPMotorExecution)

Movement-related cortical potentials (MRCPs) are slow, low-amplitude (few-µV) cortical potentials that build up around the planning and execution of a movement, generated primarily over (pre-)motor cortex. When a movement is entirely self-paced, this classically appears as a slow negative ramp beginning well before movement onset (the Bereitschaftspotential, or readiness potential). Here, movement was instead cued: two crosses shown on screen gradually rotated toward each other, and the trigger was sent at the moment they fully overlapped. Because this cue ramps up continuously and predictably rather than appearing abruptly, the exact moment of overlap could be anticipated, so movement followed the trigger with only minimal reaction delay. The image below illustrates the full trial sequence.

<p align="center">
  <img src="Images/MRCPMotorExecution/MRCP_Paradigm_LightMode.svg#gh-light-mode-only"
       alt="MRCP Motor Execution, Paradigm"
       width="85%">
  <img src="Images/MRCPMotorExecution/MRCP_Paradigm_DarkMode.svg#gh-dark-mode-only"
       alt="MRCP Motor Execution, Paradigm"
       width="85%">
</p>

The executed movement was a wrist dorsiflexion combined with finger flexion, palm facing down, performed with minimal force to avoid introducing movement artifacts. The position was held for the duration of the HOLD phase and released as soon as the crosses were seen to fade.

- **Movement:** wrist dorsiflexion + finger flexion, palm down, performed with minimal force to avoid artifacts
- **Cue:** two crosses rotating from 45° to 90° over 2.0-3.0 s (jittered) until fully overlapping, at which point the movement trigger was sent; the position was then held for 2.0 s and released once the crosses were seen to fade
- **Trials:** 50
- **Filtering:** 0.3-5 Hz bandpass with a cascading 50 Hz notch filter, applied zero-phase
- **Epoch:** -2 to 2 s relative to the movement trigger
- **Averaging:** across all trials
- **Trigger:** `TRIG` (CSV) / `Status` (BDF) is 1 at the moment the crosses fully overlapped, cueing movement execution

At Cz, a pronounced negative deflection follows the movement trigger, consistent with the motor potential generated during movement execution, before recovering into a positive rebound accompanied by rhythmic oscillatory activity while the position was held.

<p align="center">
  <img src="Images/MRCPMotorExecution/MRCPMotorExecution_Cz_LightMode.svg#gh-light-mode-only"
       alt="MRCP Motor Execution, Cz"
       width="65%">
  <img src="Images/MRCPMotorExecution/MRCPMotorExecution_Cz_DarkMode.svg#gh-dark-mode-only"
       alt="MRCP Motor Execution, Cz"
       width="65%">
</p>

This motor potential is largest over the central and centro-parietal channels C3, Cz, C4, and Pz, consistent with the underlying sensorimotor generators, and comparatively weak at Fz and the occipital channels, as shown in the topography below.

<p align="center">
  <img src="Images/MRCPMotorExecution/MRCPMotorExecution_Topo_LightMode.svg#gh-light-mode-only"
       alt="MRCP Motor Execution, Topography"
       width="85%">
  <img src="Images/MRCPMotorExecution/MRCPMotorExecution_Topo_DarkMode.svg#gh-dark-mode-only"
       alt="MRCP Motor Execution, Topography"
       width="85%">
</p>

MRCPs are not exclusive to overt movement execution: motor imagery, i.e., imagining the performance of a movement without actually executing it, can elicit a similar cortical potential. The `MRCPMotorImagery` dataset was recorded using the same paradigm and timing described above, except that the participant imagined performing the wrist dorsiflexion + finger flexion movement instead of actually executing it. A similar central negative deflection following the trigger, followed by a positive rebound, can be observed here as well, as shown in the topography below.

<p align="center">
  <img src="Images/MRCPMotorImagery/MRCPMotorImagery_Topo_LightMode.svg#gh-light-mode-only"
       alt="MRCP Motor Imagery, Topography"
       width="85%">
  <img src="Images/MRCPMotorImagery/MRCPMotorImagery_Topo_DarkMode.svg#gh-dark-mode-only"
       alt="MRCP Motor Imagery, Topography"
       width="85%">
</p>

Because MRCPs are very low-amplitude, low-frequency (0.3-5 Hz) potentials, they are considerably more susceptible to slow baseline drift, motion artifacts, and impedance instability than the higher-frequency evoked potentials elsewhere in this repository. Obtaining a clean MRCP recording therefore requires extra care in skin preparation and electrode contact quality, particularly when using dry electrodes such as the g.SAHARA electrodes used throughout this dataset (see [Hardware](#hardware)).

---

## License

This dataset is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** license. See the [LICENSE](LICENSE) file or <https://creativecommons.org/licenses/by-nc-sa/4.0/>.

- **Attribution:** you must give appropriate credit to the source of the data (g.tec medical engineering GmbH, Unicorn BCI Core-8 EEG Datasets), provide a link to the license, and indicate if changes were made.
- **NonCommercial:** the data may not be used for commercial purposes.
- **ShareAlike:** derivative works must be shared under the same license.
