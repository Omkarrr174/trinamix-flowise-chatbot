# SCM Assistant – Supply Chain RAG Chatbot

## Public Chatbot URL

```text
https://cloud.flowiseai.com/chatbot/f6dac3c6-9560-4c82-9cf3-30605fc9b272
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
| Embedding Model  | HuggingFace Embeddings               |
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

---


# ChatFlow :
<img width="1467" height="910" alt="image" src="https://github.com/user-attachments/assets/f833945c-d6db-4805-b427-e70da4d5deca" />

# Document Store Files :
<img width="1648" height="578" alt="image" src="https://github.com/user-attachments/assets/b057b450-54b7-482b-b59c-e8ea00c8032f" />

# Document Store Configurations :
<img width="1598" height="911" alt="image" src="https://github.com/user-attachments/assets/d8c3dd5a-192b-4af6-abe1-0d2cf8b29040" />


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
Retrieval Configuration Analysis

K = 20
The retriever returns the 20 most relevant chunks from the vector database.

Observations

Policy-related questions were answered accurately because the required information existed within a few policy chunks. However, analytical questions requiring visibility across many suppliers were often incomplete.

K = 100
The retriever returns the 100 most relevant chunks.

Observations

The chatbot retrieved significantly more supplier records and generated more detailed responses. However, aggregation-based questions still produced different results from the expected answers because calculations were performed only on retrieved chunks rather than the complete dataset.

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

The policy retrieval component worked correctly and disruption-response logic was applied appropriately. However, only a subset of affected suppliers was retrieved, preventing generation of the complete supplier list.
Result Quality: Good policy understanding with incomplete dataset coverage.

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

The model performed spend aggregation correctly using available records. However, the calculation was executed on retrieved samples rather than the complete dataset. This caused the regional totals to differ significantly from the expected values.
Result Quality: Correct calculation methodology with incomplete source data.

---

## Question 4

### Which suppliers are on Supplier Watch List (SWL) status and what does it restrict?

### Expected

* 11 suppliers
* Compliance Score < 60
* Restriction:

  * New PO issuance limited to 20% of prior quarter volume

### Retrieved

* The chatbot correctly explained the policy restriction but failed to identify all qualifying suppliers.

### Status

❌ Partially Matched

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


RAG is highly effective when questions require retrieval of specific information from documents.

Examples:
What is the Tier-2 defect threshold?
What response level applies to active disruptions?

In these cases the answer already exists in the document. The retriever only needs to locate the relevant chunk. No complex calculations are required.


RAG is less effective when questions require analysis across an entire dataset.

Examples:
Which region has the highest total spend?
Which product category has the highest average defect rate?

These questions require SUM operations, GROUP BY operations. Traditional RAG retrieves only the most relevant chunks and therefore may not have visibility into the entire dataset during response generation.



---

# Future Improvement

## Integrate a DataFrame / SQL Agent

* A hybrid architecture combining RAG and structured analytics would significantly improve performance.

Proposed Architecture:

PDF Policy
→ RAG Retriever

CSV Dataset
→ SQL Agent / DataFrame Agent

Combined Output
→ Gemini 2.5 Flash

This approach would allow:

Accurate policy retrieval from PDF documents.
Full-dataset aggregation across all purchase orders.
Reliable supplier qualification analysis.
Correct regional spend calculations.
Improved scalability for large enterprise datasets.
