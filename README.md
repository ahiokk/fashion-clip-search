# Finding clothing by text with CLIP

[Read in Russian](README_RU.md)

![Text-to-image search for a fashion catalog](assets/project-banner-en.svg)

Type `red skirt` or `blue sunglasses` and the notebook returns the closest product photos from the catalog. I fine-tuned `openai/clip-vit-base-patch32` on product images and descriptions, then used the same embedding space to compare each search query with the images.

[Open the notebook](fashion-search-with-clip.ipynb)

## Example searches

| Red skirt | Blue sunglasses |
| --- | --- |
| ![Results for red skirt](assets/query-red-skirt.png) | ![Results for blue sunglasses](assets/query-blue-sunglasses.png) |

## Preparing the catalog

The source contained 44,441 records. Removing duplicates and entries with missing descriptions left 44,160 image and text pairs. I used 39,744 for training and held out 4,416 for evaluation.

The notebook trains CLIP for four epochs with AdamW, a learning rate of `1e-5` and a batch size of 32. It saves a checkpoint after each epoch. For search, it precomputes normalized image embeddings, encodes the query and returns the top matches.

## Training results

The held-out CLIP score rose from 29.6219 after the first epoch to 30.4480 after the fourth.

| Final measurement | Value |
| --- | ---: |
| Training loss | 0.1425 |
| Training CLIP score | 31.0674 |
| Held-out CLIP score | 30.4480 |

[Training loss](assets/training-loss.png) | [CLIP score by epoch](assets/clip-score.png)

These scores measure how well images and captions align. To measure search quality directly, I would label relevant products for a set of queries and report Recall@K and mean reciprocal rank.

## Reproduce the experiment

Use the following commands in Windows PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook
```

Open [fashion-search-with-clip.ipynb](fashion-search-with-clip.ipynb) in the repository root and check the local dataset paths before running the cells in order. The notebook uses PyTorch, Transformers, pandas, scikit-learn and Matplotlib. The data, checkpoints and catalog embeddings are excluded from Git.

The notebook uses exhaustive search. For a larger catalog, the next steps would be an index such as FAISS and more training examples where visually similar items differ in a key attribute.
