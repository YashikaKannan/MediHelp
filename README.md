# 💊 Drug Information Chatbot using Generative AI

## Overview

The **Drug Information Chatbot** is a Retrieval-Augmented Generation (RAG) based application designed to help healthcare professionals, patients, pharmacists, and caregivers quickly access reliable drug information from official prescribing documents.

Instead of manually searching through lengthy drug labels and prescribing information PDFs, users can ask natural language questions such as:

* What is the recommended dosage?
* What are the contraindications?
* Can this medicine be taken during pregnancy?
* What are the common side effects?
* Does this drug interact with Methotrexate?

The chatbot retrieves relevant information directly from official drug documents, generates context-aware responses, and provides page-level citations for transparency and trust.

---

# Problem Statement

Healthcare professionals and patients often need accurate drug information, but official prescribing documents are lengthy, technical, and difficult to navigate during time-sensitive situations.

This project transforms static PDF documents into an intelligent conversational assistant capable of retrieving relevant prescribing information while maintaining traceability through citations.

---

# Objectives

* Extract information from official drug PDFs
* Enable natural language question answering
* Maintain conversational context within a session
* Generate trustworthy responses with citations
* Reduce the time required to search large medical documents

---

# Key Features

### 📄 Intelligent PDF Processing

* Upload official drug documents
* Extract text from digital PDFs
* OCR support for scanned PDFs
* Preserve page numbers and section metadata

---

### 🧠 Retrieval-Augmented Generation (RAG)

* Section-aware document chunking
* Semantic embeddings
* FAISS vector search
* Hybrid retrieval (Vector + BM25, optional)

---

### 💬 Conversational Chatbot

* Natural language understanding
* Context-aware follow-up questions
* Session memory
* User-friendly explanations

---

### 📑 Citation Support

Every generated response includes:

* Page number
* Section title
* Source document

allowing users to verify the original information.

---

### 🔍 Semantic Search

The chatbot understands user intent instead of relying only on exact keyword matching.

Example:

User:

> Can I take this medicine during pregnancy?

The chatbot retrieves information from sections such as:

* Pregnancy
* Warnings
* Contraindications

even if the exact words differ.

---

# Technology Stack

## Frontend

* React.js
* Tailwind CSS
* PDF.js

## Backend

* FastAPI
* Python

## Document Processing

* PyMuPDF
* pdfplumber
* Tesseract OCR (optional)

## Embedding Model

* BAAI/bge-large-en-v1.5

## Vector Database

* FAISS

## Retrieval

* Semantic Similarity Search
* BM25 (optional)

## Large Language Model

* GPT / Llama / Qwen

## Memory

* LangGraph / LangChain Session Memory

---

# System Architecture

```
                Drug PDF
                    │
                    ▼
         PDF Text Extraction
                    │
                    ▼
        Section-aware Chunking
                    │
                    ▼
         Embedding Generation
                    │
                    ▼
              FAISS Index
                    │
                    ▼
             User Question
                    │
                    ▼
          Query Embedding
                    │
                    ▼
          Similarity Search
                    │
                    ▼
        Top-K Relevant Chunks
                    │
                    ▼
           Large Language Model
                    │
                    ▼
     Response + Citation + Memory
                    │
                    ▼
               React Frontend
```

---

# Project Structure

```
drug-information-chatbot/

├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── backend/
│   ├── api/
│   ├── pdf_processing/
│   ├── retrieval/
│   ├── llm/
│   ├── models/
│   ├── utils/
│   ├── vector_store/
│   ├── data/
│   ├── app.py
│   └── requirements.txt
│
├── docs/
│
├── README.md
│
└── .gitignore
```

---

# Workflow

### Step 1

Upload one or more official drug PDF documents.

↓

### Step 2

Extract text and metadata.

↓

### Step 3

Split the document into meaningful sections.

↓

### Step 4

Generate embeddings for every chunk.

↓

### Step 5

Store embeddings in a FAISS vector index.

↓

### Step 6

User asks a natural language question.

↓

### Step 7

Retrieve the most relevant chunks using semantic similarity.

↓

### Step 8

The LLM generates a grounded response using only the retrieved context.

↓

### Step 9

Return the final answer along with page-level citations.

---

# User Roles

The chatbot is designed for:

* Doctors
* Pharmacists
* Nurses
* Patients
* Caregivers
* Medical Students

---

# Sample Questions

* What is the recommended dosage of Rinvoq?
* What are the contraindications?
* Can this medicine be taken during pregnancy?
* What are the common adverse reactions?
* Can I take this medicine with food?
* Does this drug interact with Methotrexate?
* What should I do if I miss a dose?

---

# Team Responsibilities

## Member A

* PDF extraction
* OCR
* Section-aware chunking
* Metadata generation

---

## Member B

* Embedding generation
* FAISS indexing
* Semantic retrieval
* Hybrid search

---

## Member C

* LLM integration
* Prompt engineering
* Session memory
* Response generation

---

## Member D

* React frontend
* Chat interface
* PDF viewer
* Citation navigation

---

## Member E

* Backend integration
* API orchestration
* Testing
* Deployment
* Documentation

---

# Future Enhancements

* Multi-document comparison
* Clinical and simplified explanation modes
* Clickable citation highlighting
* Multilingual support
* Confidence scoring
* Drug comparison assistant
* Voice interaction
* Hospital system integration

---

# Disclaimer

This chatbot is intended to assist users in retrieving information from official drug prescribing documents. It does **not** replace professional medical advice, diagnosis, or treatment. Users should always consult qualified healthcare professionals before making medical decisions.

---

# License

This project is developed for educational and hackathon purposes.
