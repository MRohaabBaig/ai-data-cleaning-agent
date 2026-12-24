# AI Data Cleaning Agent

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent%20Workflow-1C3C3C?style=flat)
![LangChain](https://img.shields.io/badge/LangChain-LLM%20Providers-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-000000?style=flat&logo=ollama&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Cloud%20LLM-412991?style=flat&logo=openai&logoColor=white)
![Status](https://img.shields.io/badge/status-early%20prototype-orange)

A small **LangGraph** workflow in Python that takes raw text or a CSV file plus plain-English cleaning instructions, asks an LLM (OpenAI or a local Ollama model) to suggest Python cleaning steps, and produces a written report — all from the terminal.

<p align="center">
  <img src="AI%20Agent%20Workflow.png" alt="Workflow diagram of the AI Data Cleaning Agent: Initial Data Cleaning, LLM Integration, Python Cleaning Execution, Final Report" width="80%">
</p>

> **Status: early prototype.** The four-node graph and CLI work end to end, but the **Python Cleaning Execution** step is currently **simulated** — it combines the trimmed input with the LLM's suggested instructions. It does **not** execute generated code or modify the dataset yet. See [Known limitations](#known-limitations) and [Roadmap](#roadmap).

## What it does today

- Accepts **a line of raw text** or a **CSV file** (loaded with `pandas`).
- Runs a **4-node LangGraph `StateGraph`** that shares state between steps and prints each node name so you can follow the run.
- Sends your instructions and a sample of the data to an **OpenAI or Ollama** chat model via LangChain.
- Generates a **professional LLM-written report** and prints it to the terminal.
- Configurable through a local `.env` file (gitignored, so your API key isn't committed).

## How it works

The agent runs as a graph of four steps. Each node reads from and writes to a shared `AgentState`, and prints its name to the terminal so you can follow along.

```mermaid
flowchart LR
    A["Your data + instructions"] --> B["1. Initial Data Cleaning"]
    B --> C["2. LLM Integration"]
    C --> D["3. Python Cleaning Execution (simulated)"]
    D --> E["4. Final Report"]
```

1. **Initial Data Cleaning** (`data_cleaning_node`) — trims whitespace from each line and drops blank lines.
2. **LLM Integration** (`llm_integration_node`) — sends your instructions plus the first 500 characters of the input to the model and asks for specific Python cleaning steps.
3. **Python Cleaning Execution** (`python_cleaning_node`) — combines the cleaned input with the model's suggested instructions into a processed-text block. This step is a **placeholder**: it does not execute the suggested code yet.
4. **Final Report** (`final_report_node`) — asks the model for a professional summary based on your instructions and the processed text. The CLI prints this report.

## Getting started

**You'll need:** Python (tested on 3.13) and either [Ollama](https://ollama.com) running locally or an OpenAI API key.

```bash
git clone https://github.com/MRohaabBaig/ai-data-cleaning-agent.git
cd ai-data-cleaning-agent

python -m venv .venv
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### Configure `.env`

Create a `.env` file in the project folder:

```env
# 'ollama' (local, free) or 'openai'
LLM_PROVIDER=ollama

# If using Ollama (defaults to llama3 if omitted)
OLLAMA_MODEL=llama3

# If using OpenAI (the model is set to gpt-4o in config.py)
OPENAI_API_KEY=your_openai_api_key_here
```

For Ollama, pull the model once with `ollama pull llama3`. The `.env` file is listed in `.gitignore`, so it stays on your machine.

### Run it

```bash
python agent.py
```

The agent asks how you want to provide the data:

1. **Direct text** — type or paste a single line of data.
2. **CSV file** — type the file name (for example, `test_data.csv`). The CSV is read with `pandas` and converted with `to_string()`, so empty cells appear as `NaN` in the text the model sees.

Then enter your cleaning instructions in plain English. The instructions can't be empty. You can't leave the data empty either — the CLI keeps asking until both are provided.

## Example

Sample input (`test_data.csv` in this repo):

```csv
Name,Age,City
Alice,30,New York
Bob,,London
Charlie,25,Paris
David,40,
Eve,,Tokyo
```

Example instructions:

```text
Review this CSV for data-quality issues such as missing ages and cities.
Suggest concrete Python cleaning steps and summarize what should be fixed.
```

What happens today: the terminal prints the four node logs (`Initial Data Cleaning`, `LLM Integration`, `Python Cleaning Execution`, `Final Report`) and then a `FINAL REPORT` section containing the model's written summary and suggested steps (with CSV input, missing cells show up as `NaN`). The CLI does not print a repaired table or write a cleaned CSV yet — that is planned (see [Roadmap](#roadmap)).

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `LLM_PROVIDER` | `ollama` | Which provider to use: `ollama` or `openai` |
| `OLLAMA_MODEL` | `llama3` | Ollama model name (base URL is `http://localhost:11434`) |
| `OPENAI_API_KEY` | — | Required when `LLM_PROVIDER=openai` |
| OpenAI model | `gpt-4o` | Currently hardcoded in `config.py` |

## Project structure

| File | What it does |
| --- | --- |
| `agent.py` | The four-node LangGraph workflow, state definition and command-line interface |
| `config.py` | Loads `.env` and configures the OpenAI or Ollama chat model |
| `test_data.csv` | Small sample dataset with missing values for testing |
| `requirements.txt` | Python dependencies |
| `AI Agent Workflow.png` | Workflow diagram |
| `AI Agent.drawio.xml` | Editable draw.io source for the diagram |

## Tech stack

Python · LangGraph (`langgraph`) · LangChain (`langchain-openai`, `langchain-ollama`) · pandas · python-dotenv · Ollama / OpenAI

## Known limitations

- **The execution step is simulated.** `python_cleaning_node` does not run LLM-generated code and is not sandboxed; it only concatenates the trimmed data with the model's instructions. A production version would use a sandboxed Python REPL tool here.
- **No data is repaired yet.** Duplicate removal, missing-value handling, age validation and email checks are planned features, not implemented behaviour.
- **The LLM instruction node only sees the first 500 characters** of input.
- **Direct text input reads one line** (`input()`), so multi-row data has to go through the CSV option.
- **Output quality depends on the model.** A small local model will make more mistakes than a larger hosted model, so read the report before trusting it.
- **Terminal only** — no CLI flags, config file or web interface.
- **No automated tests yet.**

## Roadmap

- [ ] Replace the simulated execution node with safe, sandboxed execution (or a fixed set of pandas cleaning operations)
- [ ] Deterministic validators: duplicate rows, missing values, numeric age check, email regex
- [ ] Export the cleaned dataset to CSV and the report to Markdown/JSON
- [ ] Add unit tests for each node and a smoke test for the CLI
- [ ] CLI flags (`--input`, `--instructions`, `--provider`, `--output`)
- [ ] Optional web interface

## Author

Built by **Muhammad Ruhaab Baig**, a Computer Science student in Karachi learning Python, AI agents and automation.

[LinkedIn](https://www.linkedin.com/in/muhammadruhaabbaig/) · [GitHub](https://github.com/MRohaabBaig)

If something breaks or you have an idea, open an issue.
