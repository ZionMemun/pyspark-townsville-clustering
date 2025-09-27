# pyspark-townsville-clustering
# PySpark Townsville – Clustering & Streaming (Spring 2025)

## 📂 Datasets
- **Program Viewing Data** – viewing logs (device id, date/time, program, household).
- **Sub Demographic Data** – household demographics (size, adults, dwelling type, net worth, education, etc.).

## 🧩 Static Analysis
1. **Feature Engineering**  
   - Normalize numeric columns into [0,1] range  
   - One-hot encode categorical features  
   - Assemble a single feature vector per household  

2. **PCA Visualization**  
   - Project features to 2D using PCA (k=2)  
   - Scatter plot households (pink points) to estimate cluster count  

3. **KMeans Clustering**  
   - Cluster households (k=c, seed=3)  
   - Assign cluster IDs + compute distance from centroid  

4. **Subsets per Cluster**  
   - Full subset  
   - Every 3rd household subset  
   - Every 17th household subset  

5. **Cluster’s Viewing Analysis**  
   - Compute **diff rank** = (subset % − global %) per station  
   - Report top 7 stations per subset per cluster  

## 🧩 Streaming Analysis
- Use **Spark Streaming + Kafka** to repeat the cluster’s viewing analysis  
- Focus on **3rds subset** per cluster  
- Output results for ≥ 3 streaming batches  
- Ensure incremental aggregation across batches  

## ⚙️ Tools and Environment
- **Language**: Python 3.9+  
- **Frameworks**: PySpark (MLlib, Streaming)  
- **Platform**: Databricks (Spark 3+)  

