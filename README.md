# Multi-PDF Knowledge Base Chatbot using LangChain and Gemini

## Project Overview

Developed a Retrieval-Augmented Generation (RAG) chatbot that allows users to upload multiple PDF documents and ask questions about their content. The chatbot retrieves relevant information using semantic search and generates context-based answers using Google's Gemini LLM.

The project demonstrates how Large Language Models (LLMs), vector databases, and document retrieval can work together to build an intelligent document question-answering system.

## Technologies Used

- **Python** – Core programming language
- **LangChain** – Document processing and RAG pipeline
- **Google Gemini API** – AI-powered answer generation
- **Hugging Face Sentence Transformers** – Text embeddings
- **FAISS** – Vector storage and similarity search
- **PyPDF** – PDF document loading
- **Google Colab** – Development environment

## Key Features

- Supports uploading multiple PDF documents.
- Extracts and processes PDF text.
- Splits documents into smaller text chunks.
- Generates semantic embeddings using Sentence Transformers.
- Stores embeddings in a FAISS vector database.
- Retrieves the most relevant document content using similarity search.
- Generates answers using Google Gemini through LangChain.
- Provides context-based responses using retrieved document information.
- Handles questions when the required information is unavailable in the uploaded documents.

## Project Workflow

1. **PDF Upload:** Upload multiple PDF documents.
2. **Document Extraction:** Extract text from uploaded PDFs using PyPDF.
3. **Text Chunking:** Split extracted content into smaller chunks using LangChain.
4. **Embedding Generation:** Convert text chunks into numerical embeddings using Hugging Face Sentence Transformers.
5. **Vector Storage:** Store embeddings in a FAISS vector database.
6. **Information Retrieval:** Retrieve the top 3 relevant chunks based on the user's question.
7. **Answer Generation:** Pass the retrieved context and question to Google Gemini.
8. **Response Generation:** Generate answers based on the uploaded documents and provide a fallback response when information is unavailable.

## Testing and Results

Tested the chatbot using two PDF documents:

- Resume PDF
- Sample Employee Handbook PDF

The chatbot successfully demonstrated:

- Retrieving employee leave policy information.
- Identifying technical skills from a resume.
- Responding appropriately when requested information was not available in the uploaded documents.

## How to Run

1. Open the notebook in Google Colab.
2. Install the required Python libraries.
3. Upload your PDF documents.
4. Configure your Gemini API key using Google Colab Secrets with the name `GEMINI_API_KEY`.
5. Run the notebook cells sequentially.
6. Ask questions about the uploaded documents and receive AI-generated answers.

## Learning Outcomes

- Understanding Retrieval-Augmented Generation (RAG).
- Working with LangChain for document processing.
- Generating text embeddings using Hugging Face.
- Building vector search systems using FAISS.
- Integrating Google Gemini API with LangChain.
- Developing document-based question-answering applications.

## Future Enhancements

- Build an interactive chatbot interface using Streamlit.
- Add persistent vector database storage.
- Support additional document formats.
- Improve retrieval accuracy using advanced retrieval techniques.

---

**Project Type:** Generative AI | Large Language Models | Retrieval-Augmented Generation (RAG)
