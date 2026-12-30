---
name: vle-review-pr
description: >-
  Use this skill when reviewing, auditing, or triaging a task Pull Request in
  vision-last-exam (e.g., "审一下 PR #8", "review PR 9", or checking a contributed
  Harbor 1.4 task or task-fix PR before merge).
---

# VLE Task PR Review Runbook

Follow these steps when reviewing Pull Request `#<PR_NUMBER>` in `vision-last-exam`. Do **not** merge, approve, close, or post GitHub comments unless explicitly instructed by the maintainer after reading your report.

> **Scope & human-in-the-loop rule:** This skill supports two review modes—**`task-fix`** (engineering, low-value spam filtering, and frozen-baseline integrity against Part C of [references/prescreen_rubric.md](references/prescreen_rubric.md)) and **`new-task`** (engineering + structured 4-dimension pre-screen against [docs/TASK_DESIGN.md](../../../docs/TASK_DESIGN.md) and Parts A–B of [references/prescreen_rubric.md](references/prescreen_rubric.md)). If the PR sticky card already includes an automated API pre-screen report (from `scripts/ai_prescreen_pr.py`), inspect its findings first instead of repeating mechanical checks, and focus your effort on **Part B advisory risks and direct human-eye inspection of raw media, physical solvability, and genuine difficulty**.

### Issue Severity & Review Calibration

- Distinguish blocking issues from non-blocking suggestions. Minor suggestions alone should not prevent approval.
- Blocking issues include incorrect ground truth, genuine ambiguity, broken scoring, answer leakage, missing mandatory evidence, and other violations that materially affect benchmark validity.
- Do not introduce additional acceptance requirements beyond the documented review standards.
- When severity is uncertain, explain the practical impact before recommending `Request changes`. Follow the mode-specific rules in Step 4 for mandatory requirements, low-value `task-fix` triage, and frozen-baseline disputes.

## Step 1: Inspect PR Scope & Queue Policy

```bash
gh pr view <PR_NUMBER> --repo vision-last-exam/vision-last-exam --json number,title,headRefOid,labels,reviews,statusCheckRollup,body
gh pr diff <PR_NUMBER> --repo vision-last-exam/vision-last-exam --name-only
```

Check:
- **New task (`new-task`):** modifies only one new `tasks/<task-id>/` directory (`1 PR = 1 Task`) and no outer repo files.
- **Existing task repair (`task-fix`):** modifies only existing `v0.1` task directories in [registry.json](../../../registry.json) (same-class multi-task batching is allowed; mixing new tasks and frozen tasks is not).
- **Directory whitelist:** uses only `task.toml`, `instruction.md`, optional `NOTICE`, `environment/`, `solution/`, `tests/`, and optional `authoring/`.
- **Two-reviewer gate:** note whether CI is green on the current head SHA and how many eligible approvals (`k / 2`) exist on that commit.

## Step 2: Check Out & Run Static Validator

```bash
gh pr checkout <PR_NUMBER>
git sparse-checkout add "/tasks/<task-id>/environment/assets/**" 2>/dev/null || true
python3 scripts/validate_tasks.py "tasks/<task-id>"
# Zero-API pre-screen (prompt leak, label periodicity, motion score & first+last-frame 3x3 contact sheet):
python3 scripts/prescreen_media.py "tasks/<task-id>"
# Optional GPT API pre-screen (requires OPENAI_API_KEY; follows references/prescreen_rubric.md):
# python3 scripts/ai_prescreen_pr.py --prs <PR_NUMBER> --dry-run
# For batched multi-task `task-fix` PRs, run the full diff gate instead:
python3 scripts/validate_tasks.py --pr-base origin/main
```

See [validate_tasks.py](../../../scripts/validate_tasks.py) for the 30 MiB Git cap (`stage_large_assets.py` for `> 30 MiB`), `task.toml` schema, `Dockerfile` portability, offline binary `{0, 1}` rules, and `ffprobe` / EXIF anti-leak checks.

## Step 3: Code Safety & Verifier Robustness (Both Modes)

