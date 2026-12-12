# Text-to-SQL AI Query Assistant

An AI-driven data exploration tool that translates complex natural language queries into optimized, executable PostgreSQL code via the Groq API, paired with interactive Streamlit dashboards.

## Overview

This project helps users query PostgreSQL databases using plain English and explore query results interactively through a web interface, complete with schema awareness, automated SQL error recovery, query history, and multi-format data exports.

## Tech Stack

- **Frontend / Dashboard:** Streamlit
- **Database:** PostgreSQL
- **LLM / AI Integration:** Groq API
- **Export Formats:** CSV, Excel, PDF, JSON

## Key Features

- **Natural Language to SQL:** Converts complex prompts into executable PostgreSQL queries via the Groq API.
- **Automated Schema Mapping:** Discovers and maps database schema details to support accurate query generation.
- **Self-Healing SQL Error Resolution:** Automatically detects and corrects SQL execution errors.
- **Query History:** Tracks previously run queries for easy reference and reuse.
- **Multi-Format Exports:** Export query outputs and results to CSV, Excel, PDF, and JSON.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd <your-project-folder>
2.Install dependencies
```bash
   pip install -r requirements.txt

3.Configure environment variables
Create a .env file (or configure system environment variables) with your Groq API key and PostgreSQL connection credentials (DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD).
4.Run the application
      streamlit run app.py

5.Project Structure
├── app.py
├── requirements.txt
├── .env.example
└── README.md
Future Improvements
Add built-in data visualization charts for returned SQL query results
Support read-only execution guardrails for production database safety
Enable saved query templates for recurring analytics workflows
