# 👋 Hi, Hello, Namaste!

I'm **Sahil** — an aspiring **AI Engineer** passionate about building production-ready AI systems.

🚀 I enjoy working with **LLMs, RAG Pipelines, Multi-Agent Systems, Computer Vision, and AI Automation.**

---

# 📄 RAG From Scratch – Production Ready Retrieval-Augmented Generation Pipeline

<p align="center">
  <img src="workflow.png" width="100%" alt="RAG Workflow">
</p>

## 📌 Overview

This project demonstrates how a **production-ready Retrieval-Augmented Generation (RAG)** system is built from scratch instead of simply calling an LLM API.

The goal was not just to generate answers from documents but to **optimize retrieval quality, compare retrieval strategies, and measure system performance using evaluation metrics.**

---

# ✨ Features

- Document Loading
- Recursive Text Chunking
- SentenceTransformer Embeddings
- ChromaDB Vector Database
- Similarity Search
- Retrieval-Augmented Generation
- Evaluation Pipeline
- Retrieval Hit Rate Measurement
- Experiment Tracking
- Configurable Chunk Size & Overlap

---

# 🏗️ Project Workflow

```
Documents
     │
     ▼
Document Loader
     │
     ▼
Text Chunking
     │
     ▼
Embedding Model
     │
     ▼
Vector Database
     │
     ▼
Similarity Retrieval
     │
     ▼
Retrieved Context
     │
     ▼
Large Language Model
     │
     ▼
Generated Answer
```

---

# 🛠️ Tech Stack

- Python
- LangChain
- ChromaDB
- Sentence Transformers
- HuggingFace
- NumPy
- RecursiveCharacterTextSplitter

---

# 📂 Project Structure

```
.
├── data/
├── main.py
├── document.ipynb
├── requirements.txt
├── README.md
└── workflow.png
```

---

# 🚀 Installation

```bash
git clone https://github.com/Sahij2003/ytrag_project.git

cd ytrag_project
```

Create Virtual Environment

```bash
python -m venv .venv
```

Activate

Windows

```bash
.venv\Scripts\activate
```

Mac/Linux

```bash
source .venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run

```bash
python main.py
```

---

# 📈 Evaluation

Unlike traditional RAG demos, this project focuses on **measuring retrieval performance**.

The evaluation pipeline includes:

- Retrieval Hit Rate
- Chunk Size Comparison
- Chunk Overlap Comparison
- Retrieval Accuracy
- Similarity Score Analysis

---

# 🧪 Experiments

### Chunk Size Comparison

| Chunk Size | Hit Rate |
|------------|---------:|
| 256 | -- |
| 512 | -- |
| 1024 | -- |

---

### Chunk Overlap Comparison

| Overlap | Hit Rate |
|---------|---------:|
| 0 | -- |
| 50 | -- |
| 100 | -- |

---

### Embedding Models

| Model | Retrieval Quality |
|-------|------------------:|
| all-MiniLM-L6-v2 | -- |
| BGE Small | -- |
| E5 Small | -- |

---

# 📊 Future Improvements

- Semantic Chunking
- Cross Encoder Reranker
- Hybrid Search
- BM25 + Dense Retrieval
- Query Expansion
- Metadata Filtering
- Multi Query Retrieval
- FAISS Support
- Streaming Responses

---

# 💡 Key Learnings

During this project I explored how different retrieval strategies impact the overall quality of RAG systems.

Rather than treating RAG as a black box, I experimented with chunking techniques, embedding models, and retrieval configurations to understand how each component affects retrieval accuracy.

---

# ⭐ If you found this project useful

Please consider giving it a **Star ⭐**.

---

# 📬 Connect

**Sahil**

GitHub: https://github.com/Sahij2003
