# Multilingual Financial Sentiment Analysis

A notebook that labels financial statements in English, French and Arabic as positive, negative or neutral, without translating them first.

It uses [`cardiffnlp/twitter-xlm-roberta-base-sentiment`](https://huggingface.co/cardiffnlp/twitter-xlm-roberta-base-sentiment), a pretrained multilingual model from Hugging Face.

## What it does

- Detects the language of each statement with simple pattern matching
- Predicts the sentiment with a confidence score
- Draws charts of the results
- Writes a summary report
- Saves the results as a CSV file and the charts as a PNG

## Run it

```bash
git clone https://github.com/yvuuus/aiuniverse.git
cd aiuniverse
pip install notebook transformers torch sentencepiece pandas matplotlib seaborn
jupyter notebook sentiment_non_final.ipynb
```

Run the notebook, then choose an option:

1. Quick demo
2. Full analysis with report and charts
3. Analyze your own text

The model is downloaded on the first run.

## Example run

Results on the 24 sample statements included in the notebook:

| Language | Statements | Average confidence |
| --- | --- | --- |
| English | 9 | 0.810 |
| Arabic | 8 | 0.765 |
| French | 7 | 0.880 |

The model labeled 13 as positive, 10 as negative and 1 as neutral.

## Limits

- This is a work in progress.
- Confidence is how sure the model is, not how often it is right. Accuracy has not been measured on labeled data.
- The model was trained on tweets, not financial text.
