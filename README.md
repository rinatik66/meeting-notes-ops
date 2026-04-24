# meeting-notes-ops

AI-assisted workflow toolkit for turning raw transcripts into structured meeting notes.

## Why this exists

The difficult part of meeting documentation is not transcription. It is turning fragmented inputs into notes that other people can reuse later.

Real teams usually have some combination of:
- raw transcript text
- screenshots or slides
- meeting context that was never said aloud
- project-specific terminology
- follow-up actions that need to survive beyond the meeting

This repository documents a practical workflow for converting that mess into usable working notes.

## What it solves

- inconsistent note quality across meetings
- terminology drift across projects and teams
- loss of context between transcript and final note
- weak handoff from discussion to follow-up execution

## What is inside

- prompt templates for structured note generation
- glossary templates for term normalization
- transcript input templates
- example packages for repeatable note creation

## Target use cases

- product syncs
- discovery calls
- vendor meetings
- analytics reviews
- incident follow-ups
- cross-functional planning

## Workflow

1. collect transcript
2. add context: agenda, screenshots, links, owner notes
3. load glossary of project names and aliases
4. generate structured note with decisions, risks, follow-ups, and references
5. review and publish to your knowledge base or task system

## Repository structure

```text
.
├── prompts/
│   └── meeting_note_system.md
├── templates/
│   ├── glossary.md
│   └── transcript_input.md
└── examples/
    └── sample_input.md
```

## Positioning

This is not a speech-to-text project. It is a knowledge operations workflow for making meeting output reusable by product, analytics, and operations teams.

## License

MIT
