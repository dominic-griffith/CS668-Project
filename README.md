## Group:

Dominic Griffith: 824503986

Tanishq Patil: 132639686

## Project Overview

This project is an LLM-based system for analyzing professional VALORANT data using the Liquipedia API (v3). The system uses structured tool calls to retrieve information about teams, players, and match performance, which allows for data-driven reasoning for tasks such as comparison and prediction.

The system is designed to ensure that the LLM operates strictly over tool-provided data, minimizing hallucinations while still allowing for inference over aggregated statistics.

An evaluation pipeline using a secondary LLM is used to score responses, providing metrics such as accuracy, tool usage effectiveness, and failure rate.

## Environment Overview
The system is built and tested on Google Colab.

Initially the Agent used tools defined in the colab notebook to access the Liquipedia DB to fetch data and generate appropriate responses. Later we migrated these tools to an MCP server which is hosted on google cloud.
#### About the MCP:
- **6 tools** exposing Liquipedia data:
  - `get_player_info` — player background, nationality, earnings
  - `get_team_info` — team region, status, creation date, earnings
  - `get_team_roster` — current active roster with roles and join dates
  - `get_tournament_matches` — fetches and caches all matches for a tournament
  - `get_team_stats` — win/loss record and scorelines from cached match data
  - `get_player_stats` — kills, deaths, ADR, KAST, agent pick rates from cached match data

- **SQLite caching** — API responses are stored locally on the server so repeated queries never hit the API twice. A pre-populated seed database (`cache_seed.db`) is baked into the Docker image so common queries are served instantly on startup

- **Rate limiter** — enforces a 65-second delay between API calls to stay within Liquipedia's 60 requests/hour limit

- **Bearer token authentication** — clients must provide a secret token to access the server, keeping the Liquipedia API key hidden from end users

- **GCP Cloud Run deployment** — containerized and deployed as a scalable, always-on cloud service with secrets managed via GCP Secret Manager

- **Static outbound IP via Cloud NAT** — routes all API traffic through a dedicated IP to avoid Liquipedia's IP-based rate limiting on shared cloud infrastructure

#### Why the MCP

- **Agent-agnostic interface** — any LLM framework (OpenAI, LangChain, Claude) can connect to the same server without duplicating tool logic
- **Single source of truth** — tools, caching, and rate limiting are managed in one place; updating the server updates every connected agent instantly
- **Separation of concerns** — the agent focuses on reasoning while the server handles data fetching, caching, and API constraints
- **Reusability** — the same server can serve multiple agents or applications simultaneously, such as a Colab notebook, a web app, or a chatbot
- **Scalability** — new tools or data sources can be added to the server without changing any agent code

## Data Overview

This project uses data from the Liquipedia API (v3) to analyze professional VALORANT matches, teams, and player performance. Prior to running the system, select tournament data was manually fetched and cached locally to reduce redundant API calls and improve performance. The system then provides tools for querying team history, player profiles and aggregated performance statistics. Additionally, all API calls through tools are cached. This also alows for results to be replicated with the use of the .db file. To comply with API usage guidelines and avoid rate limiting, a short delay is enforced between consecutive API requests.

Information in this project is up to date as of: 5/10/26
Cached data does not reflect updates beyond this date unless refreshed.

The following tournaments are currently included in the cached dataset:
- VCT 2026: China Kickoff
- VCT 2026: Americas Kickoff
- VCT 2026: EMEA Kickoff
- VCT 2026: Pacific Kickoff
- VALORANT Masters Santiago 2026
- VCT 2026: China Stage 1

## Requirements

- Python 3.10+
- Liquipedia API key
- OpenAI API key
- MCP API KEY

## Provided Files

- `main.ipynb` — main notebook
- `esports-agent/` — directory for server setup
- `QuestionAndAnswers.csv` — evaluation dataset
- `qa_results.csv` — generated agent responses for evaluation questions
- `evaluation_results.csv` — generated outputs
- `cache.db` — cached Liquipedia API data (optional; requires a Liquipedia API key to regenerate)

## How to Run

1. **Set up the MCP Server**
   - Navigate to the `esports-agent/` directory
   - Follow the setup instructions in its README (local or Cloud Run deployment)

2. **Configure API Keys (Colab)**
   - Add the following secrets in Google Colab:
     - `OPENAI_API_KEY`
     - `LIQUIPEDIA_API_KEY`
     - `VALORANT_MCP` - MCP Token (if using deployed server)
  - Add `cache.db` to "/content/drive/MyDrive/cache.db"
  - Add `QuestionAndAnswers.csv` to "/content/QuestionAndAnswers.csv"

3. **Run the Notebook**