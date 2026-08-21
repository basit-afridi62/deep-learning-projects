# 🐦 Cost-of-Living Tweets — RNN vs LSTM

Sequence models trained on a tweet dataset built around the "cost of living" topic, comparing a plain RNN against an LSTM on the same preprocessing pipeline.

## Dataset

[Cost of Living (Kaggle)](https://www.kaggle.com/datasets/tleonel/cost-of-living) — reference EDA: [Cost of Living – Initial EDA](https://www.kaggle.com/code/tleonel/cost-of-living-initial-eda)

## What's inside

- `rnn.ipynb` — baseline simple RNN text classifier
- `LSTM_code_final.ipynb` — LSTM version of the same pipeline, for a direct architecture comparison

## Notes

This is the sequence-model counterpart to [`cost-of-living-tweets-roberta`](../cost-of-living-tweets-roberta), which fine-tunes a Transformer (RoBERTa) on the same dataset — the two together compare classical recurrent architectures against a pretrained Transformer on identical data.

## Author

**Abdul Basit** · engr.abbasit62@gmail.com
