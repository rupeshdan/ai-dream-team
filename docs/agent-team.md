# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team building Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the specialists without implementing code itself. Turns the plan into phases with explicit file ownership and dependencies, delegates work, and verifies the integrated result. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository, documentation, dependencies, and edge cases. Produces an implementation plan with file assignments, sequencing, risks, and validation expectations; does not write code. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements dashboard code and logic, fixes bugs, and validates changes within assigned files. When assigned, creates runnable app support such as `.vscode/launch.json` to open the dashboard's `index.html` from the `app` directory. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Handles UI/UX, accessibility, information hierarchy, interaction flow, and responsive styling. Creates a polished dashboard with project cards, status badges, clear priorities, and readable spacing. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |

The Orchestrator starts with the Planner's plan, then assigns scoped work to the Coder and Designer. Tasks run in parallel only when their file scopes do not overlap and there are no data dependencies; dependent or overlapping work runs sequentially. The learner controls staging, commits, and pushes through Copilot CLI prompts; the agents do not perform those git operations.
