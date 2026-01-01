# n8n Local RAG AI Workflow

This project demonstrates a fully local Retrieval-Augmented Generation (RAG) system built using n8n, Ollama, and Qdrant.

## Features
- Local LLM inference using Ollama (Llama 3)
- Vector search using Qdrant
- Document ingestion and semantic search
- AI Agent orchestration in n8n
- 100% self-hosted (no cloud APIs)

## Tech Stack
- n8n
- Ollama
- Qdrant
- Docker & Docker Compose

## How It Works
1. Documents are loaded and split into chunks
2. Text is embedded using Ollama embeddings
3. Vectors are stored in Qdrant
4. User questions trigger semantic search
5. AI Agent generates grounded answers

## Usage
1. Import the workflow JSON into n8n
2. Configure Ollama and Qdrant credentials
3. Run the workflow and start chatting

## Author
Prakash Timilsina
