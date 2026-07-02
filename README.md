# 🏥 Smart Patient Monitor: Real-Time Big Data Healthcare System
Smart system designed to analyze clinical data and predict patient deterioration using **simulated real-time data streams**.
Built as a collaborative academic project, it processes large-scale streaming data to assist healthcare providers with early warning signs. *(Full academic details are in the 'report).*

## 🛠️ Tech Stack
* **Processing & Storage:** Apache Spark, PySpark, Apache Parquet
* **Machine Learning:** XGBoost, Scikit-learn (`GroupShuffleSplit`)
* **Visualization:** Streamlit (Embedded Dashboard), Cloudflare Tunnel
* **Environment:** Google Colab, Python

## 📊 Key Achievements
* **Scale:** Processed **417,866 patient records** efficiently using Spark.
* **Optimization:** Adjusted the classification threshold to maximize the F1-score (balancing precision/recall for healthcare safety).
* **Live Streaming:** Simulated real-time hospital data streams at **50 records/sec**.
* **Insights:** Identified that *Elderly* and *Emergency admission* patients hold the highest risk of sudden deterioration.

## 🚀 How to Run (via Google Colab)
1. Upload the main `.ipynb` file to **Google Colab**.
2. Run all cells sequentially to execute data processing, training, and the data stream.
3. Run the **Streamlit cell** to generate a Cloudflare Tunnel URL.
4. Click the link to open the live interactive dashboard in your browser.
