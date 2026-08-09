# ResearchMind — Multi-Agent Research System

Four specialized AI agents/chains built on **LangChain + OpenAI** collaborate to research any topic end-to-end: searching the web, scraping the best source, drafting a structured report, and critiquing the final result. Comes with both a **Streamlit web UI** and a **CLI pipeline**.

## Pipeline

| Step | Component | Role |
|---|---|---|
| 1 | **Search Agent** (`agents.py`) | Uses the `web_search` tool (Tavily) to gather recent, reliable info on the topic |
| 2 | **Reader Agent** (`agents.py`) | Uses the `scrape_url` tool to pull deep content from the most relevant URL |
| 3 | **Writer Chain** (`agents.py`) | Drafts a structured report: Introduction, Key Findings, Conclusion, Sources |
| 4 | **Critic Chain** (`agents.py`) | Scores the report (X/10), lists strengths, areas to improve, and a verdict |

## Project Structure

```
Multi-agent-research-system-main/
├── agents.py          # Agent builders (search, reader) + writer/critic LLM chains
├── tools.py            # web_search (Tavily) and scrape_url (BeautifulSoup) tools
├── pipeline.py          # CLI entry point — runs the 4-step pipeline in the terminal
├── app.py             # Streamlit UI — same pipeline with a styled dashboard
├── requirements.txt        # Python dependencies
└── .gitignore           # Ignores .env
```

## Requirements

- Python 3.10+
- OpenAI API key
- Tavily API key ([tavily.com](https://tavily.com))

## Setup

1. **Clone / extract the project**

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Add your API keys**

   Create a `.env` file in the project root:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   ```

## Usage

### Option A — CLI

```bash
python pipeline.py
```
You'll be prompted to enter a research topic; the pipeline runs all 4 steps and prints each stage's output to the terminal.

### Option B — Web UI (Streamlit)

```bash
streamlit run app.py
```
Opens a browser dashboard where you can:
- Enter a research topic
- Watch each pipeline step (Search → Reader → Writer → Critic) update live
- Read the final report rendered as Markdown
- Download the report as a `.md` file
- View raw Search/Reader agent output in collapsible panels

## Notes

- Default LLM: `gpt-4o-mini` (set in `agents.py`, `temperature=0`)
- `scrape_url` truncates page text to the first 3000 characters
- The reader agent is only given the first 800 characters of search results as context when picking a URL to scrape
- Make sure `.env` is present locally — it's excluded from version control via `.gitignore`

## Tech Stack

LangChain · LangChain-OpenAI · OpenAI API · Tavily Search · BeautifulSoup4 · Streamlit · Pydantic · Rich · Tenacity