Read `task.toml`, `instruction.md`, `environment/Dockerfile`, `solution/solve.sh`, `tests/test.sh`, `tests/evaluate.py`, `tests/gt*` (when inspecting GT structure/provenance), and any `authoring/` files in full before running containers:

1. **Code safety:** Confirm no network, credential, or host-escape commands exist in `Dockerfile`, `solve.sh`, `test.sh`, or `evaluate.py`. Exception: `environment/Dockerfile` may fetch `> 30 MiB` media at image build time from `https://huggingface.co/datasets/vision-last-exam/vle-assets/resolve/<40-char-sha>/tasks/<task-id>/...` when verified by `sha256sum -c -`.
2. **Instruction <-> Verifier alignment:** Every JSON key, type, unit, coordinate frame, completeness/bijection rule, and tolerance enforced in `tests/evaluate.py` must match `instruction.md` verbatim, with synthetic placeholders (never real GT values) in prompt examples.
3. **Strict binary `{0, 1}` & verifier robustness:**
   - Must write `reward.txt` (`0` or `1`, never `reward.json`).
   - **Blocking — crash-free malformed & strict JSON handling (verified by CI on new tasks):** Missing/empty files, bad JSON, missing fields, wrong types, `null`/`NaN`/`Infinity`, and duplicate JSON keys (new tasks; frozen `v0.1` exempted unless hardened) must exit `0` with `reward = 0`.
   - **Advisory recommendations (do not block approval alone unless causing real scoring failure):** Bijection exact key-set completeness, whitespace-colliding JSON key rejection, and avoiding pre-threshold `round()` float drift on inclusive boundaries.

## Step 4: Mode-Specific Audit

### 4A. `task-fix` Mode (Frozen `v0.1` Baseline — see Part C of `references/prescreen_rubric.md`)

1. **Low-value / invalid fix screen (`CLOSE` without merging):** Immediately recommend **`CLOSE`** if the PR diff hits any of the 4 deterministic `FIX_CLOSE_CODES`:
   - **`fix_authoring_only_no_defect`:** Every changed file is under `tasks/*/authoring/` (e.g., adding an offline verification script to an already-verified task solved by frontier models) with zero real prompt, verifier, GT, asset, or runner fixes.
   - **`fix_synthetic_adversarial_corner_case`:** A single-task or fragmented patch on frozen `v0.1` whose sole purpose is guarding synthetic inputs that never occur in real model evaluations—unpaired UTF-16 surrogates (`\ud800`), non-standard JSON `NaN`/`Infinity`/`1e1000`, rejecting extra top-level JSON keys, or rare Unicode hyphens (`U+2010`/`U+2011`). *(Do NOT close multi-task batched `§4.3` duplicate-key or pre-threshold float-rounding hardening, or PRs fixing a real scoring/prompt defect.)*
   - **`fix_single_alias_whack_a_mole`:** Appending 1–3 isolated synonym phrases to an already-enumerated open-phrase alias table on frozen `v0.1` (e.g., adding `"bottle top"` to a 140-alias location table). *(Do NOT close systematic fixes explicitly promised in `instruction.md` such as missing singular/plural forms, or physically indistinguishable orthographic variants in silent lip-reading/transcription.)*
   - **`fix_prompt_leak_or_script_rewrite`:** Injecting solver formulas, YUV/RGB pixel thresholds, pixel-vote rules, or rewriting a visual task into a scripting protocol inside `instruction.md`. *(Do NOT close disclosures of missing physical instrument calibration constants such as rolling-shutter scan rate in Hz/px.)*
2. **Frozen-baseline / design change (`HOLD FOR V0.2`):** If the PR alters frozen `v0.1` `environment/assets/`, `tests/gt*`, tolerances, label shuffling, or solvability semantics, do **not** recommend `APPROVE` to `main`—return **`HOLD FOR V0.2`** (`design-todo`) so maintainers decide whether to retarget to `v0.2` (with `allow-frozen-gt-edit` if needed) or close.
3. **Substantive fix (`APPROVE`):** Confirm minimal diff, regression verification, and green CI for genuine defects (prompt/verifier rule alignment, prompt-promised singular/plural or transcription equivalents, runner path bugs like hardcoded `/workspace`, or well-batched `§4.3` robustness hardening).

