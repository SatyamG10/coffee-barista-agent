# Coffee Barista Agent

A beginner-friendly Retrieval-Augmented Generation (RAG) style agent built with the Google ADK platform.

This project simulates an AI barista for a coffee shop. The agent answers user questions, recommends drinks and pastries, and keeps its responses grounded in a local menu stored in `menu.json`.

## What This Project Does

- Uses `google-adk` to create an LLM-powered barista agent
- Retrieves menu data from a local JSON file through a tool function
- Restricts recommendations to real items available in the menu
- Considers tags, descriptions, and allergens before suggesting items
- Provides a simple chat interface with Streamlit

## Why This Counts as RAG

Traditional RAG usually retrieves external knowledge from documents, embeddings, or a vector database.

In this project, the retrieval layer is intentionally simple:

- The knowledge source is `menu.json`
- The tool `get_menu()` loads that data at runtime
- The agent uses the retrieved menu as grounding context before answering

So while this is not a full vector-search RAG pipeline, it is a good first step into grounded agent design using retrieval from structured data.

## Project Structure

- `agent.py` defines the Google ADK agent, the `get_menu()` tool, and the ADK app object
- `app.py` provides the Streamlit UI and handles chat interactions with the ADK runner
- `menu.json` stores the coffee shop menu, tags, pricing, and allergens
- `requirement.txt` contains the Python dependencies for the project

## How It Works

1. The user asks for a recommendation in the Streamlit chat UI.
2. The ADK runner sends the request to the barista agent.
3. The agent can call `get_menu()` to retrieve the menu from `menu.json`.
4. The model responds using only the available menu items.
5. The UI displays the answer and preserves conversation history in the current session.

## Agent Behavior

The agent is configured to:

- recommend only items that exist in the menu
- avoid suggesting unavailable items
- ask one clarifying question if the request is too vague
- use menu tags and allergen information when filtering recommendations
- maintain a friendly barista-style tone

## Tech Stack

- Python
- Google ADK
- Gemini model via ADK
- Streamlit
- JSON for structured menu data

## Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd coffee-barista-agent
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

This repo currently stores dependencies in `requirement.txt`.

```bash
pip install -r requirement.txt
```

### 4. Configure credentials

Make sure your Google ADK and Gemini access is configured in your environment before running the app.

Depending on your setup, this may include API keys or Google Cloud authentication required by `google-adk`.

## Run the App

```bash
streamlit run app.py
```

Then open the local Streamlit URL shown in your terminal.

## Example Questions

- "What dairy-free drinks do you recommend?"
- "I want something cold and strong."
- "Do you have any sweet vegan bakery items?"
- "What can I order if I want a sugar-free coffee?"

## Current Retrieval Source

The app currently retrieves from:

- a single local JSON file: `menu.json`

This keeps the project easy to understand while demonstrating the core idea of grounded generation.

## Possible Next Improvements

- move from JSON retrieval to document or vector database retrieval
- add embeddings-based semantic search
- support order-taking instead of recommendations only
- add conversation memory across sessions
- deploy the app to Streamlit Cloud or another hosting platform
- expand the menu into multiple files or a database

## Notes

- The model name is currently set in `agent.py`
- The UI uses `InMemoryRunner`, so chat state is session-based
- If the menu file cannot be loaded, the app shows an error
- The dependencies file appears to include a typo in the `streamlit` version line and may need cleanup before installation

## Learning Outcome

This project is a strong first example of how to build a grounded AI agent with Google ADK:

- define a tool
- retrieve structured knowledge at runtime
- constrain the model with instructions
- expose the agent through a simple frontend

If you are learning RAG and agent development, this is a solid foundation to build on.
