# DIVER Project

We build foundation models for brain recordings: intracranial EEG (iEEG) and scalp EEG.

## Model lineage

**DIVER-0** (2025) → **DIVER-1** (2025) → **DIVER-1.5** (2026)

| Model | Recordings | What it introduced |
|---|---|---|
| **DIVER-0** | Scalp EEG | Attention across all channels and time points at once, with results that don't depend on channel order |
| **DIVER-1** | iEEG | Pretraining at scale (5,310 hours) by reconstructing masked signal, for any electrode layout |
| **DIVER-1.5** | iEEG | A new training objective: predict which electrode each signal came from |

## Papers

| Paper | Venue | Code and models |
|---|---|---|
| **DIVER-0:** [A Fully Channel Equivariant EEG Foundation Model](https://arxiv.org/abs/2507.14141) | ICML 2025 GenBio workshop (spotlight) | |
| **DIVER-1:** [Scaling Intracranial EEG Foundation Models for Transferable Representations](https://arxiv.org/abs/2512.19097) | arXiv preprint | [Code](https://github.com/DIVER-Project/DIVER-1), [models](https://huggingface.co/DIVER-Project/DIVER-1) |
| **DIVER-1.5** (also called PUPPET): [Rethinking Self-Supervised Learning for Intracranial EEG: Electrode-Origin Prediction](https://openreview.net/forum?id=JRCs5DMSdV) | ICLR 2027 | Coming soon |
| [Decoding Working Memory Set Size from Human Spikes and Intracranial EEG with a Multimodal Model](https://openreview.net/pdf?id=yI1wfpT9Tb) | AAAI 2027 workshop "Neuro for AI & AI for Neuro: Towards Multi-Modal Natural Intelligence" (NeuroAI 2.0), poster | |

## DIVER-1

A self-supervised iEEG foundation model, pretrained on 5,310 hours of ECoG and SEEG.

| Resource | Link |
|---|---|
| **Paper** | [arXiv 2512.19097](https://arxiv.org/abs/2512.19097) |
| **Code** | [DIVER-Project/DIVER-1](https://github.com/DIVER-Project/DIVER-1) |
| **Models** | [Hugging Face: DIVER-Project/DIVER-1](https://huggingface.co/DIVER-Project/DIVER-1) |
| **Neuroprobe fork** | [DIVER-Project/neuroprobe](https://github.com/DIVER-Project/neuroprobe), needed to run the Neuroprobe benchmark with DIVER-1 |

### Which model should I use?

| Model | File | Trained on | Size |
|---|---|---|---|
| **DIVER-1-0.1s** (0.1 s patches) | `ieeg_pretrained_weights.pt` | iEEG | 12.72M |
| **DIVER-1-1s** (1 s patches) | `ieeg_1s_pretrained_weights.pt` | iEEG | 13.03M |
| **Joint 1 s model** (from [arXiv v2](https://arxiv.org/abs/2512.19097v2), not in the current version) | `i_eeg_pretrained_weights.pt` | iEEG + scalp EEG | 51.36M |

In the paper, DIVER-1-0.1s did best on Neuroprobe (short 1 s windows) and DIVER-1-1s did best on MAYO seizure detection (6 s windows).
