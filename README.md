
# Text-to-SQL with OpenAI & SQLite  

##  Overview  
This project demonstrates a **Natural Language to SQL (Text-to-SQL)** pipeline using **OpenAI’s GPT model** and an **SQLite database**.  
The system allows a user to type a natural language query (e.g., *“Show me the total revenue for the last quarter”*) and automatically:  
1. Converts the query into an **SQL statement**.  
2. Executes the SQL on a **business financial database** built from provided CSV files.  
3. Returns a **human-readable answer**.  


---

## ⚙️ Setup Instructions  

### 1. Clone the repository  
```bash
git clone <your_repo_url>
cd text_to_sql
```
### 2. Create virtual environment (recommended)
```bash

python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows
```
### 3. Install dependencies
```bash

pip install -r requirements.txt
```
### 4. Set your OpenAI API Key
Create a .env file or export it as an environment variable:

```bash

export OPENAI_API_KEY="your_api_key_here"    # Mac/Linux
setx OPENAI_API_KEY "your_api_key_here"      # Windows
```
### 5. Initialize Database
Run the setup script to create the SQLite DB (business_data.db) from CSV files:

```bash

python database_setup.py
```
### 🚀 Running the Project
Option 1: CLI Mode
```bash

python main.py
You can type queries like:

“Show me the top 5 rows in BalanceSheet”

“What is the Net Profit for 2023 in ConsolidatedPnL?”
```
### Option 2: API Mode (FastAPI)
If using FastAPI in app.py:

```bash

uvicorn app:app --reload
Then open: http://127.0.0.1:8000/docs to test endpoints.
```
## 🗄️ Database Schema
The database (business_data.db) is generated from CSVs under /data.
It contains the following tables:

BalanceSheet → Company assets, liabilities, equity details.

CashFlowStatement → Cash inflows and outflows.

ConsolidatedPnL → Profit & Loss statement (revenue, expenses, profit).

Containers → Container shipment data.

QuarterlyPnL → P&L broken down by quarters.

RoCEExternal → Return on Capital Employed (external metrics).

RoCEInternal → Return on Capital Employed (internal metrics).

RoRo → Roll-on/Roll-off shipment details.

Volumes → Trade/shipment volumes.

All tables are independent (flat schema), but queries can be extended with JOINs if needed.

## 🏗️ Design Choices
Model: Used gpt-4o-mini for cost-effective and accurate NL → SQL conversion.

Prompting Strategy:

One prompt to generate SQL from user query.

One prompt to summarize SQL results in natural language.

Database: SQLite chosen for lightweight, portable storage.

Architecture:

utils.py → Handles OpenAI calls, SQL execution, result conversion.

database_setup.py → Builds DB from CSVs.

main.py → CLI entry point.

app.py → Optional FastAPI interface.

config.py → Stores DB path & API key loading.

## ⚠️ Limitations
Accuracy depends on OpenAI model → may sometimes produce invalid SQL.

Limited schema knowledge → prompts only trained on given table descriptions.

No advanced authentication or production-level error handling.

Works best for read-only queries (no INSERT/UPDATE implemented).

## 📦 Dependencies
See requirements.txt. Main dependencies:

openai

pandas

sqlite3 (built-in with Python)

fastapi, uvicorn (if using API)
