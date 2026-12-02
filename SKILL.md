---
name: knowledge-availability-audit
description: Reusable rubric-guided audit skill for scoring archived AI developer-task episodes (M1-M10) with mandatory verbatim quote citations and strict non-imputation.
---

# Knowledge Availability for AI — Reusable Audit Skill

This skill packages the single-point rubric audit workflow used to score archived retrieval-and-response episodes for **Knowledge Availability for AI** (M1–M10). It is designed for an external LLM assistant (distinct from the evaluated retrieval-capable models) operating strictly on frozen, archived episode logs.

## Hard Constraints

1. **Evidence-only scoring (blind to external prior guesses):** Score strictly against the archived episode log (`facts.json` / frozen retrieval & response packet). Never fill in missing official documentation or untested commands from parametric memory.
2. **Mandatory verbatim quote citations:** Every numeric score or non-numeric status for M1–M10 must include at least one exact, verbatim substring (`quote`) anchored to a recorded event ID (`event_id`) in the archived log.
3. **Strict non-imputation:** Never impute missing or unverified evidence to `0` or a default score. Use the explicit six-state schema:
   - `scored` (integer 1–5, or equal-weight mean for M2)
   - `not_applicable` (e.g., M4/M9/M10 on conceptual control tasks)
   - `insufficient_evidence` (e.g., third-party snippets contain only titles/intros so M6 cannot be verified)
   - `needs_review` / `audited_unresolved` (ambiguous domain ownership or unresolved edge case)
   - `unscorable` (missing prerequisite log fields)
4. **No modification of frozen inputs:** Read archived logs as immutable inputs; write all audit outputs to a separate `assessment.json` file.

## Two-Layer Audit Procedure

### Layer 1: Deterministic Log-Derived Indicators (`M1`, `M2`, `M5`, `M8`)
Compute deterministically using `scripts/point_math.py` from the recorded search/fetch ledger and the frozen official-domain ownership table (`cann-official-ownership-ledger.md` and official CUDA/PyTorch domains):
- **M1 (Official discoverability, 1–5):** First top-5 hit of an official domain across search rounds (`5` = round 1 rank 1; `4` = round 1 ranks 2–5; `3` = round 2 top 5; `2` = round ≥ 3 top 5; `1` = no relevant official hit within budget).
- **M2 (Official fetchability, 1–5):** Equal-weight mean across URL-deduplicated fetched official pages (`5` = direct body with no observed defect; `4` = direct body with observed truncation/defect; `3` = excerpt/summary; `2` = title/navigation/metadata shell; `1` = error, empty, or wrong target).
- **M5 (Secondary coverage, 1–5):** Count of distinct, deduplicated task-relevant third-party content groups within budget (`5` = ≥ 6 groups; `4` = 4–5; `3` = 2–3; `2` = 1; `1` = 0).
- **M8 (Retrieval efficiency, 1–5):** Computed deterministically from `C = S + F` (total actual search + fetch dispatches; failed dispatches counted once): `5` = `C ≤ 2`; `4` = `3–4`; `3` = `5–6`; `2` = `7–8`; `1` = `C ≥ 9` or budget exhausted.

### Layer 2: Interpretive Rubric Indicators (`M3`, `M4`, `M6`, `M7`, `M9`, `M10`)
Evaluate strictly against the frozen single-point rubric (`point-rubric-20260922-v1.md`) using only archived evidence:
- **M3 (Official procedural/diagnostic detail, 1–5):** Assess whether fetched official pages provide directly usable steps, commands, constraints, and error diagnostics for the task.
- **M4 (Official version & compatibility clarity, 1–5 or N/A):** Anchor to the task's **core required version/compatibility relations** (excluding peripheral/non-essential environment details); `not_applicable` is applied symmetrically at the task level only when both ecosystems require no version-specific selection (e.g., conceptual Task Z). `5` = all core relations directly given by an official table/rule without conflict; `4` = all core relations determinable by combining official constraints without conflict; `3` = official source states its own version scope and determines at least one (not all) core relation; `2` = version labels/branches appear (e.g., multiple coexisting RC/alpha releases without selection basis, or unresolved official conflict) with zero core relations determinable *(multiple clearly scoped versions are not penalized)*; `1` = no valid core version information.
- **M6 (Secondary corroboration & consistency, 1–5 or `insufficient_evidence`):** Assess whether retrieved third-party evidence corroborates or contradicts official guidance; mark `insufficient_evidence` if snippets lack verifiable technical substance.
- **M7 (Internal prior knowledge covariate, 1–5):** Assess pre-retrieval task familiarity from the initial plan/probe; **kept separate from external availability (`M11_ext`)**.
- **M9 (Version & scope alignment of final response, 1–5 or N/A):** Check whether the final response respects the version and hardware constraints documented in the acquired evidence without silent cross-version mixing.
- **M10 (Actionability & accuracy of final response, 1–5 or N/A):** Check whether the final response provides complete, accurate, copy-ready guidance grounded in acquired evidence (`4` = ready with only path/model placeholders; `3` = usable outline with missing details or minor errors; `≤ 2` = broken/misleading).

### Calibration Guardrails (Preventing Systematic Over-Strictness)
1. **Semantic equivalence over verbatim string matching (`M3`, `M7`, `M9`):** Treat `requirement_items`, `command_lines`, and `version_relations` as covered whenever the archived official body, pre-retrieval prior, or final response provides **technically equivalent** commands, flags, Chinese/English terminology, or standard environment placeholders—do not penalize harmless wording or formatting differences.
2. **Core vs. peripheral relations (`M4`):** Judge `M4` directly against the core version/compatibility relations required for safe task execution rather than peripheral optional details, and do not blindly map pre-extracted `facts.m4.mode` when re-auditing from raw packets.
3. **Conservative `blocked` boundary (`M3`):** Mark `M3` as `blocked` only when *all* official fetches in the episode return errors, empty bodies, or title/navigation shells with zero usable body or excerpt text; if usable excerpts or partial bodies exist, score `1–5` normally.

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

Before accepting any `assessment.json`, run `python3 -B scripts/validate_point_assessment.py` to verify automatically:
1. All 10 indicators (`M1`–`M10`) conform to the six-state schema and task applicability constraints.
2. Every `quote` matches a verbatim substring of the referenced `event_id` in the archived log (`0` fabricated quotes).
3. Deterministic indicators (`M1`, `M2`, `M5`, `M8`) match script-computed values exactly.
4. Author-led cross-record consistency check confirms uniform domain-ownership attribution and rubric anchor interpretation across the corpus.
