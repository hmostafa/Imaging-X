# Imaging-X: A Reproducible, Provenance-Tracked Framework for Metadata-Driven Fusion of Open Medical Imaging Datasets

**Authors:** Hany Mostafa Mossad¹˒² · Aliaa Youssif¹

¹ Arab Academy for Science & Technology (AAST), Egypt
² Applied Innovation Center (AIC), Egypt

**Contact:** Hany Mostafa Mossad — h.mostafa@aic.gov.eg, H.Hussein7154@student.aast.edu ·
Aliaa Youssif — aliaay@aast.edu
**Code:** [repository URL] · **License:** Apache-2.0

---

## Abstract

Foundation-model pretraining in medical imaging increasingly depends on assembling
large, heterogeneous corpora from the thousands of open datasets scattered across
public repositories. The recently proposed *Metadata-Driven Fusion Paradigm* (MDFP)
argues that such corpora should be assembled metadata-first — discovering, cataloguing,
and selecting datasets from structured records before any bytes are moved — but a
paradigm is not a system. We present **Imaging-X**, an open-source reference
implementation that turns MDFP into a reproducible, provenance-tracked engineering
framework. Imaging-X is organised as three planes — a Git-versioned control plane, an
ephemeral cluster data plane, and a static presentation plane — coupled by exactly two
contracts, so that the catalogue of *what* a corpus is remains separable and
reproducible from the compute that materialises it. Every machine-set field carries
provenance; every dataset advances through a checked lifecycle state machine; and a
fused corpus is defined by a content-hashed *fusion recipe* that decouples corpus
definition from materialisation and yields deterministic train/validation/test splits
plus an auto-generated dataset card. The framework includes a hybrid enrichment system
(deterministic rules, a MeSH tree-number ontology, and an optional provider-agnostic
LLM seam) with human-in-the-loop review reports, source adapters with integrity
verification and a hard credential boundary, DICOM→NIfTI standardisation, multi-format
label ingestion, and catalogue analytics. We demonstrate the end-to-end pipeline on
representative data and characterise its reproducibility guarantees; the implementation
comprises 37 modules behind a single command-line interface and is validated by a
130-test suite. Imaging-X is, to our knowledge, the first openly available framework to
operationalise metadata-driven dataset fusion with first-class provenance and
byte-level reproducibility.

---

## 1. Introduction

Progress on medical-imaging foundation models is bottlenecked less by modelling than by
data logistics. The relevant data already exists — thousands of open datasets spread
across repositories such as TCIA, Zenodo, Synapse, Kaggle, and OpenNeuro — but it is
fragmented, inconsistently described, licensed under heterogeneous terms, and stored in
incompatible formats. Assembling a single coherent pretraining corpus from these sources
is today largely a manual, irreproducible effort: ad-hoc download scripts, undocumented
filtering decisions, and corpora that cannot be regenerated or audited after the fact.

The *Metadata-Driven Fusion Paradigm* (MDFP) reframes corpus construction as a
metadata-first activity: datasets are discovered and described as structured records,
selection and fusion decisions are made over that metadata, and only the selected bytes
are ever acquired and standardised. This "metadata before bytes" stance is attractive
because metadata is small, queryable, and version-controllable, whereas the imaging data
is large, often access-gated, and expensive to move. However, the paradigm has been
articulated conceptually; what has been missing is a concrete system that realises it
with the engineering properties a research group actually needs — reproducibility,
provenance, auditability, and operation on a real cluster.

This paper presents **Imaging-X**, an open-source framework that fills that gap. Our
central claim is not a new paradigm but a *reproducible, provenance-tracked realisation*
of one. We make the following contributions:

1. **A three-plane reference architecture** (Section 3) that separates a Git-versioned
   control plane (the source of truth), an ephemeral cluster data plane, and a static
   presentation plane, coupled by exactly two contracts — a manifest schema and the
   nnU-Net directory layout. This separation lets the metadata catalogue and the compute
   evolve independently and makes every derived artefact regenerable.

2. **A provenance-first record model with layered validation and an explicit lifecycle
   state machine** (Section 4). Every machine-set field records its source, timestamp,
   and confidence; records are validated in three layers (JSON Schema, typed model,
   business rules); and dataset state advances only along legal transitions.

