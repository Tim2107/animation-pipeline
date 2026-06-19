# Workflow

## Starting Work

1. Read `README.md`, `AGENTS.md`, and `docs/CONTEXT.md`.
2. Identify the pipeline stage being changed.
3. Create a focused branch for code, docs, or asset-pipeline changes.
4. State the expected output and the validation evidence before generating or editing assets.

## During Work

- Keep public-safe notes and examples close to the relevant component.
- Keep private references and machine-specific files out of git.
- Prefer small repeatable scripts or templates over undocumented manual steps.
- Record assumptions, source inputs, commands, and review evidence when they affect the result.
- Add a decision record for hard-to-reverse choices such as storage, formats, tools, or review gates.

## Validation

Use the smallest validation path that proves the change works:

- Docs: check that scope, terms, and workflow agree across the root docs.
- Scripts: run the relevant test, lint, typecheck, or smoke command.
- Assets: render or preview the result in the intended review surface when possible.
- Pipeline changes: include source inputs, commands, outputs, and any known limitations.

## Handoff

Every handoff should include:

- what changed,
- what was used as input,
- how to reproduce or inspect the result,
- what validation was performed,
- what remains risky or unresolved.

Before handoff, run `git status --short`.

