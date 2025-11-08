# IPO-Analyst-AGI Implementation Plan

## 1. Technology Stack Recommendations

| Option | Stack Components | Rationale | Pros | Cons | Expected Complexity |
| --- | --- | --- | --- | --- | --- |
| **Primary (Recommended)** | **Language:** Python 3.11<br>**CLI:** Typer<br>**Config:** Pydantic + YAML (ruamel.yaml)<br>**Logging:** Python `logging` + `rich` console handler<br>**PDF Parsing:** pdfplumber, camelot-py[cv]<br>**Data Processing:** pandas, numpy<br>**Chunking:** custom hierarchy module + nltk for sentence tokenization<br>**Embeddings:** sentence-transformers (all-mpnet-base-v2) via Hugging Face Hub<br>**Vector DB:** ChromaDB (persistent, local)<br>**RAG/Agents:** CrewAI with custom scripted agents and task graph orchestration<br>**Scraping:** requests, BeautifulSoup4, cloudscraper fallback<br>**Testing:** pytest, pytest-mock, pytest-cov<br>**Task Automation:** nox for task orchestration | Python ecosystem best matches document AI workload, rich libraries for PDF parsing, embeddings, agent tooling, and strong Windows support. CrewAI provides declarative agent orchestration with built-in retry semantics. | Mature libraries; strong community support; excellent local dev experience; straightforward packaging; huggingface integration is native. | Python env management can be tricky on Windows; camelot requires Java & Ghostscript; CrewAI ecosystem still evolving (requires careful version pinning). | **Medium-High**: multi-agent orchestration, vector DB, scraping, reflection loop.
| **Alternative** | **Language:** Node.js 20 LTS<br>**CLI:** Commander.js<br>**Config:** dotenv + yaml<br>**Logging:** pino<br>**PDF Parsing:** pdf-parse, tabula-java via node bindings<br>**Embeddings:** Hugging Face Inference API (REST)<br>**Vector DB:** Weaviate local docker<br>**Agents:** LangChain.js + temporal workflows<br>**Testing:** Jest | Node.js works well for async scraping & CLI, large ecosystem for web integrations. | Strong async performance; single language if future frontend integration; numerous scraping libs. | PDF parsing less mature; heavier setup (Java deps & Docker for Weaviate); LangChain.js agent tooling less stable. | **High**: additional infra & less mature PDF tooling increase complexity.
| **Lightweight Prototype** | **Language:** Python 3.11<br>**CLI:** argparse<br>**Config:** built-in `configparser` + JSON<br>**Logging:** Python `logging` only<br>**PDF Parsing:** PyPDF2 text-only extraction<br>**Embeddings:** sentence-transformers local inference<br>**Vector Store:** FAISS in-memory<br>**Agents:** Simple sequential functions (no CrewAI orchestrator)<br>**Testing:** unittest | Fastest to bootstrap for quick demos, minimal dependencies. | Quick start; fewer external services; reduces learning curve. | Limited table extraction & chunking fidelity; no persistent storage; minimal reflection; scaling to full spec requires refactor. | **Low-Medium**: quick initial build but significant rework for production.

### Library & Tooling Recommendations
- **Argument Parsing:** Typer (click-based, auto help, type hints friendly).
- **Configuration Management:** ruamel.yaml for round-trip YAML editing + Pydantic models for validation.
- **Logging:** Standard `logging` with rotating `FileHandler` writing `/logs/YYYY-MM-DD.log` + `rich.logging.RichHandler` for colorized console output.
- **Testing Framework:** pytest with fixtures for PDF samples, vector store, HTTP mocks; `pytest-mock` for patching; `pytest-cov` for coverage.
- **Task Runner:** nox sessions for lint (`ruff`), type-check (`mypy`), tests, docs.
- **Static Analysis:** mypy, ruff, bandit (security), safety (dependency vulnerability checks). 

---

## 2. Executive Summary

