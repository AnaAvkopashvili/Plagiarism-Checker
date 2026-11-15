# Plagiarism Checker – Hybrid RAG System

A code plagiarism detector built on **Hybrid Retrieval-Augmented Generation**: FAISS dense embeddings combined with BM25 lexical search, AST-based code parsing, and an LLM decision engine. Four detection strategies are implemented and benchmarked across Precision, Recall, F1 and AUC-ROC.

The hard case this project targets: telling apart **plagiarism** (same logic, renamed variables, removed comments, reordered code) from **independent solutions** (same problem, different algorithm). Both look alike to a semantic search, so the detector must reason about the algorithm itself.

## How it works

1. **Corpus collection.** Python files are downloaded via the GitHub API from public repositories of LeetCode solutions.
2. **AST-based code parsing.** Each file is parsed with Python's `ast` module, and every function and class method becomes one chunk (316 functions from 116 files).
3. **Synthetic test set.** For each sampled function, an LLM generates one of two examples:
   - **positive (plagiarised):** same logic with renamed variables, removed comments and minor refactoring;
   - **negative (independent):** the same problem solved with a different algorithm, e.g. iteration → recursion, two pointers → hash map, BFS → DFS.
4. **Indexing.** Chunks are embedded with OpenAI `text-embedding-3-small` and stored in a **FAISS** index. A **BM25** index (`rank-bm25`) is built over the code for lexical search.
5. **Detection.** Four strategies:

   | Detector | Method |
   |---|---|
   | Pure Embedding | Maximum cosine similarity to any corpus chunk, compared with a threshold |
   | Direct LLM | The whole corpus is placed in the LLM's context, and the LLM decides |
   | Standard RAG | Top-k chunks by dense similarity are passed to the LLM |
   | **Hybrid RAG** | Weighted fusion of dense and BM25 scores, then top-k chunks to the LLM |

   The LLM decision engine (`gpt-4o-mini`) returns structured output validated with Pydantic: `is_plagiarized` plus a written justification.
6. **Benchmarking.** Precision, Recall, F1, Accuracy and AUC-ROC, with ablation studies on retrieval depth (k), BM25 weight and decision threshold.

## Results

Evaluated on a balanced test set of 30 function-level cases (15 plagiarised, 15 independent), with k = 20 and threshold 0.75.

| Detector | Precision | Recall | F1 | Accuracy | AUC-ROC |
|---|---|---|---|---|---|
| Pure Embedding | 0.43 | 0.67 | 0.53 | 0.40 | 0.53 |
| Direct LLM | 0.50 | 0.87 | 0.63 | 0.50 | 0.50 |
| Standard RAG | 0.54 | **0.93** | **0.68** | 0.57 | 0.57 |
| **Hybrid RAG** | **0.61** | 0.73 | 0.67 | **0.63** | **0.63** |

- **Hybrid RAG** achieved the highest precision, accuracy and AUC-ROC. The BM25 lexical signal reduced false positives from purely semantic retrieval.
- **Tuning retrieval depth** raised the Hybrid RAG F1 to **0.72** (k = 10–15).
- **Pure embedding similarity** alone was close to chance, which shows why an LLM reasoning step is needed.

Full metrics and the comparison chart are in `results/`.

## Repository structure

```
├── indexing.ipynb       # Corpus download, AST parsing, synthetic test set, embeddings, FAISS and BM25 indexes
├── interactive.ipynb    # The four detectors
├── evaluation.ipynb     # Benchmark, comparison chart and ablation studies
├── data/
│   ├── reference_corpus/    # Downloaded Python files
│   ├── chunks.json          # Extracted functions
│   └── test_dataset.json    # Labelled test cases
├── indexes/             # Embeddings and FAISS index
├── results/             # evaluation_metrics.json, comparison_chart_final.png
└── requirements.txt
```

## Setup

```bash
git clone https://github.com/AnaAvkopashvili/Plagiarism-Checker.git
cd Plagiarism-Checker
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
OPENAI_API_KEY=your_api_key_here
```

## Usage

Run `evaluation.ipynb` from top to bottom. It loads the other two notebooks with `%run`, builds the corpus and indexes, runs all four detectors and the ablation studies, and saves the metrics and chart to `results/`.

The committed `data/`, `indexes/` and `results/` folders contain the reported run, so the results can be inspected without calling the API.

## Tech stack

Python · OpenAI API · FAISS · rank-bm25 · Python `ast` · scikit-learn · Pydantic · pandas · matplotlib / seaborn
