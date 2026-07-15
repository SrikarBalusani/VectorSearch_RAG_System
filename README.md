# 🔎 Vector Search RAG System

A Retrieval-Augmented Generation (RAG) system that combines semantic search using vector embeddings with a Large Language Model (LLM) to provide intelligent, context-aware product recommendations from Flipkart product reviews.

Unlike traditional keyword search, this project understands the semantic meaning of user queries, retrieves the most relevant reviews using FAISS, and generates accurate responses using an LLM.

---

## 📌 Problem Statement

Traditional keyword-based search often fails when users phrase queries differently from the exact words present in the data.

This project addresses that limitation by implementing semantic search using dense vector embeddings and Retrieval-Augmented Generation (RAG), enabling users to retrieve relevant products based on meaning rather than exact keyword matching.

---

## 🚀 Features

- Semantic search using Sentence Transformers
- Dense vector embeddings
- FAISS vector database for efficient similarity search
- Retrieval-Augmented Generation (RAG)
- Product recommendation from Flipkart reviews
- Exploratory Data Analysis (EDA)
- Precision@K and Recall@K evaluation
- GPU support for faster embedding generation

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- WordCloud
- Sentence Transformers (BAAI/bge-base-en-v1.5)
- FAISS
- LangChain
- Groq LLM
- PyTorch
- Scikit-learn

---

## 📂 Dataset

- Flipkart Product Reviews Dataset
- Includes:
  - Product Name
  - Product Price
  - Rating
  - Review
  - Summary
  - Sentiment

---

## ⚙️ Project Workflow

1. Load Flipkart review dataset
2. Clean and preprocess data
3. Perform Exploratory Data Analysis
4. Generate sentence embeddings
5. Build FAISS vector index
6. Retrieve semantically similar reviews
7. Pass retrieved context to an LLM
8. Generate context-aware recommendations
9. Evaluate retrieval performance using Precision@K and Recall@K

---

## 📊 Exploratory Data Analysis

The notebook includes:

- Rating distribution
- Sentiment distribution
- Review length analysis
- Word cloud visualization
- Dataset preprocessing
- Missing value handling

---

## 🧠 Semantic Search

The project uses:

- **Sentence Transformer:** `BAAI/bge-base-en-v1.5`
- **Vector Database:** FAISS
- **Similarity Metric:** Cosine Similarity

This enables retrieval based on semantic meaning instead of exact keyword matching.

Example query:

```
best AC under 15000
```

Instead of searching for exact words, the system retrieves products that are semantically related to the user's intent.

---

## 🤖 Retrieval-Augmented Generation (RAG)

The retrieved reviews are passed to a Large Language Model through LangChain and Groq.

The LLM generates concise, context-aware recommendations using only the retrieved product information.

---

## 📈 Evaluation

The retrieval system is evaluated using:

- Precision@5
- Precision@10
- Precision@20
- Recall@5
- Recall@10
- Recall@20

These metrics help measure the effectiveness of semantic retrieval.

---

## 📁 Project Structure

```
VectorSearch_RAG_System/
│
├── VectorSearch_RAG_System.ipynb
└── README.md
```

---

## 💡 Future Improvements

- Hybrid Search (BM25 + Dense Retrieval)
- ChromaDB or Pinecone integration
- Interactive Streamlit interface
- Query expansion
- Metadata filtering
- Reranking using Cross Encoder
- Multi-modal search support

---

## 👨‍💻 Author

**Srikar Balusani**

GitHub: https://github.com/SrikarBalusani

---

## ⭐ If you found this project interesting, consider giving it a star!
