## Moroccan Legal Assistant RAG (Streamlit)

An AI‑powered **Moroccan legal assistant** built with **Python**, **Streamlit**, and **LangChain**.  
You can chat with **documents** and **websites** about Moroccan law using a Retrieval‑Augmented Generation (RAG) pipeline.

---

### Features

- **Moroccan law focus**: Ask questions and ground answers in uploaded Moroccan legal documents or web pages.
- **RAG pipeline**: Combines a vector store (Chroma) with OpenAI / Azure OpenAI models for context‑aware answers.
- **Multiple sources**:
  - Upload PDFs, DOCX, TXT, or Markdown files.
  - Provide URLs to scrape and index website content.
- **Streamlit UI**:
  - Sidebar for model selection and RAG settings.
  - Chat interface with history and optional RAG answers.

---

### Project Structure

- `app.py` – Main Streamlit app (UI, chat loop, model selection, sidebar).
- `rag_methods.py` – RAG utilities:
  - Loading documents/URLs.
  - Chunking and embedding.
  - Building and querying the Chroma vector database.
  - RAG‑style streaming responses.
- `docs/` – Moroccan legal texts to upload in the app: Constitution (2011), Family Code, Penal Code, Commercial Code.
- `requirements.txt` – Python dependencies.
- `.env.example` – Example env file with placeholder keys.
- `.gitignore` – Ensures venv, `.env`, cache, and temp files are not committed.

---

### Environment Variables

This app uses `python-dotenv` to load variables from `.env` in the project folder.

Copy the example file:

```bash
cp .env.example .env
```

Then edit `.env` and fill in your own keys:

```env
OPENAI_API_KEY="your-openai-api-key-here"

# Azure OpenAI (optional, used if AZ_OPENAI_API_KEY is set)
AZ_OPENAI_ENDPOINT="https://your-azure-openai-resource.openai.azure.com/"
AZ_OPENAI_API_KEY="your-azure-openai-api-key-here"
```

Never commit `.env`: it is already in `.gitignore`.

---

### Installation & Local Run

```bash
git clone https://github.com/e-1305/moroccan-legal-assistant
cd moroccan-legal-assistant

# 1. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create and configure your .env file
cp .env.example .env
# edit .env and paste your own API keys

# 4. Run the Streamlit app
streamlit run app.py
```

Open the URL shown in the terminal (usually `http://localhost:8501`) to use the app.

---

### How the App Works (High Level)

1. **User provides data**
   - Uploads documents or enters a URL in the sidebar.
2. **Indexing**
   - `rag_methods.py`:
     - Loads documents or web pages.
     - Splits them into chunks with `RecursiveCharacterTextSplitter`.
     - Embeds chunks using OpenAI or Azure OpenAI embeddings.
     - Stores embeddings in a Chroma vector database.
3. **Chat / RAG**
   - In `app.py`, the user chats via the Streamlit chat UI.
   - If RAG is enabled:
     - The question + chat history are used to create a search query.
     - Relevant chunks are retrieved from Chroma.
     - The LLM generates an answer using these chunks as context. It may also draw on its general knowledge and does not cite pages, so check answers against the source text.
   - Responses are streamed back to the UI.

---

### Disclaimer

This application is built as a **capstone project** and is intended for **educational and research purposes only**.  
It is **not** a substitute for professional legal advice. Always verify outputs against official Moroccan legal sources or consult a qualified lawyer.
