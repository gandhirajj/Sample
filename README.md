RAG Study Bot - Local
This repository contains a local RAG (Retrieval-Augmented Generation) study bot built using LangChain and Hugging Face models. It allows you to query information from your own documents (PDF, DOCX, PPTX, and text files) using a conversational interface.

Features
Document Loading: Load documents in PDF, DOCX, PPTX, and plain text formats.
Text Splitting: Splits documents into smaller chunks for efficient processing.
Vector Store: Creates a vector store using FAISS to store document embeddings.
Sentence Embeddings: Uses the sentence-transformers/all-MiniLM-L6-v2 model for generating document embeddings.
Local LLM: Utilizes a local Hugging Face model (google/flan-t5-base) for generating responses.
Conversational Retrieval Chain: Implements a conversational RAG chain to maintain chat history and provide context-aware answers.
Source Attribution: Provides the source document and snippet for generated answers.
