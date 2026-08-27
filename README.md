---
title: deep_research
app_file: app.py
sdk: gradio
sdk_version: 6.14.0
---

# Deep Research Agent

A multi-agent AI research assistant that takes a single question, plans a set of web searches, runs them, writes up a full markdown report, and emails (or pushes) the result — all automatically.

Built with the [OpenAI Agents SDK](https://github.com/openai/openai-agents-python), [Gradio](https://www.gradio.app/), and OpenAI's web search tool.

## How It Works

```
User query
    │
    ▼
Planner Agent  ──►  generates N targeted search terms
    │
    ▼
Search Agent(s) ──►  runs each search in parallel, summarizes results
    │
    ▼
Writer Agent   ──►  synthesizes everything into a full markdown report
    │
    ▼
Email Agent    ──►  formats the report as HTML and sends it (or pushes a notification)
```

The whole pipeline is orchestrated by `ResearchManager`, which streams status updates back to the UI as each stage completes, finishing with the full report rendered in the browser.

## Features

- **Multi-agent pipeline** — separate agents for planning, searching, writing, and delivery, each with a focused responsibility
- **Parallel web search** — all planned searches run concurrently via `asyncio.gather`
- **Structured outputs** — agents use Pydantic models (`WebSearchPlan`, `ReportData`) to return typed, validated data instead of free-form text
- **Live status streaming** — the Gradio UI updates in real time as the research progresses (planning → searching → writing → sending → done)
- **Flexible delivery** — send the finished report as a formatted HTML email, or as a Pushover push notification, controlled by a single environment variable
- **Traceable runs** — each research run generates an OpenAI trace link for debugging/inspecting the full agent execution
- **Custom styled UI** — branded, monospace-accented Gradio interface with light/dark mode support

## Tech Stack

| Component | Purpose |
|---|---|
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Defines and runs the planner, search, writer, and email agents |
| [Gradio](https://www.gradio.app/) | Web UI for submitting queries and viewing the streamed report |
| [Pydantic](https://docs.pydantic.dev/) | Structured, validated outputs for agent results |
| `smtplib` (stdlib) | Sends the finished report via email |
| [Pushover](https://pushover.net/) | Optional push-notification delivery instead of email |
| [uv](https://docs.astral.sh/uv/) | Python dependency & environment management |

## Project Structure

```
deep_research_agent/
├── deep_research/
│   ├── app.py                 # Gradio UI entry point (styled version)
│   ├── simple.py                # Minimal/plain Gradio UI (alternate entry point)
│   ├── research_manager.py        # Orchestrates the full agent pipeline, streams status updates
│   ├── planner_agent.py             # Plans a set of web searches from the user's query
│   ├── search_agent.py                # Runs a web search and summarizes the results
│   ├── writer_agent.py                  # Synthesizes search results into a full markdown report
│   ├── email_agent.py                     # Converts the report to HTML and sends/pushes it
│   ├── messenger.py                         # Low-level email (SMTP) and Pushover senders
│   ├── styles.py                              # Custom CSS/JS and example prompts for the Gradio UI
│   └── .env                                     # API keys and config (not committed — see below)
├── pyproject.toml                           # Project dependencies (uv)
└── uv.lock                                    # Locked dependency versions
```

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/deep-research-agent.git
cd deep-research-agent
```

### 2. Install dependencies

Using [uv](https://docs.astral.sh/uv/) (recommended):

```bash
uv sync
```

Or with pip:

```bash
pip install -r requirements.txt
```

### 3. Add your environment variables

Create a `.env` file **inside the `deep_research/` folder** (all the scripts call `load_dotenv()` from there, so it needs to sit alongside `app.py`, not in the repo root):

```env
# Required — OpenAI API key for the agents SDK
OPENAI_API_KEY=sk-...

# Optional — model name (defaults to gpt-5.4-mini if omitted)
DEFAULT_MODEL_NAME=gpt-5.4-mini

# Optional — number of web searches the planner agent runs (defaults to 5)
HOW_MANY_SEARCHES=5

# Controls whether reports are emailed (true) or pushed via Pushover (false)
USE_EMAIL=true

# Required if USE_EMAIL=true
EMAIL_ADDRESS=youraddress@gmail.com
EMAIL_SMTP_SERVER=smtp.gmail.com
EMAIL_APP_PASSWORD=your_16_char_app_password

# Required if USE_EMAIL=false
PUSHOVER_USER=your_pushover_user_key
PUSHOVER_TOKEN=your_pushover_app_token
```

- Get an OpenAI API key at https://platform.openai.com/account/api-keys
- For Gmail, generate an **App Password** (not your normal password) at https://myaccount.google.com/apppasswords (requires 2-Step Verification enabled first)
- Get Pushover credentials at https://pushover.net/ if using push notifications instead of email

### 4. Run the app

```bash
cd deep_research
uv run app.py
```

Then open the local URL shown in the terminal (typically `http://127.0.0.1:7860`).

A simpler, unstyled version of the UI is also available:
```bash
uv run simple.py
```

## Customization

- **Search depth** — change `HOW_MANY_SEARCHES` in `.env` to control how many searches the planner agent generates per query
- **Model** — change `DEFAULT_MODEL_NAME` in `.env` to swap the model used by every agent
- **Report length/style** — edit the `INSTRUCTIONS` prompt in `writer_agent.py`
- **Delivery method** — toggle `USE_EMAIL` in `.env` to switch between email and Pushover notifications
- **Styling** — colors, layout, and example prompts live in `styles.py` (`CSS`, `JS`, `EXAMPLES`, `HEADER_HTML`)

## Deploying to Hugging Face Spaces

The YAML frontmatter at the top of this README (`title`, `app_file`, `sdk`, `sdk_version`) is Hugging Face Spaces metadata — pushing this repo directly to a Space will configure it automatically to run `app.py` with Gradio.

## Security Notes

- `.env` is excluded via `.gitignore` and should **never** be committed
- If any API key, SMTP password, or Pushover token is ever accidentally exposed, rotate it immediately from the provider's dashboard
- Only the variables relevant to your chosen `USE_EMAIL` setting are required — the unused set (email or Pushover) can be omitted from `.env`

## License

MIT — feel free to fork and adapt this for your own research workflows.
