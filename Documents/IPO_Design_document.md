# IPO_Analyst_AGI V2: Technical Design Specification (Real-Time Event-Driven Pipeline)

> **Version:** 2.0  
> **Author:** AXRY  
> **Implementation Language:** Python  
> **Architecture Style:** Event-Driven, Modular, Real-Time Monitoring  
> **Core Methodology:** Hybrid Hierarchical RAG + Dual-Loop Scheduler + Redis Messaging  
> **Execution Context:** Scalable Production-Ready Architecture

---

## Table of Contents

1. Overview and V2 Changes
2. System Goals and Scope
3. High-Level Architecture
4. Core Components
5. Event-Driven Dual-Scheduler System
6. Data Flow and Processing Steps
7. Data Models and Schemas
8. Agentic Layer (Specialized Agents)
9. Orchestrator Configuration and State Management
10. Error Handling and Retry Logic
11. Deployment Architecture
12. Monitoring, Logging, and Reflection Loop
13. Full System Diagram

---

## 1. Overview and V2 Changes

### 1.1 What's New in V2

The **IPO_Analyst_AGI V2** introduces a paradigm shift from static batch analysis to **real-time, event-driven monitoring** during the 3-day IPO subscription window. The system now operates on two independent monitoring loops that continuously update predictions based on live market data and breaking news.

### 1.2 Major Architectural Changes

| Component | V1 Approach | V2 Approach |
|:----------|:------------|:------------|
| **Analysis Model** | Single-pass batch processing | Continuous re-synthesis with dual monitoring loops |
| **Agent Communication** | Direct function calls | Redis pub/sub message queue |
| **Market Data** | Static snapshot | Real-time tracking with velocity analysis |
| **Qualitative Research** | Not implemented | Deep research with auditable sources |
| **Document Scope** | RHP only | RHP + Anchor Investor List |
| **Prediction Logic** | Fixed weighting model | Heuristic-based synthesis considering contradictions |
| **State Management** | Stateless | PostgreSQL + Redis for persistent state tracking |

### 1.3 V2 System Philosophy

The system now functions as a **living analytical organism** that:
- Monitors quantitative metrics (GMP, subscription data) every 3 hours during market hours
- Performs qualitative due diligence (news, reputation checks) every 8 hours around the clock
- Re-synthesizes predictions whenever new information arrives
- Maintains complete audit trails with source attribution
- Balances hype signals against fundamental risks to avoid "hype traps"

---

## 2. System Goals and Scope

### 2.1 Goals

* Build a real-time, event-driven IPO evaluation system with continuous monitoring capabilities
* Implement dual-schedule monitoring loops for quantitative and qualitative analysis
* Enable intelligent re-synthesis of predictions based on velocity analysis and breaking news
* Maintain complete auditability with source attribution for all qualitative claims
* Balance institutional demand signals against fundamental red flags
* Prepare architecture for ML-powered prediction (V3 upgrade path)

### 2.2 Scope

* Production-grade Python architecture with Redis messaging and PostgreSQL storage
* Real-time monitoring during 3-day IPO subscription windows
* Support for both RHP/DRHP and Anchor Investor List documents
* Scalable microservices-ready design with containerization support
* Comprehensive state management and audit trail persistence
* Human-reviewable output with source citations

---

## 3. High-Level Architecture

### 3.1 V2 Architecture Overview

The V2 system introduces a **hub-and-spoke** architecture where the Orchestrator acts as the central hub, coordinating between:
- **Cold Analysis Agents** (run once at initialization)
- **Hot Loop Agents** (triggered by schedulers)
- **Redis Message Bus** (event-driven communication)
- **State Storage** (PostgreSQL for time-series, Redis for current state)

### 3.2 Layer Overview

| Layer | Description | Technology Stack |
|:------|:------------|:-----------------|
| **1. Ingestion Layer** | Multi-document parsing (RHP + Anchor List) | pdfplumber, tabula, PyPDF2 |
| **2. Embedding & Storage Layer** | Vector embeddings with metadata | ChromaDB, text-embedding-3-large |
| **3. Hybrid Hierarchical RAG Layer** | Semantic + structural retrieval | ChromaDB + custom retriever |
| **4. Agentic Reasoning Layer** | 7 specialized agents with tool access | LangChain/CrewAI + custom logic |
| **5. Orchestrator Layer** | State management + re-synthesis engine | Python + PostgreSQL + Redis |
| **6. Scheduler Layer** | Dual-loop event triggering | APScheduler + cron |
| **7. Output & Reflection Layer** | Audit-ready predictions with sources | JSON + markdown reports |

### 3.3 Event-Driven Data Flow

```mermaid
flowchart TD
    subgraph INITIALIZATION
        A["RHP + Anchor PDFs"] --> B["Document Ingestion"]
        B --> C["Vector DB Population"]
        C --> D["Cold Analysis (Run Once)"]
        D --> E["Data Extractor + Validator"]
        E --> F["Fundamental Analyst"]
        E --> G["Risk Auditor"]
        F --> H["Orchestrator: Baseline State"]
        G --> H
    end

    subgraph HOT_LOOPS
        I["3-Hour Scheduler\n(Market Hours)"] --> J["Quantitative Pulse Agent"]
        K["8-Hour Scheduler\n(24/7)"] --> L["Qualitative Research Agent"]
    end

    subgraph EVENT_BUS
        J --> M["Redis: New Quant Report"]
        L --> N["Redis: New Qual Reports"]
        M --> O["Orchestrator: Re-Synthesis Trigger"]
        N --> O
    end

    subgraph RE_SYNTHESIS
        O --> P["Load Current State (PostgreSQL)"]
        P --> Q["Compare New vs Previous Data"]
        Q --> R["Generate Updated Thesis"]
        R --> S["Persist New State + Prediction"]
    end

    subgraph OUTPUT
        S --> T["Review Agent: Sanity Check"]
        T --> U["Final Report with Sources"]
    end
```

---

## 4. Core Components

### 4.1 Enhanced Document Ingestion Layer

**Purpose:**  
Extract structured data from **both RHP/DRHP and Anchor Investor List** documents.

#### 4.1.1 Multi-Document Processing Pipeline

```python
from typing import Dict, List
import pdfplumber
import tabula

class MultiDocumentIngestor:
    """Handles ingestion of RHP and Anchor List PDFs"""
    
    def __init__(self):
        self.supported_docs = ["rhp", "anchor_list"]
    
    def parse_documents(self, file_paths: Dict[str, str]) -> Dict[str, any]:
        """
        Args:
            file_paths: {"rhp": "path/to/rhp.pdf", "anchor_list": "path/to/anchors.pdf"}
        
        Returns:
            Unified document structure with tagged sources
        """
        results = {}
        
        # Parse RHP
        if "rhp" in file_paths:
            results["rhp"] = self._parse_rhp(file_paths["rhp"])
        
        # Parse Anchor List
        if "anchor_list" in file_paths:
            results["anchor_list"] = self._parse_anchor_list(file_paths["anchor_list"])
        
        return results
    
    def _parse_rhp(self, file_path: str) -> Dict:
        """Extract text, tables, and key sections from RHP"""
        text_content = ""
        tables = []
        
        with pdfplumber.open(file_path) as pdf:
            for page in pdf.pages:
                text_content += page.extract_text() + "\n"
        
        # Extract structured tables
        tables = tabula.read_pdf(file_path, pages='all', multiple_tables=True)
        
        return {
            "document_type": "rhp",
            "text": text_content,
            "tables": [t.to_dict() for t in tables],
            "metadata": self._extract_metadata(text_content)
        }
    
    def _parse_anchor_list(self, file_path: str) -> Dict:
        """Extract anchor investor names and allocation details"""
        with pdfplumber.open(file_path) as pdf:
            text = "".join([page.extract_text() for page in pdf.pages])
        
        # Extract anchor-specific tables
        anchor_tables = tabula.read_pdf(
            file_path, 
            pages='all',
            multiple_tables=True
        )
        
        return {
            "document_type": "anchor_list",
            "text": text,
            "anchor_tables": [t.to_dict() for t in anchor_tables]
        }
    
    def _extract_metadata(self, text: str) -> Dict:
        """Extract IPO dates, company name, issue size"""
        # Implementation: regex extraction or LLM-based parsing
        return {
            "ipo_open_date": "2025-01-15",
            "ipo_close_date": "2025-01-17",
            "company_name": "ABC Infra Ltd",
            "issue_size_cr": 1250
        }
```

#### 4.1.2 Output Schema

```json
{
  "rhp": {
    "document_type": "rhp",
    "text": "Full RHP text content...",
    "tables": [...],
    "metadata": {
      "ipo_open_date": "2025-01-15",
      "ipo_close_date": "2025-01-17",
      "company_name": "ABC Infra Ltd"
    }
  },
  "anchor_list": {
    "document_type": "anchor_list",
    "text": "Anchor investor allocation details...",
    "anchor_tables": [...]
  }
}
```

### 4.2 Vector Database with Multi-Document Support

**Enhanced Schema:**

