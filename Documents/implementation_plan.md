# Phase 0: Foundation & Setup

**Duration Estimate:** 2-3 days  
**Goal:** Establish project structure, Docker services, and base configuration.

## Milestone 0.1: Project Initialization

### Subtask 0.1.1: Create Project Structure

- Create all directories (`src/`, `tests/`, `data/`, `logs/`, `scripts/`)
- Create `__init__.py` files
- Setup proper Python package structure

### Subtask 0.1.2: Initialize Git Repository

- Initialize git
- Create `.gitignore`
- Initial commit

### Subtask 0.1.3: Create Base Configuration Files

- Create `requirements.txt`
- Create `docker-compose.yml`
- Create `.env` template

**Checklist:**

- [ ] All directories created with proper `__init__.py` files
- [ ] Git repository initialized with `.gitignore`
- [ ] Base configuration files in place

---

## Milestone 0.2: Core Configuration Module

### Subtask 0.2.1: Create `src/core/config.py`

- Implement Pydantic Settings
- Define all environment variables
- Add validation for required fields

### Subtask 0.2.2: Create `src/core/logger.py`

- Setup Loguru with console and file handlers
- Configure JSON formatting for production logs
- Add log rotation and retention

### Subtask 0.2.3: Test Configuration Loading

- Create test script
- Verify all settings load correctly
- Test logger output

**Checklist:**

- [ ] `config.py` loads environment variables correctly
- [ ] Logger writes to both console and file
- [ ] Test script validates configuration

---

## Milestone 0.3: Database Initialization

### Subtask 0.3.1: Create PostgreSQL Schema

- Write `init_db.sql` with all tables
- Add TimescaleDB hypertables
- Create helper functions (velocity calculation)

### Subtask 0.3.2: Initialize Database

- Run init script via Docker
- Verify tables created
- Test helper functions

### Subtask 0.3.3: Create Database Connection Manager

- Implement `src/core/database.py`
- Add PostgreSQL connection pooling
- Add Redis client wrapper

### Subtask 0.3.4: Test Database Connections

- Create `scripts/test_connections.py`
- Test PostgreSQL queries
- Test Redis pub/sub

**Checklist:**

- [ ] Database schema initialized (4 tables)
- [ ] Connection managers work correctly
- [ ] Both PostgreSQL and Redis tests pass

---

## Milestone 0.4: State Management Data Models

### Subtask 0.4.1: Create `src/core/state.py`

- Define all Pydantic models
- Add enums (PredictionType, ConfidenceLevel, AgentType)
- Create fact sheet models
- Create report models
- Create OrchestratorState model

### Subtask 0.4.2: Test State Models

- Create test script
- Validate serialization/deserialization
- Test all model validations

**Checklist:**

- [ ] All Pydantic models defined
- [ ] Models serialize to/from JSON correctly
- [ ] Validation rules work as expected

---

## Phase 0 Deliverables:

- ✅ Project structure established
- ✅ Docker services running
- ✅ Database schema created
- ✅ Configuration and logging systems operational
- ✅ Type-safe state models defined

---
---

# Phase 1: Document Ingestion & RAG

**Duration Estimate:** 4-5 days  
**Goal:** Parse PDF documents, generate embeddings, and implement RAG query tool.

## Milestone 1.1: PDF Parsing Infrastructure

### Subtask 1.1.1: Create `src/ingestion/pdf_parser.py`

- Implement RHP PDF text extraction using pdfplumber
- Implement table extraction using tabula-py
- Add metadata extraction (IPO dates, company name, issue size)
- Handle multi-page tables

### Subtask 1.1.2: Create `src/ingestion/pdf_parser.py` (Anchor List Parser)

- Add anchor investor list parsing
- Extract investor names and allocations
- Parse structured tables from anchor document

### Subtask 1.1.3: Test PDF Parsing

- Create test with sample RHP PDF
- Verify text extraction accuracy
- Verify table parsing accuracy
- Test with sample Anchor List PDF

**Checklist:**

- [ ] RHP parser extracts text and tables correctly
- [ ] Anchor list parser extracts investor data
- [ ] Metadata extraction works (dates, company name)
- [ ] Test with real sample PDFs passes

---

## Milestone 1.2: Text Chunking & Embedding Generation

### Subtask 1.2.1: Create `src/ingestion/chunker.py`

- Implement semantic chunking strategy
- Add section-aware chunking (preserve context)
- Handle overlapping chunks for continuity
- Tag chunks with metadata (source, section, page range)

### Subtask 1.2.2: Create `src/ingestion/embedder.py`

- Integrate Hugging Face embedding model (e.g., sentence-transformers)
- Implement batch embedding generation
- Add progress tracking for large documents
- Cache embeddings to avoid recomputation

### Subtask 1.2.3: Test Chunking and Embedding

- Test chunk sizes are appropriate (not too large/small)
- Verify metadata tags are preserved
- Test embedding generation performance

**Checklist:**

- [ ] Text chunks are semantically coherent
- [ ] Metadata (source, section, page) attached to chunks
- [ ] Embeddings generate successfully
- [ ] Performance is acceptable (<5 min for 300-page PDF)

---

## Milestone 1.3: ChromaDB Vector Store Setup

### Subtask 1.3.1: Create ChromaDB Collections

- Setup persistent ChromaDB in `data/vector_store/`
- Create separate collections for RHP and Anchor docs
- Configure metadata filters (source, section, company)

### Subtask 1.3.2: Implement Document Ingestion Pipeline

- Create end-to-end ingestion function
- Parse PDF → Chunk → Embed → Store in ChromaDB
- Add progress logging at each step
- Handle errors gracefully (partial failures)

### Subtask 1.3.3: Test ChromaDB Storage

- Ingest sample RHP document
- Verify chunks stored correctly
- Test metadata filtering
- Query vector DB to retrieve relevant chunks

**Checklist:**

- [ ] ChromaDB persists to disk correctly
- [ ] Both RHP and Anchor collections created
- [ ] Ingestion pipeline completes successfully
- [ ] Metadata filters work (can filter by source/section)

---

## Milestone 1.4: RAG Query Tool Implementation

### Subtask 1.4.1: Create `src/tools/rag_query_tool.py`

