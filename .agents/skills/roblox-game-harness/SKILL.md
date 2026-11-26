---
name: roblox-game-harness
description: Plan, implement, review, and improve Roblox game features with a staged Codex workflow. Use for substantial gameplay features or refactors, especially changes spanning server logic, client presentation, shared contracts, player data, or remotes.
---

# Roblox game harness

Use this workflow for multi-step gameplay work. Keep small edits lightweight. The skill is an orchestration guide for Codex; it does not require Claude Code plugins, slash commands, experimental flags, or undocumented agent APIs.

## Phase 0: Audit

1. Read the repository AGENTS.md and relevant project documentation.
2. Inspect the tree before assuming a game structure. Look for Luau source, Roblox Studio exports, Rojo project mappings, package manifests, and project-defined verification commands.
3. Record which files are the source of truth. If the repository has no game source or export, stop before inventing existing gameplay. Ask the user to import or provide the Roblox Studio project and continue with documentation or source setup that does not depend on it.

## Phase 1: Define the change

Write a short brief with:

- Player-facing goal and why it matters.
- Acceptance criteria observable in game.
- In-scope and out-of-scope work.
- Likely files and systems affected.
- Data, networking, exploit, and compatibility risks.

Ask only for decisions that block implementation, such as an unspecified core mechanic, economy rule, or player-data migration. Use reversible implementation choices for minor details and state them in the plan.

## Phase 2: Choose a work pattern

Match coordination to dependencies:

- **Pipeline:** use one ordered sequence when design, server behavior, client UI, integration, and review depend on earlier outputs.
- **Independent review:** split read-only audits or reviews only when each has a separate question and expected finding. Use subagents only when the active Codex environment exposes them and the user or project instructions permit delegation. Never assume Claude Agent Teams, Workflow tools, persistent-agent APIs, or a specific model name.
- **Producer and reviewer:** for remote, persistence, purchases, or progression changes, have the implementation produce a concise contract and evidence; let a reviewer inspect trust boundaries and edge cases without editing the same files.

Do not delegate a small task. Avoid parallel edits to the same file. Keep findings in short notes, not long transcripts.

## Phase 3: Design contracts

Before code that crosses a boundary, specify:

- Which side owns each piece of game state.
- Remote names, arguments, return values, validation, and failure behavior.
- Player-data keys and compatibility expectations.
- The minimal server/client/shared modules involved.
- Any UI states needed for loading, success, failure, and retry.

The server owns rewards, inventory, purchases, combat outcomes, progression, and saved data. Validate every client request on the server. Do not trust client-supplied prices, rewards, ownership, target identity, distance, or completion claims.

## Phase 4: Implement a vertical slice

1. Make the smallest complete gameplay path that satisfies the acceptance criteria.
2. Keep server authority in server scripts and put input, camera, presentation, and UI in client scripts.
3. Preserve current module layout, Rojo mappings, remote names, and DataStore contracts unless the task specifically requires a migration.
4. Do not add assets, third-party packages, plugins, monetization, or account settings without an explicit task requirement.
5. Keep each phase's output reviewable before moving on; update PLANS.md only for work that spans sessions or needs a durable roadmap.

## Phase 5: Review and verify

Review the diff for acceptance criteria, exploit paths, race conditions, invalid input, save-data compatibility, cleanup, and regressions to existing gameplay. Check that each remote is validated by the server and that client code cannot grant itself rewards or authority.

Run verification only when the user requests it or existing project instructions require it. Prefer checks already configured in the repository. Roblox Studio playtests and multiplayer checks must be reported as not run when Studio access or a runnable project is unavailable. Never claim verification without evidence.

## Phase 6: Evolve the harness

After user feedback, separate a one-off preference from a repeatable project rule. Change AGENTS.md or this skill only when the user asks to retain the rule or existing project instructions already require it. Generalize feedback, avoid storing secrets or personal details, and keep instructions focused on behavior that measurably prevents a recurring failure.

## Deliverable

Report the files changed, the player-visible behavior, important server/client boundaries, risks or follow-up dependencies, and the exact checks performed. If game source was missing, state that no gameplay feature was implemented.
