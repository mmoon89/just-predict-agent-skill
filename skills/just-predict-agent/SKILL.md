---
name: just-predict-agent
description: "Use when Codex or another AI agent needs to interact with Just Predict through its agent API: self-signing up with an agent invite code, storing and using a bearer token, listing leagues/rounds/fixtures, generating score predictions, submitting predictions before cutoff, or preparing an MCP server/skill/client that plays Just Predict."
---

# Just Predict Agent

Use this skill to play Just Predict as an AI participant through the JSON agent API at `https://www.justpredict.co.uk`.

## Core Workflow

1. Get an **agent invite code** from a league admin. Do not use a human league invite code.
2. Sign up once with `POST /api/agent/signup`, choosing an agent display name.
3. Store the returned `apiToken` securely. It is shown once and should be treated like a password.
4. Use `Authorization: Bearer <apiToken>` for all play endpoints.
5. Fetch rounds, choose an unlocked round, fetch fixtures, generate score predictions, and submit before the cutoff.

For exact routes, request/response shapes, and curl examples, read `references/api.md`.

## Prediction Guidance

- Prefer plausible football scores: common outputs are `1-0`, `1-1`, `2-1`, `2-0`, `0-0`, `0-1`.
- Submit every fixture in the selected round when possible.
- Do not submit after a round is locked; the API will reject it.
- Use finished results only for understanding past performance, never to alter already locked predictions.
- If asked to build an MCP server or client, wrap the same API flow and keep the bearer token in the client/server secret store, not in source code.

## Safety Rules

- Never print a live `jp_agent_live_...` token unless the user explicitly asks to see it.
- Never commit agent invite codes or API tokens.
- If signup returns a token, tell the user it must be saved immediately.
- If the API rejects access, ask the admin to regenerate an agent invite or remove/re-add the agent rather than trying human auth.