IPO-Analyst-AGI is a modular, multi-agent command-line application that ingests Indian IPO Draft Red Herring Prospectus (DRHP) / Red Herring Prospectus (RHP) PDFs, performs hierarchical chunking and embedding, executes hybrid retrieval, and orchestrates specialized analyst agents to produce a verdict (Successful / Neutral / Unsuccessful) with a ~500-word thesis. The system targets Windows-based local development with internet connectivity for Hugging Face API usage and market data scraping. Core goals include deterministic data ingestion, configurable CrewAI-based orchestrator behavior, robust logging, and comprehensive testing to ensure financial insights are reproducible and auditable.

---

## 3. Functional Requirements

1. **CLI Pipeline Execution**
   - Command: `python main.py --pdf <path> --config <yaml> [--force-refresh] [--log-level INFO|DEBUG] [--skip-agents list]`.
   - Support multiple PDFs via glob or repeated flags.
   - Provide `--dry-run` to validate configuration without running agents.

2. **Configuration Handling**
   - Load default `config.yaml` and override via CLI path.
   - Validate against Pydantic models; fail-fast on invalid entries.
   - Support nested sections: chunking, embeddings, retriever, agents, orchestrator, reflection, logging, scraping.

3. **Document Ingestion**
   - Extract text per page with section metadata heuristics.
   - Extract tables with camelot; convert to normalized JSON (columns, rows, source page, table type).
   - Persist intermediate JSON under `data/processed/<doc_stem>.json`.

4. **Chunking**
   - Hierarchical chunking aligned with section headers; maintain overlap ≈100 tokens and `max_chunk_size≈1000`.
   - Tag table chunks distinctly.

5. **Embedding Generation**
   - Use Hugging Face `sentence-transformers/all-mpnet-base-v2` with local caching.
   - Implement batching, caching in `./embeddings_cache`.

6. **Vector Store**
   - Persist chunks & embeddings in ChromaDB under `./vector_store`.
   - Support collection per document; metadata filter by section.

7. **Hybrid Retrieval**
   - Stage 1: Filter by section metadata.
   - Stage 2: Cosine similarity search with `top_k=10`, `k_per_section=3`.
   - Compose retrieval payload JSON per query.

8. **Agent Layer**
   - Agents: Data_Extractor, Validation, Fundamental_Analyst, Market_Pulse, Risk_Auditor, Review.
  - Each agent has prompt templates, config, self-reflection logic, and tool access wrappers orchestrated through CrewAI task definitions.
   - Logging for start/end, confidence scores, retry events.

9. **External Tools**
   - `query_rhp_vector_db`: interface to retriever for queries.
   - `get_peer_company_data`: pluggable adapter (initial stub reads fixture JSON, later call real API).
   - `search_gmp_and_subscription`: scrape GMP/subscription data using requests/BeautifulSoup with fallback strategies.
   - `get_market_sentiment`: fetch NIFTY/Sensex data via free API (e.g., Alpha Vantage) with rate-limit handling.

10. **Orchestrator & Reflection**
  - CrewAI workflow orchestrating agents, respect weighting model.
  - Reflection loop re-invokes agents when confidence < threshold.

11. **Output Generation**
    - Structured JSON output (agents’ reports + verdict + assumptions sheet) saved under `outputs/<timestamp>_<doc_stem>.json`.
    - Human-readable thesis saved as Markdown (`outputs/<timestamp>_<doc_stem>.md`).

12. **Logging**
    - Console + daily rotating file logs with correlation IDs per run.
    - Log pipeline milestones, warnings for missing sections/tables, errors with stack traces.

13. **Testing & Validation**
    - Unit tests for chunking, validation schema, retriever filters, agent prompt formatting.
    - Integration test fixture from `tests/fixtures/sample_rhp.pdf` to verdict output.

14. **Documentation**
    - README updated after each milestone.
    - Auto-generated CLI help documented.

---

## 4. Non-Functional Requirements

