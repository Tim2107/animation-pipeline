# Agent Instructions

## Project Boundary

The project root is `/Volumes/AgentSSD/NovasProjects/animation-pipeline`.

This is the public LIora project for the animation pipeline. Treat anything committed here as public unless the user explicitly changes the repo visibility.

## Working Rules

- Keep project-level context in the root docs; put component-specific notes near the component once components exist.
- Do not commit credentials, private references, client material, paid exports, or machine-specific secrets.
- Avoid large binary dumps until the project has a documented asset-storage policy.
- Prefer small tracer-bullet workflows over broad toolchain setup.
- Record durable toolchain, storage, licensing, or review-gate decisions in `docs/DECISIONS/`.
- Capture reusable LIora process lessons in `docs/Process-Feedback/`, not in scratch notes.
- Update LIora's registry when the project path, primary repo, docs status, or project status changes.

## Validation Expectations

Validation depends on the work type:

- For docs, check that terminology, scope, and next steps stay aligned across the root docs.
- For code or pipeline scripts, run the smallest meaningful test, lint, typecheck, or smoke command available.
- For generated assets or sample animations, include enough evidence that a future agent can inspect the result and reproduce the path.
- Before handoff, run `git status --short` and state what changed.

## Actions Requiring Confirmation

- Changing GitHub visibility or repository ownership.
- Uploading private or licensed reference material.
- Adding large generated asset folders to git.
- Introducing paid external services, recurring jobs, or API-backed automation.

