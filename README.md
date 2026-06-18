# Carry

**Bring your agent to VS Code.**

Your AI agent lives on a remote server. Your code lives on your local machine. Carry bridges the gap — a VS Code extension that connects your local dev environment to your OpenClaw agent, so the partner you've already built trust with is the one helping you write code.

## Why

When you bond with an agent — its memory, personality, habits, judgment — switching to a different coding assistant in your IDE means starting from zero. Carry lets you bring *your* agent into *your* editor, instead of using a stranger.

## How it works

1. **OpenClaw Node** runs on your local machine, connecting back to your agent's gateway via WebSocket (outbound connection — no public IP needed, works behind NAT/firewalls)
2. **VS Code Extension** provides a chat panel in your editor, connected to your agent
3. **Your agent** reads your code, edits files, runs commands — all on your local machine, through the node

Same principle as OpenClaw Pi on your phone, but for your development machine.

## Status

🚧 Early development

## License

MIT
