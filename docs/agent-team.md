# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer, turns the implementation plan into phases, assigns non-overlapping file scopes, sequences dependent work, and verifies the integrated result.
- **Definition:** `.github/agents/orchestrator.agent.md`

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical, file-scoped implementation plan. It does not write code.
- **Definition:** `.github/agents/planner.agent.md`

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, project-card presentation, status treatment, and CSS hooks.
- **Definition:** `.github/agents/designer.agent.md`

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the approved code and runnable-app configuration with clear structure, explicit errors, deterministic behavior, and focused validation.
- **Definition:** `.github/agents/coder.agent.md`
