# 🚗 Uber Data Engineering Streaming Project

> An end-to-end Data Engineering pipeline built to process real-time and historical ride data using **Databricks, Azure Data Factory, Azure Event Hubs, PySpark, Spark Structured Streaming**, and **Spark Declarative Pipelines**.

---

## 🏗️ Architecture Breakdown

Below is a step-by-step breakdown of the data flow, moving from front-end user interactions all the way to curated, business-ready analytics tables.

<div align="center">
  <img width="2940" height="1912" alt="Overall Architecture" src="https://github.com/user-attachments/assets/16668624-511f-45d9-9b2d-11aed5d8a06b" />
</div>

### 1. Web Application to Azure Event Hub
<img width="1591" height="1621" alt="Web App to Event Hub" src="https://github.com/user-attachments/assets/54bbfc27-a405-4e98-88e9-7738b275d5b5" />

A web application captures user “book ride” actions and sends them to an **Azure Function**. The function publishes these as events into **Azure Event Hub** using secure keys, effectively turning front-end interactions into scalable, cloud-native event streams that downstream consumers can process independently.

### 2. Azure Event Hub – Pub/Sub & Producer–Consumer
<img width="1470" height="1023" alt="Event Hub Pub/Sub" src="https://github.com/user-attachments/assets/6b03ff33-c443-4103-9864-b41da730ae44" />

Azure Event Hub implements the **pub/sub** and **producer–consumer** patterns for ride events. The web app acts as a *producer* (publishing Event1, Event2, etc.) into the Event Hub with a defined retention/expiry window. **Databricks** acts as a *consumer*, reading and processing these events without being tightly coupled to the producing application.

### 3. Azure Data Factory to Data Lake
<img width="1470" height="1023" alt="ADF to Data Lake" src="https://github.com/user-attachments/assets/ac23ddf6-8261-4b1d-9ae7-aa4299960b37" />

**Azure Data Factory (ADF)** orchestrates ingestion pipelines that pull data or configuration files from GitHub and land them in **ADLS Gen2**. This establishes the raw/Bronze storage layer in the data lake, acting as the single source of truth for Databricks jobs that subsequently build the Silver and Gold layers.

### 4. Ingestion into Databricks – Events and Files
<img width="1564" height="1631" alt="Databricks Ingestion" src="https://github.com/user-attachments/assets/d46b46e4-82c6-489b-aea6-b42ba5e720ab" />

The project utilizes two main ingestion paths into Databricks:
* **Real-time events:** Read directly from Azure Event Hub for streaming analytics.
* **Batch data:** Loaded from ADLS Gen2. 
This dual-path approach ensures that historical files and live streams can be processed simultaneously within the same platform.

### 5. Silver Layer – Unifying Batch and Streaming
<img width="1830" height="1522" alt="Silver Layer" src="https://github.com/user-attachments/assets/dcfd9658-0df0-47a1-b30e-abe7e9b3b8f4" />

The **Silver layer** curates and combines historical (initial load) and real-time (stream) data. Both inputs are unified into a single streaming table and then joined—using **Jinja-driven logic**—to produce a curated One Big Table (OBT). This feeds the Gold layer, ensuring analysts have access to both past and live ride data.

### 6. Gold Layer – Star Schema and OBT
<img width="2242" height="1264" alt="Gold Layer" src="https://github.com/user-attachments/assets/e78002a8-863d-4b12-a9fb-428851c282cb" />

The **Gold layer** delivers business-ready data modeled as a **Star Schema**, featuring a central Fact table joined to Location, Payment, Booking, Passenger, and Vehicle dimensions. An additional **One Big Table (OBT)** is built on top of this schema to simplify analytics and dashboard queries by denormalizing the most heavily used attributes.

---

## 🛠️ Tech Stack

* **Ingestion & Messaging:** Azure Event Hubs *(pub/sub, producer–consumer patterns)*
* **Orchestration:** Azure Data Factory *(metadata-driven pipelines from GitHub to ADLS Gen2)*
* **Storage:** Azure Data Lake Storage Gen2 *(raw/bronze data lake storage)*
* **Compute & Processing:** Azure Databricks *(PySpark, Spark Structured Streaming, Declarative Pipelines)*
* **Architecture & Modeling:** Medallion Architecture *(Bronze, Silver, Gold)*, Star Schema, One Big Table (OBT)
* **Transformations:** Jinja-driven logic and metadata-driven pipelines

---

## 🧠 Key Skills Acquired

* **Event-Driven Architecture:** Designed highly scalable systems using Azure Event Hubs with robust pub/sub and producer-consumer patterns.
* **Pipeline Orchestration:** Built metadata-driven ingestion and transformation pipelines leveraging Azure Data Factory and Databricks.
* **Medallion Architecture:** Successfully implemented Bronze, Silver, and Gold data layers handling both streaming and batch data workloads.
* **Unified Streaming & Batch:** Developed PySpark Structured Streaming jobs to seamlessly merge initial historical loads with real-time events into curated OBTs.
* **Advanced Data Modeling:** Modeled analytical data using Star Schemas, Fact/Dimension tables, and Slowly Changing Dimensions (SCD) optimized for downstream BI tools.
