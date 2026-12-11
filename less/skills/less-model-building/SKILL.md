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
4. **Confirm the spec before building** when requirements are ambiguous: list inputs, expected output grain and columns, key business rules, and whether outputs are new or existing tables. Ask clarifying questions in one batch.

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
   - Prefer several small, focused models chained via output tables over one giant canvas when work naturally splits into reusable stages.
4. **Close the session (`endSession`).**
   - Call `endSession({ sessionId, summary })` when finished. This promotes the current draft to an unpublished numbered version with `"<client> via MCP: <summary>"` and terminates the pod so credits stop accruing.
   - Report the model link, created version number, output tables/columns, any assumptions made, and any unverified steps for the user to review or run.

## Runs and compute (available from phases 3a–3b)

`runInSession` (`check`/`sample` in phase 3a, `full` in phase 3b) and `setSessionSize` land in phases 3a–3b.

## Writes, approvals, and publishing (available from phase 4)

Gated outputs (`runWithOutputs`), asset deletion (`deleteAsset`), publishing (`publishModel`), and orchestrations (`createOrchestration`) land in phase 4.
