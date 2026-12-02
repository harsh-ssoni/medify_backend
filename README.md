# Medify AI Backend Documentation

## Overview

The Medify AI Backend is a comprehensive system designed to provide medical AI assistance. It leverages a retrieval-Augmented Generation (RAG) model for context retrieval and a Groq model for generating answers. The system is built using FastAPI for the API layer, Sentence Transformers for embedding generation, and Faiss for efficient similarity search.

## Architecture

The system is composed of several key components:

1. **RAG Engine**: Handles context retrieval using a Faiss index.
2. **Inference Engine**: Generates answers using a Groq model.
3. **API Layer**: Exposes endpoints for chat interactions.

## Components

### app.py

**Purpose**: The main FastAPI application that handles HTTP requests.

**Endpoints**:
- **GET /**: Returns a simple message indicating that the backend is running.
- **GET /health**: Returns the health status of the backend.
- **POST /chat**: Receives a user question, retrieves context, and generates a response.

**Dependencies**:
- `fastapi`: The web framework.
- `pydantic`: Data validation and settings management using Python type annotations.

**Example Usage**:
```bash
curl -X POST "http://localhost:10000/chat" -H "Content-Type: application/json" -d '{"question": "What are the symptoms of flu?"}'
```

### inference.py

**Purpose**: Contains the inference logic using the Groq API.

**Function**:
- **generate_answer(query)**: Generates an answer using the Groq model.

**Dependencies**:
- `groq`: The Groq API client.
- `sentence_transformers`: For generating embeddings.

**Example Usage**:
```python
from inference import generate_answer

answer = generate_answer("What are the symptoms of flu?")
print(answer)
```

### rag_engine.py

**Purpose**: Manages the retrieval of context using a Faiss index.

**Functions**:
- **retrieve_context(query, top_k=3)**: Retrieves context using a Faiss index.

**Dependencies**:
- `faiss`: For efficient similarity search.
- `sentence_transformers`: For generating embeddings.

**Example Usage**:
```python
from rag_engine import retrieve_context

context = retrieve_context("What are the symptoms of flu?")
print(context)
```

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
    The cache files are automatically downloaded during the installation process.

5. **Build and Run the Docker Image**:
    ```sh
    docker build -t medify-ai-backend .
    docker run -p 10000:10000 medify-ai-backend
    ```

6. **Access the API**:
    Open a web browser and navigate to `http://localhost:10000/chat` to interact with the backend.

## Environment Configuration

The following environment variables are required for the system to function:

- `REGFORGE_API_URL`: The public HTTPS address of your RegForge API.
- `REGFORGE_PROJECT_TOKEN`: The project token from RegForge.

These variables can be set in a `.env` file or as environment variables in your deployment environment.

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
    docker run -p 10000:10000 medify-ai-backend
    ```

### Kubernetes

1. **Create a Deployment**:
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: medify-backend
    spec:
      replicas: 3
      selector:
        matchLabels:
          app: medify-backend
      template:
        metadata:
          labels:
            app: medify-backend
        spec:
          containers:
          - name: medify-backend
            image: medify-ai-backend
            ports:
            - containerPort: 10000
    ```

2. **Create a Service**:
    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: medify-backend
    spec:
      selector:
        app: medify-backend
      ports:
        - protocol: TCP
          port: 80
          targetPort: 10000
    ```

## Troubleshooting

- **Check Logs**: Use `docker logs <container_id>` to view logs for troubleshooting.
- **Verify Dependencies**: Ensure all dependencies are installed correctly.
- **Check Network**: Ensure that the system can access the Groq API and other external services.

## Limitations

- The system does not support authentication or authorization for public access.
- Error handling is basic and can be improved.

## Future Improvements

- Implement authentication and authorization mechanisms.
- Add more detailed error handling.
- Improve performance and scalability.

This documentation provides a comprehensive overview of the Medify AI Backend, its architecture, components, and setup instructions. By following these guidelines, developers can understand, maintain, debug, extend, and deploy the project effectively.