```python
# ChromaDB Collection Schema
{
  "id": "chunk_rhp_financials_001",
  "embedding": [...],
  "document": "Company revenue grew by 25% YoY...",
  "metadata": {
    "source": "rhp",  # or "anchor_list"
    "section": "Financials",
    "page_range": [45, 50],
    "company": "ABC Infra Ltd",
    "timestamp": "2025-01-15T10:00:00Z"
  }
}
```

**YAML Configuration:**

```yaml
vector_db:
  provider: chromadb
  persist_directory: "./vector_store"
  collections:
    - name: "ipo_rhp_docs"
      metadata_filters: ["source", "section", "company"]
    - name: "ipo_anchor_docs"
      metadata_filters: ["source", "investor_type"]
  similarity_metric: cosine
  top_k: 10
```

---

## 5. Event-Driven Dual-Scheduler System

### 5.1 Master Scheduler Architecture

The scheduler is the **heartbeat** of the V2 system, managing two independent monitoring loops.

#### 5.1.1 Scheduler Configuration

```yaml
scheduler:
  type: apscheduler
  timezone: "Asia/Kolkata"
  
  loops:
    quantitative_pulse:
      schedule: "every 3 hours during market hours"
      start_time: "09:15"
      end_time: "15:30"
      days: ["monday", "tuesday", "wednesday", "thursday", "friday"]
      agent: "Quantitative_Pulse_Agent"
      redis_channel: "ipo_quant_updates"
    
    qualitative_research:
      schedule: "every 8 hours"
      continuous: true  # 24/7 operation
      agent: "Qualitative_Research_Agent"
      redis_channel: "ipo_qual_updates"
  
  ipo_window:
    source: "rhp_metadata"  # Read dates from RHP
    buffer_hours: 2  # Start monitoring 2 hours before IPO open
```

#### 5.1.2 Implementation

```python
from apscheduler.schedulers.background import BackgroundScheduler
from apscheduler.triggers.cron import CronTrigger
from datetime import datetime, time
import redis
import json

class DualLoopScheduler:
    """Manages two independent agent triggering loops"""
    
    def __init__(self, config: dict, redis_client: redis.Redis):
        self.scheduler = BackgroundScheduler(timezone=config['timezone'])
        self.redis = redis_client
        self.config = config
        self.ipo_dates = None
    
    def initialize(self, ipo_open_date: str, ipo_close_date: str):
        """Set up schedulers based on IPO window"""
        self.ipo_dates = {
            "open": datetime.fromisoformat(ipo_open_date),
            "close": datetime.fromisoformat(ipo_close_date)
        }
        
        # Schedule quantitative pulse (3-hour, market hours only)
        self._schedule_quantitative_pulse()
        
        # Schedule qualitative research (8-hour, 24/7)
        self._schedule_qualitative_research()
        
        self.scheduler.start()
    
    def _schedule_quantitative_pulse(self):
        """3-hour loop during market hours"""
        trigger = CronTrigger(
            hour='9,12,15',  # 9am, 12pm, 3pm
            minute='15',
            day_of_week='mon-fri',
            timezone=self.config['timezone']
        )
        
        self.scheduler.add_job(
            func=self._trigger_quantitative_agent,
            trigger=trigger,
            id='quant_pulse_loop'
        )
    
    def _schedule_qualitative_research(self):
        """8-hour loop, continuous"""
        trigger = CronTrigger(
            hour='*/8',  # Every 8 hours
            timezone=self.config['timezone']
        )
        
        self.scheduler.add_job(
            func=self._trigger_qualitative_agent,
            trigger=trigger,
            id='qual_research_loop'
        )
    
    def _trigger_quantitative_agent(self):
        """Publish event to Redis for Quantitative Pulse Agent"""
        if not self._is_within_ipo_window():
            return
        
        event = {
            "agent": "Quantitative_Pulse_Agent",
            "timestamp": datetime.now().isoformat(),
            "trigger_type": "scheduled_3h"
        }
        
        self.redis.publish('ipo_quant_updates', json.dumps(event))
    
    def _trigger_qualitative_agent(self):
        """Publish event to Redis for Qualitative Research Agent"""
        if not self._is_within_ipo_window():
            return
        
        event = {
            "agent": "Qualitative_Research_Agent",
            "timestamp": datetime.now().isoformat(),
            "trigger_type": "scheduled_8h"
        }
        
        self.redis.publish('ipo_qual_updates', json.dumps(event))
    
    def _is_within_ipo_window(self) -> bool:
        """Check if current time is within IPO subscription window"""
        now = datetime.now()
        return self.ipo_dates['open'] <= now <= self.ipo_dates['close']
```

### 5.2 Redis Message Bus

#### 5.2.1 Channel Architecture

```yaml
redis:
  host: localhost
  port: 6379
  db: 0
  
  channels:
    ipo_quant_updates:
      description: "Quantitative pulse agent reports"
      subscribers: ["Orchestrator"]
    
    ipo_qual_updates:
      description: "Qualitative research agent reports"
      subscribers: ["Orchestrator"]
    
    orchestrator_commands:
      description: "Manual trigger commands"
      subscribers: ["Scheduler", "Agents"]
```

#### 5.2.2 Message Schema

```python
# Quantitative Report Message
{
  "message_type": "quantitative_report",
  "agent": "Quantitative_Pulse_Agent",
  "timestamp": "2025-01-16T12:15:00Z",
  "report": {
    "gmp": {"current": 85, "previous": 45, "change_pct": 88.9},
    "subscription": {
      "retail": {"current": 2.5, "previous": 1.2},
      "qib": {"current": 117.0, "previous": 0.06},
      "nii": {"current": 8.3, "previous": 3.1}
    },
    "velocity_analysis": {
      "qib_velocity": "EXPLOSIVE",
      "signal": "MAXIMUM BULLISH"
    }
  }
}

# Qualitative Report Message
{
  "message_type": "qualitative_report",
  "agent": "Qualitative_Research_Agent",
  "timestamp": "2025-01-16T08:00:00Z",
  "hype_report": {
    "summary": "Strong positive sentiment across analysts...",
    "sentiment": "Bullish",
    "sources": [
      {"url": "https://livemint.com/...", "title": "..."},
      {"url": "https://moneycontrol.com/...", "title": "..."}
    ]
  },
  "diligence_report": {
    "summary": "Anchor list includes blue-chip institutions...",
    "quality_score": "Excellent",
    "sources": [...]
  }
}
```

### 5.3 PostgreSQL Time-Series Storage

#### 5.3.1 Schema Design

```sql
-- Table: ipo_subscription_metrics
CREATE TABLE ipo_subscription_metrics (
    id SERIAL PRIMARY KEY,
    ipo_name VARCHAR(255) NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL,
    metric_type VARCHAR(50) NOT NULL,  -- 'gmp', 'retail', 'qib', 'nii'
    value DECIMAL(10, 2) NOT NULL,
    source VARCHAR(100),
    INDEX idx_ipo_timestamp (ipo_name, timestamp),
    INDEX idx_metric_type (metric_type)
);

-- Table: orchestrator_state
CREATE TABLE orchestrator_state (
    id SERIAL PRIMARY KEY,
    ipo_name VARCHAR(255) NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL,
    state_snapshot JSONB NOT NULL,  -- Full state including all reports
    prediction VARCHAR(50),  -- 'Successful', 'Neutral', 'Unsuccessful'
    confidence VARCHAR(20),  -- 'Low', 'Medium', 'High'
    thesis TEXT,
    INDEX idx_ipo_latest (ipo_name, timestamp DESC)
);

-- Table: agent_reports
CREATE TABLE agent_reports (
    id SERIAL PRIMARY KEY,
    ipo_name VARCHAR(255) NOT NULL,
    agent_name VARCHAR(100) NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL,
    report_data JSONB NOT NULL,
    report_version INT DEFAULT 1,
    INDEX idx_agent_timestamp (agent_name, timestamp)
);
```

#### 5.3.2 Velocity Calculation Query

```sql
-- Calculate QIB subscription velocity
WITH current_data AS (
    SELECT value, timestamp
    FROM ipo_subscription_metrics
    WHERE ipo_name = 'ABC Infra Ltd'
      AND metric_type = 'qib'
    ORDER BY timestamp DESC
    LIMIT 1
),
previous_data AS (
    SELECT value, timestamp
    FROM ipo_subscription_metrics
    WHERE ipo_name = 'ABC Infra Ltd'
      AND metric_type = 'qib'
    ORDER BY timestamp DESC
    LIMIT 1 OFFSET 1
)
SELECT 
    c.value AS current_value,
    p.value AS previous_value,
    ROUND(((c.value - p.value) / NULLIF(p.value, 0)) * 100, 2) AS change_pct,
    EXTRACT(EPOCH FROM (c.timestamp - p.timestamp)) / 3600 AS hours_elapsed
FROM current_data c, previous_data p;
```

---

## 6. Data Models and Schemas

### 6.1 Enhanced Fact Sheets

#### 6.1.1 Promoter Fact Sheet (New)

```json
{
  "fact_sheet_type": "promoter",
  "ipo_name": "ABC Infra Ltd",
  "promoters": [
    {
      "name": "Rajesh Gupta",
      "stake_pct": 42.5,
      "pledged_shares_pct": 0.0,
      "background": "Civil Engineer, 25 years experience"
    },
    {
      "name": "Neha Mehta",
      "stake_pct": 18.0,
      "pledged_shares_pct": 5.2,
      "background": "CA, former CFO at XYZ Corp"
    }
  ],
  "total_promoter_holding_pct": 60.5,
  "total_pledged_pct": 5.2,
  "source": "rhp_page_12_15"
}
```

