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