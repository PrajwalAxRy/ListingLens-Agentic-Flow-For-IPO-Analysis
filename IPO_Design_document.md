# IPO_Analyst_AGI: Technical Design Specification (LLM Document Intelligence Pipeline)

> **Version:** 1.0  
> **Author:** AXRY
> **Implementation Language:** Python (Local MVP / Proof of Concept)  
> **Architecture Style:** Modular, Agentic, Configurable  
> **Core Methodology:** Hybrid Hierarchical Retrieval-Augmented Generation (RAG)  
> **Execution Context:** Local Development (single-system setup)

---

## Table of Contents

1. Overview
2. System Goals and Scope
3. High-Level Architecture
4. Core Components
5. Data Flow and Processing Steps
6. Data Models and Schemas
7. Agentic Layer (Specialized Agents)
8. Orchestrator Configuration
9. Error Handling and Retry Logic
10. Local Deployment Example
11. Monitoring, Logging, and Reflection Loop
12. Future Upgrade Notes
13. Full System Diagram

---

## 1. Overview

The **IPO_Analyst_AGI** system is a multi-agent LLM pipeline designed to simulate a team of elite financial analysts who collaboratively evaluate an IPO's success potential using document intelligence, retrieval-augmented reasoning, and market sentiment analysis.

It integrates multiple core technologies — PDF parsing, vector-based retrieval, reasoning orchestration, and agentic collaboration — to transform raw Red Herring Prospectus (RHP) documents into structured financial insights.

This document serves as a complete technical blueprint for the local prototype implementation.

---

## 2. System Goals and Scope

### 2.1 Goals

* Build an end-to-end, locally runnable proof of concept for IPO evaluation using LLMs.
* Simulate multi-role financial reasoning via specialized AI agents.
* Implement Hybrid Hierarchical RAG for efficient retrieval from large PDFs.
* Achieve modularity through YAML-defined configurations for easy tuning.
* Maintain interpretability and traceability across the reasoning chain.

### 2.2 Scope

* Local Python-based setup (no distributed cloud infra).
* Focus on modular orchestration and reasoning correctness.
* Persistent local document and embedding storage.
* Simplified but expandable monitoring and error handling.
* Future-ready for API integration and deployment expansion.

---

## 3. High-Level Architecture

The system follows a modular architecture divided into six primary layers, each responsible for a specific function within the IPO document intelligence pipeline.

### 3.1 Layer Overview

| Layer | Description |
| :--- | :--- |
| **1. Ingestion Layer** | Parses and preprocesses RHP/DRHP PDFs. |
| **2. Embedding & Storage Layer** | Generates text embeddings and stores them in a local vector database (ChromaDB). |
| **3. Hybrid Hierarchical RAG Layer** | Retrieves semantically relevant chunks based on both structure and meaning. |
| **4. Agentic Reasoning Layer** | Multiple autonomous agents (analyst personas) perform task-specific reasoning. |
| **5. Orchestrator Layer** | Directs workflow and synthesizes multi-agent insights into a final verdict. |
| **6. Output & Reflection Layer** | Produces final predictions and runs self-correction, reflection, and review. |

### 3.2 High-Level Data Flow

```mermaid
flowchart TD
    A["PDF / DRHP Upload"] --> B["Document Ingestion & Chunking"]
    B --> C["Embedding Generation"]
    C --> D["Vector DB (ChromaDB)"]
    D --> E["Hybrid Hierarchical RAG Retriever"]
    E --> F["Agentic Reasoning Layer"]
    F --> G["Orchestrator Agent"]
    G --> H["Final Verdict & Report"]
    H --> I["Reflection & Feedback Loop"]
```

**Flow Summary:**

1. User uploads the IPO document (PDF).
2. The ingestion layer extracts text and structured tables.
3. Embeddings are generated and stored.
4. Hierarchical retrieval identifies relevant context sections.
5. Agents query and reason over data via RAG.
6. Orchestrator compiles results into a final financial verdict.
7. Reflection and Review ensure quality assurance and auditability.

