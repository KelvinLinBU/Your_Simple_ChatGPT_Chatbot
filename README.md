# Notebook ChatGPT Chatbot (Multi-Personality)

This project is a simple ChatGPT style chatbot that runs entirely inside a Jupyter notebook.  
It talks to the OpenAI API, remembers conversation history, and can switch between multiple "voices" with a single cell.

---

## Features

- Jupyter notebook based chat interface  
- Uses the OpenAI Chat Completions API with `gpt-4.1-mini`  
- Persistent conversation history via a `messages` list  
- Light "training" using system prompts and example Q&A  
- Easily switch between multiple personas by redefining `messages`  

---

## Requirements

You will need:

- Python 3.10 or higher  
- Jupyter Notebook or JupyterLab (or VS Code with Jupyter support)  
- An OpenAI account with an API key and billing enabled  
- The following Python packages:
  - `openai`
  - `python-dotenv`

The OpenAI API is a paid service. Each request consumes credits based on how many tokens you send and receive.  
Set up billing in your OpenAI dashboard and keep an eye on your usage.

---

## Project Structure

Suggested layout:

```text
notebook-chatbot/
  ├─ chatbot.ipynb           # main notebook with code and personas
  ├─ requirements.txt        # Python dependencies
  ├─ .env                    # your OpenAI API key (not committed)
  └─ README.md               # this file
