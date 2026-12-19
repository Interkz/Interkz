# Emil Trausti Smyrilsson

Software developer in Iceland. I build the backend around LLMs (state, storage, integrations and checks) so that AI features hold up in real workflows. Most recently: a Python customer-service agent that ran in live support for over a year, and retrieval systems over insurance documents.

## Projects

| | What it shows |
|---|---|
| **[voice-task-control-plane](https://github.com/Interkz/voice-task-control-plane)** · Node | Exactly-once task delegation from a voice assistant to a coding agent: a unique key per delegation, compare-and-set state transitions, write-before-dispatch, fail-closed recovery after a crash, and separate execution and delivery state machines. 17 unit tests (concurrent starts, cancel mid-dispatch, crash mid-dispatch, double delivery) plus 10 replayed failure scenarios. |
| **[agent-flight-recorder](https://github.com/Interkz/agent-flight-recorder)** · Python, SQLite | Indexes Claude Code and Codex logs into SQLite without touching the source (read-only WAL copies, incremental stamps, per-file savepoints). Flags retry loops and unchecked "done" claims, and replays frozen turns as regression tests with held-out prompts. 21 tests; runs on bundled synthetic data. |
| **[friction-miner](https://github.com/Interkz/friction-miner)** · Python | Finds corrections and unfinished work in agent transcripts. An optional LLM judge must return schema-valid verdicts that quote the source word for word, and verdicts are cached under content-addressed keys. 74 tests, no runtime dependencies. |
| **[launatrausti](https://github.com/Interkz/launatrausti)** · Python, FastAPI | Salary transparency for Iceland from public data. Claude extracts wage costs and headcount from filed annual-report PDFs into SQLite. The app ranks employers, estimates salaries for job ads (occupation salary × company pay factor, with stated confidence) and calculates take-home pay. 119 tests.
| **[regulated-decision-support](https://github.com/Interkz/regulated-decision-support)** · Python | Insurance claim review where every recommendation cites its evidence. The server derives from the evidence whether sources conflict or the policy version is ambiguous, and refuses approval if so. 13 tests. Synthetic data; the model step is stubbed. |

Every project runs locally in a minute or two, with no API keys.

## Work

**dk software** (Iceland), 2023–2026: Consultant, then Software Developer, then Automation Project Lead.
- Built and deployed a Python AI customer-service agent: a hosted service integrating the OpenAI API, vector search and the help-desk API, over about 700 manuals, articles and internal documents that I cleaned, chunked and tagged into one authoritative knowledge base. It ran in live customer support for over a year, with continuous evaluation and improvement. I led delivery with about 20 consultants and managers across the company.
- .NET/C# business software and integrations. Contributed to routing help-desk tickets into the accounting system.

**VÍS insurance**, 2026
- Built an Azure retrieval and document-search prototype over insurance documents, and a call-transcription workflow that drafts Salesforce case summaries with an LLM.
- Wrote the cross-department AI plan that managers used to prioritise projects.

**Tools:** Python, C#/.NET, Node.js, SQLite, Azure, OpenAI and Anthropic APIs, vector search, Salesforce.

[LinkedIn](https://www.linkedin.com/in/emil-trausti-smyrilsson-63755b203)
