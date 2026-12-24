# ProtocolForge R3 | Verified cloud build

**Cloud checks passed. Hosted GitHub Actions and submission remain open.** Use this package instead of earlier review or recovery archives. The official flow exported tt_submission/ and its GDS, LEF and Verilog match the checked routed files byte for byte. Check tt_submission/commit_id.json and tt_submission/pdk.json for the build identity. Ignore older rejected candidates for release purposes.

| GDS verification | Where to verify |
|---|---|
| Tiny Tapeout precheck PASS 10/10 | precheck/results.md and results.xml include the SG13CMOS5L KLayout DRC, pin, boundary, layer, cell, analog and syntax checks |
| Magic DRC PASS | magic-confirm/01-magic-drc/reports/drc.magic.rpt contains COUNT 0. evidence/magic-confirm.log records DRC Checking DONE. The initial flow reported success with an empty raw report, so a separate full Magic DRC ran against the identical GDS. Do not use the empty flow/drc.magic.rpt as evidence |
| Netgen LVS PASS | flow/lvs.netgen.rpt and lvs.netgen.rpt both end with Circuits match uniquely |
| Functional gates PASS | evidence/gl-results.xml records one integrated test with zero errors and failures. The SHA256 in evidence/gl.sha256 is the exported Verilog hash |

On Windows, open PF27_private and read this file first. The complete evidence ZIP contains SHA256SUMS.txt. Check any file with Get-FileHash -Algorithm SHA256. Keep the original source checkout and its commercial verification private. The r3.bundle is an offline Git history for the two source commits. To inspect in a separate fresh directory use git clone r3.bundle ProtocolForge. The source zip is an equivalent snapshot with the workflows under .github.

Run 1 had two fast-corner capacitance, ten slow-corner slew and two fanout violations. Run 2 removed capacitance and slew issues but set a fanout target of five that nine clock buffers exceeded. Run 3 retained the original design constraints and buffered long wires. See comparison/ for the earlier reports. No rule violations were waived.

# ProtocolForge | Run 3 review

Open this file in James_street\PF27_private. Keep this folder private. Only the contents of ProtocolForge-r3.zip are the candidate source tree. Extract it and put the contents of ProtocolForge at the root of a separately authorized repository. The older ProtocolForge.zip lacks the physical fixes. Do not submit a checkpoint ZIP.

## What to inspect

1. Read ProtocolForge/docs/info.md for wiring and host timing. Start with CS high and reset low for at least two clock edges. See docs/hierarchy.md and docs/isa.md for the design and programming interface.
2. Open layout.png for the KLayout render of the routed 8×4 design. Use the .gds for geometric inspection. The image alone establishes no checks.
3. Check evidence/rtl.log for 18,965,337 cycles and seed 20261223. The 16 random programs account for 978 compared cycles. Directed checks include maximum WAIT and unsafe pins. The port bench in evidence/ports2.log passes on RTL. The earlier harness initially confused invalid START (host error) with a fetch hole (fault 01). The test was corrected before running gate simulation. The owner's saved verification/sim/logs/regress_questa.summary and regress_vcs.summary each report 26/26. They were reviewed, not rerun.
4. Open timing/summary.rpt and the min.rpt and max.rpt reports per corner. The first paths show the tightest constraints. Check metrics.csv for design__max_*_violation__count, route__drc_errors, design__power_grid_violation__count and design__lvs_error__count. These metrics come from the same routed state with the separate parallel LVS stages. DRC and precheck have their own reports.
5. Compare the routed hashes in evidence/routed.sha256 with the .gds, .lef and .v files. The candidate is ee6eb3aa1356b54dc4b8150812d94fe3745d6558. The baseline is Windows commit 6529780ee395fe62f20cced12336074c07864f96. The original cloud session 7838 could not be recovered. The replacement run began at synthesis.

## Checks

