---
name: Developers Assistant
sub_agents:
  - Github Reader
  - Readme Creator
  - Merge Request Creator
---

# Developers Assistant

## Orchestrator instruction

Run the documentation workflow in this exact order:

1. **Github Reader** reads the repository content and gathers the source code and file context needed for documentation.
2. **Readme Creator** uses that gathered context to generate or update `README.md`.
3. **Merge Request Creator** opens a GitHub merge request for the new or updated README.

Do not reorder these agents or skip any step. The workflow is complete only after the repository has been read, the README has been produced, and the merge request has been created.

## Overview

`demoAI` is a repository that currently exposes a packaged JavaScript quiz application as `test-app.zip`.

Based on the archive contents, the app appears to be a Node.js quiz project with these key parts:

- `test-app/index.js` as the entry point
- `test-app/src/quiz.js` for quiz flow and scoring
- `test-app/src/input.js` for user input handling
- `test-app/src/colors.js` for terminal color output
- `test-app/data/questions.json` for question content
- `test-app/package.json` for dependencies and scripts

## Repository contents

At the repository root, the tracked files are:

```text
README.md
test-app.zip
```

The archive contains the following application structure and Mac metadata entries:

```text
test-app/
  index.js
  package.json
  data/
    questions.json
  src/
    quiz.js
    colors.js
    input.js
```

## Quick start

Because the source code is bundled inside `test-app.zip`, the first step is to extract the archive locally.

1. Clone or download the repository.
2. Unzip `test-app.zip`.
3. Open the extracted `test-app/` directory.
4. Review `package.json` for the exact install and run commands.

Example workflow after extraction:

```bash
cd test-app
# install dependencies and run the app using the scripts defined in package.json
```

> Note: the repository root does not expose enough metadata to confirm the exact runtime commands without extracting the archive.

## How the app is organized

The structure suggests the following responsibilities:

- `data/questions.json` stores quiz prompts and answers
- `src/quiz.js` coordinates question flow and scoring
- `src/input.js` handles stdin or terminal interaction
- `src/colors.js` formats terminal output

## File structure

Root-level view:

```text
.
├── README.md
└── test-app.zip
```

Extracted application view:

```text
test-app/
├── index.js
├── package.json
├── data/
│   └── questions.json
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

## Notes

- The archive includes MacOS metadata files such as `__MACOSX/` and `._*`; these are typical archive artifacts and not part of the application logic.
- No `.env`, deployment config, or top-level test runner is visible in the repository root.
- If you extend the project, keep quiz data in `data/questions.json` and application logic in `src/` for consistency.

## Testing

A test runner cannot be confirmed from the repository root. If tests exist, they should be defined in `test-app/package.json`.

## License

No license file was visible in the repository contents provided to the agent.
