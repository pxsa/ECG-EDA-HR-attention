# Multimodal Stress-Phase Recognition

Evaluating attention-based fusion of cardiac and electrodermal information using the **QoL_Stress dataset (v1.1.0)**.

The study compares classical models, a multilayer perceptron (MLP), and compact attention models using participant-separated evaluation on **59 participants**.

### I would publish the code after my paper get published ;)

## Results

| Model / Input | Balanced Accuracy |
|---|---:|
| Logistic regression — ECG + EDA | 64.7% |
| Logistic regression — ECG + EDA + HR context | 74.3% |
| Logistic regression — EDA + HR context | 77.4% |
| MLP ensemble | 74.9% |
| Attention ensemble | 75.1% |

Adding HR context improved performance. Attention did not demonstrate a clear advantage over the matched MLP.

## Run

Requires Python 3.12. Download the dataset separately, then run:

```bash
pip install -r requirements.txt
python run_all.py --data-zip "/path/to/qol-stress-1.1.0.zip"
```

## Contents

- Feature extraction and data-quality checks
- Participant-grouped model evaluation
- Attention, ensembling, and input-removal experiments
- Saved predictions, result tables, and plots

## Limitations

The target is experimental relaxation versus stress-induction phase, not a clinical diagnosis or validated individual stress level. Findings are limited by the small cohort, fixed phase order, and uncertain sensor synchronization.
