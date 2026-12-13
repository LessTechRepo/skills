---
name: less-model-building
description: Use when asked to build a model, make a pipeline or flow, join/clean/aggregate tables in Less, review or edit an existing Less model, or automate a report in Less through the Less MCP server.
---

# Building and reviewing Less models

Use the Less MCP tools to inspect workspaces, tables, and models, learn authoritative canvas tool contracts from the server, and build or edit models in pod-verified sessions.

## Research and reading models

1. **Resolve every id from the server.** Never invent workspace, asset, table, model, version, or node ids.
   - Call `listWorkspaces` when the user names another workspace or results suggest the wrong workspace; call `switchWorkspace` only on explicit user intent or clear necessity, and tell the user when you switch (the choice persists for later calls).
   - Find assets and tables with `searchAssets`, `findTables`, and `getAssetDetail`.
   - Inspect schemas and values with `getTableMetadata`, `getSampleData`, and `analyzeData` (only on tables where `analyzable: true`).
   - Check `getLineage` before reusing or replacing an existing table or model.
2. **Read existing models in full.**
   - Call `getModelPipeline` with `detail: "steps"` for a quick overview.
   - Call `getModelPipeline` with `detail: "full"` to inspect nodes, configurations, edges, parameters, and per-handle output columns (`source: "last_run"` or `"inferred"`).
   - Pass `version: "latest"` (default), `"published"`, or a specific version id.
   - Pass `nodeIds` (up to 20) to fetch detailed per-node profiles and retain full configurations if a large model is truncated.
3. **Learn tool contracts from the server.**
   - Call `getToolContract` with no arguments for the compact catalog of canvas tools (grouped by category, with `in`/`out` handles and `compilerOwned`).
   - Call `getToolContract` with `toolIds` (up to 20) before configuring specific tools. Pass `includeExpressionGuide: true` when writing or reviewing Less expressions.
   - Contracts returned by `getToolContract` are authoritative; do not guess configuration keys or handle names.
   - See `references/tools-overview.md` for tool categories, handle conventions, and `editModel` input/sink shapes.
4. **Confirm the spec before building.** Before calling `startSession`, confirm in one batch any ambiguities across: input tables, expected output grain and columns, key business rules, **model name(s) and destination folder** (inspect existing folders first rather than defaulting blindly), whether the work stays in one model or splits into chained models (and why), and whether each output is a new or existing table.

## Structuring models (when to split)

Default to **one model** for a request. Only split into multiple chained models (`save_table` → `input`) when **all three** hold:
1. **Clean, intuitive grain:** the intermediate table is a real, nameable business entity, not an arbitrary mid-calculation cut.
2. **Concrete payoff:** the intermediate table is genuinely reusable by other models/reports, or the split separates distinct domains in a large (~80+ node) flow.
3. **Substantial models:** each resulting model does meaningful work — rarely split if a resulting model would have fewer than ~10 tools.

Propose any split in the research spec before building, give intermediate tables clear names, and record in each model's `documentation` what it reads and produces.

## Build loop

1. **Start a session (`startSession`).**
   - Pass `modelId` to open an existing model or `create: { name, folderId?, description? }` to create a new one.
   - Each `(user, model)` gets its own modelling pod (isolated from the user's browser canvas pod and from other models), billed in credits until `endSession` or 15 minutes of inactivity. Use the smallest `size` that works (defaults to the model's saved size or `"small"`).
   - If `pod.status` is not `"ready"`, poll `getSessionStatus({ sessionId })` (or wait the `retryAfterSeconds` returned by `editModel`) until the pod is ready.
2. **Fetch contracts (`getToolContract`).**
   - Call `getToolContract({ toolIds: [...] })` for every canvas tool you plan to use in the batch.
