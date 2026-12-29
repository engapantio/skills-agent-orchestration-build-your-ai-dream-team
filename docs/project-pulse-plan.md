# Mona's Project Pulse dashboard implementation plan

## Summary

Build a small static Project Pulse dashboard that gives Mona's contributors a quick, polished view of project activity, ownership, status, priority, and recent work. The implementation is limited to `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`. The Orchestrator should coordinate the specialists, keep file ownership unambiguous, use the plan to phase the work, and verify the integrated result.

Repository context:

- `.github/project-pulse-brief.md` defines the product and required file set.
- `.github/agents/orchestrator.agent.md`, `designer.agent.md`, and `coder.agent.md` define the responsibilities and Git rules.
- The app is static; it will not require a package manager or build step.
- The VS Code launch configuration must use `python3 -m http.server 5500`, serve from `app/`, and open `http://localhost:%s/index.html`.

## Ordered implementation steps

1. **Establish the data contract**
   - The Coder and Designer agree on the minimum project fields and how status and priority will appear.
   - Define `app/project-data.json` with a top-level `projects` array.
   - Each project must contain `name`, `owner`, `status`, `recentActivity`, and `priority`.

2. **Create the visual direction**
   - The Designer produces a dashboard information hierarchy and responsive design direction.
   - Define visible project cards, clear status badges, priority treatment, readable typography, consistent spacing, and accessible contrast.
   - Specify deterministic hooks `.dashboard` and `.project-card` so the Coder can integrate markup and the validator can find the required selectors.

3. **Implement the static app**
   - The Coder creates `app/index.html`, `app/project-data.json`, and later integrates the Designer's `app/styles.css`.
   - The page title must be exactly **Project Pulse**.
   - The HTML must reference `styles.css` and `project-data.json`, load or fetch the data, and render one element with the `project-card` class for each project.
   - Each card must visibly show status, recentActivity, and priority, plus name and owner.

4. **Polish and integrate the dashboard**
   - The Designer owns the final visual implementation in `app/styles.css`.
   - The styles must include `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, clear status and priority affordances, and a responsive layout.
   - The Coder verifies that the HTML hooks and data field names match the stylesheet and renderer.

5. **Create runnable launch support**
   - The Coder creates `.vscode/launch.json` as strict JSON with no comments.
   - Name the configuration **Run Project Pulse Dashboard**.
   - Set the working directory to `${workspaceFolder}/app`, run `python3 -m http.server 5500`, and use `serverReadyAction` to open `http://localhost:%s/index.html`.

6. **Integrate and hand off**
   - The Orchestrator reviews the complete result for file ownership, data/render consistency, visual accessibility, launch behavior, and no unintended file changes.
   - The Coder performs focused static and launch validation.
   - The Orchestrator reports what was completed, notifies about any limitations, and leaves git staging, committing, and pushing under the learner's control.

## File assignments

| File | Primary owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Create the document, exact `Project Pulse` title, stylesheet and data references, semantic dashboard structure, project-card markup, and deterministic rendering behavior. |
| `app/styles.css` | Designer | Create the polished, accessible, responsive visual system and exact `.dashboard` and `.project-card` selectors, including `border-radius` and `box-shadow`. |
| `app/project-data.json` | Coder | Create strict JSON with a top-level `projects` array and records containing `name`, `owner`, `status`, `recentActivity`, and `priority`. |
| `.vscode/launch.json` | Coder | Create strict launch JSON that serves `app/`, serves port 5500, opens `index.html`, and uses the exact name **Run Project Pulse Dashboard**. |

## Agent responsibilities

