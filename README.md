# organization-agents

A team of seven AI employee agents that work together to manage Karen's personal brand and the home life around it. They run in [Claude Code](https://code.claude.com/docs/en/overview).

| Agent | Ask about |
|---|---|
| Director of Communications | Message, positioning, priorities, announcements |
| Marketing Manager | Visual branding, templates, graphics, thumbnails |
| Social Media Manager | Posts, content calendar, replies |
| Data Engineer | Metrics, reports, automation, technical accuracy |
| Household Manager | Schedule, errands, vendors, time available |
| Interior Decorator | Interior design at home, and room advice for filming |
| Job Coach | Career plan, resume, interviews, networking |

## Talk to the team

1. Open [claude.ai/code](https://claude.ai/code) or the Code tab in the Claude app, and start a session with only this repository selected.
2. Write to everyone, or to one agent by title.

Some openers:

- "Team, introduce yourselves, then help me fill in the brand file."
- "Everyone, I want to publish one article a month. What would each of you need?"
- "Social Media Manager and Job Coach, agree on three post topics for January."
- "Marketing Manager, design a cover template for my article series."
- "Interior Decorator and Household Manager, help me plan a room makeover."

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
