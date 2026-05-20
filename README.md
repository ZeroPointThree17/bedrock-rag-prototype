# Bedrock Knowledge Base RAG Prototype

Prototype Retrieval-Augmented Generation (RAG) workflow using AWS Bedrock Knowledge Bases, Amazon Nova Pro v1.0, and Bedrock Agent Runtime APIs from SageMaker JupyterLab.

This project demonstrates:
- Managed RAG architecture
- Bedrock Knowledge Bases
- Grounded response generation
- Semantic retrieval
- Citation inspection
- PDF knowledge ingestion
- AWS-native AI workflows

---

# Architecture

```text
PDF Knowledge Document
        ↓
AWS Bedrock Knowledge Base
        ↓
Vector Embeddings + Semantic Retrieval
        ↓
Amazon Nova Pro v1.0
        ↓
Grounded Response Generation
        ↓
SageMaker JupyterLab Notebook