3. **Deterministic, offline metadata-driven fusion** (Section 5.4). Selection runs as a
   pure pipeline producing a content-hashed *fusion recipe* that decouples corpus
   *definition* from *materialisation*, and yields reproducible train/validation/test
   splits and an auto-generated dataset card (datasheet) that travels with each corpus.

4. **A hybrid enrichment system** (Section 5.1) combining deterministic rules, a MeSH
   tree-number ontology that derives anatomical hierarchy paths directly, and an
   optional provider-agnostic LLM seam — with per-run review reports supporting
   human-in-the-loop curation at scale.

5. **Integrity-checked acquisition with a hard credential boundary** (Section 5.2) via
   pluggable source adapters (TCIA, Zenodo), together with a uniform Slurm-array
   execution pattern shared across acquisition, standardisation, labelling, and
   materialisation.

6. **An open, dependency-light, thoroughly tested implementation** (Section 6) whose
   network, conversion, ontology, and LLM components sit behind injectable seams,
   enabling fully offline testing (130 tests) and straightforward extension.

We position Imaging-X as a systems/resource contribution: the value is in making
metadata-driven fusion reproducible and auditable in practice, not in claiming new
modelling results. We are explicit (Section 7) about what we do and do not evaluate.

---

## 2. Background and Related Work

**Metadata-driven dataset cataloguing.** The MDFP, on which this work builds, proposes
discovering and cataloguing open medical-imaging datasets as structured metadata and
fusing them by querying that metadata, alongside a discovery portal for browsing. Our
work is an independent, engineering-grade implementation of that paradigm rather than a
proposal of it; we cite the originating survey [Deng et al., arXiv:2603.27460, 2026] as
prior art. That survey catalogues over 1,000 open-access datasets, proposes MDFP as a
four-phase workflow (metadata harmonisation through dataset indexing and community
sharing), and releases an interactive discovery portal; Imaging-X provides a
reproducible, provenance-tracked engineering realisation of that workflow.

**Standardisation for training.** nnU-Net established a now-common convention for
organising segmentation datasets (an `imagesTr`/`labelsTr` layout with a `dataset.json`
descriptor) and self-configuring preprocessing [Isensee et al., *Nature Methods*, 2021].
We adopt its directory layout as one of our two inter-plane contracts so that
standardised output is directly trainable.

**Datasheets and provenance.** "Datasheets for Datasets" argued that datasets should
ship with documentation of their composition, collection, and intended use [Gebru et
al., *CACM*, 2021]. Imaging-X operationalises this by auto-generating a dataset card with
composition, licences, and provenance for every fused corpus, and by attaching
field-level provenance throughout the catalogue.

**Public repositories and identifiers.** Our acquisition adapters target community
repositories including The Cancer Imaging Archive [Clark et al., *J. Digital Imaging*,
2013] and Zenodo (DOI-addressable records with per-file checksums). Controlled
vocabularies — MeSH and the UMLS [Bodenreider, *Nucleic Acids Research*, 2004] — provide
the anatomical hierarchy we use for enrichment.

**Reproducible data engineering.** Tools such as data-version-control systems and
workflow managers address reproducibility for pipelines generally. Imaging-X applies the
same spirit specifically to medical-imaging corpus fusion, treating Git as the source of
truth for metadata and deriving every other artefact, with content hashing at each stage
so a corpus traces back to exact bytes and an exact metadata state.

What has been missing, and what this paper provides, is a framework that combines these
ideas — metadata-first selection, training-ready standardisation, datasheets, and
controlled-vocabulary enrichment — into a single reproducible, provenance-tracked,
cluster-operable system.

---

## 3. System Architecture

Imaging-X is structured as **three planes** joined by **two contracts**.

- **Control / metadata plane (Git, source of truth).** One YAML record per dataset plus
  the command-line tool. Everything else in the system is derived from these records and
  is regenerable; records are never hand-edited downstream.
- **Data plane (ephemeral, on the cluster).** Slurm array jobs fetch, standardise,
  label, and materialise data into tiered storage. This plane holds no authoritative
  state — it can be cleared and rebuilt from the control plane.
- **Presentation plane (static).** A self-contained discovery portal that reads a single
  manifest and renders faceted browsing, charts, and export with no server.

The planes are deliberately coupled by only two contracts: the **manifest schema**
(control ↔ portal) and the **nnU-Net directory layout** (standardisation ↔ training).
Because the coupling is narrow and explicit, each plane can evolve independently, and the
expensive data plane is fully reconstructible from the cheap, version-controlled control
plane.