- **Performance:** Process 300-page PDF within 5 minutes on mid-range Windows laptop (16 GB RAM) using GPU-optional pipeline.
- **Reliability:** Retry external calls with exponential backoff (2s, 4s, 8s); mark partial results without halting entire pipeline.
- **Observability:** Comprehensive logs, structured JSON records, optional verbose mode.
- **Security:** Store secrets in `.env` (HUGGINGFACE_API_KEY, DATA_API_KEY, etc.); exclude from version control.
- **Extensibility:** Swap embedding models or vector stores via config without code changes.
- **Usability:** CLI should provide descriptive errors, validation messages, and progress indicators.
- **Testability:** High unit test coverage (>80%) for non-LLM components; integration tests use deterministic fixtures.

---

## 5. CLI Interface Design

| Flag | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `--pdf` | Path or glob | Yes | Path(s) to DRHP/RHP PDF(s). Supports multiple flags. | `--pdf .\data\raw\sample_rhp.pdf` |
| `--config` | Path | No (defaults to `config.yaml`) | YAML configuration file. | `--config .\config\dev.yaml` |
| `--output-dir` | Path | No (default `outputs/`) | Override output directory. | `--output-dir .\artifacts` |
| `--log-level` | Choice | No (default `INFO`) | Log level (DEBUG, INFO, WARNING, ERROR). | `--log-level DEBUG` |
| `--dry-run` | Flag | No | Validate configuration & environment; skip pipeline execution. | `--dry-run` |
| `--force-refresh` | Flag | No | Ignore cached embeddings/vector store; rebuild. | `--force-refresh` |
| `--skip-agents` | Comma list | No | Skip specified agents (e.g., `Market_Pulse`). | `--skip-agents Market_Pulse` |
| `--version` | Flag | No | Show CLI version and exit. | `--version` |

### CLI Help Text (Typer auto-generated)
```
python main.py --help
Usage: main.py [OPTIONS]

  IPO-Analyst-AGI: Analyze DRHP/RHP PDFs and produce IPO verdicts.

Options:
  --pdf PATH               Path(s) to IPO PDF(s). May repeat for multiple files.  [required]
  --config PATH            Path to YAML configuration. Defaults to ./config.yaml.
  --output-dir PATH        Output directory for reports. Defaults to ./outputs.
  --log-level [DEBUG|INFO|WARNING|ERROR]
                           Minimum log level. Defaults to INFO.
  --dry-run                Validate configuration and environment without running pipeline.
  --force-refresh          Rebuild embeddings and vector store caches.
  --skip-agents TEXT       Comma-separated list of agents to skip.
  --version                Show application version and exit.
  --help                   Show this message and exit.
```

### Sample Execution
```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python main.py --pdf .\data\raw\sample_rhp.pdf --config .\config.yaml --log-level DEBUG
```

---

## 6. Input, Output, and Data Handling

### Input Artifacts
- PDFs under `data/raw/`.
- Configuration YAML(s) under `config/`.
- Optional fixtures (peer data, GMP snapshots) under `tests/fixtures/`.

### Intermediate Data
- `data/processed/<doc_stem>.json`: normalized text + tables + metadata.
- `embeddings_cache/<model>/<hash>.npy`: cached embedding vectors.
- `vector_store/`: ChromaDB persistent directory (configurable via `.env`).

### Output Artifacts
- `outputs/<timestamp>_<doc_stem>.json`: structured final report (verdict, scores, agent outputs, assumptions).
- `outputs/<timestamp>_<doc_stem>.md`: human-readable thesis (~500 words).
- `logs/YYYY-MM-DD.log`: daily log files.

### File Naming Conventions
- Use slugified document stems (`<company>_<year>`).
- Time stamps in ISO format `YYYYMMDDThhmmss`.

---

## 7. Logging and Monitoring Strategy

1. Initialize logger via dedicated module `modules/logging_utils.py`.
2. Setup `RichHandler` for color console output, `TimedRotatingFileHandler` (daily) for file logs.
3. Use `run_id` (UUID) attached via `LoggerAdapter` for correlation across components.
4. Emit structured log fields (`extra` dict) for agent name, document, stage.
5. Ensure logging setup occurs early (Phase 1 milestone).
6. Provide `--log-level` CLI override and config-driven default.
7. Consider future optional JSON logging mode.

---

## 8. High-Level Architecture

