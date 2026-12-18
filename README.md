---
pretty_name: StepPrior
language:
- en
license: other
license_name: stepprior-mixed
license_link: LICENSE.md
tags:
- scientific-literature
- novelty-assessment
- peer-review
- evidence-attribution
- benchmark
configs:
- config_name: probes
  data_files:
  - split: test
    path: viewer/probes-test.parquet
  - split: validation
    path: viewer/probes-validation.parquet
  default: true
- config_name: abstracts
  data_files:
  - split: test
    path: viewer/abstracts-test.parquet
  - split: validation
    path: viewer/abstracts-validation.parquet
- config_name: candidates
  data_files:
  - split: evaluation
    path: viewer/candidates-evaluation.parquet
- config_name: claim_groups
  data_files:
  - split: evaluation
    path: viewer/claim_groups-evaluation.parquet
- config_name: components
  data_files:
  - split: test
    path: viewer/components-test.parquet
  - split: validation
    path: viewer/components-validation.parquet
- config_name: development_links
  data_files:
  - split: validation
    path: viewer/development_links-validation.parquet
- config_name: dispute_index
  data_files:
  - split: evaluation
    path: viewer/dispute_index-evaluation.parquet
- config_name: dispute_keys
  data_files:
  - split: evaluation
    path: viewer/dispute_keys-evaluation.parquet
- config_name: disputes
  data_files:
  - split: evaluation
    path: viewer/disputes-evaluation.parquet
- config_name: elements
  data_files:
  - split: evaluation
    path: viewer/elements-evaluation.parquet
- config_name: objections
  data_files:
  - split: evaluation
    path: viewer/objections-evaluation.parquet
- config_name: probe_keys
  data_files:
  - split: test
    path: viewer/probe_keys-test.parquet
  - split: validation
    path: viewer/probe_keys-validation.parquet
- config_name: quotes
  data_files:
  - split: evaluation
    path: viewer/quotes-evaluation.parquet
- config_name: role_coverage
  data_files:
  - split: test
    path: viewer/role_coverage-test.parquet
  - split: validation
    path: viewer/role_coverage-validation.parquet
- config_name: role_quotes
  data_files:
  - split: test
    path: viewer/role_quotes-test.parquet
  - split: validation
    path: viewer/role_quotes-validation.parquet
- config_name: sources
  data_files:
  - split: test
    path: viewer/sources-test.parquet
  - split: validation
    path: viewer/sources-validation.parquet
- config_name: versions
  data_files:
  - split: corpus
    path: viewer/versions.parquet
---

# StepPrior

**Which part was done before?** A dataset for evidence-based novelty assessment.

Junhong Chen · Yiming Lu · Zhiyong Chen · Fangli Ying  
East China University of Science and Technology, Shanghai, China

Version **2.0.0-rc.1**. This restricted release candidate contains the annotation and source-text layers. Redistribution of third-party material is under review.

[Data dictionary](DATA.md) · [Sources and limitations](PROVENANCE.md) · [License](LICENSE.md)

## What is included?

| Collection | Unit | Scope |
|---|---|---|
| Disputes | 611 claim–prior pairs | 475 claims, 423 manuscripts and 593 prior works. The complete edition carries 1,247 excerpts. |
| Probes | 3,418 constructed claims | 900 paraphrases, 1,770 trims and 748 compositions from 2,671 sources in nine domains. |

The validation split contains 563 probes, the test split 2,855. Source IDs do not overlap. Disputes use a separate evaluation split. Candidates are screened passage pointers, not extra negative labels. The version inventory gives dates and identifiers for 1,002,933 records. The viewer reads typed Parquet copies of the JSONL tables, preserving partial dates. Full papers are not included.

## Data layout

See [index.json](index.json) for file paths and record counts by split. The JSONL and Parquet files represent the same records.

Never concatenate the input with the scoring key in a model prompt. The reference tables retain machine-generated annotations, not independently validated human truth. A missing passage does not establish novelty.

## Rights and correction requests

Original annotations and the original compilation use [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Other content retains its original terms. See LICENSE.md for the scope. No evaluation predictions are included.

Quote the version and item ID for corrections or removal requests. Contact [Junhong Chen](mailto:caipirinhamockct@gmail.com). For attribution, see CITATION.cff.
