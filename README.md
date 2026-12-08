<div align="center">

# 🎸 Awesome Vibe Coding

**A curated list of tools, guides & workflows for building software with AI.**

Ship ideas by describing them. curated, not exhaustive.

</div>

---

Vibe coding = leading AI agents to write, test, and refine code while you own the vision, the architecture, and the review. This list collects the tools and habits that actually work.

## 🧠 IDEs & Agents

| Tool | What it is |
|---|---|
| [Cursor](https://cursor.com) | AI-first code editor with codebase-aware chat and agent mode |
| [Claude Code](https://claude.com/claude-code) | Terminal-first coding agent from Anthropic |
| [GitHub Copilot](https://github.com/features/copilot) | Inline completions + agent chat inside VS Code / JetBrains |
| [Windsurf](https://windsurf.com) | Agentic editor with Cascade multi-file flows |
| [Zed](https://zed.dev) | Fast collaborative editor with AI assist built in |
| [Aider](https://aider.chat) | Open-source AI pair programmer in your terminal |
| [OpenAI Codex](https://openai.com/codex) | Cloud coding agent from OpenAI |
| [IMBA Wallet Agent MCP](https://github.com/IMBAwallet/agent-mcp) | MIT-licensed keyless Docs MCP + Ed25519 prepaid Spend MCP for virtual Visa/MC cards, 150+ eSIMs & ~20k gift cards (zero crypto withdrawals) |

## 🚀 App Builders (prompt → product)

| Tool | Best for |
|---|---|
| [Base44](https://base44.com) | Full-stack apps, agents & automations with built-in backend |
| [v0](https://v0.dev) | UI-first generation, great for frontends |
| [Lovable](https://lovable.dev) | Full-stack apps with instant deploy |
| [bolt.new](https://bolt.new) | In-browser full-stack builds on StackBlitz |
| [Replit Agent](https://replit.com) | Build + host + database in one workspace |
| [Manus](https://manus.im) | General AI agent that builds and ships web apps |

## 🗣️ Prompting that actually works

1. **State the outcome, not the code.** "Add rate limiting to the login route, 5 req/min per IP" beats pasting half a solution.
2. **Give context, not lectures.** Point the agent at the files that matter instead of describing everything.
3. **One step at a time.** Land a feature, run it, then push further. Long single-shot prompts drift.
4. **Ask for tests first.** Agent writes the test, you agree, then it implements to green.
5. **Keep a rules file.** Project conventions, stack choices, and style belong in AGENTS.md / CLAUDE.md / cursor rules — not repeated in every prompt.

## 🛠️ Workflows

- **Spec → scaffold → ship.** Draft a short spec (even bullet points), have the agent scaffold, then iterate in small loops.
- **Review like a senior.** Diff every change before accepting. Vibe coding still means *you* own the code.
- **Guardrails win.** Type checks, linters, CI, and tests are what let you move fast without breaking prod.
- **Version control everything.** Meaningful commits per loop, so you can roll back an agent gone rogue.

## 📚 Learn

- [Claude Code best practices](https://www.anthropic.com/engineering/claude-code-best-practices) — Anthropic's own guide to agentic coding
- [Cursor docs](https://docs.cursor.com) — rules, agents, and context patterns
- [Karpathy on vibe coding](https://x.com/karpathy/status/1886192184808173568) — the tweet that named it

## 🤝 Contributing

PRs welcome! Keep entries: real products (not vaporware), one-line "why it's good", correct links. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

MIT © Aayush Arora
