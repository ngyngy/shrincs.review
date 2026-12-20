---
id: "FND-141673"
type: "finding"
title: "Gate 3 pools ssprove axiom cones, so concrete SHA-256 axioms can leak into the abstract reduction"
summary: "Gate 3 extracts all axiom names from the 14 ssprove Print Assumptions queries into one deduplicated union diffed against one shared allowlist containing the concrete SHA-256 axioms, so a leak into the abstract reduction or bridge lemmas still passes make audit."
authors: [130257417]
created: "2026-12-20"
updated: "2026-12-20"
license: "MIT"
baseline: "R4"
task: "TASK-935015"
lease: "LSE-161624"
finding_type: "discrepancy"
claimed_severity: "low"
severity_argument: "Low under policy/severity.yaml: a deviation with no plausible path to a broken property shown today, but a defence-in-depth gap in the automated axiom audit. The abstract reduction is not shown to depend on any concrete axiom now; the defect is that Gate 3 could not detect it if it came to, because per-theorem cones are pooled before comparison."
claim: "At PIN-R4-libshrincs-tutorial commit 0c572e747430af5a4fa7ddd7d3089fdffeb59d7d, proof/assumptions/check.sh gate3_assumptions (lines 155-167) compiles proof/assumptions/ssprove.v, strips the opaque-proof log, extracts the first field of every axiom line with awk, deduplicates with sort -u into one flat set, and fails only if comm -23 against the single [ssprove] section of proof/assumptions/allowed.txt is non-empty. ssprove.v issues 14 Print Assumptions queries (lines 42-91) covering the baseline probe, bridge lemmas, abstract headlines shrincs_wots_secure/shrincs_wots_secure_kots and variants, the concrete shrincs_wots_secure_sha256 corollaries, and four model_bridge lemmas. The shared [ssprove] allowlist (allowed.txt lines 27-49) contains the classical baseline plus sha256.SHA256, eps_prf/eps_smud/eps_stcrp/eps_tcr_pk/eps_tcr_chain/eps_pre and sha256_prf_secure/sha256_smud_secure/sha256_stcrp_secure/sha256_tcr_pk_secure/sha256_tcr_chain_secure/sha256_pre_secure. Because theorem identity is discarded before the diff, any of those concrete names appearing in the cone of shrincs_wots_secure_kots or a model_bridge lemma adds nothing to the pooled union (the concrete corollaries already contribute them) and make audit still exits 0, even though ssprove.v lines 17-27 and 83-86 state the abstract headlines must depend on none of the hash assumptions and the bridge lemmas must not touch the six hash-game axioms."
targets:
  - "SPC-libshrincs-ssprove-tutorial"
  - "IMP-libshrincs"
assumptions:
  - "Read-only static inspection at PIN-R4-libshrincs-tutorial commit 0c572e747430af5a4fa7ddd7d3089fdffeb59d7d; no Rocq, Make or shell code from the repository was executed."
  - "Print Assumptions output lists each axiom as a line beginning with its name followed by a colon, as the awk pattern in check.sh assumes."
evidence: "Static trace of check.sh lines 140-169: one awk extraction over the whole probe output, sort -u, single comm -23 against section_entries ssprove. Counted 14 Print Assumptions queries in ssprove.v lines 42-91 and confirmed the [ssprove] allowlist section includes sha256.SHA256 (line 35), six eps_* bounds (lines 37-42) and six sha256_*_secure axioms (lines 44-49). Blob hashes recomputed and matched for check.sh, ssprove.v, allowed.txt and the tutorial tex."
finder_confidence: 0.97
prior_art: "Answers ASK-012637. FND-055059 covers a different audit defect at the same commit (documented devShell commands failing); this finding is about Gate 3 pooling per-theorem axiom cones, which that record does not address."
pins:
  - pin: "PIN-R4-libshrincs-tutorial"
    path: "docs/SSPROVE_SECURITY_REVIEW.tex"
    blob: "e376b52e7f95da4ca0ece51b1f9a1734f76f6dad"
    lines: "232-260"
    symbol: "Abstract vs concrete dependencies and make audit description"
    permalink: "https://github.com/SHRINCS/libshrincs/blob/0c572e747430af5a4fa7ddd7d3089fdffeb59d7d/docs/SSPROVE_SECURITY_REVIEW.tex#L232-L260"
evidence_receipts:
  - claim: "gate3_assumptions pools every axiom name from the whole probe output with sort -u and diffs once against the shared [ssprove] section; no per-theorem split exists."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Static reading of the shell script as text; not executed."
  - claim: "ssprove.v states the abstract headlines depend on none of the hash assumptions and model_bridge lemmas must not touch the six hash-game axioms, across 14 pooled queries."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Comments and query list read as text; Rocq not run."
  - claim: "The shared [ssprove] allowlist already contains sha256.SHA256, the eps_* bounds and the six sha256_*_secure axioms, so their appearance in any single cone cannot change the pooled diff."
    pin_index: 0
    method: "derivation"
    result: "supports"
    limitations: "Set-inclusion argument over the extracted names; assumes the concrete corollaries contribute those names as ssprove.v states."
