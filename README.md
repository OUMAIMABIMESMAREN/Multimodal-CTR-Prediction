# Multimodal CTR Prediction on MicroLens-1M

Solution for the **MMIR Multimodal CTR Prediction Challenge** (WWW 2025 EReL@MIR Workshop).
The project learns multimodal item embeddings from text and images (Task 1) and uses them in a click-through-rate model (Task 2).

![Graphical abstract](Graphical_Abstract.png)

## Overview

| | |
|---|---|
| Dataset | MicroLens-1M |
| Task 1 | Multimodal item embedding (128 dimensions) |
| Task 2 | Multimodal CTR prediction |
| Metric | AUC |
| Best validation AUC | **0.73** |

## Challenge Tasks

- **Task 1: Multimodal Item Embedding.** Build a 128-d embedding for every item from its text, cover image and user history. Open-source encoders only, no outside data.
- **Task 2: Multimodal CTR Prediction.** Predict the click probability (pCTR) using the item embeddings and user click data. One neural network only, trained end-to-end.

The two models are kept separate (cascaded): the embeddings are learned first and stay frozen in the CTR model.

## Dataset

| File | Content |
|---|---|
| `train.parquet` | Click logs: user, candidate item, 50-item history, likes/views level, label |
| `valid.parquet` | 340,220 labeled rows (20% clicks) |
| `test_unlabeled.parquet` | Rows to predict pCTR for |
| `item_info.parquet` | Item id, tags, provided 128-d embedding |
| `item_raw_feature.parquet` | BERT text features (768-d) and CLIP RN50 image features (1024-d) |

The dataset is not included in this repository. Download it from the challenge page.

## Method

### Task 1: Multimodal autoencoder
1. Load BERT (768-d) and CLIP RN50 (1024-d) features for 91,717 items.
2. L2-normalize each modality (their scales differ).
3. Encode each modality to 128-d, concatenate, and fuse into a single 128-d embedding.
4. Two decoders reconstruct the original text and image vectors (self-supervised, MSE loss).
5. Add a zero row for the padding item (id 0). Final table: **91,718 × 128**.

Training: AdamW (lr 1e-3, weight decay 1e-5), batch size 512, 20 epochs. Reconstruction loss: 0.000632 → 0.000196.

### Task 2: CTR model (DIN-style)
- Each item is represented by the frozen Task 1 embedding, a learnable item-ID embedding and a tag embedding.
- Target attention weighs the user's last 50 items by relevance to the candidate.
- Likes and views levels are embedded as categories.
- An MLP (416 → 512 → 256 → 1) with a sigmoid outputs the click probability.
- Loss: binary cross-entropy. Best checkpoint chosen by validation AUC.

## Results

| Model | Validation AUC |
|---|---|
| First CTR model (user-ID embedding + mean history) | 0.530 (best at epoch 1, then overfit) |
| Corrected CTR model | **0.73** |

The first model overfit because a user-ID embedding table held about 99.6% of its parameters and memorized the training clicks. Removing it and adding target attention and item features fixed this.

## Repository Structure

```
.
├── MMTCR_COMPETITION.ipynb      # full pipeline: Task 1 and Task 2
├── Graphical_Abstract.png
├── results/
│   ├── task1_embeddings.parquet
│   ├── task1_model.pth
└── README.md
```

## How to Run

1. Open the notebook on Kaggle (GPU enabled) or locally.
2. Attach or download the MicroLens-1M dataset and set `DATA_ROOT` to its location.
3. Run the cells in order:
   - Task 1: data preparation, autoencoder training, embedding export
   - Task 2: CTR model training and validation

### Requirements
- Python 3.10+
- PyTorch
- NumPy, pandas, pyarrow
- scikit-learn
- matplotlib

## Notes and Limitations

- The 0.73 AUC comes from my own CTR model. The official Task 1 score uses the organizers' fixed DIN model (FuxiCTR) with my embeddings swapped in.
- The CTR model was trained on the full training set of the training data.
- The embeddings are trained with a reconstruction objective, not a click-aware one.

