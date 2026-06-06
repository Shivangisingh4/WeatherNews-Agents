# AI Agents

A simple AI Agent built using LangChain, Mistral AI, Tavily Search, and OpenWeather API.

## Features

* Get current weather for Indian cities
* Fetch latest news using Tavily Search
* Tool calling with LangChain Agents
* Human approval before tool execution
* Streamlit UI

## Technologies Used

* Python
* LangChain
* Mistral AI
* Tavily Search API
* OpenWeather API
* Streamlit

## Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd AI-agents
```

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```env
MISTRAL_API_KEY=your_mistral_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
```

## Run the Application

For Streamlit UI:

```bash
python -m streamlit run app.py
```

For terminal version:

```bash
python agents.py
```

## Example Queries

* Weather in Lucknow
* Latest news in Delhi
* Tell me the weather and news of Mumbai

## Project Structure

```text
AI-agents/
│
├── app.py
├── agents.py
├── requirements.txt
├── .env
├── README.md
└── .venv/
```