- Implement CrewAI tool for querying vector DB
- Add semantic search with similarity threshold
- Add metadata filtering (section, source)
- Return top-k results with context

### Subtask 1.4.2: Add Hybrid Retrieval (Optional Enhancement)

- Combine semantic search with keyword matching
- Prioritize results from specific sections (e.g., "Financials")

### Subtask 1.4.3: Test RAG Query Tool

- Test with sample queries ("Extract revenue data")
- Verify relevant chunks returned
- Test section filtering
- Measure retrieval accuracy

**Checklist:**

- [ ] RAG tool returns relevant chunks for queries
- [ ] Metadata filtering works correctly
- [ ] CrewAI tool integration functional
- [ ] Retrieval accuracy validated with test queries

---

## Phase 1 Deliverables:

- ✅ PDF parsing for RHP and Anchor documents
- ✅ Text chunking with metadata preservation
- ✅ ChromaDB vector store with embeddings
- ✅ RAG query tool for agent use

---
---

# Phase 2: Cold Analysis Agents

**Duration Estimate:** 5-6 days  
**Goal:** Implement static analysis agents that run once during initialization.

## Milestone 2.1: Data Extractor Agent

### Subtask 2.1.1: Create `src/agents/data_extractor.py`

- Implement CrewAI agent with RAG query tool
- Define extraction tasks (financials, promoters, anchors, offer structure)
- Use structured output prompts (JSON schema)

### Subtask 2.1.2: Implement Financial Data Extraction

- Extract revenue, PAT for 3 fiscal years
- Extract issue size, fresh issue, OFS breakdown
- Extract price band and dates
- Store as FinancialFactSheet

### Subtask 2.1.3: Implement Promoter Data Extraction

- Extract promoter names and shareholdings
- Extract pledged share percentages
- Store as PromoterFactSheet

### Subtask 2.1.4: Implement Anchor Investor Extraction

- Extract anchor investor names and allocations
- Categorize by investor type (Domestic/Foreign/Insurance)
- Store as AnchorFactSheet

### Subtask 2.1.5: Test Data Extractor Agent

- Test with sample RHP and Anchor PDFs
- Validate extraction accuracy vs. manual review
- Ensure all fact sheets generated correctly

**Checklist:**

- [ ] Data Extractor agent created with RAG tool access
- [ ] Financial fact sheet extraction >95% accurate
- [ ] Promoter fact sheet extraction complete
- [ ] Anchor fact sheet extraction complete
- [ ] All extractions tested with real documents

---

## Milestone 2.2: Validation Agent

### Subtask 2.2.1: Create `src/agents/validator.py`

- Implement CrewAI agent for cross-checking data
- Add numerical validation rules (revenue growth consistency)
- Check for missing fields

### Subtask 2.2.2: Implement Validation Rules

- Revenue trend validation (FY3 >= FY2 >= FY1 for growing companies)
- OFS percentage calculation check (OFS/Total Issue = OFS%)
- Pledged shares validation (must be <= total holding)
- Date validation (Close date > Open date)

### Subtask 2.2.3: Test Validator Agent

- Test with correct data (should pass)
- Test with intentionally incorrect data (should flag errors)
- Verify all validation rules trigger correctly

**Checklist:**

- [ ] Validator agent implemented
- [ ] All validation rules defined and tested
- [ ] Agent correctly flags inconsistencies
- [ ] Agent passes valid data without errors

---

## Milestone 2.3: Fundamental Analyst Agent

### Subtask 2.3.1: Create `src/tools/peer_data_tool.py`

- Implement screener.in API integration
- Add fallback to manual CSV upload
- Fetch P/E, P/B, RoE for peer companies

### Subtask 2.3.2: Create `src/agents/fundamental_analyst.py`

- Implement CrewAI agent with peer data tool
- Calculate IPO company metrics (P/E, P/B)
- Compare against peer averages
- Generate valuation conclusion (Overvalued/Fairly Valued/Undervalued)

### Subtask 2.3.3: Implement Valuation Logic

- P/E premium/discount calculation
- P/B comparison
- RoE comparison
- Weighted scoring for valuation conclusion

### Subtask 2.3.4: Test Fundamental Analyst Agent

- Test with sample IPO data
- Verify peer data fetching works
- Validate valuation calculations
- Check reasoning quality

**Checklist:**

- [ ] Peer data tool fetches financial metrics
- [ ] Fundamental analyst agent implemented
- [ ] Valuation calculations correct
- [ ] ValuationReport generated with reasoning

---

## Milestone 2.4: Risk Auditor Agent

### Subtask 2.4.1: Create `src/agents/risk_auditor.py`

- Implement CrewAI agent with RAG query tool
- Define risk identification tasks
- Search for risk keywords in RHP

### Subtask 2.4.2: Implement Risk Detection Logic

- OFS risk assessment (100% OFS = High Risk)
- Promoter pledge risk (>50% pledged = High Risk)
- Litigation risk (search for legal cases)
- Regulatory risk (search for SEBI/compliance issues)

### Subtask 2.4.3: Implement Risk Scoring

- Calculate composite risk score (0-10 scale)
- Categorize as Low/Medium/High
- Generate risk reasoning

### Subtask 2.4.4: Test Risk Auditor Agent

- Test with high-risk IPO scenario
- Test with low-risk IPO scenario
- Verify all risk categories detected
- Validate risk scoring logic

**Checklist:**

- [ ] Risk auditor agent implemented
- [ ] All risk categories checked (OFS, pledge, litigation, regulatory)
- [ ] Risk scoring algorithm validated
- [ ] RiskReport generated with red flags

---

## Milestone 2.5: Cold Analysis Crew Integration

### Subtask 2.5.1: Create `src/crews/cold_analysis_crew.py`

- Define CrewAI crew with Data Extractor, Validator, Fundamental Analyst, Risk Auditor
- Define sequential task execution order
- Setup inter-agent communication

### Subtask 2.5.2: Implement End-to-End Cold Analysis

- Orchestrate all agents in sequence
- Pass fact sheets between agents
- Collect all reports

### Subtask 2.5.3: Test Cold Analysis Crew

- Run full cold analysis on sample IPO
- Verify all agents execute correctly
- Check output completeness
- Measure total execution time

**Checklist:**

- [ ] Cold analysis crew created
- [ ] All agents execute in correct order
- [ ] Reports passed between agents correctly
- [ ] End-to-end test completes successfully

