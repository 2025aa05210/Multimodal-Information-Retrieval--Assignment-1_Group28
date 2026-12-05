# Multimodal Information Retrieval – Assignment 1

**Group 28 | BITS Pilani**

## 📌 Project Overview

This project focuses on developing a **Multimodal Information Retrieval (MMIR) system** capable of retrieving relevant information from document collections containing both textual and visual content.

The project uses the MMDocIR dataset, which contains document pages, images, OCR-extracted text, and Vision-Language Model (VLM)-generated descriptions.

The objective is to develop an information retrieval pipeline that can efficiently process, index, and retrieve relevant document pages based on user queries.

## 🎯 Project Objectives

1. Explore and understand the MMDocIR dataset.
2. Perform document and page-level data preprocessing.
3. Extract and normalize textual information from document pages.
4. Develop an inverted index for efficient text retrieval.
5. Develop a positional index to preserve word positions.
6. Prepare structured metadata for document-level identification.
7. Establish a foundation for multimodal retrieval and ranking.

## 📂 Dataset Description

**Dataset:** MMDocIR

**Primary dataset file:** `MMDocIR_pages.parquet`

The dataset contains document-level and page-level information.

| Field | Description |
|---|---|
| `doc_name` | Document identifier/name |
| `domain` | Document domain or category |
| `passage_id` | Page or passage identifier |
| `image_path` | Image file location |
| `image_binary` | Image binary data |
| `ocr_text` | OCR-extracted text |
| `vlm_text` | Vision-Language Model-generated text |

### Dataset Statistics

| Metric | Value |
|---|---:|
| Total document pages | 20,395 |
| Unique documents | 313 |
| Unique domains | 10 |
| Duplicate document-page pairs | 0 |

## 🏗️ Project Structure

```text
Multimodal-Information-Retrieval--Assignment-1_Group28/
│
├── 01_dataset_preprocessing_indexing/
│   │
│   ├── data/
│   │   ├── raw/
│   │   └── processed/
│   │
│   ├── indexes/
│   │
│   ├── outputs/
│   │
│   └── src/
│
├── README.md
│
└── [Other project components]
```

### Directory Description

| Directory | Purpose |
|---|---|
| `data/raw/` | Original MMDocIR dataset |
| `data/processed/` | Cleaned and preprocessed dataset |
| `indexes/` | Generated inverted and positional indexes |
| `outputs/` | Reports, metadata, and processing outputs |
| `src/` | Python source code for preprocessing and indexing |

## ⚙️ Implementation Workflow

### 1. Dataset Exploration

- Load the MMDocIR dataset using Pandas and PyArrow.
- Inspect dataset structure and column information.
- Identify unique documents, pages, and domains.
- Check missing values and duplicate records.

### 2. Document Preprocessing

- Generate unique page identifiers using document and passage IDs.
- Extract text from VLM-generated descriptions.
- Use OCR text as a fallback when VLM text is unavailable.
- Normalize text and tokenize the content.
- Remove common English stopwords while preserving important negation terms and numbers.

### 3. Inverted Index Construction

Build an inverted index mapping each unique term to the document pages in which it appears.

Example:

```python
{
    "financial": ["doc1::page1", "doc2::page3"],
    "report": ["doc1::page1", "doc3::page2"],
    "law": ["doc2::page3"]
}
```

### 4. Positional Index Construction

Build a positional index that stores the positions of terms within individual document pages.

Example:

```python
{
    "financial": {
        "doc1::page1": [0, 5]
    },
    "report": {
        "doc1::page1": [2]
    }
}
```

This supports more advanced retrieval operations, including phrase matching and proximity-based searches.

### 5. Metadata and Output Generation

Generate structured outputs for subsequent retrieval components, including:

- Dataset exploration report.
- Processed document records.
- Document metadata.
- Inverted index.
- Positional index.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Google Colab | Development environment |
| Google Drive | Dataset and output storage |
| Pandas | Data manipulation |
| PyArrow | Parquet file processing |
| NLTK | Text tokenization |
| Regular Expressions | Text cleaning |
| Pickle | Index serialization |
| Hugging Face | Dataset access |

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Google account
- Google Colab
- Google Drive access

### Installation

Install the required Python libraries:

```bash
pip install pandas pyarrow nltk datasets
```

### Execution

1. Open the project notebook in Google Colab.
2. Mount Google Drive.
3. Navigate to the project directory.
4. Load the MMDocIR dataset.
5. Execute the preprocessing and indexing workflow.
6. Validate the generated indexes and output files.

## 📊 Expected Deliverables

| Deliverable | Description |
|---|---|
| Processed Dataset | Cleaned document-page records |
| Dataset Report | Dataset statistics and validation |
| Inverted Index | Term-to-document mapping |
| Positional Index | Term-to-document and position mapping |
| Document Metadata | Document and page identification |
| Processed JSONL | Structured document records |

## 🔮 Future Enhancements

- Implement query processing and retrieval.
- Integrate visual feature extraction.
- Implement semantic search using embeddings.
- Develop multimodal ranking and relevance scoring.
- Evaluate retrieval performance using suitable information retrieval metrics.
- Build an interactive search interface.

## 👥 Team Information

**Project:** Multimodal Information Retrieval – Assignment 1

**Group:** 28

**Institution:** BITS Pilani

## 📄 Acknowledgements

This project uses the MMDocIR dataset for academic and research purposes as part of the Multimodal Information Retrieval assignment.

---

**Note:** This repository is being developed as part of an academic assignment. Implementation details and deliverables will be updated as the project progresses.
