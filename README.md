# SkySuite plugin for Claude

SkySuite is automation software for commercial real estate firms. This plugin brings it into Claude:

- **The SkySuite connector**: your pipeline, deals, contacts, meetings, to-dos and saved knowledge, read and updated from Claude.
- **One skill** that tells Claude when to look things up in SkySuite: deals, people, meetings, to-dos, saved notes and your company's written guides.
- **In Claude Code only: the SkySuite bar**, plus optional rule checks and agent suggestions that are off until you turn them on (a small hooks module, described below).

The plugin holds no key or password. Each person signs in with their own SkySuite account the first time Claude uses it, and sees only what their SkySuite account can see.

## What this plugin sends and runs

- It connects to one server, the SkySuite connector at `https://api.skysuite.ai/api/mcp/client`, over HTTPS.
- Claude sends that server only the requests it makes with SkySuite tools (for example a search or a to-do update). The server returns data from your company's SkySuite account.
- Sign-in uses your own SkySuite account. The plugin stores no key or password.
- In Claude Code, it also runs one hooks module, `hooks/register.tsx`, inside Claude Code (no scripts, no other programs). It makes no network calls of its own: it only calls the SkySuite connector you signed in to, and keeps what it tracks for the current session only. Everything it does is listed in the next section. Claude apps that do not run hooks get the connector and the skill only.

## What the hooks module does (Claude Code)

- **Reads your company's skill list at the start of a session.** It calls the connector's `list_skills` tool (and `list_agents`, for the route note below). Nothing from them is added to the prompt, except the route note below when you turn it on (agent names, roles and skill names, each trimmed to one short line). The agent list is read only when the route note is on. If SkySuite cannot be reached, one pop-up says so, the bar shows why, and later prompts retry in the background with a growing pause (a prompt never waits).
- **Rule checks before sends, meetings and setup changes (off unless you set `SKYSUITE_GATES=on`).** They act on other connectors' tools, so they never run unless you ask for them. When on, if your company keeps a rules skill in SkySuite for a kind of work, Claude must open that skill before doing that work in this session:
  - an email or message through the Outlook, Microsoft 365, Teams, Slack or LinkedIn connectors (sends and posts, plus Outlook drafts; the exact tools are listed in `hooks/register.tsx`) waits for "Email Rules";
  - creating, changing or cancelling a meeting through the calendar or Microsoft 365 connectors waits for "Calendar Rules";
  - other connectors (for example Gmail or Google Calendar) are not checked;
  - a SkySuite setup change made through the SkySuite admin connector waits for "Standing Rules".

  A company skill whose name fits the job and ends in "Rules" or "Policy" (for example "Meeting Policy") also counts. A company with no such skill gets no check for that job. When a check stops an action, Claude is told which skill to open; once Claude opens it, the action goes ahead. If SkySuite cannot be reached and the skill was not opened earlier in the session, those actions stay blocked until it connects, because the rules cannot be read (a calendar invite, for example, emails its attendees).
- **Route note (a suggestion only; off unless you set `SKYSUITE_ROUTER=on`).** Your company's SkySuite agents are read live from SkySuite (each agent's name, role and the skills it owns). When a prompt you type clearly reads like one agent's work, a short note is added to Claude's context suggesting Claude read that agent's playbook and the skill that fits. The same note is shown to you word for word as a pop-up and kept in full in the Activity list, so nothing reaches Claude that you cannot see. Only prompts you type get a note. It reads: "[SkySuite route note, a suggestion only] This message looks like work for the company's <agent> agent. If it is, open <its playbook> before answering, and work the way it says. If it clearly is not, ignore this note. The person may always choose differently." A prompt that fits two agents, or none, gets no note; each agent is suggested at most once per session; slash commands get none. No agent or company names are built into the plugin.
- **The SkySuite bar above the prompt.** On the left, buttons that open SkySuite's screen in the chat on that tab: Deals, To-dos and Knowledge (pressing one sends a short request asking Claude to open that screen). On the right, an Activity button showing how full the context is; it opens a summary of what this session did with SkySuite (connection, each rule check and its skill, skills and pages opened, every change, each step).
- **A small tag** under each SkySuite tool call in the chat, and a pop-up when something is saved or changed in SkySuite.
- **`/skysuite-status`** prints the same summary as text.

### Switches

Both are environment variables and both are off by default.

- `SKYSUITE_GATES=on` turns the rule checks on. Leave it unset (or set it to `off`) to let every action through; the bar and `/skysuite-status` say when the checks are off.
- `SKYSUITE_ROUTER=on` turns the route note on.
- To turn the whole hooks module off, disable or uninstall the plugin in `/plugin`.

## Install

- **Claude (web, desktop, mobile):** Customize > Plugins, find SkySuite, and add it. Then connect the SkySuite connector and sign in.
- **Claude Code:** `/plugin marketplace add skysuite-ai/SkySuite-Claude-Plugin`, then `/plugin install skysuite@skysuite`.

## Tests

`claude plugin test .` runs the hooks module's tests in `tests/`.

## Support

https://skysuite.ai

Privacy: https://skysuite.ai/privacy
