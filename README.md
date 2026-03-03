# LangChain Weather Agent

A LangChain/LangGraph agent that answers weather questions with a punny personality. Built as part of a Week 12 AI Agents course exercise.

## What It Does

- Answers current weather questions for any city using the WeatherAPI
- Automatically detects the user's location when needed
- Provides multi-day weather forecasts
- Responds with weather-related puns using Anthropic's Claude model

## Tech Stack

- [LangChain](https://python.langchain.com/) - Agent framework
- [LangGraph](https://langchain-ai.github.io/langgraph/) - ReAct agent runtime
- [langchain-anthropic](https://python.langchain.com/docs/integrations/chat/anthropic/) - Claude model integration
- [WeatherAPI](https://www.weatherapi.com/) - Live weather data
- Jupyter Notebook

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/virtualryder/weather_app_langchain.git
cd weather_app_langchain
```

### 2. Install dependencies

```bash
pip install langchain langchain-anthropic langgraph python-dotenv requests
```

### 3. Configure API keys

Copy `.env.example` to `.env` and fill in your keys:

```bash
cp .env.example .env
```

| Key | Where to get it |
|-----|----------------|
| `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com) |
| `WEATHERAPI_KEY` | [weatherapi.com](https://www.weatherapi.com) |

### 4. Run the notebook

Open `langchain_weather_agent_testing.ipynb` in Jupyter and run the cells top to bottom.

## Agent Tools

| Tool | Description |
|------|-------------|
| `get_weather_for_location` | Fetches current weather for a given city via WeatherAPI |
| `get_user_location` | Returns the current user's location from context |
| `get_weather_forecast` | Returns a multi-day forecast for a given city |

## Example Queries

```python
ask_weather_agent("What's the weather in Paris?")
ask_weather_agent("What's the weather where I am?", user_id="1")
ask_weather_agent("What's the forecast for Seattle this week?")
ask_weather_agent("What causes rain?")
```

## Key Concepts Demonstrated

- **ReAct pattern** - Agent reasons, acts with tools, and observes results in a loop
- **Tool chaining** - Agent automatically chains `get_user_location` → `get_weather_for_location`
- **Runtime context** - User context passed to tools to enable user-specific behavior
- **System prompts** - Defining agent personality and tool-use instructions
