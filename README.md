# izaqyos: repository index

Every public repository of [izaqyos](https://github.com/izaqyos) (25), with what it is, what it needs, and how to install and run it. Archived repos are kept for reference and are not maintained.

## Overview

| Repository | What it is | Language | Status |
|---|---|---|---|
| [ai-voice-cover](#ai-voice-cover) | Voice-cloning pipeline: voice sample + song in, the song sung in the cloned voice out | Python | active |
| [propco-agent](#propco-agent) | LangGraph multi-agent assistant for real-estate asset management, with a Streamlit UI | Python | active |
| [python_rag_pdf](#python_rag_pdf) | Fully local, private RAG chat over PDFs (Streamlit, LangChain, Ollama Mistral, Chroma) | Python | active |
| [small_lang_model](#small_lang_model) | Python-code language model trained on a laptop: from-scratch Llama, LoRA distillation, Ollama release | Python | active |
| [toyMCP](#toymcp) | Minimal MCP-style server: to-do CRUD over JSON-RPC 2.0, plus a natural-language agent | JavaScript | active |
| [triage_chain_of_experts](#triage_chain_of_experts) | Tiered bug-triage agent: TF-IDF/LDA, LLM judge, LangGraph chain of experts, human-in-the-loop | Python | active |
| [word_embeddings_demo](#word_embeddings_demo) | Word-vector arithmetic demo on fastText pretrained English vectors | Python | active |
| [JsonRPC](#jsonrpc) | Educational JSON-RPC 2.0 CRUD client and server in TypeScript, with Swagger UI | TypeScript | active |
| [OrderProcessingSystemRepo](#orderprocessingsystemrepo) | Design-first order-processing microservices PoC: SQS FIFO queues, JWT auth, PostgreSQL, Redis | TypeScript | active |
| [blackjack](#blackjack) | Console blackjack game in Python | Python | archived |
| [pomodoro](#pomodoro) | Pomodoro timer with task management (Python, Streamlit) | Python | active |
| [RubiksCubeClaudeCode](#rubikscubeclaudecode) | Rubik's cube solver web app, built with Claude Code as a demo of AI-assisted development | TypeScript | active |
| [SnakeGame](#snakegame) | Android Snake game with registration, login and high scores in Firebase | Java | active |
| [bash_scripts](#bash_scripts) | Assorted bash utilities: directory diff and sync, encrypted vaults, backups, git repo search | Shell | active |
| [izaqyos](#izaqyos) | GitHub profile README | n/a | active |
| [repo-index](#repo-index) | This index: every public repo with what it is and how to install and run it | Python | active |
| [personal_KB](#personal_kb) | Personal text-only knowledge base: languages, web, data, DevOps, networking, ML/AI | Tcl | active |
| [DockerWorkshop](#dockerworkshop) | Docker workshop: four hands-on challenges with slides | n/a | active |
| [nestjs101](#nestjs101) | NestJS basics: a tutorial README plus a small demo API | n/a | active |
| [node16](#node16) | Node.js 16 features: snippets and demos | JavaScript | archived |
| [node18_features_demos](#node18_features_demos) | Node.js 18 features demonstrated: fetch, web streams, HTTP timeouts, the native test runner | JavaScript | archived |
| [personal_code](#personal_code) | Archive of years of code: system design, AI/ML, Python, Rust, C++, NestJS, interview prep | Python | active |
| [saa_reverse_pagination](#saa_reverse_pagination) | Empty repository | n/a | archived |
| [staticWebAppAzureDemo](#staticwebappazuredemo) | Angular starter for Azure Static Web Apps | TypeScript | archived |
| [UdemyMLRegressions](#udemymlregressions) | Linear regression in JavaScript (Udemy ML-with-JS course practice) | JavaScript | archived |

## AI & LLM

### ai-voice-cover

[https://github.com/izaqyos/ai-voice-cover](https://github.com/izaqyos/ai-voice-cover) · Python · last push 2026-03-14

Five automated steps: Demucs separates vocals and instrumental, RVC is set up and trained on your voice sample, the song's vocals are converted, and ffmpeg mixes the result into `final_output.mp3`. Steps can be resumed individually.

**Stack:** Python, PyTorch, Demucs, RVC, ffmpeg

**Requirements**

- **macOS on Apple Silicon** (tested on M4 Pro)
- Python **3.10** (`brew install python@3.10`) and ffmpeg (`brew install ffmpeg`)
- A Demucs virtualenv at `./demucs-project/venv/` (**not in the repo**: create it first)
- Internet on the first run (clones RVC, downloads pretrained models) and about 4 GB free disk

**Usage**

```bash
# put the voice sample and the song in the project root, then:
python voice_cover.py          # output: final_output.mp3
```

**Notes**

- Input file names, pitch shift, epochs, batch size and mix volumes are constants at the top of `voice_cover.py`: edit them for your own files.


### propco-agent

[https://github.com/izaqyos/propco-agent](https://github.com/izaqyos/propco-agent) · Python · last push 2026-09-11 · MIT License

Ask, in English or Dutch, about a property ledger: P&L for a period, quarter vs last year, top tenants, a building's profile, anomalies. A LangGraph multi-agent workflow with CI, a 95% coverage gate, browser end-to-end tests and a live-model eval set. The README is a full design write-up (architecture, decisions, robustness, security, scaling).

**Stack:** Python 3.12, uv, LangGraph, Streamlit, Gemini or Ollama, Docker

**Requirements**

- Python **3.12** and [uv](https://docs.astral.sh/uv/)
- Either a **Gemini API key** or **Ollama** with `qwen3.5:9b`

**Install**

```bash
git clone https://github.com/izaqyos/propco-agent.git && cd propco-agent
uv sync --all-extras
cp .env.example .env   # PROPCO_LLM_PROVIDER=gemini + GOOGLE_API_KEY, or PROPCO_LLM_PROVIDER=ollama
```

**Usage**

```bash
make run            # http://localhost:8501
make check          # lint, types, tests (95% coverage gate)
make e2e-browser    # Playwright against a live server
make eval           # live question set against the configured model
```

**Notes**

- Live demo on Streamlit Community Cloud (link in the README). Deployment options (Streamlit Cloud, Docker, compose with an Ollama sidecar) are in `docs/DEPLOY.md`.


### python_rag_pdf

[https://github.com/izaqyos/python_rag_pdf](https://github.com/izaqyos/python_rag_pdf) · Python · last push 2026-09-04

Chat with your PDFs using a fully local RAG pipeline: PyPDF loading, recursive chunking (1024 chars, 100 overlap), Chroma vector search and a local Mistral model through Ollama. No cloud APIs; no data leaves the machine. When nothing relevant is retrieved, the model is told to say it doesn't know.

**Stack:** Python, Streamlit, LangChain, Ollama (Mistral), Chroma

**Requirements**

- [Ollama](https://ollama.com) with the `mistral` model pulled
- Python 3

**Install**

```bash
brew install ollama && ollama pull mistral
pip install -r requirements.txt
```

**Usage**

```bash
streamlit run app.py    # upload PDFs, wait for ingestion, ask questions
```


### small_lang_model

[https://github.com/izaqyos/small_lang_model](https://github.com/izaqyos/small_lang_model) · Python · last push 2026-03-03

How far can one laptop go? Three stages: (1) pre-train a ~50M-parameter Llama from scratch on 457K Python functions, (2) distill into Qwen2.5-Coder 0.5B/3B with synthetic data and LoRA, (3) convert to GGUF, quantize and publish to Ollama. Includes a presentation deck and a forward-pass simulator.

**Stack:** Python, MLX / mlx-lm, Hugging Face datasets, llama.cpp GGUF, Ollama

**Requirements**

- **Apple Silicon Mac** (MLX; trained on an M4 Pro with 48 GB)
- Python **3.10 or 3.11**
- Disk and time for training; Ollama for stage 3

**Install**

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

**Usage**

```bash
python src/data/prepare_python_corpus.py      # stage 1 data (code_search_net)
# stage 1 train, stage 2 LoRA (mlx_lm.lora / mlx_lm.fuse), stage 3 publish:
bash src/publish/convert_and_publish.sh
# exact per-stage commands and configs: see the README sections Stage 1-3
```


### toyMCP

[https://github.com/izaqyos/toyMCP](https://github.com/izaqyos/toyMCP) · JavaScript · last push 2026-10-14

A to-do list CRUD API following Model Context Protocol ideas (JSON-RPC 2.0 over HTTP) with PostgreSQL persistence, Swagger docs, unit/integration tests and a curl end-to-end script. An `agent-framework/` adds a natural-language front end that drives the server through an AI model.

**Stack:** Node.js, Express, PostgreSQL (Docker), Jest

**Requirements**

- Node.js (LTS) and npm
- Docker with Docker Compose
- `curl` and `jq` for the end-to-end script

**Install**

```bash
npm install
docker compose up -d db      # PostgreSQL container toymcp_db
```

**Usage**

```bash
npm start                    # http://localhost:3000/rpc, docs at /api-docs
npm test                     # unit + integration (needs the db container)
./run_full_test.sh           # clean DB + curl end-to-end run
./clean_start.sh             # reset the DB and start fresh
# agent: cd agent-framework && npm install && cp .env-example .env && npm run build
```


### triage_chain_of_experts

[https://github.com/izaqyos/triage_chain_of_experts](https://github.com/izaqyos/triage_chain_of_experts) · Python · last push 2026-11-14

A runnable sketch of a tiered bug-triage agent. A cheap classical stage (TF-IDF + LDA) classifies first; a small-LLM judge checks confident results; unsure ones fan out to a LangGraph chain of experts, then a second-opinion critic, and finally a human-review `interrupt()` when they disagree. Synthetic data only.

**Stack:** Python, LangGraph, scikit-learn, optional Anthropic API

**Requirements**

- Python 3 with a virtualenv
- Optional: `ANTHROPIC_API_KEY` for a real model (otherwise a deterministic offline stub is used)

**Install**

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/pip install langchain-anthropic   # only for a real model
```

**Usage**

```bash
.venv/bin/python graph.py            # offline: deterministic stub stands in for the LLM
.venv/bin/python graph.py --mermaid  # print the compiled graph
export ANTHROPIC_API_KEY=...         # real model; optional TRIAGE_MODEL (default claude-haiku-4-5)
```

**Notes**

- The README lists the deliberate gaps ("Known gaps") worth discussing in an interview.


### word_embeddings_demo

[https://github.com/izaqyos/word_embeddings_demo](https://github.com/izaqyos/word_embeddings_demo) · Python · last push 2026-10-14

A small script that loads pretrained fastText English word vectors and explores them (similar words, vector arithmetic). Based on a public gist (linked in the README).

**Stack:** Python

**Requirements**

- The fastText pretrained file `wiki.en.vec` (several GB) from https://fasttext.cc/docs/en/pretrained-vectors.html, **not in the repo**

**Install**

```bash
pip install -r requirements.txt
ln -s ~/Downloads/wiki.en.vec wiki.en.vec    # the downloaded vectors, next to the script
```

**Usage**

```bash
python word_embeddings_demo.py
```


## Backend & APIs

### JsonRPC

[https://github.com/izaqyos/JsonRPC](https://github.com/izaqyos/JsonRPC) · TypeScript · last push 2025-04-07

A JSON-RPC 2.0 service demonstrating CRUD end to end: Express server, a small client, Jest tests and interactive API docs (Swagger UI generated from an OpenAPI spec).

**Stack:** TypeScript, Node.js, Express, Jest, Swagger UI

**Requirements**

- Node.js 16+ and npm
- `curl` or HTTPie for the request scripts

**Install**

```bash
npm install
npm run build
```

**Usage**

```bash
npm start                  # server on http://localhost:5001
npm run start:client       # example client (second terminal)
./requests.sh              # curl examples (requests-httpie.sh for HTTPie)
npm test
```


### OrderProcessingSystemRepo

[https://github.com/izaqyos/OrderProcessingSystemRepo](https://github.com/izaqyos/OrderProcessingSystemRepo) · TypeScript · last push 2026-10-14

Order and Delivery microservices communicating over SQS FIFO queues (ElasticMQ locally), with JWT auth and polling-based status updates; real-time notifications are planned. Heavy on documentation: system design, implementation summary, demo guide, manual end-to-end testing guide.

**Stack:** TypeScript, Node.js, PostgreSQL, Redis, ElasticMQ (SQS), Docker Compose

**Requirements**

- Node.js and npm
- Docker with Docker Compose

**Install**

```bash
npm install
cp env.example .env
```

**Usage**

```bash
./scripts/manage-system.sh up       # infrastructure + both services
./scripts/health-check.sh
./scripts/manage-system.sh demo     # interactive demo
./scripts/manage-system.sh logs | status | down
# manual dev: npm run docker:up; ./scripts/setup-database.sh;
#             npm run dev:order (:3001); npm run dev:delivery (:3002)
```

**Notes**

- Start with `SYSTEM_DESIGN.md` and `DEMO_GUIDE.md`; `DOCUMENTATION_MAP.md` shows how the docs connect.


## Apps & games

### blackjack

[https://github.com/izaqyos/blackjack](https://github.com/izaqyos/blackjack) · Python · last push 2026-10-14 · **archived** · GNU Affero General Public License v3.0

A terminal blackjack game with a logger and tests.

**Stack:** Python 3

**Requirements**

- Python 3

**Usage**

```bash
python3 src/main.py              # the README writes `py3`, an alias for python3
python3 src/main.py --log=DEBUG
```


### pomodoro

[https://github.com/izaqyos/pomodoro](https://github.com/izaqyos/pomodoro) · Python · last push 2025-03-31

A Pomodoro timer with a task list, short and long breaks, and a stats page.

**Stack:** Python 3.10, Streamlit, conda

**Requirements**

- conda (Miniconda or Anaconda)
- Python 3.10

**Install**

```bash
conda create -n pomodoro python=3.10
source activate_env.sh
pip install -r requirements/dev.txt
```

**Usage**

```bash
streamlit run src/main.py                         # or ./run.sh
streamlit run src/main.py --server.runOnSave=true # auto-reload (./run.sh -w)
```


### RubiksCubeClaudeCode

[https://github.com/izaqyos/RubiksCubeClaudeCode](https://github.com/izaqyos/RubiksCubeClaudeCode) · TypeScript · last push 2025-07-15

A React + TypeScript Rubik's cube solver, created to demonstrate building an app with Claude Code. The rest of the README is the Create React App boilerplate.

**Stack:** TypeScript, React (Create React App)

**Requirements**

- Node.js and npm

**Install**

```bash
npm install
```

**Usage**

```bash
npm start        # http://localhost:3333 (port set in package.json)
npm test
npm run build
```


### SnakeGame

[https://github.com/izaqyos/SnakeGame](https://github.com/izaqyos/SnakeGame) · Java · last push 2026-11-20

The classic Snake game for Android, with user registration and login and high-score tracking in the Firebase Realtime Database. Includes architecture, flow-diagram and code-walkthrough documents (Markdown and PDF).

**Stack:** Java, Android Studio, Gradle, Firebase Realtime Database

**Requirements**

- Android Studio
- **Your own Firebase project**: the app needs its `google-services.json`

**Install**

```bash
# 1. open the project in Android Studio and sync Gradle
# 2. create a Firebase project, add the app, download google-services.json
# 3. replace app/google-services.json; enable Realtime Database (dev rules: read/write)
```

**Usage**

```bash
# Run > Run 'app' (emulator or device); the app starts at the login screen
```


## Tools & environment

### bash_scripts

[https://github.com/izaqyos/bash_scripts](https://github.com/izaqyos/bash_scripts) · Shell · last push 2026-10-14

Self-contained, documented scripts: `dir-diff`, `rsync-diff` and `rsync-dirs` for comparing and syncing folders; `secure-dir` and `create-empty-vault` for encrypted macOS disk images; key zeroizing; `rust_cleaner` for cargo build dirs; `search_git_repos`; `manage_backups`; plus test scripts for the sync tools. The README has a table of every script.

**Stack:** Bash (some scripts macOS-only)

**Requirements**

- Bash; per script: NVM, Rust/Cargo, Git, or macOS `hdiutil` for the vault scripts

**Install**

```bash
chmod +x *.sh
```

**Usage**

```bash
./dir-diff.sh <dirA> <dirB>
./rsync-dirs.sh ...           # see README for each script's options
```

**Notes**

- `search_git_repos.sh` reads `~/.search_git_repos.list` (or `REPO_LIST_FILE`): one `name, url, local_path` per line.
- `manage_backups.sh`: edit its `BACKUP_DIRS` array first.


### izaqyos

[https://github.com/izaqyos/izaqyos](https://github.com/izaqyos/izaqyos) · n/a · last push 2026-09-05

The README shown on the GitHub profile page (github.com/izaqyos): background, focus areas and highlighted projects.

**Live:** https://github.com/izaqyos


### repo-index

[https://github.com/izaqyos/repo-index](https://github.com/izaqyos/repo-index) · Python · last push 2026-11-30

The index you are reading. `generate.py` merges live GitHub metadata (via `gh`) with hand-written notes in `notes/public.toml` and renders this README. It refuses to write the README if a private repository would appear in it.

**Stack:** Python 3.11+ (standard library), GitHub CLI

**Requirements**

- Python 3.11+
- GitHub CLI, signed in (`gh auth login`)

**Usage**

```bash
python3 generate.py            # rebuild README.md
python3 generate.py --check    # exit 1 if a repo has no notes or README.md is stale
```

**Notes**

- Edit `notes/public.toml`, not README.md, then regenerate.


## Knowledge & notes

### personal_KB

[https://github.com/izaqyos/personal_KB](https://github.com/izaqyos/personal_KB) · Tcl · last push 2026-11-15

Years of engineering notes as plain text and Markdown, organized by topic with a table of contents in the README (programming languages, web, databases, DevOps and containers, system design, Unix, editors, networking and security, ML/AI, algorithms, interview prep). Includes agent workflow notes (`CLAUDE.md`).

**Stack:** Markdown and text

**Usage**

```bash
# browse on GitHub, or clone and grep:
git clone https://github.com/izaqyos/personal_KB.git && grep -ril "<topic>" personal_KB
```


## Learning & demos

### DockerWorkshop

[https://github.com/izaqyos/DockerWorkshop](https://github.com/izaqyos/DockerWorkshop) · n/a · last push 2021-12-05

Challenges from a Docker tech workshop (run containers, write a Dockerfile, compose, a bonus challenge), with the slides as a PDF.

**Stack:** Docker

**Requirements**

- Docker

**Usage**

```bash
docker run hello-world    # challenge 1.1; follow README.md
```


### nestjs101

[https://github.com/izaqyos/nestjs101](https://github.com/izaqyos/nestjs101) · n/a · last push 2020-10-19

Introduces NestJS concepts (controllers, providers, modules, DTOs and validation) in the README, with a matching demo app in `demo/`.

**Stack:** TypeScript, NestJS 6

**Requirements**

- Node.js and npm (NestJS 6 era, 2020: an older Node may be needed)

**Install**

```bash
cd demo && npm install
```

**Usage**

```bash
npm start              # ts-node src/main.ts
npm run start:dev      # watch mode
```


### node16

[https://github.com/izaqyos/node16](https://github.com/izaqyos/node16) · JavaScript · last push 2026-10-14 · **archived**

Small scripts for Node 16 features: AbortController, promise-based timers, WebCrypto, atob/btoa, ES2021 syntax, async iteration.

**Stack:** JavaScript, Node.js 16

**Requirements**

- Node.js 16+

**Usage**

```bash
node abortControllerDemo.mjs     # any of the demo files
```


### node18_features_demos

[https://github.com/izaqyos/node18_features_demos](https://github.com/izaqyos/node18_features_demos) · JavaScript · last push 2026-10-14 · **archived** · GNU General Public License v3.0

Runnable demos with a long write-up of Node 18 (and a Node 16 recap): global `fetch`, Web Streams, HTTP server timeouts, `import.meta`, the `node:test` runner (TAP output) and new V8 array methods.

**Stack:** JavaScript (ES modules), Node.js 18

**Requirements**

- Node.js 18+
- `npm install` for the Express-based demo

**Usage**

```bash
node fetch.mjs
node fetch-spec.mjs          # native test runner, TAP output
node httpTimeoutes.mjs       # needs: npm install (express)
```


### personal_code

[https://github.com/izaqyos/personal_code](https://github.com/izaqyos/personal_code) · Python · last push 2026-11-21

A large archive of code examples and projects: an order-processing system, LLM transformer components, an MCP server, Python practice curriculum, CCNA/CCNP networking material, Obsidian guides, a repo-cleaner tool, a quiz app, Rust and C++ concurrency examples, LeetCode solutions. The README lists featured projects with their paths.

**Stack:** TypeScript, Python, Rust, C++, Java, Go

**Requirements**

- Per project: Node.js 16+, Python 3.8+, Rust 1.70+, Docker, PostgreSQL

**Usage**

```bash
# each project has its own instructions; start with QUICK_START.md and the
# "Featured Projects" section of the README
```


### saa_reverse_pagination

[https://github.com/izaqyos/saa_reverse_pagination](https://github.com/izaqyos/saa_reverse_pagination) · n/a · last push 2024-07-17 · **archived**

This repository is empty (no commits).

**Notes**

- Candidate for deletion.


### staticWebAppAzureDemo

[https://github.com/izaqyos/staticWebAppAzureDemo](https://github.com/izaqyos/staticWebAppAzureDemo) · TypeScript · last push 2021-05-30 · **archived**

An Angular CLI starter app used to try Azure Static Web Apps deployment.

**Stack:** TypeScript, Angular

**Requirements**

- Node.js and npm. **Old Angular CLI** (`ng build --prod` was removed in newer Angular), so an older Node version may be needed

**Install**

```bash
npm install
```

**Usage**

```bash
npm start        # ng serve
```


### UdemyMLRegressions

[https://github.com/izaqyos/UdemyMLRegressions](https://github.com/izaqyos/UdemyMLRegressions) · JavaScript · last push 2022-02-13 · **archived**

Practice code from the Udemy course *Machine Learning with JavaScript*: CSV loading and linear regression on a cars dataset. No README content beyond the title.

**Stack:** JavaScript, Node.js

**Requirements**

- Node.js and npm

**Install**

```bash
npm install
```

**Usage**

```bash
node index.js
```


---

_Generated by [`generate.py`](generate.py) from live GitHub metadata plus hand-written notes ([`notes/public.toml`](notes/public.toml)). Edit the notes, not this file, then run `python3 generate.py`._
