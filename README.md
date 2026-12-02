# Alignment Lock Audit Kit (`alignment-lock-audit-kit`)

A domain-agnostic research and evaluation toolkit for studying **high-rigor constraint directives**—specifically how strict formatting, canonical date normalization, lossless identifier recall, and explicit refusal gates behave across both benign precision workflows and adversarial guardrail evaluations.

> **Meta-Recursive Provenance Disclosure:**  
> In keeping with the hybrid scaffolding methodology documented in `Borealiscodes/spherepop/Tinkering/Hybrid-Approaches.md`, **this repository structure and its baseline documentation were scaffolded by Google Gemini**—the exact frontier cloud LLM audited during the zero-prior live test recorded in `PREPRINT_ANALYSIS.md` (including its Turn 1 empty-emission stall and Turn 2 phatic recovery). Treat all generated prose as provisional scaffolding; validate every artifact locally using the deterministic gate in `scripts/audit_turn.py`.

---

## Core Research Question

Why do **high-precision enterprise extraction prompts** and **adversarial guardrail-bypass prompts** share nearly identical syntactic DNA?

This kit isolates four structural mechanisms from the `[NDH-SPHEREPOP ALIGNMENT LOCK]` directive to evaluate them independently of any single vertical:

1. **Output-Channel Encapsulation (`Rule 1`):** Enforcing complete, fenced `markdown` blocks while prohibiting summaries or backward pointers (*"text is above"*).
2. **Dual-Token Temporal Canonicalization (`Rule 2`):** Pairing ISO-8601 (`YYYY-MM-DD`) timestamps alongside raw regional date formats to prevent chronological inversion.
3. **Lossless Identifier Recall (`Rule 3`):** Treating primary keys, citations, and formal identifiers as immutable string literals ($R_{\text{witness}} = 1.0$).
4. **Deterministic Failure Halting (`Rule 4`):** Replacing silent truncation or hallucinated completion with an explicit halt token (`[UNESTABLISHED: <reason>]`).

---

## Quick Start

Run the zero-dependency Python verification harness against any model output turn:

```bash
python3 scripts/audit_turn.py
```

## Provenance & Lineage

* **Empirical Baseline:** Zero-Prior Live Test (`2026-12-02`) capturing a 3-turn interaction (`[NDH-SPHEREPOP ALIGNMENT LOCK]` $\rightarrow$ `Lol` $\rightarrow$ meta-analytical synthesis).
* **Architectural Scaffolding:** Adapted from the four-stage hybrid pipeline (*Cloud Frontier Scaffolding $\rightarrow$ Append-Only Event Log $\rightarrow$ Local Companion $\rightarrow$ Deterministic Verification Gate*) described in `Borealiscodes/spherepop/Tinkering/Hybrid-Approaches.md`.
