---
layout: default
title: StepPrior
description: Which Part Was Done Before? A dataset for evidence-based novelty assessment
---

<div class="project-intro">
  <p class="eyebrow">The Web Conference 2027 · Resource Track · Submitted</p>
  <p class="project-lead">A benchmark for fine-grained evidence attribution in scientific novelty assessment: does one prior work support every element of a claim, or do several papers provide only partial coverage?</p>
  <p><strong>Authors:</strong> Junhong Chen, Yiming Lu, Zhiyong Chen, Fangli Ying</p>
  <p><strong>Affiliation:</strong> East China University of Science and Technology, Shanghai, China</p>
  <p><strong>Dataset version:</strong> 2.0.0-rc.1</p>
  <div class="project-links">
    <a href="https://github.com/Fangli-Ying/StepPrior">Dataset repository</a>
    <a href="https://huggingface.co/datasets/junhongch/StepPrior">Hugging Face dataset</a>
    <a href="https://github.com/junhongch/StepPrior">Scoring code</a>
    <a href="https://doi.org/10.5281/zenodo.25455496">Zenodo archive</a>
    <a href="https://colab.research.google.com/github/junhongch/StepPrior/blob/main/Quickstart.ipynb">Colab quickstart</a>
  </div>
</div>

<div class="note release-note">
  <strong>Release status — 2.0.0-rc.1.</strong> This is a release candidate. Original annotations and the original compilation have a project licence, but third-party articles, abstracts, peer-review text, excerpts, titles and source records retain their own terms. Some text-bearing materials remain subject to permissions review. Check the <a href="https://github.com/Fangli-Ying/StepPrior/blob/main/LICENSE.md">licence</a> and <a href="https://github.com/Fangli-Ying/StepPrior/blob/main/PROVENANCE.md">provenance notes</a> before use or redistribution.
</div>

<div class="page-nav">
  <a href="#overview">Overview</a>
  <a href="#dataset">Dataset</a>
  <a href="#design">Dataset design</a>
  <a href="#annotations">Annotations</a>
  <a href="#evaluation">Evaluation</a>
  <a href="#results">Results</a>
  <a href="#access">Access</a>
  <a href="#license">License</a>
  <a href="#citation">Citation</a>
</div>

## Overview

Scientific novelty assessment is not simply a search for similar papers. A prior work may support one part of a proposed method without supporting the complete combination. Likewise, several papers may cover different components individually without any one paper establishing how those components work together.

**StepPrior** studies this fine-grained evidence problem. It links claims to prior works and asks whether the available passages support the whole claim, only part of it, or do not establish the claimed coverage. The benchmark has two complementary components:

- **Disputes** capture real claim–prior-work pairs raised in public peer review, with the relevant context, objection, source references and evidence excerpts.
- **Probes** provide controlled claims constructed from known papers through paraphrase, trimming and composition, allowing evidence attribution to be tested under known transformations.

The central unit is not just a paper or a claim. It is the relationship between a claim element, a particular source and the passage that provides evidence for that relationship.

### One claim, two papers

A composition probe combines a research problem from one paper with a method from another. Neither paper alone establishes the combined claim. This tests whether a system can identify both sources and assign the correct role to each, rather than crediting one paper with the entire proposal.

