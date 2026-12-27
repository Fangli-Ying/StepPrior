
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

**StepPrior** is a dataset for evidence-based novelty assessment. Two papers can jointly cover every step of a proposed method without showing how those steps fit together. StepPrior makes this distinction measurable by examining individual claims, their constituent elements, and the passages that support or fail to support them.

It has two parts:

- **Disputes**: Claims from manuscripts linked to prior work identified in public peer reviews, together with the relevant reviewer objection, cited work, evidence passages, and support labels.
- **Probes**: Claims constructed from known papers through controlled transformations (paraphrase, trim, and composition) to evaluate how changes in claim scope affect evidence attribution.

Jump to: [Quick facts](#quick-facts) | [Download](#download) | [Composition](#dataset-composition) | [Schema](#annotation-schema) | [Protocol](#evaluation-protocol) | [Results](#reported-results) | [License](#license-and-ethics) | [Citation](#citation)

## Quick facts

| Item | Value |
| --- | --- |
| Disputes | 423 manuscripts, 611 claim–paper pairs, 1,247 excerpts |
| Strict dispute subset | 365 pairs: 336 partial, 21 not covering, 8 full |
| Probes | 3,418 claims from 2,671 papers in 9 domains |
| Probe split | 563 development probes, 2,855 test probes, no shared sources |
| Composition overlap | 1,179 of 1,180 composition sources also appear in single-paper probes |
| Release manifest | 1,002,933 document versions |

## Download

| Package | Contents | Link |
| --- | --- | --- |
| StepPrior dataset | Disputes and Probes, splits, annotations, and schema | [Hugging Face dataset](https://huggingface.co/datasets/junhongch/StepPrior) |
| Scoring code | Passage selector, verifier, and evaluation metrics | [GitHub repository](https://github.com/junhongch/StepPrior) |
| Version manifest | 1,002,933 document versions used for cutoff checks | Included in the dataset package |

Inputs and scoring keys are separated. Development and test probes share no source IDs, reducing the possibility of source-level leakage between the two splits.

## Dataset composition

| Part | Subset | Count |
| --- | --- | --- |
| Disputes | Manuscripts | 423 |
| Disputes | Claim–paper pairs | 611 |
| Disputes | Excerpts | 1,247 |
| Disputes | Retained source passages | 435 |
| Disputes | Distinct claims / prior works | 475 / 593 |
| Probes | Paraphrases | 900 |
| Probes | Trims | 1,770 |
| Probes | Compositions | 748 |
| Probes | Total claims | 3,418 |
| Probes | Source papers | 2,671 |

**Disputes** were collected from 14,267 candidate passages across OpenReview, eLife, EMBO Press, PLOS, Atmospheric Chemistry and Physics, Nature, Nature Communications, and public comments. Requests that only ask for a baseline are excluded. Each retained pair contains the disputed claim in context, the reviewer objection, and the cited work.

**Probes** are constructed from abstracts in nine research domains. A paraphrase preserves the original problem and core method. A trim retains a core component while recording what was omitted. A composition combines a problem from one paper with a method from another paper in the same domain, so neither source alone fully supports the combined claim.

## Annotation schema

| Part | Field | Meaning |
| --- | --- | --- |
| Disputes | `claim`, `claim_context` | The disputed claim and surrounding manuscript text |
| Disputes | `objection` | The reviewer objection identifying the prior work |
| Disputes | `cited_work`, `version` | The cited paper and its relevant version |
| Disputes | `excerpt` | Source passage retained as evidence |
| Disputes | `label` | `full_disclosure`, `partial_overlap`, or `not_covering` |
| Disputes | `citation_status` | Whether the manuscript already cites the paper |
| Probes | `probe_type` | `paraphrase`, `trim`, or `composition` |
| Probes | `problem`, `method` | The two core elements of the claim |
| Probes | `source_a`, `source_b` | Assigned sources for the claim, including composition roles |
| Probes | `omitted_components` | Components removed in trims, used to evaluate restoration |
| Probes | `label` | Support annotation for the assigned source and role |

Labels were produced by two language models from different families, with a separate arbitration call when their judgements disagreed. Across 560 pairs with two valid judgements, agreement was 86.3%, with Cohen's kappa = 0.59.

Of the 1,247 excerpts, 1,240 match contiguous source spans after normalization, six require alphanumeric matching, and one contains an ellipsis.

The strict subset requires full text, matching version identifiers, and no unresolved identity flag. Full-text availability covers 298 of 312 computer science pairs and 145 of 299 pairs in other fields.

## Evaluation protocol

| Task | Given to the checker | Metric | Scale |
| --- | --- | --- | --- |
| Dispute labeling | Claim, context, prior text (review and labels hidden) | Macro-F1 over three classes; joint label and supported explanation | 365 strict pairs |
| Multi-prior overclaim | Claims with several strict priors, all labelled partial | Frequency of incorrectly crediting one paper with the whole claim | 40 claims |
| Composition attribution | Two sources among four same-domain distractors | Recovery of both papers and assignment of both roles | 634 test compositions |
| Trim restoration | Trimmed claim and shuffled components | Recall of retained parts and fraction of omitted parts wrongly restored | 1,473 scored trims |
| Matched claims | One source, probe type hidden | Correct full-claim and composition judgements | 747 paraphrases, 333 matched sources |
| Downstream novelty | Proposal, candidates, fixed decision model and budget | Balanced accuracy and supported explanation rate | 32 INC ideas |

The test split contains 1,474 trims. One item has no omission annotation and is therefore excluded from trim-restoration scoring, leaving 1,473 evaluated examples.

For downstream comparisons, the proposal, candidate papers, ordering, decision model, rubric, and answer budget are held fixed.

| Condition | Demonstrations | Evidence selector |
| --- | --- | --- |
| A | None | None, direct prompting |
| B | Four RINoBench training cases | None |
| C | One dispute, one paraphrase, one trim, and one composition from StepPrior | None |
| D | None | Generic selector plus shared verifier |
| E | None | Selector trained on checked step-to-passage links from development probes and eligible disputes |

A supported explanation passes four checks: the quotation must be located in the named paper, and a verifier blind to the model, condition, and reference label evaluates source attribution, comparison specificity, and whether the passages justify each inference. Invalid outputs count as failures.

## Reported results

The following results are reported in the accompanying paper. Three model families are averaged where the paper reports aggregate results.

| Observation | Result |
| --- | --- |
| Retrieval after training (D to E, 1,268 queries) | Top-1 hit rate increases from 69.6% to 72.9%, with most of the gain at rank one |
| INC supported explanations (E vs D) | 71 to 75 of 96, +4.2 points, interval [-2.1, 11.5] |
| INC balanced accuracy (E vs D) | +2.2 points, interval [-2.6, 8.6], 19 novel and 13 non-novel ideas |
| INC decision changes | E corrects 3 of 96 decisions and breaks 1 correct decision |
| Direct prompting comparison | E gains 1.8 points over A; StepPrior examples gain 0.5 over A and 1.3 over other examples |
| NovGauge | Mean F1 71.6 to 72.2; Verified F1 34.9 to 37.9 over 875 labelled comparisons |
| RINoBench | MAE on the five-point scale decreases from 0.93 to 0.91 |
| Quotation quality on INC | 99.0% of answers pass the quotation check; 78.1% pass all four evidence checks |
| Composition attribution | Direct models recover both papers in 93.4% to 97.2% of test compositions; requiring correct roles costs about one point |
| Paraphrase recognition | Full support recognized in 92.9% to 94.0% of cases |
| Matched subset | Both uses of a source judged correctly in 89.8% to 90.2% of cases |
| Dispute labeling | Best macro-F1 71.8; the facet procedure reaches 65.1 but a higher joint rate, 47.4% versus 43.8% |
| Human reader check | Balanced accuracy 73.8% (A), 73.3% (D), 75.1% (E) |

Two findings are relevant to evidence-based novelty assessment. First, an existing citation does not necessarily establish full coverage: among 204 pairs with known citation status, 170 are partial, 5 are full, and 29 are not covering. Second, multiple prior papers do not necessarily establish all the steps of a proposed method: 48 groups of full-text prior works carry only partial labels.

## License and ethics

- **Original annotations and documentation:** Creative Commons Attribution 4.0 International (CC BY 4.0), to the extent that contributors hold the relevant rights. See [LICENSE.md](../LICENSE.md).
- **Third-party material:** Article text, abstracts, reviewer comments, excerpts, and other independently owned content retain their respective source terms. They are not automatically covered by the project licence.
- **Scoring code:** MIT License. See the [scoring-code repository](https://github.com/junhongch/StepPrior) for its licence.

Release practices:

- Reviewer names and platform handles are not used as input features.
- Source attribution and locators are retained for excerpts.
- Synthetic claims and machine-generated labels are identified so that they are not mistaken for independently validated human ground truth.
- Inputs and scoring keys are distributed separately.

The dataset is intended for research on evidence attribution and novelty assessment. Its labels should not be treated as proof of plagiarism, research misconduct, or grounds for automatic rejection.

## Citation

For the dataset, cite the specific version used according to the repository's `CITATION.cff`.

The following BibTeX entry describes the accompanying paper:

```bibtex
@inproceedings{stepprior2027,
  title     = {Which Part Was Done Before? StepPrior, a Dataset for Evidence-Based Novelty Assessment},
  author    = {Junhong Chen and Yiming Lu and Zhiyong Chen and Fangli Ying},
  booktitle = {Companion Proceedings of the ACM Web Conference 2027 (WWW '27 Companion)},
  year      = {2027},
  address   = {Dublin, Ireland},
  publisher = {ACM}
}
```

Plain text form:

> Junhong Chen, Yiming Lu, Zhiyong Chen, and Fangli Ying (2027). Which Part Was Done Before? StepPrior, a Dataset for Evidence-Based Novelty Assessment. In Companion Proceedings of the ACM Web Conference 2027 (WWW '27 Companion), Dublin, Ireland.

The final proceedings DOI should be added when officially assigned.

## Contact

For questions, corrections, or removal requests, open an issue in the [StepPrior GitHub repository](https://github.com/Fangli-Ying/StepPrior/issues).

Last updated: 2026-12-28.
