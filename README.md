# Messages RAG Pipeline

A Retrieval-Augmented Generation (RAG) pipeline that ingests message data, stores it in a vector database, and provides a question-answering service based on those messages.

## Project Overview

This project processes a collection of user messages, converts them into a searchable format using embeddings, and allows users to ask questions about this data. The system retrieves relevant message chunks and uses a Large Language Model (LLM) to generate answers based on the retrieved context.

## Key Components & What You've Done

1.  **Data Ingestion (`rag/ingest.py`):**
    *   Loads JSON message files from the `messages/` directory.
    *   Processes messages into chunks of 5 consecutive messages for better context.
    *   Uses the `all-MiniLM-L6-v2` sentence transformer model to generate embeddings for these chunks.
    *   Stores the text chunks, their embeddings, and metadata (user info, timestamps, original message IDs) in a ChromaDB vector store located in `vectore_store/`.

2.  **Vector Database:**
    *   Utilizes ChromaDB for persistent storage of message embeddings and associated metadata.
    *   The vector store is located in the `vectore_store/` directory.

3.  **Querying & Search:**
    *   **Command-line Search (`rag/query.py`):** Allows direct semantic searching of the ingested messages. A user can input a query, and it will return the top_k most relevant message chunks with scores.
    *   **Local Test Script (`rag/local_test.py`):** A script to test the RAG pipeline locally. It takes a question, retrieves relevant context from the vector store, formulates a prompt, and sends it to an LLM (OpenRouter's `openai/gpt-oss-20b:free`) to get an answer. It prints the retrieved context, the prompt sent to the LLM, and the final answer.

4.  **API Service (`rag/serve.py`):**
    *   Provides a FastAPI-based web API with an `/ask` endpoint.
    *   Accepts POST requests with a `question` and an optional `top_k` parameter.
    *   Performs semantic search similar to `rag/query.py`.
    *   Uses the retrieved context and the user's question to generate an answer using the same OpenRouter LLM.
    *   Requires `OPENROUTER_API_KEY` to be set in the `.env` file.

5.  **Dependencies & Environment:**
    *   Manages dependencies via `pyproject.toml` and `requirements.txt` (including `chromadb`, `sentence-transformers`, `fastapi`, `langchain-openai`, `uvicorn`, etc.).
    *   Uses a `.env` file for API keys (e.g., `OPENROUTER_API_KEY`, `GEMINI_API_KEY`).

6.  **Data:**
    *   Message data is stored in JSON files within the `messages/` directory (e.g., `messages_0.json`, `messages_100.json`, etc.).
    *   Each message contains `id`, `user_id`, `user_name`, `timestamp`, and `message`.

## How to Run

1.  **Ingest Data:**
    ```bash
    python rag/ingest.py
    ```
    This will load messages, create chunks, generate embeddings, and store them in ChromaDB.

2.  **Start API Service:**
    ```bash
    python rag/serve.py
    ```
    The API will be available at `http://localhost:8000`. You can access the interactive documentation at `http://localhost:8000/docs`.

3.  **Test API (example using curl):**
    ```bash
    curl -X POST "http://localhost:8000/ask" -H "Content-Type: application/json" -d '{"question": "What does Fatima want?", "top_k": 5}'
    ```

4.  **Run Local Test:**
    ```bash
    python rag/local_test.py
    ```
    This will run a predefined test query ("What does Fatima want?") and print the process and results.

5.  **Direct Query (Command-line):**
    ```bash
    python rag/query.py
    ```
    You will be prompted to enter your search query.

## Project Structure

```
.
├── .env                  # Environment variables (API keys)
├── main.py               # Basic entry point (prints hello message)
├── pyproject.toml        # Project dependencies and metadata
├── requirements.txt      # List of Python dependencies
├── README.md             # This file
├── data/
│   └── vectore_store/    # ChromaDB vector storage directory
├── messages/             # Directory containing JSON message files
│   ├── messages_0.json
│   ├── messages_100.json
│   └── ...
└── rag/                  # RAG pipeline modules
    ├── ingest.py         # Script to ingest messages into ChromaDB
    ├── local_test.py     # Local testing script for the RAG pipeline
    ├── query.py          # Command-line query tool for semantic search
    └── serve.py          # FastAPI application for the Q&A service
```

## Key Technologies

*   **Python:** Core programming language.
*   **ChromaDB:** Vector database for storing and querying embeddings.
*   **Sentence Transformers (`all-MiniLM-L6-v2`):** For generating text embeddings.
*   **FastAPI:** Web framework for building the API.
*   **Langchain & Langchain-OpenAI:** For integrating with the OpenRouter LLM.
*   **OpenRouter:** Provides access to the `openai/gpt-oss-20b:free` LLM.
*   **Uvicorn:** ASGI server to run the FastAPI application.
