# ScrapeAI

A Streamlit web app that scrapes a website through Bright Data's Selenium Browser API, cleans the page body, and extracts only the information you describe using a local Ollama LLM (`llama3`).

Enter a URL → get readable page text → describe what you want → get just that data back.

## Features

- **Remote scraping via Bright Data SBR:** `scrape.py` connects to `brd.superproxy.io:9515` with Selenium's `ChromiumRemoteConnection` and waits for CAPTCHA solving (`Captcha.waitForSolve`) before reading the page source.
- **Body extraction and cleaning:** `extract_body_content()` isolates `<body>` with BeautifulSoup; `clean_body_content()` strips `<script>` / `<style>` and normalises blank lines.
- **DOM chunking:** `split_dom_content()` slices cleaned text into 6,000-character chunks so large pages fit the LLM context.
- **Local LLM extraction:** `parse.py` prompts `OllamaLLM(model="llama3")` via LangChain to return only directly matching text — empty string if nothing matches, no extra commentary.
- **Streamlit UI:** paste a URL, click **Scrape Site**, expand **View DOM Content** to inspect the cleaned text, then describe what to parse.

## Tech Stack

| Part | Tool |
|---|---|
| UI | Streamlit (`main.py`) |
| Scraping | Selenium + Bright Data Selenium Browser API |
| Parsing HTML | BeautifulSoup4 (with `lxml`, `html5lib`) |
| LLM | Ollama `llama3` via `langchain_ollama` |
| Config | `python-dotenv` (`.env`) |

## Project Structure

```
ScrapeAI/
├── main.py           # Streamlit app: URL input, scrape → clean → chunk flow
├── scrape.py         # Bright Data SBR scraping, body extraction, cleaning, chunking
├── parse.py          # Ollama extraction prompt and parse_with_ollama()
├── requirements.txt  # Python dependencies
├── .env.example      # Copy to .env and fill in Bright Data credentials
├── .gitignore        # Ignores .env, __pycache__, .venv/
└── README.md         # This file
```

## Prerequisites

- Python 3.9+
- A Bright Data account with Selenium Browser API access (username + password for your zone)
- [Ollama](https://ollama.com/) installed locally with the `llama3` model pulled:
  ```bash
  ollama pull llama3
  ollama serve
  ```

## Setup

```bash
git clone https://github.com/Rohithsilent/ScrapeAI.git
cd ScrapeAI

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt

cp .env.example .env             # then edit .env
```

In `.env` set:

```dotenv
BRIGHTDATA_USERNAME=<your Bright Data username>
BRIGHTDATA_PASSWORD=<your Bright Data zone password>
```

> Never commit `.env` or real credentials. `scrape.py` reads them from the environment and fails fast with `Set BRIGHTDATA_USERNAME and BRIGHTDATA_PASSWORD in the environment or a local .env file` if they are missing. `.gitignore` already ignores `.env`.

## Usage

```bash
streamlit run main.py
```

1. Paste a website URL in **Enter a Website URL**.
2. Click **Scrape Site** — the page is fetched through Bright Data and cleaned.
3. Expand **View DOM Content** to check the extracted text.
4. Type a description such as `List all product prices on this page` in **Describe what you want to parse?** and click **Parse Content**.

## How It Works

1. **Scrape:** `scrape_website(url)` opens the URL in a remote Chrome via Bright Data, waits for CAPTCHA solve, and returns raw HTML.
2. **Extract + clean:** BeautifulSoup keeps `<body>` only, removes scripts/styles, and collapses empty lines.
3. **Chunk:** The text is split into 6,000-char chunks (`split_dom_content`).
4. **Parse:** Each chunk is sent to `parse_with_ollama()` with a strict prompt — extract only matching data, return `''` if none, no explanations.

## Configuration

| Variable | Required | Description |
|---|---|---|
| `BRIGHTDATA_USERNAME` | Yes | Bright Data Selenium Browser API username |
| `BRIGHTDATA_PASSWORD` | Yes | Bright Data zone password |

The SBR endpoint (`https://<username>:<password>@brd.superproxy.io:9515`) is built in `scrape.py` from these variables.

## Limitations

- Requires valid Bright Data credentials and an active zone — scraping fails without them.
- Requires a running local Ollama instance with `llama3`.
- `main.py` currently ends after chunking the cleaned content; the parsed-result display step is not yet wired end-to-end in the UI.
- `chromedriver.exe` is kept in the repo root; the app itself uses the remote Bright Data driver, so the local driver is not required for the SBR flow.

## License

No license file is present in this repository yet.
