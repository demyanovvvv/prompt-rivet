# Claude Opus 5.6 prompt profile

**Provenance:** official Anthropic Opus 5.6 prompting guide, model documentation and shared Claude prompting best practices, checked 2026-12-25.

Keep existing Opus 5.5 prompts unless a concrete Opus 5.6 behavior calls for a change. Give substantial tasks a complete objective, relevant context, exact scope, constraints, observable done criteria and required checks. Keep the agent within that scope and let it continue authorized reversible work.

- For agentic coding, ask for a short plan or useful progress updates only when the product needs them; do not add progress narration by default.
- Keep search and document research focused. This guidance is for non-coding research and should not be copied into coding prompts without evidence that it helps.
- Ask for full detail only when the written deliverable is the complete record and omitted points would be harmful; otherwise keep the requested output concise.
- Use concrete evidence and behavior checks for coding and review. Preserve project checks without adding generic repeated review loops.
- Do not add `think hard`, `think step by step`, hidden-reasoning, or generic effort instructions. Effort, token limits, caching and thinking display belong to the runtime.

Official sources:
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
- https://platform.claude.com/docs/en/models/opus-5-6/overview
- https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6
- https://platform.claude.com/docs/en/models/opus-5-6/migration-guide
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

Runtime: `harness-claude.md`.
Shared guidance (conditional): `claude-family.md`.
