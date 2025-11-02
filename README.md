

# 🧠 Project Title: Cross Platform Misinformation Analysis

## 1️⃣ Introduction

In this project, we used *Apache Spark (PySpark)* for big data processing and *Plotly/Matplotlib* for data visualization.
The goal was to analyze how information (“claims” and “mentions”) spreads across platforms like Twitter, Reddit, etc., and identify top claims, diffusion speed, and cross-platform relationships.

---

## 2️⃣ Libraries Used

| Library        | Purpose                                                       |
| -------------- | ------------------------------------------------------------- |
| *PySpark*    | Distributed data processing engine to handle large CSV files. |
| *Plotly*     | To make interactive graphs (line, Sankey, heatmap, etc.).     |
| *NetworkX*   | To draw diffusion networks and connections.                   |
| *Matplotlib* | To visualize graph networks and static charts.                |
| *Kaleido*    | To export interactive Plotly charts as images.                |

---

## 3️⃣ Input Data

1. *mentions_5lakh.csv* – Contains ~3.3 lakh records of online “mentions”.

   * Columns: mention_id, claim_id, platform, text, created_ts, sector, etc.
2. *Claims_sector_distribution_5_lakh_dataset.csv* – Small file with sector info for claims (missing claim_id, so we reconstructed it).

---

## 4️⃣ Data Processing Steps

### Step 1: Load and Clean Data

* Read CSVs using *Spark DataFrame*.
* Convert timestamps to Spark timestamp type.
* Normalize text (like converting platform names to lowercase).

📊 Output/Result: Cleaned dataset ready for analysis with 336,319 mentions.

---

### Step 2: Rebuild Claims Data

Because the claims file was incomplete, we rebuilt it:

* Grouped mentions by claim_id.
* Calculated:

  * *First seen* and *last seen* times of each claim.
  * *Number of mentions*.
  * *Platforms involved*.

📊 Output: New “claims” DataFrame summarizing each claim’s activity.

---

### Step 3: Join Mentions and Claims

* Joined mentions and claims DataFrames using claim_id.
* Fixed *ambiguous column issue* (like “sector”) using coalesce to combine both versions.

✅ Output: Unified DataFrame with sector, claim details, and mention info.

---

## 5️⃣ Core Analysis & Graph Outputs

### A. Cross-Platform Diffusion Graph

We simulated how a claim spreads between platforms:

* For each claim, we created links (edges) between mentions over time.
* Calculated *time lag* between one mention and the next.
* Labeled edges as *cross-platform* or *same-platform*.

📈 Output Graph: *Sankey Diagram*

* Shows flow of information from one platform to another.
* Thicker lines = more movement between platforms.
* Helps us identify which platforms spread content faster.

---

### B. Platform-to-Platform Time Lag Heatmap

* Aggregated time lags between platforms.
* Calculated *median lag (in hours)* for each pair.

📊 Output Graph: *Heatmap*

* Darker cells = faster transfer.
* Example: “Twitter → Reddit” faster than “Facebook → YouTube”.

---

### C. Time-Series Analysis

Analyzed how mentions changed over time.

📉 Output Graphs:

1. *Line Chart* – Mentions per day per platform.

   * Peaks = trending days.
2. *Stacked Area Chart* – Proportion of mentions per platform.

   * Shows platform dominance over time.
3. *Hourly Activity Chart* – Posts per hour of day.

   * Tells when users are most active (e.g., 8 PM peak).

---

### D. Claim Popularity Analysis

Ranked top claims by number of mentions.

📊 Output Graph: *Bar Chart*

* X-axis = claim ID or short text.
* Y-axis = total mentions.
* Helps identify which topics or sectors are most discussed.

---

### E. Graph Metrics: PageRank

Used PageRank to find *most influential mentions* (nodes with many incoming links).

📈 Output Graph: *Network Graph (via NetworkX)*

* Nodes = mentions.
* Edges = propagation links.
* Bigger nodes = higher PageRank → more influential mentions.

---

## 6️⃣ Output Files Generated

| File                                | Description                                         |
| ----------------------------------- | --------------------------------------------------- |
| mentions_parquet/                 | Cleaned mentions data.                              |
| edges_parquet/                    | Diffusion links data.                               |
| pairwise_cross_platform_flows.csv | Cross-platform flow summary (counts & median lags). |
| top_claims_by_sector.csv          | Most active claims by sector.                       |

---

## 7️⃣ Key Findings (Interpretation)

* Claims spread *fastest* between a few dominant platforms.
* Some sectors (like *politics* or *health*) had higher cross-platform diffusion.
* Daily and hourly graphs showed *burst patterns* — content spikes at specific times.
* PageRank analysis identified *influential sources* initiating most discussions.

---

## 8️⃣ Conclusion

This project demonstrates how *big data processing* (using PySpark) and *visual analytics* can track information spread across multiple platforms.
It combines data cleaning, distributed computation, network analysis, and visualization to understand *content diffusion dynamics* at scale.

---
