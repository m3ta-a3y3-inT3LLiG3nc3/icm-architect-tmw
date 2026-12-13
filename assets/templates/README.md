# templates — blank starters a workspace copies

Purpose: invariant 10, "instantiate by copying". Every new unit of work in an ICM workspace starts as a copy of one of these files, filled in, never a blank page. Copy them one at a time into the workspace (or its `_templates/`); don't copy this README.

What belongs here: one file per note or contract shape, with `{placeholders}` for what changes.

| Template | Used by | Becomes |
|---|---|---|
| [entry.md](entry.md) | any form | the workspace root `AGENTS.md` (identity and routing) |
| [CONTEXT.md](CONTEXT.md) | any form | the root `CONTEXT.md` (the pipeline or schema) |
| [stage-CONTEXT.md](stage-CONTEXT.md) | any form | one stage's contract: inputs, process, outputs, check |
| [questionnaire.md](questionnaire.md) | any form | `setup/questionnaire.md`, when the factory needs configuring per user |
| [context-map-node.md](context-map-node.md) | Context map | a scored process node |
| [context-map-schema.md](context-map-schema.md) | Context map | the workspace schema |
| [object.md](object.md) | System map | a noun card |
| [process.md](process.md) | System map | a verb card |
| [concept.md](concept.md) | Bundle from sources | one idea, in the speaker's words |
| [source.md](source.md) | Bundle from sources | one source and how to cite it |
| [plan.md](plan.md) | Bundle from sources | one artifact to be built from the bundle |
| [claim.md](claim.md) | Bundle from sources | outside claims and how each was checked |
| [bundle-schema.md](bundle-schema.md) | Bundle from sources | the bundle's schema |
| [keep-out.txt](keep-out.txt) | Bundle from sources | `_meta/keep-out.txt`, phrases that must never appear |
