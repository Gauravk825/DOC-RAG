# 🤖 DOC-RAG: Agentic RAG System with LangGraph

An intelligent document Q&A system that combines **Retrieval-Augmented Generation (RAG)** with **ReAct agents** and **LangGraph** orchestration. The system can intelligently search through your documents and Wikipedia to provide accurate, well-sourced answers.

![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![LangChain](https://img.shields.io/badge/LangChain-latest-green.svg)
![LangGraph](https://img.shields.io/badge/LangGraph-latest-orange.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-latest-red.svg)

## 🌟 Features

- **Agentic RAG**: Uses ReAct (Reasoning + Acting) agents for intelligent decision-making
- **Multi-Source Search**: Combines document retrieval with Wikipedia search
- **LangGraph Workflow**: Orchestrated pipeline for document processing and answer generation
- **Vector Search**: FAISS-powered semantic search with OpenAI embeddings
- **Multiple Document Types**: Supports URLs, PDFs, and text files
- **Interactive UI**: Clean Streamlit interface with search history
- **Fast & Cached**: Efficient document processing with caching

## 🏗️ Architecture

```
┌─────────────┐
│   User UI   │  Streamlit Interface
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│        LangGraph Workflow           │
│  ┌──────────┐      ┌─────────────┐ │
│  │Retriever │─────▶│  Responder  │ │
│  │  Node    │      │   (ReAct)   │ │
│  └──────────┘      └─────────────┘ │
└─────────────────────────────────────┘
       │                      │
       ▼                      ▼
┌─────────────┐      ┌───────────────┐
│   FAISS     │      │  Agent Tools  │
│ Vector DB   │      │ • Retriever   │
│             │      │ • Wikipedia   │
└─────────────┘      └───────────────┘
       │
       ▼
┌─────────────┐
│  Documents  │
│ • Web Pages │
│ • PDFs      │
│ • Text Files│
└─────────────┘
```

## 🎯 How It Works

### Traditional RAG vs Agentic RAG

**Traditional RAG:**
```
Question → Retrieve Documents → Generate Answer
```

**Agentic RAG (This Project):**
```
Question → ReAct Agent → [Choose Tools] → Reason → Generate Answer
                          ├─ Document Retriever
                          └─ Wikipedia Search
```

The agent can:
- Decide which tool to use (documents or Wikipedia)
- Search multiple sources
- Reason about the information
- Provide well-informed answers

### Workflow Steps

1. **Document Ingestion**
   - Load documents from URLs/PDFs/text files
   - Split into 500-character chunks with 50-char overlap
   - Generate embeddings using OpenAI

2. **Vector Store Creation**
   - Store embeddings in FAISS index
   - Enable semantic similarity search

3. **Query Processing**
   - User submits a question
   - LangGraph workflow begins:
     - **Retriever Node**: Fetches relevant document chunks
     - **Responder Node**: ReAct agent processes information
       - Agent decides which tools to use
       - Searches documents and/or Wikipedia
       - Reasons about the results
       - Generates final answer

4. **Response Delivery**
   - Display answer with source documents
   - Show processing time and search history

## 📦 Installation

### Prerequisites
- Python 3.11 or higher
- OpenAI API key

### Setup

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd DOC-RAG
```

2. **Create virtual environment**
```bash
python -m venv .venv
```

3. **Activate virtual environment**

Windows (PowerShell):
```powershell
.venv\Scripts\Activate.ps1
```

Windows (Command Prompt):
```cmd
.venv\Scripts\activate.bat
```

Linux/Mac:
```bash
source .venv/bin/activate
```

4. **Install dependencies**
```bash
pip install -r requirement.txt
```

5. **Set up environment variables**

Create a `.env` file in the project root:
```env
OPENAI_API_KEY=your_openai_api_key_here
```

## 🚀 Usage

### Running the Application

```bash
streamlit run streamlit_app.py
```

The app will open in your browser at `http://localhost:8501`

### Using the Interface

1. **Wait for initialization** (happens once)
   - System loads default documents
   - Creates vector embeddings
   - Builds the LangGraph workflow

2. **Ask questions**
   - Enter your question in the text input
   - Click "🔍 Search"
   - View the answer and source documents

3. **Review sources**
   - Expand "📄 Source Documents" to see retrieved chunks
   - Check response time and search history

### Configuration

Edit `src/config/config.py` to customize:

```python
class Config:
    # Model Configuration
    LLM_MODEL = "openai:gpt-4o"  # Change model
    
    # Document Processing
    CHUNK_SIZE = 500             # Chunk size in characters
    CHUNK_OVERLAP = 50           # Overlap between chunks
    
    # Default URLs to index
    DEFAULT_URLS = [
        "https://your-url-1.com",
        "https://your-url-2.com"
    ]
```

### Adding Your Own Documents

#### Option 1: Add URLs
```python
# In src/config/config.py
DEFAULT_URLS = [
    "https://your-document-url.com",
]
```

#### Option 2: Add PDF Files
```python
# Place PDFs in the data/ folder
# In document_processor.py
loader = PyPDFDirectoryLoader("data")
documents = loader.load()
```

#### Option 3: Add Text Files
```python
# In document_processor.py
loader = TextLoader("data/your-file.txt")
documents = loader.load()
```

## 📂 Project Structure

```
DOC-RAG/
├── src/
│   ├── config/
│   │   ├── __init__.py
│   │   └── config.py              # Configuration & API keys
│   ├── document_ingestion/
│   │   ├── __init__.py
│   │   └── document_processor.py  # Document loading & splitting
│   ├── vectorstore/
│   │   ├── __init__.py
│   │   └── vectorstore.py         # FAISS vector store & retrieval
│   ├── state/
│   │   ├── __init__.py
│   │   └── rag_state.py           # LangGraph state definition
│   ├── node/
│   │   ├── __init__.py
│   │   ├── nodes.py               # Basic RAG nodes
│   │   └── reactnode.py           # ReAct agent nodes
│   ├── graph_builder/
│   │   ├── __init__.py
│   │   └── graph_builder.py       # LangGraph workflow
│   └── __init__.py
├── data/
│   ├── attention.pdf              # Sample PDF
│   └── url.txt                    # Sample URLs
├── .env                           # Environment variables (create this)
├── .gitignore
├── streamlit_app.py               # Main Streamlit application
├── requirement.txt                # Python dependencies
├── pyproject.toml                 # Project metadata
└── README.md                      # This file
```

## 🛠️ Key Components

### 1. Document Processor
Handles loading and chunking of documents from multiple sources.

**Features:**
- Web scraping with BeautifulSoup
- PDF processing with PyPDF
- Text file loading
- Recursive character text splitting

### 2. Vector Store
Manages embeddings and semantic search using FAISS.

**Features:**
- OpenAI embeddings (1536 dimensions)
- Fast similarity search
- Configurable retrieval (top-k results)

### 3. ReAct Agent Nodes
Implements the reasoning and action loop with tools.

**Tools:**
- **Retriever Tool**: Searches indexed documents
- **Wikipedia Tool**: Searches Wikipedia for general knowledge

**Capabilities:**
- Multi-step reasoning
- Tool selection
- Source combination
- Error handling

### 4. LangGraph Workflow
Orchestrates the RAG pipeline with state management.

**Nodes:**
- `retriever`: Fetches relevant documents
- `responder`: ReAct agent generates answer

**Benefits:**
- Clear workflow visualization
- Easy to extend with new nodes
- State tracking between steps
- Conditional routing support

## 🔧 Troubleshooting

### SSL/Certificate Errors
If you encounter SSL errors on Windows:
```bash
pip install --upgrade certifi
```

### Import Errors
Make sure all dependencies are installed:
```bash
pip install -r requirement.txt --upgrade
```

### OpenAI API Errors
- Verify your API key in `.env`
- Check your OpenAI account has credits
- Ensure the model name is correct

### FAISS Installation Issues
On Windows, use the CPU version:
```bash
pip install faiss-cpu
```

## 📊 Performance Tips

1. **Chunking**: Adjust `CHUNK_SIZE` based on your documents
   - Smaller chunks (200-300): Better precision, more results
   - Larger chunks (500-1000): More context, fewer results

2. **Retrieval**: Modify `k` parameter in retriever
   ```python
   retriever = vectorstore.as_retriever(search_kwargs={"k": 6})
   ```

3. **Caching**: Clear Streamlit cache if documents change
   ```bash
   # In the app UI, press 'C' to clear cache
   ```

## 🚀 Advanced Usage

### Adding New Tools to the Agent

Edit `src/node/reactnode.py`:

```python
def _build_tools(self):
    # Add your custom tool
    def calculator_tool(expression: str) -> str:
        """Evaluate mathematical expressions."""
        try:
            return str(eval(expression))
        except:
            return "Invalid expression"
    
    calculator = Tool(
        name="calculator",
        description="Perform mathematical calculations",
        func=calculator_tool
    )
    
    return [retriever_tool, wikipedia_tool, calculator]
```

### Adding Conditional Routing

Modify `graph_builder.py`:

```python
def route_question(state: RAGState):
    """Route based on question type"""
    if "calculate" in state.question.lower():
        return "calculator_node"
    return "retriever_node"

builder.add_conditional_edges(
    "classifier",
    route_question,
    {
        "retriever_node": "retriever",
        "calculator_node": "calculator"
    }
)
```

### Adding Memory for Conversations

```python
from langchain.memory import ConversationBufferMemory

memory = ConversationBufferMemory()
# Store conversation history in state
```

## 📚 Resources

- [LangChain Documentation](https://python.langchain.com/)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [FAISS Documentation](https://github.com/facebookresearch/faiss)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [ReAct Paper](https://arxiv.org/abs/2210.03629)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Gaurav Kumar Singh**
- Email: gauravkumarsingh825@gmail.com

## 🙏 Acknowledgments

- OpenAI for GPT models and embeddings
- LangChain team for the excellent framework
- FAISS team for the vector search library
- Streamlit for the UI framework

## 📞 Support

If you encounter any issues or have questions:
1. Check the [Troubleshooting](#-troubleshooting) section
2. Review existing issues on GitHub
3. Create a new issue with details about your problem

---

**Happy RAG-ing! 🚀**
