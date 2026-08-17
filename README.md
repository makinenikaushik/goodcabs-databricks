# GoodCabs Transportation Data Pipeline

A Databricks Lakeflow Spark Declarative Pipeline for processing and analyzing transportation trip data.

## Project Overview

This project implements a medallion architecture (Bronze → Silver → Gold) to process transportation data from S3 into Unity Catalog tables for analytics.

## Architecture

### Data Layers

```
Bronze Layer (Raw Data Ingestion)
  └─ Auto Loader from S3
  
Silver Layer (Cleaned & Transformed)
  └─ Data Quality & Business Rules
  
Gold Layer (Analytics-Ready)
  └─ Fact Tables & City-Specific Views
```

### Pipeline Components

#### 🥉 Bronze Layer
- **city.py**: Raw city dimension data from S3
- **trips.py**: Streaming ingestion of trip data using Auto Loader (355,921 records)

#### 🥈 Silver Layer
- **city.py**: Cleaned city dimension with standardized fields
- **calender.py**: Date dimension with Indian holidays and business calendar
- **trips.py**: Validated trips with CDC (Change Data Capture) capability
  - Tracks data lineage with `bronze_ingest_timestamp` and `silver_processed_timestamp`
  - SCD Type 1 updates using `APPLY CHANGES INTO`

#### 🥇 Gold Layer
- **trips-gold.sql**: Main fact table joining trips, cities, and calendar
- **City-specific views**: Pre-aggregated views for 10 cities
  - Chandigarh, Jaipur, Indore, Kochi, Mysore
  - Surat, Visakhapatnam, Coimbatore, Vadodara, Lucknow

## Data Sources

- **S3 Bucket**: `s3://goodcabs-mk7/data store/`
- **Unity Catalog External Location**: `goodcabs-databricks`
- **Unity Catalog Schema**: `transportation.bronze`, `transportation.silver`, `transportation.gold`

## Key Features

✅ **Serverless Pipeline**: Runs on Databricks serverless compute  
✅ **Auto Loader**: Incremental data ingestion from S3  
✅ **CDC Support**: Automatic upserts with deduplication  
✅ **Data Quality**: Validation with expectations  
✅ **Timestamp Tracking**: Full data lineage from source to gold  
✅ **Materialized Views**: Optimized query performance  

## Data Model

### Fact Table Columns
- Trip details: `id`, `business_date`, `distance_kms`, `sales_amt`
- Ratings: `passenger_rating`, `driver_rating`
- Dimensions: `city_id`, `city_name`, `passenger_category`
- Calendar: `month`, `day_of_week`, `quarter`, `is_weekend`, `national_holiday`
- Lineage: `bronze_ingest_timestamp`, `silver_processed_timestamp`

## Pipeline Configuration

```python
Pipeline ID: 5358314d-534c-485c-94a4-2e8cfea96981
Mode: Serverless
Target: transportation
Storage: Unity Catalog Managed
```

## How to Run

1. **Configure External Location** in Unity Catalog pointing to S3 bucket
2. **Create Pipeline** in Databricks using the files in this repo
3. **Set Pipeline Settings**:
   - Target catalog: `transportation`
   - Serverless: Enabled
   - Development mode: Enabled (for testing)
4. **Run Pipeline Update** to process all data layers

## Query Examples

```sql
-- Total trips by city
SELECT city_name, COUNT(*) as trip_count, SUM(sales_amt) as total_revenue
FROM transportation.gold.fact_trips
GROUP BY city_name
ORDER BY total_revenue DESC;

-- Weekend vs Weekday performance
SELECT is_weekend, 
       COUNT(*) as trips,
       AVG(distance_kms) as avg_distance,
       AVG(sales_amt) as avg_revenue
FROM transportation.gold.fact_trips
GROUP BY is_weekend;

-- Monthly trends
SELECT month_year, 
       COUNT(*) as trips,
       SUM(sales_amt) as revenue
FROM transportation.gold.fact_trips
GROUP BY month_year
ORDER BY month_year;
```

## Technologies

- **Databricks**: Lakeflow Spark Declarative Pipelines
- **Unity Catalog**: Data governance and management
- **Delta Lake**: ACID transactions and time travel
- **Auto Loader**: Incremental data ingestion
- **Apache Spark**: Distributed data processing

## Author

Kaushik Makineni  
Email: makinenikaushik5@gmail.com

## Dashboard

### GoodCabs Performance Dashboard

An interactive AI/BI dashboard with 13 visualizations tracking key transportation metrics.

**Location**: `dashboards/GoodCabs_Performance_Dashboard.lvdash.json`

#### Dashboard Features

**📊 KPI Counters** (6 metrics):
- Total Trips (355,921)
- Total Revenue
- Avg Trip Value
- Avg Passenger Rating
- Avg Driver Rating
- Total Distance Traveled
- Avg Trip Distance

**📈 Trend Analysis**:
- Revenue Trend (monthly line chart)
- Trips Over Time (monthly line chart)

**🏙️ City Analytics**:
- Revenue by City (bar chart)
- Performance by City (detailed table with trips, revenue, ratings)

**👥 Passenger Insights**:
- Trips by Passenger Category (new vs repeated)
- Weekend vs Weekday Revenue comparison

#### Data Source
- **Dataset**: `transportation.gold.fact_trips`
- **Metric View**: `goodcabs_metrics` with 7 dimensions and 7 measures

#### How to Import Dashboard

1. In Databricks, go to **SQL** → **Dashboards**
2. Click **Import**
3. Upload `dashboards/GoodCabs_Performance_Dashboard.lvdash.json`
4. Ensure Unity Catalog table `transportation.gold.fact_trips` exists
5. Refresh to view live data