### 4B. `new-task` Mode (4-Dimension Pre-Screen via [docs/TASK_DESIGN.md](../../../docs/TASK_DESIGN.md) & Parts A–B of `references/prescreen_rubric.md`)

1. **Positioning & Originality (§1):**
   - Check `[metadata].domain` (matches real-world discipline, not recording device) and `[metadata].capability` (`Micro-Perception` vs `Hyper-Capacity` vs `Super-Decoding`).
   - Search **`registry.json` (`v0.1`), the `v0.2` staging branch, AND open PRs in the same domain** to catch near-duplicate variants or same-source re-uses lacking a qualitative change in visual bottleneck.
2. **Difficulty Threshold, Superhuman Anchor & Clean Output Design (§2):**
   - Enforce **dual anchors (AND)**: superhuman visual/physical bottleneck **AND** genuine frontier-model difficulty. Domain expertise (medicine, metallurgy, paleography, earth sciences) is welcome, provided the core visual bottleneck still exceeds human limits and GT is independent/objective.
   - Check all **9 high-confidence `SUBSTANTIVE_REJECT_CODES`** in `references/prescreen_rubric.md` (with self-contained criteria & anti-false-positive guardrails):
     - **Routine action naming / officiating / Re-ID / static segmentation (`human_action_naming_or_officiating`):** Reject naming official techniques from full sports broadcasts (judo throws, sumo winning techniques, gymnastics elements, figure-skating jumps), routine referee/VAR calls (offside), routine person/player Re-ID, or binary mask segmentation (`Dice`/`IoU`/`clDice`) on high-contrast static foregrounds (leaf veins, aerial boulders, tree crowns). *Contrast:* Truncated sports clips predicting unobserved outcomes (make/miss right after release, blackout rebounds) ARE valid `Super-Decoding`/`Hyper-Capacity`.
     - **Mental-calculator crop/coordinate trap or synthetic CAD (`artificial_crop_coord_or_cad_trap`):** Reject artificially cropping & D4-rotating scenes whose natural visual answer is human-obvious (e.g., dartboard scoring) to force out-of-frame pixel-coordinate/homography regression, or picking marks on synthetic greyscale 3D CAD renders. *Contrast:* Uncropped real-world hidden physical quantities (onboard vehicle speed in km/h, raw polarimetric water-level differences, real pottery sherd 3D pose) ARE valid.
     - **Public classification-dataset collage or reference-solver reverse-filtering (`public_dataset_collage_or_reverse_filtering`):** Reject stitching labeled training + test samples from public classification datasets (e.g., `Kuzushiji-49`) into artificial non-linguistic cards, or admitting in `authoring/` that samples/trajectories/slices were filtered to keep only those solved by SIFT / optical flow / a reference script. *Contrast:* Real archival scans and unfiltered bespoke physics/bio scripts where code-enabled frontier models fail ARE valid.
     - **Tabular ML anchor-solvable (`tabular_ml_anchor_solvable`), saturated static classification wrapper (`>= 75%`, `saturated_static_classification_wrapper`), and independent all-or-nothing stacking (`N >= 15` & `>= 90%`, `near_saturated_independent_stacking`):** Strictly distinguish genuinely coupled `II. Hyper-Capacity` systems (shuffles, puzzles, coupled multi-point non-rigid tracking, interwoven crossings) from stacking mutually independent items.
   - **Frontier self-evaluation (`§2.2`):** Require `>= 1` mainstream frontier model run airgapped with code execution enabled (`web_search = 0`), disclosing `X/N` per-item accuracy on multi-item tasks.
   - **Clean output (`§2.3`):** Bounce bloated `>= 10` derived summary fields or open natural-language phrase fields graded by manual synonym/alias lists (outside verbatim transcription of unique canonical text).
