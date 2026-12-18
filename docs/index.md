---
layout: default
title: StepPrior
description: Which Part Was Done Before? A dataset for evidence-based novelty assessment
---

![License: CC BY 4.0](https://img.shields.io/badge/Annotations-CC%20BY%204.0-lightgrey.svg)
![Code: MIT](https://img.shields.io/badge/Code-MIT-blue.svg)
![Disputes: 611 pairs](https://img.shields.io/badge/Disputes-611%20pairs-informational)
![Probes: 3,418 claims](https://img.shields.io/badge/Probes-3%2C418%20claims-informational)
![Domains: 9](https://img.shields.io/badge/Domains-9-informational)

**StepPrior** is a dataset for evidence-based novelty assessment. Two papers can jointly cover every step of a proposed method without showing how the steps fit together. StepPrior makes that distinction measurable, at the level of one source paper and one step, by pairing claims with the passages that support or fail to support them.

It has two parts:

- **Disputes**: claims from manuscripts, linked to prior work named in public peer reviews, together with the contested passage and a support label.
- **Probes**: claims built from known papers in controlled variants (paraphrase, trim, composition), so the claim changes while the source stays fixed.

Jump to: [Quick facts](#quick-facts) | [Download](#download) | [Composition](#dataset-composition) | [Schema](#annotation-schema) | [Protocol](#evaluation-protocol) | [Results](#reported-results) | [License](#license-and-ethics) | [Citation](#citation)

## Quick facts

| Item | Value |
| --- | --- |
| Disputes | 423 manuscripts, 611 claim-paper pairs, 1,247 excerpts |
| Disputes strict subset | 365 pairs: 336 partial, 21 none, 8 full |
| Probes | 3,418 claims from 2,671 papers in 9 domains |
| Split | 563 development probes, 2,855 test probes, no shared sources |
| Overlap check | Of 1,180 composition sources, 1,179 also appear in single-paper probes |
| Release manifest | 1,002,933 document versions |

## Download

| Package | Contents | Link |
| --- | --- | --- |
| StepPrior dataset | Disputes and Probes, splits, schema | [huggingface.co/datasets/junhongch/StepPrior](https://huggingface.co/datasets/junhongch/StepPrior) |
| Scoring code | Passage selector, verifier, metrics | [github.com/junhongch/StepPrior](https://github.com/junhongch/StepPrior) |
| Version manifest | 1,002,933 document versions used for cutoff checks | included in the dataset package |
| Annotation dumps | Per-pair JSON with excerpt spans and labels | TODO: add archive link if released separately |

Inputs and scoring keys are separated. Development and test probes share no sources, so a checker cannot memorize a paper from the development split.

## Dataset composition

| Part | Subset | Count |
| --- | --- | --- |
| Disputes | Manuscripts | 423 |
| Disputes | Claim-paper pairs | 611 |
| Disputes | Excerpts | 1,247 |
| Disputes | Source passages | 435 |
| Disputes | Distinct claims / prior works | 475 / 593 |
| Probes | Paraphrases | 900 |
| Probes | Trims | 1,770 |
| Probes | Compositions | 748 |
| Probes | Total claims | 3,418 |
| Probes | Source papers | 2,671 |

**Disputes** comes from 14,267 candidate passages collected across OpenReview, eLife, EMBO Press, PLOS, Atmospheric Chemistry and Physics, Nature, Nature Communications, and public comments. Requests that only ask for a baseline are excluded. For each pair we keep the disputed claim in context, the reviewer objection, and the cited work.

**Probes** are built from abstracts in nine domains. A paraphrase preserves the original problem and every core method component. A trim keeps one core component, so a paper can fully support the narrower claim. A composition pairs a problem from one paper with a method from another paper in the same domain, and neither source may fully support both parts.

## Annotation schema

| Part | Field | Meaning |
| --- | --- | --- |
| Disputes | `claim`, `claim_context` | The disputed claim and the surrounding manuscript text |
| Disputes | `objection` | The reviewer objection that names the prior work |
| Disputes | `cited_work`, `version` | The cited paper and the version that predates the cutoff |
| Disputes | `excerpt` | Contiguous passage used as evidence |
| Disputes | `label` | `full`, `partial`, or `none` |
| Disputes | `citation_status` | Whether the manuscript already cites the paper |
| Probes | `probe_type` | `paraphrase`, `trim`, or `composition` |
| Probes | `problem`, `method` | The two core elements of the claim |
| Probes | `source_a`, `source_b` | Assigned sources, one per role in compositions |
| Probes | `omitted_components` | Components removed in trims, used to score restoration |
| Probes | `label` | Support label for the assigned source and role |

Labels are produced by two language models from different families, with a separate arbitration call on disagreement. Across 560 pairs with two valid judgments, agreement is 86.3% with kappa = 0.59. Of 1,247 excerpts, 1,240 match contiguous spans after normalization, six need alphanumeric matching, and one contains an ellipsis.

The strict subset requires full text, matching version identifiers, and no unresolved identity flag. Full text covers 298 of 312 computer science pairs and 145 of 299 pairs elsewhere.

## Evaluation protocol

| Task | Given to the checker | Metric | Scale |
| --- | --- | --- | --- |
| Dispute labeling | Claim, context, prior text (review and labels hidden) | Macro-F1 over three classes, joint label plus supported explanation | 365 strict pairs |
| Multi-prior overclaim | Claims with several strict priors, all labeled partial | How often a checker credits one paper with the whole claim | 40 claims |
| Composition attribution | Two sources among four same-domain distractors | Recovery of both papers, then assignment of both roles | 634 test compositions |
| Trim restoration | Trimmed claim, components shuffled | Recall of retained parts, fraction of omitted parts wrongly restored | 1,473 trims |
| Matched claims | One source, probe type hidden | Correct full claim judgment and correct composition judgment | 747 paraphrases, 333 matched sources |
| Downstream novelty | Proposal, candidates, fixed decision model and budget | Balanced accuracy, supported explanation rate | 32 INC ideas |

For downstream comparisons the proposal, candidate papers, order, decision model, rubric, and answer budget are held fixed. Conditions:

| Condition | Demonstrations | Evidence selector |
| --- | --- | --- |
| A | None | None, direct prompting |
| B | Four RINoBench training cases | None |
| C | One dispute, one paraphrase, one trim, one composition from StepPrior | None |
| D | None | Generic selector plus shared verifier |
| E | None | Selector trained on checked step to passage links from development probes and eligible disputes |

A supported explanation passes four checks: the quote must be located in the named paper, and a verifier blind to model, condition and reference label judges source attribution, specificity of the comparison, and whether the passages justify each inference. Invalid outputs count as failures.

## Reported results

Numbers as reported in the paper. Three model families are averaged where the paper averages them.

| Observation | Result |
| --- | --- |
| Retrieval after training (D to E, 1,268 queries) | Top-1 hit rate 69.6% to 72.9%, most of the gain at rank one |
| INC supported explanations (E vs D) | 71 to 75 of 96, +4.2 points, interval [-2.1, 11.5] |
| INC balanced accuracy (E vs D) | +2.2 points, interval [-2.6, 8.6], 19 novel and 13 non-novel ideas |
| INC decision changes | E corrects 3 of 96 decisions and breaks 1 correct decision |
| Direct prompting comparison | E gains 1.8 points over A; StepPrior examples gain 0.5 over A and 1.3 over other examples |
| NovGauge | Mean F1 71.6 to 72.2; Verified F1 34.9 to 37.9 over 875 labeled comparisons |
| RINoBench | MAE on the five-point scale 0.93 to 0.91 |
| Quotation quality on INC | 99.0% of answers pass the quotation check, 78.1% pass all four evidence checks |
| Composition attribution | Direct models recover both papers in 93.4% to 97.2% of test compositions; requiring correct roles costs about one point |
| Paraphrase recognition | Full support recognized in 92.9% to 94.0% of cases |
| Matched subset | Both uses of a source judged correctly in 89.8% to 90.2% of cases |
| Dispute labeling | Best macro-F1 71.8; the facet procedure reaches 65.1 but a higher joint rate, 47.4% versus 43.8% |
| Human reader check | Balanced accuracy 73.8% (A), 73.3% (D), 75.1% (E) |

Two findings worth carrying into your own comparison: an existing citation can still be disputed, since among 204 pairs whose citation status is known 170 are partial, 5 full, and 29 uncovered; and several papers do not necessarily establish more steps, since 48 groups of full-text priors all carry partial labels.

## License and ethics

- Original annotations and documentation: **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See `LICENSE`.
- Scoring code: **MIT License**. See `LICENSE-CODE`.

Check these two against the values of `\datalicense` and `\codelicense` in the paper source and change them here if they differ.

Release practices:

- Reviewer names are omitted.
- Source terms are retained for all excerpts, and the release carries the version manifest used for cutoff checks.
- Synthetic claims and machine labels are flagged, so downstream users do not mistake them for human gold labels.
- Inputs and scoring keys are shipped separately.

## Citation

```bibtex
@inproceedings{stepprior2027,
  title     = {Which Part Was Done Before? StepPrior, a Dataset for Evidence-Based Novelty Assessment},
  author    = {TODO: full author list},
  booktitle = {Companion Proceedings of the ACM Web Conference 2027 (WWW '27 Companion)},
  year      = {2027},
  address   = {Dublin, Ireland},
  publisher = {ACM},
  doi       = {TODO}
}
```

Plain text form:

> TODO: author list (2027). Which Part Was Done Before? StepPrior, a Dataset for Evidence-Based Novelty Assessment. In Companion Proceedings of the ACM Web Conference 2027 (WWW '27 Companion), Dublin, Ireland.

## Contact

Open an issue in the repository, or write to TODO: contact email.

Last updated: 2026-12-18.