Six design principles recur throughout the implementation:

1. *Metadata before bytes* — acquisition is lazy; selection happens over records.
2. *Provenance on every machine-set field* — source, timestamp, confidence.
3. *Lifecycle as a state machine* — illegal transitions are rejected, not just discouraged.
4. *Reproducibility at every stage* — content checksums on acquisition, a content hash on
   each fusion recipe, and byte-stable builds.
5. *Hard credential boundary* — access-gated data is never auto-fetched; it is skipped
   with a reason and left for a human.
6. *Injectable seams* — network, DICOM conversion, ontology, and LLM access are all
   behind interfaces, so the core has no heavy dependencies and is fully testable offline.

---

## 4. The Record Model, Validation, and Lifecycle

Each dataset is a single typed record. Machine-set fields carry a provenance entry whose
`source` is one of `human`, `heuristic`, `ontology`, `llm`, or `data_plane`, with a
timestamp and (where applicable) a confidence. This makes the catalogue auditable: a
harmonised modality suggested by a language model, a measured image count produced on a
compute node, and a content checksum are all distinguishable and attributable.

Records are validated in **three layers**: (i) a JSON Schema constrains structure and
value domains; (ii) a typed model enforces field types and coercions; and (iii) business
rules check cross-field and lifecycle invariants — for example, that a record in the
`standardized` state carries integrity fields, and that any harmonised field which is set
also carries a provenance entry. The three layers together form the continuous-integration
gate.

Datasets advance through an explicit **lifecycle state machine**:
`discovered → recorded → access_verified → queued → acquired → standardized → indexed`,
with `blocked` and `deprecated` as terminal side states. Transitions are checked against
a legal-transition table, so the catalogue cannot silently enter an inconsistent state.

---

## 5. Pipeline

### 5.1 Enrichment (harmonisation)

Raw records carry collection-time *guesses* (e.g. a likely modality) and free text;
enrichment promotes these into the canonical fields the rest of the system relies on.
Imaging-X uses a **hybrid harmoniser stack**. A deterministic, offline *rule harmoniser*
promotes validated guesses, performs word-boundary keyword scans of titles and notes, and
resolves anatomy through an ontology. The ontology is pluggable: a built-in tree, or a
**MeSH tree-number resolver** that derives a full root-to-leaf anatomical path by
decomposing a term's MeSH tree number (e.g. `A04.411` for Lung resolves under `A04`
Respiratory System), giving authoritative system-level paths and broader coverage than a
hand-curated tree. An optional *LLM harmoniser* sits behind a provider-agnostic
`complete(prompt) → str` seam (with concrete Anthropic and OpenAI-compatible providers and
response caching) to normalise the messy long tail and fill fields the rules deliberately
leave open. The harmoniser never overwrites human-set values without an explicit force
flag, and every applied value records its origin. A per-run **review report** (Markdown or
JSON) aggregates changes by source and field and surfaces low-confidence values for
human inspection, supporting curation of large batches through ordinary pull-request review.

### 5.2 Acquisition

Acquisition is performed by pluggable **source adapters** behind a common interface;
Imaging-X ships adapters for TCIA and Zenodo. Each adapter resolves a record into a set of
download tasks, which are executed as a Slurm array. Two properties are enforced uniformly.
First, **integrity verification**: the Zenodo adapter verifies each download against the
repository's published per-file MD5 and byte size, failing the task on any mismatch rather
than landing corrupt data; a content SHA-256 is computed uniformly so that a record's
checksum traces back to exact bytes regardless of source. Second, a **hard credential
boundary**: access-gated or data-use-agreement datasets are never auto-fetched; they are
skipped with a recorded reason and left for a human, so the system cannot silently bypass
access controls.

### 5.3 Standardisation and label ingestion

Acquired DICOM series are converted to NIfTI volumes in the nnU-Net `imagesTr` layout,
with the converter behind a pluggable backend seam. A subsequent **label-ingestion** stage
makes the output training-ready: segmentation masks are paired to image cases (using a
case-to-source map recorded at standardisation) and written to `labelsTr` with a class map
in `dataset.json`, while classification labels are written as a sidecar manifest. Mask
conversion is auto-routed by format — NIfTI masks are copied, DICOM-SEG is converted via
`dcmqi`, and 2D PNG masks are rasterised to NIfTI — and the *measured* label coverage
(`labeled` / `partial` / `unlabeled`) overrides the enrichment heuristic with ground truth.

