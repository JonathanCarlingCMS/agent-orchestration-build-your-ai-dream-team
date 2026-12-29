# Agent team

This team uses GitHub Copilot CLI in a Codespace to build Mona's Project Pulse dashboard. The agents share the repository context and use the project brief to divide and coordinate the work.

| Agent | Model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks the request into phases, delegates work to the specialist agents, manages file ownership and dependencies, and verifies the integrated result. It does not implement the dashboard itself. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and Project Pulse requirements, identifies edge cases and dependencies, and creates an ordered implementation plan with clear file assignments. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and data, including the HTML, JavaScript behavior, JSON project data, and required VS Code launch configuration within its assigned file scope. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard's visual direction and interaction experience, with a focus on accessibility, responsive layout, information hierarchy, project cards, status badges, and readable styling. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |

## Building Project Pulse

The Orchestrator starts with the [Project Pulse brief](../.github/project-pulse-brief.md) and asks the Planner to produce a practical implementation plan. The plan establishes the order of work and assigns file ownership so that overlapping changes do not conflict.

The Designer defines the layout and visual direction for `app/index.html` and `app/styles.css`, while the Coder implements the dashboard structure, project-data rendering, and static assets. The Coder also creates `.vscode/launch.json` for the **Run Project Pulse Dashboard** configuration, with `cwd` set to `${workspaceFolder}/app` and `index.html` opened when the app runs.

The Designer and Coder work in separate phases when their file scopes overlap, or in parallel only when dependencies and file ownership permit. The Orchestrator then reviews the integrated result to confirm that Project Pulse presents project names, owners, statuses, recent activity, priorities, and a polished responsive dashboard. Finally, the team reports validation results and any remaining risks without staging or committing changes.