#### 6.1.2 Anchor Fact Sheet (New)

```json
{
  "fact_sheet_type": "anchor_investors",
  "ipo_name": "ABC Infra Ltd",
  "total_anchor_allocation_cr": 375,
  "anchor_investors": [
    {
      "name": "HDFC Mutual Fund",
      "type": "Domestic Institutional",
      "allocation_cr": 50,
      "shares_allotted": 250000
    },
    {
      "name": "Goldman Sachs India",
      "type": "Foreign Institutional",
      "allocation_cr": 80,
      "shares_allotted": 400000
    },
    {
      "name": "ICICI Prudential Life Insurance",
      "type": "Insurance Company",
      "allocation_cr": 45,
      "shares_allotted": 225000
    }
  ],
  "anchor_quality_indicators": {
    "has_marquee_names": true,
    "avg_allocation_size_cr": 37.5,
    "institutional_diversity": "High"
  },
  "source": "anchor_list_document"
}
```

---

## 7. Agentic Layer (V2 Agents)

### 7.1 Data_Extractor_Agent (Enhanced)

**New Responsibilities:**
- Extract promoter pledged share percentage
- Extract and parse anchor investor list

**Enhanced Output:**

```python
class DataExtractorAgent:
    """Extract factual data from RHP and Anchor documents"""
    
    def __init__(self, rag_tool, llm):
        self.rag = rag_tool
        self.llm = llm
    
    def extract_all_facts(self) -> Dict[str, any]:
        """Run all extraction tasks"""
        return {
            "financial_facts": self._extract_financials(),
            "promoter_facts": self._extract_promoter_info(),
            "anchor_facts": self._extract_anchor_investors(),
            "offer_structure": self._extract_offer_structure()
        }
    
    def _extract_promoter_info(self) -> Dict:
        """NEW: Extract promoter details including pledged shares"""
        query = """
        Extract:
        1. All promoter names and their shareholding percentages
        2. Pledged share percentage for each promoter
        3. Total promoter holding percentage
        """
        
        context = self.rag.query(query, section_filter="Promoters")
        
        prompt = f"""
        From this context: {context}
        
        Extract promoter information in this JSON format:
        {{
          "promoters": [
            {{"name": "...", "stake_pct": X.X, "pledged_shares_pct": Y.Y}}
          ],
          "total_promoter_holding_pct": Z.Z,
          "total_pledged_pct": A.A
        }}
        """
        
        response = self.llm.invoke(prompt)
        return json.loads(response)
    
    def _extract_anchor_investors(self) -> Dict:
        """NEW: Parse anchor investor list document"""
        query = "Extract all anchor investor names, types, and allocation amounts"
        
        context = self.rag.query(query, source_filter="anchor_list")
        
        prompt = f"""
        From this anchor list context: {context}
        
        Extract anchor investor data in this format:
        {{
          "total_anchor_allocation_cr": X,
          "anchor_investors": [
            {{"name": "...", "type": "...", "allocation_cr": Y}}
          ]
        }}
        """
        
        response = self.llm.invoke(prompt)
        return json.loads(response)
```

### 7.2 Quantitative_Pulse_Agent (NEW)

**Purpose:**  
Monitor quantitative market hype signals and perform velocity analysis.

**Key Capabilities:**
- Scrape live GMP and subscription data
- Compare current vs previous data
- Calculate velocity metrics (QIB momentum, retail acceleration)
- Generate bullish/bearish signals based on institutional demand trends

**Implementation:**

```python
import requests
from datetime import datetime
import psycopg2

class QuantitativePulseAgent:
    """Monitor quantitative market metrics every 3 hours"""
    
    def __init__(self, db_conn, gmp_scraper_tool):
        self.db = db_conn
        self.gmp_tool = gmp_scraper_tool
    
    def run_analysis(self, ipo_name: str) -> Dict:
        """Execute velocity analysis on latest market data"""
        
        # Step 1: Fetch current data
        current_data = self.gmp_tool.search(ipo_name)
        
        # Step 2: Retrieve previous data from PostgreSQL
        previous_data = self._get_previous_metrics(ipo_name)
        
        # Step 3: Calculate velocity
        velocity = self._calculate_velocity(current_data, previous_data)
        
        # Step 4: Generate signal
        signal = self._generate_signal(velocity)
        
        # Step 5: Persist current data
        self._persist_metrics(ipo_name, current_data)
        
        return {
            "current_data": current_data,
            "previous_data": previous_data,
            "velocity_analysis": velocity,
            "signal": signal
        }
    
    def _get_previous_metrics(self, ipo_name: str) -> Dict:
        """Retrieve previous metrics from PostgreSQL"""
        query = """
        SELECT metric_type, value, timestamp
        FROM ipo_subscription_metrics
        WHERE ipo_name = %s
          AND timestamp = (
              SELECT MAX(timestamp) 
              FROM ipo_subscription_metrics 
              WHERE ipo_name = %s
          )
        """
        
        cursor = self.db.cursor()
        cursor.execute(query, (ipo_name, ipo_name))
        rows = cursor.fetchall()
        
        return {row[0]: {"value": row[1], "timestamp": row[2]} for row in rows}
    
    def _calculate_velocity(self, current: Dict, previous: Dict) -> Dict:
        """Calculate subscription velocity metrics"""
        velocity = {}
        
        for metric in ['gmp', 'qib', 'retail', 'nii']:
            curr_val = current.get(metric, 0)
            prev_val = previous.get(metric, {}).get('value', 0)
            
            if prev_val > 0:
                change_pct = ((curr_val - prev_val) / prev_val) * 100
            else:
                change_pct = float('inf') if curr_val > 0 else 0
            
            velocity[metric] = {
                "current": curr_val,
                "previous": prev_val,
                "change_pct": round(change_pct, 2),
                "trend": "up" if change_pct > 0 else "down"
            }
        
        return velocity
    
    def _generate_signal(self, velocity: Dict) -> Dict:
        """Generate bullish/bearish signal based on velocity"""
        
        qib_velocity = velocity['qib']['change_pct']
        qib_current = velocity['qib']['current']
        
        # Detect explosive QIB demand
        if qib_velocity > 1000 and qib_current > 50:
            signal_type = "MAXIMUM BULLISH"
            confidence = "High"
            reasoning = f"QIB subscription jumped {qib_velocity:.1f}% to {qib_current}x, indicating strong institutional demand."
        
        elif qib_velocity > 100 and qib_current > 10:
            signal_type = "BULLISH"
            confidence = "Medium"
            reasoning = "Healthy QIB momentum with growing institutional interest."
        
        elif qib_velocity < -20:
            signal_type = "BEARISH"
            confidence = "Medium"
            reasoning = "Declining QIB participation signals weakening demand."
        
        else:
            signal_type = "NEUTRAL"
            confidence = "Low"
            reasoning = "QIB subscription showing stable but unexceptional growth."
        
        return {
            "signal_type": signal_type,
            "confidence": confidence,
            "reasoning": reasoning,
            "timestamp": datetime.now().isoformat()
        }
    
    def _persist_metrics(self, ipo_name: str, data: Dict):
        """Save current metrics to PostgreSQL"""
        cursor = self.db.cursor()
        timestamp = datetime.now()
        
        for metric_type, value in data.items():
            cursor.execute("""
                INSERT INTO ipo_subscription_metrics 
                (ipo_name, timestamp, metric_type, value, source)
                VALUES (%s, %s, %s, %s, %s)
            """, (ipo_name, timestamp, metric_type, value, "chittorgarh"))
        
        self.db.commit()
```

**Sample Output:**

```json
{
  "current_data": {
    "gmp": 85,
    "qib": 117.0,
    "retail": 2.5,
    "nii": 8.3
  },
  "previous_data": {
    "gmp": 45,
    "qib": 0.06,
    "retail": 1.2,
    "nii": 3.1
  },
  "velocity_analysis": {
    "qib": {
      "current": 117.0,
      "previous": 0.06,
      "change_pct": 194900.0,
      "trend": "up"
    }
  },
  "signal": {
    "signal_type": "MAXIMUM BULLISH",
    "confidence": "High",
    "reasoning": "QIB subscription jumped 194900.0% to 117.0x, indicating strong institutional demand.",
    "timestamp": "2025-01-16T12:15:00Z"
  }
}
```

### 7.3 Qualitative_Research_Agent (NEW)

**Purpose:**  
Perform deep qualitative research on market sentiment and conduct due diligence on promoters and anchors.

**Dual Task Structure:**
1. **Hype Task** - Analyze news, analyst reports, and market sentiment
2. **Diligence Task** - Research promoter and anchor investor reputations

**Implementation:**

