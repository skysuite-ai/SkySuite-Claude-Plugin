# SkySuite plugin for Claude

SkySuite is automation software for commercial real estate firms. This plugin brings it into Claude:

- **The SkySuite connector**: your pipeline, deals, contacts, meetings, to-dos and saved knowledge, read and updated from Claude.
- **One skill** that tells Claude when to look things up in SkySuite: deals, people, meetings, to-dos, saved notes and your company's written guides.

The plugin holds no key or password. Each person signs in with their own SkySuite account the first time Claude uses it, and sees only what their SkySuite account can see.

## What this plugin sends and runs

- It runs no code on your computer: no hooks, no scripts.
- It connects to one server, the SkySuite connector at `https://api.skysuite.ai/api/mcp/client`, over HTTPS.
- Claude sends that server only the requests it makes with SkySuite tools (for example a search or a to-do update). The server returns data from your company's SkySuite account.
- Sign-in uses your own SkySuite account. The plugin stores no key or password.

## Install

- **Claude (web, desktop, mobile):** Customize > Plugins, find SkySuite, and add it. Then connect the SkySuite connector and sign in.
- **Claude Code:** `/plugin marketplace add skysuite-ai/SkySuite-Claude-Plugin`, then `/plugin install skysuite@skysuite`.

## Support

https://skysuite.ai

Privacy: https://skysuite.ai/privacy
