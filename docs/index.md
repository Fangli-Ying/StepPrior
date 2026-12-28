
---
layout: default
title: StepPrior
description: Which Part Was Done Before? A dataset for evidence-based novelty assessment
---

<div class="project-intro">
  <p class="eyebrow">The Web Conference 2027 · Resource Track · Submitted</p>

  <p class="project-lead">
    A benchmark for fine-grained evidence attribution in scientific novelty assessment. Can one prior work support every element of a research claim, or do multiple papers provide only partial coverage?
  </p>

  <p><strong>Authors:</strong> Junhong Chen, Yiming Lu, Zhiyong Chen, Fangli Ying</p>
  <p><strong>Affiliation:</strong> East China University of Science and Technology, Shanghai, China</p>
  <p><strong>Dataset version:</strong> 2.0.0-rc.1</p>

  <div class="project-links">
    <a href="https://github.com/Fangli-Ying/StepPrior">GitHub repository</a>
    <a href="https://huggingface.co/datasets/junhongch/StepPrior">Dataset browser</a>
    <a href="https://github.com/junhongch/StepPrior">Scoring code</a>
    <a href="https://doi.org/10.5281/zenodo.25455496">Zenodo archive</a>
    <a href="https://colab.research.google.com/github/junhongch/StepPrior/blob/main/Quickstart.ipynb">Colab notebook</a>
  </div>
</div>

<div class="note release-note">
  <strong>Release status: 2.0.0-rc.1.</strong>
  This release candidate contains annotation and source-text layers. Original annotations and compilation have a project licence, but third-party articles, abstracts, peer-review text, excerpts and source records retain their own terms. Some text-bearing materials remain subject to permissions review. Consult the <a href="https://github.com/Fangli-Ying/StepPrior/blob/main/LICENSE.md">licence</a> and <a href="https://github.com/Fangli-Ying/StepPrior/blob/main/PROVENANCE.md">provenance documentation</a> before redistribution.
</div>

<div class="page-nav">
  <a href="#overview">Overview</a>
  <a href="#dataset">Dataset</a>
  <a href="#design">Design</a>
  <a href="#annotations">Annotations</a>
  <a href="#evaluation">Evaluation</a>
  <a href="#results">Results</a>
  <a href="#access">Access</a>
  <a href="#license">License</a>
  <a href="#citation">Citation</a>
</div>

## Overview

Scientific novelty assessment is more than finding papers with similar titles, abstracts or methods. A previous study may support one component of a proposed research idea without establishing the complete combination. Likewise, several papers may individually cover different components without any one paper demonstrating how those components work together.

**StepPrior** investigates this fine-grained evidence attribution problem. It evaluates whether prior work supports an entire research claim, only part of it, or does not establish the claimed coverage.

The benchmark contains two complementary components:

- **Disputes:** Real claim–prior-work pairs identified through public peer-review discussions, accompanied by manuscript context, reviewer objections, source references and evidence excerpts.
- **Probes:** Controlled claims constructed from known research papers through paraphrasing, trimming and composition.

The central evaluation unit is the relationship between a claim element, a particular source paper and the evidence passage supporting that relationship.

### One claim, two papers

A composition probe combines a research problem from one paper with a method from another. Neither source independently establishes the complete combined claim.

This enables the evaluation of whether a model can correctly identify both sources and assign their respective roles instead of incorrectly crediting one paper with the entire proposal.

