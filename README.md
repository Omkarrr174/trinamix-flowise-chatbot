# SCM Assistant – Supply Chain RAG Chatbot

## Public Chatbot URL

```text
https://cloud.flowiseai.com/canvas/f6dac3c6-9560-4c82-9cf3-30605fc9b272
```

---

# Overview

SCM Assistant is a Retrieval-Augmented Generation (RAG) chatbot built using Flowise Cloud. The chatbot answers supplier governance, compliance, disruption management, procurement, and supply chain related questions using a supplier performance dataset (CSV) and a governance policy document (PDF).

---

# Technology Stack

| Component        | Technology                           |
| ---------------- | ------------------------------------ |
| Framework        | Flowise Cloud                        |
| LLM              | Gemini 2.5 Flash                     |
| Embedding Model  | Gemini Embedding 001                 |
| Vector Database  | Pinecone                             |
| Retrieval Method | RAG (Retrieval-Augmented Generation) |
| Data Sources     | CSV + PDF                            |


---

# Architecture

```text
CSV Dataset
            \
             → Embeddings → Pinecone → Retriever
            /
PDF Policy

Retriever + Gemini 2.5 Flash
            ↓
      SCM Assistant
```
<img width="1467" height="910" alt="image" src="https://github.com/user-attachments/assets/f833945c-d6db-4805-b427-e70da4d5deca" />
<img width="1648" height="578" alt="image" src="https://github.com/user-attachments/assets/b057b450-54b7-482b-b59c-e8ea00c8032f" />


---

# Chunking Experiments

## Configuration 1

| Parameter     | Value                             |
| ------------- | --------------------------------- |
| Splitter      | Recursive Character Text Splitter |
| Chunk Size    | 1000                              |
| Chunk Overlap | 200                               |

### Results

* PDF Chunks: 19
* Better retrieval of policy sections
* Moderate retrieval accuracy

---

## Configuration 2

| Parameter     | Value               |
| ------------- | ------------------- |
| Splitter      | Token Text Splitter |
| Chunk Size    | 500                 |
| Chunk Overlap | 100                 |

### Results

* More granular supplier-level retrieval
* Improved retrieval for supplier-specific questions
* Increased number of chunks

---

# Validation Results

## Question 1

### Which Tier-3 suppliers have an active disruption flag, and what response level applies per policy?

### Expected

* 11 Tier-3 suppliers identified
* High Risk with active disruption flag
* Level 3 Activate response
* CPO escalation and alternate supplier allocation

### Retrieved

* Bohai Electronics
* Maghreb Castworks
* Retrieved only partial supplier list
* Level 2 and Level 3 responses identified

### Status

❌ Partial Match

---

## Question 2

### Which suppliers qualify for the annual Volume Rebate Program and how many are there?

### Expected

* 19 suppliers qualify
* Criteria:

  * Tier-1
  * OTD ≥ 93%
  * Defect Rate < 0.5%
  * Sustainability Score ≥ 85

### Retrieved

* No qualifying suppliers identified
* Returned result: 0 suppliers

### Status

❌ Not Matched

---

## Question 3

### Which region has the highest total PO value, and does it breach the concentration limit?

### Expected

* EMEA
* $193,987,179.91
* 48.5% of total spend
* Breaches concentration limit

### Retrieved

* APAC
* Approx. $9.8M
* 69.79% of retrieved spend
* Breaches concentration limit

### Status

❌ Not Matched

---

## Question 4

### Which suppliers are on Supplier Watch List (SWL) status and what does it restrict?

### Expected

* 11 suppliers
* Compliance Score < 60
* Restriction:

  * New PO issuance limited to 20% of prior quarter volume

### Retrieved

* No suppliers identified from retrieved context

### Status

❌ Not Matched

---

## Question 5

### Which product category has the highest average defect rate and does it exceed the Tier-2 limit?

### Expected

* Mechanical Components
* Average Defect Rate: 2.12%
* Below Tier-2 threshold (2.50%)

### Retrieved

* Packaging Materials
* Average Defect Rate: 0.933%
* Below threshold

### Status

❌ Not Matched

---

# Analysis

The chatbot successfully retrieves policy information and supplier-specific records from the uploaded documents. However, several evaluation questions require aggregation across all 2,000 purchase orders and 116 suppliers.

Examples include:

* Highest regional spend
* Supplier qualification counts
* Watch list identification
* Average defect rate calculations

Traditional RAG retrieves only a subset of the most relevant chunks and therefore may not have visibility into the complete dataset during response generation.

---

# Future Improvement

## Integrate a DataFrame / SQL Agent

Instead of relying solely on RAG retrieval, a DataFrame Agent or SQL Agent can be integrated to perform analytical operations across the complete dataset.

Benefits:

* Full dataset visibility
* Accurate aggregations
* Better counting and ranking operations
* Improved supplier analytics
