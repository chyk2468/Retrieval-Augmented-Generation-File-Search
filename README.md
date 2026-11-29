<p align="center">
  <img src=".github/readme/banner.svg" alt="RAG File Search — Docs" width="100%"/>
</p>

<h1 align="center">RAG File Search — Docs</h1>

<p align="center"><b>Design notes for the offline RAG file search project</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white" alt="FAISS"/>
  <img src="https://img.shields.io/badge/llama.cpp-000000?style=for-the-badge" alt="llama.cpp"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
</p>

<p align="center">
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-problem-statement">Problem</a> •
  <a href="#-solution">Solution</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-code-snippet">Code</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Core** | Python, FAISS, llama.cpp, Streamlit |

## ❗ Problem Statement

> RAG systems have many moving parts; without clear docs it is hard to understand how ingestion, retrieval and generation connect.

## 💡 Solution

This repository documents the RAG pipeline design. The working code is in [RAG-File-Search](https://github.com/chyk2468/RAG-File-Search).

## 🔄 Workflow

<p align="center">
  <img src=".github/readme/workflow.svg" alt="Workflow diagram" width="100%"/>
</p>

<details>
<summary><b>Step by step</b></summary>

1. Ingest documents
2. Chunk and embed
3. Index vectors
4. Retrieve context
5. Generate answer

</details>

## 📁 Project Structure

```text
Retrieval-Augmented-Generation-File-Search/
├── assets/  (5 files)
├── docs/  (2 files)
├── architecture.html
└── README.md
```

---

<p align="center">Built by <a href="https://github.com/chyk2468"><b>@chyk2468</b></a> · ⭐ Star this repo if it helped you</p>
