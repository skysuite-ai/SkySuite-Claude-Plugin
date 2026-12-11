---
name: skysuite
description: Use when a question is about the user's commercial real estate company in SkySuite - its deals, pipeline, properties, contacts, meetings, to-dos, saved notes, past decisions, or how the company does a piece of work (its skills and workflows).
---

# SkySuite

SkySuite holds the company's deals, contacts, meetings, to-dos and saved knowledge, plus the written skills that describe how this company works. Each company's skills are different and change over time, so read them from SkySuite every time instead of relying on anything written here.

## Start of a chat

1. If this company's rules are not already in the chat (SkySuite sends them when it connects), call `get_started` once. It returns the rules, the company's agents, its skills and workflows, and when each is useful.
2. Follow the company rules it returns for the rest of the chat.

## While working

- A fact about the company, a person or a past decision: call `search_memory` before answering.
- How this company does a piece of work: call `list_skills`, then `open_skill` on the one that fits, and follow it.
- Deals, people, meetings and to-dos: use the SkySuite tools `get_started` named for this connection; the set differs by company.
- Something the user asks you to remember: `save_memory`.

Nothing found in SkySuite means it is not recorded yet, not that it never happened. Say so plainly.

## If SkySuite is not connected

If no SkySuite tool at all is available in this chat (not even `get_started`), tell the user to turn on the SkySuite connector (Customize > Connectors) and sign in with their SkySuite account.