```python
import json
from typing import Dict, List

class QualitativeResearchAgent:
    """Perform qualitative due diligence every 8 hours"""
    
    def __init__(self, search_tool, fact_sheets: Dict):
        self.search = search_tool  # Tavily/Perplexity API wrapper
        self.facts = fact_sheets
    
    def run_research(self, ipo_name: str) -> Dict:
        """Execute both hype and diligence tasks sequentially"""
        
        hype_report = self._task_analyze_hype(ipo_name)
        diligence_report = self._task_check_diligence(ipo_name)
        
        return {
            "hype_report": hype_report,
            "diligence_report": diligence_report,
            "timestamp": datetime.now().isoformat()
        }
    
    def _task_analyze_hype(self, ipo_name: str) -> Dict:
        """Task 1: Analyze market sentiment and news"""
        
        # Search for recent news and analyst opinions
        query = f"{ipo_name} IPO analysis expert opinion subscribe or avoid 2025"
        search_results = self.search.run(query, max_results=10)
        
        # Extract sentiment from results
        sentiment_data = []
        for result in search_results:
            sentiment_data.append({
                "url": result['url'],
                "title": result['title'],
                "snippet": result['snippet'],
                "sentiment": self._classify_sentiment(result['snippet'])
            })
        
        # Aggregate sentiment
        bullish_count = sum(1 for s in sentiment_data if s['sentiment'] == 'bullish')
        bearish_count = sum(1 for s in sentiment_data if s['sentiment'] == 'bearish')
        
        if bullish_count > bearish_count * 2:
            overall_sentiment = "Bullish"
            summary = f"Strong positive consensus: {bullish_count}/{len(sentiment_data)} sources recommend subscribing."
        elif bearish_count > bullish_count * 2:
            overall_sentiment = "Bearish"
            summary = f"Negative outlook: {bearish_count}/{len(sentiment_data)} sources advise caution."
        else:
            overall_sentiment = "Neutral"
            summary = "Mixed analyst opinions with no clear consensus."
        
        # Select top sources for audit trail
        top_sources = [
            {"url": s['url'], "title": s['title']} 
            for s in sentiment_data[:5]
        ]
        
        return {
            "summary": summary,
            "sentiment": overall_sentiment,
            "sources": top_sources,
            "sentiment_breakdown": {
                "bullish": bullish_count,
                "neutral": len(sentiment_data) - bullish_count - bearish_count,
                "bearish": bearish_count
            }
        }
    
    def _task_check_diligence(self, ipo_name: str) -> Dict:
        """Task 2: Research promoter and anchor reputations"""
        
        promoter_research = self._research_promoters()
        anchor_research = self._research_anchors()
        
        # Aggregate quality assessment
        overall_quality = self._assess_overall_quality(
            promoter_research, 
            anchor_research
        )
        
        return {
            "summary": overall_quality['summary'],
            "quality_score": overall_quality['score'],
            "promoter_findings": promoter_research,
            "anchor_findings": anchor_research,
            "sources": overall_quality['sources']
        }
    
    def _research_promoters(self) -> Dict:
        """Deep dive on promoter backgrounds"""
        
        promoter_facts = self.facts['promoter_facts']
        findings = []
        
        for promoter in promoter_facts['promoters']:
            # Search for reputation signals
            query = f"{promoter['name']} {self.facts['company_name']} reputation track record"
            results = self.search.run(query, max_results=3)
            
            red_flags = self._detect_red_flags(results, promoter)
            
            findings.append({
                "name": promoter['name'],
                "pledged_shares_pct": promoter['pledged_shares_pct'],
                "red_flags": red_flags,
                "sources": [{"url": r['url'], "title": r['title']} for r in results[:2]]
            })
        
        return {
            "findings": findings,
            "high_pledge_alert": any(
                p['pledged_shares_pct'] > 50 
                for p in promoter_facts['promoters']
            )
        }
    
    def _research_anchors(self) -> Dict:
        """Assess anchor investor quality"""
        
        anchor_facts = self.facts['anchor_facts']
        
        # Check for marquee institutional names
        marquee_institutions = [
            "HDFC", "ICICI", "SBI", "Reliance", "Aditya Birla",
            "Goldman Sachs", "Morgan Stanley", "JP Morgan"
        ]
        
        marquee_count = 0
        anchor_names = []
        
        for anchor in anchor_facts['anchor_investors']:
            anchor_names.append(anchor['name'])
            if any(m in anchor['name'] for m in marquee_institutions):
                marquee_count += 1
        
        # Quality assessment
        if marquee_count >= 3:
            quality = "Excellent"
            summary = f"High-quality anchor list with {marquee_count} marquee institutional investors."
        elif marquee_count >= 1:
            quality = "Good"
            summary = f"Decent anchor participation with {marquee_count} recognized institutions."
        else:
            quality = "Average"
            summary = "Anchor list lacks major institutional names."
        
        # Search for anchor list analysis
        query = f"{self.facts['company_name']} IPO anchor investor list quality"
        sources = self.search.run(query, max_results=3)
        
        return {
            "quality": quality,
            "summary": summary,
            "marquee_count": marquee_count,
            "total_anchors": len(anchor_facts['anchor_investors']),
            "sources": [{"url": s['url'], "title": s['title']} for s in sources]
        }
    
    def _assess_overall_quality(self, promoter_data: Dict, anchor_data: Dict) -> Dict:
        """Combine promoter and anchor findings"""
        
        # Calculate composite quality score
        score_components = []
        all_sources = []
        
        # Anchor quality (60% weight)
        anchor_quality_map = {"Excellent": 10, "Good": 7, "Average": 4}
        anchor_score = anchor_quality_map.get(anchor_data['quality'], 5)
        score_components.append(anchor_score * 0.6)
        all_sources.extend(anchor_data['sources'])
        
        # Promoter red flags (40% weight)
        total_red_flags = sum(len(p['red_flags']) for p in promoter_data['findings'])
        promoter_score = max(0, 10 - (total_red_flags * 2))
        score_components.append(promoter_score * 0.4)
        
        for finding in promoter_data['findings']:
            all_sources.extend(finding['sources'])
        
        final_score = sum(score_components)
        
        if final_score >= 8:
            quality_label = "Excellent"
            summary = "Strong fundamentals: High-quality anchors and clean promoter track record."
        elif final_score >= 6:
            quality_label = "Good"
            summary = "Acceptable due diligence with some minor concerns."
        else:
            quality_label = "Concerning"
            summary = "Significant red flags identified in promoter or anchor analysis."
        
        return {
            "score": round(final_score, 2),
            "label": quality_label,
            "summary": summary,
            "sources": all_sources[:5]  # Top 5 sources for audit
        }
    
    def _classify_sentiment(self, text: str) -> str:
        """Simple sentiment classifier"""
        bullish_keywords = ['subscribe', 'buy', 'strong', 'positive', 'upside', 'good']
        bearish_keywords = ['avoid', 'skip', 'weak', 'negative', 'risk', 'overvalued']
        
        text_lower = text.lower()
        bullish_score = sum(1 for kw in bullish_keywords if kw in text_lower)
        bearish_score = sum(1 for kw in bearish_keywords if kw in text_lower)
        
        if bullish_score > bearish_score:
            return 'bullish'
        elif bearish_score > bullish_score:
            return 'bearish'
        return 'neutral'
    
    def _detect_red_flags(self, search_results: List, promoter: Dict) -> List[str]:
        """Identify potential red flags"""
        red_flags = []
        
        # Check pledged shares
        if promoter['pledged_shares_pct'] > 50:
            red_flags.append(f"High pledge: {promoter['pledged_shares_pct']}% shares pledged")
        
        # Check for negative news in search results
        negative_keywords = ['fraud', 'scam', 'investigation', 'legal', 'lawsuit']
        for result in search_results:
            text = (result.get('snippet', '') + result.get('title', '')).lower()
            if any(kw in text for kw in negative_keywords):
                red_flags.append(f"Negative news found: {result['title'][:50]}...")
        
        return red_flags
```

**Sample Output:**

```json
{
  "hype_report": {
    "summary": "Strong positive consensus: 7/10 sources recommend subscribing.",
    "sentiment": "Bullish",
    "sources": [
      {"url": "https://livemint.com/ipo-xyz-analysis", "title": "XYZ IPO: A Must Subscribe"},
      {"url": "https://moneycontrol.com/ipo-review", "title": "Strong Fundamentals Support XYZ"},
      {"url": "https://economictimes.com/xyz-ipo", "title": "Experts Bullish on XYZ IPO"}
    ],
    "sentiment_breakdown": {
      "bullish": 7,
      "neutral": 2,
      "bearish": 1
    }
  },
  "diligence_report": {
    "summary": "Strong fundamentals: High-quality anchors and clean promoter track record.",
    "quality_score": 8.4,
    "promoter_findings": {
      "findings": [
        {
          "name": "Rajesh Gupta",
          "pledged_shares_pct": 0.0,
          "red_flags": [],
          "sources": [...]
        },
        {
          "name": "Neha Mehta",
          "pledged_shares_pct": 5.2,
          "red_flags": [],
          "sources": [...]
        }
      ],
      "high_pledge_alert": false
    },
    "anchor_findings": {
      "quality": "Excellent",
      "summary": "High-quality anchor list with 4 marquee institutional investors.",
      "marquee_count": 4,
      "total_anchors": 12,
      "sources": [...]
    },
    "sources": [...]
  },
  "timestamp": "2025-01-16T08:00:00Z"
}
```

---

## 8. Orchestrator Configuration and State Management

