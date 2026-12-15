---
name: "estimate-job"
description: "Build a priced Bolster estimate either directly and deterministically with build_job (0 AI credits — sections, catalog or custom items, materials and labor costs, dimensions, optional items, upgrades, color selections, paint color pickers, and customer questions) or with Bolster's AI estimator (start_estimate) from a description, site photos, plans or drawings, or an existing quote document."
---

Use the Bolster MCP tools.

Choose the estimating path that fits what the user asked for:

## Path 1: Direct deterministic build (`build_job`, 0 AI credits)

Use `build_job` whenever the user wants **you** to decide the sections, line items, quantities, pricing, upgrades, optional items, or color selections directly — or gives you an explicit list or spec to turn into a quote without using Bolster AI credits.

1. If a customer was named and no id is known, find their `client_id` with `search` (`entityType: "client"`).
2. Optionally search the company catalog (`search` on `cost_type` and `assembly`) to reuse matching catalog items by `cost_type_id` or `assembly_id`. Use inline custom `type: "assembly"` sections and `type: "cost_item"` lines for anything not in the catalog.
3. Call `build_job` with the complete structured estimate tree:
   - Pass `job_name` (and optional `customer_id`, `address`, `city`, `state`, `zip`) to create a new job, or `quote_id` to add to or replace an existing job (`replace_existing: true` previews first when lines exist).
   - Declare measurements in `dimensions` (such as `{ code: "fa", equation: 240, unit: "ft2" }`) and tie item quantities to them via `qty_equation`.
   - Price custom lines with `materials` + `labor` + `markup_percent`, or `unit_cost` + `markup_percent`, or exact `unit_price` / `total_price`.
   - Attach interactive proposal choices directly on items or assemblies:
     - **Optional items**: `is_optional: true` with `is_included: false` (unchecked add-on) or `is_included: true` (included-but-removable), plus optional `option_group_name`.
     - **Upgrades and add-ons (`addons`)**: catalog options (`cost_type_id` / `assembly_id`) or custom inline upgrades (`name`, `addon_type: "replace" | "add"`, and pricing).
     - **Color, finish, and style selectors (`variations`)**: `variation_types` with `display` (`swatches`, `round_swatches`, `buttons`, `dropdown`), choice swatches (`name`, `hex`, `price_adjustment`), and `selected` defaults.
     - **Paint color picker (`paint_color`)**: `{ enabled: true, required: true, prompt: "Select a wall paint color" }` with optional `selected_color`.
     - **Customer write-in question (`customer_question`)**: `{ enabled: true, required: false, prompt: "Preferred hardware finish or notes?" }`.
     - **Customer-adjustable quantity (`allow_customer_quantity`)**: `{ enabled: true, min: 1, max: 20, step: 1 }`.
4. Pass `dry_run: true` to preview audited cost, price, tax, and total without saving when helpful, then save with `dry_run: false`.
5. Summarize the saved job (`quote_id`, sections, totals, and every customer-selectable option).

## Path 2: Bolster AI estimator (`start_estimate`, uses AI credits)

Use `start_estimate` when the user wants Bolster's AI to scope and price described work, site photos, blueprints or plans, or an existing quote document automatically. Do not create a blank job first, and do not ask before spending credits when the user already asked for an AI estimate.

1. **Start right away** with `start_estimate`, one per job, all at once when there are several. Pick `mode` by what the user gave you:

   | They gave | `mode` | `fileIds` |
   | --- | --- | --- |
   | Words only: described work | `prompt` | none |
   | Photos of the site | `photos` | the photos |
   | Floor plans, drawings, blueprints | `plans` | the drawings |
   | An existing quote, estimate, bid or itemised spreadsheet, PDF or document to recreate | `import` | that document |

   Put a street address or city in the objective so prices are local. Pass `customerId` and `jobName` when known; pass `quoteId` only to estimate into an existing job (with `replaceExisting: true` to redo it).
2. Find existing Bolster files with `search` on `file`, or upload new ones with `upload_file` first.
3. **While it runs,** ask in one short message for details that sharpen the estimate (sizes, materials, finish, address). Check `estimate_status` about every 30 seconds; report when the step changes.
4. **When ready,** call `get_job` and summarize totals, sections, customer options, and assumptions.
5. **For follow-up edits,** use the `edit-job` skill rather than starting over.
6. **If a run failed,** explain the error in plain words.

Nothing is sent to the customer automatically. For estimating best practices (structure, selectors, sizing), see `references/estimating-best-practices.md` in the `edit-job` skill.
