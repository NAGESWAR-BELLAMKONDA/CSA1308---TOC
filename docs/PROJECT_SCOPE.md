# Project scope — SocialLens

## Aim
Demonstrate an explainable, grammar-oriented workflow for examining the linguistic structure of social-media claims and connecting it to formal language theory.

## Module 1 — Linguistic Signal Analysis
- Accept user-provided text and TXT imports.
- Extract transparent heuristic language indicators.
- Display matched phrases and explanations.
- Support batch triage, comparison, local history and JSON/CSV export.
- Keep human source verification as a separate required activity.

## Module 2 — CFG Grammar Validation
- Represent a CFG using V, Σ, P and S.
- Allow production-rule editing.
- Tokenize sample input and run a simplified CYK membership algorithm.
- Display the triangular dynamic-programming chart and acceptance result.

## Non-goals of this academic prototype
No claim of automated truth determination, real-time social-platform access, live news ingestion, source credibility scoring, trained AI inference, or production backend.

## Expected demonstration
1. Load a synthetic sample claim in Module 1 and inspect the matched linguistic cues.
2. Explain why the displayed score is only a review indicator.
3. Open Module 2, show the grammar tuple and production rules.
4. Test a sentence accepted by the grammar and another rejected by it.
5. Explain that formal grammar membership describes structure, not factual truth.
