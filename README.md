# 🏙️ Airbnb NYC Rental Analysis — Power BI & SQL Server

A full end-to-end business intelligence project built during a **Data Automation internship at Brickclay**. Covers dimensional data modelling in SQL Server, ETL pipeline execution, and a 3-page interactive Power BI dashboard analysing 102,058 Airbnb NYC listings.

---

## 📊 Dashboard Preview

### Page 1 — Price & Host Analysis
![Price & Host Analysis](screenshots/page1_price_host.png)

### Page 2 — Reviews & Ratings
![Reviews & Ratings](screenshots/page2_reviews.png)

### Page 3 — Geographical Analysis
![Geographical Analysis](screenshots/page3_geo.png)

---

## 🔍 Key Findings

| Metric | Value |
|---|---|
| Total Listings | 807,496 |
| Average Price | $623.84 |
| Total Reviews | 2,803,391 |
| Total Availability Days | 14,331,480 |
| Average Review Rating | 4.13 |
| Top Host (Sonder NYC) | 155,848 listings |
| Highest Rated Neighbourhood | Chelsea, Staten Island |

- **Office Supplies** dominated room type pricing — Hotel rooms averaged $666/night vs Private rooms at $624
- **Moderate cancellation policy** listings received the most reviews (938,072), suggesting it drives more bookings
- **Manhattan & Queens** had the highest average prices by neighbourhood group (~$629–636)
- **Sonder NYC** had 2x more listings than the second-largest host (Blueground at 76,484)

---

## 🗃️ Data Model

Star schema with 1 fact table and 5 dimension tables, designed and implemented in SQL Server:

```
FACT_RENT (102,058 rows)
├── DIM_HOST          — Host ID, Name, Identity Verified
├── DIM_LOCATION      — Country, Neighbourhood Group, Neighbourhood (244 rows)
├── DIM_LIVING        — Room Name, Room Type, Construction Year (68,572 rows)
├── DIM_CANCELLATION_POLICY — Policy Name (moderate, flexible, strict)
└── DIM_REVIEW_RATING — Rating Number
```

A custom **DateTable** was built in Power BI with DAX columns: `Year`, `Quarter`, `Month_Name`, `YearMonth`, `Index_Column` — enabling full time-intelligence analysis.

---

## 🛠️ Tech Stack

| Tool | Usage |
|---|---|
| SQL Server | Dimensional modelling, ETL, data cleaning |
| Power BI Desktop | Dashboard development, DAX, data modelling |
| DAX | Custom DateTable, KPI measures |
| Excel | Source data |

---

## 📁 Repository Structure

```
├── Project.sql          # Full SQL schema: CREATE, INSERT, data cleaning scripts
├── Rental.pbix          # Power BI report file (3-page dashboard)
└── README.md
```

---

## 🚀 Getting Started

### 1. SQL Server Setup
```sql
-- Run Project.sql in SQL Server Management Studio
-- This will:
-- 1. Clean null lat/long values using neighbourhood averages
-- 2. Create all 5 dimension tables with PKs and FKs
-- 3. Populate dimension tables from raw FACT table
-- 4. Build and populate FACT_RENT with foreign key references
```

### 2. Power BI Setup
- Open `Rental.pbix` in Power BI Desktop
- Update the SQL Server connection string to your local instance
- Refresh data — all relationships and DAX measures are pre-built

### 3. Prerequisites
- SQL Server 2022+
- Power BI Desktop (latest)
- Excel (for source data import)

---

## 📐 SQL Highlights

**Null handling — filling missing coordinates with neighbourhood averages:**
```sql
SELECT neighbourhood, AVG(CAST(lat AS Float)) AS Average_Latitude, 
       AVG(CAST(long AS Float)) AS Average_Longitude 
INTO #TEMP FROM dbo.FACT GROUP BY neighbourhood

UPDATE dbo.FACT SET lat = B.Average_Latitude, long = B.Average_Longitude
FROM dbo.FACT A INNER JOIN #TEMP B ON A.neighbourhood = B.neighbourhood
WHERE A.long IS NULL
```

**Star schema population with multi-key joins:**
```sql
INSERT INTO FACT_RENT
SELECT DISTINCT F.id, H.Host_Info_ID, L.Location_ID, C.Cancellation_ID, 
       LI.Living_ID, R.Rating_ID, F.lat, F.long, F.instant_bookable,
       F.price, F.service_fee, F.minimum_nights, F.number_of_reviews, 
       F.last_review, F.reviews_per_month, F.calculated_host_listings_count,
       F.availability_365
FROM FACT F
LEFT JOIN DIM_HOST H ON F.host_id = H.Host_ID ...
LEFT JOIN DIM_LOCATION L ON F.country = L.Country ...
-- (full joins in Project.sql)
```

---

## 👤 Author

**Abdul Moez Bin Mansoor**
[LinkedIn](https://linkedin.com/in/moez-mansoor) • [GitHub](https://github.com/Moezbot31)

*Built during Data Automation Internship @ Brickclay (Jul–Aug 2024)*
