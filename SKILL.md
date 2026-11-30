---
name: renpy-visual-novel-production
description: Use when implementing or extending a visual novel in Ren'Py, including playable scenes, branching routes, story state, screens, saves, and project-specific validation. Focuses on game integration rather than independent prose review or shot design alone.
---

# Ren'Py Visual Novel Production

Help turn a project's narrative and design into a working Ren'Py game while following that project's own conventions. Treat the project repository and the user's current request as the source of truth; do not assume every visual novel has the same structure, UI, or content pipeline.

## Choose the Task Path

Keep work within the requested scope. A task may combine paths:

- **Inspect or plan:** Explain how the existing project handles the requested feature or outline an implementation from the supplied materials. Do not edit files unless asked.
- **Integrate narrative:** Connect a scene or branch to the existing script flow, choices, state, and exits.
- **Change a game system or screen:** Extend the existing implementation for state, character or reference pages, notifications, menus, or other UI. Follow the project's patterns and requirements.
- **Validate or debug:** Reproduce the relevant route or interaction, inspect available diagnostics, and report what the evidence confirms.

If the project is an early prototype without established conventions, work from the files and decisions that exist. Mark assumptions and avoid requiring a ledger, test harness, or architecture the project does not have.

## Working Principles

- Read the repository's agent instructions and the files relevant to the requested change. Identify the Ren'Py version, script entry points, current implementation, and available lint, test, and launch commands when they affect the work.
- Find the project's source of truth for narrative and design decisions. Keep canonical scripts, approved drafts, runtime scripts, and trial changes distinct where the project distinguishes them. Do not silently rewrite authoritative narrative sources or treat a trial change as formal acceptance.
- For scene and route work, understand the necessary entry, shared beats, choices, conditional passages, exits, and state changes. Trace only as far as needed to preserve the requested flow.
- Track character knowledge, relationships, location, timing, props, and persistent story state when they affect a choice, later scene, or save. When branches converge, retain only differences that matter to the shared continuation; do not force branches into identical states.
- Follow existing Ren'Py script, screen, style, and state-management patterns. Before introducing a new system, check whether the project already has one and whether the requested behavior can extend it.
- When changing persistent game state, consider when the change occurs and how rollback, saving, loading, and existing saves interact with it. Check the project's supported Ren'Py version and consult its matching documentation when behavior or compatibility is uncertain.
- For image-led or audiovisual work, distinguish runtime integration from creative shot design. Use user-approved assets and project mappings; do not invent a new visual workflow or replace selected art without direction.
- Match verification to the change. A script change may need lint and route checks; a screen change may need interaction checks; a state change may need save/load or rollback checks. Use the existing harness where available, and do not claim a check passed unless it completed with observable results.
- Keep automated validation, in-game playthrough, visual judgment, and formal narrative approval distinct. Report only the checks actually performed and the decisions still owned by the user.

## Workflow

1. **Establish context.** Read local instructions, identify the relevant implementation and narrative source, and determine the smallest useful scope.
2. **Trace affected behavior.** Follow the requested scene, route, state, screen, or interaction through its relevant entry and exit. Record only dependencies that could change the implementation.
3. **Implement in the project's idiom.** Reuse existing Ren'Py labels, screens, state conventions, assets, and test helpers when suitable. Keep unrelated scenes, systems, and authoritative documents untouched.
4. **Check the result.** Run the narrowest meaningful lint, test, or in-game route check available. Inspect actual output or exit status; if a tool cannot run, report that as unverified.
5. **Hand back clearly.** Summarize the changed behavior, affected files, verification performed, and any remaining user review or project decision.

For visual shot planning, motion, and image-text continuity, consult a visual-narrative workflow when one is available; treat its guidance as creative support, while this skill governs Ren'Py integration.