### 5.4 Fusion

Fusion is the heart of the metadata-driven approach and is deliberately **pure and
offline**. A goal specification (dimensions, modalities, tasks, anatomy, licence
allow-list, minimum image counts, year ranges) drives a phase pipeline — harmonise, align,
blueprint — that produces a **fusion recipe**: the set of selected datasets, a composition
summary, and a content hash over the selection-relevant projection of all records. Because
the recipe reads only already-enriched fields, the same records and goal always yield the
same recipe, stamped with the same hash. Materialisation is a separate step that assembles
the selected standardised datasets into a fused corpus (a symlink link-farm or a
self-contained copy). Crucially, corpus *definition* (the recipe — the *what*) is decoupled
from *materialisation* (the *how*). At materialisation time the framework also writes
**deterministic, seeded train/validation/test splits** (case-level or dataset-level) and an
auto-generated **dataset card** documenting composition, licences, and provenance — so each
fused corpus is self-describing and the recipe's content hash ties it back to an exact
metadata state.

### 5.5 Analytics and presentation

Catalogue analytics compute coverage matrices (e.g. modality × task, in datasets or
images), gap reports identifying under-covered cells, and summaries of lifecycle and
harmonisation status — answering "where is the corpus strong or thin, and what should be
acquired next." The static discovery portal renders the manifest for faceted and
recipe-oriented browsing with client-side charts and export.

---

## 6. Implementation

Imaging-X is a Python package (37 modules) exposing a single `imagingx` command-line
interface. The core depends only on lightweight libraries (data validation, CLI, YAML,
JSON Schema); heavier capabilities — a columnar analytics view, the LLM SDK — are optional
extras. Each compute-heavy or non-deterministic stage follows the same operational pattern:
a `*-plan` command emits a Slurm array over a line-delimited task file; the array is
submitted; and a `record-*` command applies the results back into the YAML records with
provenance and a lifecycle transition. This keeps all authoritative state in the control
plane while the cluster does the bulk work.

A defining implementation choice is the use of **injectable seams** for every external
dependency: network access (per adapter), DICOM and mask conversion (backends), the
ontology client, and the LLM provider are all interfaces with test doubles. As a result
the entire system — including acquisition, standardisation, labelling, and LLM enrichment —
is exercised by a 130-test suite that runs fully offline, with no cluster, network, binary
tools, or API keys required. Continuous integration runs validation, the test suite, and a
manifest build; the portal deploys as a static page. A one-command demo seeds a synthetic
catalogue and runs the whole offline pipeline, and a quickstart guide walks a new user from
install to a working pipeline on a laptop.

---

## 7. Demonstration and Reproducibility Analysis

We evaluate Imaging-X as a systems contribution along two axes: functional completeness and
reproducibility. We do **not** report foundation-model training results or accuracy on a
downstream task; assembling a full multi-thousand-dataset corpus and pretraining a model is
outside this paper's scope, and we are explicit about that limitation (Section 8).

**Functional demonstration.** We exercise the complete pipeline end-to-end on
representative data — discover → record → enrich → build/portal → fetch → standardise →
label → fuse → split + datasheet. Acquisition and standardisation, which require external
APIs and a Slurm cluster with conversion tooling, are validated by emitting and inspecting
the job artefacts and by running the worker stages against mocked sources; the offline
stages (validation, enrichment, fusion, splits, dataset card, analytics, label ingestion)
run locally and are demonstrated directly. Enrichment is shown to harmonise a record from
its title and guesses alone, with the LLM seam filling exactly the field the deterministic
rules leave open so a record can reach the `indexed` state automatically.

**Reproducibility properties.** The framework provides reproducibility at three explicit
points, each demonstrated: content checksums verified at acquisition; a stable
`records_hash` on every fusion recipe, shown to be invariant across repeated runs and
sensitive to metadata changes; and seeded, deterministic train/validation/test splits.
Because Git is the source of truth and every other artefact is derived, a corpus can be
regenerated from the control plane alone, and its dataset card carries the recipe hash that
identifies the exact metadata state that produced it.

