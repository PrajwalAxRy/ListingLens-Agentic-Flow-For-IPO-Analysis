# Updated Blueprint: IPO Analyst Multi-Agent System (V1)

**Goal:**

To build a Multi-Agent System (MAS) that mimics a team of elite financial research analysts analyzing IPOs.

The system ingests raw RHP and Anchor List PDFs, orchestrates deep analysis in **real-time**, and outputs a clear prediction: “Successful,” “Unsuccessful,” or “Neutral” — with a detailed investment thesis that is continuously updated during the 3-day subscription window.

---

### **Phase 1: The Software Engineer (Architecture & Tools)**

**Objective:**

Design a robust, **event-driven, and scalable infrastructure** capable of handling long financial documents, monitoring real-time market data, and synthesizing competing factors to produce a reliable, live prediction.

**Core Components:**

1.  **Orchestration Framework:**
    * Use CrewAI or LangChain Graphs to manage agent states and dependencies.
    * The architecture is **event-driven**, not a single linear graph. The `Orchestrator_Agent` will run an initial "Cold Analysis" and then enter a "Listening Mode" to react to new market data.

2.  **Document Ingestion & RAG Backbone:**
    * **Ingestion:** Extract and clean text from **both the RHP/DHRP PDF and the Anchor Investor List Document** using PyPDF2 or pdfplumber.
    * **Chunking & Vectorization:** Store in a vector DB (ChromaDB or Pinecone).
    * **Tools:** This RAG backbone is exposed to agents via `query_rhp_vector_db(query: str)`.

3.  **Real-Time Monitoring (New Component):**
    * A simple, standalone **`Data_Watcher`** script (not an agent) will run on a fixed schedule (e.g., every 30 minutes) during the 3-day IPO window.
    * **Job:** It scrapes GMP and subscription data using the `search_gmp_and_subscription` tool.
    * **Event Trigger:** If it detects a *change* in these values, it "publishes" an event (e.g., calls a webhook or updates a central "state" file) that triggers the `Quantitative_Pulse_Agent`.

**Essential Tools (Exposed to Agents):**

| Tool | Agent(s) | Description |
| :--- | :--- | :--- |
| `query_rhp_vector_db(query: str)` | `Data_Extractor`, `Risk_Auditor` | RAG interface for factual data from RHP & Anchor docs. |
| `search_gmp_and_subscription(ipo_name: str)` | `Data_Watcher`, `Quantitative_Pulse` | Scrapes live GMP & subscription data. |
| `run_market_research(query: str)` | `Qualitative_Research` | **V1 Shortcut:** A "deep search" tool (using an API like Tavily or Perplexity) to get a quick summary of news, hype, and reputation. |
| `get_peer_company_data(company_name: str)` | `Fundamental_Analyst` | Fetch peer financials (P/E, P/B, RoE). |

---

### **Phase 2: The Prompt Engineer (The Agentic Mind)**

**Core Agents:**

1.  **Data_Extractor_Agent (“The Intern”):**
    * **Role:** Extract *all* factual data from the provided documents. No opinions.
    * **Tools:** `query_rhp_vector_db`
    * **Output:** Multiple structured JSON "Fact Sheets"
    * **Sample Tasks:**
        * Extract Revenue & PAT for 3 fiscals.
        * Extract "Objects of the Issue" & OFS vs. Fresh Issue breakdown.
        * **New Task:** Extract **"Promoter Pledged Share Percentage."** -> `[Promoter_Fact_Sheet]`
        * **New Task:** Extract the **list of names from the Anchor Document.** -> `[Anchor_Fact_Sheet]`

2.  **Validation_Agent (“The Verifier”):**
    * **Role:** Cross-check numerical accuracy of extracted financial data.

3.  **Fundamental_Analyst_Agent (“The Quant”):**
    * **Role:** Perform financial health and valuation analysis vs. peers.
    * **Output:** `[Valuation Report]` (e.g., "Overvalued: P/E is 2.5x peer average").

4.  **Risk_Auditor_Agent (“The Skeptic”):**
    * **Role:** Identify non-financial risks from the RHP.
    * **Tools:** `query_rhp_vector_db`
    * **Logic:** It does **not** have veto power. It identifies risks and scores them.
    * **Output:** `[Risk Report]` (e.g., "High Risk: 100% Offer for Sale. No other major litigation found.").

5.  **Quantitative_Pulse_Agent (“The Ticker”) (New Agent):**
    * **Role:** Gauge short-term *quantitative* market hype.
    * **Trigger:** Activated by the `Data_Watcher`'s event.
    * **Tools:** `search_gmp_and_subscription`
    * **Reasoning:** Its key job is **velocity analysis**. It compares the *new* data to the *previous* data.
    * **Output:** `[Quantitative Report]` (e.g., "MAXIMUM BULLISH SIGNAL. QIB subscription jumped from 0.06x to 117x on Day 3, confirming institutional demand.").

6.  **Qualitative_Research_Agent (“The Analyst”) (New Agent):**
    * **Role:** Gauge *qualitative* market hype and perform due diligence.
    * **Tools:** `run_market_research(query: str)`
    * **Workflow:** This agent is called **twice** by the Orchestrator with two focused prompts:
        * **Prompt 1 (Hype):** `"Analyze the news, analyst, and social media sentiment for [IPO Name]."` -> **Output:** `[Hype Report]`
        * **Prompt 2 (Diligence):** `"Analyze these facts: [Promoter_Fact_Sheet] and [Anchor_Fact_Sheet]. Use web research to determine the reputation of these promoters and the quality/reputation of this anchor list."` -> **Output:** `[Diligence Report]`