### 8.1 Enhanced Orchestrator Architecture

The V2 Orchestrator is a **stateful, event-driven synthesizer** that maintains a "current state" of all analytical reports and regenerates predictions whenever new information arrives.

#### 8.1.1 State Schema

```python
from dataclasses import dataclass
from typing import Dict, Optional
from datetime import datetime

@dataclass
class OrchestratorState:
    """Complete state snapshot for re-synthesis"""
    
    ipo_name: str
    timestamp: datetime
    
    # Static reports (run once at initialization)
    financial_report: Dict
    valuation_report: Dict
    risk_report: Dict
    
    # Dynamic reports (updated by hot loops)
    quantitative_report: Optional[Dict] = None
    hype_report: Optional[Dict] = None
    diligence_report: Optional[Dict] = None
    
    # Current prediction
    prediction: Optional[str] = None  # 'Successful', 'Neutral', 'Unsuccessful'
    confidence: Optional[str] = None  # 'Low', 'Medium', 'High'
    thesis: Optional[str] = None
    
    # Version tracking
    state_version: int = 1
    last_updated_by: Optional[str] = None  # Which agent triggered update
```

#### 8.1.2 Orchestrator Implementation

```python
import redis
import json
import psycopg2
from typing import Dict

class OrchestratorAgent:
    """Master control program with event-driven re-synthesis"""
    
    def __init__(self, redis_client: redis.Redis, db_conn, llm):
        self.redis = redis_client
        self.db = db_conn
        self.llm = llm
        self.current_state: Optional[OrchestratorState] = None
    
    def initialize_cold_analysis(self, ipo_name: str, extracted_facts: Dict):
        """Run initial baseline analysis"""
        
        print(f"[Orchestrator] Starting cold analysis for {ipo_name}")
        
        # Step 1: Run static agents
        financial_report = self._run_fundamental_analyst(extracted_facts)
        risk_report = self._run_risk_auditor(extracted_facts)
        valuation_report = financial_report  # Included in fundamental analysis
        
        # Step 2: Get baseline dynamic reports
        quant_report = self._run_quantitative_pulse(ipo_name)
        qual_reports = self._run_qualitative_research(ipo_name, extracted_facts)
        
        # Step 3: Initialize state
        self.current_state = OrchestratorState(
            ipo_name=ipo_name,
            timestamp=datetime.now(),
            financial_report=financial_report,
            valuation_report=valuation_report,
            risk_report=risk_report,
            quantitative_report=quant_report,
            hype_report=qual_reports['hype_report'],
            diligence_report=qual_reports['diligence_report']
        )
        
        # Step 4: Generate initial prediction
        self._synthesize_prediction()
        
        # Step 5: Persist initial state
        self._persist_state()
        
        print(f"[Orchestrator] Cold analysis complete. Initial prediction: {self.current_state.prediction}")
        
        # Step 6: Start listening for updates
        self._start_event_listener()
    
    def _start_event_listener(self):
        """Subscribe to Redis channels for hot loop updates"""
        
        pubsub = self.redis.pubsub()
        pubsub.subscribe('ipo_quant_updates', 'ipo_qual_updates')
        
        print("[Orchestrator] Listening for agent updates...")
        
        for message in pubsub.listen():
            if message['type'] == 'message':
                self._handle_agent_update(message)
    
    def _handle_agent_update(self, message: Dict):
        """Process incoming agent reports and trigger re-synthesis"""
        
        data = json.loads(message['data'])
        agent_name = data['agent']
        
        print(f"[Orchestrator] Received update from {agent_name}")
        
        # Update current state with new report
        if agent_name == "Quantitative_Pulse_Agent":
            self.current_state.quantitative_report = data['report']
            self.current_state.last_updated_by = "Quantitative_Pulse"
        
        elif agent_name == "Qualitative_Research_Agent":
            self.current_state.hype_report = data['hype_report']
            self.current_state.diligence_report = data['diligence_report']
            self.current_state.last_updated_by = "Qualitative_Research"
        
        self.current_state.timestamp = datetime.now()
        self.current_state.state_version += 1
        
        # Re-synthesize prediction
        self._synthesize_prediction()
        
        # Persist updated state
        self._persist_state()
        
        print(f"[Orchestrator] Re-synthesis complete. New prediction: {self.current_state.prediction}")
    
    def _synthesize_prediction(self):
        """Generate prediction using heuristic-based LLM synthesis"""
        
        # Build comprehensive prompt with all reports
        prompt = self._build_synthesis_prompt()
        
        # Invoke LLM for reasoning
        response = self.llm.invoke(prompt)
        
        # Parse structured output
        prediction_data = self._parse_llm_response(response)
        
        # Update state
        self.current_state.prediction = prediction_data['prediction']
        self.current_state.confidence = prediction_data['confidence']
        self.current_state.thesis = prediction_data['thesis']
    
    def _build_synthesis_prompt(self) -> str:
        """Construct V2 heuristic synthesis prompt"""
        
        state = self.current_state
        
        prompt = f"""
You are a Head Fund Manager evaluating an IPO's listing performance potential.

**IPO Name:** {state.ipo_name}
**Analysis Timestamp:** {state.timestamp}
**State Version:** {state.state_version}

---

**CURRENT ANALYTICAL STATE:**

1. **Valuation Report:**
   {json.dumps(state.valuation_report, indent=2)}

2. **Risk Report:**
   {json.dumps(state.risk_report, indent=2)}

3. **Financial Report:**
   {json.dumps(state.financial_report, indent=2)}

4. **LATEST Quantitative Report (Market Hype - Updated {state.last_updated_by}):**
   {json.dumps(state.quantitative_report, indent=2)}

5. **Hype Report (Market Sentiment):**
   {json.dumps(state.hype_report, indent=2)}

6. **Diligence Report (Promoter & Anchor Quality):**
   {json.dumps(state.diligence_report, indent=2)}

---

**YOUR TASK:**

Weigh these competing factors using sophisticated heuristic reasoning. Apply these principles:

1. **Be highly skeptical of "Maximum Bullish" hype** if strongly contradicted by:
   - "Overvalued" valuation (P/E >2x peer average)
   - High-risk flags (100% OFS, high promoter pledge >50%, major litigation)

2. **Recognize genuine opportunities** when:
   - "Maximum Bullish" QIB demand (>50x) is supported by "Excellent" anchor quality
   - Valuation is "Undervalued" or "Fairly Valued" despite "High Risk" OFS

3. **Avoid hype traps:** Retail-driven hype without institutional backing is a red flag.

4. **Weight institutional signals:** QIB velocity >1000% is a strong positive signal if fundamentals are sound.

---

**OUTPUT FORMAT (JSON):**

{{
  "prediction": "Successful" | "Neutral" | "Unsuccessful",
  "confidence": "Low" | "Medium" | "High",
  "thesis": "300-word detailed justification explaining how you weighed quantitative hype against fundamental risks and qualitative due diligence",
  "key_sources": ["url1", "url2", "url3"]
}}

**PREDICTION CRITERIA:**
- **Successful:** Expected listing gain >10%
- **Neutral:** Expected listing gain 0-10%
- **Unsuccessful:** Expected listing loss <0%

Provide your analysis:
"""
        
        return prompt
    
    def _parse_llm_response(self, response: str) -> Dict:
        """Extract structured prediction from LLM output"""
        try:
            # Remove markdown code fences if present
            clean_response = response.replace('```json', '').replace('```', '').strip()
            return json.loads(clean_response)
        except json.JSONDecodeError:
            # Fallback parsing logic
            return {
                "prediction": "Neutral",
                "confidence": "Low",
                "thesis": response,
                "key_sources": []
            }
    
    def _persist_state(self):
        """Save current state to PostgreSQL"""
        cursor = self.db.cursor()
        
        cursor.execute("""
            INSERT INTO orchestrator_state 
            (ipo_name, timestamp, state_snapshot, prediction, confidence, thesis)
            VALUES (%s, %s, %s, %s, %s, %s)
        """, (
            self.current_state.ipo_name,
            self.current_state.timestamp,
            json.dumps(self.current_state.__dict__, default=str),
            self.current_state.prediction,
            self.current_state.confidence,
            self.current_state.thesis
        ))
        
        self.db.commit()
    
    def get_latest_prediction(self, ipo_name: str) -> Dict:
        """Retrieve most recent prediction for UI/API"""
        cursor = self.db.cursor()
        
        cursor.execute("""
            SELECT prediction, confidence, thesis, timestamp, state_snapshot
            FROM orchestrator_state
            WHERE ipo_name = %s
            ORDER BY timestamp DESC
            LIMIT 1
        """, (ipo_name,))
        
        row = cursor.fetchone()
        
        if row:
            return {
                "prediction": row[0],
                "confidence": row[1],
                "thesis": row[2],
                "timestamp": row[3].isoformat(),
                "full_state": json.loads(row[4])
            }
        
        return None
```

### 8.2 Review_Agent Integration

