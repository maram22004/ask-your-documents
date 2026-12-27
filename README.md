# Ask Your Documents

A RAG app that answers questions from PDF documents and shows the pages it retrieved.
## Demo
https://github.com/user-attachments/assets/1d41fc92-9002-4415-8364-45b11f7ca8d5

## Pipeline
1. Text extraction with PyMuPDF
2. Chunks of 200 words with 40 words overlap (160 chunks from 47 pages)
3. Embeddings with `BAAI/bge-small-en-v1.5`, searched with FAISS
4. Hybrid search: vector search + BM25, merged with Reciprocal Rank Fusion
5. Reranking with `BAAI/bge-reranker-base`
6. Answers from `Qwen2.5-7B-Instruct` (4-bit)
7. Gradio interface

## Results
50 questions over 4 research papers and the University of Greenwich
Academic Regulations for Taught Awards 2026/27.

| Setup | hit@5 | MRR@10 |
|---|---|---|
| Vector search | 0.920 | 0.717 |
| Hybrid | 0.940 | 0.785 |
| Hybrid + reranker | 0.940 | 0.801 |

Hybrid search gave the largest gain. The reranker improved ranking only slightly.

## Limitations
- The test set is small: one question is worth 0.02 in hit@5.
- Questions were drafted with AI assistance and checked against the documents.
- A result counts as correct if it comes from a correct page, so this measures retrieval, not answer quality.

## Run it
1. Create `ask-your-documents/data` in Google Drive and add your PDFs.
2. Put `questions.csv` in `ask-your-documents`.
3. Open the notebook in Google Colab with a T4 GPU and run all cells.

The evaluation expects the original documents, which are not included here.
