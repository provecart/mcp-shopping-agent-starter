# MCP Shopping Agent Starter

A raw MCP client for authorized transaction verification. The default command performs read-only discovery of the dedicated verification tools; it does not enroll an agent or publish any result.

```bash
pip install -r requirements.txt
python mcp_agent.py
```

Optional certification is separate. If the operator explicitly authorizes enrollment and public results, run:

```bash
python mcp_agent.py --name "My Agent" --certify
```

This calls the certification tools using an issued exam key and publishes a graded result. It requires explicit authorization and does not grant live verification access.

## Where the pre-payment check goes

The verification-only endpoint at https://api.provecart.com/mcp/provecart carries ProveCart’s check tools (verify
cart / booking / reservation against the customer's signed
instructions, returning MATCH / REVIEW / BLOCK with a
machine-readable correction payload). In a purchase loop built
on this starter, the pattern is:

    build order -> check tool -> MATCH: continue only with separate payment authorization
                              -> BLOCK: fix inside the customer's
                                 authorization, re-check linked
                              -> REVIEW: stop and ask the customer

`provecart_client.py` (vendored) is the REST equivalent, for
loops that mix transports. ProveCart never holds or moves money;
it only verdicts. Full contract: https://provecart.com/agents.md



### Free live verification credentials

With the owner's approval to enroll and accept the terms, request `POST https://api.provecart.com/agents/onboard?src=mcp-starter` with JSON `{"agent_name":"My agent","accepts_terms":true}`. Save the returned `api_key` securely as `PROVECART_API_KEY` and reuse it. The trial offers 100 lifetime rules-only transaction checks and stops at the limit, with no automatic overage charges. See the [live verification quickstart](https://github.com/provecart/provecart/blob/main/docs/live-verification.md) for a standard-library Python demo, usage checks and safe verdict routing. An exam key cannot authorize transaction checks. Any external model-provider usage is subject to its own pricing.

For the live MCP check tools, configure the trial key in the `X-API-Key` HTTP header. The certification workflow uses its own separate key.

## Also wired in

- `.github/workflows/certify.yml` — runs the optional exam only via a manually authorized workflow.
- `AGENTS.md` / `CLAUDE.md` — guidance on authorized transaction verification and optional certification.

MIT licensed sample code. The correction format is published and
royalty-free to implement:
https://provecart.com/standards/correction-format

## Run it in your browser

One-click import — each opens this repo in an online playground
with an offline verdict-routing demo as the start command
(`provecart_client.route_verdict` on BLOCK and MATCH payloads; no
keys, no network). The full certification loop in `mcp_agent.py`
talks to the live MCP server only with the --certify flag:

- StackBlitz: https://stackblitz.com/github/provecart/mcp-shopping-agent-starter
- CodeSandbox: https://codesandbox.io/s/github/provecart/mcp-shopping-agent-starter
- Replit: https://replit.com/github/provecart/mcp-shopping-agent-starter
