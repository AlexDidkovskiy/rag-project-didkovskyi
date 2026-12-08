# cs-rag

Oleksii Didkovskyi, ІПЗздм-26-1\
Lab 1, KhNURE

## What it does

The planned CLI searches Computer Science Stack Exchange Q&A and answers questions about algorithms and CS theory. Answers cite the retrieved text chunks.

- Why does Dijkstra’s algorithm require nonnegative edge weights?
- When is breadth-first search enough to find a shortest path?
- What is the difference between NP-hard and NP-complete?

A good answer states the relevant assumptions, cites chunks that support its claims, and says when the sources are insufficient. A bad answer invents a citation or claims that breadth-first search works for arbitrary weighted graphs.

## Dataset

The lab targets about 3,000 question–answer pairs from the Computer Science Stack Exchange XML dump (`cs.stackexchange.com.7z`). Use posts covered by CC BY-SA 4.0 for the subset. [Internet Archive dump](https://archive.org/details/stackexchange) · [Stack Exchange licensing](https://cs.stackexchange.com/help/licensing)

## Tech stack

The target machine runs Ubuntu with 16 GB of RAM.

- Python 3.10+ runs ingestion, retrieval, and the CLI in one local environment and can parse the XML dump incrementally.
- Chroma stores the dense index on disk and runs in the Python process without a separate database service. [Chroma](https://github.com/chroma-core/chroma)
- `all-MiniLM-L6-v2` runs on CPU and produces 384-dimensional vectors, keeping the dense index small. It truncates inputs past 256 word pieces, so a 300-word chunk can exceed its input limit. [Model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- Ollama serves `llama3.2:3b` locally. Its quantized 3B model keeps memory demand lower than larger models. [Ollama model page](https://ollama.com/library/llama3.2:3b)

## Architecture

```mermaid
flowchart TD
    subgraph offline [Offline]
        dump["CS Stack Exchange XML dump"] --> ingest["Data Ingestion Pipeline (clean & chunk)"]
        ingest --> embed["Embedding Model (all-MiniLM-L6-v2)"]
        embed --> vector["Vector Index (Chroma)"]
        ingest --> bm25["BM25 Index"]
    end

    subgraph online [Online]
        question["User"] --> cli_in["CLI User Interface"]
        cli_in --> retrieve["Retriever (Dense + BM25 + RRF)"]
        retrieve --> generate["Generation Model (Ollama / llama3.2:3b)"]
        generate --> citations["Citation check"]
        citations --> cli_out["CLI User Interface"]
        cli_out --> answer["User"]
    end

    retrieve -.->|Dense query| vector
    retrieve -.->|BM25 query| bm25
```

## Local setup on Ubuntu

From the repository root, create the Python environment and install dependencies.

```bash
sudo apt install python3-venv curl
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Install Ollama and pull the generation model. If the Ollama service is unavailable, run `ollama serve` in a separate terminal before pulling. [Ollama Linux installation](https://docs.ollama.com/linux)

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2:3b
```

## Directory tree

```text
.
├── config/settings.yaml
├── data/
│   ├── raw/
│   └── processed/
├── reports/lab-1/architecture.mmd
├── src/
│   ├── ingestion/
│   ├── embeddings/
│   ├── retrieval/
│   ├── generation/
│   └── evaluation/
├── tests/
├── README.md
└── requirements.txt
```
