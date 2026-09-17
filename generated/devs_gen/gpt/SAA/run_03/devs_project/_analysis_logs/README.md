# Intermediate generation artifacts

These files are the saved intermediate outputs for the SAA case study described
in the paper. They belong to the same generation as the Python files in the
parent `devs_project` directory.

- `requirement_ledger.json`: sectioned input and the complete extracted requirement index.
- `global_plan.json`: initial model hierarchy and requirement associations.
- `detailed_plan_root_candidates.json`: root-plan draft supplied to finalization.
- `detailed_plan_root.json`: finalized root plan and inherited child contracts.
- `global_plan_with_detail_links.json`: hierarchy after detailed requirement links were added.
- `full_plan_tree.json`: complete detailed plan tree.
- `system_registry_v1_post_build.json`: component interfaces recorded after code generation.
- `runner_root_contract.json`: root constructor contract supplied to runner generation.
- `llm_call_summary.json`: aggregate call counts and resource measurements.

Raw provider responses and per-call prompt transcripts are not included.
