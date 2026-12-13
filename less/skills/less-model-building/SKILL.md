---
name: less-model-building
description: Use when asked to build a model, make a pipeline or flow, join/clean/aggregate tables in Less, review or edit an existing Less model, or automate a report in Less through the Less MCP server.
---

# Building and reviewing Less models

Done means the flow runs end to end on full data, the output columns and grain match the request, real rows look right, and the final report is written. A saved edit alone is not done.

The tool descriptions and `getToolContract` are the authority on parameters, defaults, and configuration. This skill covers how to work.

## Research

- Resolve every id from the server; never invent workspace, asset, table, model, version, or node ids. Switch workspace only when the user asks or it is clearly needed, and say so.
- Find and inspect data with `searchAssets`, `findTables`, `getTableMetadata`, `getSampleData`, and `analyzeData`. Check `getLineage` before reusing or replacing a table or model.
- Read existing models with `getModelPipeline` (`detail: "full"`).
- Call `getToolContract` for every canvas tool before configuring it. See `references/tools-overview.md` for handles, inputs, sinks, and column references.

## Confirm the spec

Before `startSession`, ask in one batch about anything unclear:
- input tables
- output grain and columns
- business rules
- model name(s) and folder (look at existing folders first)
- one model or a split
- whether each output is a new or an existing table

**Splitting:** default to one model. Split into chained models only when the intermediate table is a nameable business entity, it is reusable or separates domains in a large flow, and each model still does real work (about 10 or more tools). Record in each model's `documentation` what it reads and produces.

## Build loop

1. `startSession` on the smallest size that works. Wait until the pod is ready.
2. Make focused `editModel` batches with a clear `summary`. Each call is verified before saving; on `applied: false` nothing was saved, so fix from the errors and retry.
3. Verify with `runInSession`:
   - Iterate with `sample` on the changed `targets`.
   - Use `full` only for the final end-to-end pass, for live tools that `sample` blocks, or to materialize a split's intermediate table.
   - Poll `getSessionStatus` when a run returns a `runId`.
4. Step up with `setSessionSize` only after a real `out_of_memory` or `timeout` error, and step back down when the heavy part is done.
5. Run any approved `runWithOutputs` writes while the session is still open, then call `endSession` to save a numbered version and stop the pod.

## Working unattended

Once the spec is confirmed, don't stop to ask. Make the reasonable choice, record it as an assumption, and continue. Stop only when:
- access is missing or a table the spec relies on doesn't exist;
- the data contradicts the spec in a way that changes the answer;
- compute keeps failing after a resize.

## Writes and approvals

`runInSession` `full` writes new tables. It skips writes to existing tables, `destination` nodes, and non-GET `api` calls, and reports them as skipped writes.

These tools need the user's approval:
- `runWithOutputs` runs those skipped writes.
- `publishModel` publishes a version; call `endSession` first.
- `createOrchestration` runs published models in order, optionally on a schedule.
- `deleteAsset` deletes models or tables; it refuses while dependents exist until the user accepts losing them.

Show the user exactly what will be written, published, scheduled, or deleted before calling. If the user isn't there, list these as pending in the report. For `runWithOutputs`, set `targets` to the skipped writes plus any `not_reached` steps downstream of them: the verification run already wrote the other new tables, and rerunning append-mode tables duplicates rows. See `references/writes-and-approvals.md` for the details and error handling.

## Final report

Report:
- models and tables built, with links
- the version number
- output columns and row counts from the full run
- assumptions made
- writes, publishes, or orchestrations that ran or are still pending approval
- anything left unverified