![Illustration of a StepPrior composition example showing the problem and method originating from different papers.](https://raw.githubusercontent.com/junhongch/StepPrior/main/assets/example-en.png)

*Figure 1. An illustrative composition probe. The combined research claim is constructed for evaluation and is not asserted by either original paper.*

## Dataset at a glance

<div class="stats-grid">
  <div class="stat-card">
    <span class="stat-value">611</span>
    <span class="stat-label">Dispute claim–prior pairs</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">1,247</span>
    <span class="stat-label">Evidence excerpts</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">3,418</span>
    <span class="stat-label">Constructed probes</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">2,671</span>
    <span class="stat-label">Probe source papers</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">9</span>
    <span class="stat-label">Research domains</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">1,002,933</span>
    <span class="stat-label">Document-version records</span>
  </div>
</div>

## Dataset design

<div class="feature-grid">
  <div class="feature-card">
    <p class="feature-kicker">01 · Real-world evidence</p>
    <h3>Disputes</h3>
    <p>Claims from manuscripts are paired with prior works identified in public peer review. Each retained pair includes claim context, source information, an objection and evidence excerpts.</p>
    <p><strong>611 pairs</strong> · <strong>423 manuscripts</strong> · <strong>593 prior works</strong></p>
  </div>

  <div class="feature-card">
    <p class="feature-kicker">02 · Controlled evaluation</p>
    <h3>Probes</h3>
    <p>Claims are constructed from known research papers through controlled transformations, allowing evidence attribution to be evaluated under different claim conditions.</p>
    <p><strong>3,418 claims</strong> · <strong>2,671 papers</strong> · <strong>9 domains</strong></p>
  </div>
</div>

### Disputes

The dispute collection contains 611 claim–prior pairs covering 475 claim units, 423 manuscripts and 593 prior works. It preserves 1,247 evidence excerpts.

The candidate-generation stage screened 14,267 passage pointers. Of these, 435 yield retained pairs. The remaining pointers are unlabeled and must not be treated as additional negative examples.

| Dataset property | Count |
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

The strict subset requires both relevant dates to precede the target cutoff, matching prior and evidence version identifiers, full-text availability and no unresolved identity flag.

Its label distribution is:

| Label | Strict pairs |
|---|---:|
| `partial_overlap` | 336 |
| `not_covering` | 21 |
| `full_disclosure` | 8 |
| **Total** | **365** |

### Probes

The probe collection contains 3,418 constructed claims from 2,671 source papers across nine research domains:

- Biomedicine
- Communications
- Computer vision
- Marketing
- Materials
- Language processing
- Robotics
- Security
- Web research

| Transformation | Validation | Test | Total |
|---|---:|---:|---:|
| Paraphrase | 153 | 747 | 900 |
| Trim | 296 | 1,474 | 1,770 |
| Composition | 114 | 634 | 748 |
| **Total** | **563** | **2,855** | **3,418** |

**Transformation definitions:**

1. **Paraphrase:** Preserves the original problem and core method while allowing peripheral observations to be omitted.
2. **Trim:** Narrows a claim by retaining a core component and records the components removed.
3. **Composition:** Combines a research problem from one paper with a method from another paper in the same domain.

The validation and test splits contain 449 and 2,222 source IDs, respectively, with no source-ID overlap.

One test trim has no omission annotation and is excluded from trim-restoration scoring, leaving 1,473 eligible test examples.

The composition source audit records 1,180 source assignments, of which 1,179 also occur in single-paper probes. This relationship should be considered when designing matched evaluations.

### Version inventory

The companion version inventory contains **1,002,933 document-version records**:

| Source | Document versions |
|---|---:|
| arXiv | 882,047 |
| ACL Anthology | 120,886 |
| **Total** | **1,002,933** |

The inventory records version identifiers and available dates for temporal cutoff checks. It is not a complete inventory of all referenced papers and does not contain PDFs or full-text articles.

## Annotation schema and reliability

The dispute annotations use three support labels:

| Label | Interpretation |
|---|---|
| `full_disclosure` | The supplied evidence establishes the complete claim. |
| `partial_overlap` | The evidence supports part of the claim but not the complete claim. |
| `not_covering` | The supplied material does not establish coverage of the claim. |

The annotation structure separates model inputs from reference information.

| Component | Description |
|---|---|
| Claim and context | Disputed claim and surrounding manuscript text |
| Dispute index | Source identifiers, field, target, bibliographic metadata, cutoff and content hashes |
| Objections | Short reviewer passages, withheld during prediction |
| Quotes | Evidence excerpts, source locations and matching information |
| Elements | Core or setting elements associated with claims |
| Probe keys | Transformation type, domain, source roles and scoring metadata |
| Role coverage | Whether assigned sources cover the problem or method in a composition |

Dispute labels were generated using two language models from different families, with a separate arbitration call when their judgements disagreed.

Across 560 pairs with two valid judgements:

- Agreement: **86.3%**
- Cohen's kappa: **0.59**

These are machine-generated annotations and should not be interpreted as independently validated human ground truth.

Of the 1,247 evidence excerpts:

- 1,240 match contiguous source spans after normalization.
- 6 require alphanumeric matching.
- 1 uses ordered fragments.

Only 30 pairs include explicit quote-to-element references. A matching excerpt establishes text occurrence, not necessarily semantic support. Evidence must be checked before using it as a positive training label.

<div class="note">
  <strong>Important interpretation:</strong> A missing or unmatched passage does not establish novelty. A negative label means only that the supplied evidence does not establish coverage under the benchmark's annotation protocol.
</div>

## Evaluation protocol

StepPrior supports multiple complementary evaluation tasks.

| Task | Evaluation objective | Scale |
|---|---|---:|
| Dispute labelling | Three-class macro-F1 and supported explanations | 365 strict pairs |
| Multi-prior overclaim | Determine whether one paper is incorrectly credited with an entire claim | 40 claim groups |
| Composition attribution | Recover both papers and assign problem/method roles | 634 test compositions |
| Trim restoration | Recover retained components and avoid restoring omitted components | 1,473 eligible test trims |
| Paraphrase recognition | Determine whether one source supports the complete claim | 747 test paraphrases |
| Matched claims | Correctly judge both paraphrase and composition uses of shared sources | 439 links, 333 shared sources |
| Evidence retrieval | Retrieve the correct source for each problem or method step | 1,268 queries |
| Downstream novelty | Evaluate decisions and evidence-supported explanations | 32 ideas |

For the multi-prior overclaim evaluation, 40 groups contain 86 eligible strict pairs. All eligible pairs in these groups carry partial labels.

### Controlled evaluation conditions

For downstream comparisons, the proposal text, candidate papers, candidate ordering, decision model, rubric and answer budget are held fixed.

| Condition | Demonstrations | Evidence selector |
|---|---|---|
| A | None | Direct prompting |
| B | Four RINoBench training cases | None |
| C | One dispute, one paraphrase, one trim and one composition from StepPrior | None |
| D | None | Generic selector plus shared verifier |
| E | None | Selector trained on checked step-to-passage links from development probes and eligible disputes |

A supported explanation must pass four checks:

1. The quotation can be located in the named paper.
2. Source attribution is correct.
3. The comparison is sufficiently specific.
4. The cited passages justify the inference.

The verifier is blind to the model, experimental condition and reference label. Invalid outputs count as failures.

The companion toolkit supports data loading, validation and mechanical score calculations. Semantic verification, model training, sentence alignment, full-text acquisition and external model evaluations require separate inputs. Trained selector weights and a semantic verifier are not included.

## Reported results

The following are selected findings reported in the accompanying manuscript. They are not per-item prediction files distributed with the dataset.

| Observation | Reported result |
|---|---|
| Evidence retrieval after selector training (D → E) | Hit@1 increases from 69.6% to 72.9% across 1,268 queries |
| NovGauge | Mean F1: 71.6 to 72.2; Verified F1: 34.9 to 37.9 across 875 labelled comparisons |
| INC supported explanations (E vs. D) | 71 to 75 of 96; +4.2 points, interval [−2.1, 11.5] |
| INC balanced accuracy (E vs. D) | +2.2 points, interval [−2.6, 8.6] |
| INC decision changes | E corrects 3 of 96 decisions and breaks 1 previously correct decision |
| Direct prompting comparison | E gains 1.8 points over A; StepPrior examples gain 0.5 over A and 1.3 over other examples |
| RINoBench | MAE decreases from 0.93 to 0.91 |
| Quotation quality on INC | 99.0% pass the quotation check; 78.1% pass all four evidence checks |
| Composition attribution | Direct models recover both papers in 93.4%–97.2% of test compositions |
| Paraphrase recognition | Full support recognized in 92.9%–94.0% of cases |
| Matched subset | Both uses of a source judged correctly in 89.8%–90.2% of cases |
| Dispute labelling | Best macro-F1: 71.8; facet procedure: 65.1, with joint rate 47.4% versus 43.8% |
| Human reader check | Balanced accuracy: 73.8% (A), 73.3% (D), 75.1% (E) |

Two findings are particularly relevant to evidence-based novelty assessment.

**1. An existing citation does not guarantee full coverage.**

Among 204 pairs with known citation status, 170 are partial, 5 are full and 29 are not covering.

**2. Several partial precedents do not necessarily establish a complete method.**

In 48 groups of full-text prior works, all available pairs carry partial labels.

The reported improvement in supported explanations has an interval that includes zero. Results should therefore be interpreted with their uncertainty and alongside the fixed evaluation protocol.

## Access and reproducibility

The following resources provide access to the dataset, documentation and evaluation tools.

| Resource | Description |
|---|---|
| [GitHub dataset repository](https://github.com/Fangli-Ying/StepPrior) | Dataset release and project documentation |
| [Hugging Face dataset](https://huggingface.co/datasets/junhongch/StepPrior) | Dataset configurations and viewer |
| [Data dictionary](https://github.com/Fangli-Ying/StepPrior/blob/main/DATA.md) | Field definitions, splits and record structure |
| [File manifest](https://github.com/Fangli-Ying/StepPrior/blob/main/index.json) | File paths and expected record counts |
| [Provenance documentation](https://github.com/Fangli-Ying/StepPrior/blob/main/PROVENANCE.md) | Sources, rights and limitations |
| [Scoring and evaluation code](https://github.com/junhongch/StepPrior) | Data loading, validation and scoring utilities |
| [Evaluation protocol](https://github.com/junhongch/StepPrior/blob/main/EVALUATION.md) | Tasks, prediction formats and scoring |
| [Quickstart notebook](https://colab.research.google.com/github/junhongch/StepPrior/blob/main/Quickstart.ipynb) | Worked examples in Google Colab |
| [Zenodo archive](https://doi.org/10.5281/zenodo.25455496) | Versioned dataset record |

### Quick start

The companion notebook demonstrates how to:

- Load a controlled probe.
- Separate model inputs from reference keys.
- Retrieve the source papers.
- Inspect supporting evidence.
- Verify dataset splits.

No GPU or model credentials are required for the notebook examples.

For local use, the companion toolkit supports Python 3.10+. See the [code repository](https://github.com/junhongch/StepPrior) for installation instructions and commands.

Verify downloaded snapshots against their checksum manifest before running evaluations.

## License and responsible use

StepPrior contains materials with different rights and licensing conditions.

- **Original annotations and original selection/arrangement:** Creative Commons Attribution 4.0 International (CC BY 4.0), only to the extent that contributors hold the relevant rights.
- **Scoring and source code:** MIT License.
- **Third-party content:** Articles, abstracts, peer-review text, excerpts, titles, upstream collections and source records remain subject to their respective owners' terms.

Credit the dataset creators, identify the version used, link the applicable licence and indicate modifications.

The text-bearing release candidate remains subject to permissions review. Do not redistribute third-party material wholesale. Check the source-specific terms and current access conditions before copying or redistributing text-bearing files.

Additional responsible-use considerations:

- Disputes are drawn from public, predominantly English peer-review sources.
- Full-text availability varies across research fields.
- Public source links can make records re-identifiable.
- Reviewer names and platform handles are not input features. Do not attempt to identify reviewers.
- Probes are synthetic comparisons, not claims asserted by original authors.
- Machine-generated labels are not independently validated human truth.

**StepPrior labels must not be used as evidence of plagiarism, research misconduct or as a basis for automatic manuscript rejection.**

For correction or removal requests, provide the stable item ID, dataset version and source. Avoid including personal information in public reports.

See the complete [LICENSE.md](https://github.com/Fangli-Ying/StepPrior/blob/main/LICENSE.md) and [PROVENANCE.md](https://github.com/Fangli-Ying/StepPrior/blob/main/PROVENANCE.md).

## Citation and contact

Please cite the dataset version used in your research.

**Dataset DOI:** [10.5281/zenodo.25455496](https://doi.org/10.5281/zenodo.25455496)

**Version:** 2.0.0-rc.1

{% raw %}
```bibtex
@misc{stepprior2026,
  title   = {StepPrior: A Dataset for Fine-Grained Evidence Attribution in Scientific Novelty Assessment},
  author  = {Chen, Junhong and Lu, Yiming and Chen, Zhiyong and Ying, Fangli},
  year    = {2026},
  version = {2.0.0-rc.1},
  doi     = {10.5281/zenodo.25455496},
  url     = {https://doi.org/10.5281/zenodo.25455496}
}
```
{% endraw %}

The accompanying manuscript, **“Which Part Was Done Before? StepPrior, a Dataset for Evidence-Based Novelty Assessment,”** has been submitted to The Web Conference 2027 (WWW '27), Resource Track.

Proceedings information and an ACM DOI should be added only if and when they are officially assigned.

For questions, corrections or removal requests, open an [issue in the dataset repository](https://github.com/Fangli-Ying/StepPrior/issues).

---

**StepPrior** is maintained by the project contributors.

[Dataset repository](https://github.com/Fangli-Ying/StepPrior) · [Scoring code](https://github.com/junhongch/StepPrior) · [Dataset archive](https://doi.org/10.5281/zenodo.25455496)
