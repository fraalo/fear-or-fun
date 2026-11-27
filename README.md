# Fear or Fun? Physiological Signals for High-Arousal Emotions of Opposite Valence

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-SVM%20%7C%20RF-f7931e)
![NeuroKit2](https://img.shields.io/badge/NeuroKit2-signal%20processing-6a5acd)

Research project for the **Affective Computing** course (University of Oulu, 2026),
by **Francesca Lonardo** and **Van-Anh Diep**.
📄 Full report: [`report/fear_or_fun_report.pdf`](report/fear_or_fun_report.pdf)

## Why this project

Physiological signals such as skin conductance, heart rate and respiration are widely
used for emotion recognition, but they mainly reflect **arousal** (how activated a
person is), not **valence** (whether the experience is pleasant or unpleasant). A system
built on them may therefore confuse two equally intense emotions of opposite valence,
such as **fear** and **amusement**, or separate them for the wrong reason: if one is
simply more intense, a signal that only tracks intensity can still classify well.

Using the [CASE dataset](https://doi.org/10.1038/s41597-019-0209-0) (30 participants,
8 signals recorded while watching amusing, boring, relaxing and scary videos), we ask:

1. **Which physiological signals, alone, distinguish fear-like from amusement-like states?**
2. **Which combination of signals works best?**

and, beyond classification scores, whether each signal captures the *type* of emotion
or only its *intensity*.

## Key findings

- **Skin conductance (GSR) is the best single signal**: macro-F1 **0.69** with video
  labels and **0.78** with self-reported labels, above chance for 28 of 30 participants.
- **Much of its advantage comes from intensity, not valence.** Fear-like windows were
  reported as far more intense (mean arousal 7.6 vs 5.7). When arousal is matched between
  the two classes, GSR drops from 0.78 to 0.61.
- **Facial EMG is the only signal related to valence at equal arousal**: corrugator
  activity keeps its performance (0.79) on arousal-matched windows, and zygomaticus
  activity increases with valence in 28 of 30 participants (median partial ρ = 0.39).
- **Combining an intensity signal with a valence signal works best**: nested selection
  almost always chose GSR + respiration + zygomaticus EMG (macro-F1 **0.825**), although
  no combination was significantly better than GSR alone with 30 participants.

![Single-signal results](figures/single_signal_macro_f1.png)

*Macro-F1 of each signal alone (nested leave-one-subject-out). A: labels from the video
category; B: labels from the participants' own valence–arousal ratings.*

## Approach

**Two views of emotion → two labels.** Every analysis is repeated with
(A) the *intended* emotion (video category: amusing vs scary) and
(B) the *experienced* emotion (high-arousal quadrants of the participants' continuous
joystick ratings: amusement-like HAHV vs fear-like HALV).

**Signals and features.** ECG, BVP, GSR, respiration, skin temperature and facial/trapezius
EMG are downsampled and cleaned with NeuroKit2, then cut into 10, 20 and 30 s windows;
22 features are computed per window (e.g., GSR tonic level and slope, SCR count and
amplitude, heart rate and HRV, breathing rate and amplitude, EMG median and variability).

**Evaluation on unseen people.** All models are tested with **nested
leave-one-subject-out** cross-validation: window length, classifier (SVM or random
forest) and hyperparameters are chosen only on the 29 training participants, so the test
participant is never seen. We report pooled macro-F1 with 95% bootstrap confidence
intervals and per-participant Wilcoxon tests with Bonferroni correction.

**Control analyses** (single-signal notebook, Section 7): arousal-matched subsets,
partial correlations of each feature with valence at equal arousal (and vice versa),
removal of the arousal-explained part of each feature, and tests on videos never used
for training.

**Combinations** (combinations notebook): early fusion of physiologically motivated
groups, leave-one-signal-out ablation, late fusion over all 255 signal subsets (exploratory),
and nested greedy forward selection.

<p align="center">
  <img src="figures/arousal_by_class.png" width="45%" alt="Reported arousal by class">
  <img src="figures/feature_correlations.png" width="30%" alt="Feature correlations with arousal and valence">
</p>

*Left: fear-like windows (HALV) are reported as much more intense than amusement-like ones
(HAHV). Right: median correlation of each feature with reported arousal and valence.*

## Repository structure

```
├── notebooks/
│   ├── 01_single_signals_and_controls.ipynb   # data, labels, processing, features,
│   │                                          # single-signal classification, control analyses
│   └── 02_signal_combinations.ipynb           # fusion, ablation, nested signal selection
├── figures/                                   # figures used in this README
├── report/fear_or_fun_report.pdf              # full research report
└── requirements.txt
```

## Running the notebooks

The notebooks were run on **Kaggle**. To reproduce them:

1. Download the CASE dataset (interpolated version, physiological and annotation files)
   from the [official data record](https://doi.org/10.1038/s41597-019-0209-0) and add it
   to a Kaggle notebook as input data. The code looks for the CSV files under
   `/kaggle/input/` and writes results to `/kaggle/working/`.
2. Run `01_single_signals_and_controls.ipynb` first: it builds `features.csv`, which the
   combinations notebook also uses.
3. To run locally instead, install the requirements (`pip install -r requirements.txt`) and
   change the input and output paths at the top of the notebooks.

The dataset is not included in this repository.

## Authors and contributions

- **Francesca Lonardo**: single-signal analysis (data exploration, labelling, signal
  processing, features, classification and control analyses).
- **Van-Anh Diep**: analysis of combinations of signals.

The report was written jointly; see its *Contributions of the Authors* section for details.

## Reference

K. Sharma, C. Castellini, E. L. van den Broek, A. Albu-Schaeffer and F. Schwenker,
"A dataset of continuous affect annotations and physiological signals for emotion analysis",
*Scientific Data*, 6, 196 (2019).
