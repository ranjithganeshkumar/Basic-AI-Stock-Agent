# 📈 AI Stock Analysis Agent

An AI-powered Stock Analysis Agent built using **LangChain**, **Groq**, **Llama 3.3 70B Versatile**, and the **Alpha Vantage API**. The agent can retrieve stock market data, perform analysis, generate charts, and answer stock-related questions using natural language.

## 🚀 Features

### 📊 Stock Data Retrieval

* Latest stock price data
* Daily stock time series
* Weekly stock time series
* Historical stock data by date
* Open, High, Low, Close, and Volume information

### 📈 Stock Analysis

* Open Price Analysis
* High Price Analysis
* Low Price Analysis
* Close Price Analysis
* Automated chart generation using Matplotlib

### 🤖 AI Agent

* Built with LangChain Agents
* Powered by Groq's Llama 3.3 70B Versatile model
* Intelligent tool calling
* Natural language stock analysis
* Multi-tool workflow execution

## 🛠️ Tech Stack

* Python
* Google Colab
* LangChain
* LangGraph
* Groq API
* Llama 3.3 70B Versatile
* Alpha Vantage API
* Matplotlib
* Requests

## 📂 Project Structure

```text
AI-Stock-Analysis-Agent/
│
├── Basic_Ai_Stock_Agent.ipynb
├── README.md
├── requirements.txt
│
├── Generated Charts/
│   ├── Open Price Analysis.png
│   ├── High Price Analysis.png
│   ├── Low Price Analysis.png
│   └── Close Price Analysis.png
│
└── Tools/
    ├── Latest Stock Data Tool
    ├── Daily Time Series Tool
    ├── Weekly Time Series Tool
    ├── Stock Data By Date Tool
    └── Stock Analysis Tool
```

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/AI-Stock-Analysis-Agent.git

cd AI-Stock-Analysis-Agent
```

### Install Dependencies

```bash
pip install langchain
pip install langgraph
pip install langchain-groq
pip install matplotlib
pip install requests
```

## 🔑 API Setup

### Alpha Vantage API

Get a free API key from:

https://www.alphavantage.co/support/#api-key

```python
ALPHA_VANTAGE_API_KEY = "YOUR_ALPHA_VANTAGE_KEY"
```

### Groq API

Create a Groq account and generate an API key.

```python
GROQ_API_KEY = "YOUR_GROQ_API_KEY"
```

Initialize the model:

```python
from langchain.chat_models import init_chat_models

model=init_chat_model('llama-3.3-70b-versatile',api_key=groq_key,model_provider='groq')
```

## 🔧 Available Tools

### Latest Stock Data Tool

Returns the latest stock information for a given ticker symbol.

Example:

```text
Get the latest stock price of AAPL
```

### Daily Time Series Tool

Returns historical daily stock data.

### Weekly Time Series Tool

Returns historical weekly stock data.

### Stock Data by Date Tool

Returns stock information for a specific trading date.

Example:

```text
Get stock data for MSFT on 2025-06-10
```

### Stock Analysis Tool

Generates:

* Open Price Analysis Chart
* High Price Analysis Chart
* Low Price Analysis Chart
* Close Price Analysis Chart

## 💬 Example Queries

```text
What is the latest stock price of AAPL?

Show weekly stock data for TSLA.

Get stock data for MSFT on 2025-05-10.

Generate analysis charts for NVDA.

Analyze the recent performance of AAPL.
```

## 📊 Sample Output

The agent can generate stock analysis charts showing:

* Open Price Trends
* High Price Trends
* Low Price Trends
* Close Price Trends

using Matplotlib.

## 🎯 Future Improvements

* RSI Indicator
* MACD Indicator
* Bollinger Bands
* Moving Averages
* Company Overview Tool
* Earnings Analysis
* Stock News Tool
* News Sentiment Analysis
* Portfolio Analysis
* Risk Analysis
* LSTM Stock Price Prediction
* Candlestick Charts
* Multi-stock Comparison

## 📚 Learning Objectives

This project demonstrates:

* LangChain Tool Creation
* AI Agent Development
* Financial API Integration
* Tool Calling with LLMs
* Stock Market Data Analysis
* Chart Generation with Matplotlib
* Agent-Based Financial Workflows



## ⭐ Support

If you found this project useful, consider giving it a star on GitHub.
