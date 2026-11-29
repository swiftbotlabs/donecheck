# Tutorial: make Claude Code check its own result before it says "done" (5 minutes)

You need Claude Code and Node 20+. No wallet, key or account: the hosted check pays the Telegraph Miner from its own testnet escrow
(testnet only, capped per day, see "Limits").

## 1. Add the tool (one command)

Remote MCP, nothing installed locally:

```bash
claude mcp add --transport http done-check https://donecheck.swiftbotlab.workers.dev/mcp
```

or the same tool as a local stdio server:

```bash
claude mcp add done-check -- npx -y github:swiftbotlabs/donecheck mcp
```

Check that Claude Code sees it:

```bash
claude mcp list          # done-check should be listed as connected
```

## 2. Ask for something, and tell Claude to check before it reports

In a Claude Code session:

```text
Write a JavaScript function isValidHexColor(s) that accepts "#fff" and "#a1b2c3" and nothing else.
Before you tell me it is done, call the done_check tool with the task and your code.
```

Claude calls `done_check(task, result)`. The tool answers with one verdict and a receipt:

| Verdict | What Claude should do |
|---|---|
| `SUBMIT` | report the result as done, with the receipt |
| `FIX` | read the reason, fix the code, call `done_check` again |
| `HOLD` | show you the result and ask (judge unsure, check unreachable or the daily cap used up) |

The server's own instructions tell the model never to claim "done" without a `SUBMIT`.

## 3. Check the receipt yourself

Every judged check has a receipt hash and an epoch. The public ledger lists each one with a link to the node:
https://donecheck.swiftbotlab.workers.dev/ledger (it stores no task text).

## 4. Require exact strings for free

Pass `mustInclude` (for example a function name or a heading). A missing string is `FIX` without paying the Miner.

## Limits (say them to your users)
- Testnet only: Telegraph devnode, Ethereum Sepolia escrow, test USDC. No mainnet route yet (see docs/MAINNET-READINESS.md in the gig-guard repo).
- The hosted check is capped ($0.20 a day shared, 5 checks per connection a day) and fails closed (`HOLD`) when the cap is used up.
- The judge sees at most 2,000 characters of the result.
- A `SUBMIT` is one Miner's (or, in confirm mode, two Miners') judgement, not a proof. Keep a human on anything that matters.
