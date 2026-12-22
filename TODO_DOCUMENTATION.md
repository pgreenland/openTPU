# Documentation TODO: possible future improvements

Follow-up list from the 2026-12-22 audit of `docs/` against the codebase (`main` @ d84db557).
The mechanical corrections already landed on branch `docs/audit-fixes` (commits d88e1b9d,
13dacb7a, af07f02d); this file tracks what was deliberately left, roughly in priority order.
Nothing here is urgent — each is a documentation/code consistency improvement, not a broken
build.

## 1. The production-image lineage (board.md) — needs owner input

`board.md`'s bitstream table (section "Which bitstream to load") tops out at
`deploy_champ_e698dcd7` ("production since 2026-09-29"), but the README tracks a newer
133.33 MHz production image and `offload.md` tracks a newer one still:

- README:51 — build B, `deploy_fused133c_79c5707a`, production since 2026-10-01.
- offload.md:4081 — `deploy_em_91a9c2d3`, production since 2026-10-12.

Adding rows for these to `board.md`'s table needs each image's build command and timing
margins (WNS / WHS), which are not in the tree (the README gives build B's decode speeds but
not its build recipe). Related knot: `board.md:48` calls "MX production 8b33206e's
configuration" (MCOLS=4) while `targets/ypcb-00338.toml`'s default variant is `m8`
(MCOLS=8, release r2.1) — "production" is ambiguous between at least three things.

The clock question is settled (133.33 MHz is the tree's truth; the 150 MHz / r150o claims in
`timing_ffs.md` and `litedram.md` are annotated as not reflected in the tree). This item is
the separate "which 133.33 MHz image is current" question.

## 2. board.md section 5 "Clocks and the roofline" — MIG-era table

The clock and DDR tables still describe the removed MIG build:

- `board.md:698` — `core_clk | 100 MHz`; the production default is 133.33 MHz
  (`boards/ypcb-00338/Makefile` `CORE_MHZ ?= 133.33`, `targets/ypcb-00338.toml`
  `core_mhz = 133.33`). 100 MHz is the `FAST=1` development build.
- `board.md:711` — `800 (default)`; the default is DDR3-1066 (`Makefile` `DDR ?= 1066`,
  `run_vivado.sh` rejects any other speed).
- `board.md:699-702` — `clk_200`, `clk_mig`, `ui_clk0/1`, `DDR3 CK` rows keyed to MIG; the
  MIG path was removed in 09c7ead0 and the board runs LiteDRAM.
- The 12.8 GB/s roofline baseline (`board.md:756,760,887,1428`) assumes 100 MHz. At 133.33 MHz
  the 128-byte port is 17.07 GB/s, which already matches DDR3-1066's ~17.1 GB/s peak — so the
  "faster DDR3" argument (`wide_dram.md`, now annotated historical) no longer follows.

## 3. Model coverage gaps

`opentpu/llm/__init__.py` `MODELS` registers 19 short names; the docs cover fewer:

- `qwen35-27b` (Qwen3.5-27B) and `qwen38-27b` (Qwen3.8-27B) are runnable via `--model` but
  have no doc coverage anywhere. `qwen35-27b` even has a recommended mix in
  `opentpu/llm/formats.py` `MIXES` ("attn=fp4,delta=fp4,mlp=fp4"). `formats.md`'s "Choices"
  list skips 27B silently.
- README's `otpu-chat` model line is narrower than the registry (it lists the main models; the
  full set is in `host.md` section 6 and the code).
- `formats.md:32-38`'s streamed-MoE list omits `minicpmv-35b` (present in
  `opentpu/host/streamed.py` `FORMATS`), though `minicpmv.md` 5.1 documents its own formats.

## 4. Remaining dead references to unmerged-branch artifacts

Disclosed in place, but candidates for landing the branch or removing the citation:

- `offload.md:4736` — markdown link to `docs/les/lookahead-expert-scheduling.md`; `docs/les/`
  has never been committed. The LES implementation itself exists (`tools/offload/lesim.py`,
  `tests/test_lesim.py`), so the link target could point at the code or be re-worded.
- `docs/dsp_pumping.md` (11 citations across `mx_mxu.md`, `vpu_pump.md`, `tiled_prefill.md`)
  and `rtl/exp/dsp_pump` (3 in `mx_mxu.md`) — on the unmerged `dsp-pump` branch. The merged
  pumped array is `MXU_PUMP` / `otpu_mxpc` in `rtl/mxu/otpu_mxu.sv`; the UltraScale+ pump
  experiment is `rtl/exp/pump_us/`.
- `rtl/exp/infra_hunt/` (`infra_hunt.md`) — honestly disclosed as staying on branch
  `infra-hunt2`.

## 5. Minor factual / completeness items

- `formats.md:61-63` — the "kinds" sentence lists attn, mlp, gateup, down, head, conv (LFM2),
  delta (Qwen3.5) but omits gemma4's `ple` / `experts`, GPT-OSS's `wq`/`wk`/`wv`/`wo`, and
  MiniCPM-V's formats. (The doc's own E2B section mentions `ple`, so it is an incomplete
  general statement, not a contradiction.)
- `quant.md:56-57` — "the CLIs' `--wformat` take `nvfp4` too" is true for otpu-chat,
  compare_hf, decode_profile and selftest, but not for `tools/perf_qwen.py` or
  `tools/bench_llm.py` (choices int8/int4/fp4).
- `mtp.md:267` — line citation drifted: "our loader skips `mtp.*` today
  (opentpu/llm/qwen3.py:130)"; the skip is now at qwen3.py:174.
- `targets.md:29` — lists `bcu1525` (platform id 2) in the target table with no status note;
  `targets/bcu1525.toml` says "Not yet built". The variant table (`targets.md:37-52`) marks
  production vs experimental, so the missing caveat is inconsistent.
- `host.md:30-37` — the command table lists 7 of pyproject's 12 `[project.scripts]`
  (omits otpu-memcal, otpu-ddr4, otpu-bmc — BCU1525 tools documented in `bcu1525.md`). Scope,
  not error.

## 6. Stale otpu-smi version strings — deliberately left

`host.md:1238` (0.1.0), `bcu1525.md:747` (0.4.1), `bcu1525_sysmon.md:148` (0.4.1) vs the
current `0.4.2` (`opentpu/host/smi.py`). These are dated transcripts and session records of
which otpu-smi version produced each output, so editing the numbers would falsify the records.
If desired, add a "(version at the time)" annotation rather than changing the figures.

## 7. Code-side inconsistencies found during the audit (not docs)

- `boards/ypcb-00338/Makefile:16-17` comment says "TARGET: ... m8, the default" but
  `targets/ypcb-00338.toml:11` sets `variant = "m4"` (and `opentpu/target.py` uses the file's
  `[target] variant` as the default). `board.md:34` ("its default variant m4") is correct; the
  Makefile comment is wrong.
- `boards/ypcb-00338/run_vivado.sh:14` says "TMEM_IMPL=1 ... (0 the default)" while `:70`
  defaults to `${T_TMEM_IMPL:-3}`.

## 8. Measurement tables not re-derived

Card qualifications, timing slack, Vivado utilization and benchmark cycle counts were treated
as historical records and not re-run during the audit. Some may be stale against the current
RTL; a re-qualification pass (`tools/qual/`) would confirm, but that needs a card and is out of
scope for a documentation audit.