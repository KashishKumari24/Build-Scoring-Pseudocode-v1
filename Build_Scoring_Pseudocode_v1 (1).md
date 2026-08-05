# Build Scoring Pseudocode v1

**Reference:** Project Charter §8.2 (Scoring Workflow), §12.2 (Validation/Governance)
**Status:** Draft — for joint review with QR1, QR2 and Raif

---

## A Note Before We Start

QR2's finalized rules (tie-break method, missing-data handling, minimum sample size, etc.)
have not been shared with me yet. Since I was asked to draft this myself before the joint
meeting, I've filled in each of these using **standard, commonly-used defaults**, and marked
every one of them clearly as an **assumption**.

Nothing below should be treated as final — anything marked `ASSUMPTION` needs to be confirmed
or corrected by QR2 during the joint meeting.

---

## 1. Objective

Write complete pseudocode for the IndiQuant Scoring Engine that covers everything needed to
go from a participant's submission to a final score — including validation, missing-data
handling, ranking, Spearman correlation, tie-breaks, error handling, logging, and a result
that's always reproducible (same input → same output, every time).

---

## 2. Acceptance Criteria

- Every scoring rule is represented explicitly (real logic, not blank placeholders).
- Both the normal case and every known edge case are handled predictably.
- The pseudocode covers the full flow: validation → preprocessing → scoring → tie-breaks →
  error handling → logging → output.
- Each rule in the pseudocode is commented with where it came from — either QR2's spec, or
  clearly marked as an assumption if QR2's answer isn't known yet.
- To be reviewed by QR1 (checks the math/logic) and QR2 (checks every rule is captured
  correctly) in the joint meeting.

---

## 3. Full Processing Flow (Step-by-Step)

**Step 1 — Receive submission**
Get the participant's predictions and the actual (realized) results.

**Step 2 — Validate input**
Check the submission is well-formed: correct format, expected fields present, IDs match the
official universe of items for this round. If validation fails, reject the submission and log
the reason (see Step 8).

**Step 3 — Match IDs**
Line up each prediction with its corresponding actual result using a shared identifier.

**Step 4 — Handle missing/invalid values**
`ASSUMPTION:` Any prediction or actual value that's missing, null, or malformed is **excluded**
from the ranking (pairwise removal) rather than guessed or defaulted to zero. This keeps the
correlation calculation honest — it only compares pairs that actually have data on both sides.

**Step 5 — Check minimum sample size**
`ASSUMPTION:` After removing missing/invalid values, at least **5 valid paired observations**
must remain. If fewer remain, the submission is marked invalid and given no score (rather than
a partial or misleading score).

**Step 6 — Check for constant values (zero variance)**
`ASSUMPTION:` If every remaining prediction (or every remaining actual value) is identical, the
correlation is mathematically undefined. In this case, the submission is flagged as **invalid**
and excluded from scoring, rather than assigned an artificial value like 0.

**Step 7 — Convert values into ranks**
Convert both the prediction list and the actual list into ranks (1st, 2nd, 3rd, etc.).

**Step 8 — Apply tie-break rule**
`ASSUMPTION:` When two or more values are equal, they're given the **average of the ranks
they would have occupied** (the standard method for Spearman correlation). Example: if two
values tie for 2nd and 3rd place, both get rank 2.5.

**Step 9 — Calculate Spearman correlation**
Compute the rank differences between the two rank lists, and use them to calculate the final
Spearman correlation score (a number between -1 and +1).

**Step 10 — Round the result**
`ASSUMPTION:` Round the final score to **4 decimal places** for consistency across all
submissions.

**Step 11 — Log the result (audit trail)**
`ASSUMPTION:` Record the following for every submission, valid or invalid:
- Submission ID and timestamp
- Number of valid paired observations used
- Whether missing-data handling, tie-break, or invalid-submission rules were triggered
- Final score (or reason for no score, if invalid)

**Step 12 — Return the result**
Return the score along with the logged metadata, so results can be audited later.

---

## 4. Pseudocode

