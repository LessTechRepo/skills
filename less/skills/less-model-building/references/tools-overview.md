# Canvas tools overview

Call `getToolContract` without arguments for the live catalog, and `getToolContract({ toolIds: [...] })` for authoritative configuration contracts before using any tool. Pass `includeExpressionGuide: true` for Less expression syntax.

## Tool categories

- **Basics:** loading inputs (`input`, `manual_input`, `directory`), selecting/renaming columns (`columns`), filtering rows (`filter`), sorting (`sort`), limiting/sampling, and writing tables (`save_table`).
- **Combine & Reshape:** joining two streams (`combine`), stacking streams (`union`), grouping and aggregating (`aggregate`), pivoting/unpivoting (`pivot`, `unpivot`), deduplicating (`deduplicate`).
- **Transform:** derived expressions/formulas (`formula`), type casting, text/date/numeric parsing, window/running calculations, null handling.
- **External & Utilities:** API calls (`api`), destinations (`destination`), parameters (`parameter`), comments (`comment`), and visual groups (`group`).

## Handles

- Every node declares explicit `in` and `out` handle names (for example, `filter` has `in: ["default"]`, `out: ["true", "false"]`; `combine` has `in: ["left", "right"]`, `out: ["output"]`).
- Edges always connect a specific `sourceHandle` on the upstream node to a specific `targetHandle` on the downstream node.
- Check `getToolContract` for exact handle names rather than assuming `"input"` or `"output"`.

## Server-managed (`compilerOwned`) tools

Tools marked `compilerOwned: true` (`input`, `manual_input`, `directory`, `save_table`, `destination`, `comment`, `group`) are managed by the server rather than created directly as planner operations (from phase 2b onward, inputs come from table references and sinks come from `editModel`'s `sinks` list).
