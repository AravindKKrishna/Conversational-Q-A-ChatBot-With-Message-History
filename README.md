# Langpro

A prototype LangChain-based conversational retrieval chatbot with history support.

This project demonstrates how to:
- load and index web content using `WebBaseLoader`
- create embeddings with `HuggingFaceEmbeddings`
- store retrieval vectors in `Chroma`
- build a retrieval-augmented generation (RAG) chain
- add chat history awareness using `create_history_aware_retriever`
- generate responses with the `ChatGroq` LLM adapter

## Project Structure

- `conversationChatbotwithHistory.ipynb` - the main Jupyter notebook containing the end-to-end example.
- `requirements.txt` - Python dependencies used by the notebook.

## Requirements

- Python 3.10+ (recommended)
- A valid `.env` file with API credentials

## Environment Setup

1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Create a `.env` file in the project root containing the required secrets:

```text
GROQ_API_KEY=your_groq_api_key_here
HF_TOKEN=your_huggingface_token_here
```

## Usage

Open `conversationChatbotwithHistory.ipynb` in Jupyter Notebook or JupyterLab and run the cells in order.

The notebook workflow includes:
1. loading a web article with `WebBaseLoader`
2. chunking text using `RecursiveCharacterTextSplitter`
3. indexing documents with `Chroma`
4. creating a retrieval chain for question-answering
5. adding a history-aware retriever for multi-turn chat context

## Notes

- The notebook uses a Groq-backed model via `langchain_groq.ChatGroq`.
- If you want to use a different LLM, update the notebook cell that initializes `ChatGroq`.
- The example currently loads content from the Lilian Weng blog article on agents.

## Troubleshooting

- If the notebook fails during imports, confirm that the virtual environment is activated and dependencies are installed.
- If embeddings or model calls fail, verify the `GROQ_API_KEY` and `HF_TOKEN` values in `.env`.

## License

This repository is provided as an example project for experimentation and learning.
