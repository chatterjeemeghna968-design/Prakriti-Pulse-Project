# Prakriti Pulse: Seasonal Classification of Rabindra Sangeet Lyrics using Hybrid BERT Architecture

![IEEE CIACON 2026](https://img.shields.io/badge/IEEE-CIACON%202026-blue)
![Python](https://img.shields.io/badge/Python-3.x-brightgreen)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-ee4c2c)
![HuggingFace](https://img.shields.io/badge/Transformers-Bangla--BERT--Base-yellow)
![Test Accuracy](https://img.shields.io/badge/Test%20Accuracy-93.33%25-success)

**Prakriti Pulse** is a deep learning framework designed to classify Rabindranath Tagore's *Prakriti Parjaay* (Nature Phase) lyrics into the six traditional Bengali seasons: **গ্রীষ্ম (Summer)**, **বর্ষা (Monsoon)**, **শরৎ (Autumn)**, **হেমন্ত (Late Autumn)**, **শীত (Winter)**, and **বসন্ত (Spring)**.

Published in the *2026 International Conference on Computing, Intelligence, and Applications (CIACON)*  
**DOI:** [10.1109/CIACON70148.2026.11689178](https://doi.org/10.1109/CIACON70148.2026.11689178)

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `RABINDRA_SANGEET_HYBRID_BERT.ipynb` | Complete Google Colab notebook covering data augmentation, preprocessing, model training, evaluation, and inference |
| `final merged dataset (600).xlsx` | Balanced 600-sample dataset (100 lyrics per season) obtained after back-translation augmentation and downsampling |
| `train_dataset (1).xlsx` | Training split (70% — 420 samples) |
| `validation_dataset.xlsx` | Validation split (15% — 90 samples) |
| `test_dataset.xlsx` | Testing split (15% — 90 samples) |

---

## Dataset and Augmentation

Original lyrics were sourced from Tagore Web (*Prakriti Parjaay*). Because Tagore's seasonal compositions are heavily imbalanced across classes, **back-translation** (`deep-translator` / `GoogleTranslator`) was applied to expand underrepresented classes to **100 unique samples each**, while *Monsoon* (`বর্ষা`, 115 → 100) was randomly downsampled to construct a balanced **600-sample corpus**.

| Season | Bengali | Balanced Samples | Split (Train / Val / Test) |
| :--- | :---: | :---: | :---: |
| Summer | গ্রীষ্ম | 100 | 70 / 15 / 15 |
| Monsoon | বর্ষা | 100 | 70 / 15 / 15 |
| Autumn | শরৎ | 100 | 70 / 15 / 15 |
| Late Autumn | হেমন্ত | 100 | 70 / 15 / 15 |
| Winter | শীত | 100 | 70 / 15 / 15 |
| Spring | বসন্ত | 100 | 70 / 15 / 15 |

---

## Model Architecture

The **Hybrid BanglaBERT–BiLSTM** architecture combines global contextual embeddings with sequential modeling to capture both thematic metaphors and local rhythmic patterns in poetic Bangla text:

1. **Encoder:** `sagorsarker/bangla-bert-base` (768-dimensional contextual embeddings)
2. **Sequence Layer:** Bidirectional LSTM (`hidden_size=256`, yielding 512-dimensional concatenated forward and backward hidden states)
3. **Regularization:** Dropout (`0.4`)
4. **Classifier:** Fully connected linear layer (`512 → 6`) followed by Softmax for class probability estimation and confidence scoring

### Training Configuration
- **Max Sequence Length:** `256`
- **Optimizer:** `AdamW` (`lr = 2e-5`)
- **Loss Function:** `CrossEntropyLoss`
- **Batch Size:** `8` (notebook configuration)
- **Early Stopping:** `patience = 3` (triggered at Epoch 8)
- **Hardware:** NVIDIA T4 GPU (Google Colab)

---

## Results

Performance was evaluated on the unseen **90-sample test set** (15 samples per season):

- **Train Accuracy:** `100.00%`
- **Validation Accuracy:** `90.00%`
- **Test Accuracy:** `93.33%`
- **Macro / Weighted F1-Score:** `0.93`

| Season | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| গ্রীষ্ম (Summer) | 1.00 | 1.00 | 1.00 | 15 |
| বর্ষা (Monsoon) | 0.93 | 0.87 | 0.90 | 15 |
| শরৎ (Autumn) | 0.86 | 0.80 | 0.83 | 15 |
| হেমন্ত (Late Autumn) | 0.93 | 0.93 | 0.93 | 15 |
| শীত (Winter) | 1.00 | 1.00 | 1.00 | 15 |
| বসন্ত (Spring) | 0.88 | 1.00 | 0.94 | 15 |
| **Weighted Avg** | **0.93** | **0.93** | **0.93** | **90** |

*Note: Minor misclassifications occurred primarily between Autumn (শরৎ) and Spring (বসন্ত), which share poetic imagery such as blooming flowers (`বিকাশ`) and gentle breezes (`মলয়`).*

---

## How to Run

1. `RABINDRA_SANGEET_HYBRID_BERT.ipynb` can be opened in **Google Colab** (a T4 GPU runtime is recommended).
2. Required dependencies are installed via the following command:

```bash
pip install torch transformers scikit-learn pandas openpyxl deep-translator matplotlib seaborn
```
   ## Citation

If you use this code or dataset in your research, please cite:

```bibtex
@inproceedings{chatterjee2026prakriti,
  title     = {Prakriti Pulse: Seasonal Classification of Rabindra Sangeet Lyrics using Hybrid BERT Architecture},
  author    = {Chatterjee, Meghna and Ghosh, Ahona and Sarkar, Rangon and Srivastava, Tejashri Chate and Saha, Nitu and Roy, Siddhartha and Das, Suchanda Chatterjee and Das, Sayantani},
  booktitle = {2026 International Conference on Computing, Intelligence, and Applications (CIACON)},
  year      = {2026},
  publisher = {IEEE},
  doi       = {10.1109/CIACON70148.2026.11689178}
}
```
