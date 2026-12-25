---
name: get-started
description: How to work with a hammerthis.ai simulation project from Cursor. Read this before the first hammerthis.ai tool call in a conversation.
---

# Getting started with hammerthis.ai

hammerthis.ai runs engineering simulations (structural, thermal, fluid flow,
mechanisms, particles, fatigue and crack growth) on cloud solvers. The tools in
this plugin drive the user's own hammerthis.ai account.

## The usual flow

1. `project_list` to see what exists, or `project_create` (optionally with a
   `template` from `template_search`) for a new model.
2. Build the model with `model_addPart` (sizes in mm), `model_addLoad`
   (supports and loads in part-local mm, N, Pa), `model_addLoadCase`,
   `model_addMeshControl`. `workspace_catalog` documents every command.
3. `project_mesh`, then `project_preflight`. Quote the preflight back; fix
   what it flags before going on.
4. `project_solve` ONLY after the user has agreed in the conversation. Solves
   spend the user's hammerthis.ai credits. Then `job_status` until `completed`.
5. `result_summary` (facts with display units), `result_meta`, and
   `result_snapshot` for one rendered image. Quote numbers with their units.
6. Fatigue and fracture: `fatigue_*` / `fracture_*` on top of a stress
   result. `fracture_handbookEstimate` is a closed-form LEFM estimate.
7. `result_handoffs` / `project_handoff` to pass one result on as loads.
8. `hardy_ask` for a question to Hardy, the hammerthis.ai assistant (spends
   credits).

## Rules

- Tools whose description says CONSEQUENTIAL change or remove data, submit a
  solve, or spend credits. Ask the user first, then call the tool with
  `confirm: true`. Without it the server refuses with APPROVAL_REQUIRED.
- Raw result files and meshes never leave hammerthis.ai. Offer summaries,
  metadata and snapshots instead.
- The plugin cannot change the account, plan, billing or API keys. Point the
  user to the hammerthis.ai desktop (Account menu).
- Built-in fatigue material cards are illustrative; say so when quoting a life.
- If a call fails with VERSION_CONFLICT, call `project_get` and retry.