### Layered Modules (Target Structure)
```
modules/
  ingest.py
  chunking.py
  embedding.py
  vector_store.py
  retriever.py
  agents/
    __init__.py
    base.py
    data_extractor.py
    validation.py
    fundamental_analyst.py
    market_pulse.py
    risk_auditor.py
    review.py
  tools/
    __init__.py
    query_rhp_vector_db.py
    get_peer_company_data.py
    search_gmp_and_subscription.py
    get_market_sentiment.py
  orchestrator.py
  reflection.py
  logging_utils.py
  config_models.py
main.py
config.yaml
.env.example
logs/
outputs/
data/raw/
data/processed/
embeddings_cache/
vector_store/
```

### Component Interactions
1. **Main CLI** initializes logging, loads config, validates environment.
2. **Ingestion Module** extracts text/tables → structured JSON.
3. **Chunking Module** converts JSON to hierarchical chunks.
4. **Embedding Module** produces embeddings (caching results).
5. **Vector Store Module** manages Chroma collections.
6. **Retriever Module** performs two-stage filtering.
7. **Tool Wrappers** expose retrieval and external data sources to agents.
8. **Agents** run within CrewAI orchestrator, produce reports with confidence scores.
9. **Reflection Module** reviews outputs, requests re-runs if needed.
10. **Output Writer** consolidates final verdict and saves artifacts.

### Logging Integration
- Each module obtains logger via `get_logger(name)` to ensure consistent formatting.
- Agent execution logs include start/end, prompts (sanitized), decisions, retries.

---

## 9. External Integrations & Research Tasks

- **Hugging Face Hub:** Use `HUGGINGFACE_API_KEY` for hosted inference (if GPU unavailable) with `sentence-transformers/all-mpnet-base-v2`. For local inference, download model to cache.
- **Market Data:** Identify free APIs (e.g., Alpha Vantage, TwelveData) with rate limits; design adapter to abstract provider selection.
- **GMP & Subscription Scraping:** Research reliable sources (Chittorgarh, IPOWatch, 5paisa). Implement user-agent rotation, caching, HTML parsing, and error handling.
- **Peer Company Data:** Start with static JSON fixtures; plan for future integration with financial APIs (e.g., TickerTape, Screener, RapidAPI endpoints).

---

## 10. Configuration & Secret Management

- `.env` (excluded from Git):
  ```
  HUGGINGFACE_API_KEY=<token>
  VECTOR_DB_PATH=./vector_store
  MARKET_DATA_API_KEY=<optional>
  GMP_SCRAPER_USER_AGENT="Mozilla/5.0 ..."
  ```
- `config.yaml` sections: `ingestion`, `chunking`, `embedding`, `vector_db`, `retriever`, `agents`, `orchestrator`, `reflection`, `logging`, `scraping`.
- Provide environment validation command via Typer callback (Phase 0 milestone).

---

## 11. Testing Strategy

- **Unit Tests:**
  - Chunk segmentation logic (expected number of chunks, overlap constraints).
  - Table normalization routines (structure, metadata presence).
  - Embedding caching behavior (cache hit/miss).
  - Retriever filtering (section filtering, top_k selection) using synthetic data.
  - Agent prompt builders (schema compliance, JSON output validation).

- **Integration Tests:**
  - End-to-end pipeline using fixture PDF -> final JSON/MD output (with deterministic stubs for external calls).
  - Scraper adapters using recorded HTML fixtures (via `responses` or `requests-mock`).
  - Orchestrator workflow with stubbed agent outputs verifying weighting logic.

- **Static Analysis:**
  - `ruff`, `mypy`, `bandit`, `safety` executed via nox sessions.

- **Continuous Verification:**
  - Each milestone includes instructions to run `pytest`, `nox -s lint`, etc.

---

## 12. Development Roadmap

### Phase 0 – Environment & Project Scaffolding