## Future Work

- Run the official DIN evaluation pipeline with the learned embeddings.
- Train click-aware embeddings with a contrastive loss on items that co-occur in user histories.
- Generate test pCTR predictions and prepare the submission file.

## Acknowledgements

- MMIR Multimodal CTR Prediction Challenge, WWW 2025 EReL@MIR Workshop
- MicroLens dataset
- BERT and CLIP for the pretrained features


Solution for the **MMIR Multimodal CTR Prediction Challenge** (WWW 2025 EReL@MIR Workshop).
The project learns multimodal item embeddings from text and images (Task 1) and uses them in a click-through-rate model (Task 2).

## Overview

| | |
|---|---|
| Dataset | MicroLens-1M |
| Task 1 | Multimodal item embedding (128 dimensions) |
| Task 2 | Multimodal CTR prediction |
| Metric | AUC |
| Best validation AUC | **0.73** |

## Challenge Tasks

- **Task 1: Multimodal Item Embedding.** Build a 128-d embedding for every item from its text, cover image and user history. Open-source encoders only, no outside data.
- **Task 2: Multimodal CTR Prediction.** Predict the click probability (pCTR) using the item embeddings and user click data. One neural network only, trained end-to-end.

The two models are kept separate (cascaded): the embeddings are learned first and stay frozen in the CTR model.

## Dataset

| File | Content |
|---|---|
| `train.parquet` | Click logs: user, candidate item, 50-item history, likes/views level, label |
| `valid.parquet` | 340,220 labeled rows (20% clicks) |
| `test_unlabeled.parquet` | Rows to predict pCTR for |
| `item_info.parquet` | Item id, tags, provided 128-d embedding |
| `item_raw_feature.parquet` | BERT text features (768-d) and CLIP RN50 image features (1024-d) |

The dataset is not included in this repository. Download it from the challenge page.

## Method

### Task 1: Multimodal autoencoder
1. Load BERT (768-d) and CLIP RN50 (1024-d) features for 91,717 items.
2. L2-normalize each modality (their scales differ).
3. Encode each modality to 128-d, concatenate, and fuse into a single 128-d embedding.
4. Two decoders reconstruct the original text and image vectors (self-supervised, MSE loss).
5. Add a zero row for the padding item (id 0). Final table: **91,718 × 128**.

Training: AdamW (lr 1e-3, weight decay 1e-5), batch size 512, 20 epochs. Reconstruction loss: 0.000632 → 0.000196.

### Task 2: CTR model (DIN-style)
- Each item is represented by the frozen Task 1 embedding, a learnable item-ID embedding and a tag embedding.
- Target attention weighs the user's last 50 items by relevance to the candidate.
- Likes and views levels are embedded as categories.
- An MLP (416 → 512 → 256 → 1) with a sigmoid outputs the click probability.
- Loss: binary cross-entropy. Best checkpoint chosen by validation AUC.

## Results

| Model | Validation AUC |
|---|---|
| First CTR model (user-ID embedding + mean history) | 0.530 (best at epoch 1, then overfit) |
| Corrected CTR model | **0.73** |

The first model overfit because a user-ID embedding table held about 99.6% of its parameters and memorized the training clicks. Removing it and adding target attention and item features fixed this.

## Repository Structure

```
.
├── [notebook-name].ipynb      # full pipeline: Task 1 and Task 2
├── Graphical_Abstract.png
├── results/
│   ├── task1_embeddings.parquet
│   ├── task1_model.pth
│   └── [other saved outputs]
└── README.md
```

## How to Run

1. Open the notebook on Kaggle (GPU enabled) or locally.
2. Attach or download the MicroLens-1M dataset and set `DATA_ROOT` to its location.
3. Run the cells in order:
   - Task 1: data preparation, autoencoder training, embedding export
   - Task 2: CTR model training and validation

### Requirements
- Python 3.10+
- PyTorch
- NumPy, pandas, pyarrow
- scikit-learn
- matplotlib


[Choose a license, for example MIT]
