# LegalAI – AI-Based-Indian-Constitution-Article-Identification

LegalAI is an AI-powered legal decision support system that analyzes legal case descriptions and judicial judgments to identify applicable IPC sections, retrieve similar judicial precedents, and provide structured legal reasoning using **Legal-BERT**, **FAISS**, and a **Retrieval-Augmented Architecture (RAG)**.

---

## Project Overview

Identifying relevant IPC sections and legal precedents from large volumes of judicial text is a time-consuming and error-prone process when done manually. LegalAI automates this workflow by applying Natural Language Processing (NLP) and semantic search techniques to assist legal professionals, students, and researchers.

The system:
- Analyzes legal case descriptions
- Identifies applicable IPC sections
- Retrieves semantically similar judicial precedents
- Displays complete judgment text
- Generates structured legal insights

The entire pipeline works **offline**, ensuring **data privacy**, **low cost**, and **no dependency on external LLM APIs**.

---

## Key Features

-  JWT-based user authentication
-  PDF-based judicial judgment text extraction
-  Legal-BERT semantic embeddings for legal language understanding
-  FAISS-based vector similarity search
-  IPC section recommendation with confidence scoring
-  Retrieval of similar judicial precedents
-  Full judgment text display (not chunked snippets)
-  Case history tracking for past queries
-  Retrieval-Augmented legal reasoning (without live LLM)

---

##  System Architecture

1. User Interface
2. Flask Backend API
3. Case Classification Model
4. PDF Text Extraction (PyPDF2)
5. Text Preprocessing
6. Legal-BERT Embeddings
7. FAISS Vector Database
8. RAG Reasoning Engine
9. Structured Legal Analysis Output

---

## Technologies Used

| Component        | Technology |
|------------------|------------|
| Backend          | Flask |
| Database         | SQLite + SQLAlchemy |
| Authentication   | JWT |
| NLP Model        | Legal-BERT |
| Vector Database  | FAISS |
| PDF Processing   | PyPDF2 |
| Frontend         | HTML, CSS, JavaScript |
| Language         | Python |
| Environment      | Virtual Environment |

---



