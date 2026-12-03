# CampusAccessCard

A Python command-line application for creating, validating, tracking and storing campus access-card requests, with an AI assistant that answers questions about the records the application holds.

Built by **Johnson Elaigwu Peter** and **Victoria Ada Abah** as a collaborative assignment.

---

## Overview

CampusAccessCard replaces a paper-and-spreadsheet process for campus access cards with a small, tested command-line application. Every request moves through an explicit lifecycle, invalid input is rejected before it is stored, and records persist between runs in a local JSON file.

The application also includes an optional AI assistant. It is given read-only tools that read the same stored records the CLI reads, so its answers describe the real state of the application instead of guessing.

## Problem being solved

Managing campus access cards by hand leads to misplaced records, duplicate entries, unclear card status, and delays between a request being made and a card being issued. A single structured workflow removes the ambiguity: a card cannot be issued before its request is approved, and a request cannot be marked returned before the card was issued.

## Key features

### Request management

- **Create a request** from a fellow ID and a card type (`visitor`, `student`, `staff`).
- **View a request** by its request ID (`A001`, `A002`, ...).
- **Approve a request** and record the approving officer's name.
- **Issue a card**, only after the request has been approved.
- **Return a card**, only after the card has been issued.
- **List all requests** with their current status.
- **Save and load** requests from `data/requests.json`, so records survive between runs.
- **Validate input**: empty or malformed fellow IDs, unknown card types, malformed request IDs, duplicate fellow IDs, and out-of-sequence workflow operations are rejected with a clear message.

### AI assistant

The main menu includes an **AI Assistant** option that answers plain-language questions about the stored records, for example:

- "What is the status of A001?"
- "Show all pending requests."
- "How many cards have been issued?"

How it works:

- The assistant is called through the **OpenRouter API** using the OpenAI-compatible Python SDK (`openai` with `base_url="https://openrouter.ai/api/v1"`).
- The model is given three **read-only** function tools, declared as JSON schemas and executed locally in `campus_access/ai_tools.py`:
  - `lookup_request(request_id)` finds one request by ID.
  - `list_requests_by_status(status)` lists requests, optionally filtered by status.
  - `get_request_statistics()` counts total requests and requests per status.
- The assistant may call tools for up to four rounds in a single question, so it can combine results before answering.
- The system instruction forbids it from inventing request IDs, statuses or statistics, and forbids it from claiming to approve, issue or return a card. There is no write tool, so the assistant cannot change data.
- Fields that are not needed for a status enquiry (such as the approver's name) are deliberately excluded from tool output.
- Questions are limited to 4,000 characters.

If no OpenRouter key is configured, the assistant asks for one at runtime with hidden input and stores it in the local `.env` file. If the AI cannot be reached, the rest of the application keeps working; the assistant reports that it is unavailable.

## Request lifecycle

```
requested → approved → issued → returned
```

A card cannot be issued before approval, and a request cannot be marked returned before the card has been issued.

## Card types

- `visitor`
- `student`
- `staff`

## Technologies used

| Area | Technology |
| --- | --- |
| Language | Python 3.10+ (standard library only for the core application) |
| Storage | JSON file (`data/requests.json`) |
| AI integration | OpenRouter API through the `openai` Python SDK, with JSON-schema function calling |
| Configuration | `python-dotenv`, environment variables in a local `.env` file |
| Testing | Python `unittest` |
| Version control | Git and GitHub |

## Project structure

```text
CampusAccessCard/
├── main.py                      # Entry point; prepares .venv and dependencies, then starts the menu
├── campus_access/
│   ├── __init__.py
│   ├── validation.py            # Fellow ID, card type, request ID and record validation
│   ├── storage.py               # In-memory requests, JSON save and load, request creation
│   ├── workflow.py              # approve → issue → return transitions and their rules
│   ├── cli.py                   # Main menu and user interaction
│   ├── ai_assistant.py          # OpenRouter client, system instruction, tool schemas, tool loop
│   ├── ai_tools.py              # The three read-only tools the assistant can call
│   └── ai_cli.py                # AI assistant session and OpenRouter key setup
├── tests/
│   ├── test_validation.py
│   ├── test_storage.py
│   ├── test_workflow.py
│   └── test_cli.py
├── docs/
│   ├── design-decisions.md
│   └── ai-learning-log.md
├── requirements.txt
├── .env.example
├── .gitignore
└── setup.sh
```

`data/requests.json` is created at runtime and is excluded from version control.

## Installation

### Requirements

- Python 3.10 or newer
- An OpenRouter API key (only for the AI assistant; the core application works without one)

### Automatic setup

```bash
python3 main.py
```

On first run this creates `.venv`, installs `requirements.txt`, copies `.env.example` to `.env` if needed, and then starts the application inside the virtual environment.

### Manual setup

```bash
git clone https://github.com/Elaigwu-Johnson259/CampusAccessCard.git
cd CampusAccessCard
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

## Configuration

The AI assistant reads two values from the project-root `.env` file:

```ini
OPENROUTER_API_KEY=your-openrouter-key
OPENROUTER_MODEL=openrouter/free
```

- Get a key from <https://openrouter.ai/keys>.
- `OPENROUTER_MODEL` defaults to `openrouter/free` if it is not set.
- `.env` is listed in `.gitignore` and must never be committed. Only `.env.example`, which contains no real key, is tracked.

## Running the application

```bash
python3 main.py
```

Then use the numbered menu:

```text
1. Create a request
2. View a request
3. Approve a request
4. Issue a card
5. Return a card
6. List all requests
7. Save requests
8. Save and exit
9. AI Assistant
```

Choose **9** to start an AI assistant session. Type `back` to return to the main menu.

## Tests

```bash
python -m unittest discover -s tests -v
```

The suite covers validation, storage, workflow rules and CLI behaviour. It runs offline and needs no API key. A local run at the time of writing completed **27 tests, all passing**.

## Current status

Working and usable as a command-line application. Core request management, validation, persistence and the read-only AI assistant are implemented and covered by tests. The project is a learning project rather than a production system, and it is not deployed as a web service.

## Known limitations

- Command-line only; there is no web or graphical interface.
- Single-user and single-machine: requests live in one local JSON file, and there is no locking or multi-user access control.
- Approver identity is a name typed by the operator, not an authenticated user account.
- The AI assistant is read-only by design and cannot approve, issue or return cards. It needs an OpenRouter key and an internet connection.
- `test_gemini_connection.py` is a leftover connectivity script from the earlier Gemini-based version of the assistant. It is not part of the application and is not covered by `requirements.txt`.

## Contributions

This was a two-person assignment. Both contributors worked in the same repository using Git, feature branches and pull requests.

- **Request management:** request creation, input validation, request ID generation, lookup and data storage.
- **Access workflow and CLI:** request approval, card issuance, card returns, workflow enforcement and the command-line interface.

The AI assistant builds on the same modules, calling the existing storage and validation functions through read-only tools.

Development used AI assistance for understanding Python concepts, debugging, tests and documentation. `docs/ai-learning-log.md` records where assistance was used and what was learned, and `docs/design-decisions.md` records the reasoning behind the structure.
