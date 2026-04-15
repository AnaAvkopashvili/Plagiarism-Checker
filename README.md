# Plagiarism Checker RAG

An advanced Retrieval-Augmented Generation (RAG) system designed to detect code plagiarism. Developed as part of research for the Georgian AI Association (GAIA), this project moves beyond theoretically simple string-matching by implementing and evaluating complex Hybrid RAG pipelines. 

The system leverages AST parsing, dense FAISS embeddings, and BM25 lexical search to accurately compare query code against a massive reference corpus, using a Large Language Model (LLM) as the final decision engine.

## Core Architecture

This repository is split into three main Jupyter Notebooks that handle the complete pipeline from data ingestion to metric evaluation:

* **`indexing.ipynb` (Data & Vectorization):** * Automated GitHub repository downloading.
    * AST-based code chunking (extracting specific functions and methods).
    * Synthetic dataset generation using LLMs to create "positive" (plagiarized but refactored) and "negative" (different algorithm, same problem) examples.
    * Vectorization using OpenAI's `text-embedding-3-small`.

* **`interactive.ipynb` (The Detectors):** * Implements four distinct detection strategies: 
        1. **Pure Embedding Search:** Standard cosine similarity.
        2. **Direct LLM:** Full context window analysis.
        3. **Standard RAG:** Dense embedding retrieval + LLM analysis.
        4. **Hybrid RAG:** Fused dense embeddings and BM25 lexical search + LLM analysis.

* **`evaluation.ipynb` (Benchmarking):** * Runs the evaluation suite to calculate Precision, Recall, F1-Score, Accuracy, and AUC-ROC.
    * Conducts ablation studies on variables like `k` (retrieval count), `threshold`, and `BM25_weight`.

## Setup & Installation

**1. Clone the repository and navigate to the directory:**
bash
git clone https://github.com/AnaAvkopashvili/Plagiarism-Checker.git
cd Plagiarism-Checker


**2. Install dependencies:**
Install the required libraries listed in the `requirements.txt` file.
bash
pip install -r requirements.txt


**3. Environment Variables:**
Create a `.env` file in the root directory and add your OpenAI API key:
env
OPENAI_API_KEY=your_api_key_here


## Usage

To replicate the research or run the detector:
1. Run `evaluation.ipynb` top-to-bottom. 
2. The notebook will automatically trigger the data ingestion scripts in `indexing.ipynb`, process the reference repositories, build the FAISS index, and execute the detectors from `interactive.ipynb`.
3. Results, charts, and detailed classification reports will be saved locally to a `results/` folder.

## Key Findings

Based on the ablation studies, the **Hybrid RAG** method provides the highest precision and reliability by utilizing the BM25 lexical component as a tie-breaker to reduce the noise inherently introduced by purely semantic searches.
