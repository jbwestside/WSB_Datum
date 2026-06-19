# WSB Datum

Westside Build's firm-aware assistant, packaged as a Claude plugin. It gives Claude the firm's project context, vocabulary, voice, and boundaries, so when a team member has their Microsoft 365 and Procore connectors connected, they can ask plain-language questions about real projects and get answers in WSB's language, grounded in real data, with sources.

## What is in version 0.1.0

- **skills/wsb-context**: the canonical project list, vocabulary, where data lives, and what a good status answer covers.
- **skills/wsb-conduct**: identity, voice, and the data-handling boundaries (the wall: outcomes, not internals).
- **commands/status**: `/wsb-datum:status [project]`, a WSB-shaped status pulling from Procore and email.
- **commands/digest**: `/wsb-datum:digest`, the few things across your projects that need you today.

Deliberately lean. No write actions, no tool triggers, no role logic yet. Those come later, once this foundation is trusted.

## How it works with connectors

The plugin does not contain the connectors. Each person connects their own Microsoft 365 (prebuilt, one click in settings) and, once it is built, the Procore connector, in their own Claude settings with their own logins. The plugin gives everyone the firm brain; the connectors give each person their own window into the live systems. Both are needed for a real answer.

The M365 connector alone already lets the plugin answer from a person's Outlook and the SharePoint knowledge base, so value lands before the Procore connector exists.

## Before company rollout, set two things

1. **Fill the project table** in `skills/wsb-context/SKILL.md` with the firm's real active projects and Procore numbers. The committed rows are placeholders. Once the Procore connector is live, the authoritative list comes from Procore.
2. **Confirm the assistant name.** Per the firm brand convention, the assistant presents as Goku inside WSB Datum. If the org workspace should instead present it transparently as Claude with WSB context, change the identity line in `skills/wsb-conduct/SKILL.md`.

## Install

Company-wide distribution is an admin action in the org workspace. To test locally first, point Claude at the plugin folder and reload plugins, then invoke a command with `/wsb-datum:status` or ask a plain-language project question.

## Structure

```
wsb-datum/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   ├── status.md
│   └── digest.md
├── skills/
│   ├── wsb-context/
│   │   └── SKILL.md
│   └── wsb-conduct/
│       └── SKILL.md
└── README.md
```
