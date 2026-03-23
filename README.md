# Deep-Insight: Advanced Research Paper Parser & Vector Intelligence Engine

## Project Overview
Deep-Insight is a high-performance system designed to tackle the structural complexity of scientific research papers. Unlike standard text parsers, this engine is built to "understand" document anatomy—including multi-column layouts, nested tables, and figure-referenced text. 

Through extensive **Research on Research Papers**, we developed a pipeline that doesn't just read text but decomposes document intelligence into a searchable vector space. This project also integrates concepts from **ROS (Robot Operating System)** for modular data handling and systematic pipeline execution.

---

## The Core Mission: Semantic Chunking & Vector Storage
The fundamental goal of this project is to solve the "context loss" problem in AI document retrieval. We achieve this through two primary pillars:

1. **Strategic Chunking:** Breaking down massive PDF/Image documents into semantically whole units.
2. **Vector Database Storage:** Transforming those units into mathematical vectors for instant, meaning-based retrieval.

---

## Technical Architecture & Workflow

### 1. High-Fidelity Layout Analysis
Scientific papers are notoriously difficult for standard OCR. We utilize **Unstructured.io** with a **High-Resolution strategy** to detect:
* **Multi-column text flows**
* **Complex Data Tables**
* **Figure Captions and Titles**

### 2. Semantic Embedding & ROS Logic
Following the modular philosophy of **ROS**, each document segment is treated as a discrete data packet. These packets are passed through a **Sentence-Transformer (all-MiniLM-L6-v2)** to generate **384-dimensional vector embeddings**.

### 3. Overlapping Recursive Chunking
To prevent information from being "cut off" at the edges of a chunk, we implemented a **600-character window with a 120-character overlap**. This ensures that technical terminology and contextual relationships are preserved across the database.

### 4. Vector Database (ChromaDB)
All processed data is stored in **ChromaDB**. This allows the system to perform **Similarity Search**, finding relevant research data based on the "intent" of a query rather than just matching keywords.

---

## Technical Stack
* **Core Framework:** LangChain
* **Layout Analysis:** Unstructured.io
* **Vector Database:** ChromaDB
* **Data Handling:** ROS-inspired modular pipeline
* **Embeddings:** HuggingFace Sentence-Transformers
* **OCR Engine:** Tesseract OCR

---

## Dataset & Training Files
This repository includes a comprehensive set of research documents used for the inference and training of the retrieval system. 
* All **Reference Images** and **GP Dataset Files** used for system validation have been uploaded.
* The system is optimized to handle the specific scientific notation and formatting found within these uploaded research files.

---

## Why This Approach?
Most document systems fail at tables and figure captions. By combining **Recursive Chunking** with **Metadata-rich Vector Storage**, this system can pinpoint specific data points (like methodology details or specific filter parameters) that are typically lost in standard text processing.