- **Orchestrator:** Own coordination and sequencing. It should assign the data contract before implementation, keep HTML, CSS, data, and launch changes isolated by file, inspect integrated behavior, surface blockers, and not implement specialist work itself.
- **Designer:** Own UX and visual decisions in `app/styles.css`, plus the design rationale. It should prioritize readable information hierarchy, accessible contrast and semantics, status/priority affordances, rounded cards, shadows, and a responsive layout.
- **Coder:** Own the implementation and support configuration in `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. It should keep JavaScript simple and deterministic, use explicit names and error handling, and integrate the Designer's stylesheet without changing design-owned CSS independently.
- **Planner:** This plan is the bounded source of truth. It does not stage, commit, or push changes.

## Dependencies

- `app/index.html` depends on the agreed `projects` data shape and on the CSS hooks and card structure defined for `app/styles.css`.
- `app/styles.css` depends on stable semantic markup and the `.dashboard` / `.project-card` class names.
- `.vscode/launch.json` is independently configurable but depends on `app/index.html` existing before launch behavior can be tested.
- Integration validation depends on all four files existing and being internally consistent.

## Parallel versus sequential work

### Parallel work

After the data contract and CSS hooks are agreed:

- The Coder can create `app/project-data.json` independently.
- The Coder can create `.vscode/launch.json` independently.
- The Designer can create `app/styles.css` from the agreed markup and card hooks.
- The Coder can begin `app/index.html` as the data shape and CSS hooks are now stable.

The Coder and Designer may therefore work in parallel only after the shared contract is approved.

### Sequential work

- Do not implement HTML or CSS before agreeing on the project fields and card hooks.
- Do not start integration validation until HTML, CSS, data, and launch JSON are complete.
- Do not change a specialist's assigned file in another specialist's phase; resolve shared decisions first.
- Do not test `.vscode/launch.json` until the app files exist.
- Launch validation follows static JSON and markup validation.

## Edge cases and risks

- The sample data must remain valid strict JSON and provide enough projects to demonstrate the dashboard.
- Missing or malformed `project-data.json` should produce an explicit, user-readable error rather than silently leaving an empty dashboard.
- Status and priority values should have clear visual distinction and not rely on color alone.
- The card layout must remain readable on narrow screens and avoid horizontal overflow.
- Avoid depending on external fonts or networks; the dashboard should work as a local static app.
- Use file-relative references so opening through the launch server does not produce a directory listing.
- JSON field names are case-sensitive: `recentActivity` must use that exact spelling.
- The launch configuration must be strict JSON and must open `index.html`, not `/app/`.

## Validation expectations

Run the smallest repository-relevant checks:

1. Verify that `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist.
2. Parse `app/project-data.json` with `python3 -m json.tool app/project-data.json`.
3. Parse `.vscode/launch.json` with `python3 -m json.tool .vscode/launch.json`; it must contain no comments.
4. Confirm `app/index.html` contains the exact title `Project Pulse`, references `styles.css` and `project-data.json`, and uses `project-card` for each rendered project.
5. Confirm `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
6. Confirm every project in JSON includes `name`, `owner`, `status`, `recentActivity`, and `priority`, with a top-level `projects` key.
7. Confirm `.vscode/launch.json` uses the exact name **Run Project Pulse Dashboard**, `${workspaceFolder}/app` or equivalent `cwd` for `app/`, `python3 -m http.server 5500`, and `http://localhost:%s/index.html`.
8. Start the launch configuration and confirm the browser opens the dashboard frontend, not a directory listing; stop the server afterward.
9. Review the page at desktop and narrow widths for card readability, accessible contrast, status/priority labels, and no clipped content.
10. Run the repository validation script, `bash scripts/validate-exercise.sh`, after implementation to catch repository-level regressions and exercise requirements.

The Orchestrator should report pass/fail results and any remaining limitation in the handoff.

## Open questions

- The brief does not prescribe the number or names of sample projects. Use a small, representative set that demonstrates active status, ownership, recent activity, and multiple priority levels.
- The brief does not prescribe status or priority vocabularies. Choose concise labels and define visual treatment consistently across cards.
- No framework or build tooling is required unless the Coder determines it is necessary for rendering the static JSON; the preferred path is plain HTML, CSS, and a small data-loading script.
