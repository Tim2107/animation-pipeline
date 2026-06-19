# Context

## Purpose

animation pipeline exists to turn animation work from ad hoc prompting, editing, and exporting into a repeatable pipeline with clear inputs, review evidence, validation checks, and handoff artifacts.

## Terms

- **Source brief**: the human-readable description of the intended motion, style, format, and constraints.
- **Reference asset**: any image, video, rig, model, storyboard, or style sample used to guide animation work.
- **Motion pass**: one generated or authored attempt at the target animation.
- **Review package**: the material a reviewer needs to assess a motion pass, such as previews, stills, notes, and known issues.
- **Validation artifact**: evidence that the output was inspected in its target context or against the agreed checks.
- **Handoff bundle**: the final files, instructions, and evidence needed for another person or agent to continue safely.

## In Scope

- Pipeline design and documentation.
- Small public prototypes or scripts for animation generation, conversion, cleanup, review, or validation.
- Public sample assets that are intentionally licensed and documented.
- Review checklists, acceptance criteria, and handoff patterns.
- Notes about tools, formats, and integration boundaries.

## Out of Scope

- Private reference material.
- Credentials, API keys, paid exports, or account-specific setup.
- Large generated asset dumps without a storage and licensing decision.
- Final production content for another project unless that project explicitly chooses this repo as the implementation boundary.

## Open Questions

- What is the first tracer-bullet animation type: sprite sheet, rigged character clip, cinematic shot, UI motion, or another format?
- Which authoring and validation tools should be treated as the initial path?
- Where should large generated assets live when they should not be committed directly?
- What review evidence is enough to say an animation pass is usable?

