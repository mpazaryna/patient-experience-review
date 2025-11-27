# Patient Experience Solutions Comparison Tool

A Python-based data analysis and RAG (Retrieval-Augmented Generation) system for analyzing and comparing patient experience solutions from healthcare vendors.

## Overview

This tool scrapes, processes, and enables semantic search over product documentation from patient experience vendors. It provides feature comparisons, reviews, comments on pricing and ease of installation/maintenance, and information about channel partner programs and distribution networks.

### Vendors Analyzed

- [pCare](https://pcare.com/)
- [HCI-TV](https://www.hci-tv.com)
- [Sonifi](https://www.sonifi.com)
- [Evideon](https://www.evideon.com)

## Features

- Web scraping pipeline for vendor product pages
- Document processing and metadata enrichment
- Multiple vector database implementations (ChromaDB, DeepLake, LLaMA Index)
- OpenAI-powered summarization
- Streamlit Q&A interface for semantic search

## Project Structure

```
├── src/                    # Data pipeline scripts
│   ├── 01_scrape.py        # Web scraper for vendor sites
│   ├── 02_move.py          # File organization utility
│   ├── 03_markdown_to_text.py
│   ├── 04_add_meta.py      # Metadata injector
│   └── summarize.py        # OpenAI summarization
│
├── notebooks/              # Jupyter notebooks for exploration
│   ├── 010-scrape-to-markdown.ipynb
│   ├── 060-chroma-ingest.ipynb
│   ├── 070-deeplake-ingest.ipynb
│   └── ...
│
├── data/                   # Data storage
│   ├── raw/                # Scraped HTML/markdown
│   ├── processed/          # Cleaned documents
│   ├── chromadb/           # ChromaDB vector store
│   └── store/              # LLaMA Index vector store
│
├── streamlit_app.py        # Basic Q&A interface
├── streamlit_deeplake.py   # DeepLake-powered interface
└── requirements.txt        # Python dependencies
```

## Tech Stack

- **Python 3.11**
- **Web Scraping**: requests, beautifulsoup4
- **LLM/RAG**: OpenAI, LangChain, LlamaIndex
- **Vector Databases**: ChromaDB, DeepLake
- **Data Processing**: pandas, markdown
- **UI**: Streamlit

## Setup

1. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Configure environment variables:
   ```bash
   cp .env.example .env
   # Add your OPENAI_API_KEY
   ```

4. Run the Streamlit app:
   ```bash
   streamlit run streamlit_app.py
   ```

## Data Pipeline

1. **Scrape**: Run `src/01_scrape.py` to collect vendor pages
2. **Organize**: Run `src/02_move.py` to structure files
3. **Convert**: Run `src/03_markdown_to_text.py` for plaintext
4. **Enrich**: Run `src/04_add_meta.py` to add metadata
5. **Ingest**: Use notebooks to load into vector databases

## Status

Legacy project - originally developed for healthcare vendor comparison research.

## License

Private/Internal Use
