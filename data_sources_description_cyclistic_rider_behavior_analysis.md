# Data Sources Description

**Project:** Cyclistic Rider Behavior Analysis (2025-2026)  
**Author:** [Your Name] – Junior Data Analyst (Marketing Analytics Team)  
**Phase:** Prepare (Deliverable 2: A Description of All Data Sources Used)  

---

## 1. Overview & Data Source Location

The primary dataset used for this analysis consists of **12 months of historical bike-share trip data** covering the period from **October 2025 to October 2026**.

* **Official Data Repository:** [Divvy Trip Data S3 Bucket](https://divvy-tripdata.s3.amazonaws.com/index.html)
* **Data Provider:** Motivate International Inc. (the operator of Chicago’s Divvy bike-share system, which serves as the real-world proxy for the fictional company *Cyclistic*).
* **File Organization:** The data is organized chronologically into monthly comma-separated values (`.csv`) files (e.g., `202510-divvy-tripdata.csv` through `202610-divvy-tripdata.csv`), stored locally in a dedicated `/data/raw/` directory to preserve raw data integrity before processing.

---

## 2. Licensing, Privacy & Security

* **License Agreement:** The dataset is publicly available under the [Divvy Data License Agreement](https://divvybikes.com/data-license-agreement), which grants a non-exclusive, royalty-free, limited, perpetual license to access, reproduce, analyze, and modify the data for lawful analytical purposes.
* **Privacy & PII Compliance:** To protect rider privacy, all personally identifiable information (PII)—such as rider names, email addresses, home addresses, and credit card details—has been removed prior to publication.
* **Analytical Implication:** Because individual riders cannot be tracked across multiple transactions, the analysis focuses on **trip-level patterns** (ride duration, time of day, day of the week, seasonality, bike types, and station usage) rather than repeat pass purchases by single individuals.

---

## 3. Dataset Schema & Structure

Each monthly `.csv` file contains **13 standardized columns**, where each row represents a single recorded bike trip:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `ride_id` | String | Unique identifier assigned to each individual bike trip. |
| `rideable_type` | String | Type of bicycle used (e.g., `classic_bike`, `electric_bike`). |
| `started_at` | Timestamp | Date and time when the trip started (`YYYY-MM-DD HH:MM:SS`). |
| `ended_at` | Timestamp | Date and time when the trip ended (`YYYY-MM-DD HH:MM:SS`). |
| `start_station_name` | String | Name of the docking station where the trip began. |
| `start_station_id` | String | Unique ID of the starting docking station. |
| `end_station_name` | String | Name of the docking station where the trip ended. |
| `end_station_id` | String | Unique ID of the ending docking station. |
| `start_lat` | Float | Latitude coordinate of the trip's starting location. |
| `start_lng` | Float | Longitude coordinate of the trip's starting location. |
| `end_lat` | Float | Latitude coordinate of the trip's ending location. |
| `end_lng` | Float | Longitude coordinate of the trip's ending location. |
| `member_casual` | String | Customer classification: `member` (annual membership) or `casual` (single-ride or full-day pass). |

---

## 4. Data Credibility Assessment (ROCCC Framework)

To verify data credibility and suitability for answering the business task, the dataset was evaluated using the **ROCCC** criteria:

* **Reliable:** **High.** The data is collected directly via automated GPS and docking-station telemetry from the bike-share fleet, minimizing manual entry errors.
* **Original:** **High.** It is first-party operational trip data published directly by Motivate International Inc., the official system operator.
* **Comprehensive:** **High.** The dataset captures every recorded trip across the entire 12-month timeframe (October 2025 – October 2026) with critical attributes including timestamps, bike types, geolocation, and user membership status.
* **Current:** **High.** Covers the most recent 12-month cycle (2025–2026), accurately reflecting current rider habits and fleet composition (classic vs. electric bikes).
* **Cited:** **High.** Officially hosted and documented by Divvy / Motivate International Inc. under a public data license agreement.

---

## 5. Initial Data Quality Observations & Limitations

During preliminary inspection of the raw `.csv` files (such as `202501-divvy-tripdata.csv`), the following characteristics and potential issues were noted for the **Process** phase:

1. **Missing Station Information:** A noticeable portion of records contain null/empty values in `start_station_name`, `start_station_id`, `end_station_name`, and `end_station_id` (commonly occurring when electric bikes are locked outside physical docking stations), along with a small number of missing `end_lat`/`end_lng` coordinates.
2. **Boundary Timestamps:** Individual monthly files occasionally include a small number of trips whose `started_at` timestamp falls right at the boundary of the preceding month; date-range filtering will be applied after merging to ensure an exact 12-month window.
3. **File Size & Tooling:** Due to the high volume of monthly records (hundreds of thousands of rows per month), spreadsheet software alone is prone to performance bottlenecks; SQL or Python will be used for full-year data cleaning and aggregation, with summary tables exported for spreadsheet/BI visualization.
4. **Seasonality Bias:** Because Chicago experiences pronounced seasonal weather variations, ridership volume fluctuates heavily between winter and summer months, requiring full-year analysis rather than single-month snapshots.