```python
class ReviewAgent:
    """Sanity check orchestrator's thesis for logical consistency"""
    
    def __init__(self, llm):
        self.llm = llm
    
    def review_thesis(self, orchestrator_state: OrchestratorState) -> Dict:
        """Identify logical gaps and assumptions"""
        
        prompt = f"""
You are a critical reviewer. Analyze this IPO prediction for logical consistency:

**Prediction:** {orchestrator_state.prediction} (Confidence: {orchestrator_state.confidence})

**Thesis:**
{orchestrator_state.thesis}

**Supporting Data:**
- Valuation: {orchestrator_state.valuation_report.get('conclusion', 'N/A')}
- Risk Level: {orchestrator_state.risk_report.get('risk_level', 'N/A')}
- QIB Subscription: {orchestrator_state.quantitative_report.get('subscription', {}).get('qib', 'N/A')}
- Market Sentiment: {orchestrator_state.hype_report.get('sentiment', 'N/A')}

**YOUR TASK:**

Identify:
1. Any logical contradictions in the thesis
2. Key assumptions that may not hold
3. Missing data points that could change the conclusion
4. Areas where confidence level may be miscalibrated

Output JSON format:
{{
  "review_status": "Approved" | "Review Needed",
  "issues": ["issue1", "issue2"],
  "confidence_assessment": "Appropriate" | "Overconfident" | "Underconfident",
  "recommendations": ["recommendation1"]
}}
"""
        
        response = self.llm.invoke(prompt)
        return json.loads(response.replace('```json', '').replace('```', '').strip())
```

---

## 9. Error Handling and Retry Logic

### 9.1 Enhanced Error Strategy

```python
import time
from functools import wraps

def retry_with_backoff(max_retries=3, base_delay=2):
    """Decorator for exponential backoff retry logic"""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_retries - 1:
                        raise
                    
                    delay = base_delay * (2 ** attempt)
                    print(f"[Retry] Attempt {attempt + 1} failed: {e}. Retrying in {delay}s...")
                    time.sleep(delay)
            
            raise RuntimeError(f"All {max_retries} retries failed")
        
        return wrapper
    return decorator

# Usage example
@retry_with_backoff(max_retries=3, base_delay=2)
def fetch_gmp_data(ipo_name: str):
    # Scraping logic that may fail
    pass
```

### 9.2 Circuit Breaker for External APIs

```python
from datetime import datetime, timedelta

class CircuitBreaker:
    """Prevent cascading failures from external API calls"""
    
    def __init__(self, failure_threshold=5, timeout_duration=60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout_duration = timeout_duration
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
    
    def call(self, func, *args, **kwargs):
        if self.state == "OPEN":
            if datetime.now() - self.last_failure_time > timedelta(seconds=self.timeout_duration):
                self.state = "HALF_OPEN"
            else:
                raise Exception("Circuit breaker is OPEN. Service unavailable.")
        
        try:
            result = func(*args, **kwargs)
            self.on_success()
            return result
        
        except Exception as e:
            self.on_failure()
            raise e
    
    def on_success(self):
        self.failure_count = 0
        self.state = "CLOSED"
    
    def on_failure(self):
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        
        if self.failure_count >= self.failure_threshold:
            self.state = "OPEN"
            print("[Circuit Breaker] OPEN - too many failures")
```

---

## 10. Deployment Architecture

### 10.1 Containerized Microservices (Production-Ready)

```yaml
# docker-compose.yml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
  
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: ipo_agi
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  orchestrator:
    build: ./services/orchestrator
    depends_on:
      - redis
      - postgres
    environment:
      REDIS_HOST: redis
      POSTGRES_HOST: postgres
      OPENAI_API_KEY: ${OPENAI_API_KEY}
    volumes:
      - ./vector_store:/app/vector_store
  
  scheduler:
    build: ./services/scheduler
    depends_on:
      - redis
    environment:
      REDIS_HOST: redis
  
  quant_agent:
    build: ./services/agents/quantitative
    depends_on:
      - redis
      - postgres
  
  qual_agent:
    build: ./services/agents/qualitative
    depends_on:
      - redis

volumes:
  redis_data:
  postgres_data:
```

### 10.2 System Configuration (config.yaml)

```yaml
system:
  name: "IPO_Analyst_AGI_V2"
  version: "2.0.0"
  environment: "production"

scheduler:
  type: "apscheduler"
  timezone: "Asia/Kolkata"
  loops:
    quantitative_pulse:
      interval_hours: 3
      market_hours_only: true
      start_time: "09:15"
      end_time: "15:30"
    qualitative_research:
      interval_hours: 8
      continuous: true

redis:
  host: "localhost"
  port: 6379
  db: 0
  channels:
    - "ipo_quant_updates"
    - "ipo_qual_updates"

postgres:
  host: "localhost"
  port: 5432
  database: "ipo_agi"
  user: "admin"
  connection_pool_size: 10

vector_db:
  provider: "chromadb"
  persist_directory: "./vector_store"
  embedding_model: "text-embedding-3-large"
  collections:
    - name: "ipo_rhp_docs"
    - name: "ipo_anchor_docs"

agents:
  data_extractor:
    enabled: true
    model: "gpt-4"
  
  quantitative_pulse:
    enabled: true
    model: "gpt-4"
    tools:
      - "search_gmp_and_subscription"
  
  qualitative_research:
    enabled: true
    model: "gpt-4"
    tools:
      - "run_market_research"
    max_sources: 10
  
  fundamental_analyst:
    enabled: true
    model: "gpt-4"
    tools:
      - "get_peer_company_data"
  
  risk_auditor:
    enabled: true
    model: "gpt-4"
  
  orchestrator:
    model: "gpt-4"
    synthesis_strategy: "heuristic_v2"
  
  review:
    enabled: true
    model: "gpt-4"

logging:
  level: "INFO"
  format: "json"
  output: "stdout"
  file_path: "./logs/ipo_agi.log"
```

---

## 11. Monitoring, Logging, and Reflection Loop

### 11.1 Structured Logging

```python
import logging
import json
from datetime import datetime

class StructuredLogger:
    """JSON-formatted logging for observability"""
    
    def __init__(self, name: str):
        self.logger = logging.getLogger(name)
        self.logger.setLevel(logging.INFO)
        
        handler = logging.StreamHandler()
        handler.setFormatter(logging.Formatter('%(message)s'))
        self.logger.addHandler(handler)
    
    def log(self, level: str, message: str, **kwargs):
        log_entry = {
            "timestamp": datetime.now().isoformat(),
            "level": level,
            "message": message,
            **kwargs
        }
        
        self.logger.info(json.dumps(log_entry))
    
    def info(self, message: str, **kwargs):
        self.log("INFO", message, **kwargs)
    
    def error(self, message: str, **kwargs):
        self.log("ERROR", message, **kwargs)
    
    def warning(self, message: str, **kwargs):
        self.log("WARNING", message, **kwargs)

# Usage example
logger = StructuredLogger("OrchestratorAgent")
logger.info(
    "Re-synthesis triggered",
    agent="Quantitative_Pulse_Agent",
    ipo_name="ABC Infra Ltd",
    state_version=5
)
```

**Sample Log Output:**

```json
{
  "timestamp": "2025-01-16T12:15:30Z",
  "level": "INFO",
  "message": "Re-synthesis triggered",
  "agent": "Quantitative_Pulse_Agent",
  "ipo_name": "ABC Infra Ltd",
  "state_version": 5
}
```

### 11.2 Performance Metrics Tracking

```python
import time
from contextlib import contextmanager

class PerformanceMonitor:
    """Track agent execution times and system health"""
    
    def __init__(self, redis_client):
        self.redis = redis_client
    
    @contextmanager
    def track_execution(self, agent_name: str, task: str):
        """Context manager for timing operations"""
        start_time = time.time()
        
        try:
            yield
        finally:
            duration = time.time() - start_time
            self._record_metric(agent_name, task, duration)
    
    def _record_metric(self, agent_name: str, task: str, duration: float):
        """Store performance metrics in Redis"""
        metric_key = f"metrics:{agent_name}:{task}"
        
        self.redis.lpush(metric_key, json.dumps({
            "timestamp": datetime.now().isoformat(),
            "duration_seconds": round(duration, 2)
        }))
        
        # Keep only last 100 measurements
        self.redis.ltrim(metric_key, 0, 99)
    
    def get_average_execution_time(self, agent_name: str, task: str) -> float:
        """Calculate average execution time"""
        metric_key = f"metrics:{agent_name}:{task}"
        measurements = self.redis.lrange(metric_key, 0, -1)
        
        if not measurements:
            return 0.0
        
        durations = [json.loads(m)['duration_seconds'] for m in measurements]
        return round(sum(durations) / len(durations), 2)

# Usage
monitor = PerformanceMonitor(redis_client)

with monitor.track_execution("Quantitative_Pulse_Agent", "velocity_analysis"):
    # Agent execution code
    result = agent.run_analysis(ipo_name)
```

### 11.3 Enhanced Reflection Loop

