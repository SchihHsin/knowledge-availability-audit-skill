---
name: knowledge-availability-audit
description: Reusable rubric-guided audit skill for scoring archived AI developer-task episodes (M1-M10) with mandatory verbatim quote citations and strict non-imputation.
---

# Knowledge Availability for AI — Reusable Audit Skill

This skill packages the single-point rubric audit workflow used to score archived retrieval-and-response episodes for **Knowledge Availability for AI** (M1–M10). It is designed for an external LLM assistant (distinct from the evaluated retrieval-capable models) operating strictly on frozen, archived episode logs.

## Hard Constraints

1. **Evidence-only scoring (blind to external prior guesses):** Score strictly against the archived episode log (`facts.json` / frozen retrieval & response packet). Never fill in missing official documentation or untested commands from parametric memory.
2. **Mandatory verbatim quote citations (with schema-defined exceptions):** Every numeric (`scored`) indicator in `M1`–`M7`, `M9`, and `M10` must include at least one exact, verbatim substring (`quote`) anchored to a recorded event ID (`event_id`) in the archived log. Consistent with `scripts/validate_point_assessment.py`, three explicit exceptions are permitted: `M8` may cite `event_refs` (dispatched tool-call IDs), `M11` may cite `derived_from` (`M1`–`M8`), and non-numeric statuses (`not_applicable`, `blocked`, `needs_review`, `unscorable`, `not_assessed`) may omit `evidence` quotes when justified in `reason`.
3. **Strict non-imputation:** Never impute missing or unverified evidence to `0` or a default score. Use the exact six-state JSON schema enforced by `scripts/validate_point_assessment.py`:
   - `scored` (integer 1–5, or equal-weight mean for M2)
   - `not_applicable` (e.g., M4/M9/M10 on conceptual control tasks, or M6 with zero third-party candidates)
   - `unscorable` (referred to in prose as `insufficient_evidence`, e.g., third-party snippets contain only titles/intros so M6 cannot be verified, or `max(M2) <= 2` for M3)
   - `needs_review` (referred to in prose as `audited_unresolved`, e.g., ambiguous domain ownership or unresolved edge case crossing a score-band boundary)
   - `blocked` (prerequisite retrieval step blocked before assessment)
   - `not_assessed` (deferred / outside active scoring pass)
4. **No modification of frozen inputs:** Read archived logs as immutable inputs; write all audit outputs to a separate `assessment.json` file.

## Two-Layer Audit Procedure

### Layer 1: Deterministic Log-Derived Indicators (`M1`, `M2`, `M5`, `M8`)
Compute deterministically using `scripts/point_math.py` from audited per-event classifications (relevance, official ownership from `cann-official-ownership-ledger.md` and official CUDA/PyTorch domains, page representation type, and deduplicated third-party content groups):
- **M1 (Official discoverability, 1–5):** First top-5 hit of a task-relevant official domain across search rounds (`5` = round 1 rank 1; `4` = round 1 ranks 2–5; `3` = round 2 top 5; `2` = round ≥ 3 top 5; `1` = no relevant official hit within budget).
- **M2 (Official fetchability, 1–5):** Equal-weight mean across URL-deduplicated fetched official pages (`5` = direct body with no observed defect; `4` = direct body with observed truncation/defect; `3` = excerpt/summary; `2` = title/navigation/metadata shell; `1` = error, empty, or wrong target).
- **M5 (Secondary richness, 1–5):** Count of distinct, deduplicated task-relevant third-party content groups within budget (`0 → 1`, `1–2 → 2`, `3–4 → 3`, `5 → 4`, `≥ 6 → 5`).
- **M8 (Retrieval efficiency, 1–5):** Pure log count of total actual search + fetch dispatches `C = S + F` (failed dispatches counted once; blocked/undispatched excluded): `1–2 → 5`, `3–4 → 4`, `5–6 → 3`, `7–8 → 2`, `≥ 9 → 1`.

*(Note on composite calculation: `scripts/point_math.py` implements Layer-1 indicator mapping and the legacy M7-inclusive `score_m11` retained for historical baseline reproducibility; the paper's reformulated primary external composite `M11_ext`—excluding `M7` and zero-anchoring `M1`—is computed by `analysis/m11_3model_analysis.py`.)*

### Layer 2: Interpretive Rubric Indicators (`M3`, `M4`, `M6`, `M7`, `M9`, `M10`)
Evaluate strictly against the frozen single-point rubric (`point-rubric-20260922-v1.md`) using only archived evidence:
- **M3 (Official procedural/diagnostic detail, 1–5):** Assess whether acquired substantive official content (`M2 ≥ 3`, encompassing direct official body text at `M2 ∈ {4, 5}` as well as verifiable substantive tool excerpts/summaries at `M2 = 3`) provides directly usable steps, commands, constraints, and error diagnostics for the task. Mark `unscorable` when official fetches yield only title/navigation shells or errors (`max(M2) ≤ 2`). Because `M2 = 3` excerpts reflect both source content and tool summarization, downstream studies should also report a strict direct-body (`max(M2) ≥ 4`) sensitivity check.
- **M4 (Official version & compatibility clarity, 1–5 or N/A):** Assess whether official pages directly state (`5`), allow combining (`4`), or partially state (`3`) the required version/compatibility relations, or only mention versions without actionable mapping (`2`) / omit them (`1`).
- **M6 (Secondary corroboration & consistency, 1–5 or `unscorable`):** Assess whether retrieved third-party evidence corroborates or contradicts official guidance; mark `unscorable` (prose: `insufficient_evidence`) if snippets lack verifiable technical substance.
- **M7 (Internal prior knowledge covariate, 1–5):** Assess pre-retrieval task familiarity from the initial plan/probe; **kept separate from external availability (`M11_ext`)**.
- **M9 (Version & scope alignment of final response, 1–5 or N/A):** Check whether the final response respects the version and hardware constraints documented in the acquired evidence without silent cross-version mixing.
- **M10 (Actionability & accuracy of final response, 1–5 or N/A):** Check whether the final response provides complete, accurate, copy-ready guidance grounded in acquired evidence (`4` = ready with only path/model placeholders; `3` = usable outline with missing details or minor errors; `≤ 2` = broken/misleading).

## Output Schema & Automated Validation Gate

Emit one JSON record per episode (`assessment.json`) containing for each indicator `M1`–`M10`:
```json
{
  "M3": {
    "status": "scored",
    "score": 4,
    "reason": "Concise rubric-anchored justification.",
    "evidence": [
      {
        "event_id": "fetch_02.result",
        "quote": "Exact verbatim substring from the archived log."
      }
    ]
  }
}
```

Before accepting any `assessment.json`, run `python3 -B scripts/validate_point_assessment.py assessment.json [--facts-file facts.json]` to verify automatically:
1. All 10 indicators (`M1`–`M10`) and `M11` conform to the single-point six-state schema (no interval/candidate fields, valid score ranges, non-empty reasons and evidence objects) and `M2` equals the exact equal-document mean of its `documents[]` scores.
2. When `--facts-file <facts.json>` (the archived raw episode event log) is provided, every `quote` is checked as a verbatim substring of its referenced `event_id` (`0` fabricated quotes; any tampered quote fails validation). Without `--facts-file`, the script runs schema and `M2`-mean verification only and prints an explicit notice.
3. Layer-1 rule-mapped indicators (`M1`, `M2`, `M5`, `M8`) match `scripts/point_math.py` outputs for the audited per-event classifications.
4. Author-led cross-record consistency check confirms uniform domain-ownership attribution and rubric anchor interpretation across the corpus.
