# Transformer Sentiment Analysis

Sentiment analysis of Amazon product reviews with Hugging Face transformers. Compares a binary DistilBERT classifier with a multilingual BERT model that predicts 1–5 star ratings, and includes interactive Gradio demos.

**Tech stack:** Python, Hugging Face Transformers & Datasets, PyTorch, Gradio, scikit-learn, pandas, Seaborn

## Notebooks
| Notebook | What it does |
|---|---|
| `distilbert_mbert_sentiment_analysis.ipynb` | Runs DistilBERT (fine-tuned on SST-2, positive/negative) and multilingual BERT (1–5 stars, mapped to positive/negative) on [Amazon Polarity](https://huggingface.co/datasets/fancyzhx/amazon_polarity) reviews, then compares accuracy, confidence and confusion matrices |
| `huggingface_gradio_demos.ipynb` | Gradio web demos: text sentiment classification and image captioning (BLIP) |

## Run
Open in Google Colab with the badge. For the first notebook, add a Hugging Face token as a Colab secret named `HF_TOKEN`.
