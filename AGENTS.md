# AGENTS.md

- Keep provider-specific code out of generic UAIR packages.
- Implement only public `@uair/agent` or `@uair/builder` interfaces.
- Do not copy provider memory, prompts or checkpoints into UAIR History.
- Run `npm run build` before completing source changes.