```
function score_submission(submission, targets, config):
    validation_result = validate_inputs(submission, targets)
    if not validation_result.valid:
        log_invalid_submission(submission.id, validation_result.reason)
        return build_result(score=None, status="INVALID", reason=validation_result.reason)

    aligned = align_entities(submission, targets)                      # Step 3

    aligned = remove_missing_or_invalid_pairs(aligned)                 # Step 4 [ASSUMPTION]

    if count_valid_pairs(aligned) < config.min_sample_size:            # Step 5 [ASSUMPTION: min = 5]
        log_invalid_submission(submission.id, "insufficient_valid_observations")
        return build_result(score=None, status="INVALID", reason="insufficient_valid_observations")

    if is_constant(aligned.predictions) or is_constant(aligned.targets):  # Step 6 [ASSUMPTION]
        log_invalid_submission(submission.id, "zero_variance")
        return build_result(score=None, status="INVALID", reason="zero_variance")

    ranks_pred = rank_values(aligned.predictions, tie_method="average_rank")  # Step 7-8 [ASSUMPTION]
    ranks_true = rank_values(aligned.targets, tie_method="average_rank")

    rho = compute_spearman(ranks_pred, ranks_true)                     # Step 9
    rho = round_to_precision(rho, decimals=4)                          # Step 10 [ASSUMPTION]

    log_audit_trail(submission.id, valid_pairs=count_valid_pairs(aligned),
                     tie_break_used=True, score=rho)                    # Step 11 [ASSUMPTION]

    return build_result(score=rho, status="VALID", diagnostics=aligned) # Step 12


function compute_spearman(ranks_a, ranks_b):
    assert_equal_length(ranks_a, ranks_b)
    d = rank_difference_vector(ranks_a, ranks_b)
    n = length(ranks_a)
    return 1 - (6 * sum(d^2)) / (n * (n^2 - 1))
```

---

## 5. Edge Cases and How They're Handled

| Edge Case | Handling |
|---|---|
| Missing securities in submission | Excluded from ranking (Step 4) — `ASSUMPTION` |
| Duplicate identifiers/ranks | Caught during validation (Step 2); submission rejected |
| Null/NaN/malformed values | Treated as missing, excluded (Step 4) — `ASSUMPTION` |
| Universe mismatch | Caught during validation (Step 2); submission rejected |
| Constant predictions (zero variance) | Submission marked invalid, no score given (Step 6) — `ASSUMPTION` |
| Insufficient valid observations | Submission marked invalid if below minimum (Step 5) — `ASSUMPTION` |
| Equal scores (ties) | Resolved using average-rank method (Step 8) — `ASSUMPTION` |
| Late/incomplete submissions | Caught during validation (Step 2); submission rejected |
| Version mismatch (spec vs. implementation) | Out of scope for pseudocode — needs a process check, to raise with Raif/QR2 |
| Reproducibility | Guaranteed as long as tie-break and missing-data rules stay fixed — same input always gives same output |

---

## 6. Assumptions Summary (For Joint Meeting Discussion)

These are the points that need QR2's confirmation before this can be frozen as final:

1. Missing/invalid values → excluded (pairwise), not defaulted.
2. Minimum valid sample size → currently set at 5.
3. Constant predictions/actuals → treated as invalid, not scored.
4. Tie-break method → average rank.
5. Score rounding → 4 decimal places.
6. Audit log fields → submission ID, timestamp, valid pair count, flags triggered, final score.
7. Invalid submissions → rejected outright (no partial scoring).

---

## 7. Definition of Done

- [ ] Draft pseudocode completed (this document).
- [ ] All undecided rules clearly marked as assumptions.
- [ ] Reviewed in joint meeting with QR1, QR2, and Raif.
- [ ] Assumptions replaced with QR2's actual confirmed rules.
- [ ] QR1 confirms mathematical fidelity.
- [ ] QR2 confirms frozen specification is implemented without ambiguity.
- [ ] Document frozen as **Build Scoring Pseudocode v1**, ready for engineering implementation.