```python
class ReflectionEngine:
    """Multi-layer self-correction and quality assurance"""
    
    def __init__(self, llm, db_conn):
        self.llm = llm
        self.db = db_conn
    
    def run_full_reflection(self, orchestrator_state: OrchestratorState) -> Dict:
        """Execute comprehensive reflection checks"""
        
        checks = {
            "data_completeness": self._check_data_completeness(orchestrator_state),
            "logical_consistency": self._check_logical_consistency(orchestrator_state),
            "confidence_calibration": self._check_confidence_calibration(orchestrator_state),
            "source_quality": self._check_source_quality(orchestrator_state)
        }
        
        # Aggregate findings
        critical_issues = []
        warnings = []
        
        for check_name, result in checks.items():
            if result['status'] == 'FAIL':
                critical_issues.extend(result['issues'])
            elif result['status'] == 'WARN':
                warnings.extend(result['issues'])
        
        return {
            "reflection_status": "PASS" if not critical_issues else "NEEDS_REVIEW",
            "critical_issues": critical_issues,
            "warnings": warnings,
            "detailed_checks": checks,
            "timestamp": datetime.now().isoformat()
        }
    
    def _check_data_completeness(self, state: OrchestratorState) -> Dict:
        """Verify all required data points are present"""
        issues = []
        
        required_fields = [
            ('financial_report', 'revenue_growth'),
            ('valuation_report', 'peer_comparison'),
            ('quantitative_report', 'subscription'),
            ('hype_report', 'sentiment'),
            ('diligence_report', 'quality_score')
        ]
        
        for report_name, field in required_fields:
            report = getattr(state, report_name, {})
            if not report or field not in report:
                issues.append(f"Missing {field} in {report_name}")
        
        return {
            "status": "FAIL" if issues else "PASS",
            "issues": issues
        }
    
    def _check_logical_consistency(self, state: OrchestratorState) -> Dict:
        """Detect contradictions in reasoning"""
        issues = []
        
        # Check 1: Successful prediction with negative fundamentals
        if state.prediction == "Successful":
            if state.valuation_report.get('conclusion') == "Overvalued":
                if state.risk_report.get('risk_level') == "High":
                    issues.append(
                        "Contradiction: 'Successful' prediction despite 'Overvalued' and 'High Risk' flags"
                    )
        
        # Check 2: High confidence without strong signals
        if state.confidence == "High":
            qib_subscription = state.quantitative_report.get('subscription', {}).get('qib', 0)
            if qib_subscription < 5:
                issues.append(
                    f"Confidence mismatch: 'High' confidence with weak QIB subscription ({qib_subscription}x)"
                )
        
        # Check 3: Unsuccessful prediction with maximum bullish signal
        if state.prediction == "Unsuccessful":
            signal = state.quantitative_report.get('signal', {}).get('signal_type', '')
            if signal == "MAXIMUM BULLISH":
                issues.append(
                    "Potential contradiction: 'Unsuccessful' prediction despite 'Maximum Bullish' signal"
                )
        
        return {
            "status": "WARN" if issues else "PASS",
            "issues": issues
        }
    
    def _check_confidence_calibration(self, state: OrchestratorState) -> Dict:
        """Assess if confidence level matches data quality"""
        issues = []
        
        # Count missing or low-quality data points
        data_quality_score = 0
        
        if state.quantitative_report and state.quantitative_report.get('subscription'):
            data_quality_score += 2
        if state.hype_report and len(state.hype_report.get('sources', [])) >= 3:
            data_quality_score += 2
        if state.diligence_report and state.diligence_report.get('quality_score', 0) > 6:
            data_quality_score += 2
        
        # High confidence requires high data quality
        if state.confidence == "High" and data_quality_score < 4:
            issues.append(
                f"Confidence too high: Only {data_quality_score}/6 quality indicators met"
            )
        
        return {
            "status": "WARN" if issues else "PASS",
            "issues": issues,
            "data_quality_score": data_quality_score
        }
    
    def _check_source_quality(self, state: OrchestratorState) -> Dict:
        """Verify auditable sources are present and credible"""
        issues = []
        
        # Check hype report sources
        hype_sources = state.hype_report.get('sources', []) if state.hype_report else []
        if len(hype_sources) < 2:
            issues.append("Insufficient sources in hype report (minimum 2 required)")
        
        # Check diligence report sources
        diligence_sources = state.diligence_report.get('sources', []) if state.diligence_report else []
        if len(diligence_sources) < 2:
            issues.append("Insufficient sources in diligence report (minimum 2 required)")
        
        # Verify URL validity
        all_sources = hype_sources + diligence_sources
        for source in all_sources:
            if not source.get('url') or not source['url'].startswith('http'):
                issues.append(f"Invalid source URL: {source.get('title', 'Unknown')}")
        
        return {
            "status": "WARN" if issues else "PASS",
            "issues": issues
        }
```

---

## 12. Full System Diagram

```mermaid
flowchart TD
    subgraph USER_INPUT
        A["User uploads RHP + Anchor PDFs"]
    end

    subgraph INGESTION
        A --> B["Multi-Document Ingestor"]
        B --> C1["RHP Text + Tables"]
        B --> C2["Anchor List Extraction"]
    end

    subgraph VECTORIZATION
        C1 --> D["Embedding Generator"]
        C2 --> D
        D --> E["ChromaDB Vector Store"]
    end

    subgraph COLD_ANALYSIS["COLD ANALYSIS (Run Once)"]
        E --> F1["Data Extractor Agent"]
        F1 --> F2["Validation Agent"]
        F2 --> G1["Fundamental Analyst"]
        F2 --> G2["Risk Auditor"]
        G1 --> H["Orchestrator: Baseline State"]
        G2 --> H
    end

    subgraph SCHEDULERS
        I1["3-Hour Scheduler\n(Market Hours)"]
        I2["8-Hour Scheduler\n(24/7)"]
    end

    subgraph HOT_AGENTS["HOT LOOP AGENTS"]
        I1 --> J["Quantitative Pulse Agent"]
        I2 --> K["Qualitative Research Agent"]
        
        J --> J1["Scrape GMP + Subscription"]
        J1 --> J2["Fetch Previous Data (PostgreSQL)"]
        J2 --> J3["Calculate Velocity"]
        J3 --> J4["Generate Signal"]
        
        K --> K1["Task 1: Hype Analysis"]
        K --> K2["Task 2: Diligence Check"]
        K1 --> K3["Search News + Sentiment"]
        K2 --> K4["Research Promoters + Anchors"]
    end

    subgraph REDIS_BUS["REDIS MESSAGE BUS"]
        J4 --> L1["Publish: Quant Report"]
        K3 --> L2["Publish: Hype Report"]
        K4 --> L2
    end

    subgraph ORCHESTRATOR_CORE["ORCHESTRATOR"]
        L1 --> M["Event Listener"]
        L2 --> M
        M --> N["Load Current State (PostgreSQL)"]
        N --> O["Compare New vs Previous"]
        O --> P["LLM Synthesis (Heuristic)"]
        P --> Q["Generate Updated Thesis"]
        Q --> R["Persist New State"]
    end

    subgraph REFLECTION
        R --> S["Review Agent"]
        S --> T["Reflection Engine"]
        T --> U["Quality Checks"]
    end

    subgraph OUTPUT
        U --> V["Final Report with Sources"]
        V --> W["API / UI Dashboard"]
    end

    subgraph STORAGE["DATA PERSISTENCE"]
        X1[("PostgreSQL\nTime-Series Metrics\nOrchestrator State")]
        X2[("ChromaDB\nVector Embeddings")]
        X3[("Redis\nMessage Queue\nPerformance Metrics")]
    end

    J2 -.-> X1
    R -.-> X1
    E -.-> X2
    L1 -.-> X3
    L2 -.-> X3
```

---

## 13. End-to-End Execution Flow Example

### 13.1 Complete System Walkthrough

**Day 0 (Initialization):**

```
09:00 - User uploads ABC Infra Ltd RHP + Anchor List
09:05 - Document Ingestion: Extracts 350 pages, 45 tables
09:10 - Vector DB: 1,247 chunks embedded and stored
09:15 - Data Extractor: Produces financial, promoter, anchor fact sheets
09:20 - Validation Agent: Confirms all critical data present
09:25 - Fundamental Analyst: P/E = 35 vs peer avg 28 → "Overvalued"
09:30 - Risk Auditor: 100% OFS, 0% fresh issue → "High Risk"
09:35 - Quantitative Pulse (Baseline): GMP = 25, QIB = 0.02x
09:40 - Qualitative Research (Baseline): Sentiment = "Neutral", Anchors = "Good"
09:45 - Orchestrator: Initial prediction = "Neutral" (Confidence: Low)
        Thesis: "Wait for institutional demand signals before subscribing."
```

**Day 1 (IPO Opens):**

```
10:00 - IPO opens for subscription
12:15 - 3-Hour Scheduler triggers Quantitative Pulse Agent
12:20 - Quant Agent: GMP = 45 (+80%), QIB = 0.06x (+200%)
        Signal: "NEUTRAL" (growth but still low absolute values)
12:25 - Redis publishes new Quant Report
12:26 - Orchestrator receives update → Re-synthesis triggered
12:30 - New Prediction: "Neutral" (Confidence: Low)
        Thesis: "Early momentum but QIB remains weak. Monitor Day 2."

16:00 - Qualitative Research Agent (8-hour cycle)
16:15 - Hype Task: 6/10 sources bullish, 3 neutral, 1 bearish
        Diligence Task: Anchor quality upgraded to "Excellent" after deep research
16:20 - Redis publishes Qual Reports
16:25 - Orchestrator Re-synthesis:
        New Prediction: "Neutral to Positive" (Confidence: Medium)
        Thesis: "Excellent anchor list provides credibility, but institutional 
                 demand still building. Recommending cautious optimism."
```

