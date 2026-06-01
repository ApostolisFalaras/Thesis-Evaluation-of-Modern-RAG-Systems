# 🤖 Evaluating Modern Retrieval-Augmented Generation (RAG) Systems

<div align="center">

### Diploma Thesis – University of Thessaly

**Large Language Models • Retrieval-Augmented Generation • RAG Evaluation**

📚 MS MARCO • ⚖️ LegalBench-RAG • 🔍 RAGChecker • 📊 RAGAs • 🤖 ARES • ⚙️ AutoRAG

</div>

---

## 🎓 Thesis Information

| Field | Value |
|---------|---------|
| Author | Apostolos Falaras |
| University | University of Thessaly |
| Department | Electrical & Computer Engineering |
| Degree | Integrated Master's Diploma |
| Supervisor | Prof. Manolis Vavalis |
| Date | February 2025 |

---

## 📖 Overview

This repository contains the research artifacts accompanying my diploma thesis:

> **Evaluating Modern Retrieval-Augmented Generation (RAG) Systems**

The project investigates modern frameworks for evaluating Retrieval-Augmented Generation (RAG) systems using both general-purpose and legal-domain datasets.

The repository includes:

- 📄 Full thesis report
- 📓 MS MARCO evaluation notebook
- 📓 LegalBench-RAG evaluation notebook
- 📄 PDF versions of both notebooks

The objective is to examine how modern evaluation frameworks measure retrieval quality, generation quality, faithfulness, hallucinations, and overall RAG system performance.

---

## ⚠️ Important Note

GitHub currently cannot render the Jupyter notebooks included in this repository due to notebook compatibility/rendering issues.

For the best viewing experience, please use the PDF versions:

- 📄 `RAG_Evaluation_MS_MARCO.pdf`
- 📄 `RAG_Evaluation_LegalBench-RAG.pdf`

The PDF files contain the complete notebooks, including code, outputs, figures, and evaluation results.

The original `.ipynb` files are provided for reproducibility and source code access.

--- 

## 🎯 Purpose of the Thesis

Large Language Models (LLMs) have demonstrated impressive performance across a wide range of natural language processing tasks. However, their knowledge is limited by the data used during training and may become outdated or incomplete.

Retrieval-Augmented Generation (RAG) addresses this limitation by combining:

- Information Retrieval systems
- External knowledge sources
- Large Language Models

This allows models to generate responses using both their internal knowledge and relevant external documents.

The purpose of this thesis is to evaluate the effectiveness of modern RAG evaluation frameworks and investigate how they assess:

- Retrieval performance
- Context quality
- Answer correctness
- Hallucination behavior
- End-to-end RAG performance

The study compares evaluation results across:

- General-domain retrieval
- Legal-domain retrieval

---

## 🧠 Retrieval-Augmented Generation (RAG)

Retrieval-Augmented Generation is a framework that combines information retrieval techniques with generative language models.

A simplified RAG pipeline can be represented as:

```text
User Query
     ↓
Retriever
     ↓
Relevant Documents
     ↓
Large Language Model
     ↓
Generated Answer
```

### Main Components

### 🔍 Retriever

Responsible for:

- Searching external knowledge bases
- Identifying relevant information
- Returning context passages related to the query

### 🤖 Generator

Usually a Large Language Model (LLM) that:

- Receives the query
- Receives retrieved context
- Produces the final response

### 📚 External Knowledge Base

Can consist of:

- Documents
- PDFs
- Datasets
- Vector databases
- Knowledge graphs

The primary objective of RAG is to reduce hallucinations and improve factual accuracy by grounding responses in retrieved evidence.

---

## 📊 Datasets

### 🌍 MS MARCO

MS MARCO (Microsoft MAchine Reading COmprehension) is one of the most widely used benchmarks in information retrieval research.

#### Characteristics

- Large-scale retrieval dataset
- Real-world search engine queries
- Human-generated answers
- Open-domain question answering

#### Purpose in this Thesis

Used to evaluate:

- Generic retrieval performance
- Open-domain RAG systems
- General-purpose question answering

---

### ⚖️ LegalBench-RAG

LegalBench-RAG is a benchmark designed for legal-domain retrieval and question answering.

#### Characteristics

- Legal documents
- Legal questions
- Domain-specific terminology
- Specialized knowledge requirements