---

## 4. Core Components

This section describes each subsystem in the LLM pipeline — its role, data flow, and technical design.

All modules are loosely coupled, YAML-configurable, and LLM-friendly for future orchestration by automated systems like CrewAI or LangGraph.

### 4.1 Document Ingestion Layer

**Purpose:**
Extract structured text and tabular data from large IPO PDFs (RHP/DRHP).

**Implementation Overview:**
- Use PyPDF2 or pdfplumber for text extraction.
- Use tabula or camelot for structured table parsing.
- Clean and normalize extracted data for consistent downstream chunking.

**Data Flow:**

```mermaid
flowchart LR
    A["Input PDF"] --> B["Text Extractor (pdfplumber)"]
    A --> C["Table Extractor (tabula)"]
    B --> D["Text Cleaning & Normalization"]
    C --> D
    D --> E["Structured JSON Output"]
```

**Sample Python Snippet:**

```python
from pdfplumber import open as pdf_open
import tabula, json

def parse_rhp_pdf(file_path: str):
    text_content = ""
    with pdf_open(file_path) as pdf:
        for page in pdf.pages:
            text_content += page.extract_text()
    
    tables = tabula.read_pdf(file_path, pages='all', multiple_tables=True)
    return {"text": text_content, "tables": [t.to_json() for t in tables]}
```

**Output Schema:**

```json
{
  "text": "Extracted raw text from RHP...",
  "tables": [
    {"name": "Financials", "columns": ["FY21", "FY22", "FY23"], "rows": [["100", "120", "150"]]},
    {"name": "Promoter Info", "columns": ["Name", "Stake"], "rows": [["X", "40%"]]}
  ]
}
```

### 4.2 Text Chunking and Preprocessing

**Purpose:**
Split large document text into semantically meaningful and retrievable units.

**Chunking Strategy:**
- **Hierarchical:** By section headers (e.g., "Risk Factors", "Financials").
- **Semantic:** Using sentence embeddings to group related ideas.
- **Table-Aware:** Store tables as special JSON chunks with tags.

**YAML Config Example:**

```yaml
chunking:
  type: hierarchical
  max_chunk_size: 1000
  overlap: 100
  preserve_sections: true
  table_as_json: true
```

**Python Example:**

```python
def hierarchical_chunk(text, max_len=1000, overlap=100):
    paragraphs = text.split("\n\n")
    chunks, buffer = [], ""
    for para in paragraphs:
        if len(buffer + para) < max_len:
            buffer += para + "\n"
        else:
            chunks.append(buffer.strip())
            buffer = para[-overlap:]
    return chunks
```

### 4.3 Embedding Generation Service

**Purpose:**
Convert text chunks into dense embeddings for semantic retrieval.

**Implementation:**
- Uses text-embedding-3-large (OpenAI) or a Hugging Face alternative like sentence-transformers/all-mpnet-base-v2.
- Caches results locally for reusability.

**Embedding Schema:**

```json
{
  "chunk_id": "risk_factors_02",
  "embedding": [0.012, 0.057, -0.098, ...],
  "metadata": {
    "section": "Risk Factors",
    "page_range": [15, 20],
    "source": "rhp_doc_ABC"
  }
}
```

**Python Example:**

```python
from sentence_transformers import SentenceTransformer
model = SentenceTransformer("all-mpnet-base-v2")

def embed_chunk(chunk):
    return model.encode(chunk, convert_to_tensor=True)
```

**YAML Configuration:**

```yaml
embedding:
  model_name: "sentence-transformers/all-mpnet-base-v2"
  batch_size: 16
  cache_dir: "./embeddings_cache"
```

### 4.4 Vector Database (Storage Layer)

**Purpose:**
Persistent local storage and retrieval of document embeddings.

**Chosen Technology:**
ChromaDB (local mode with persistence enabled).

**Schema:**

```json
{
  "id": "chunk_123",
  "embedding": [...],
  "metadata": {
    "section": "Financials",
    "company": "ABC Ltd"
  },
  "text": "Company revenue grew by 25% year-over-year..."
}
```

