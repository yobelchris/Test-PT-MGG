# Requirements-to-documents workflow

The workflow is defined in [AGENTS.md](AGENTS.md). Use it with your existing coding agent in this
project; there is no separate Python program, model connection, or installation step.

Use this short conversation for each story:

1. **You:** "Read AGENTS.md and follow its workflow for RC-2."
   The agent analyzes RC-2 and creates its editable questions worksheet.
2. Answer the worksheet, then say **"I've answered the questions."**
   The agent reads your answers and adds follow-ups only if needed. Repeat this step as necessary.
3. When nothing blocks progress, the agent asks whether to update `ASSUMPTIONS.md` and build the
   documents and flowcharts for RC-2. Reply **"Yes."** It then creates and checks all four artifacts.

The conversation keeps the active story, so later replies do not need its ID. Start another story
by replacing RC-2 with its ID in the first prompt. Accepted assumptions or deferrals may let the
work proceed while nonblocking external confirmations remain recorded.

The agent compares sources, preserves your answers, records decisions, creates the two flowcharts
and two documents, and reviews coverage. It stops at document completion. Existing RC-1 work remains
in [docs/rc-1](docs/rc-1), and its decisions remain in [ASSUMPTIONS.md](ASSUMPTIONS.md).

`AGENTS.md` supplies instructions to the agent running your chat. It does not execute on its own,
enforce approval gates, or provide an independent automated validator. The former Python runner,
its tests, and its generated run records have been removed.