**Milestone 0.1: Repository Initialization**
- **Subtasks:**
  1. Create base folders (`modules`, `data/raw`, `tests`, `logs`, `outputs`, `config`).
  2. Initialize `.gitignore`, `README.md`, `pyproject.toml` (poetry) or `requirements.txt` (pip-tools) based on chosen dependency strategy.
  3. Set up virtual environment: `python -m venv .venv` → `.\.venv\Scripts\Activate.ps1`.
  4. Install core tooling: `pip install typer rich pdfplumber camelot-py[cv] sentence-transformers chromadb requests beautifulsoup4 cloudscraper pandas numpy langchain crewai pytest pytest-mock pytest-cov nox ruff mypy bandit safety`.
  5. Create `noxfile.py` with sessions for lint, type-check, tests, coverage.
- **Deliverables:** baseline repo structure, dependency lock file.
- **Acceptance Criteria:** `nox -s lint` and `nox -s tests` succeed (initial stub tests), README updated.
- **Checkpoint:** Commit with message `chore: bootstrap project structure`.

**Milestone 0.2: Configuration & Secrets Baseline**
- **Subtasks:**
  1. Add `.env.example` with required variables.
  2. Draft `config.yaml` with placeholder sections aligning to design doc.
  3. Implement `modules/config_models.py` skeleton with Pydantic models and validation command (no full logic yet).
  4. Add unit test to ensure config validation fails on missing sections.
- **Deliverables:** validated config structure.
- **Acceptance Criteria:** `pytest tests/test_config_models.py` passes.
- **Checkpoint:** Update README with configuration instructions, commit `feat: add base config validation`.

### Phase 1 – Logging & Utility Foundations (Early Logging Focus)

**Milestone 1.1: Logging Infrastructure**
- **Subtasks:**
  1. Implement `modules/logging_utils.py` providing `setup_logging(config)` and `get_logger(name, run_id)`.
  2. Configure daily rotating file handler writing to `logs/YYYY-MM-DD.log` and console Rich handler.
  3. Add CLI bootstrap to initialize logging before major steps.
  4. Write tests verifying log file creation and log level overrides (use `tmp_path`).
- **Deliverables:** logging utility integrated with CLI stub.
- **Acceptance Criteria:** Running `python main.py --dry-run --pdf dummy.pdf` creates log file and prints friendly message.
- **Checkpoint:** README logging section, commit `feat: add structured logging utilities`.

**Milestone 1.2: CLI Shell & Environment Checks**
- **Subtasks:**
  1. Implement `main.py` skeleton using Typer with CLI options.
  2. Add `--version`, `--dry-run` behavior calling config & environment checks.
  3. Integrate logging setup early in CLI.
  4. Tests verifying CLI command parsing (use `typer.testing.CliRunner`).
- **Acceptance Criteria:** `python main.py --dry-run` passes with informative output.
- **Checkpoint:** commit `feat: scaffold cli entrypoint`.

### Phase 2 – Ingestion Layer

**Milestone 2.1: PDF Text Extraction**
- **Subtasks:**
  1. Implement `modules/ingest.py` functions: `extract_text(pdf_path)` returning list of page dicts (page_no, text).
  2. Add heuristics for section detection (regex for uppercase headings, table of contents cues).
  3. Unit tests with fixture PDF verifying section detection.
- **Acceptance Criteria:** `pytest tests/ingest/test_extract_text.py` passes; logs show ingestion timeline.
- **Checkpoint:** commit `feat: add pdf text ingestion`.

**Milestone 2.2: Table Extraction & Normalization**
- **Subtasks:**
  1. Integrate camelot for table extraction; convert to JSON with metadata.
  2. Implement fallback to tabula or pdfplumber for failure cases (configurable).
  3. Save combined ingestion output to `data/processed/<doc>.json`.
  4. Tests verifying table schema and error handling.
- **Acceptance Criteria:** Sample fixture produces expected JSON snapshot.
- **Checkpoint:** commit `feat: support table extraction`.

### Phase 3 – Chunking & Preprocessing

**Milestone 3.1: Hierarchical Chunker**
- **Subtasks:**
  1. Implement `modules/chunking.py` with `chunk_document(processed_json, config)`.
  2. Ensure chunk metadata includes section, page range, overlap.
  3. Tests verifying chunk lengths, overlap, table tagging.