**Test coverage.** The behaviour above is locked in by a 130-test suite spanning schema and
model validation, business rules, the source adapters and download verification,
standardisation, enrichment (rules, ontology, MeSH paths, providers, review reports),
fusion phases and splits, label ingestion across formats, analytics, and the CLI. The suite
runs offline in seconds.

---

## 8. Discussion and Limitations

We are deliberate about scope. **First**, this is a systems contribution: we do not claim
empirical modelling results, and the framework's value should be judged on reproducibility,
provenance, and operability rather than downstream accuracy. **Second**, several components
are functional but bounded: the bundled MeSH anatomy tree is a curated, MeSH-aligned subset
(complete coverage requires the live lookup or the full MeSH dump); the enrichment rule
layer is intentionally conservative, deferring subjective fields to the LLM or a human;
acquisition currently covers two repositories; materialisation is a link-farm or copy
without cross-dataset deduplication or post-hoc geometry checks; and download workers read
files into memory rather than streaming, which matters for very large archives. **Third**,
the LLM and live-ontology paths require external services and are therefore neither offline
nor deterministic when enabled; we mitigate this with response caching and by recording
provenance and confidence on every value they produce. None of these are architectural
limits — each corresponds to a clearly marked extension point — but they delimit what the
present system has been shown to do.

---

## 9. Conclusion and Future Work

Imaging-X turns the metadata-driven fusion paradigm into a working, reproducible,
provenance-tracked framework for assembling open medical-imaging corpora. By separating a
Git-versioned control plane from ephemeral cluster compute and a static portal, coupling
them through only two contracts, attaching provenance to every machine-set value, and
defining fused corpora by content-hashed recipes with self-describing dataset cards, the
system makes corpus construction auditable and regenerable rather than ad-hoc. The
implementation is open, dependency-light, and validated by an offline test suite.

Future work follows the marked extension points: additional source adapters (Kaggle,
OpenNeuro, Synapse); the full MeSH/UMLS hierarchy for exhaustive anatomical coverage;
streaming, chunked downloads with incremental hashing for very large archives; and
cross-dataset deduplication and geometry verification at materialisation. We also see value
in an empirical study that uses Imaging-X to assemble a large corpus and quantifies the
effect of metadata-driven selection on downstream foundation-model pretraining — the
natural next step now that the assembling machinery exists and is reproducible.

---

## Availability

The implementation, documentation (architecture, status, and quickstart), continuous
integration, the discovery portal, and a one-command end-to-end demo are available at
[repository URL] under the Apache License 2.0. All experiments and demonstrations in this
paper are reproducible from the released code.

## References

*(All references below have been verified against their publisher records. Reference [1],
the originating MDFP survey, still requires its full 125+ author list for the camera-ready;
reference [8] is a placeholder for any additional venue-specific related work.)*

1. Z. Deng, C. Tang, Z. Huang, J. Lin, Y. Chen, J. Ning, C. Ma, J. Liu, W. Li,
   Y. Zhu, S. Gao, Y. Huang, S. Ju, Y. Su, P. Chen, W. Tang, T. Li, H. Wang, Y. Ji,
   H. Sun, S. Min, L. Peng, et al. "Project Imaging-X: A Survey of 1000+ Open-Access
   Medical Imaging Datasets for Foundation Model Development." arXiv:2603.27460, 2026.
   *(125+ authors; complete the full author list from the arXiv record for the
   camera-ready. Project: github.com/uni-medical/Project-Imaging-X.)*
2. F. Isensee, P. F. Jaeger, S. A. A. Kohl, J. Petersen, K. H. Maier-Hein. "nnU-Net: a
   self-configuring method for deep learning-based biomedical image segmentation."
   *Nature Methods*, 18(2):203–211, 2021. DOI: 10.1038/s41592-020-01008-z.
3. T. Gebru, J. Morgenstern, B. Vecchione, J. W. Vaughan, H. Wallach, H. Daumé III,
   K. Crawford. "Datasheets for Datasets." *Communications of the ACM*, 64(12):86–92,
   2021. DOI: 10.1145/3458723.
4. K. Clark, B. Vendt, K. Smith, J. Freymann, J. Kirby, P. Koppel, S. Moore, S. Phillips,
   D. Maffitt, M. Pringle, L. Tarbox, F. Prior. "The Cancer Imaging Archive (TCIA):
   Maintaining and Operating a Public Information Repository." *Journal of Digital
   Imaging*, 26(6):1045–1057, 2013. DOI: 10.1007/s10278-013-9622-7.
