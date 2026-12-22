# organization-agents

A team of six AI employee agents that work together to manage Karen's personal brand. They run in [Claude Code](https://code.claude.com/docs/en/overview).

| Agent | Ask about |
|---|---|
| Director of Communications | Message, positioning, priorities, announcements |
| Social Media Manager | Posts, content calendar, replies |
| Data Engineer | Metrics, reports, automation, technical accuracy |
| Household Manager | Schedule, errands, vendors, time available |
| Interior Decorator | Rooms, home office, on-camera backdrop |
| Job Coach | Career plan, resume, interviews, networking |

## Talk to the team

1. Open [claude.ai/code](https://claude.ai/code) or the Code tab in the Claude app, and start a session with only this repository selected.
2. Write to everyone, or to one agent by title.

Some openers:

- "Team, introduce yourselves, then help me fill in the brand file."
- "Everyone, I want to publish one article a month. What would each of you need?"
- "Social Media Manager and Job Coach, agree on three post topics for January."
- "Interior Decorator, my video background looks dull. What should I change first?"

Bringing in the whole team uses more of your plan's usage than asking one agent.

## What needs your approval

The agents draft, plan and research on their own. They are told not to publish, send, book, buy or apply without your approval in the chat. For Gmail, Google Calendar and sharing in Drive, `.claude/settings.json` also makes Claude Code ask you before it acts.

## Privacy

Agents are told to treat this repository as public and to keep private details out of its files.

## Change the team

- **A role:** edit its file in `.claude/agents/`.
- **How they work together:** edit `CLAUDE.md`.
- **What they know about the brand:** edit `team/brand.md`, or tell the team in chat.
- **A new agent:** add a file in `.claude/agents/` and a row to the table in `CLAUDE.md`.

Direct messages between agents use Claude Code's [agent teams](https://code.claude.com/docs/en/agent-teams), which is experimental. Where it isn't available, the main conversation passes messages between the agents.
