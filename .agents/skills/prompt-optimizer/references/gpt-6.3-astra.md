# GPT-6.3 Astra prompt profile

**Provenance:** official GPT-6.3 Astra model and latest-model prompting guide, checked 2026-12-12. These recommendations are source-backed prompt-shaping guidance, not a measured quality claim for this optimizer or workload.

GPT-6.3 Astra is positioned for complex coding, visual design, research, and professional work. Start with the existing request and keep only the conventions, design requirements, output format, and context that materially affect the result. Use a concise brief with the outcome, decisive context, constraints, requested output, and observable completion evidence.

- Let the model reconsider suggestions that conflict with available evidence; if uncertain, investigate, and if wrong, correct the specific mistake.
- For unattended work, define how to verify the result and allow a scoped alternative when the chosen approach is blocked; ask before substituting a materially different result.
- Send progress updates at useful milestones when the host displays them; skip routine updates while nothing changes.
- Specify audience, tone, length, visual direction, or typography only when they affect the requested deliverable.
- Keep prompt shaping separate from reasoning effort, persistent reasoning, audio/video input, tools, service tiers, sampling, caching, and other API/runtime settings.
- Never request hidden chain-of-thought or add generic think-step-by-step scaffolding.

Official sources:
- https://developers.openai.com/api/docs/guides/latest-model
- https://developers.openai.com/api/docs/models/gpt-6.3-astra

Runtime/API settings: `harness-openai.md`.
