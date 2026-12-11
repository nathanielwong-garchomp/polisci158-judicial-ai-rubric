# Supplementary files: a rubric for policies on judges' use of AI

These are the supplementary data files for a POLISCI 158 paper. The paper scores U.S. state policies on judges' use of AI against a 12-indicator rubric.

- **Coding date:** policies in effect on **December 7, 2026**.
- **Retrieval:** documents were retrieved on December 10, 2026.
- **Not included:** policy texts. Each document is identified by its source URL in `documents.csv`.

## Files

| File | Rows | What it holds |
|---|---|---|
| `coding_summary.csv` | 50 (one per state) | Status, tier, total and six dimension scores. Source for Appendix B and Figures 1–4. |
| `coding_long.csv` | 264 (22 scored states × 12 indicators) | Each indicator score with its document, provision pinpoint, paraphrase and reason. |
| `documents.csv` | 102 | Every statewide document found, whether it is binding or advisory, and whether it counted. |
| `flags.csv` | 172 | Every judgment call flagged during coding. |
| `review_disagreements.csv` | 60 | Every indicator the reviewer questioned. 27 rows have `type` = `score` (the scores differed) and 33 have `type` = `doc_concern_only` (same score, but a concern about the document). Each row records the author's decision. |
| `agreement_by_indicator.csv` | 264 (22 scored states × 12 indicators) | Coder's original score, reviewer's score and final score for every indicator, with agreement flags. |

## The rubric in brief

Six dimensions, two indicators each, each indicator scored 0 to 3. The full level definitions are in Section 2 of the paper.

| Dimension | Indicators |
|---|---|
| Accuracy and verification | AV1 Verification duty · AV2 Hallucination safeguards |
| Accountability | AC1 Assignment of responsibility · AC2 Enforcement |
| Transparency | TR1 Disclosure duty · TR2 Form and record |
| Confidentiality | CF1 Restrictions on data input · CF2 Tool and vendor controls |
| Fairness and nondiscrimination | FN1 Bias duty · FN2 Testing and oversight |
| Scope of use | SC1 Limits on core adjudication · SC2 Risk tiering and approval |

General scoring rules:
- **0:** the policy is silent.
- **1:** a hortatory or general mention.
- **2:** a binding rule.
- **3:** a binding rule with a mechanism.
- **Advisory documents:** guidelines, standards, statements of principles and judicial ethics opinions score at most 1 on every indicator.
- **Close calls:** ambiguity is resolved to the lower score and flagged.

Totals run from 0 to 36, and each total falls into one of these tiers:

| Tier | Total |
|---|---|
| None | No qualifying document |
| Minimal | 1–12 |
| Partial | 13–24 |
| Comprehensive | 25–36 |

## Columns

### `coding_summary.csv`
| Column | Meaning |
|---|---|
| `state` | U.S. state |
| `status` | `coded` (scored, 22 states), `None` (no qualifying document found, 23), or `text_not_retrieved` (a policy exists but its full primary text could not be retrieved; not scored, 5) |
| `tier` | None, Minimal, Partial or Comprehensive. Blank for `text_not_retrieved` states. |
| `total` | Sum of the 12 indicator scores (0–36). Blank if not scored. |
| `scope` | SC1 + SC2 (0–6) |
| `accuracy` | AV1 + AV2 (0–6) |
| `accountability` | AC1 + AC2 (0–6) |
| `transparency` | TR1 + TR2 (0–6) |
| `confidentiality` | CF1 + CF2 (0–6) |
| `fairness` | FN1 + FN2 (0–6) |
| `documents_counted` | Documents that supplied scores |
| `documents_not_counted_and_why` | Documents found but excluded, with the reason |
| `local_variation` | Local (non-statewide) policies, noted but not scored |
| `notes` | What was searched or checked, and other context |

### `coding_long.csv`
| Column | Meaning |
|---|---|
| `state` | U.S. state (only the 22 scored states) |
| `indicator` | Indicator code (AV1 … SC2, see the rubric table above) |
| `score` | 0–3, final, after the author's rulings on flagged calls |
| `document` | Document the score came from |
| `pinpoint` | Section or paragraph of that document |
| `paraphrase` | What the provision says, paraphrased |
| `reason` | Why it earned that score under the coding rules |
| `flag` | The judgment call, if any (for example 0 vs 1, or binding vs advisory) |

### `documents.csv`
| Column | Meaning |
|---|---|
| `state` | U.S. state |
| `title` | Document title |
| `issuer` | Issuing court or body |
| `effective_date` | Effective or adoption date |
| `binding_or_advisory` | Status, with the words that show it |
| `url` | Source URL |
| `retrieved` | Retrieval date. Blank or `No` if not retrieved. |
| `counted` | Whether it supplied scores. Values are free text, for example `Yes`, `No`, `Yes (advisory)`, `No (text_not_retrieved)`; `no` and `No` mean the same. |
| `reason` | Why it was or was not counted |

### `flags.csv`
| Column | Meaning |
|---|---|
| `state` | U.S. state |
| `indicator` | Indicator code, or `document` for a call about whether a document counts or its status |
| `flag` | One-line description of the judgment call |

### `agreement_by_indicator.csv`
| Column | Meaning |
|---|---|
| `state` | U.S. state (only the 22 scored states) |
| `indicator` | Indicator code (AV1 … SC2) |
| `coder_original_score` | The coder agent's score (0–3), before the author's rulings |
| `reviewer_score` | The blind reviewer agent's score (0–3) |
| `final_score` | The final score (0–3), as in `coding_long.csv` |
| `agree_original` | 1 if `coder_original_score` equals `reviewer_score`, else 0 |
| `agree_final` | 1 if `final_score` equals `reviewer_score`, else 0 |

## How the coding was done and how agreement was computed

**Coding:**
- **Coders:** AI coding agents scored each state from the saved primary texts, following fixed written rules.
- **Calibration:** California was hand-coded first as the calibration case.
- **Review:** a separate reviewer agent re-scored every indicator from the same saved texts. It worked blind: it saw the document and pinpoint the coder used, but not the coder's score or reasoning.

**Agreement: 237 of 264 (89.8%).**
- **The 264:** every indicator score for the 22 scored states (22 × 12).
- **The 237:** the indicator scores where the coder's original score and the reviewer's score were the same number.
- **The other 27:** the two scores differed, and the author ruled on each one.
- **Which scores were compared:** the coder's original scores, before those rulings. After the rulings, the final scores in `coding_long.csv` match the reviewer's on 242 of 264.
- **A limit:** coder and reviewer are the same kind of model, so this is a consistency check, not independent human inter-coder reliability.

A "None" status means a search turned up no qualifying document. It does not prove that no policy exists.

## Recomputing the agreement

```python
import pandas as pd
a = pd.read_csv("agreement_by_indicator.csv")
print(a["agree_original"].sum(), "of", len(a))   # 237 of 264
print((a["agree_original"] == 0).sum())          # 27 differ
print(a["agree_final"].sum(), "of", len(a))      # 242 of 264
```

The 27 rows where `agree_original` is 0 are the 27 rows of `review_disagreements.csv` with `type` = `score`.
