# 📚 RAG PDF Assistant

A Retrieval-Augmented Generation (RAG) application that allows users to ask questions about PDF documents using Google's Gemini Large Language Model (LLM) and LangChain.

The application extracts text from PDFs, converts it into embeddings, stores them in a vector database, retrieves the most relevant information, and generates accurate answers based on the uploaded documents.

---

## 🚀 Features

- Upload and process PDF documents
- Automatic text extraction
- Text chunking for efficient retrieval
- Vector embeddings generation
- Similarity search using a vector database
- Context-aware question answering
- Google Gemini integration
- Built with LangChain

---

## 🛠️ Tech Stack

- Python
- Google Gemini API
- LangChain
- FAISS / Chroma Vector Store
- Sentence Transformers / Google Embeddings
- Jupyter Notebook

---

## 📂 Project Structure

```
RAG-PDF-Assistant/
│
├── RAG.ipynb
├── requirements.txt
├── README.md
├── .gitignore
└── .env.example
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/RAG-PDF-Assistant.git
```

Move into the project directory

```bash
cd RAG-PDF-Assistant
```

Install dependencies

```bash
pip install -r requirements.txt
```

Create a `.env` file

```text
GOOGLE_API_KEY=YOUR_API_KEY
```

Run the notebook

```
RAG.ipynb
```

---

## 🔄 Workflow

```
PDF Documents
      │
      ▼
Text Extraction
      │
      ▼
Text Chunking
      │
      ▼
Embeddings Generation
      │
      ▼
Vector Database
      │
      ▼
Similarity Search
      │
      ▼
Google Gemini
      │
      ▼
Generated Answer
```

---

## 📌 Future Improvements

- Flask/FastAPI Web Interface
- Streamlit UI
- Chat History
- Multiple PDF Support
- OCR for Scanned PDFs
- Docker Deployment

---

## 🔐 Security

API keys are **not included** in this repository.

Create a `.env` file locally and add your Google Gemini API key before running the project.

---

## 👨‍💻 Author

Built as a learning project to explore Retrieval-Augmented Generation (RAG), vector databases, embeddings, and Large Language Models using Google Gemini and LangChain.
