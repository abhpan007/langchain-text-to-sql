# LangChain Text-to-SQL Agent

**Author:** Abhi Pandya  
**Course:** MSBA AI in the Enterprise, Spring 2026

---

## Overview

Converts plain English questions into SQL queries and executes them directly against a PostgreSQL database using a LangChain ReAct agent. Includes a full data ingestion pipeline from SAP OData APIs into Supabase.

---

## How It Works

1. User asks a natural language question (e.g. *"What is the total sales value per product area?"*)
2. A LangChain **ReAct agent** (Reasoning + Acting) inspects the database schema
3. The agent generates the appropriate SQL query using GPT-4o-mini
4. The query is executed on the database
5. The result is returned as a natural language answer

The ReAct loop allows the agent to self-correct — if a query fails, it reasons about the error and retries with a corrected query.

---

## Project Structure

```
langchain-text-to-sql/
├── main.ipynb          # Main Text-to-SQL agent notebook
├── Assignment1.ipynb   # Extended notebook with SAP + H2O + Snowflake integration
├── .env.example        # Credential template
├── .gitignore
├── LICENSE
└── README.md
```

---

## Setup

```bash
# 1. Clone the repo
git clone https://github.com/abhpan007/langchain-text-to-sql.git
cd langchain-text-to-sql

# 2. Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install dependencies
pip install langchain-classic langchain-community langchain-openai sqlalchemy python-dotenv psycopg2-binary

# 4. Configure credentials
cp .env.example .env
# Edit .env and fill in your values
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | OpenAI API key (get at platform.openai.com) |
| `DATABASE_URI` | PostgreSQL connection string (e.g. Supabase) |
| `H2O_USER` / `H2O_PASSWORD` | H2O.ai server credentials (Assignment1 only) |
| `SNOWFLAKE_PASSWORD` | Snowflake account password (Assignment1 only) |

---

## Running

```bash
jupyter notebook main.ipynb
```

The notebook walks through:
1. Connecting to a Supabase PostgreSQL database
2. Ingesting SAP sales, inventory, and marketing data via OData APIs
3. Setting up the LangChain SQL agent
4. Running natural language queries against the data

---

## License

MIT — see [LICENSE](LICENSE)