- **Acceptance Criteria:** `pytest tests/chunking/test_chunking.py` passes; chunk stats logged.
- **Checkpoint:** commit `feat: implement hierarchical chunking`.

**Milestone 3.2: Quality Metrics & Visualization**
- **Subtasks:**
  1. Add optional debug output summarizing chunk counts per section.
  2. CLI flag `--report-chunk-stats` to export CSV/JSON summary.
- **Acceptance Criteria:** Running CLI with flag outputs summary file.
- **Checkpoint:** commit `feat: add chunk analytics`.

### Phase 4 – Embeddings & Vector Store

**Milestone 4.1: Embedding Service**
- **Subtasks:**
  1. Implement `modules/embedding.py` handling caching, batching.
  2. Integrate Hugging Face API or local inference per config.
  3. Tests mocking Hugging Face client verifying caching.
- **Acceptance Criteria:** Embedding cache hits logged; tests pass.
- **Checkpoint:** commit `feat: add embedding generation`.

**Milestone 4.2: ChromaDB Integration**
- **Subtasks:**
  1. Build `modules/vector_store.py` to manage collections per document.
  2. Add functions `persist_chunks(chunks)` and `query_collection(...)`.
  3. Integration test verifying persistence and retrieval.
- **Acceptance Criteria:** Data persisted to `./vector_store`, tests pass.
- **Checkpoint:** commit `feat: integrate chromadb storage`.

### Phase 5 – Hybrid Retrieval Engine

**Milestone 5.1: Two-Stage Retriever**
- **Subtasks:**
  1. Implement `modules/retriever.py` performing metadata filter then semantic search.
  2. Config-driven `top_k`, `k_per_section`, scoring weights.
  3. Tests using synthetic embeddings verifying ranking.
- **Acceptance Criteria:** Retriever returns expected results; logs include retrieval metrics.
- **Checkpoint:** commit `feat: add hybrid retriever`.

**Milestone 5.2: Tool Wrappers**
- **Subtasks:**
  1. Implement `modules/tools/query_rhp_vector_db.py` using retriever.
  2. Build placeholders for other tools (`get_peer_company_data`, etc.) with stub data and logging.
  3. Tests verifying tool interfaces and stub outputs.
- **Acceptance Criteria:** Tools accessible to agents; stub tests run.
- **Checkpoint:** commit `feat: add tool wrappers`.

### Phase 6 – Agent Layer

**Milestone 6.1: Agent Base & Data Extractor**
- **Subtasks:**
  1. Implement base agent class with prompt templating, logging, self-check interface.
  2. Create Data_Extractor agent with output schema and confidence check re-query.
  3. Unit tests with mocked LLM responses.
- **Acceptance Criteria:** Agent returns structured JSON; tests verify re-query logic.
- **Checkpoint:** commit `feat: implement data extractor agent`.

**Milestone 6.2: Validation Agent & Schema Enforcement**
- **Subtasks:**
  1. Build Validation agent referencing chunk data and table snapshots.
  2. Implement ±2% tolerance checks; log discrepancies; request re-extraction if needed.
  3. Tests with synthetic data verifying validation outcomes.
- **Acceptance Criteria:** Validation agent errors captured; tests pass.
- **Checkpoint:** commit `feat: add validation agent`.

**Milestone 6.3: Analytical Agents**
- **Subtasks:**
  1. Implement Fundamental_Analyst (with peer data stub).
  2. Implement Market_Pulse (scraping adapter with caching & rate limit handling).
  3. Implement Risk_Auditor (self-critique loop).
  4. Unit/integration tests for each with mocked external calls.
- **Acceptance Criteria:** Agents produce JSON outputs with confidence scores.
- **Checkpoint:** commit `feat: add analytical agents`.

**Milestone 6.4: Review Agent & Assumptions Sheet**
- **Subtasks:**
  1. Implement Review agent summarizing uncertainties.
  2. Ensure output schema appended to final report.
  3. Tests verifying assumption sheet generation.
