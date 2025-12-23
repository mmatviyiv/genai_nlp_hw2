# Advanced Math Tutor: Multi-Agent RAG System

A multi-agent AI system for generating and solving mathematical problems in Ukrainian, using Retrieval-Augmented Generation (RAG) and symbolic mathematics validation.

## Idea

I started with a Ukrainian math textbook in PDF format фтв needed to parse the PDF. Regular parsers break math formulas. They turn `∫x²dx` into garbage. So I used `marker-pdf`. It converts PDF to Markdown and keeps LaTeX formulas.

I stored the text in a vector database. I split it into chunks by sections. To be used RAG for context. When generating a problem about "definite integrals" it first searched the database for relevant theory and examples. This helped the LLM generate problems that match the textbook style.

A single LLM call can generate a problem but how do we know if the answer is correct? So I split the work into agents:
- **Planner** generates the problem
- **Solver** writes Python code to solve it
- **Executor** runs the code and gets the answer
- **Reporter** formats everything nicely

**Why SymPy?** I needed something that can do real math. Integrals, matrices, derivatives. The task says to use Wolfram Alpha but i didnt want to use one more API. SymPy is kind like something similar but way more lightweight. Hopefully that's okay.

## Architecture

The system uses a **Multi-Agent Flow** orchestrated by **LangGraph** with RAG-enhanced problem generation.

### Agents

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Planner   │────▶│    Solver    │────▶│   Executor   │────▶│   Reporter   │
│  (Teacher)  │     │  (SymPy AI)  │     │  (Code Run)  │     │  (Formatter) │
└─────────────┘     └──────┬───────┘     └──────┬───────┘     └──────────────┘
       │                   │                    │
       │ RAG Context       └─────── retry ──────┘
       ▼                        (on error)
  ChromaDB
```

### Descriptions

| Agent | Role | Input | Output |
|-------|------|-------|--------|
| **Planner** | Generates computational math problems | Topic + RAG context | Problem statement (LaTeX) |
| **Solver** | Writes Python/SymPy code to solve | Problem text | Executable code |
| **Executor** | Runs code in sandboxed environment | Code string | Result or error |
| **Reporter** | Formats final solution | All state | Markdown solution + answer |

## Structure

```
homework_2/
├── 01_data_preparation.ipynb    # PDF parsing, chunking, vector DB setup
├── 02_math_tutor_agents.ipynb   # Multi-agent pipeline implementation
├── book.pdf                     # Source math textbook (Ukrainian)
├── chroma_db/                   # Local vector database
├── marker_output/               # Parsed PDF output (Markdown)
├── dataset.jsonl                # Generated dataset
└── README.md                    # This file
```

## Notebooks

### 1. Data Preparation (`01_data_preparation.ipynb`)

Handles the knowledge base creation:

1. **PDF Parsing**: Uses `marker-pdf` to convert a Ukrainian math textbook to Markdown while preserving LaTeX formulas
2. **Text Chunking**: Splits content by Markdown headers into logical sections
3. **Embedding & Storage**: Creates embeddings using `all-MiniLM-L6-v2` and stores in ChromaDB

### 2. Multi-Agent System (`02_math_tutor_agents.ipynb`)

Implements the agent pipeline:

1. **State Management**: TypedDict-based state for passing data between agents
2. **RAG Integration**: Retrieves relevant context from ChromaDB for each topic
3. **LangGraph Workflow**: Conditional edges with retry logic for error handling
4. **Dataset Generation**: Iterates over topics and saves results to JSONL



## Challenges

### 1. Making agents follow instructions

The hardest part was getting the LLM to do exactly what we needed. At first, the Planner would generate huge tasks with 5 sub-questions instead of one simple problem. The Solver would write 100 lines of code at once instead of going step by step. The Reporter would just dump raw SymPy output instead of writing a nice solution.

We spent a lot of time rewriting prompts. The key was being very specific: "generate ONE problem", "write 5-10 lines of code maximum", "output must be Markdown with LaTeX". We also added a special signal (`FINAL ANSWER_FOUND`) so the system knows when to stop.

### 2. SymPy being unpredictable

SymPy is great for math, but it can be tricky. Sometimes it would get stuck on complex integrals and never finish. Other times it would return `0.6666666667` instead of `2/3`. And if there was any syntax error, the whole thing would crash.

We fixed this by adding a retry loop — if the code fails, the Solver gets the error message and tries again (up to 5 times). We also told the Solver to use exact fractions (`sp.Rational`) instead of floats, and to keep expressions simple.

## Output

Each entry in `dataset.jsonl`:

```json
{
  "topic": "Визначений інтеграл",
  "task": "Обчисліть визначений інтеграл: ∫(3x² - 4x + 1)dx від 0 до 2",
  "solution": "## Розв'язання\n\nЗнаходимо первісну: F(x) = x³ - 2x² + x\n\n**Відповідь:** 2",
  "final_answer": "2"
}
```


