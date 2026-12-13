# Chatbot

An LLM chatbot built with LangGraph and a Streamlit chat interface.

## Project status

In progress.

## Features

- Streamlit chat UI with user and assistant message history.
- LangGraph conversation state with in-memory checkpointing to retain conversation context.
- Separate conversation threads for each Streamlit session.
- DeepSeek Chat API integration through `langchain-openai`.

## Setup

Install the required packages in your Python environment:

```bash
pip install streamlit langgraph langchain-core langchain-openai python-dotenv
```

Set your DeepSeek API key in a `.env` file at the repository root:

```env
DEEPSEEK_API_KEY=your_api_key
```

Do not commit `.env` or share your API key.

## Run the UI

From the repository root, start the Streamlit app:

```bash
streamlit run chatbot/frontend.py
```
