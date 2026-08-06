# 📜 Natural Language Processing (NLP) Notebooks

Part of my **[AI Engineering Bootcamp](#)** journey — a structured, hands-on path from beginner to expert in AI, covering Foundations, Machine Learning, Deep Learning, NLP, Computer Vision, and Generative AI.

This repository contains my personal notes and hands-on implementations for the **NLP** track of the course, instructed by **Mohammed Agoor** (Senior AI Engineer & Solutions Architect).

> 🔁 This README is updated after every new notebook added to the repo.

---

## 📚 About the Course

**AI Engineering Bootcamp (Arabic)** is a comprehensive, project-based path covering:

- 📊 **Foundations** – Statistics, Linear Algebra, Python, NumPy/Pandas/Matplotlib/Seaborn
- 🤖 **Machine Learning** – Regression, Classification, Ensemble Methods, Clustering
- 🧠 **Deep Learning** – Neural Networks, Optimization, Regularization, TensorFlow
- 📜 **NLP** – Text representation, RNN/GRU/LSTM, Transformers, Hugging Face, BERT, T5, LangChain, RAG
- 👁️ **Computer Vision** – CNNs, Transfer Learning, Object Detection, GANs
- 🌐 **Generative AI** – Prompt Engineering, LLM-powered apps, Deployment

**Instructor:** Mohammed Agoor — Expertise in ML, DL, CV, NLP, GenAI & LLMs.

---

## 🗂️ Notebooks

| # | Notebook | Topics Covered |
|---|----------|-----------------|
| 1 | [`NLP_1.ipynb`](./NLP_1.ipynb) | Tokenization (NLTK & spaCy), Regular Expressions, Text Distance (Levenshtein, Hamming, Damerau-Levenshtein), Stemming & Lemmatization, Stop-Words, POS Tagging, Named Entity Recognition (NER), Feature Extraction (Bag of Words, N-Grams, TF-IDF) |

---

## 🔍 Notebook 1 — Intro to NLP

`NLP_1.ipynb` is a foundational walkthrough of classic NLP techniques, combining theory notes with hands-on Python code. Topics include:

### 1. Tokenization
- Sentence & word tokenization using **NLTK** (`sent_tokenize`, `word_tokenize`)
- Tokenization using **spaCy** (`en_core_web_sm`)

### 2. Regular Expressions (Regex)
- Pattern matching fundamentals (`.`, `\w`, `\d`, character classes, repetition operators)
- `re.findall`, `re.sub`, `re.search`, `re.compile`
- Practical mini-projects:
  - Validate strings ending in a number
  - Validate usernames
  - Detect Python-related tweets
  - Extract emails, phone numbers, and hashtags
  - Extract Twitter handles from text
  - Extract structured data from financial reports (e.g., Tesla/Microsoft filings)

### 3. Text (Edit) Distance
- **Levenshtein Distance** — insertions, deletions, substitutions
- **Hamming Distance** — character-position differences
- **Damerau-Levenshtein Distance** — adds transpositions
- Implemented using the `jellyfish` library

### 4. Text Normalization
- **Stemming**: Porter, Snowball (multi-language, including Arabic), Lancaster
- **Lemmatization**: WordNet Lemmatizer
- Stemming vs. Lemmatization — trade-offs and use cases
- **Stop-word removal** with NLTK

### 5. Part-of-Speech (POS) Tagging
- POS tagging with **spaCy** (`token.pos_`, `token.tag_`, `spacy.explain`)
- POS tagging with **NLTK** (`nltk.pos_tag`)
- Reference table of Penn Treebank POS tags

### 6. Named Entity Recognition (NER)
- Entity extraction using spaCy (`doc.ents`)
- Visualization with `displacy`

### 7. Feature Extraction
- **Bag of Words** using `CountVectorizer`
- Stop-words filtering during vectorization
- **N-Grams** for capturing local context
- **TF-IDF** weighting using `TfidfVectorizer`

---

## 🛠️ Tech Stack

- **Python 3**
- [NLTK](https://www.nltk.org/)
- [spaCy](https://spacy.io/) (`en_core_web_sm`)
- [jellyfish](https://github.com/jamesturk/jellyfish) — string/text distance metrics
- [scikit-learn](https://scikit-learn.org/) — `CountVectorizer`, `TfidfVectorizer`
- [pandas](https://pandas.pydata.org/)

---

## ⚙️ Setup & Usage

```bash
# Clone the repository
git clone <this-repo-url>
cd <repo-name>

# (Optional) Create a virtual environment
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# Install dependencies
pip install nltk spacy jellyfish scikit-learn pandas

# Download the spaCy English model
python -m spacy download en_core_web_sm
```

Then open any notebook with Jupyter:

```bash
jupyter notebook NLP_1.ipynb
```

> ℹ️ Some notebooks download NLTK resources at runtime (e.g., `punkt`, `wordnet`, `stopwords`, `averaged_perceptron_tagger`) — these will be fetched automatically on first run.

---

## 📌 Notes

- These notebooks are personal study notes taken while following the course — they combine course material with my own experiments and explanations.
- More notebooks will be added progressively as I advance through the NLP track (Sequential Models, Transformers, Hugging Face, BERT, T5, LangChain, RAG).

---

## 👤 Author

Notes compiled while studying under **Mohammed Agoor's AI Engineering Bootcamp**.

---

## 📄 License

This repository is for educational purposes, documenting personal learning progress through the course.
