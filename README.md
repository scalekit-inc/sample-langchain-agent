# LangChain Gmail agent with Scalekit

Let a LangChain agent read and send from each user's Gmail without writing OAuth code, using Scalekit AgentKit.

<!-- visual: terminal recording of first success: the Gmail authorization link, then "You: fetch my first unread email" and the agent's reply with sender and subject -->

[Run it with your agent](#run-it-with-your-agent) · [Run it yourself](#run-it-yourself) · [What's out of scope](#whats-out-of-scope) · [Next steps](#next-steps)

## Run it with your agent

Paste this into Claude Code, Cursor, Codex or any coding agent:

```text
Clone https://github.com/scalekit-inc/sample-langchain-agent and follow its AGENTS.md
to set it up and run it. Stop and ask me when you need my OpenAI and Scalekit keys,
and when I need to authorize Gmail in the browser.
```

Prefer to do it by hand? See [Run it yourself](#run-it-yourself).

## Run it yourself

You need Python 3.11+, [uv](https://docs.astral.sh/uv/) (or pip), an [OpenAI API key](https://platform.openai.com/api-keys) and a [Scalekit account](https://app.scalekit.com).

1. In the Scalekit dashboard, create a Gmail connection named `gmail` under **AgentKit** > **Connections**.

   ![Create a connection in the Scalekit dashboard](https://github.com/user-attachments/assets/98f7bbad-08a2-4a42-a9f8-c6301cfb72a1)

2. Clone the repo and add your keys:

   ```sh
   git clone https://github.com/scalekit-inc/sample-langchain-agent.git
   cd sample-langchain-agent
   cp .env.example .env
   ```

   Fill in each value in `.env`. Its comments say where to find them: the Scalekit values are under **Developers** > **Settings** > **API Credentials**.

3. Install and run:

   ```sh
   uv sync --frozen
   uv run main.py
   ```

   With pip instead: `python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt && python main.py`.

4. Open the authorization link the agent prints, approve Gmail access, and press Enter.

   <img src="https://github.com/user-attachments/assets/7dc55e87-a5c1-41e0-bb01-6803cb1ce391" alt="The agent prints a Gmail authorization link" style="max-width: 100%; height: auto;" />

5. Ask for an email:

   ```text
   You: fetch my first unread email
   ```

   The agent calls Gmail as you and replies with the email's sender and subject.

To try other apps, create their connections in the dashboard and add their names to `connection_names` in `main.py`. To act as a different user, change `user_name`.

## What's out of scope

This sample runs one hard-coded user in a terminal. It does not show a web app, mapping your own app's users to Scalekit identifiers, checking whether a user already connected before showing the link, or deploying the agent.

## Next steps

- [LangChain guide in the Scalekit docs](https://docs.scalekit.com/agentkit/examples/langchain/)
- [AgentKit quickstart](https://docs.scalekit.com/agentkit/quickstart/)
- [Scalekit docs for LLMs (llms.txt)](https://docs.scalekit.com/llms.txt)

## License

[MIT](LICENSE)
