# AI Company Brochure Generator

An AI-powered tool that scrapes a company's website, automatically identifies the most relevant pages (About, Careers, Company info, etc.) using an LLM, and generates a clean, formatted Markdown brochure for prospective customers, investors, and recruits — with real-time streaming output in Jupyter Notebook.

## Features

- **Automated Web Scraping (`scraper.py`)**: Extracts clean page text (stripping `<script>`, `<style>`, `<img>`, and `<input>` tags) and collects all hyperlinks from a target URL using `BeautifulSoup` and `requests`.
- **Smart Link Selection (JSON Mode)**: Uses an LLM via OpenRouter (`google/gemini-2.5-flash-lite`) with structured JSON output (`response_format={"type": "json_object"}`) to filter out irrelevant links (privacy policies, terms of service, `mailto:` links) and keep high-value pages.
- **Multi-Page Context Aggregation**: Fetches and combines the landing page content with all AI-selected relevant subpages.
- **Markdown Brochure Generation & Streaming**: Supports both one-shot (`create_brochure`) and live-streaming (`stream_brochure`) Markdown rendering inside Jupyter Notebook (`IPython.display`).

## Project Structure

```text
brochure-generator/
├── day5.ipynb          # Main Jupyter Notebook (link selection, prompt building, brochure generation & streaming)
├── scraper.py          # Web scraping utilities (fetch_website_contents, fetch_website_links)
├── requirements.txt    # Python dependencies
├── .env.example        # Environment variable template
├── .gitignore          # Excludes .env, caches, and unrelated scratch files
└── README.md           # Project documentation
```

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/chiragmonga2007/brochure-generator.git
   cd brochure-generator
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure your API key**
   Create a `.env` file in the project root (you can copy `.env.example`):
   ```env
   OPENROUTER_API_KEY=your_openrouter_api_key_here
   ```

4. **Run the notebook**
   Open `day5.ipynb` in VS Code or JupyterLab, select your Python environment, and run the cells sequentially.

## Usage

Inside `day5.ipynb`, generate a brochure for any company website:

```python
# One-shot brochure generation
create_brochure("Hugging Face", "https://huggingface.com")

# Live-streamed brochure generation
stream_brochure("Hugging Face", "https://huggingface.com")
```

## Tech Stack

- **Python**
- **OpenAI Python SDK** (configured for [OpenRouter](https://openrouter.ai/))
- **BeautifulSoup4** & **Requests**
- **python-dotenv**
- **Jupyter / IPython**