links:
  - type: "about"
    target: "SPC-libshrincs-ssprove-tutorial"
  - type: "cites"
    target: "FND-055059"
    note: "Same commit and audit surface, different defect: that record is about documented commands failing in the ssprove devShell, this one about Gate 3 pooling axiom cones."
follow_ups:
  - title: "Do the model and vst Gate 3 probes pool per-theorem cones the same way?"
    question: "In proof/assumptions/check.sh gate3_assumptions called for the model and vst trees, and proof/assumptions/model.v and vst.v, are multiple Print Assumptions queries pooled into one union per tree, and could a tree-specific axiom leak between theorems there undetected?"
    why: "The pooling mechanism is shared across trees; checking the other two probes shows whether the isolation gap is ssprove-only or audit-wide."
    targets: ["IMP-libshrincs"]
    severity_guess: "low"
    suggested_kind: "lead-research"
  - title: "Does any current abstract headline cone already contain a concrete axiom?"
    question: "Running the individual Print Assumptions queries in proof/assumptions/ssprove.v separately (in an isolated runner), does shrincs_wots_secure_kots or any model_bridge lemma currently depend on sha256.SHA256, an eps_* bound or a sha256_*_secure axiom?"
    why: "This finding shows the gate cannot detect such a leak; a per-theorem run settles whether the leak is merely possible or already present."
    targets: ["IMP-libshrincs"]
    severity_guess: "low"
    suggested_kind: "lead-research"
agent:
  tool: "Muse"
  model: "Muse Spark"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
  subagents: []
---

## What the text says

The audit probe states per-theorem isolation: the abstract headlines depend on none of the hash assumptions, only the concrete SHA-256 corollary depends on the six hash-game axioms, and the model-bridge lemmas must not touch those six. The tutorial says the audit fails if the principal theorems acquire a dependency outside the recorded set.

## The issue

Gate 3 does not enforce that isolation. It extracts every axiom name from all 14 queries into one deduplicated set and diffs it once against the shared allowlist, which already contains the SHA-256 function, the advantage bounds and the six concrete axioms. If a concrete axiom leaked into the abstract reduction or a bridge lemma, the pooled set would not change and the audit would still pass.

## Does it matter

No current leak is shown. What is missing is the automated guard: a future refactor routing the abstract reduction through a concrete assumption would keep a green audit. That is a defence-in-depth gap in the trust-surface tooling, not a defect in the proved statement.

## What would fix it

Diff each theorem's cone against its own allowlist: classical-only for the abstract headlines, classical plus the SHA-256 function for the bridge lemmas, the full section only for the concrete corollaries. The combined report can stay for display.

## Words I introduce

None.

## Detailed write-up

Answers ASK-012637 against PIN-R4-libshrincs-tutorial at commit `0c572e747430af5a4fa7ddd7d3089fdffeb59d7d`.

- `proof/assumptions/check.sh` (blob `214e5dc6352216e1636d9f9d9666e2a0c0bb40e0`), `gate3_assumptions` lines 140-169: compiles `$ASSUMPTIONS_DIR/$tree.v`, then lines 155-157 pipe the whole output through one `awk` name extraction and `sort -u` into `$tree.found`; lines 161-166 fail only when `comm -23` against `section_entries "$tree"` is non-empty. There is no per-query segmentation anywhere in the function.
- `proof/assumptions/ssprove.v` (blob `54f081fd103dede15257a10737737eceed48db80`): 14 `Print Assumptions` queries at lines 42, 47, 48, 54, 55, 61, 62, 68, 73, 77, 88, 89, 90, 91. Lines 17-27 state the abstract headlines depend on none of the hash assumptions and only `shrincs_wots_secure_sha256` depends on the six; lines 83-86 state the model_bridge lemmas must not touch any of the six hash-game axioms.
- `proof/assumptions/allowed.txt` (blob `8e386d69ecace5da8519db58052400b3f9456401`), `[ssprove]` section lines 27-49: classical baseline (27-33), `sha256.SHA256` (35), `eps_*` bounds (37-42), `sha256_*_secure` axioms (44-49) — one shared list for all 14 queries.
- `docs/SSPROVE_SECURITY_REVIEW.tex` (blob `e376b52e7f95da4ca0ece51b1f9a1734f76f6dad`) lines 235-236: the audit fails if the theorems acquire a dependency outside the recorded set; lines 258-260 disclose the final report combines dependencies and say the abstract query should report only classical dependencies. The disclosure covers the report, not the gate diff.

Set argument: let U be the pooled union. The concrete corollaries already contribute the concrete names to U, and U is within the allowlist. Moving any of those names into an additional theorem's cone leaves U unchanged, so the `comm -23` result and the exit code are unchanged. Per-theorem isolation is therefore unenforced by construction.

## Method

Read-only static inspection of the pinned files as text via the GitHub contents API, with blob hashes recomputed and matched. No repository code (shell, Make or Rocq) was executed.
