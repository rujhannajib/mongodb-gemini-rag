# Build a RAG Application with MongoDB Atlas, Gemini, and Voyage AI

Build a retrieval-augmented generation (RAG) application in a 90-minute, hands-on workshop. The notebook uses MongoDB Atlas Vector Search to retrieve relevant MongoDB documentation, Voyage AI's `voyage-4-lite` model to create embeddings, and the Gemini API to generate grounded answers.

## Workshop flow

| Time | Activity |
|---:|---|
| 0–10 min | Review the RAG pipeline and verify cloud credentials |
| 10–25 min | Load and chunk the MongoDB documentation dataset |
| 25–45 min | Generate Voyage embeddings and store them in Atlas |
| 45–60 min | Create a Vector Search index and retrieve relevant chunks |
| 60–78 min | Send retrieved context to Gemini and evaluate answers |
| 78–85 min | Explore conversation history in MongoDB |
| 85–90 min | Review the pipeline and next steps |

## Before the workshop

Complete the [prerequisites guide](prerequisites.md) before the event. You will create a Gemini API key, an Atlas M0 cluster, a database user, and an Atlas Model API Key for Voyage AI.

Install Python and `uv` using the [Python + uv guide](python-uv-setup.md). Prepare VS Code with the Python and Jupyter extensions.

## Workshop files

| File | Purpose |
|---|---|
| [`rag_pipeline.ipynb`](rag_pipeline.ipynb) | End-to-end RAG lab |
| [`prerequisites.md`](prerequisites.md) | Cloud accounts, API keys, and notebook preparation |
| [`python-uv-setup.md`](python-uv-setup.md) | Python and `uv` installation |
| [`pyproject.toml`](pyproject.toml) | Python dependencies |
| [`.env.example`](.env.example) | Environment variable template |
| [`data/mongodb_docs.json`](data/mongodb_docs.json) | MongoDB documentation sample dataset |