3. **Theoretical Solvability & Objective GT (§3):**
   - Audit the 3–4 sentence **`Solvability Reason`** for (a) decisive frames/regions/bands, (b) extraction & derivation chain, and (c) uniqueness & tolerance. **Reject post-hoc uncalibrated pixel-line thresholds** (e.g., cropped broadcast clips with no floor or scale bar where venue-specific background-logo lines are fitted post-hoc from judge calls).
   - Verify GT originates from independent objective measurements—reject subjective visual estimates, **manual hand tracings**, **mouse-clicked dataset keypoints**, or LLM pseudo-labels (`missing_or_subjective_gt_provenance`).
4. **Anti-Cheat, Sidecar Shortcuts, & Low Random Baseline (§4):**
   - Confirm media/filename/EXIF sanitization, truly shuffled label order (blind text-only baseline = `0`), and discrete random-guess probability `< 5%`.
   - **5-Minute Active Shortcut & Classical-Baseline Probe (REQUIRED when applicable):**
     - **Sidecar metadata-only check:** Whenever `/workspace/` ships auxiliary `.json`, `.csv`, or `.txt` files alongside media, test whether a 0-pixel script reading only `instruction.md` and those non-media files scores `reward = 1` → `[Reject]`.
     - **Classical CV / ML template check (respecting the tool-use boundary):** Using OpenCV/Python as a visual instrument is allowed; reject only standard tabular ML (RF/KNN/SVM/Ridge on anchors/patch stats) or untuned generic CV templates / reverse-filtered subsets. On `audio_visual` tasks check audio-only & AAC packet-size shortcuts; on forensics tasks check JPEG ELA shortcuts.
5. **Mandatory Human-Eye Inspection & Handoff:** Always inspect raw images or extracted video frames directly (not just a downscaled 3×3 thumbnail) with GT in hand to verify exclusive visual evidence, and list concrete `human_eye_checks` for the next reviewer.

## Step 5: Containerized Harbor Oracle & Nop Check

If CI's `harbor-oracle` job has not already passed on the current head SHA (or if re-verifying locally):

```bash
harbor run -p "tasks/<task-id>" --agent oracle --env docker   # must score 1.0
harbor run -p "tasks/<task-id>" --agent nop --env docker      # must score 0.0
```

## Step 6: Concise Output Format (<= 16 lines)

Return only:
1. **Mode & Verdict:**
   - **`task-fix`:** `APPROVE` / `REQUEST CHANGES` / `HOLD FOR V0.2` (`design-todo`) / `CLOSE` (with `FIX_CLOSE_CODES` reason)
   - **`new-task` (3-tier curation — Open `v0.2-candidate` evaluation pool, no early merge):**
     - `[Strong Accept]` (`Approve`) — high-originality, hard, clean task recommended for the `v0.2-candidate` primary evaluation pool (once `2/2` approved, stays open with `v0.2-candidate` until post-eval official release merge to `main`)
     - `[Borderline]` (`Approve` + add `v0.2-borderline` label) — meets all 4 criteria with no blocking issues, held open in the `v0.2-candidate` + `v0.2-borderline` shortlist for comparative selection before release
     - `[Needs Fix]` (`Request changes`, keeps PR **open** in `waiting-on-author`) — in-place fixable issues only
     - `[Reject]` (`Request changes` → **auto-closes the PR**) — fundamental design/solvability/shortcut/saturation blockers matching one of the 9 `SUBSTANTIVE_REJECT_CODES`. **Never open a `[Needs Fix]` review with `[Reject]`.**
2. **Gate Results:** `validate_tasks.py` + `harbor oracle/nop` + current approvals (`k / 2`)
3. **Blocking Issues** (`file:line`): exact scope, safety, verifier, leak, or `TASK_DESIGN.md` failures
4. **Human-Eye Checks:** *(new-task or borderline fix)* exact media/physics/difficulty items the reviewer must inspect directly
5. **Draft Reply:** short, polite, clear GitHub comment ready to paste