- **Acceptance Criteria:** Review agent outputs integrated; tests pass.
- **Checkpoint:** commit `feat: add review agent`.

### Phase 7 – Orchestrator & Reflection (CrewAI)

**Milestone 7.1: CrewAI Workflow**
- **Subtasks:**
  1. Implement CrewAI task graph aligning with specified flow (ingest → chunk → embed → etc.).
  2. Configure concurrency where safe (parallel agent execution after validation) using CrewAI crew hierarchies.
  3. Tests using mocked agents verifying task execution order.
- **Acceptance Criteria:** Orchestrator runs end-to-end with stubbed agents.
- **Checkpoint:** commit `feat: wire crewai orchestrator`.

**Milestone 7.2: IPO Success Model Aggregation**
- **Subtasks:**
  1. Implement weighting logic (40/30/20/10) to compute final verdict.
  2. Provide textual thesis generator referencing agent findings.
  3. Tests verifying verdict calculations.
- **Acceptance Criteria:** Weighted scores align with expectations; tests pass.
- **Checkpoint:** commit `feat: add verdict synthesis`.

**Milestone 7.3: Reflection Loop & Retries**
- **Subtasks:**
  1. Add confidence threshold triggers for reruns.
  2. Implement CrewAI orchestrator logic to requeue agents when flagged.
  3. Tests simulating low confidence path.
- **Acceptance Criteria:** Reflection loop works; logs record re-invocations.
- **Checkpoint:** commit `feat: enable reflection loop`.

### Phase 8 – Output Packaging & Finalization

**Milestone 8.1: Output Writers & Thesis Formatting**
- **Subtasks:**
  1. Implement JSON/Markdown output module with templates.
  2. Ensure 500-word thesis includes citations to agents/sections.
  3. Tests verifying file creation, size, schema.
- **Acceptance Criteria:** Output files created in `outputs/`; tests pass.
- **Checkpoint:** commit `feat: format final outputs`.

**Milestone 8.2: Documentation & Developer Experience**
- **Subtasks:**
  1. Expand README with setup, usage, troubleshooting, logging info.
  2. Add `docs/` folder with architecture overview, diagrams, agent reference.
  3. Provide sample `.env.example`, config variations (dev, prod).
- **Acceptance Criteria:** Documentation reviewed; lint/tests pass.
- **Checkpoint:** commit `docs: add developer guide`.

**Milestone 8.3: Release Candidate**
- **Subtasks:**
  1. Run full test suite & static analysis (nox sessions).
  2. Execute end-to-end pipeline on sample PDF; archive outputs as fixture.
  3. Create `CHANGELOG.md`, bump version, tag release candidate.
- **Acceptance Criteria:** All tests green, coverage target met, outputs validated.
- **Checkpoint:** commit `chore: prepare release candidate`, tag `v0.1.0-rc1`.

---

## 13. Project Checkpoints & Git Workflow

- After each milestone, update `README.md` to reflect new capabilities.
- Run `nox -s tests` (or `pytest`) and `nox -s lint` before committing.
- Use Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`).
- Maintain feature branches per milestone (e.g., `feature/m1-logging`).
- Recommend creating Git tags for major checkpoints (Phase completions).

---

## 14. Verification Checklist (Recurring per Phase)

- [ ] Virtual environment activated (`Get-Command python` shows venv path).
- [ ] `.env` contains valid tokens (`HUGGINGFACE_API_KEY`).
- [ ] `python main.py --dry-run --pdf .\data\raw\sample_rhp.pdf` succeeds.
- [ ] `pytest` suite passes (with coverage report).
- [ ] Latest logs present in `logs/YYYY-MM-DD.log`.
- [ ] Outputs directory contains expected artifacts after full run.

---

## 15. Future Enhancements (Post-MVP)

- Support multimodal parsing (figures, images) with OCR.
- Integrate GPU acceleration for embeddings (CUDA detection).
- Add web dashboard for result visualization.
- Expand to cloud deployment (Docker, Azure Functions, or AWS Lambda).
- Introduce active learning loop using human feedback on verdict quality.
