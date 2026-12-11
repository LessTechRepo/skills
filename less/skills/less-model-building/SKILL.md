---
name: less-model-building
description: Use when asked to build a model, make a pipeline or flow, join/clean/aggregate tables in Less, review or edit an existing Less model, or automate a report in Less through the Less MCP server.
---

# Building and reviewing Less models

Use the Less MCP tools to inspect workspaces, tables, and models, learn authoritative canvas tool contracts from the server, and (from phase 2b onward) build and run models.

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
   - Call `getToolContract` with `toolIds` (up to 20) before explaining or configuring specific tools. Pass `includeExpressionGuide: true` when writing or reviewing Less expressions.
   - Contracts returned by `getToolContract` are authoritative; do not guess configuration keys or handle names.
   - See `references/tools-overview.md` for a quick map of tool categories and handle conventions.

## Build loop (available from phase 2b)

Session-based editing (`startSession`, `editModel`, `getSessionStatus`, `endSession`) lands in phase 2b.

## Runs, compute, and checkpoints (available from phases 3a–3b)

Agent compute pods, `runInSession` (`check`/`sample` in phase 3a, `full` in phase 3b), `setSessionSize`, and checkpoints land in phases 3a–3b.

## Writes, approvals, and publishing (available from phase 4)

Gated outputs (`runWithOutputs`), asset deletion (`deleteSessionAsset`, `deleteAsset`), publishing (`publishModel`), and orchestrations (`createOrchestration`) land in phase 4.
