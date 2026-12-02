# Medify AI Backend Documentation

## Overview

The Medify AI Backend is a comprehensive system designed to provide medical AI assistance. It leverages a retrieval-Augmented Generation (RAG) model for context retrieval and a Groq model for generating answers. The system is built using FastAPI for the API layer, Sentence Transformers for embedding generation, and Faiss for efficient similarity search.

## Architecture

The system is composed of several key components:

1. **RAG Engine**: Handles context retrieval using a Faiss index.
2. **Inference Engine**: Generates answers using a Groq model.
3. **API Layer**: Exposes endpoints for chat interactions.

## Setup Instructions

### Prerequisites

- Python 3.10
- Docker

### Installation

1. **Clone the Repository**:
    ```sh
    git clone https://github.com/your-repo/medify-ai-backend.git
    cd medify-ai-backend
    ```

2. **Create a Virtual Environment** (optional but recommended):
    ```sh
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

3. **Install Dependencies**:
    ```sh
    pip install -r requirements.txt
    ```

4. **Download Cache Files**:
    The cache files are automatically downloaded when the application starts. Ensure you have internet access.

### Environment Configuration

Create a `.env` file with the following environment variables:
```sh
GROQ_API_KEY=your_groq_api_key
MODEL_NAME=your_groq_model_name
```

## Configuration

The configuration for the system is managed through the `rag_engine.py` file. Key configuration parameters include:

- `CACHE_DIR`: Directory for storing cache files.
- `CORPUS_FILE`, `EMBEDDINGS_FILE`, `INDEX_FILE`: Paths to the cache files.
- `BASE_URL`: Base URL for downloading cache files.
- `CORPUS_URL`, `EMBEDDINGS_URL`, `INDEX_URL`: URLs for downloading cache files.

## APIs

### Endpoints

#### `/`

- **Method**: GET
- **Description**: Returns a welcome message.
- **Example Response**:
    ```json
    {
        "message": "Medify AI Backend Running"
    }
    ```

#### `/health`

- **Method**: GET
- **Description**: Checks the health of the backend.
- **Example Response**:
    ```json
    {
        "status": "healthy"
    }
    ```

#### `/chat`

- **Method**: POST
- **Description**: Handles chat interactions.
- **Request Body**:
    ```json
    {
        "question": "What are the symptoms of flu?"
    }
    ```
- **Example Response**:
    ```json
    {
        "question": "What are the symptoms of flu?",
        "context": "Flu symptoms include fever, cough, and body aches.",
        "response": "The symptoms of flu include fever, cough, and body aches."
    }
    ```

## Database

The system does not use a traditional database. Instead, it uses Faiss for efficient similarity search.

## Authentication and Authorization

The system does not require authentication or authorization for public access. For secure access, consider implementing authentication mechanisms.

## Error Handling

The system includes basic error handling for file downloads and model loading. More detailed error handling can be added as needed.

## Security Considerations

- Ensure that the Groq API key is kept secure and not exposed in the codebase.
- Use HTTPS for all API endpoints to protect data in transit.

## Deployment

### Docker

1. **Build the Docker Image**:
    ```sh
    docker build -t medify-ai-backend .
    ```

2. **Run the Docker Container**:
    ```sh
    docker run -d -p 7860:7860 medify-ai-backend
    ```

## Troubleshooting

- **Check Logs**: Review the logs for any errors or warnings.
- **Network Issues**: Ensure that the cache files are accessible from the server.
- **Dependencies**: Verify that all dependencies are installed correctly.

## Limitations

- The system is designed for public use. For enterprise use, additional security and customization may be required.
- The cache files are automatically downloaded. Ensure that the server has internet access.

## Future Improvements

- Add support for more complex queries.
- Implement user authentication and authorization.
- Enhance error handling and logging.

---

This documentation provides a comprehensive overview of the Medify AI Backend, including its architecture, setup instructions, APIs, and security considerations.