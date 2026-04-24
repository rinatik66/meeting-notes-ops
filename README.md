# meeting-notes-ops

AI-assisted workflow toolkit for turning raw transcripts into structured meeting notes.

## Why

Teams often have recordings, transcripts, screenshots, links, and partial context spread across several tools. The hard part is not transcription itself. The hard part is turning fragmented inputs into notes that are reusable by product, analytics, and operational teams.

This repository documents a practical workflow for that problem.

## What is inside

- prompt templates for structured note generation
- glossary template for term normalization
- example transcript package
- operating notes for repeatable meeting summarization

## Target use cases

- product syncs
- discovery calls
- vendor meetings
- analytics reviews
- incident follow-ups
- cross-functional planning

## Workflow

1. Collect transcript
2. Add missing context: agenda, screenshots, links, owner notes
3. Load glossary of project names and common aliases
4. Generate a structured note with decisions, risks, follow-ups, and references
5. Review and publish to your knowledge base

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

This is not a speech-to-text project. It is an operations workflow for making meeting knowledge reusable.

## License

MIT
