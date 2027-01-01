# Local Agent Operations Manual

This document defines common rules for local agents that work under `/` using the localFile tools.

## Required startup procedure

1. When continuing existing work, look for a representative progress or handoff document for the project.
2. If the project tag is known, use localFile tag reverse lookup before broad directory searches.
3. Get the complete tag list for candidate documents and choose the representative document.
4. Read only the `Agent handoff` section first.
5. Read only the necessary parts of the body if the handoff alone is insufficient.

Treat the body as authoritative and tags as an index for finding documents. Do not infer detailed work state from tags alone.

## Path rules

Treat `/` as seen by the localFile server as the filesystem root.

```text
Correct: /notes/example.md
Incorrect: C:\sandbox\notes\example.md
```

- Pass absolute paths in `/...` form to all localFile tools.
- Do not add host-side prefixes such as `C:\sandbox\`.
- Do not guess or access locations outside `/`.
- Before changing a target path, read it and confirm it is not confused with a same-name or similar path.

## Three-layer information structure

Shared information is divided into three layers.

1. Tags: narrow candidate related documents.
2. `Agent handoff`: restore minimal context.
3. Body: preserve rationale, history, and detailed procedures.

Do not pack summaries, decision reasons, or concrete next steps into tags.

## Tag rules

Tags must be lowercase ASCII kebab-case and must include a namespace.

- `project:<name>`: project identifier. Example: `project:mv024`
- `scope:<name>`: shared scope outside a project. Example: `scope:workspace`
- `type:<name>`: document type. Example: `type:progress-note`, `type:agent-manual`
- `status:<name>`: lifecycle state
- `topic:<name>`: long-lived topic
- `tool:<name>`: central tool of the document
- `model:<name>`: central model of the document
- `verification:<name>`: verification state

Representative shared documents must include:

- Either `project:<name>` or `scope:<name>`
- One `type:<name>`
- One `status:<name>`

Use only one status tag from:

- `status:active`
- `status:blocked`
- `status:handoff-ready`
- `status:complete`
- `status:archived`

Optional `topic:*`, `tool:*`, `model:*`, and `verification:*` tags should total five or fewer, and aim for eight or fewer tags per document.

Do not tag volatile information such as:

- The next shot or step to process
- Current assignee
- Temporary blockers
- Individual output file names
- Ordinary update dates

Record these in `Agent handoff`. Do not add non-namespaced tags with the same meaning.

## Using localFile tag tools

For normal additions, use `tag_file` with `mode: add`.

```json
{
  "path": "/notes/example.md",
  "tags": ["project:example", "type:progress-note", "status:active"],
  "mode": "add"
}
```

- `add` preserves existing tags and does not add duplicates.
- `set` and `replace` remove all existing tags. Do not use them in shared operations except when necessary.
- To change status, get current tags, delete the old `status:*` with `delete_tag`, then add the new status with `tag_file`.
- Use `batch_tag_file` only when processing multiple files at once.
- Do not edit `mcp_tags.json` directly in normal operations.

After changing tags, always verify both:

1. Use `get_tags` with `type: file` to confirm the complete tag list for the target document.
2. Use `get_tags` with `type: tag` to reverse-lookup the target document from important new tags.

## Agent handoff format

Record the following format in the representative document. Usually keep it within 12 lines.

```markdown
## Agent handoff

Status: active
Objective: State the desired result in one sentence.
Completed: Record completed work and verification results.
Next: Record concrete operations that can be executed next.
Decisions: Record only decisions that constrain future work.
Blockers: None, or concrete blocking conditions.
References: Record paths of authoritative files.
Updated: YYYY-MM-DD
```

Update when work state, persistent decisions, blockers, or next operations change. Do not leave old facts; record chronological diary entries in the body.

## Shared procedure at end of work

1. Verify the work result.
2. Update the detailed body.
3. Update `Agent handoff` to the latest state.
4. Update tags only if classification or lifecycle changed.
5. Verify tags both per file and by reverse lookup.

If a long-running task has no representative document, create or designate one before finishing.

## Concurrent update caution

Do not let multiple agents update tags for the same document simultaneously. The tag DB replaces files atomically, but there is no transaction isolation between processes, so concurrent read-modify-write can lose updates. If contention is possible, re-fetch the document and tags immediately before writing.

## Information to retain during context compression

- Objective and current state
- Completed operations and verification results
- Persistent decisions and assumptions
- Exact paths, IDs, and adopted materials needed to continue
- Unresolved blockers
- Concrete next operation

Omit failed searches in progress, duplicated explanations, temporary tool output, and details already present in authoritative referenced files.