---

## Phase 2 Deliverables:

- ✅ Data Extractor agent with fact sheet generation
- ✅ Validation agent with cross-checking logic
- ✅ Fundamental Analyst agent with valuation analysis
- ✅ Risk Auditor agent with red flag detection
- ✅ Cold Analysis Crew orchestrating all agents

---
---

# Phase 3: Hot Loop Agents

**Duration Estimate:** 6-7 days  
**Goal:** Implement real-time monitoring agents for quantitative and qualitative analysis.

## Milestone 3.1: GMP & Subscription Scraper Tool

### Subtask 3.1.1: Create `src/tools/gmp_scraper_tool.py`

- Setup Playwright for headless browser scraping
- Implement scraper for chittorgarh.com (or target website)
- Extract GMP, QIB, Retail, NII subscription data

### Subtask 3.1.2: Add Robustness to Scraper

- Handle JavaScript-rendered content
- Add retry logic with exponential backoff
- Handle CAPTCHA detection (log error if encountered)
- Add rate limiting delays

### Subtask 3.1.3: Test GMP Scraper Tool

- Test with live IPO data
- Verify all metrics extracted correctly
- Test error handling (website down, CAPTCHA)
- Validate data format (convert strings to floats)

**Checklist:**

- [ ] Playwright setup and working
- [ ] Scraper extracts GMP and subscription data
- [ ] Error handling implemented
- [ ] Test with real website passes

---

## Milestone 3.2: Velocity Calculator Tool

### Subtask 3.2.1: Create `src/tools/velocity_calculator.py`

- Implement PostgreSQL query wrapper
- Fetch current and previous metrics
- Calculate percentage change
- Calculate time elapsed between measurements

### Subtask 3.2.2: Test Velocity Calculator

- Insert test data into PostgreSQL
- Query velocity metrics
- Verify calculations correct
- Test edge cases (zero previous value, negative growth)

**Checklist:**

- [ ] Velocity calculator queries PostgreSQL
- [ ] Percentage change calculated correctly
- [ ] Handles edge cases properly
- [ ] Test with sample data passes

---

## Milestone 3.3: Quantitative Pulse Agent

### Subtask 3.3.1: Create `src/agents/quantitative_pulse.py`

- Implement CrewAI agent with GMP scraper and velocity calculator tools
- Define analysis task (fetch current data, calculate velocity, generate signal)

### Subtask 3.3.2: Implement Velocity Analysis Logic

- Compare current vs previous metrics
- Identify trends (up/down/flat)
- Detect explosive growth (e.g., QIB jumps from 0.06x to 117x)

### Subtask 3.3.3: Implement Signal Generation

Define signal rules:

- **MAXIMUM BULLISH:** QIB velocity >1000% AND QIB >50x
- **BULLISH:** QIB velocity >100% AND QIB >10x
- **BEARISH:** QIB velocity <-20%
- **NEUTRAL:** Otherwise

Generate signal reasoning

### Subtask 3.3.4: Implement Metric Persistence

- Save current metrics to PostgreSQL
- Update time-series data
- Log analysis to system audit log

### Subtask 3.3.5: Test Quantitative Pulse Agent

- Test with mock GMP data (simulate different scenarios)
- Verify signal generation logic
- Check PostgreSQL persistence
- Validate QuantitativeReport output

**Checklist:**

- [ ] Quantitative Pulse agent implemented
- [ ] Velocity analysis works correctly
- [ ] Signal generation rules validated
- [ ] Metrics saved to PostgreSQL
- [ ] Agent tested with various scenarios

---

## Milestone 3.4: Market Research Tool (Perplexity API)

### Subtask 3.4.1: Create `src/tools/market_research_tool.py`

- Integrate Perplexity API
- Implement deep search function
- Add source extraction from results
- Format results with citations

### Subtask 3.4.2: Add Query Optimization

- Craft effective search queries for IPO analysis
- Add date filters for recent news
- Handle API rate limits

### Subtask 3.4.3: Test Market Research Tool

- Test with sample IPO queries
- Verify source URLs extracted
- Check result relevance
- Validate API error handling

**Checklist:**

- [ ] Perplexity API integration works
- [ ] Search results include citations
- [ ] Query optimization implemented
- [ ] API error handling robust

---

## Milestone 3.5: Qualitative Research Agent

### Subtask 3.5.1: Create `src/agents/qualitative_research.py`

- Implement CrewAI agent with market research tool
- Define two internal tasks: Hype Analysis and Diligence Check

### Subtask 3.5.2: Implement Hype Analysis Task

- Search for recent IPO news and analyst opinions
- Extract sentiment from search results
- Classify sentiment (Bullish/Neutral/Bearish)
- Aggregate sentiment breakdown
- Select top 5 sources for citation

### Subtask 3.5.3: Implement Sentiment Classification

- Define keyword-based classifier (or use LLM)
- Count bullish/neutral/bearish articles
- Generate overall sentiment

### Subtask 3.5.4: Implement Diligence Check Task

- Research promoter backgrounds
- Research anchor investor reputations
- Identify red flags (legal issues, scandals)
- Assess anchor list quality (marquee institutions)

### Subtask 3.5.5: Implement Quality Scoring

- Score anchor quality (Excellent/Good/Average)
- Count marquee institutions
- Detect promoter red flags
- Calculate composite quality score (0-10)

### Subtask 3.5.6: Test Qualitative Research Agent

- Test hype analysis with sample IPO
- Verify sentiment classification accuracy
- Test diligence check with known cases
- Validate source citations present

**Checklist:**

- [ ] Qualitative Research agent implemented
- [ ] Hype analysis generates HypeReport with sources
- [ ] Diligence check generates DiligenceReport with sources
- [ ] Sentiment classification works correctly
- [ ] Quality scoring validated
- [ ] All reports include minimum 2 cited sources

---

## Milestone 3.6: Hot Loop Crew Integration

### Subtask 3.6.1: Create Hot Loop Crew Files

- Create `src/crews/quantitative_pulse_crew.py`
  - Define QuantitativePulseCrew class
  - Configure agent with GMP scraper and velocity calculator tools
  - Define analysis task for market metrics monitoring
  - Add Redis publishing logic for `ipo_quant_updates` channel

