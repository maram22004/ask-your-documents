# Ask Your Documents

A RAG app that answers questions from PDF documents and shows the pages it retrieved.

## Demo

https://github.com/user-attachments/assets/1d41fc92-9002-4415-8364-45b11f7ca8d5

## Pipeline
1. Text extraction with PyMuPDF
2. Chunks of up to 200 words with 40 words overlap (160 chunks from 47 pages)
3. Embeddings with `BAAI/bge-small-en-v1.5`, searched with FAISS
4. Hybrid search: vector search + BM25, merged with Reciprocal Rank Fusion
5. Reranking with `BAAI/bge-reranker-base`
6. Answers from `Qwen2.5-7B-Instruct` (4-bit)
7. Gradio interface

## Documents and test questions

The 50 test questions are in `questions.csv`: 20 from my 4 co-authored
research papers (5 each) and 30 from the university regulations.

**Research papers**
1. [An AI-Based 3D Dental Modeling Framework for Digital Twin Dentistry](https://www.researchgate.net/publication/402639066_An_AI-Based_3D_Dental_Modeling_Framework_for_Digital_Twin_Dentistry) (ICCA 2025)
2. [Multi-Task 3D CNN for Impacted Tooth Classification and Localization in CBCT with 2D/3D Visualization](https://doi.org/10.1109/ITC-EGYPT70422.2026.11765814) (ITC-Egypt 2026)
3. [Deep Learning-Based Detection and 3D Visualization of Dental Caries in Cone Beam Computed Tomography Scans Using U-Net Segmentation](https://doi.org/10.1109/IMSA70415.2026.11700339) (IMSA 2026)
4. [Document Digitization Using Deep Learning: Classification, Preprocessing, and OCR Optimization](https://doi.org/10.1109/ICECCME64568.2025.11277877) (ICECCME 2025)

**Regulations**
- [University of Greenwich Academic Regulations for Taught Awards 2026/27](https://www.gre.ac.uk/__data/assets/pdf_file/0023/412934/academic-regulations-for-taught-awards-effective-2026-2027.pdf)

## Results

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

The Python dependencies are listed in `requirements.txt`. The evaluation expects
the original documents, which are not included here.
