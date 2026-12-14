# Installation and portability

Copy the complete `agent-context-optimizer/` directory, including references. Keep `SKILL.md` frontmatter portable (`name`, `description` only). Repository-level paths:

| Agent | Path |
| --- | --- |
| Codex | `.agents/skills/agent-context-optimizer/` |
| Claude Code | `.claude/skills/agent-context-optimizer/` |
| Google Antigravity | `.agents/skills/agent-context-optimizer/` |
| Devin web | `.agents/skills/agent-context-optimizer/` |
| Devin CLI / Desktop | `.devin/skills/agent-context-optimizer/` |

For multi-agent repos, use `.agents/skills` as canonical for Codex, Antigravity, and Devin web, and copy to Claude/Devin CLI paths when required. Symlinks may not work in all environments. Keep copies synchronized. Confirm host discovery before assuming invocation works. No host-specific frontmatter, permissions, hooks, or command syntax are required.

Example: `Use agent-context-optimizer in audit mode. Inventory AGENTS.md, CLAUDE.md, all skills and rules; classify claims and design an A/B/C ablation. Do not edit files or run paid evaluations.`

Official references:
- Codex: https://developers.openai.com/plugins/build/skills.md
- Claude Code: https://code.claude.com/docs/en/skills
- Antigravity: https://antigravity.google/docs/skills.md
- Devin web: https://docs.devin.ai/product-guides/skills
- Devin CLI: https://docs.devin.ai/cli/extensibility/skills/creating-skills
