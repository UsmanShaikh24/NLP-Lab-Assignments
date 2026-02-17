# NLP Assignments

A collection of 10 Jupyter notebooks demonstrating core Natural Language Processing (NLP) techniques and hands‑on examples using NLTK, spaCy, gensim, scikit-learn and Hugging Face Transformers. Each notebook is self-contained with sample data and demonstrates a specific NLP concept or pipeline step.

---

## 📚 Repository contents

- `Assignment 1.ipynb` — Tokenization, stemming and lemmatization (NLTK)
- `Assignment 2.ipynb` — Bag-of-Words, TF‑IDF and Word2Vec embeddings (sklearn, gensim)
- `Assignment 3.ipynb` — Text cleaning, preprocessing, TF‑IDF features and label encoding
- `Assignment 4.ipynb` — Named Entity Recognition (spaCy) and evaluation (seqeval)
- `Assignment 5.ipynb` — WordNet: synonyms, antonyms, hypernyms (NLTK)
- `Assignment 6.ipynb` — Machine translation English → Hindi (Helsinki MarianMT via transformers)
- `Assignment 7.ipynb` — Tokenization, POS tagging, lemmatization and frequency analysis (NLTK)
- `Assignment 8.ipynb` — Word Sense Disambiguation (Lesk algorithm, NLTK)
- `Assignment 9.ipynb` — Multilingual sentiment classification using XLM‑RoBERTa (transformers)
- `Assignment 10.ipynb` — N‑gram (bigram) language model and next‑word prediction (NLTK)

---

## ⚙️ Requirements

- Python 3.8+ recommended
- Jupyter Notebook / JupyterLab

Suggested Python packages (install with pip):

```
nltk
pandas
scikit-learn
gensim
spacy
seqeval
transformers
sentencepiece
torch
jupyter
```

Notes:
- Several notebooks call `nltk.download(...)` inside — run those cells once to download required corpora.
- `Assignment 4` requires the spaCy model: `python -m spacy download en_core_web_sm`.
- Transformer models (Assignments 6 & 9) download pretrained models and require internet; a GPU speeds up inference but is not required.

---

## ▶️ Quick start (Windows PowerShell)

1. Create & activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
# or
pip install jupyter nltk pandas scikit-learn gensim spacy seqeval transformers sentencepiece torch
```

3. Start Jupyter and open the notebook you want to run:

```powershell
jupyter notebook
# then open `Assignment X.ipynb` in your browser
```

4. Run each notebook's cells top → bottom. Execute the initial cells that install/download resources before later cells.

---

## 💡 Implementation notes & tips

- All notebooks include sample inputs; no external dataset is required unless you modify the notebook to load one.
- Transformer-based notebooks will download pretrained weights (internet required) and may take longer on first run.
- To reproduce results exactly, run cells in order and ensure all `nltk.download(...)` and `spaCy` model downloads complete.

---

## ✅ What you can learn here

- Tokenization, stemming, lemmatization, POS tagging, stopword removal
- Feature extraction: BoW, TF‑IDF, Word2Vec
- Text cleaning and preprocessing pipelines
- Named Entity Recognition and evaluation (BIO/seqeval)
- WordNet usage and Word Sense Disambiguation
- N‑gram language models and basic next-word prediction
- Using Hugging Face Transformers for translation & sentiment analysis