7.  **Review_Agent (“The Sanity Checker”):**
    * **Role:** Reviews the *Orchestrator's final thesis* for logical consistency.

---

### **Phase 3: The Finance Expert (Business Logic & Orchestration)**

**The Orchestrator_Agent (The Fund Manager):**

* **Role:** Master control program that manages the "Cold" and "Hot" workflows and makes the final, nuanced decision.
* **NOTE:** The original **IPO Success Model (Weighting Logic) is DELETED.** It is too simple and failed our post-mortem analysis. It is replaced by a more robust, heuristic-based synthesis prompt.

**New Logic Flow:**

1.  **"Cold" Analysis (Run Once at Start):**
    * `Orchestrator` triggers the `Data_Extractor`, `Fundamental_Analyst`, and `Risk_Auditor`.
    * `Orchestrator` receives all the static reports: `[Financial_Report]`, `[Valuation Report]`, `[Risk Report]`, `[Promoter_Fact_Sheet]`, `[Anchor_Fact_Sheet]`.
    * `Orchestrator` then runs the 2-prompt workflow on the `Qualitative_Research_Agent` to get the `[Hype Report]` and `[Diligence Report]`.
    * `Orchestrator` generates its **first prediction**.

2.  **"Hot" Analysis (Event Loop for 3 Days):**
    * The `Data_Watcher` script runs, checking for new GMP/Subscription data.
    * **Event:** A change is detected. The `Data_Watcher` triggers the `Quantitative_Pulse_Agent`.
    * The `Quantitative_Pulse_Agent` analyzes the velocity and sends a *new* `[Quantitative Report]` to the `Orchestrator`.
    * **Re-Synthesis:** The `Orchestrator` wakes up, takes this *one new piece of data*, and re-evaluates it against *all the "Cold" reports* to generate a **new, updated prediction and thesis.** This loop repeats until the IPO closes.

**Orchestrator’s Final Prompt (V1 Heuristic Model):**

> "You are a Head Fund Manager. Your goal is to predict an IPO's listing performance. You have received 6 analytical reports: [Valuation Report], [Risk Report], [Hype Report], [Diligence Report], [Financial_Report], and the latest [Quantitative Report].
>
> Your task is to weigh these competing factors. Be highly skeptical of 'Maximum Bullish' hype in the [Quantitative Report] if it is strongly contradicted by major red flags in the [Risk Report] (e.g., >75% OFS) OR an 'Overvalued' [Valuation Report].
>
> Conversely, a 'High Risk' OFS is not a deal-breaker *if* the [Valuation Report] is 'Undervalued' and the [Diligence Report] shows a high-quality anchor list.
>
> Analyze the complete picture to avoid 'hype traps' and identify genuine, institutionally-backed opportunities. Provide:
>
> 1.  **Final Prediction:** Successful (>10% listing gain), Neutral (0–10%), or Unsuccessful (<0%). [Confidence: Low/Medium/High]
> 2.  **Detailed Thesis (≈300 words):** Justify your decision by explaining *how* you weighed the quantitative hype against the fundamental risks and qualitative due diligence."

---

### **Phase 4: Reflection & Feedback**

* This framework remains essential. Our post-mortem of the failed IPO is a perfect example of this loop in action, which led to the creation of the V1 Heuristic Model.
* The `Review_Agent` checks the `Orchestrator's` thesis for logical consistency and flags any assumptions made.

---

### **V2 Upgrade Path (Future Enhancements)**

This is the plan for evolving the system after V1 is stable and running.

**1. V2 Upgrade: Custom Scraping**

* **Action:** Replace the V1 `run_market_research` tool in the `Qualitative_Research_Agent`.
* **New Tools:** Implement a two-tool chain:
    1.  `Google Search(query: str)`: To find relevant URLs for news and analysis.
    2.  `scrape_web_content(url: str)`: A robust scraper to extract text from the specific URLs.
* **Benefit:** This is cheaper, more reliable, and gives you precise control over your news and analysis sources, avoiding low-quality search results.

**2. V2 Upgrade: The ML Prediction Agent**

* **Action:** This is the ultimate upgrade. The entire heuristic logic in the V1 `Orchestrator_Agent` will be replaced by a trained ML model.
* **New Agent:** `Prediction_Agent`
* **Model:** A regression model (e.g., XGBoost, Random Forest) trained on a dataset of all past IPOs.
* **Target (y):** `Listing_Gain_Percent`
* **Features (X):** The features will be the *exact outputs* from all the other agents, converted to numerical values:
    * **Static Features:** `P/E_vs_Peer_Avg`, `OFS_Percentage`, `Pledged_Percentage`, `Issue_Size`.
    * **Qualitative (Scored) Features:** `Anchor_List_Quality` (1-10), `Analyst_Consensus_Score` (0-1).
    * **Time-Series Features:** `GMP_Day1`, `GMP_Day2`, `GMP_Day3`, `QIB_Day1`, `QIB_Day2`, `QIB_Day3`.
    * **Velocity Features:** `QIB_Velocity_D3_D2`, `GMP_Momentum_D3_D1`, etc.
* **New V2 Workflow:** The MAS (Agents 1-7) simply becomes a data-gathering pipeline. They collect all the features. The `Orchestrator` feeds this feature set to the `Prediction_Agent`, which runs `model.predict()` and outputs a single, precise number (e.g., `+14.5%` or `-3.5%`). This is the final, data-driven prediction.