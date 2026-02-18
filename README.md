# Research Agent

A Python-based research assistant that uses OpenAI agents to plan, search, and synthesize reports on various topics.

## Features

- **Planner Agent**: Breaks down a research query into specific web search tasks.
- **Search Agent**: Performs web searches and summarizes findings.
- **Writer Agent**: Synthesizes search results into a comprehensive markdown report.
- **Manager**: Orchestrates the agents and manages the research workflow.
- **Traceability**: Generates OpenAI traces for debugging and monitoring.

## Prerequisites

- Python 3.10+
- OpenAI API Key

## Setup

1.  **Clone the repository** (if applicable) or navigate to the project directory.

2.  **Create and activate a virtual environment**:

    ```bash
    python3 -m venv .venv
    source .venv/bin/activate  # On Windows: .venv\Scripts\activate
    ```

3.  **Install dependencies**:

    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Environment Variables**:
    Create a `.env` file in the root directory and add your OpenAI API key:

    ```env
    OPENAI_API_KEY=your_api_key_here
    ```

## Usage

Run the main script to start the research agent:

```bash
python main.py
```

Follow the on-screen prompts to enter your research query.

### Automated Mode (for testing)

To run without interactive prompts (useful for testing or scripting):

```bash
EXAMPLES_INTERACTIVE_MODE=auto python main.py
```

## Project Structure

- `main.py`: Entry point of the application.
- `manager.py`: Manages the agent workflow.
- `research_agents/`: Contains the agent definitions.
  - `planner_agent.py`: Agent for planning search queries.
  - `search_agent.py`: Agent for performing web searches.
  - `writer_agent.py`: Agent for writing the final report.
- `printer.py`: Utility for pretty printing output.
