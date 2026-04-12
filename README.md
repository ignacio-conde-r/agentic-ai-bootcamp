# Agentic AI Bootcamp – Building Production-Ready AI Systems

## Overview

This repository showcases my hands-on work from the **Agentic AI Bootcamp**, where I design and build **end-to-end AI systems using LangChain, LangGraph, and modern LLM infrastructure**.

The focus is not just on models, but on **real-world AI systems**: pipelines that ingest data, reason over it, and deliver actionable outputs.

---

## What I Do in This Project

- Build **Retrieval-Augmented Generation (RAG)** pipelines from scratch  
- Design **AI agents** capable of multi-step reasoning and tool usage  
- Implement **vector databases** for scalable semantic search  
- Transform raw data (PDFs, web, text) into structured, queryable knowledge  
- Optimize **chunking, embeddings, and retrieval strategies**  
- Work with both **cloud APIs (OpenAI)** and **local models (Ollama)**  

---

## End-to-End RAG Pipeline (Core System)

This project implements a full production-style RAG pipeline:
Raw Data → Load → Split → Embed → Store → Retrieve → LLM → Answer


### 1. Data Ingestion
- Sources: PDFs, web pages, text files, JSON
- Tools: LangChain document loaders, BeautifulSoup
- Goal: Convert unstructured data into usable text

### 2. Text Splitting
- Recursive and character-based chunking
- Context-preserving overlap strategies
- Trade-off optimization: chunk size vs retrieval quality

### 3. Embeddings
- OpenAI embeddings (`text-embedding-3-large`)
- Local embeddings via Ollama
- Control over embedding dimensionality (performance vs cost)

### 4. Vector Storage
- FAISS (in-memory, fast prototyping)
- ChromaDB (persistent, production-ready)
- Efficient similarity search over large datasets

### 5. Retrieval Layer
- Retriever abstraction over vector DB
- Semantic search with ranking
- Context injection into LLM prompts

### 6. LLM Reasoning
- Prompt + retrieved context → structured answer
- Foundation for AI agents and decision systems

---

## ⚙️ Key Systems Built

### Semantic Search Engine
- Query → embedding → similarity search → top-k documents
- Used for context-aware answering

### Document QA System
- Ask questions over PDFs / web data
- Retrieval-based answers (not hallucinated)

### Modular AI Pipelines
- Reusable components: loaders, splitters, embeddings, retrievers
- Plug-and-play architecture for scaling

---

## Tech Stack

- **Python**
- **LangChain / LangGraph**
- **OpenAI API**
- **Ollama (local LLMs)**
- **FAISS / ChromaDB**
- **Pydantic (data validation)**
- **BeautifulSoup (web parsing)**

---

## Engineering Impact (What This Demonstrates)

- Ability to build **end-to-end AI systems**, not just models  
- Strong understanding of **LLM limitations (context window, hallucinations)**  
- Practical experience with **vector search and embeddings at scale**  
- Knowledge of **production trade-offs**:
  - latency vs accuracy  
  - cost vs embedding size  
  - chunk size vs retrieval quality  

---

## What I’m Building Toward

This work is part of my path toward becoming a **Forward Deployed AI Engineer**, focusing on:

- AI systems for real-world applications (e.g., logistics, operations)
- Scalable RAG architectures
- Agent-based workflows with decision-making capabilities
- Production-ready ML + LLM pipelines

---

## Why This Matters

Modern AI is shifting from static models to **agentic systems that:**
- Retrieve knowledge dynamically
- Use tools
- Operate across complex workflows

This repository reflects that shift.

---

## Author

**Ignacio Conde**  
MS in Computational Decision Science & Operations Research  
Illinois Institute of Technology  

---

## Next Steps

- Build multi-agent systems with LangGraph  
- Deploy RAG pipelines to production  
- Integrate with real-world business data (logistics, supply chain)  