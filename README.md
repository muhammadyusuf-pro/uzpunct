# UzPunct 🇺🇿

**Automatic punctuation and capitalization restoration for the Uzbek language (Latin script).**

> 🚧 Work in progress

---

## Problem

Speech-to-text (ASR) systems, Telegram bots and auto-generated subtitles often produce Uzbek text with no punctuation and everything in lowercase. Such text is hard to read, and it lowers the quality of downstream NLP tasks such as translation, summarization and text analysis.

## Solution

A model that takes unpunctuated text, inserts the missing punctuation marks and restores capitalization.

| Input | Output |
|---|---|
| `salom qalaysan men toshkentdan keldim` | `Salom, qalaysan? Men Toshkentdan keldim.` |

## Approach

- **Task type:** token classification (one prediction per word)
- **Two predictions for every word:**
  1. Punctuation that follows the word: `O` (none) / `COMMA` / `PERIOD` / `QUESTION`
  2. Casing of the word: `lower` / `Capital` / `UPPER`
- **Base model:** [`FacebookAI/xlm-roberta-base`](https://huggingface.co/FacebookAI/xlm-roberta-base)

## Data

- **Dataset:** [`MLDataScientist/Uzbek_news_dataset`](https://huggingface.co/datasets/MLDataScientist/Uzbek_news_dataset) (CC-BY-4.0)
- 512,750 news articles, about 120 million words, Latin script
- **Self-supervised setup:** punctuation and capitalization are stripped from the text, and the model learns to restore them. No manual annotation is needed.

## Tech stack

Python · Hugging Face Transformers & Datasets · PyTorch · scikit-learn · pandas · Google Colab (T4 GPU) · Gradio

## Project structure

```
uzpunct/
├── notebooks/   # EDA and training notebooks
├── src/         # data preparation, training and inference code
├── app/         # Gradio demo
└── data/        # local data (not tracked by git)
```

## Roadmap

- [ ] 1. Load and explore the data (EDA)
- [ ] 2. Clean the text: normalize apostrophes, remove links and ad lines, split into sentences
- [ ] 3. Build word-level labels
- [ ] 4. Tokenize and align labels with sub-word tokens
- [ ] 5. Train the model
- [ ] 6. Evaluate: per-class Precision / Recall / F1, confusion matrix
- [ ] 7. Write a function that rebuilds the full text from predictions
- [ ] 8. Publish to the Hugging Face Hub with a model card
- [ ] 9. Gradio demo (Hugging Face Space)

## Results

*To be added after training.*

## Use cases

- Cleaning the output of Uzbek ASR models
- Formatting subtitles, interview and podcast transcripts
- Post-processing chatbot and Telegram bot messages
- Preprocessing text for other NLP tasks

## References

The dataset builds on the following work:

```bibtex
@proceedings{kuriyozov_elmurod_2023_7677431,
  title     = {Text classification dataset and analysis for Uzbek language},
  author    = {Kuriyozov, Elmurod and Salaev, Ulugbek and Matlatipov, Sanatbek and Matlatipov, Gayrat},
  year      = 2023,
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.7677431}
}
```

## License

Code: [MIT](LICENSE). Dataset: CC-BY-4.0 (author: MLDataScientist).
