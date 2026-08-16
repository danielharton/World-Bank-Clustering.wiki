# Methodology

## 1. Data Collection
The script `run_clustering_wdi_from_api_fixed.py` makes HTTP requests to `api.worldbank.org`. It fetches indicators for the date window 2018–2022. For each country, the latest non-null observation in that window is retained.

## 2. Data Cleaning & Integration
Countries with missing values across the specified indicators are dropped. The dataset is merged with World Bank country metadata (Income Level and Region) using ISO3 country codes to avoid name mismatches.

## 3. Clustering Approach
We use **Ward's method** for hierarchical clustering.
1. The six indicators are standardized using `StandardScaler` (z-scores).
2. The distance metric used is Euclidean.
3. The number of clusters (k) can be evaluated using the generated Silhouette Score vs. k plot. The default run assigns countries into 4 distinct clusters.

## 4. Reproducibility
The execution timestamp and the exact URLs queried are saved to `provenance_requests.json`, ensuring the data fetching process is fully transparent and reproducible.
