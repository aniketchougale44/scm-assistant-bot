# SCM Assistant - Supply Chain Management Chatbot

## Project Overview

SCM Assistant is a Retrieval-Augmented Generation (RAG) chatbot built using Flowise Cloud and OpenAI GPT-5.5.

The chatbot answers supplier governance, compliance, audit, certification, and risk-management questions using information retrieved from the Supply Chain Governance Policy document.

---

## Architecture

PDF File
↓
Recursive Character Text Splitter
↓
OpenAI Embeddings
↓
In-Memory Vector Store
↓
Conversational Retrieval QA Chain
↓
GPT-5.5

---

## Technology Stack

- Flowise Cloud
- OpenAI GPT-5.5
- text-embedding-3-small
- In-Memory Vector Store
- Conversational Retrieval QA Chain

---

## Model Configuration

### LLM

GPT-5.5

### Embedding Model

text-embedding-3-small

### Vector Store

In-Memory Vector Store

---

## Chunking Strategy

### Configuration 1

- Chunk Size: 1000
- Chunk Overlap: 200

### Configuration 2

- Chunk Size: 500
- Chunk Overlap: 100

Configuration 1 provided better retrieval quality and was selected for the final chatbot.

---

## Public Chatbot URL

Paste your Flowise public chatbot URL here.

Example:

https://cloud.flowiseai.com/chatbot/xxxxxxxx

---

## Sample Questions

1. What is the minimum compliance score for Tier-1 suppliers?

2. What certifications are required for Electronic Component suppliers?

3. What is the audit frequency for Tier-2 suppliers?

4. What happens when a supplier compliance score falls below 60?

---

## Screenshots

See the screenshots folder.

---

## Future Improvements

- CSV/Pandas Analytics Agent
- Tool Routing Architecture
- Multi-document Retrieval
- Source Citations
- Supplier Performance Dashboard

---

## Author

Aniket Chougale