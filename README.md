# NEPSE Market Agent

A web-based Nepal Stock Exchange (NEPSE) market analysis application built with **Python, FastAPI, SQLite, and Gemini AI**. It provides market and sector analysis, stock movement queries, historical price information, and a question-answering agent.

> **Important:** This project uses a self-created simulated dataset. Company names, ticker symbols, and prices do not represent actual live or historical NEPSE trading data. This project is for educational purposes only and is not investment advice.

## Features

- **Market analysis:** View sector performance and top gaining or losing stocks.
- **Stock history:** Retrieve historical price information for individual companies.
- **AI question answering:** Ask market-related questions using Gemini AI.
- **Rules-based fallback:** The agent can answer supported questions without an API key.
- **Web interface:** Access the application through a simple frontend.
- **REST API:** Explore endpoints through FastAPI Swagger documentation.
- **Automated tests:** Tests cover the agent, API, dataset, and database queries.

## Dataset

The project includes two CSV files:

- `companies.csv`: 39 fictional companies distributed across 13 sectors.
- `prices.csv`: 2,340 simulated daily price records covering 60 trading days, ending on November 26, 2026.

Each price record includes:

- Symbol
- Trade date
- Open price
- High price
- Low price
- Close price
- Trading volume

The dataset follows the NEPSE Sunday–Thursday trading schedule, skipping Fridays and Saturdays.

## Technology Stack

- Python
- FastAPI
- SQLite
- Pandas
- Google Gemini API
- HTML, CSS, and JavaScript
- Pytest

## Project Structure

```text
nepse-agent/
├── app/
│   ├── __init__.py
│   ├── agent.py
│   ├── db.py
│   ├── load_data.py
│   ├── main.py
│   └── queries.py
├── data/
│   ├── companies.csv
│   └── prices.csv
├── static/
│   └── index.html
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_agent.py
│   ├── test_api.py
│   ├── test_data.py
│   └── test_queries.py
├── .env.example
├── .gitignore
├── pyproject.toml
├── requirements.txt
├── uv.lock
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Narankhadka/nepse-market-agent.git
cd nepse-market-agent
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create your local environment file:

```bash
cp .env.example .env
```

To enable Gemini AI, add your API key to `.env`:

```env
GEMINI_API_KEY=your_gemini_api_key
```

The application can also run without a Gemini API key using its rules-based fallback.

### 5. Initialize the database

```bash
python -m app.load_data
```

### 6. Start the application

```bash
uvicorn app.main:app --reload
```

## Access the Application

Once the server is running:

- **Frontend:** http://127.0.0.1:8000/
- **API documentation:** http://127.0.0.1:8000/docs
- **Health check:** http://127.0.0.1:8000/health

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check application status |
| GET | `/sectors` | Retrieve sector performance |
| GET | `/sectors/{sector}/explain` | Explain sector performance |
| GET | `/movers` | Retrieve top gaining or losing stocks |
| GET | `/companies/{symbol}/history` | Retrieve company price history |
| POST | `/ask` | Ask the market analysis agent a question |

## How the Agent Works

The project supports two answering modes:

**1. Rules-based mode**

- Works without an external AI API.
- Identifies market-related keywords, sectors, stock symbols, and movement directions.
- Supports selected English and Nepali market keywords.
- Uses database query functions to generate answers.

**2. Gemini AI mode**

- Uses the Google Gemini API when `GEMINI_API_KEY` is configured.
- Uses database query tools to retrieve relevant market information.
- Falls back to rules-based answering if the AI request fails.

Both modes use the project's SQLite dataset rather than external live market data.

## Running Tests

Run the automated test suite:

```bash
pytest -v
```

The tests use a temporary SQLite database and do not modify the project's main database.

## Limitations

- All market data is simulated and does not represent actual NEPSE trading data.
- The application does not scrape or retrieve live market prices.
- AI responses depend on the configured Gemini API and model availability.
- The project is an educational prototype, not a financial advisory or trading system.

## Disclaimer

This project was developed for educational and internship assignment purposes. All company names, stock symbols, and market records are fictional or simulated. Do not use its output to make real investment decisions.