- Create `src/crews/qualitative_research_crew.py`
  - Define QualitativeResearchCrew class
  - Configure agent with market research tool (Perplexity API)
  - Define hype analysis task
  - Define diligence check task
  - Add Redis publishing logic for `ipo_qual_updates` channel

### Subtask 3.6.2: Test Hot Loop Crews

- Test Quantitative Pulse crew execution independently
- Test Qualitative Research crew execution independently
- Verify reports generated correctly
- Check execution time (<5 min per crew)

**Checklist:**

- [ ] `quantitative_pulse_crew.py` created with QuantitativePulseCrew class
- [ ] `qualitative_research_crew.py` created with QualitativeResearchCrew class
- [ ] Both crews execute successfully independently
- [ ] Reports conform to expected schemas
- [ ] Performance acceptable (<5 min per crew execution)
- [ ] Redis publishing works for both channels

---

## Phase 3 Deliverables:

- ✅ GMP & Subscription scraper tool
- ✅ Velocity calculator tool
- ✅ Quantitative Pulse agent with signal generation
- ✅ Market research tool (Perplexity API)
- ✅ Qualitative Research agent with hype + diligence tasks
- ✅ QuantitativePulseCrew for 3-hour market monitoring
- ✅ QualitativeResearchCrew for 8-hour news/diligence monitoring

---
---

# Phase 4: Orchestrator & State Management

**Duration Estimate:** 5-6 days  
**Goal:** Implement central orchestrator with Redis event-driven re-synthesis.

## Milestone 4.1: Orchestrator Core Logic

### Subtask 4.1.1: Create `src/orchestrator/orchestrator.py`

- Implement OrchestratorAgent class
- Add state initialization method
- Add state loading/saving to PostgreSQL
- Define state version tracking

### Subtask 4.1.2: Implement Cold Analysis Initialization

- Trigger all cold analysis agents
- Collect all fact sheets and reports
- Initialize OrchestratorState
- Generate baseline prediction

### Subtask 4.1.3: Test Orchestrator Initialization

- Run cold analysis for sample IPO
- Verify state initialized correctly
- Check baseline prediction generated
- Validate state saved to PostgreSQL

**Checklist:**

- [ ] Orchestrator class created
- [ ] Cold analysis initialization works
- [ ] State persists to PostgreSQL
- [ ] Baseline prediction generated

---

## Milestone 4.2: Heuristic Synthesis Prompt

### Subtask 4.2.1: Create `src/orchestrator/synthesis.py`

- Implement synthesis prompt builder
- Aggregate all reports into comprehensive context
- Define heuristic reasoning guidelines

### Subtask 4.2.2: Implement LLM Synthesis Call

- Use Hugging Face model for prediction generation
- Parse structured JSON output (prediction, confidence, thesis)
- Extract key sources from reasoning

### Subtask 4.2.3: Implement Prediction Logic Rules

- Detect contradictions (e.g., "Maximum Bullish" vs "Overvalued + High Risk")
- Balance hype against fundamentals
- Weight institutional signals (QIB) heavily
- Generate nuanced thesis (300 words)

### Subtask 4.2.4: Test Synthesis Logic

- Test with balanced scenario (Neutral prediction expected)
- Test with bullish scenario (Successful prediction expected)
- Test with bearish scenario (Unsuccessful prediction expected)
- Verify thesis quality and reasoning

**Checklist:**

- [ ] Synthesis prompt builder implemented
- [ ] LLM call generates structured predictions
- [ ] Heuristic rules applied correctly
- [ ] Test scenarios produce expected predictions

---

## Milestone 4.3: Redis Event Listener

### Subtask 4.3.1: Create `src/orchestrator/event_listener.py`

- Implement Redis pub/sub listener
- Subscribe to `ipo_quant_updates` and `ipo_qual_updates` channels
- Parse incoming messages

### Subtask 4.3.2: Implement Event Handler

- Detect which agent sent update (Quantitative vs Qualitative)
- Load current state from PostgreSQL
- Update state with new report
- Increment state version

### Subtask 4.3.3: Test Event Listener

- Publish test messages to Redis
- Verify orchestrator receives events
- Check state updates correctly
- Validate version increments

**Checklist:**

- [ ] Event listener subscribes to Redis channels
- [ ] Incoming events parsed correctly
- [ ] State updates triggered by events
- [ ] State version tracking works

---

## Milestone 4.4: Re-Synthesis Engine

### Subtask 4.4.1: Implement Re-Synthesis Trigger

- When new report arrives, load current state
- Compare new report with previous report
- Rebuild synthesis prompt with all current reports

### Subtask 4.4.2: Implement State Update Logic

- Call LLM for new prediction
- Update OrchestratorState with new prediction/thesis
- Update `last_updated_by` field
- Save updated state to PostgreSQL

### Subtask 4.4.3: Test Re-Synthesis

- Simulate Quantitative Pulse update
- Verify prediction re-synthesized
- Simulate Qualitative Research update
- Check thesis changes appropriately
- Validate state history in PostgreSQL

**Checklist:**

- [ ] Re-synthesis triggers on new events
- [ ] Prediction updates correctly
- [ ] Thesis regenerated with new context
- [ ] State history preserved in PostgreSQL

---

## Milestone 4.5: Review Agent

### Subtask 4.5.1: Create `src/agents/review.py`

- Implement CrewAI review agent
- Define sanity check criteria
- Check for logical contradictions
- Validate confidence calibration

### Subtask 4.5.2: Implement Review Logic

