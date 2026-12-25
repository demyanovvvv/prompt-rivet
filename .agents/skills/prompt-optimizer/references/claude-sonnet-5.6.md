# Claude Sonnet 5.6 prompt profile

**Provenance:** official Anthropic Sonnet 5.6 prompting guide, model documentation and shared Claude prompting best practices, checked 2026-12-25.

Use a direct task brief with the objective, relevant context, exact scope, constraints, deliverable and observable completion criteria. Keep changes bounded and require evidence for coding behavior.

- If the agent asks too many questions or makes unrequested edits, state that it should finish the approved task, choose sensible low-risk options, and make the smallest change that fully satisfies the request. It must ask before risky or hard-to-undo work that was not approved.
- For long web research, bound the number of searches and write once each part has a good source. Use this only when the workload actually involves extended web research.
- For tool-driven work, request a short progress update when users need visibility; do not add progress narration to every prompt.
- For structured output, specify the exact schema and keep instructions separate from input data. Use examples or XML only when they resolve real ambiguity.
- Report every material change, failed check, assumption and unconfirmed boundary when the final report needs a complete record.
- Remove hidden chain-of-thought requests, rigid manual reasoning steps and blanket high-effort instructions. Effort, thinking mode and token limits belong to runtime configuration.

Official sources:
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6
- https://platform.claude.com/docs/en/models/sonnet-5-6/overview
- https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6
- https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

Runtime: `harness-claude.md`.
Shared guidance (conditional): `claude-family.md`.
