# The Vision: “IPO-Analyst-AGI”

**Goal:**

To build a **Multi-Agent System (MAS)** that mimics a team of elite financial research analysts analyzing IPOs.

The system ingests raw DHRP/RHP PDFs, orchestrates deep analysis, and outputs a clear prediction: **“Successful,” “Unsuccessful,” or “Neutral”** — with a detailed investment thesis.

---

## Phase 1: The Software Engineer (Architecture & Tools)

**Objective**

Design a robust, scalable infrastructure capable of handling long financial documents, ensuring reliable data extraction, efficient communication between agents, and intelligent reuse of context.

### Core Components

**1. Orchestration Framework**

* Use **CrewAI** or **LangChain Graphs** to define and manage agent workflows.
* Each agent operates as a node in a dependency graph, ensuring orderly data flow (e.g., Data Extractor → Validation → Analysts → Orchestrator).

**2. Document Ingestion & RAG Backbone**

* **Ingestion** – Extract and clean text from 300+ page RHP/DHRP PDFs using **PyPDF2**, **unstructured**, or **pdfplumber** (for tables).
* **Chunking** – Segment text semantically (by section, table, or topic).
* **Vectorization** – Convert chunks into embeddings via **text-embedding-3-large**, store in a vector DB (**ChromaDB** or **Pinecone**).
* **Semantic Caching** – Implement Retriever Memory (LangChain/LlamaIndex) so repeated or similar queries return cached answers.
* Extracted tables are converted into structured JSON objects and shared across all agents.

### Essential Tools (Exposed to Agents)

| Tool | Description |
| :--- | :--- |
| `query_rhp_vector_db(query: str)` | RAG query interface to ask structured questions to the document. |
| `get_peer_company_data(company_name: str)` | Fetch peer financials (P/E, P/B, RoE, D/E) using a financial API. |
| `search_gmp_and_subscription(ipo_name: str)` | Scrape GMP and live subscription data from sites like Chittorgarh or IPO Watch. |
| `get_market_sentiment()` | Analyze NIFTY/Sensex trends over the last 30 days (Bullish/Bearish/Sideways). |

---

## Phase 2: The Prompt Engineer (The Agentic Mind)

Design a team of intelligent, specialized agents with complementary reasoning styles, tool access, and built-in reflection logic.

### Core Agents

**1. Data\_Extractor\_Agent (“The Intern”)**
* **Role:** Extract factual financial data from the RHP (no opinions).
* **Tools:** `query_rhp_vector_db`
* **Reasoning:** ReAct (Reason–Act)
* **Self-Reflection:** After extraction, the agent performs a short **“confidence check”** on key values (Revenue, PAT, Debt) using re-queries.
* **Output:** Structured JSON summary.
* **Sample Task:**
    * Extract:
        * Revenue & PAT for the last 3 fiscals
        * Total Debt
        * “Objects of the Issue”
        * OFS vs. Fresh Issue breakdown

**2. Validation\_Agent (“The Verifier”)**
* **Role:** Cross-check numerical accuracy of extracted data (±2% tolerance).
* **Tools:** `pdfplumber` + `tabula` for structured table parsing, `query_rhp_vector_db`.
* **Logic:** Compares numeric fields to re-queried values; flags inconsistencies for correction.
* **Output:** Validated data report.

**3. Fundamental\_Analyst\_Agent (“The Quant”)**
* **Role:** Perform financial health and valuation analysis.
* **Tools:** `get_peer_company_data`
* **Reasoning:** Chain-of-Thought (step-by-step)
* **Self-Reflection:** After initial valuation, re-evaluate assumptions (“Is the peer set appropriate? Are margins consistent?”).
* **Output:** Valuation summary (Overvalued / Fairly Valued / Undervalued) with justifications.

**4. Market\_Pulse\_Agent (“The Trader”)**
* **Role:** Gauge short-term market sentiment and hype.
* **Tools:** `search_gmp_and_subscription`, `get_market_sentiment`
* **Reasoning:** ReAct pattern
* **Self-Reflection:** Cross-validate sentiment—if GMP contradicts market trend, flag uncertainty.
* **Output:** Sentiment report (Bullish / Neutral / Bearish).

**5. Risk\_Auditor\_Agent (“The Skeptic”)**
* **Role:** Identify hidden risks and red flags.
* **Tools:** `query_rhp_vector_db`
* **Reasoning:** Self-Critique pattern
* **Self-Reflection:** After identifying risks, the agent revisits sections marked “boilerplate” to ensure no unique risk is missed.
* **Output:** Ranked risk assessment with commentary.

**6. Review\_Agent (“The Sanity Checker”)**
* **Role:** After Orchestrator’s verdict, review key assumptions, missing data, and inconsistencies for a human analyst to review.
* **Logic:** Reads all agent reports + verdict → outputs a short “confidence and assumptions summary.”
* **Output:** “Assumptions Sheet” listing uncertainty areas.

---

## Phase 3: The Finance Expert (Business Logic & Orchestration)

**The Orchestrator\_Agent (The Fund Manager)**
* **Role:** Master control program managing workflow and making final decisions.
* **Logic Flow:**
    1.  Ingestion + Vectorization
    2.  Delegate to Data\_Extractor → Validation\_Agent
    3.  Parallel execution of Fundamental\_Analyst, Market\_Pulse, Risk\_Auditor
    4.  Reflection Loop — if any agent flags low confidence, re-query or re-run task
    5.  Synthesis into Final Verdict
    6.  Forward result to Review\_Agent for sanity check

### IPO Success Model (Weighting Logic)

| Factor | Weight | Criteria |
| :--- | :--- | :--- |
| **Market Sentiment** | 40% | GMP, subscription data, market trend |
| **Valuation** | 30% | Comparison vs peers (P/E, P/B) |
| **Risk & Offer Structure** | 20% | OFS ratio, litigation, object of issue |
| **Fundamentals** | 10% | Revenue/PAT growth, margins |

### Orchestrator’s Final Prompt

> “You are a Head Fund Manager. You have received four analytical reports: [Data Report], [Fundamental Report], [Market Report], [Risk Report].
>
> Weigh them according to the Indian IPO Success Model and provide:
>
> * **Final Prediction:** Successful (>10% listing gain), Neutral (0–10%), or Unsuccessful (<0%).
> * **Detailed Thesis (≈300 words):** Justify the decision referencing GMP, subscription, valuation, and risks.”

---

## Phase 4: Reflection, Feedback, and Self-Correction Framework

**1. Intra-Agent Reflection**
* Each analytical agent includes a **“Reflection Pass”**:
    * Checks logical consistency of its own conclusions.
    * If confidence < threshold (e.g., 0.8), triggers a self-query to clarify missing data.

**2. Cross-Verification Layer**
* The Validation\_Agent ensures extracted numbers align across multiple methods.
* Detected mismatches trigger an automatic re-extraction cycle before proceeding.

**3. Feedback Loop**
* After the Orchestrator produces the verdict:
    * The Review\_Agent reviews and lists key assumptions or uncertainties.
    * The Orchestrator can selectively re-invoke upstream agents for clarification.
* This loop runs until confidence exceeds a defined threshold or human oversight intervenes.

**4. Semantic Caching & Shared Memory**
* All agents use a shared retriever memory that logs queries and responses.
* Prevents redundant document access.
* Ensures consistent context across analysis cycles.

---

## Outcome

By combining RAG-based factual accuracy, agentic reasoning, reflection and self-correction, and human-auditable feedback, the **IPO-Analyst-AGI** can produce investment-grade IPO predictions that balance quantitative rigor with real-world market sentiment.