- Check data completeness (all required fields present)
- Check logical consistency (e.g., "Successful" prediction shouldn't contradict "Overvalued + High Risk")
- Check confidence appropriateness (High confidence needs strong signals)
- Check source quality (minimum citations present)

### Subtask 4.5.3: Test Review Agent

- Test with logically consistent prediction (should approve)
- Test with contradiction (should flag)
- Test with overconfident prediction (should flag)
- Verify review report generated

**Checklist:**

- [ ] Review agent implemented
- [ ] Sanity checks defined
- [ ] Agent flags contradictions correctly
- [ ] Review report validated

---

## Phase 4 Deliverables:

- ✅ Orchestrator with state management
- ✅ Heuristic synthesis prompt and LLM integration
- ✅ Redis event listener for agent updates
- ✅ Re-synthesis engine for dynamic predictions
- ✅ Review agent for quality assurance

---
---

# Phase 5: Dual-Scheduler System

**Duration Estimate:** 3-4 days  
**Goal:** Implement APScheduler-based dual-loop monitoring system.

## Milestone 5.1: Scheduler Core Setup

### Subtask 5.1.1: Create `src/scheduler/scheduler.py`

- Setup APScheduler with BackgroundScheduler
- Configure timezone (Asia/Kolkata)
- Define scheduler initialization

### Subtask 5.1.2: Create `src/scheduler/triggers.py`

- Implement market hours validation logic
- Calculate IPO window dates (open to close)
- Add buffer time (start 2 hours before IPO open)

### Subtask 5.1.3: Test Scheduler Initialization

- Test scheduler starts correctly
- Verify timezone configuration
- Test market hours logic with various times

**Checklist:**

- [ ] APScheduler initialized
- [ ] Timezone set to Asia/Kolkata
- [ ] Market hours validation logic works
- [ ] Scheduler starts without errors

---

## Milestone 5.2: Quantitative Pulse Schedule (3-Hour Loop)

### Subtask 5.2.1: Implement 3-Hour Cron Trigger

- Configure cron trigger for 9:15 AM, 12:15 PM, 3:15 PM
- Restrict to weekdays (Monday-Friday)
- Add IPO window validation (only run during IPO period)

### Subtask 5.2.2: Implement Trigger Function

- When triggered, publish event to Redis `ipo_quant_updates` channel
- Include IPO name and timestamp
- Log trigger event to audit log

### Subtask 5.2.3: Integrate with Quantitative Pulse Crew

- Import QuantitativePulseCrew from `src/crews/quantitative_pulse_crew.py`
- Instantiate crew with current IPO ID
- Execute crew.kickoff() when scheduler triggers
- Crew internally publishes results to Redis `ipo_quant_updates` channel

### Subtask 5.2.4: Test 3-Hour Loop

- Test trigger fires at correct times
- Verify events published to Redis
- Check agent executes in response
- Validate orchestrator receives updates

**Checklist:**

- [ ] 3-hour cron trigger configured
- [ ] Triggers only during market hours and weekdays
- [ ] Events published to Redis correctly
- [ ] Quantitative Pulse agent responds to triggers
- [ ] Orchestrator re-synthesizes on updates

---

## Milestone 5.3: Qualitative Research Schedule (8-Hour Loop)

### Subtask 5.3.1: Implement 8-Hour Cron Trigger

- Configure cron trigger for every 8 hours (24/7)
- No market hours restriction
- Add IPO window validation (only run during IPO period)

### Subtask 5.3.2: Implement Trigger Function

- When triggered, publish event to Redis `ipo_qual_updates` channel
- Include IPO name and timestamp
- Log trigger event to audit log

### Subtask 5.3.3: Integrate with Qualitative Research Crew

- Import QualitativeResearchCrew from `src/crews/qualitative_research_crew.py`
- Instantiate crew with current IPO ID
- Execute crew.kickoff() when scheduler triggers
- Crew internally executes both hype analysis and diligence check tasks
- Crew internally publishes results to Redis `ipo_qual_updates` channel

### Subtask 5.3.4: Test 8-Hour Loop

- Test trigger fires every 8 hours
- Verify 24/7 operation (no time restrictions)
- Check agent executes in response
- Validate orchestrator receives updates

**Checklist:**

- [ ] 8-hour cron trigger configured
- [ ] Triggers continuously 24/7 during IPO window
- [ ] Events published to Redis correctly
- [ ] Qualitative Research agent responds to triggers
- [ ] Orchestrator re-synthesizes on updates

---

## Milestone 5.4: Scheduler Lifecycle Management

### Subtask 5.4.1: Implement Scheduler Start/Stop

- Add start method to begin monitoring
- Add stop method to gracefully shutdown
- Add health check endpoint

### Subtask 5.4.2: Implement IPO Window Auto-Detection

- Read IPO dates from RHP metadata
- Automatically enable/disable scheduler based on dates
- Log scheduler status changes

### Subtask 5.4.3: Test Scheduler Lifecycle

- Test scheduler starts and stops correctly
- Test auto-detection of IPO window
- Verify no jobs run outside IPO period
- Check graceful shutdown (no hanging tasks)

**Checklist:**

- [ ] Scheduler starts/stops cleanly
- [ ] IPO window auto-detection works
- [ ] Jobs only run during valid time windows
- [ ] Health checks functional

---

## Phase 5 Deliverables:

- ✅ APScheduler configured with dual loops
- ✅ 3-hour Quantitative Pulse schedule (market hours)
- ✅ 8-hour Qualitative Research schedule (24/7)
- ✅ Scheduler lifecycle management
- ✅ Event-driven agent triggering via Redis

---
---

# Phase 6: CLI & Reporting

**Duration Estimate:** 4-5 days  
**Goal:** Implement Typer-based CLI and multi-format report generation.

## Milestone 6.1: CLI Foundation

### Subtask 6.1.1: Create `src/cli/main.py`

- Setup Typer app
- Define main CLI entry point
- Add version command
- Add help documentation

### Subtask 6.1.2: Test CLI Entry Point

- Test `ipo-analyst --version`
- Test `ipo-analyst --help`
- Verify Typer colorization works

**Checklist:**
- [ ] Typer CLI application created
- [ ] `--version` and `--help` commands work
- [ ] CLI executable from command line


## Milestone 6.2: Initialization Commands

### Subtask 6.2.1: Create `src/cli/commands_init.py`
  - Implement `init` command to create new IPO analysis
  - Add `--ipo-name` parameter
  - Add `--rhp-path` parameter for RHP PDF
  - Add `--anchor-path` parameter for Anchor List PDF
  - Add validation for file paths

### Subtask 6.2.2: Implement Document Ingestion Flow
  - Trigger PDF parsing
  - Generate embeddings
  - Store in ChromaDB
  - Display progress bar
  - Log completion status

### Subtask 6.2.3: Implement Cold Analysis Trigger
  - Execute Cold Analysis Crew
  - Display agent progress
  - Save results to PostgreSQL
  - Generate initial prediction

### Subtask 6.2.4: Test Init Command
  - Test with valid RHP and Anchor PDFs
  - Verify ingestion completes
  - Check cold analysis executes
  - Validate baseline prediction generated

**Checklist:**
- [ ] `init` command created
- [ ] PDF ingestion works via CLI
- [ ] Cold analysis triggered correctly
- [ ] Progress displayed to user
- [ ] Baseline prediction saved

## Milestone 6.3: Analysis & Monitoring Commands

### Subtask 6.3.1: Create `src/cli/commands_analyze.py`
  - Implement `start-monitoring` command
    - Parameter: `--ipo-id`
    - Starts dual-scheduler for specified IPO
    - Runs in foreground with live updates

### Subtask 6.3.2: Implement Manual Analysis Trigger
  - Implement `run-quantitative` command (manual trigger for Quant Pulse)
  - Implement `run-qualitative` command (manual trigger for Qual Research)
  - Display results immediately

### Subtask 6.3.3: Implement Status Command
  - Implement `status` command
    - Shows current prediction
    - Shows last update time
    - Shows scheduler status (running/stopped)
    - Shows state version

### Subtask 6.3.4: Test Analysis Commands
  - Test `start-monitoring` starts scheduler
  - Test manual triggers execute correctly
  - Test `status` displays current state
  - Verify real-time updates visible

**Checklist:**
- [ ] `start-monitoring` command works
- [ ] Manual trigger commands functional
- [ ] `status` command displays state correctly
- [ ] Real-time updates visible during monitoring

## Milestone 6.4: Report Generation Commands

### Subtask 6.4.1: Create `src/cli/commands_report.py`
  - Implement `report` command with format options
    - `--format json` (default)
    - `--format markdown`
    - `--format html`
    - `--output` path parameter

### Subtask 6.4.2: Create `src/utils/formatting.py`
  - Implement JSON formatter (pretty-printed)
  - Implement Markdown formatter
    - Executive summary section
    - Prediction and confidence
    - Thesis section
    - Key metrics table
    - Sources section with links
  - Implement HTML formatter
    - Styled template with CSS
    - Collapsible sections
    - Clickable source links
    - Charts for metrics (optional)

### Subtask 6.4.3: Implement Report Generation Logic
  - Load latest state from PostgreSQL
  - Load all historical states for timeline
  - Format according to selected format
  - Save to specified output path

### Subtask 6.4.4: Test Report Commands
  - Test JSON report generation
  - Test Markdown report generation
  - Test HTML report generation
  - Verify all formats include complete data
  - Check output files created correctly

**Checklist:**
- [ ] `report` command implemented
- [ ] JSON formatter works
- [ ] Markdown formatter produces readable reports
- [ ] HTML formatter produces styled reports
- [ ] All formats include sources and thesis

## Milestone 6.5: History & Audit Commands

### Subtask 6.5.1: Implement History Command
  - Implement `history` command
    - Parameter: `--ipo-id`
    - Shows timeline of all predictions
    - Shows which agent triggered each update
    - Shows confidence changes over time

### Subtask 6.5.2: Implement Sources Command
  - Implement `sources` command
    - Parameter: `--ipo-id`
    - Lists all cited sources
    - Groups by agent (Hype Report vs Diligence Report)
    - Displays URLs for human review

### Subtask 6.5.3: Test History Commands
  - Test history displays state timeline
  - Test sources displays all citations
  - Verify chronological ordering
  - Check formatting is readable

**Checklist:**
- [ ] `history` command shows state evolution
- [ ] `sources` command lists all citations
- [ ] Output is user-friendly
- [ ] Chronological ordering correct

## Milestone 6.6: CLI Error Handling & UX Polish

### Subtask 6.6.1: Add Input Validation
  - Validate IPO IDs exist before operations
  - Validate file paths before ingestion
  - Check Docker services running
  - Provide helpful error messages

### Subtask 6.6.2: Add Progress Indicators
  - Add spinners for long-running operations
  - Add progress bars for ingestion
  - Add real-time logs during monitoring
  - Use Rich library for better UX

### Subtask 6.6.3: Add Confirmation Prompts
  - Confirm before starting monitoring (long-running)
  - Confirm before deleting data
  - Add `--yes` flag to skip prompts

### Subtask 6.6.4: Test CLI UX
  - Test all error messages display correctly
  - Test progress indicators work
  - Test confirmation prompts
  - Verify overall user experience is smooth

**Checklist:**
- [ ] Input validation implemented
- [ ] Progress indicators added
- [ ] Confirmation prompts working
- [ ] Error messages helpful and clear

## Phase 6 Deliverables:

✅ Typer-based CLI with multiple commands  
✅ Init command for document ingestion and cold analysis  
✅ Monitoring commands for dual-scheduler control  
✅ Report generation in JSON, Markdown, and HTML formats  
✅ History and source audit commands  
✅ Polished UX with validation and progress indicators  

---

# Phase 7: Testing & Integration

**Duration Estimate:** 5-6 days  
**Goal:** Implement comprehensive test suite and validate end-to-end system.

## Milestone 7.1: Unit Tests for Core Modules

### Subtask 7.1.1: Create `tests/test_ingestion/test_pdf_parser.py`
  - Test RHP text extraction
  - Test table parsing
  - Test metadata extraction
  - Test Anchor List parsing
  - Mock PDF files for consistent tests

### Subtask 7.1.2: Create `tests/test_tools/test_rag_query.py`
  - Test RAG tool returns relevant chunks
  - Test metadata filtering
  - Test similarity threshold
  - Mock ChromaDB for fast tests

### Subtask 7.1.3: Create `tests/test_tools/test_gmp_scraper.py`
  - Test GMP scraper with mock HTML responses
  - Test error handling (website down)
  - Test data parsing accuracy
  - Use Playwright mock responses

### Subtask 7.1.4: Create `tests/test_orchestrator/test_state_management.py`
  - Test state initialization
  - Test state loading/saving to PostgreSQL
  - Test state version increments
  - Mock database for fast tests

### Subtask 7.1.5: Run Unit Tests
  - Execute all unit tests with pytest
  - Verify >70% code coverage for core modules
  - Fix any failing tests

**Checklist:**
- [ ] Unit tests created for ingestion layer
- [ ] Unit tests created for tools
- [ ] Unit tests created for orchestrator
- [ ] All unit tests pass
- [ ] Code coverage >70% for tested modules

## Milestone 7.2: Integration Tests for Agent Workflows

### Subtask 7.2.1: Create `tests/integration/test_cold_analysis.py`
  - Test end-to-end cold analysis
  - Use real sample RHP and Anchor PDFs
  - Verify all fact sheets generated
  - Verify valuation and risk reports created
  - Compare against expected outputs

### Subtask 7.2.2: Create `tests/integration/test_quantitative_pulse.py`
  - Test Quantitative Pulse agent execution
  - Mock GMP scraper with test data
  - Verify velocity calculations correct
  - Verify signal generation logic
  - Check PostgreSQL persistence

### Subtask 7.2.3: Create `tests/integration/test_qualitative_research.py`
  - Test Qualitative Research agent execution
  - Mock Perplexity API responses
  - Verify hype and diligence reports generated
  - Check source citations present
  - Validate sentiment classification

### Subtask 7.2.4: Run Integration Tests
  - Execute all integration tests
  - Verify end-to-end workflows complete
  - Check output quality
  - Fix any failing tests

**Checklist:**
- [ ] Integration test for cold analysis passes
- [ ] Integration test for quantitative pulse passes
- [ ] Integration test for qualitative research passes
- [ ] All integration tests use realistic data

## Milestone 7.3: End-to-End System Test

### Subtask 7.3.1: Create `tests/integration/test_full_system.py`
  - Test complete workflow from ingestion to final report
  - Initialize IPO analysis via CLI
  - Trigger cold analysis
  - Simulate 3-hour and 8-hour scheduler triggers
  - Verify orchestrator re-synthesizes correctly
  - Generate final report

### Subtask 7.3.2: Validate System Behavior
  - Check state history in PostgreSQL
  - Verify Redis messages published/received
  - Validate prediction changes over time
  - Ensure audit trail complete

### Subtask 7.3.3: Test Edge Cases
  - Test with 100% OFS IPO (high risk)
  - Test with maximum bullish QIB subscription
  - Test with contradictory signals (overvalued + strong demand)
  - Verify system handles edge cases gracefully

### Subtask 7.3.4: Performance Testing
  - Measure end-to-end execution time
  - Check memory usage during ingestion
  - Monitor database query performance
  - Ensure <5 minute ingestion for 300-page PDF

**Checklist:**
- [ ] End-to-end test covers full workflow
- [ ] State history validated in PostgreSQL
- [ ] Edge cases handled correctly
- [ ] Performance metrics acceptable

## Milestone 7.4: Test Data & Fixtures

### Subtask 7.4.1: Create `tests/conftest.py`
  - Setup pytest fixtures for database connections
  - Create fixtures for mock LLM responses
  - Create fixtures for sample PDFs
  - Create fixtures for mock API responses

### Subtask 7.4.2: Create Test Data Files
  - Add sample RHP PDF to `tests/fixtures/`
  - Add sample Anchor List PDF
  - Add expected fact sheet JSON files
  - Add expected report JSON files

### Subtask 7.4.3: Create Mock Helpers
  - Create helper functions to mock Perplexity API
  - Create helper to mock GMP scraper
  - Create helper to mock Hugging Face models

### Subtask 7.4.4: Document Test Setup
  - Create `tests/README.md` with test instructions
  - Document how to run specific test categories
  - Document how to generate coverage reports

**Checklist:**
- [ ] Pytest fixtures created
- [ ] Test data files added
- [ ] Mock helpers implemented
- [ ] Test documentation complete

## Milestone 7.5: Test Execution & Coverage

### Subtask 7.5.1: Setup Coverage Reporting
  - Configure pytest-cov
  - Generate HTML coverage reports
  - Identify untested code paths

### Subtask 7.5.2: Run Full Test Suite
  - Execute all unit tests
  - Execute all integration tests
  - Execute end-to-end tests
  - Generate coverage report

### Subtask 7.5.3: Fix Coverage Gaps
  - Identify modules with <70% coverage
  - Add missing tests
  - Re-run test suite
  - Validate coverage improved

### Subtask 7.5.4: Create Test Automation Script
  - Create `scripts/run_tests.sh`
  - Run linting (black, ruff)
  - Run all tests
  - Generate coverage report
  - Exit with proper status codes

**Checklist:**
- [ ] Coverage reporting configured
- [ ] Full test suite passes
- [ ] Core modules have >70% coverage
- [ ] Test automation script created

## Phase 7 Deliverables:

✅ Unit tests for core modules (ingestion, tools, orchestrator)  
✅ Integration tests for agent workflows  
✅ End-to-end system test  
✅ Test fixtures and mock helpers  
✅ Coverage reporting >70% for critical paths  

---

# Phase 8: Polish & Documentation

**Duration Estimate:** 3-4 days  
**Goal:** Final code cleanup, error handling, logging enhancements, and documentation.

## Milestone 8.1: Error Handling & Resilience

### Subtask 8.1.1: Implement Retry Logic
  - Create `src/utils/error_handling.py`
  - Add retry decorator with exponential backoff
  - Apply to all external API calls (Perplexity, Screener, GMP scraper)
  - Add max retry limits

### Subtask 8.1.2: Implement Circuit Breaker
  - Add circuit breaker for external services
  - Prevent cascade failures
  - Log circuit breaker state changes

### Subtask 8.1.3: Add Graceful Degradation
  - If GMP scraper fails, log error but don't crash
  - If Perplexity API fails, retry with fallback
  - If database connection fails, queue operations

### Subtask 8.1.4: Test Error Scenarios
  - Test with unreachable external services
  - Test with database connection loss
  - Verify system recovers gracefully
  - Check error logging captures details

**Checklist:**
- [ ] Retry logic implemented for all external calls
- [ ] Circuit breaker prevents cascade failures
- [ ] System degrades gracefully on errors
- [ ] Error scenarios tested and handled

## Milestone 8.2: Logging Enhancements

### Subtask 8.2.1: Add Structured Logging
  - Ensure all log messages include context (ipo_name, agent_name)
  - Use consistent log levels (DEBUG, INFO, WARNING, ERROR)
  - Add correlation IDs for tracing requests

### Subtask 8.2.2: Add Performance Logging
  - Log execution time for each agent
  - Log database query times
  - Log API call latencies
  - Create performance dashboard helper

### Subtask 8.2.3: Add Audit Logging
  - Log all state changes to PostgreSQL audit table
  - Log all agent triggers
  - Log all user commands
  - Include timestamps and metadata

### Subtask 8.2.4: Test Logging
  - Verify logs contain sufficient detail for debugging
  - Check log rotation works
  - Validate no sensitive data logged (API keys)

**Checklist:**
- [ ] Structured logging with context
- [ ] Performance metrics logged
- [ ] Audit trail complete in PostgreSQL
- [ ] No sensitive data in logs

## Milestone 8.3: Code Review & Refactoring

### Subtask 8.3.1: Code Quality Check
  - Run black formatter on all code
  - Run ruff linter and fix issues
  - Check for code duplication
  - Refactor duplicated logic into utilities

### Subtask 8.3.2: Type Hints Validation
  - Ensure all functions have type hints
  - Run mypy for type checking
  - Fix any type errors

### Subtask 8.3.3: Documentation Strings
  - Add docstrings to all public functions
  - Add module-level docstrings
  - Document complex algorithms
  - Use Google-style docstrings

### Subtask 8.3.4: Remove Dead Code
  - Remove commented-out code
  - Remove unused imports
  - Remove debug print statements
  - Clean up test files

**Checklist:**
- [ ] Code formatted with black
- [ ] No linting errors from ruff
- [ ] All functions have docstrings
- [ ] Type hints complete
- [ ] Dead code removed

## Milestone 8.4: User Documentation

### Subtask 8.4.1: Update README.md
  - Add comprehensive setup instructions
  - Document all CLI commands with examples
  - Add troubleshooting section
  - Add architecture diagram
  - Include sample outputs

### Subtask 8.4.2: Create User Guide
  - Create `docs/USER_GUIDE.md`
  - Document typical workflow (init → monitor → report)
  - Add example scenarios
  - Document interpretation of predictions

### Subtask 8.4.3: Create API Reference
  - Create `docs/API_REFERENCE.md`
  - Document all CLI commands
  - Document configuration options
  - Document output formats

### Subtask 8.4.4: Create Developer Guide
  - Create `docs/DEVELOPER_GUIDE.md`
  - Explain architecture and design decisions
  - Document how to add new agents
  - Document testing procedures
  - Include contribution guidelines

**Checklist:**
- [ ] README.md comprehensive and up-to-date
- [ ] User guide created with examples
- [ ] API reference documented
- [ ] Developer guide created

## Milestone 8.5: Final System Validation

### Subtask 8.5.1: Full System Test with Real Data
  - Run complete workflow with real RHP/Anchor PDFs
  - Monitor for 24 hours with scheduler running
  - Verify all updates occur on schedule
  - Generate final reports in all formats
  - Validate accuracy against manual analysis

### Subtask 8.5.2: Performance Benchmarking
  - Measure cold analysis time
  - Measure hot loop execution times
  - Measure re-synthesis latency
  - Document performance metrics

### Subtask 8.5.3: Create Deployment Checklist
  - Document pre-deployment checks
  - Document environment variable setup
  - Document database backup procedures
  - Document monitoring setup

### Subtask 8.5.4: Final Code Commit
  - Ensure all tests pass
  - Generate final coverage report
  - Create release notes
  - Tag final version

**Checklist:**
- [ ] Full system test with real data passes
- [ ] Performance meets requirements (<2 min re-synthesis)
- [ ] Deployment checklist created
- [ ] Final version tagged and documented

## Phase 8 Deliverables:

✅ Robust error handling with retry and circuit breaker  
✅ Enhanced structured logging with audit trail  
✅ Code quality improvements (formatting, type hints, docstrings)  
✅ Comprehensive documentation (User Guide, API Reference, Developer Guide)  
✅ Final system validation with real data  

---

## Code Review Checklists

### After Each Milestone

**Functionality Checklist:**
- [ ] All subtask objectives completed
- [ ] Code runs without errors
- [ ] All tests pass
- [ ] Output matches expected format
- [ ] Error cases handled gracefully

**Code Quality Checklist:**
- [ ] Code follows project structure conventions
- [ ] Functions have type hints
- [ ] Docstrings present for public functions
- [ ] No hardcoded values (use config)
- [ ] No sensitive data logged
- [ ] Proper exception handling

**Testing Checklist:**
- [ ] Unit tests added for new functions
- [ ] Integration tests updated if needed
- [ ] Manual testing completed
- [ ] Edge cases considered
- [ ] Performance acceptable

**Documentation Checklist:**
- [ ] README updated if needed
- [ ] Inline comments for complex logic
- [ ] API changes documented
- [ ] Breaking changes noted

**Git Checklist:**
- [ ] Changes committed with descriptive message
- [ ] Commit follows conventional commits format
- [ ] No unnecessary files committed (.env, data/)
- [ ] Branch merged if applicable

---

## Summary of All Phases

| Phase | Focus Area | Key Deliverables | Estimated Days |
|:------|:-----------|:----------------|:---------------|
| **Phase 0** | Foundation & Setup | Project structure, Docker, database, config, state models | 2-3 days |
| **Phase 1** | Document Ingestion & RAG | PDF parsing, ChromaDB, embeddings, RAG tool | 4-5 days |
| **Phase 2** | Cold Analysis Agents | Data Extractor, Validator, Fundamental Analyst, Risk Auditor | 5-6 days |
| **Phase 3** | Hot Loop Agents | GMP scraper, Quantitative Pulse, Market Research, Qualitative Research | 6-7 days |
| **Phase 4** | Orchestrator & State | Orchestrator, synthesis, Redis events, re-synthesis, Review agent | 5-6 days |
| **Phase 5** | Dual-Scheduler System | APScheduler, 3h/8h loops, event triggers | 3-4 days |
| **Phase 6** | CLI & Reporting | Typer CLI, commands, JSON/MD/HTML reports | 4-5 days |
| **Phase 7** | Testing & Integration | Unit tests, integration tests, E2E tests, coverage | 5-6 days |
| **Phase 8** | Polish & Documentation | Error handling, logging, docs, final validation | 3-4 days |

**Total Estimated Timeline:** 37-46 days (5-7 weeks)