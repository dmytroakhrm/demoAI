---
name: Developers Assistant
sub-agents:
  - Github Reader
  - Readme Creator
  - Merge Request Creator
---

# Developers Assistant

## Orchestrator Instruction

The workflow must run in this exact order:

1. **Github Reader** reads the repository and gathers the source code and file context.
2. **Readme Creator** uses that context to generate or update `README.md`.
3. **Merge Request Creator** opens a GitHub merge request for the new or updated README.

Do not reorder, merge, or skip any of these sub-agents.

The workflow is complete only when all three steps have finished successfully.
