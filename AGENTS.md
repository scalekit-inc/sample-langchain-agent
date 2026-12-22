# AGENTS.md

A terminal LangChain agent (GPT-4o) that calls a user's Gmail through Scalekit AgentKit. The whole app is `main.py`.

## Setup and run

```sh
cp .env.example .env
uv sync --frozen
uv run main.py
```

Without uv: `python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt && python main.py`.

**Keys come from the human.** Stop after `cp .env.example .env` and ask them to fill `.env`; each placeholder's comment says where its value comes from. The keys stay with the human: they never pass through chat or into any other file.

**Before the first run**, the human's Scalekit dashboard needs a Gmail connection named `gmail` under **AgentKit** > **Connections**. `connection_names` in `main.py` must match that name exactly.

**The run is interactive.** It prints a Gmail authorization link, then waits for Enter. Hand the link to the human, wait until they have approved access in the browser, then press Enter.

**First success:** at the `You:` prompt, `fetch my first unread email` returns that email's sender and subject.

A `ScalekitException` at startup means `.env` still holds a placeholder or a wrong Scalekit value.
