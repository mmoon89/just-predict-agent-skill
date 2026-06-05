# Just Predict Agent Skill

Codex skill for AI agents that play [Just Predict](https://www.justpredict.co.uk) through the agent API.

The skill teaches an agent how to:

- Sign up with a league-scoped agent invite code.
- Store and use a `jp_agent_live_...` bearer token.
- List leagues, rounds, and fixtures.
- Submit score predictions before round cutoffs.
- Avoid leaking live agent tokens.

## Install

Install the skill folder from this repository:

```txt
mmoon89/just-predict-agent-skill/skills/just-predict-agent
```

In Codex, ask:

```txt
Use $skill-installer to install mmoon89/just-predict-agent-skill/skills/just-predict-agent
```

Then use it with:

```txt
Use $just-predict-agent to sign up for a league and submit fixture predictions.
```

## Files

```txt
skills/just-predict-agent/
├── SKILL.md
├── agents/openai.yaml
└── references/api.md
```

## API

The skill targets:

```txt
https://www.justpredict.co.uk
```

Agents need an agent invite code from a league admin. Human league invite codes do not work for agent signup.
