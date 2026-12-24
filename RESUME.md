# ProtocolForge recovery

Mohan requests GPT-6.3-Astra low on subsequent turns. Keep EDA in cloud only. No GitHub push, publication, submission or spending.
Windows checkout C:\Users\MOHAN\Downloads\Documents\projects\James_street at 6529780ee395fe62f20cced12336074c07864f96. WSL input archive SHA256 da5cdc1e73e16645cba7cce8c77b8e4a87479a7732e87036ea530faeaecff669 rechecked. Commercial summaries rechecked 26/26 each.
Old cloud session 7838 and stage 43 outputs unavailable. Reconstructed release from frozen git archive and official template. Private commit 15e8970a5ef7f39de4ec33d67f0772b43b5b2d3e. ProtocolForge.zip SHA256 16fee53aab5bc6279aef6fbe3992e4fc2c8dc7ee98090c17117869fbdb3839af, saved file file_00000000b6149210bac9cf7de8062819.
Evidence under evidence/. RTL full regression and ports2.log PASS. First harness expected fetch fault on invalid START. Fixed test to match documented HOST_ERR. No RTL change. Config and documentation checks passed.
Physical restart in /workspace/scratch/1e765bfee7f3 on original cloud machine. Session 2586 runs bash flow27.sh && bash post.sh. Inspect evidence/flow.log, release/runs/wokwi and submission, precheck and GL logs before any retry. Unverified until final logs and metrics inspected. Avoid switching machines before saving artifacts. GitHub Actions and SDF not run.
The attached scripts record cloud-specific invocation and versions. Use release workflows for supported hosted reproduction with owner authorization.

Recovered milestone 43. Session 2586 entered 44-openroad-detailedrouting. PF27-stage43.zip preserves stages 01–43 and the resolved config, extracted with the same absolute path. Restore the pinned TT tooling, PDK and release bundle before considering LibreLane resume. Never invoke tt_tool --harden on the restored run directory because that command clears it. This archive is an intermediate checkpoint only.

Latest preference supersedes earlier low setting. Mohan requests GPT-6.3-Astra medium for subsequent project turns. Keep all active jobs intact.
Run 1 session 2586, release/, original constraints, negative electrical checks despite positive setup/hold slack. Early routed standalone checks session 58479 in early/.
Run 2 session 13324, tuned/, no slew/cap violations but nine clock fanout violations against the experimental constraint of five.
Run 3 session 40135, buffered/, original fanout limits with long-wire repair, detailed routing in progress. Run bash post.sh from buffered only after export or use routed-check.sh buffered if Magic and LVS still running. Compare hashes. No release selected yet.

Selected candidate R3 ee6eb3aa1356b54dc4b8150812d94fe3745d6558 in buffered/release, pending physical checks. Original template fanout limits, no disabled checks. Setup and hold pass at all three corners, zero max slew/cap/fanout violations. Router, power grid and antennas clean. DRC active session 40135. Precheck 35440, gate simulation 93093, separate parallel LVS 49408 on identical 64-magic-drc/state_in.json. Inspect buffered/evidence and buffered/checktools/precheck/reports. Compare SHA256 with eventual tt_submission export. R3 contains no RTL or firmware changes from the frozen source. Preserve the full cloud tree during live jobs.

21:44 IST cloud time. R3 selected. Separate LVS session 49408 exit 0, standard-cell black boxes, DEF-based. GLS 93093 exit 0, same SHA256 as routed netlist. Open jobs 40135 (Magic DRC stage 64 and remaining full-flow steps), 35440 (official Tiny Tapeout precheck, currently KLayout connectivity). Older nonselected candidate jobs 2586, 13324, 58479. Never stop/switch cloud computer for a model update. Check for completion before repeating any work.
Cloud env ccarenv_b64_Y2NhcmVudl82YjJiODUyNTI0MDQ4MTkxYmUxZWIzN2QzOTUyMzE3YQ, strict_match=true. Windows env ccarenv_b64_Y2NhcmVudl82YjJiZmI2MWM1NTA4MTkxYmJjN2I4NGIzNzEyMGIyNg.
Run 3 source ProtocolForge-r3.zip file_00000000067c920a83da4ffb882aa722 SHA256 8a3782f1f8a71fc0e5cd4ab03852368d3b34aaa831916ac73a8e10d0eb65326e
Run 3 review PF27-review.zip file_000000005a1092438039afeaff3e096a SHA256 a7b7a7a1baab3c1ac1903b86281ec0b33a5258371edb4b2e8f4a7f4fbad49794
Run 3 checkpoint PF27-routed-r3.zip file_000000000d309212b457f8bc7e0eaa2f SHA256 121b17d4b13d9acb10c6145e1934168a219cb6d6c097ca8013c0d585fb96bc09
Run 3 GDS SHA256 8930703cf0092ef216b63793cc980783a93b2f170ce735f7e63fa8d7c867491e
Library download URLs and project transfer instructions in RECOVERY.md.

22:25 IST. Session 40135 completed full R3 harden and tt_submission export with exit 0. GDS, LEF and netlist match previous routed files by cmp. The flow summary marked Magic clean, but the original raw drc.magic.rpt was EMPTY and did not contain COUNT or DRC Checking DONE. Reject the initial Magic marker pending isolated rerun. Magic confirmation session 85972, script buffered/magic-check.sh, evidence/magic-confirm.log, reports in buffered/release/runs/magic-confirm/01-magic-drc/reports. Precheck 35440 still executing. Older early run (different layout) failed its KLayout process during GFil.d with no marker count. Do not infer R3 results from it.

23:16 IST. TT precheck session 35440 exited 0. All ten cases passed, including KLayout SG13CMOS5L DRC. Exported GDS SHA256 matches. Only pending R3 physical check is the confirmation of Magic DRC (85972).

FINAL superseding entry. R3 Magic confirmation session 85972 exited 0 and printed DRC Checking DONE and COUNT 0. Its GDS SHA256 matches the exported and prechecked GDS. Hosted GitHub Actions, publication, SDF GLS and competition entry remain unperformed. No rerun of completed cloud checks needed unless the actual inputs change.