![Illustrative StepPrior composition: one paper contributes the problem and another contributes the method.](https://raw.githubusercontent.com/junhongch/StepPrior/main/assets/example-en.png)

*Figure 1. An illustrative composition probe in which the problem and method originate from different papers. The combination is constructed for evaluation; it is not a claim made by either original paper.*

## Dataset at a glance

<div class="stats-grid">
  <div class="stat-card"><span class="stat-value">611</span><span class="stat-label">Dispute claim–prior pairs</span></div>
  <div class="stat-card"><span class="stat-value">1,247</span><span class="stat-label">Evidence excerpts</span></div>
  <div class="stat-card"><span class="stat-value">3,418</span><span class="stat-label">Controlled probes</span></div>
  <div class="stat-card"><span class="stat-value">2,671</span><span class="stat-label">Probe source papers</span></div>
  <div class="stat-card"><span class="stat-value">9</span><span class="stat-label">Research domains</span></div>
  <div class="stat-card"><span class="stat-value">1,002,933</span><span class="stat-label">Document-version records</span></div>
</div>

## Dataset design

<div class="feature-grid">
  <div class="feature-card">
    <p class="feature-kicker">01 · Real-world review cases</p>
    <h3>Disputes</h3>
    <p>Claims from manuscripts are paired with prior works identified in public peer review. Each retained pair is accompanied by claim context, an objection, source information and evidence excerpts.</p>
    <p><strong>611 pairs</strong> · <strong>423 manuscripts</strong> · <strong>593 prior works</strong></p>
  </div>
  <div class="feature-card">
    <p class="feature-kicker">02 · Controlled claim transformations</p>
    <h3>Probes</h3>
    <p>Claims are constructed from known papers and transformed in controlled ways. The source is known, while the wording, scope or combination of claim elements changes.</p>
    <p><strong>3,418 claims</strong> · <strong>2,671 source papers</strong> · <strong>9 domains</strong></p>
  </div>
</div>

### Disputes

The dispute collection contains 611 claim–prior pairs covering 475 claim units, 423 manuscripts and 593 prior works. It preserves 1,247 excerpts across the pairs. The candidate-generation stage screened 14,267 passage pointers; 435 of these yield retained pairs, while the remaining pointers are not additional negative labels.

| Property | Count or description |
|---|---:|
| Manuscripts | 423 |
| Claim units | 475 |
| Claim–prior pairs | 611 |
| Distinct prior works | 593 |
| Evidence excerpts | 1,247 |
| Retained source passages | 435 |
| Full-text pairs | 443 |
| Abstract-only pairs | 168 |
| Strict evaluation subset | 365 |

The strict subset requires both relevant dates to precede the target cutoff, matching prior and evidence version identifiers, full text, and no unresolved identity flag. It contains **336 `partial_overlap`**, **21 `not_covering`**, and **8 `full_disclosure`** labels.

### Probes

The probe collection contains 3,418 constructed claims from 2,671 source papers across biomedicine, communications, computer vision, marketing, materials, language processing, robotics, security and Web research.

| Transformation | Validation | Test | Total |
|---|---:|---:|---:|
| Paraphrase | 153 | 747 | 900 |
| Trim | 296 | 1,474 | 1,770 |
| Composition | 114 | 634 | 748 |
| **Total** | **563** | **2,855** | **3,418** |

- **Paraphrase:** retains the original problem and core method while allowing peripheral observations to be omitted.
- **Trim:** narrows a claim by retaining a core component and records which components were omitted.
- **Composition:** combines the problem from one paper with the method from another paper in the same domain.

The validation and test splits contain 449 and 2,222 source IDs respectively, with no source-ID overlap. One test trim has no omission annotation and is excluded from trim-restoration scoring, leaving 1,473 scored test trims. The composition source audit records 1,180 source assignments; 1,179 also occur in single-paper probes. This within-benchmark relationship should be considered when designing matched evaluations.

### Version inventory

The companion version inventory contains **1,002,933 document-version records**: 882,047 from arXiv and 120,886 from the ACL Anthology. It records version identifiers and available dates for cutoff checks. It is not a complete inventory of all cited works and does not contain PDFs or full-text papers.

## Annotation schema and reliability

The dispute labels describe how much of the claim is established by the supplied prior-work evidence:

| Label | Meaning |
|---|---|
| `full_disclosure` | The supplied evidence establishes the full claim. |
| `partial_overlap` | The evidence supports part of the claim but not the complete claim. |
| `not_covering` | The supplied material does not establish coverage of the claim. |

The annotation views separate model inputs from reference information. For example, the claim and context are stored separately from the dispute keys; reviewer objections and selected excerpts are not intended to be exposed to a model during prediction.

| Component | Information provided |
|---|---|
| Claim and context | The disputed claim and surrounding manuscript text |
| Dispute index | Source identifiers, field, target, prior-work metadata, cutoff, date precision, flags and hashes |
| Objections | Short reviewer passages; withhold during prediction |
| Quotes | Evidence excerpt, source location, matching rule and optional element reference |
| Elements | Core or setting elements associated with a claim |
| Probe keys | Transformation type, domain, source roles, date and scoring metadata |
| Role coverage | Whether each assigned source covers the problem or method in a composition |

Dispute labels were generated by two language models from different families, with a separate arbitration call when their judgements disagreed. Across 560 pairs with two valid judgements, agreement was **86.3%** with **κ = 0.59**. These are machine-generated annotations and should not be treated as independently validated human ground truth.

Of the 1,247 excerpts, 1,240 match contiguous source spans after normalization, six require alphanumeric matching, and one uses ordered fragments. Only 30 pairs contain explicit quote-to-element references. A matching excerpt confirms text occurrence; it does not, by itself, prove that the excerpt supports the claim. Verify the evidence before using it as a positive training label.

<div class="note">
  <strong>Important interpretation.</strong> A missing or unmatched passage does not establish novelty. A negative label means only that the supplied material does not establish coverage under the benchmark's annotation protocol.
</div>

## Evaluation protocol

StepPrior supports several complementary evaluations. The input fields, reference keys and scoring information must remain separated: never concatenate an input record with its scoring key in a model prompt.

| Task | Input to the checker | Evaluation | Scale |
|---|---|---|---:|
| Dispute labelling | Claim, context and version-matched prior text; review and labels hidden | Three-class macro-F1 and jointly supported explanation | 365 strict pairs |
| Multi-prior overclaim | Claims with multiple strict prior works | Whether one paper is incorrectly credited with the whole claim | 40 claim groups |
| Composition attribution | Two source papers among four same-domain distractors | Recovery of both papers and correct assignment of problem/method roles | 634 test compositions |
| Trim restoration | Trimmed claim and shuffled component descriptions | Retained-component recall and false restoration of omitted parts | 1,473 eligible test trims |
| Paraphrase recognition | Claim and one candidate source, with probe type hidden | Correct full-claim support judgement | 747 test paraphrases |
| Matched claims | Paraphrase and composition uses of shared sources | Both source-use judgements correct | 439 links, 333 shared sources |
| Evidence retrieval | Step query and candidate source abstracts | Hit@1 and Hit@3 | 1,268 queries |
| Downstream novelty | Proposal, candidates, fixed decision model and answer budget | Balanced accuracy and supported-explanation rate | 32 ideas |

For downstream comparisons, proposal text, candidate papers, candidate order, decision model, rubric and answer budget are held fixed.

| Condition | Demonstrations | Evidence selector |
|---|---|---|
| A | None | Direct prompting |
| B | Four RINoBench training cases | No selector |
| C | One dispute, one paraphrase, one trim and one composition from StepPrior | No selector |
| D | None | Generic selector plus shared verifier |
| E | None | Selector trained on checked step-to-passage links from development probes and eligible disputes |

A supported explanation must pass four checks: the quotation is located in the named paper; source attribution is correct; the comparison is specific; and the cited passages justify the inference. The verifier is blind to the model, condition and reference label. Invalid outputs count as failures.

The companion code provides data loading, validation and mechanical score calculations. Semantic verification, training, sentence alignment, full-text acquisition and external model runs require separate inputs. The toolkit does not include trained selector weights or a semantic verifier.

## Reported results

The following are selected results reported in the accompanying manuscript. They are research findings, not per-item prediction files distributed with the dataset release.

| Observation | Reported result |
|---|---|
| Evidence retrieval after selector training (D → E, 1,268 queries) | Hit@1 increases from 69.6% to 72.9% |
| NovGauge | Mean F1 increases from 71.6 to 72.2; Verified F1 increases from 34.9 to 37.9 over 875 labelled comparisons |
| Supported explanations on INC (E vs. D) | 71 to 75 of 96; +4.2 points, 95% interval [−2.1, 11.5] |
| INC balanced accuracy (E vs. D) | +2.2 points, 95% interval [−2.6, 8.6]; 19 novel and 13 non-novel ideas |
| INC decision changes | E corrects 3 of 96 decisions and breaks 1 previously correct decision |
| Direct-prompting comparison | E gains 1.8 points over A; StepPrior examples gain 0.5 over A and 1.3 over other examples |
| RINoBench | MAE on the five-point scale decreases from 0.93 to 0.91 |
| Quotation quality on INC | 99.0% pass the quotation check; 78.1% pass all four evidence checks |
| Composition attribution | Direct models recover both papers in 93.4%–97.2% of test compositions; correct role assignment costs about one point |
| Paraphrase recognition | Full support recognized in 92.9%–94.0% of cases |
| Matched subset | Both uses of a source judged correctly in 89.8%–90.2% of cases |
| Dispute labelling | Best macro-F1 is 71.8; the facet procedure reaches 65.1 but has a higher joint rate, 47.4% vs. 43.8% |
| Human reader check | Balanced accuracy: 73.8% (A), 73.3% (D) and 75.1% (E) |

Two findings are especially relevant to evidence-based novelty assessment:

1. **An existing citation does not guarantee full coverage.** Among 204 pairs with known citation status, 170 are partial, 5 are full and 29 are not covering.
2. **Several partial precedents do not automatically establish a complete method.** In 48 groups of full-text prior works, all available pairs carry partial labels.

The reported change in supported explanations has an interval that includes zero. Results should therefore be interpreted with their uncertainty and alongside the fixed evaluation protocol.

## Access and reproducibility

| Resource | Purpose |
|---|---|
| [Dataset repository](https://github.com/Fangli-Ying/StepPrior) | Release files, manifest and project documentation |
| [Hugging Face dataset](https://huggingface.co/datasets/junhongch/StepPrior) | Dataset configurations and viewer |
| [Data dictionary](https://github.com/Fangli-Ying/StepPrior/blob/main/DATA.md) | Field definitions, splits and record structure |
| [File manifest](https://github.com/Fangli-Ying/StepPrior/blob/main/index.json) | Relative paths and expected row counts |
| [Provenance and limitations](https://github.com/Fangli-Ying/StepPrior/blob/main/PROVENANCE.md) | Source information, rights and responsible use |
| [Scoring and evaluation code](https://github.com/junhongch/StepPrior) | Data loading, validation and scoring utilities |
| [Evaluation protocol](https://github.com/junhongch/StepPrior/blob/main/EVALUATION.md) | Prediction formats, tasks and scoring procedure |
| [Quickstart notebook](https://colab.research.google.com/github/junhongch/StepPrior/blob/main/Quickstart.ipynb) | Worked examples in Google Colab |
| [Zenodo archive](https://doi.org/10.5281/zenodo.25455496) | Versioned dataset record |

The companion notebook demonstrates loading a probe, keeping model inputs separate from reference keys, and following evidence back to its source. The examples can be run without a GPU or model credentials.

For local use, the companion toolkit supports Python 3.10+. See the [code repository](https://github.com/junhongch/StepPrior) for installation and commands. Verify a downloaded snapshot against its checksum manifest before running an evaluation.

## License and responsible use

- **Tooling and scoring code:** MIT License. See the [code repository licence](https://github.com/junhongch/StepPrior/blob/main/LICENSE).
- **Original annotations and original selection/arrangement:** CC BY 4.0, only to the extent that the contributors hold the relevant rights. Credit the listed creators, link the licence and identify modifications.
- **Third-party content:** Articles, abstracts, peer-review text, excerpts, titles, upstream collections and source records remain subject to their respective owners' terms. No blanket project licence is offered for these materials.

The text-bearing release candidate is subject to permissions review. Do not republish third-party material wholesale. Check the source-specific terms and the current dataset access conditions before copying or redistributing any text-bearing files.

Disputes are drawn from public, predominantly English peer-review sources; full-text availability varies by field. Public source links can make records re-identifiable. Reviewer names and platform handles are not input features, and users must not attempt to identify reviewers.

Probes are synthetic comparisons, not claims asserted by the original authors. Machine-generated labels measure annotation consistency and are not independently validated human truth. **Do not use StepPrior labels as evidence of plagiarism, research misconduct or as a basis for automatic manuscript rejection.**

For corrections or removal requests, provide the stable item ID, dataset version and source. Avoid including personal information in public reports.

## Citation and contact

**Dataset DOI:** [10.5281/zenodo.25455496](https://doi.org/10.5281/zenodo.25455496) · **Version:** 2.0.0-rc.1

```bibtex
@misc{chen2026stepprior,
  title   = {{StepPrior}: A Dataset for Fine-Grained Evidence Attribution
             in Scientific Novelty Assessment},
  author  = {Chen, Junhong and Lu, Yiming and Chen, Zhiyong and Ying, Fangli},
  year    = {2026},
  version = {2.0.0-rc.1},
  doi     = {10.5281/zenodo.25455496},
  url     = {https://doi.org/10.5281/zenodo.25455496}
}
```

The accompanying manuscript, **“Which Part Was Done Before? StepPrior, a Dataset for Evidence-Based Novelty Assessment,”** was submitted to The Web Conference 2027 (WWW '27), Resource Track. Add proceedings details and an ACM DOI only if and when they are officially assigned.

For questions, corrections or removal requests, open an [issue in the dataset repository](https://github.com/Fangli-Ying/StepPrior/issues) or [contact the maintainer](mailto:caipirinhamockct@gmail.com).

---

**StepPrior** is maintained by the project contributors. See the [dataset repository](https://github.com/Fangli-Ying/StepPrior) and [scoring-code repository](https://github.com/junhongch/StepPrior) for the latest release information.