**YAML Config:**

```yaml
vector_db:
  provider: chromadb
  persist_directory: "./vector_store"
  similarity_metric: cosine
  top_k: 10
```

**Python Example:**

```python
import chromadb
client = chromadb.Client()
collection = client.create_collection(name="ipo_docs")

def add_to_vector_db(texts, embeddings, metadatas):
    collection.add(documents=texts, embeddings=embeddings, metadatas=metadatas)
```

### 4.5 Hybrid Hierarchical RAG Engine

**Purpose:**
Efficient, layered retrieval of semantically and structurally relevant document chunks.

**Architecture:**
- **Step 1 (Structural Filtering):** Identify relevant document sections based on metadata (section: Financials, Risk Factors, etc.).
- **Step 2 (Semantic Ranking):** Use embedding similarity to select top k chunks.
- **Step 3 (Context Synthesis):** Merge retrieved text + tables into a compact JSON structure for LLM reasoning.

**Mermaid Diagram:**

```mermaid
flowchart TD
    A["User Query"] --> B["Section Filter (Metadata)"]
    B --> C["Vector Similarity Search"]
    C --> D["Top-K Ranked Chunks"]
    D --> E["Context Composer"]
    E --> F["Structured Retrieval Context"]
```

**Retrieval YAML Config:**

```yaml
retriever:
  type: hybrid_hierarchical
  semantic_model: "sentence-transformers/all-mpnet-base-v2"
  k_per_section: 3
  global_k: 10
  section_weighting: true
```

**Example Output Context:**

```json
{
  "context": [
    {"section": "Financials", "content": "Revenue grew 25% YoY; PAT improved 15%."},
    {"section": "Risk Factors", "content": "Litigation pending for subsidiary..."}
  ]
}
```

---

## 5. Intelligent Agents Layer

This layer defines modular, specialized agents that process IPO data collaboratively — designed for chain-of-thought orchestration and task delegation (compatible with LangChain, CrewAI, or custom orchestrators).

### 5.1 Extractor Agent

**Purpose:**
Extract key financial, promoter, and business information from structured/unstructured RHP text.

**Input → Output Mapping:**

| Input Field | Description | Output Key |
| :--- | :--- | :--- |
| text_chunk | Text section (Risk Factors / Financials) | parsed_entities |
| tables | Extracted tables from RHP | structured_data |

**Example Prompt Logic (inline YAML):**

```yaml
extractor_agent:
  role: "Identify key IPO metrics, company details, and financial summaries."
  output_format: "json"
  schema:
    company_name: string
    issue_size_cr: float
    industry: string
    promoters: [string]
    risk_factors: [string]
```

**Python Example:**

```python
def extractor_agent_run(chunk_text):
    prompt = f"Extract key IPO details from this text: {chunk_text}"
    response = llm.invoke(prompt)
    return json.loads(response)
```

**Sample Output:**

```json
{
  "company_name": "ABC Infra Ltd",
  "issue_size_cr": 1250,
  "industry": "Infrastructure",
  "promoters": ["Rajesh Gupta", "Neha Mehta"],
  "risk_factors": ["Dependence on government contracts", "High debt ratio"]
}
```

### 5.2 Validator Agent

**Purpose:**
- Validate extracted entities for consistency, type safety, and schema conformity.
- Detects anomalies (e.g., invalid floats or missing keys).

**Validation YAML:**

```yaml
validator_agent:
  checks:
    - type: not_null
      fields: ["company_name", "industry"]
    - type: numeric_range
      field: "issue_size_cr"
      min: 1
      max: 100000
    - type: regex
      field: "company_name"
      pattern: "^[A-Z].*"
```

**Python Example:**

```python
def validate_data(data, schema):
    for field in schema["required"]:
        if field not in data or not data[field]:
            raise ValueError(f"Missing field: {field}")
    return True
```

**Output:**

```json
{"status": "valid", "errors": []}
```

### 5.3 Orchestrator Agent

