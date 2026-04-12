# 🌐 Neural Machine Translation: English → Hindi using MarianMT

A lightweight yet powerful **English-to-Hindi Neural Machine Translation (NMT)** system built with the pre-trained [`Helsinki-NLP/opus-mt-en-hi`](https://huggingface.co/Helsinki-NLP/opus-mt-en-hi) MarianMT model from Hugging Face. The system accepts typed input interactively and returns the Hindi translation in real time — runnable in Google Colab with GPU acceleration in under a minute.

---

## 🧪 Example

```
Do you want to type? (y/n) y
Type here -> Have a good day!
Translated Text: तुम्हारा दिन अच्छा हो!
```

```
Do you want to type? (y/n) n
Translated Text: तुम्हारा दिन अच्छा हो!
  (uses built-in default: "Have a good day!")
```

---

## 🧠 Model: Helsinki-NLP/opus-mt-en-hi

**MarianMT** is a family of encoder-decoder Transformer models trained on the [OPUS](https://opus.nlpl.eu/) corpus, optimized for sequence-to-sequence machine translation tasks.

| Property | Details |
|---|---|
| Model | `Helsinki-NLP/opus-mt-en-hi` |
| Architecture | MarianMT (Encoder-Decoder Transformer) |
| Trained on | OPUS parallel corpus (English–Hindi) |
| Input | English text string |
| Output | Hindi translation string (Devanagari script) |
| Framework | PyTorch + Hugging Face `transformers` |
| Recommended runtime | Google Colab (T4 GPU) |

> **About MarianMT:** Developed by the Language Technology Research Group at the University of Helsinki, MarianMT models are built on the [Marian NMT](https://marian-nmt.github.io/) framework and are among the most widely used open-source translation models.

---

## ⚙️ How It Works

```
 ┌──────────────────┐
 │  English Input   │  e.g. "Have a good day!"
 └────────┬─────────┘
          │
          ▼
 ┌──────────────────────────────┐
 │  MarianTokenizer             │
 │  • Subword tokenization      │
 │  • Maps tokens → integer IDs │
 │  • Adds language prefix      │──► PyTorch tensors (pt)
 │  • Applies padding           │
 └────────┬─────────────────────┘
          │
          ▼
 ┌──────────────────────────────┐
 │  MarianMTModel               │
 │  (Encoder-Decoder Transformer│
 │   with beam search decoding) │──► Token ID sequence
 └────────┬─────────────────────┘
          │
          ▼
 ┌──────────────────────────────┐
 │  tokenizer.decode()          │
 │  • IDs → Devanagari string   │
 │  • skip_special_tokens=True  │
 └────────┬─────────────────────┘
          │
          ▼
 ┌──────────────────┐
 │  Hindi Output    │  e.g. "तुम्हारा दिन अच्छा हो!"
 └──────────────────┘
```

**Step-by-step:**

1. **Install** `sacremoses` — required tokenization backend for MarianMT
2. **Load model & tokenizer** — fetched from Hugging Face Hub on first run, cached locally thereafter
3. **User input** — type `y` to enter custom text, or `n` to use the built-in default phrase
4. **Tokenize** — `MarianTokenizer` converts the English string into padded PyTorch tensors
5. **Generate** — `model.generate()` runs beam search decoding to produce the translated token sequence
6. **Decode** — `tokenizer.decode()` converts token IDs back to a human-readable Hindi string, stripping special tokens

---

## 📁 Repository Structure

```
.
├── code.ipynb      # Full notebook: install → load → translate → interactive I/O
└── README.md       # Project documentation
```

---

## 🚀 Getting Started

### Option 1 — Google Colab (Recommended)

1. Upload `code.ipynb` to [Google Colab](https://colab.research.google.com)
2. Set runtime to **GPU** → *Runtime > Change runtime type > T4 GPU*
3. Run **Cell 1** to install `sacremoses`
4. Run **Cell 2**, type `y` when prompted, then enter your English text

### Option 2 — Local Jupyter

**Prerequisites:** Python 3.8+

```bash
# Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Install all dependencies
pip install transformers torch sacremoses

# Launch the notebook
jupyter notebook code.ipynb
```

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `transformers` | MarianMT model and tokenizer from Hugging Face |
| `torch` | PyTorch inference backend |
| `sacremoses` | Moses tokenizer required by `MarianTokenizer` |

Install all at once:

```bash
pip install transformers torch sacremoses
```

---

## 🔧 Configuration

The notebook is easy to customize:

```python
# Swap to a different language pair — any Helsinki-NLP OPUS model
model_name = 'Helsinki-NLP/opus-mt-en-hi'   # en→hi
# e.g. 'Helsinki-NLP/opus-mt-en-fr'          # en→fr
# e.g. 'Helsinki-NLP/opus-mt-en-de'          # en→de

# Change the fallback default text (used when user types 'n')
text = "Have a good day!"

# Translate multiple sentences at once — pass a list to the tokenizer
tokens = tokenizer(["Hello!", "How are you?"], return_tensors="pt", padding=True)
```

---

## 🔮 Potential Extensions

- **Batch translation** — pass a list of sentences to translate an entire document at once
- **Reverse direction** — swap to `Helsinki-NLP/opus-mt-hi-en` for Hindi → English
- **Other language pairs** — the Helsinki-NLP OPUS family covers 1,000+ language pairs
- **Speech input** — integrate `SpeechRecognition` to accept spoken English and output written Hindi
- **Gradio / Streamlit UI** — wrap in a web interface for a shareable, no-code translation demo
- **Top-k beam search** — tune `num_beams` and `num_return_sequences` for alternative translation candidates
- **BLEU evaluation** — benchmark translation quality against a reference Hindi corpus using `sacrebleu`

---

## 📚 References

- Helsinki-NLP OPUS-MT Models: https://huggingface.co/Helsinki-NLP
- Hugging Face Model Card: [Helsinki-NLP/opus-mt-en-hi](https://huggingface.co/Helsinki-NLP/opus-mt-en-hi)
- Marian NMT Framework: https://marian-nmt.github.io
- OPUS Parallel Corpus: https://opus.nlpl.eu
- Hugging Face `transformers` Docs: https://huggingface.co/docs/transformers/model_doc/marian

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).  
The MarianMT model weights are subject to the license terms on the [Hugging Face model page](https://huggingface.co/Helsinki-NLP/opus-mt-en-hi).
