---
name: repository-documentation-readability
description: Apply RDR (Repository Documentation Readability) for repository documentation requests including "apply RDR", "aplica RDR" and "implementa RDR". Use for writing, reviewing or restructuring READMEs, guides, runbooks, architecture notes and Markdown diagrams. Skip code-only tasks.
---

# Repository Documentation Readability (RDR)

## Default operating rules

1. **Preserve technical meaning.** Respect project specifications, schemas, identifiers, required structures and authoritative sources.
2. **Ground claims in evidence.** Check relevant code, configuration, tests or documentation before describing behavior. Distinguish implemented behavior from plans, illustrative examples and unverified claims. Avoid exposing credentials.
3. **Identify the reader's goal.** Separate learning, completing a task, looking up facts and understanding why. Surface prerequisites, limitations and expected outcomes before they matter.
4. **Make the smallest useful change.** Preserve effective language, voice, terminology and formatting. Leave content unchanged when it already serves the reader.
5. **Choose the simplest useful format.** Use prose for reasoning, lists for steps, tables for comparisons, fenced blocks for literals and trees for paths. Use Mermaid only when relationships are easier to follow visually. Keep essential meaning readable in plain text.
6. **Keep navigation short.** Start READMEs with purpose and a path to first use. Link to deeper material at its source. Use descriptive headings and links that scan well on mobile and desktop.
7. **Organize recovery by symptom.** Connect each symptom to a likely cause, a specific action and a way to verify recovery.
8. **For reviews, report findings by impact.** Give the location, reader consequence and smallest effective correction. Separate defects from optional suggestions. For review-only requests, leave files untouched. If nothing warrants a change, say so.

## Reference loading

Use the rules above for routine tasks. For detailed reviews, start with the checklist and follow relevant sections. For complex rewrites or trade-offs, use the map below to select sections of [the guide](references/GUIDE.md).

Read the entire guide only for an explicit request or an audit or redesign requiring full coverage. Consult [worked examples](references/before-after.md) only when a transformation would clarify a decision.

## Useful reference map

| Task | Consult these guide sections |
| --- | --- |
| New or rewritten README | Start with the reader's intent; Audience and relevance; Progressive disclosure; README guidance |
| Procedure or runbook | Procedures; Troubleshooting; Validate documentation claims |
| Reference-heavy documentation | Choose the simplest useful representation; Tables; Code, commands, and technical excerpts |
| Architecture or flow explanation | Mermaid diagrams; Accessibility and visual independence; Avoid duplication |
| Mobile/readability cleanup | Prose; Headings and navigation; Mobile and desktop balance |
| Terminology, links, Markdown portability | Micro-style and Markdown portability |
| Detailed review | Review checklist, then relevant sections |
| Questions about borrowed practices | Influences and boundaries |

## Completion check

Check the affected content in proportion to the change.

- Preserve technical meaning, required structures and a clear next action.
- Verify relevant claims, commands, paths, links and expected results where practical. Label illustrative output and report material verification gaps.
- Remove unnecessary edits, repetition and visual complexity. Confirm essential information survives plain Markdown.
