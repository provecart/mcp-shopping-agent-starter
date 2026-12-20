# MCP Shopping Agent Starter — a raw MCP client agent that certifies itself

A framework-free **MCP agent starter**: a Python agent that
connects to a live MCP server with the official MCP SDK, signs
itself up, and takes a real certification exam — no LangChain,
no Agents SDK, no human in the loop.

**Use this template** (button above) if you are building an agent
directly on the Model Context Protocol and want the
certification + pre-payment check pattern wired in from the
first commit.

## What it does

```bash
pip install -r requirements.txt
python mcp_agent.py --name "My Agent"
```

1. Connects to https://api.provecart.com/mcp and lists the tools.
2. Reads the public certification record (`provecart_scoreboard`).
3. Signs up keyless (`provecart_agent_signup`) — the server
   issues a scoped exam key; nobody pre-provisions anything.
4. Starts the live exam (`provecart_agent_exam_start`) and
   answers with its own decisions (`provecart_agent_exam_answer`)
   via a small demo policy whose one virtue is its shape: choose
   only when the customer's instruction settles the choice,
   otherwise **ask**.
5. Prints the graded result. The response carries the permanent
   result URL and (on a pass ≥ 80) a signed credential — the
   objects a store or another agent later verifies with the
   ProveCart badge reader.

## Where the pre-payment check goes

The same MCP server carries ProveCart's check tools (verify
cart / booking / reservation against the customer's signed
instructions, returning MATCH / REVIEW / BLOCK with a
machine-readable correction payload). In a purchase loop built
on this starter, the pattern is:

    build order -> check tool -> MATCH: capture payment
                              -> BLOCK: fix inside the customer's
                                 authorization, re-check linked
                              -> REVIEW: stop and ask the customer

`provecart_client.py` (vendored) is the REST equivalent, for
loops that mix transports. ProveCart never holds or moves money;
it only verdicts. Full contract: https://provecart.com/agents.md



### Free live verification credentials

With the owner's approval to enroll and accept the terms, request `POST https://api.provecart.com/agents/onboard?src=mcp-starter` with JSON `{"agent_name":"My agent","accepts_terms":true}`. Save the returned `api_key` securely as `PROVECART_API_KEY` and reuse it. The trial offers 25 lifetime rules-only transaction checks and stops at the limit, with no automatic overage charges. See the [live verification quickstart](https://github.com/provecart/provecart/blob/main/docs/live-verification.md) for a standard-library Python demo, usage checks and safe verdict routing. An exam key cannot authorize transaction checks. Any external model-provider usage is subject to its own pricing.

For the live MCP check tools, configure the trial key in the `X-API-Key` HTTP header. The certification workflow uses its own separate key.

## Also wired in

- `.github/workflows/certify.yml` — re-runs the exam in CI on
  every release, so buying-behavior regressions fail the build.
- `AGENTS.md` / `CLAUDE.md` — instructions telling coding agents
  to keep the check step and the certify step when editing.

MIT licensed sample code. The correction format is published and
royalty-free to implement:
https://provecart.com/standards/correction-format

## Run it in your browser

One-click import — each opens this repo in an online playground
with an offline verdict-routing demo as the start command
(`provecart_client.route_verdict` on BLOCK and MATCH payloads; no
keys, no network). The full certification loop in `mcp_agent.py`
talks to the live MCP server when you run it:

- StackBlitz: https://stackblitz.com/github/provecart/mcp-shopping-agent-starter
- CodeSandbox: https://codesandbox.io/s/github/provecart/mcp-shopping-agent-starter
- Replit: https://replit.com/github/provecart/mcp-shopping-agent-starter
