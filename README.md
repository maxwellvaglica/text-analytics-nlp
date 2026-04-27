# Text Analytics on a Long-Form Novel

A reproducible Jupyter notebook that walks through a small but complete
text-analytics pipeline on Fyodor Dostoevsky's *Crime and Punishment*
(Project Gutenberg, 1866) and a live BBC article — using NLTK,
BeautifulSoup, and matplotlib.

The notebook is the deliverable. It downloads its corpus on demand, so
nothing has to be checked in alongside it; the same pipeline can be
pointed at any plaintext URL or HTML page.

## What the notebook does

1. **Setup** — installs dependencies and downloads the NLTK data the
   notebook actually uses (`punkt`, `punkt_tab`, `words`).
2. **Download & tokenize** the full novel from Project Gutenberg
   (~1.1M characters, ~250k tokens).
3. **Word counts** with `collections.defaultdict` and `collections.Counter`,
   asserting the two implementations agree.
4. **Lexical fingerprint** — set-difference the book's vocabulary against
   NLTK's English word list to surface proper nouns, archaic spellings,
   and tokenizer artifacts.
5. **`nltk.Text` exploration** — `similar(word)` for words-in-context,
   `findall(regex)` over the token sequence, and `plot(N)` for the Zipf
   curve of the top-N tokens.
6. **Same pipeline on a live web page** — BeautifulSoup strips HTML, then
   we reuse the exact tokenization step from above.

## Layout

```
text-analytics-nlp/
├── README.md
├── requirements.txt
└── analysis.ipynb
```

## Running locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

The first cell that runs `nltk.download(...)` will fetch the required
NLTK data into `~/nltk_data` (or wherever NLTK is configured to look).
Subsequent runs are cached.

## What this project demonstrates

- Building a tokenization pipeline that works on both a long-form novel
  and a scraped HTML page without changing any of the analysis code.
- Using `set` algebra (intersection / difference) on vocabulary as a
  fast proxy for lexical complexity.
- Pulling useful signal out of `nltk.Text` (`similar`, `findall`, `plot`)
  rather than reaching for heavier ML tooling first.
- Writing an analytical notebook that is **self-contained and
  reproducible**: corpus is downloaded at runtime, the dependency set is
  pinned, and assertions cross-check equivalent implementations.
