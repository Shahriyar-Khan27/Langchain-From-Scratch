# LangChain Chains: My Learning Notebook

A hands-on notebook documenting my journey through LangChain chains. Each file here is a working experiment I built while learning how to compose and connect LLM-powered components in Python.

If you are also learning LangChain, feel free to follow along!

---

## What This Notebook Covers

| File | Chain Type | What I Learned |
|---|---|---|
| `simple_chain.py` | Simple Chain | Basic pipe operator and output parsing |
| `sequential_chain.py` | Sequential Chain | Multi-step processing and chaining outputs |
| `parallel_chain.py` | Parallel Chain | Running multiple chains at the same time |
| `conditional_chain.py` | Conditional Chain | Routing based on classification results |

---

## The Learning Path

### Step 1: Simple Chain (`simple_chain.py`)

This was my starting point. A simple chain connects three things: a prompt, a model, and a parser. The pipe operator (`|`) is how LangChain links them together.

```
PromptTemplate | ChatOpenAI | StrOutputParser
```

**Example:** Asking the model to generate 5 interesting facts about cricket.

**Key takeaway:** The pipe operator makes the data flow left to right, each component passing its output to the next one.

---

### Step 2: Sequential Chain (`sequential_chain.py`)

Once I understood the basics, I chained multiple steps together so the output of step 1 becomes the input for step 2.

```
Prompt1 | Model | Parser | Prompt2 | Model | Parser
```

**Example:** First chain generates a detailed report on "Unemployment in India". The second chain reads that report and summarizes it into 5 bullet points.

**Key takeaway:** You can keep extending the chain as long as each step produces output that the next step can use. LangChain handles the wiring automatically.

---

### Step 3: Parallel Chain (`parallel_chain.py`)

This one was exciting to build. Instead of running steps one after another, `RunnableParallel` lets you run multiple chains at the same time, then collect all the results.

```
RunnableParallel({
    "notes": Prompt1 | ModelA | Parser,
    "quiz":  Prompt2 | ModelB | Parser
}) | MergeChain
```

I also used two different LLM providers here:
- **OpenAI (GPT)** to generate study notes
- **Anthropic (Claude)** to generate quiz questions

Both run in parallel on the same input text. A final merge chain then combines the notes and quiz into a single study document.

**Example input:** A passage about Support Vector Machines (SVMs).

**Key takeaway:** Use `RunnableParallel` when two or more tasks do not depend on each other. It saves time and lets you compare outputs from different models.

---

### Step 4: Conditional Chain (`conditional_chain.py`)

The most complex one so far. This chain first classifies the input, then routes it to a different sub-chain depending on the result.

```
ClassifierChain --> RunnableBranch --> [PositivePath or NegativePath]
```

I used Pydantic to enforce structured output from the classifier so the branch condition always gets a clean, typed value to check against.

**Example:** Customer feedback "This is a beautiful phone" gets classified as positive, and then a positive response is generated automatically.

**Key takeaway:** `RunnableBranch` works like an if-else statement inside a chain. Pair it with `PydanticOutputParser` to get reliable, structured values before branching.

---

## Project Structure

```
langchain-chains/
├── simple_chain.py        # Step 1: Basic chain with pipe operator
├── sequential_chain.py    # Step 2: Multi-step sequential processing
├── parallel_chain.py      # Step 3: Parallel execution with two LLMs
├── conditional_chain.py   # Step 4: Conditional routing with Pydantic
└── README.md
```

---

## Setup

### 1. Install dependencies

```bash
pip install langchain langchain-openai langchain-anthropic python-dotenv
```

### 2. Create a `.env` file

```
OPENAI_API_KEY=your_openai_api_key_here
ANTHROPIC_API_KEY=your_anthropic_api_key_here
```

> Note: `parallel_chain.py` and `conditional_chain.py` use both OpenAI and Anthropic. The other two only need `OPENAI_API_KEY`.

---

## Running the Examples

Each file runs independently:

```bash
python simple_chain.py
python sequential_chain.py
python parallel_chain.py
python conditional_chain.py
```

Every script also prints a visual ASCII graph of the chain at the end using `chain.get_graph().print_ascii()`. This helped me a lot in understanding what was actually being built under the hood.

---

## Concepts I Have Picked Up

### Core Building Blocks

- **PromptTemplate**: A reusable prompt with placeholders for dynamic input
- **ChatOpenAI / ChatAnthropic**: The LLM that processes the prompt
- **StrOutputParser**: Converts the model response into a plain string
- **PydanticOutputParser**: Converts the model response into a typed Python object

### Chain Patterns

- **Simple Chain**: `prompt | model | parser`
- **Sequential Chain**: Extend the pipe with more steps
- **Parallel Chain**: `RunnableParallel` for concurrent execution
- **Conditional Chain**: `RunnableBranch` for dynamic routing

### Things Worth Remembering

- Always store API keys in a `.env` file and load them with `python-dotenv`
- Use `get_graph().print_ascii()` to visualize and debug your chain
- Pydantic models are very helpful for structured outputs before branching
- Independent steps should run in parallel, not in sequence

---

## What I Want to Learn Next

- [ ] Memory in chains for multi-turn conversations
- [ ] Retrieval chains and RAG (Retrieval-Augmented Generation)
- [ ] Agents and tool use
- [ ] More LLM providers (Gemini, Ollama for local models)
- [ ] Error handling and retries inside chains

---

## Resources

- [LangChain Python Docs](https://python.langchain.com/)
- [LangChain Expression Language (LCEL)](https://python.langchain.com/docs/expression_language/)
- [OpenAI API Docs](https://platform.openai.com/docs/)
- [Anthropic API Docs](https://docs.anthropic.com/)

---

## Credits

A big thank you to **Nitish Singh**, founder of [CampusX](https://www.youtube.com/@campusx-official), whose teaching made these concepts click for me. If you are looking for high quality, practical machine learning and AI content in Hindi, CampusX is the place to start.

---

This is a personal learning project. If you are learning LangChain too and spot something off or want to suggest a better approach, feel free to open an issue!
