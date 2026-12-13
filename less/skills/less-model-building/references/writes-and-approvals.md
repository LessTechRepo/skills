# Writes and approvals

The server enforces these rules. Skill text only explains them.

| Action | Where it can happen |
|---|---|
| Write a new table (no `tableId`, and no existing table with that name in this model) | `runInSession` `full` |
| Write to an existing table (same name in this model, or an explicit `tableId`) | `runWithOutputs` only |
| `destination` node | `runWithOutputs` only |
| `api` node with a method other than GET | `runWithOutputs` only |
| Delete a model or table | `deleteAsset` |
| Publish a version | `publishModel` |
| Create an orchestration | `createOrchestration` |

Reads need no approval. Each gated tool is a separate tool, so the client asks the user before every call. A user who turned on auto-approve has made that choice.

## `runWithOutputs`

1. Get `runInSession` `full` to pass first. Its result lists the skipped writes.
2. Show the user every write: node id, kind (`new_table`, `existing_table`, `destination`, `api`), and target (table name, destination, or URL).
3. Call `runWithOutputs({ sessionId, targets?, expectedWrites, waitSeconds? })`. `expectedWrites` holds the node ids of all writing steps in the targeted subgraph, new tables included. The verification run already wrote the reachable new tables, so set `targets` to the skipped writes plus any `not_reached` steps downstream of them; rerunning the whole model appends the same rows again to append-mode tables.
4. On `error: "expected_writes_mismatch"`, nothing ran. The result has `writes`, `missing`, and `unexpected`. Show the corrected list to the user before retrying.
5. Writes are only allowed while this run is active. Once it finishes, fails, or is cancelled, existing-table writes are refused again.

## `deleteAsset`

- Only models and tables can be deleted.
- On `error: "has_dependents"`, nothing was deleted. Each dependent (models, tables, orchestrations) has a `name`, `type`, and `link`. Show them, and retry with `acknowledgeDependents: true` only after the user approves.
- A batch is all or nothing: if any id can't be deleted, none are.

## `publishModel`

- With no `versionId`, it publishes the newest numbered version.
- `error: "newer_draft"` means the draft has edits that aren't in any numbered version yet. Call `endSession` (or ask the user whether to publish the older version) and retry.

## `createOrchestration`

- `orderedAssetIds` holds at least two readable sources or published models, in run order. Unpublished models are refused, so publish them first.
- `schedule` is `{ type: "never" }` or `{ type: "cron", cron, timezone }`. Use an IANA timezone such as `Europe/Copenhagen`.
- `continueOnAssetFailure` defaults to `false`, which stops at the first failure.

## Final report

List each write that ran (or is pending), each publish, orchestration, and deletion, and anything you didn't do because approval was missing.
