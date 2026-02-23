# Real-Time Fraud Detection with Spark and Kafka

## Project Overview
This project is a Proof of Concept (PoC) demonstrating a real-time fraud detection pipeline. It leverages **Databricks**, **Apache Spark**, and **Confluent Cloud (Kafka)** to process streaming transaction data and identify potential fraudulent activities using a Machine Learning model.

### Key Characteristics:
- **Notebook 1** is provided for **reference only**. The full dataset used for training is not included due to its large size (150 MB).
- A basic, **pre-trained model** (`model/fraud_model_rf.zip`) is included to allow immediate testing of the pipeline.
- The project demonstrates a workaround for **Databricks Free Edition** limitations regarding external Maven dependencies by using a two-step consumption process (Python client -> Spark processing).

---

## Tech Stack
- **Platform:** Databricks (SQL Warehouse 4.1.0)
- **Runtime:** Python 3.12.3
- **Data Processing:** Apache Spark (PySpark), Pandas
- **Streaming:** Confluent Cloud (Kafka)
- **Storage:** Delta Lake
- **Machine Learning:** Spark MLlib (Random Forest Classifier)
- **Libraries:** `confluent-kafka`

---

## Directory Structure
```text
/
├── notebook1_model.ipynb     # Model training logic (Reference only)
├── notebook2_producer.ipynb  # Kafka Producer (Sends data to Confluent Cloud)
├── notebook3_consumer.ipynb  # Kafka Consumer & ML Inference (Saves to Delta)
├── test.png                  # Sample output visualization
├── data/
│   ├── creditcard_test.csv    # Sample test data for the producer
│   └── data_source.txt       # Information about data origin
├── env/
│   ├── db_runtime_info.txt   # Databricks environment details
│   └── requirements.txt      # Python dependencies
└── model/
    └── fraud_model_rf.zip    # Pre-trained Random Forest model
```

---

## Setup & Execution

### 1. Confluent Cloud Configuration
To run this project, you must configure your own **Confluent Cloud** cluster:
1. Create a Kafka cluster and a topic (e.g., `fraud_detection`).
2. Generate an **API Key** and **Secret**.
3. Obtain the **Bootstrap Server** address.
4. Update the credentials in `notebook2_producer.ipynb` and `notebook3_consumer.ipynb`:
   ```python
   key = 'YOUR_CONFLUENT_KEY'
   secret = 'YOUR_CONFLUENT_SECRET'
   bootstrap = 'YOUR_BOOTSTRAP_SERVER'
   topic_name = 'YOUR_TOPIC_NAME'
   ```

### 2. Environment (Databricks)
As per `env/db_runtime_info.txt`, the following environment was used:
- **Execution engine:** Databricks SQL Warehouse
- **SQL engine version:** 4.1.0
- **Python version:** 3.12.3

Ensure you install the required library in your Databricks cluster:
```python
%pip install confluent-kafka
```

### 3. Running the Pipeline
1. **Data Preparation:** Upload `data/creditcard_test.csv` to your Databricks Workspace/Volumes.
2. **Model Loading:** Unzip and load `model/fraud_model_rf.zip` into your environment.
3. **Producer:** Run `notebook2_producer.ipynb`. It reads the CSV data and streams it to Kafka.
4. **Consumer:** Run `notebook3_consumer.ipynb`. 
   - It consumes the stream using the `confluent-kafka` Python client.
   - It applies the pre-trained Random Forest model to the incoming data.
   - Full results are saved to a **Delta Table** for further analysis.

---

## Example Results
The following image demonstrates the output batch of the "real-time" processing and fraud detection classification:

![Test output](test.png)

---

## Implementation Notes
Due to Maven dependency constraints in the Databricks Community/Free Edition, the consumer logic follows a two-stage approach:
1. Fetching raw data from Confluent Cloud via a dedicated Python client.
2. Processing the micro-batches (10 rows) with Spark ML for inference and persisting the data in Delta format.