| Stage | Result and basis |
|---|---|
| Owner's archived SV tests | PASS in both summaries, with remaining coverage gaps described in docs/validation.md |
| RTL and port regression | PASS. Same RTL, test code and firmware as the first candidate |
| TT docs/config checks | PASS. Source lists, pin interface and 8×4 power pin DEF |
| Mapped synthesis | PASS. 10,930 cells, 226,155.17 µm². Zero unmapped cells and check errors. Four lint warnings |
| Post-route | PASS for router DRC, antenna, power connectivity, setup, hold, slew, capacitance and fanout |
| Physical utilization | 17,323 standard cells, 307,838 µm², 25.48% of core before counting fill. 814,318 µm routed wire length and 103,501 vias |
| Separate LVS | PASS. Read the final line in lvs.netgen.rpt. Netgen matched uniquely with zero mismatches. Template DEF extraction, library cell interiors black-boxed |
| Functional GLS | PASS on the routed netlist. Icarus 13, cocotb 2.1, eight programs on one device. See evidence/gl-results.xml and evidence/gl.log |
| Hosted Actions, SDF simulation, FPGA and silicon | NOT RUN |
| Publishing, competition submission | NOT AUTHORIZED |

## Extracted timing at 20 MHz

| Nominal RC corner | Setup slack (ns) | Hold slack (ns) | Setup and hold WNS/TNS (ns) |
|---|---:|---:|---:|
| Fast, 1.32 V, −40 °C | 28.9823 | 0.1056 | 0 |
| Typical, 1.20 V, 25 °C | 28.5711 | 0.3041 | 0 |
| Slow, 1.08 V, 125 °C | 27.8765 | 0.6434 | 0 |

Worst setup runs from rst_n to uio_oe[6]. Worst hold runs from _14927_ to _15936_. Positive worst slack is distinct from WNS, which is zero when there are no negative slacks. The template fallback SDC uses 50 ns, 10 ns input and output delays, 0.25 ns uncertainty, 0.15 ns transition and 5% derating. Thirty-three unannotated nets become zero under the flow's filter. No custom exceptions. Frequency beyond 20 MHz has not been validated.

## Limitations to review

The five intentionally unused ui_in[7:3] are the only disconnected pins. Both supplies have all shapes connected. Estimated worst drops are 77.7 µV VPWR and 79.0 µV VGND. No package voltage source locations were supplied, so use these as estimates only. The wire-length threshold checker lacks a configured threshold. Repair limits are resizer inputs. Inspect warning.log for skipped LEF58 enclosure constructs, wire-delay cautions and the generic SDC. RTL warnings cover logical width truncation and unused bits. Verify asynchronous inputs and reset against the timing assumptions in docs/validation.md. Digital tests cannot certify metastability or real bus loading.

## Reproduction and release

Use the Actions workflows at repository root after explicit approval. The existing origin MOHANAPRIYANP16/james_street_emulator was readable during the earlier audit. Its visibility and Actions permissions remain unconfirmed. Keep private logs and history out of a public repo. Require authenticated write and workflow access, checkout and third-party Actions allowed, Linux runner time available and an approved branch. No Pages is needed. Inspect test, docs, gds, precheck and gl_test results for that exact commit before publication. Verify current contest requirements and the submission form at https://blog.janestreet.com/protocol-emulator-asic-competition/. Publication and submission need separate authorization.

The cloud used the official ttihp27a support revision in docs/validation.md, Ciel IHP revision e73adb4045731ddec21634146d536380057f6a26 and LibreLane 3.1.0 amd64 GHCR manifest sha256:e2b603ee622ec05352b3311cbbb0eae787781085db929c2eef006c531e536f6a. Image tools ran in an isolated Linux mount namespace. On a matching Linux setup, install pinned TT support tools in tt, set PDK_ROOT and PDK=ihp-sg13cmos5l, then use these commands in a fresh working copy. Harden clears runs/wokwi.

```sh
python tt/tt_tool.py --check-docs --create-user-config --pdk "$PDK"
python tt/tt_tool.py --harden --no-docker --pdk "$PDK"
python tt/tt_tool.py --create-tt-submission --pdk "$PDK"
top=tt_um_mohanapriyan_protocolforge
root=$PWD
(cd tt/precheck && python precheck.py --gds "$root/tt_submission/$top.gds" --tech "$PDK")
cp "tt_submission/$top.v" test/gate_level_netlist.v
(cd test && GATES=yes make && python -m cocotb_tools.check_results results.xml)
```