**Day 2 (Momentum Builds):**

```
09:15 - Quant Agent: GMP = 75 (+67%), QIB = 12.5x (+20,733%)
        Signal: "BULLISH" (explosive QIB growth)
09:20 - Orchestrator Re-synthesis:
        New Prediction: "Successful" (Confidence: High)
        Thesis: "MAXIMUM BULLISH signal confirmed. QIB jumped from 0.06x to 12.5x
                 indicating strong institutional backing. Despite 100% OFS risk,
                 excellent anchor list (HDFC, Goldman Sachs, ICICI) validates
                 quality. Overvaluation concern mitigated by demand momentum.
                 Expected listing gain: 12-18%."

12:15 - Quant Agent: GMP = 85 (+13%), QIB = 117.0x (+836%)
        Signal: "MAXIMUM BULLISH" 
12:20 - Orchestrator Re-synthesis:
        New Prediction: "Successful" (Confidence: High)
        Thesis: "Unprecedented institutional demand with QIB at 117x. This is a
                 genuine opportunity, not a hype trap. Retail subscription at 2.5x
                 shows controlled enthusiasm. Strong subscribe recommendation."

00:00 - Qualitative Research (8-hour cycle)
00:10 - Hype Task: 9/10 sources now strongly bullish
        Diligence Task: No new red flags on promoters
00:15 - Orchestrator: Prediction unchanged (already "Successful/High")
```

**Day 3 (Final Day):**

```
09:15 - Quant Agent: GMP = 90 (+6%), QIB = 135x (+15%)
        Signal: "MAXIMUM BULLISH" (sustained)
09:20 - Orchestrator: Prediction holds at "Successful" (Confidence: High)

15:30 - IPO closes for subscription
15:35 - Review Agent: Final sanity check
        Status: "Approved"
        Confidence Assessment: "Appropriate"
        Issues: None
        
15:40 - Final Report generated with full audit trail:
        - 3 quantitative reports showing velocity progression
        - 2 qualitative reports with 15+ cited sources
        - Complete state history with timestamps
```

---

## 14. API Interface (for External Consumption)

### 14.1 REST API Endpoints

```python
from fastapi import FastAPI, File, UploadFile
from typing import Optional

app = FastAPI(title="IPO Analyst AGI V2 API")

@app.post("/api/v2/ipo/initialize")
async def initialize_ipo_analysis(
    rhp_file: UploadFile = File(...),
    anchor_file: Optional[UploadFile] = File(None)
):
    """
    Initialize analysis for a new IPO
    
    Returns:
        {
          "ipo_id": "abc_infra_2025",
          "status": "analysis_started",
          "ipo_window": {
            "open_date": "2025-01-15",
            "close_date": "2025-01-17"
          }
        }
    """
    pass

@app.get("/api/v2/ipo/{ipo_id}/prediction")
async def get_latest_prediction(ipo_id: str):
    """
    Get current prediction and thesis
    
    Returns:
        {
          "ipo_id": "abc_infra_2025",
          "prediction": "Successful",
          "confidence": "High",
          "thesis": "...",
          "last_updated": "2025-01-16T12:20:00Z",
          "state_version": 8
        }
    """
    pass

@app.get("/api/v2/ipo/{ipo_id}/history")
async def get_prediction_history(ipo_id: str):
    """
    Get full history of predictions and state changes
    
    Returns:
        {
          "ipo_id": "abc_infra_2025",
          "versions": [
            {
              "version": 1,
              "timestamp": "...",
              "prediction": "Neutral",
              "triggered_by": "initialization"
            },
            {
              "version": 2,
              "timestamp": "...",
              "prediction": "Neutral",
              "triggered_by": "Quantitative_Pulse_Agent"
            }
          ]
        }
    """
    pass

@app.get("/api/v2/ipo/{ipo_id}/sources")
async def get_auditable_sources(ipo_id: str):
    """
    Get all cited sources for human review
    
    Returns:
        {
          "ipo_id": "abc_infra_2025",
          "sources": [
            {
              "type": "hype_analysis",
              "url": "https://...",
              "title": "...",
              "cited_in": "qualitative_report_v2"
            }
          ]
        }
    """
    pass
```

---

## 15. Conclusion

### 15.1 V2 System Summary

The **IPO_Analyst_AGI V2** represents a significant architectural evolution from static batch processing to a **real-time, event-driven analytical system**. Key innovations include:

**Core Achievements:**
- **Dual-Loop Monitoring:** Independent 3-hour (quantitative) and 8-hour (qualitative) cycles ensure continuous market awareness
- **Event-Driven Re-Synthesis:** Orchestrator dynamically updates predictions as new information arrives
- **Velocity Analysis:** PostgreSQL time-series storage enables sophisticated momentum tracking
- **Auditable Intelligence:** All qualitative claims backed by cited sources for human verification
- **Heuristic Balance:** Sophisticated prompt engineering prevents "hype traps" by weighing competing signals
- **Production-Ready Architecture:** Redis messaging, PostgreSQL persistence, containerization support

**Technical Highlights:**
- Multi-document ingestion (RHP + Anchor List)
- Hybrid Hierarchical RAG with section-aware retrieval
- Seven specialized agents with distinct reasoning patterns
- Stateful orchestration with version tracking
- Comprehensive error handling and circuit breakers
- Structured logging and performance monitoring
- Multi-layer reflection and quality assurance

### 15.2 V2 vs V1 Comparison

| Aspect | V1 | V2 |
|:-------|:---|:---|
| **Processing Model** | Batch, one-time | Continuous, event-driven |
| **Market Data** | Static snapshot | Real-time velocity tracking |
| **Qualitative Research** | Not implemented | Deep research with sources |
| **Prediction Updates** | None | Dynamic re-synthesis |
| **Document Scope** | RHP only | RHP + Anchor List |
| **Decision Logic** | Fixed weights | Heuristic synthesis |
| **State Management** | Stateless | PostgreSQL + Redis |
| **Auditability** | Limited | Full source attribution |
| **Scalability** | Local-only | Microservices-ready |

### 15.3 Deployment Readiness Checklist

**Before Production:**
- [ ] Set up PostgreSQL with proper indexes
- [ ] Configure Redis with persistence enabled
- [ ] Implement API authentication and rate limiting
- [ ] Set up monitoring dashboards (Grafana/Prometheus)
- [ ] Configure backup strategies for vector DB and PostgreSQL
- [ ] Test scheduler behavior across timezones
- [ ] Validate error handling under network failures
- [ ] Implement alerting for critical failures
- [ ] Document API endpoints and response schemas
- [ ] Conduct load testing with concurrent IPOs

### 15.4 Future Enhancement Opportunities (Beyond V2)

**V3 Considerations (Not in Scope):**
- Replace Qualitative Research Agent's `run_market_research` tool with custom Google Search + web scraping
- Implement ML-powered Prediction Agent using XGBoost/Random Forest trained on historical IPO data
- Add real-time chart pattern analysis for GMP trends
- Integrate social media sentiment analysis (Twitter, Reddit)
- Implement multi-IPO portfolio recommendations
- Add regulatory filing change detection
- Create interactive web dashboard with live updates

---

## 16. Quick Start Guide

### 16.1 Local Development Setup

```bash
# Clone repository
git clone https://github.com/your-org/ipo-analyst-agi-v2
cd ipo-analyst-agi-v2

# Install dependencies
pip install -r requirements.txt

# Start infrastructure
docker-compose up -d redis postgres

# Initialize database
python scripts/init_db.py

# Set environment variables
export OPENAI_API_KEY="sk-..."
export POSTGRES_HOST="localhost"
export REDIS_HOST="localhost"

# Run ingestion
python main.py ingest \
  --rhp ./data/abc_infra_rhp.pdf \
  --anchor ./data/abc_infra_anchors.pdf \
  --ipo-name "ABC Infra Ltd"

# Start orchestrator and scheduler
python main.py run --config config.yaml
```

### 16.2 Example Usage

```python
from orchestrator import OrchestratorAgent
from scheduler import DualLoopScheduler
import redis
import psycopg2

# Initialize connections
redis_client = redis.Redis(host='localhost', port=6379, db=0)
db_conn = psycopg2.connect(
    host='localhost',
    database='ipo_agi',
    user='admin',
    password='password'
)

# Create orchestrator
orchestrator = OrchestratorAgent(redis_client, db_conn, llm)

# Initialize cold analysis
fact_sheets = extract_all_facts("ABC Infra Ltd")
orchestrator.initialize_cold_analysis("ABC Infra Ltd", fact_sheets)

# Start scheduler
scheduler = DualLoopScheduler(config, redis_client)
scheduler.initialize("2025-01-15", "2025-01-17")

# Orchestrator now listens for updates automatically
# Query latest prediction at any time:
prediction = orchestrator.get_latest_prediction("ABC Infra Ltd")
print(prediction['thesis'])
```

---

**Document Version:** 2.0  
**Last Updated:** 2025-01-10  
**Status:** Production-Ready Architecture  
**Next Review:** After V2 deployment and 3-month operational feedback