3. **Apply verified edits (`editModel`).**
   - Send focused batches of related operations (up to 40 operations per call) with a clear `summary` (saved in version history as `"<client> via MCP: <summary>"`).
   - Every `editModel` call compiles the plan and runs empty-frame verification (`/verify-flow`) on the live modelling pod before saving. If it returns `applied: false` with `errors`, nothing was saved — read `errors`, `report`, and per-operation `operations`, fix the config or handles, and call `editModel` again.
   - Use `operations` to add steps, `updateOperations` to modify existing nodes, `removeNodeIds` to delete nodes, `sinks` / `updateSinks` / `removeSinks` to manage `save_table` or `destination` outputs, and `documentation: { what, decisions? }` to document the model on the canvas.
   - Pass `allowUnverifiedOutputs: true` only when a batch intentionally includes a tool whose output schema cannot be checked on an empty frame (for example `api` or custom code) and the pod is already reachable.
4. **Verify with `runInSession` (strict escalation ladder).**
   - **`mode: "check"`:** Fast empty-frame schema check without reading table data. Use only when you need type verification outside `editModel` (which already checks before saving).
   - **`mode: "sample"` (default while iterating):** Runs in-memory on sampled rows (`sampleRows`, default `100`, max `1000`), strips sinks, and blocks live tools (`api`, `directory`, `geocode`, `directions`, `loop`). Pass `targets` for the branch you changed to catch cast, null, join, and formula bugs cheaply on real rows.
   - **`mode: "full"` (use sparingly):** Runs the full engine over HTTP on full data and writes `outputSchemas` back to the draft (`source: "last_run"`). Use only when:
     - doing the final end-to-end verification pass after `sample` passes,
     - testing a branch with a supported live tool blocked by `sample` (such as GET `api`), or
     - materializing an intermediate table for a model split that satisfies the three splitting rules above.
   - **Long runs:** `mode: "full"` waits up to `waitSeconds` (default `60`, max `60`) and returns `{ runId, status: "running" }` if still active. Poll `getSessionStatus({ sessionId })` until the run finishes.
   - **Write rules in `mode: "full"`:** Creating new workspace tables and GET `api` calls are allowed. Existing tables, `destination` nodes, and non-GET `api` nodes are skipped server-side (downstream nodes become `not_reached`). Run those through `runWithOutputs` with the user's approval, or list them as pending writes in your final report.
5. **Resize only on real resource errors (`setSessionSize`).**
   - Step up (`xsmall` through `2xlarge`) only after an actual `out_of_memory` or `timeout` error, never preemptively. Resizing replaces the pod, saves the chosen size to the model, and is refused while a full run is active.
6. **Close the session (`endSession`).**
   - Call `endSession({ sessionId, summary })` when finished. This promotes the current draft to an unpublished numbered version with `"<client> via MCP: <summary>"` and terminates the pod so credits stop accruing.
   - Report the model link, created version number, output tables/columns and row counts, any assumptions made, and any pending writes or unverified steps for the user to review or run.

## Writes, approvals, and publishing

These tools each need the user's approval. Ask once with the exact details listed below, and don't call them on your own when the user isn't there. List them as pending in the final report instead. See `references/writes-and-approvals.md` for the full rules and the error shapes.

- **`runWithOutputs`:** a full run where existing tables, destinations, and non-GET `api` calls actually write. Run it only after `runInSession` `full` passes. That run already wrote the new tables, so pass `targets` limited to the gated write steps; a whole-model rerun appends the same rows again to append-mode tables. Show the user every write (node, kind, target), then pass all of those node ids as `expectedWrites`. If the list doesn't match the server's, nothing runs and the result lists the real writes. Show those and ask again; don't just copy them in. Long runs return a `runId`, so poll `getSessionStatus`.
- **`publishModel`:** publishes a numbered version so schedules, orchestrations, and `executeAsset` use it. Call `endSession` first; a draft newer than the version is refused.
- **`createOrchestration`:** runs at least two sources or published models in order, optionally on a cron schedule. Use it to chain split models after publishing each of them. Confirm the order, the schedule and timezone, and whether to continue when an asset fails.
- **`deleteAsset`:** deletes models or tables. If anything depends on them, it refuses and lists the dependents. Show that list, and pass `acknowledgeDependents: true` only after the user accepts losing them.