**Purpose:**
Supervises the pipeline: manages Extractor → Validator → Output flow, retry logic, and storage updates.

**Control Flow:**

```mermaid
sequenceDiagram
  participant U as User
  participant O as Orchestrator
  participant E as Extractor
  participant V as Validator

  U->>O: Query IPO Summary
  O->>E: Send text chunk
  E-->>O: Extracted JSON
  O->>V: Validate extracted data
  V-->>O: Validation passed
  O-->>U: Return final structured IPO summary
```

**Python Example:**

```python
def orchestrator_run(document_chunks):
    final_output = []
    for chunk in document_chunks:
        try:
            extracted = extractor_agent_run(chunk)
            validate_data(extracted, {"required": ["company_name", "industry"]})
            final_output.append(extracted)
        except Exception as e:
            print(f"Retrying on error: {e}")
            continue
    return final_output
```

### 5.4 Agent Communication Example (Dialogue Form)

**Example Interaction Trace (Copilot-friendly):**

```
Extractor → "Found issue size: 1250 Cr, promoters: Rajesh Gupta, Neha Mehta"
Validator → "All fields valid. 'issue_size_cr' within range."
Orchestrator → "✅ Data accepted. Proceeding to aggregation."
Extractor → "Next section: Risk Factors — 3 major items identified."
Validator → "OK."
Orchestrator → "Merged into master IPO object."
```

---

## 6. Error Handling & Retry Logic

**Goal:**
Ensure pipeline resilience, especially when dealing with inconsistent PDFs or API failures.

**Error Strategy Table:**

| Layer | Error Type | Handling Strategy |
| :--- | :--- | :--- |
| Extractor | LLM parsing or JSON decode failure | Retry with simplified prompt |
| Validator | Missing fields | Log & skip, mark record as "partial" |
| Orchestrator | DB write or embedding failure | Queue for background retry |
| Embedding | API timeout | Exponential backoff (2, 4, 8s) |

**Python Snippet:**

```python
import time

def retry(func, retries=3, delay=2):
    for i in range(retries):
        try:
            return func()
        except Exception as e:
            print(f"Attempt {i+1} failed: {e}")
            time.sleep(delay * (i+1))
    raise RuntimeError("All retries failed.")
```

**Example Use:**

```python
retry(lambda: add_to_vector_db(texts, embeds, metas))
```

---

## 7. Mini Local Deployment Example

This section explains how to run the entire pipeline locally for development.

**File structure:**

```
ipo_rag/
│── main.py
│── config.yaml
│── .env
│── modules/
│   ├── extractor.py
│   ├── validator.py
│   ├── orchestrator.py
│   ├── vector_store.py
│   └── embedding.py
```

**Sample .env:**

```
OPENAI_API_KEY="sk-xxxxx"
VECTOR_DB_PATH="./vector_store"
```

**Sample config.yaml:**

```yaml
embedding:
  model_name: "sentence-transformers/all-mpnet-base-v2"

retriever:
  type: hybrid_hierarchical
```

**Run Command:**

```bash
python main.py --pdf ./sample_rhp.pdf --config ./config.yaml
```

**main.py Example:**

```python
from modules.orchestrator import orchestrator_run
from modules.ingest import parse_rhp_pdf

if __name__ == "__main__":
    doc = parse_rhp_pdf("sample_rhp.pdf")
    chunks = hierarchical_chunk(doc["text"])
    output = orchestrator_run(chunks)
    print(output)
```

---

## 8. Monitoring, Logging, and Reflection Loop

### 8.1 Monitoring Overview

**Goal:** Track pipeline health, agent performance, and processing times.

**Implementation:** Python logging + optional Prometheus/Grafana (future upgrade).

**Logging Example:**

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("IPO_AGI")

