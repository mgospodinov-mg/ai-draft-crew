# AI-Draft-Crew

Draft-Crew is a CrewAI demo that turns a topic into a Markdown article. The script prints the finished article in the terminal.

## Agent workflow

```mermaid
flowchart LR
    topic[Article topic] --> planner["Agent: Content Planner"]
    planner -->|Outline and key points| writer["Agent: Content Writer"]
    writer -->|Article draft| editor["Agent: Editor"]
    editor -->|Proofread and revised| article[Final Markdown article]

    classDef agent fill:#dbeafe,stroke:#3b82f6,color:#172554
    class planner,writer,editor agent
```

## Prerequisites

- **Python 3.12** is required.
- Git and Bash.
- An OpenAI API key.

## Installation on Linux

```bash
git clone https://github.com/mgospodinov-mg/ai-draft-crew.git
cd ai-draft-crew

/usr/bin/python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip check
```

## Run the project

From the project directory, run the commands below and paste your API key when prompted. The prompt hides the key as you enter it.

```bash
export OPENAI_API_KEY=<put the key here>
source .venv/bin/activate
python main.py
```

To run the project again in the same terminal, use `.venv/bin/python main.py`. Set the key again when you open a new terminal.

