# Gemini RAG Application

A Retrieval-Augmented Generation (RAG) based PDF Question Answering system that allows users to upload PDF documents and ask questions about their content using natural language.

The application combines document processing, semantic search, vector embeddings, and Google's Gemini API to generate context-aware answers grounded in the uploaded documents.

## Features

- Upload PDF documents
- Extract text from PDF files
- Split documents into smaller chunks
- Generate vector embeddings for document chunks
- Store and search embeddings using FAISS
- Retrieve relevant document content using semantic search
- Generate answers using Google Gemini
- Interactive Streamlit web interface
- Natural language question answering over PDF content

## Architecture

```text
PDF Document
     |
     v
PDF Text Extraction
     |
     v
Text Chunking
     |
     v
Embeddings
     |
     v
FAISS Vector Store
     |
     v
Semantic Retrieval
     |
     v
Relevant Context
     |
     v
Google Gemini
     |
     v
Generated Answer