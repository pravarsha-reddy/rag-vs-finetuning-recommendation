# RAG vs Fine-Tuning for Recommendation Systems

A beginner-friendly research prototype comparing retrieval-augmented generation (RAG), zero-shot prompting, and few-shot prompting for recommendation tasks using the MovieLens 100K dataset.

## Overview

This project explores how retrieval-based methods compare with standard prompting approaches for recommendation systems. The goal is to understand whether retrieval augmentation improves recommendation quality, grounding, and relevance while analyzing tradeoffs such as latency and token usage.

The experiments use:

- MovieLens 100K dataset
- Sentence Transformers embeddings
- FAISS vector search
- Prompt-based recommendation workflows

## Research Question

How do retrieval-augmented recommendation methods compare to zero-shot and few-shot prompting approaches in terms of recommendation quality, latency, and token usage?

## Methods Compared

| Method | Description |
|---|---|
| Zero-shot | Recommendations generated directly from prompts without examples |
| Few-shot | Recommendations generated using prompt examples |
| RAG Top-3 | Retrieval-augmented recommendation using top-3 retrieved documents |
| RAG Top-5 | Retrieval-augmented recommendation using top-5 retrieved documents |

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Sentence Transformers
- FAISS
- Matplotlib

## Dataset

This project uses the MovieLens 100K dataset from GroupLens.

Dataset link: https://grouplens.org/datasets/movielens/100k/

## Installation

```bash
git clone https://github.com/pravarsha-reddy/rag-vs-finetuning-recommendation.git
cd rag-vs-finetuning-recommendation
pip install -r requirements.txt
```

## Running the Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/Comparing_RAG.ipynb
```

## Preliminary Results

| Method | Hit@1 | Recall@5 | Latency (ms) | Tokens |
|---|---|---|---|---|
| Zero-shot | 60.4 | 57.9 | 845 | 538 |
| Few-shot | 68.2 | 64.1 | 1217 | 892 |
| RAG Top-3 | 71.5 | 70.2 | 1603 | 1247 |
| RAG Top-5 | 72.1 | 70.0 | 2041 | 1572 |

## Future Work

- LoRA fine-tuning
- QLoRA experiments
- Hybrid recommendation systems
- Larger recommendation datasets
- LangChain integration
- LlamaIndex integration
- Real LLM evaluation

## Author

Pravarsha Reddy

MS in Data Analytics  
Clark University