5. O. Bodenreider. "The Unified Medical Language System (UMLS): integrating biomedical
   terminology." *Nucleic Acids Research*, 32(Database issue):D267–D270, 2004.
   DOI: 10.1093/nar/gkh061.
6. U.S. National Library of Medicine. "Medical Subject Headings (MeSH)." Bethesda, MD:
   National Library of Medicine. https://www.nlm.nih.gov/mesh/ (tree-number hierarchy).
7. C. Herz, J.-C. Fillion-Robin, M. Onken, J. Riesmeier, A. Lasso, C. Pinter,
   G. Fichtinger, S. Pieper, D. Clunie, R. Kikinis, A. Fedorov. "dcmqi: An Open Source
   Library for Standardized Communication of Quantitative Image Analysis Results Using
   DICOM." *Cancer Research*, 77(21):e87–e90, 2017. DOI: 10.1158/0008-5472.CAN-17-0336.
8. [Add: relevant medical-imaging foundation-model and open-dataset cataloguing works as
   appropriate to the target venue.]

---

### BibTeX

```bibtex
@article{deng2026imagingx,
  title   = {Project Imaging-X: A Survey of 1000+ Open-Access Medical Imaging
             Datasets for Foundation Model Development},
  author  = {Deng, Zhongying and Tang, Cheng and Huang, Ziyan and Lin, Jiashi and
             Chen, Ying and Ning, Junzhi and Ma, Chenglong and Liu, Jiyao and
             Li, Wei and others},
  journal = {arXiv preprint arXiv:2603.27460},
  year    = {2026}
}

@article{isensee2021nnunet,
  title   = {nnU-Net: a self-configuring method for deep learning-based biomedical
             image segmentation},
  author  = {Isensee, Fabian and Jaeger, Paul F. and Kohl, Simon A. A. and
             Petersen, Jens and Maier-Hein, Klaus H.},
  journal = {Nature Methods},
  volume  = {18}, number = {2}, pages = {203--211}, year = {2021},
  doi     = {10.1038/s41592-020-01008-z}
}

@article{gebru2021datasheets,
  title   = {Datasheets for Datasets},
  author  = {Gebru, Timnit and Morgenstern, Jamie and Vecchione, Briana and
             Vaughan, Jennifer Wortman and Wallach, Hanna and Daum{\'e} III, Hal and
             Crawford, Kate},
  journal = {Communications of the ACM},
  volume  = {64}, number = {12}, pages = {86--92}, year = {2021},
  doi     = {10.1145/3458723}
}

@article{clark2013tcia,
  title   = {The Cancer Imaging Archive (TCIA): Maintaining and Operating a Public
             Information Repository},
  author  = {Clark, Kenneth and Vendt, Bruce and Smith, Kirk and Freymann, John and
             Kirby, Justin and Koppel, Paul and Moore, Stephen and Phillips, Stanley and
             Maffitt, David and Pringle, Michael and Tarbox, Lawrence and Prior, Fred},
  journal = {Journal of Digital Imaging},
  volume  = {26}, number = {6}, pages = {1045--1057}, year = {2013},
  doi     = {10.1007/s10278-013-9622-7}
}

@article{bodenreider2004umls,
  title   = {The Unified Medical Language System (UMLS): integrating biomedical
             terminology},
  author  = {Bodenreider, Olivier},
  journal = {Nucleic Acids Research},
  volume  = {32}, number = {Database issue}, pages = {D267--D270}, year = {2004},
  doi     = {10.1093/nar/gkh061}
}

@article{herz2017dcmqi,
  title   = {dcmqi: An Open Source Library for Standardized Communication of
             Quantitative Image Analysis Results Using DICOM},
  author  = {Herz, Christian and Fillion-Robin, Jean-Christophe and Onken, Michael and
             Riesmeier, J{\"o}rg and Lasso, Andras and Pinter, Csaba and
             Fichtinger, Gabor and Pieper, Steve and Clunie, David and Kikinis, Ron and
             Fedorov, Andriy},
  journal = {Cancer Research},
  volume  = {77}, number = {21}, pages = {e87--e90}, year = {2017},
  doi     = {10.1158/0008-5472.CAN-17-0336}
}
```

*Note: the originating survey has 125+ authors; replace `and others` with the complete
list from the arXiv record for the camera-ready version.*
