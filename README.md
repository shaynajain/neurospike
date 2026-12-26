# NeuroSpike

A benchmark of event-driven EEG encoding for motor imagery decoding.

Can we discard most EEG samples without losing the information needed to distinguish imagined left- and right-hand movements? I compared fixed and adaptive delta encoding with conventional and spiking neural networks on EEG from 106 participants.

## Results

Held-out test set: 21 unseen participants, 943 trials. Both event encoders were calibrated to a 10% input budget on training data.

| Model | Encoding | Accuracy | Macro F1 | Input density |
|---|---|---:|---:|---:|
| CSP + LDA | Continuous | 63.52% | 0.635 | 100% |
| GRU | Continuous | 62.35% | 0.618 | 100% |
| Temporal CNN | Continuous | 62.35% | 0.622 | 100% |
| Temporal CNN | Fixed | 57.16% | 0.571 | 12.08% |
| Temporal CNN | Adaptive | 61.93% | 0.618 | 10.46% |
| Temporal SNN | Continuous | **65.96%** | 0.657 | 100% |
| Temporal SNN | Fixed | 54.29% | 0.543 | 12.08% |
| Temporal SNN | Adaptive | 58.43% | 0.580 | 10.46% |

![Expanded experiment results](figures/final_results.png)

## Key findings

- Adaptive encoding retained 61.93% CNN accuracy using 89.54% fewer input positions, a 0.42 percentage-point accuracy drop from continuous input.
- Across test participants, adaptive event density ranged from 1.29–13.52%, versus 0–33.28% for fixed encoding.
- The SNN performed best with continuous EEG but lost more accuracy than the CNN under sparsification.

## Method

Fixed delta encoding emits signed events when voltage changes exceed a constant threshold. Adaptive encoding adjusts that threshold using recent channel activity. The temporal SNN uses causal convolution, LIF neurons, surrogate gradients and spike-count decoding; the temporal CNN uses the same convolution and readout dimensions.

## Experiments

| Experiment | Participants | Focus |
|---|---:|---|
| [Pilot](results/pilot/) | 10 | [Event budgets](figures/neurospike_budget_experiments.png), [noise/dropout](figures/neurospike_robustness.png), [decoding over time](figures/neurospike_latency.png) |
| [Expanded](results/expanded/) | 106 | Cross-participant decoding and matched CNN/SNN comparison |

## Dataset

[PhysioNet EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/). Runs 4, 8 and 12; 21 sensorimotor channels at 160 Hz; 8–30 Hz causal bandpass; three-second windows. Participant split: 64 train, 21 validation, 21 test.

## Usage

```bash
pip install -r requirements.txt
jupyter notebook notebooks/NeuroSpike.ipynb
```

The notebook downloads EEG recordings and trains the expanded models. Original CSVs, plots, checkpoints and preprocessing statistics are included; reruns write to `runs/expanded/`. The original pilot notebook was not retained.

## Limitations

Event density measures input sparsity, not hardware energy or bandwidth. The archived expanded run accidentally reused the same initialization seed across the three labelled runs; the notebook now fixes that reset and restores missing helpers, but independent runs have not been rerun or verified.
