# Roblox game project instructions

This repository is the source-controlled workspace for a Roblox game. Use Codex project guidance and skills; do not copy Claude Code plugin files, slash commands, hooks, or settings into this repository.

## Source of truth

- Start by reading this file, [README.md](README.md), and the current repository tree.
- Treat checked-in Roblox Studio exports and Luau source as authoritative. Preserve existing project conventions and any Rojo mapping already present.
- If the repository has no game source or Studio export, do not invent existing mechanics or claim a game feature is implemented. Ask for or help import the project source before changing gameplay.

## Roblox engineering rules

- Keep authoritative game state, rewards, purchases, inventory, damage, and progression on the server. Treat every client request as untrusted and validate types, ranges, ownership, distance, rate, and current state before applying it.
- Use RemoteEvents and RemoteFunctions only for the minimum client/server messages needed. Never trust client-provided prices, rewards, target identity, or completion claims.
- Keep client scripts focused on input, camera, presentation, and UI. Put shared definitions in the existing shared location; do not move files across the project without a reason.
- Write clear, small Luau modules that fit the current codebase. Follow existing type-checking and naming conventions; do not add dependencies or plugins without a task requirement.
- Preserve player data and compatibility. Do not replace DataStore keys, wipe saved data, or change monetization/security settings as part of an unrelated gameplay task.

## Harness workflow

For a substantial feature or refactor, use the roblox-game-harness skill in .agents/skills/roblox-game-harness/SKILL.md.

1. Audit the repository and identify the real game source, current architecture, and supported build or test tools.
2. State the player-facing outcome, acceptance criteria, dependencies, and files likely to change. Ask only for missing decisions that block safe implementation.
3. Choose a workflow that matches the work: a single sequence for dependent gameplay changes; parallel read-only design or review work only when tasks are independent. Do not have multiple agents edit the same files.
4. Implement a small, complete vertical slice. Preserve server authority and existing data contracts.
5. Review the diff for gameplay correctness, exploit paths, regressions, and documentation updates. Run only verification that the task requests or the project already requires; report what was and was not checked.

Keep plans and decisions in the repository when they need to survive across sessions. Prefer a short PLANS.md for multi-step work and update it as phases finish. Do not create elaborate agent teams for a small change.

## Completion report

Summarize changed files, gameplay impact, security-relevant behavior, and verification evidence. Call out missing Roblox Studio assets or unavailable playtest steps plainly; never imply a Studio playtest happened when it did not.