logger.info("Chunk 1 processed successfully by Extractor Agent")
logger.warning("Missing table detected on page 17")
logger.error("Vector DB write failed, retrying...")
```

### 8.2 Reflection Agent (Self-Correction & Feedback Loop)

**Purpose:**
- Evaluate Orchestrator's final output against sanity rules.
- Highlight inconsistencies, gaps, or anomalies.
- Generate "reflection logs" for human review.

**Reflection YAML Config:**

```yaml
reflection:
  rules:
    - check_missing_sections: ["Financials", "Risk Factors"]
    - validate_numeric_ranges: ["issue_size_cr", "PAT"]
    - cross_check_peer_data: true
```

**Python Example:**

```python
def reflection_check(final_output):
    issues = []
    for record in final_output:
        if "Financials" not in record:
            issues.append("Missing Financials section")
        if record.get("issue_size_cr", 0) <= 0:
            issues.append("Invalid issue size")
    return {"status": "review_needed" if issues else "ok", "issues": issues}
```

**Example Output:**

```json
{
  "status": "review_needed",
  "issues": ["Missing Financials section for ABC Infra Ltd"]
}
```

---

## 9. Future Upgrade Notes

- **Cloud Deployment:** Containerize agents for Kubernetes or serverless execution.
- **LLM Model Flexibility:** Swap between GPT-4, Claude, or local HF models.
- **Multimodal Analysis:** Extend to images, charts, and scanned tables.
- **Active Learning:** Feed verified outputs back into agent models for improved accuracy.
- **Security & Access Control:** Implement RBAC, encrypted vector storage, and API authentication.
- **Extended Orchestration:** Support asynchronous workflows, agent queues, and distributed RAG retrieval.

---

## 10. Full System Architecture Diagram

```mermaid
flowchart TD
    subgraph INPUT
        PDF["User uploads RHP PDF"]
    end

    subgraph INGESTION
        A["Text Extractor"] --> B["Table Extractor"]
        B --> C["Text + Table Cleaning"]
        C --> D["Hierarchical Chunking"]
    end

    subgraph EMBEDDING_LAYER
        D --> E["Embedding Generation"]
        E --> F["Vector Store (ChromaDB)"]
    end

    subgraph RAG_LAYER
        F --> G["Hybrid Hierarchical Retriever"]
    end

    subgraph AGENT_LAYER
        G --> H1["Data Extractor Agent"]
        G --> H2["Validator Agent"]
        H1 --> H2
        H2 --> H3["Fundamental Analyst Agent"]
        H2 --> H4["Market Pulse Agent"]
        H2 --> H5["Risk Auditor Agent"]
    end

    subgraph ORCHESTRATOR
        H3 --> O["Orchestrator Agent"]
        H4 --> O
        H5 --> O
        O --> R["Review & Reflection Agent"]
    end

    subgraph OUTPUT
        R --> OUT["Final Prediction & Report"]
    end
```

**Diagram Summary:**

1. User uploads document → ingestion → chunking.
2. Embeddings created → stored in vector DB → RAG retrieval.
3. Multiple agents query retrieved chunks → perform specialized reasoning.
4. Orchestrator consolidates outputs → Review/Reflection agent performs sanity check.
5. Final prediction report is produced with reasoning justification.

---

## 11. End-to-End Example Agent Flow

```
User uploads RHP → Extractor Agent extracts financials & risk factors
→ Validator Agent confirms schema correctness
→ Fundamental Analyst Agent calculates valuation vs peers
→ Market Pulse Agent fetches GMP & subscription data
→ Risk Auditor Agent flags potential promoter or offer structure risks
→ Orchestrator Agent aggregates all reports
→ Reflection Agent reviews & highlights anomalies
→ Final prediction: "Successful" / "Neutral" / "Unsuccessful"
```

---

## 12. Conclusion

This document provides a comprehensive, local-Python-based technical design for an IPO Analysis LLM pipeline:

- **Hybrid Hierarchical RAG** retrieval for large documents
- **Modular, agentic reasoning** layer
- **Configurable YAML** parameters
- **Inline code and schema** examples
- **Full error handling, logging, and reflection** support
- **Future-ready architecture** for cloud scaling and multimodal expansion

It is designed for readability, AI interpretability, and developer onboarding, making it suitable for PoC and MVP stages.

