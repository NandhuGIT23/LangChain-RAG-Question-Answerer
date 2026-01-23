# RAG Question Answerer with LangChain

A Retrieval-Augmented Generation (RAG) system built with LangChain that provides an intelligent question-answering interface for Insurellm company information. This application allows users to query a knowledge base containing contracts, employee information, and product details through a conversational interface.

## 🎯 Project Overview

This project implements a RAG (Retrieval-Augmented Generation) system that:

- **Ingests documents** from a knowledge base into a vector database
- **Retrieves relevant context** using semantic search when users ask questions
- **Generates accurate answers** by combining retrieved context with an LLM (Large Language Model)
- **Provides an interactive UI** using Gradio for seamless question-answering

The system uses:
- **LangChain** for orchestrating the RAG pipeline
- **ChromaDB** as the vector database for storing document embeddings
- **HuggingFace Embeddings** (all-MiniLM-L6-v2) for generating document embeddings
- **OpenAI GPT-4.1-nano** for generating answers
- **Gradio** for the web-based user interface

## 📁 Project Structure

```
RAG-question-answerer-langchain/
├── app.py                 # Main Gradio application
├── ingest.py              # Document ingestion script
├── answer.py              # RAG question-answering logic
├── pyproject.toml         # Project dependencies
├── knowledge-base/        # Source documents directory
│   ├── contracts/        # Contract documents
│   ├── employees/        # Employee information
│   └── products/         # Product documentation
└── vector_db/            # ChromaDB vector database (created after ingestion)
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- [uv](https://github.com/astral-sh/uv) package manager
- OpenAI API key (set in `.env` file)

### Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd RAG-question-answerer-langchain
   ```

2. **Set up environment variables:**
   Create a `.env` file in the project root with your OpenAI API key:
   ```
   OPENAI_API_KEY=your_openai_api_key_here
   ```

3. **Install dependencies:**
   Dependencies are managed through `uv` and defined in `pyproject.toml`. The project will automatically install them when you run the scripts.

### Running the Application

#### Step 1: Ingest Documents into Knowledge Base

First, you need to process and ingest documents from the `knowledge-base` directory into the vector database:

```bash
uv run ingest.py
```

This script will:
- Load all markdown (`.md`) files from subdirectories in `knowledge-base/`
- Split documents into chunks (500 characters with 200 character overlap)
- Generate embeddings using HuggingFace's all-MiniLM-L6-v2 model
- Store the embeddings in ChromaDB at `vector_db/`

**Note:** If a vector database already exists, it will be deleted and recreated during ingestion.

#### Step 2: Launch the Application

Once ingestion is complete, start the Gradio web interface:

```bash
uv run app.py
```

The application will:
- Launch a web interface (typically at `http://127.0.0.1:7860`)
- Open automatically in your default browser
- Display a chat interface where you can ask questions about Insurellm

## 💬 Usage

1. **Ask Questions:** Type your question in the text box and press Enter
2. **View Answers:** The chatbot will respond with answers based on the knowledge base
3. **See Context:** The right panel shows the retrieved context documents used to generate the answer
4. **Conversation History:** The chat maintains conversation context for follow-up questions

### Example Questions

- "What is Bizllm?"
- "Tell me about Alex Chen"
- "What are the details of the contract with Advantage Medical Coverage?"

## 🔧 Configuration

### Model Settings

You can modify the following in `answer.py`:
- `MODEL`: The OpenAI model to use (default: "gpt-4.1-nano")
- `RETRIEVAL_K`: Number of document chunks to retrieve (default: 10)

### Embedding Settings

In `ingest.py`:
- `chunk_size`: Size of document chunks (default: 500)
- `chunk_overlap`: Overlap between chunks (default: 200)
- Embedding model: Currently using HuggingFace's "all-MiniLM-L6-v2"

### Knowledge Base

Add your documents to the `knowledge-base` directory:
- Place markdown (`.md`) files in appropriate subdirectories
- The system will automatically categorize them based on folder names
- Re-run `ingest.py` after adding new documents

## 📦 Dependencies

Key dependencies (see `pyproject.toml` for complete list):
- `gradio>=5.47.2,<6.0` - Web UI framework
- `langchain-openai>=0.1.0` - OpenAI integration
- `langchain-chroma>=0.1.0` - ChromaDB integration
- `langchain-huggingface>=0.0.1` - HuggingFace embeddings
- `langchain-community>=0.0.20` - Community integrations
- `langchain-text-splitters>=0.0.1` - Text splitting utilities
- `sentence-transformers>=2.2.0` - Embedding models

## 🔍 How It Works

1. **Document Ingestion (`ingest.py`):**
   - Loads documents from `knowledge-base/` directory
   - Splits documents into smaller chunks
   - Generates embeddings for each chunk
   - Stores embeddings in ChromaDB vector database

2. **Question Answering (`answer.py`):**
   - Takes user question and conversation history
   - Retrieves relevant document chunks using semantic search
   - Formats context and question for the LLM
   - Generates answer using OpenAI's GPT model
   - Returns answer and retrieved context

3. **User Interface (`app.py`):**
   - Provides Gradio-based chat interface
   - Displays conversation and retrieved context
   - Handles user input and displays responses

## 📝 Notes

- The vector database (`vector_db/`) is created locally and persists between runs
- You must re-run `ingest.py` after adding or modifying documents in `knowledge-base/`
- The system uses conversation history to provide context-aware answers
- Empty documents and chunks are automatically filtered during ingestion

## 🤝 Contributing

Feel free to submit issues or pull requests to improve this project.

## 📄 License

This project is open source and available for use and modification.
