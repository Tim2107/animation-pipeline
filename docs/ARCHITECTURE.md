# Architecture

## Project Shape

The project starts as a lightweight public workspace. Components should be added only when a real workflow needs them.

```text
animation-pipeline/
  README.md
  AGENTS.md
  docs/
    CONTEXT.md
    ARCHITECTURE.md
    WORKFLOW.md
    DECISIONS/
    Process-Feedback/
```

## Pipeline Model

The expected animation pipeline has seven stages:

1. **Intake**: capture the source brief, target format, constraints, and references.
2. **Asset preparation**: normalize or create source material that is safe to use.
3. **Generation or authoring**: produce one or more motion passes.
4. **Cleanup and conversion**: retarget, trim, export, compress, or reformat the animation.
5. **Review**: package previews and known issues for human or automated inspection.
6. **Validation**: inspect the result in the target runtime, editor, or review surface.
7. **Handoff**: document final files, reproduction steps, remaining risks, and next actions.

## Future Components

Possible components include:

- prompt and brief templates,
- asset-preparation scripts,
- conversion or export utilities,
- review-package generators,
- validation harnesses,
- sample public asset sets.

Add components when they reduce repeated manual work or make validation more reliable.

## Repository Policy

This repository is public. Keep source, examples, and generated outputs small, intentional, and license-safe. Use decisions docs before introducing a new storage pattern for large assets.