#### Purpose in this Thesis

Used to evaluate:

- Legal retrieval performance
- Legal-domain RAG systems
- Understanding of legal terminology
- Domain-specific knowledge retrieval

The comparison between MS MARCO and LegalBench-RAG allows the investigation of how RAG systems behave in both generic and specialized environments.

---

## 🔬 Experimental Methodology

The experiments follow a standard RAG pipeline workflow.

### 1. Dataset Preparation

- Dataset loading
- Data preprocessing
- Data cleaning

### 2. Knowledge Base Construction

- Document chunking
- Embedding generation
- Index creation

### 3. Retrieval Pipeline

- Query embedding
- Similarity search
- Context retrieval

### 4. Generation Pipeline

- Prompt construction
- Context injection
- Answer generation

### 5. Evaluation

Generated answers are evaluated using multiple RAG evaluation frameworks.

---

## 📈 Evaluation Frameworks

The thesis investigated several modern frameworks for evaluating Retrieval-Augmented Generation (RAG) systems. The literature review covered a broader set of tools, while the experimental evaluation focused on those that could be successfully integrated into the RAG pipeline.

### 🔍 Frameworks Used in the Experiments

#### RAGChecker

RAGChecker provides a comprehensive evaluation of both retrieval and generation components.

Key metrics include:

- Precision
- Recall
- F1 Score
- Claim Recall
- Context Precision
- Faithfulness
- Hallucination
- Context Utilization
- Noise Sensitivity

#### 📊 RAGAs

RAGAs evaluates RAG systems using LLM-based assessment techniques.

Key metrics include:

- Faithfulness
- Answer Relevance
- Context Recall
- Context Precision
- Context Entity Recall
- Noise Sensitivity

---

### 📚 Additional Frameworks Investigated

#### 🤖 ARES

ARES is an automated RAG evaluation framework that incorporates:

- Synthetic data generation
- Prediction-Powered Inference (PPI)
- LLM-as-a-Judge methodologies

#### ⚙️ AutoRAG

AutoRAG provides automated experimentation and optimization of RAG pipelines through systematic benchmarking and configuration evaluation.

Both frameworks were examined as part of the thesis research and implementation study. However, they were not included in the final experimental evaluation pipeline due to integration and execution challenges encountered during experimentation.
---

## 🛠 Tools & Technologies

### Programming Language

- Python

### Development Environment

- Jupyter Notebook

### RAG Frameworks

- LangChain

### Vector Databases

- ChromaDB
- SQLite-Vec

### Models

- OpenAI GPT Models
- OpenAI Embedding Models

### Evaluation Frameworks

- RAGChecker
- RAGAs
- ARES
- AutoRAG

---

## 📁 Repository Structure

```text
.
├── Falaras_Apostolos_Thesis_Report.pdf
├── RAG_Evaluation_MS_MARCO.ipynb
├── RAG_Evaluation_MS_MARCO.pdf  ← Recommended for viewing
├── RAG_Evaluation_LegalBench-RAG.ipynb
└── RAG_Evaluation_LegalBench-RAG.pdf  ← Recommended for viewing
```

---

## 📓 Notebooks

### RAG_Evaluation_MS_MARCO.ipynb

Implementation and evaluation of a Retrieval-Augmented Generation pipeline using the MS MARCO dataset.

### RAG_Evaluation_LegalBench-RAG.ipynb

Implementation and evaluation of a Retrieval-Augmented Generation pipeline using the LegalBench-RAG dataset.

The notebooks contain the complete experimental workflow, including dataset preparation, retrieval, generation, and evaluation.

---

## 🚀 Future Work

Potential future directions include:

- Alternative embedding models
- Hybrid retrieval approaches
- Additional legal datasets
- Alternative vector databases
- Larger-scale experiments
- Additional evaluation frameworks

---

## 📚 Citation

```bibtex
@thesis{falaras2025rag,
  author = {Apostolos Falaras},
  title = {Evaluating Modern Retrieval-Augmented Generation (RAG) Systems},
  school = {University of Thessaly},
  year = {2025},
  type = {Diploma Thesis}
}
```

---

## 📜 License

This repository is provided for academic, educational, and research purposes.

---

<div align="center">

⭐ If you found this work interesting, consider starring the repository.

</div>