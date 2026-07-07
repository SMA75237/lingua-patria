# LINGUA PATRIA — Open Multilingual NLP Corpus (African Governance)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20578745.svg)](https://doi.org/10.5281/zenodo.20578745)
[![HuggingFace](https://img.shields.io/badge/🤗%20HuggingFace-kurukanpublishing%2Flingua--patria-yellow)](https://huggingface.co/datasets/kurukanpublishing/lingua-patria)
[![DPG Nominee](https://img.shields.io/badge/Digital%20Public%20Good-Nominee-blue)](https://digitalpublicgoods.net)

---

## Overview

**LINGUA PATRIA** is a sovereign, African-produced open multilingual corpus for NLP research and evaluation, focused on African governance, public finance, and institutional accountability.

The **Open Subset v1.0** — the Digital Public Good artefact — comprises **77 parallel segments** (≈ 21,000 words per language) across **English, French, and Portuguese**, drawn from **19 sources** : 6 peer-reviewed working papers published in three language versions (EN/FR/PT), and the monograph *La Révolution patrimoniale — Biens publics & Troisième indépendance africaine* (Armand Salouo, Kurukan Publishing, 2026).

The corpus underpins **GOVBENCH AFRICA**, a benchmark for evaluating language model performance on African governance tasks.

---

## Repository Contents

| File | Description |
|---|---|
| `lingua_patria_open_subset.csv` | Open Subset v1.0 — 77 segments EN/FR/PT, CC BY 4.0 |
| `DATACARD.md` | Full dataset card (HuggingFace format, YAML frontmatter) |
| `RESPONSIBLE_USE_POLICY.md` | Do No Harm policy — 10 sections, co-signed Kurukan + Transparency Africa |
| `RESPONSIBLE_USE_POLICY.pdf` | Signed PDF version |

---

## SDG Alignment

| Goal | Relevance |
|---|---|
| **SDG 16** — Peace, Justice & Strong Institutions | Corpus centred on public governance, accountability, and asset declaration systems |
| **SDG 10** — Reduced Inequalities | Open multilingual infrastructure for underrepresented African languages and policy contexts |
| **SDG 4** — Quality Education | Open academic resource for African NLP research communities |

---

## FAIR Principles

| Principle | Implementation |
|---|---|
| **Findable** | DOI: `10.5281/zenodo.20578745` · HuggingFace: `kurukanpublishing/lingua-patria` · GitHub: `kurukan/lingua-patria` |
| **Accessible** | CC BY 4.0 — no registration required · CSV format · Human and machine readable |
| **Interoperable** | Croissant metadata · YAML data card · ISO 639-1 language codes · UTF-8 encoding |
| **Reusable** | Full provenance documented · Licence clearly stated · Responsible Use Policy co-signed |

---

## Dataset Structure

```
Open Subset v1.0
├── 77 parallel segments
├── Languages: EN / FR / PT
├── Domains: 4 categories
│   ├── Public Finance & Fiscal Governance
│   ├── Anti-Corruption & Institutional Accountability
│   ├── Digital Public Infrastructure
│   └── African Political Economy
├── Source: 15 peer-reviewed working papers (Kurukan Publishing)
└── Average quality score: 6.5 / 9
```

---

## Licence

| Layer | Licence |
|---|---|
| Corpus text (Open Subset) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Annotations | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Evaluation scripts | [MIT](https://opensource.org/licenses/MIT) |
| Full corpus (≥ 20k words) | CC BY-NC — available under commercial licence via Kurukan Publishing |

---

## Roadmap

| Version | Timeline | Scope |
|---|---|---|
| v1.0 (current) | June 2026 | Open Subset — 77 segments EN/FR/PT |
| v1.1 | Q4 2026 | + GitHub repo · + GOVBENCH evaluation scripts |
| v2.0 | 2027 | GOVBENCH LINGUA ARABICA (Arabic/MSA) · GOVBENCH multilingual expansion |
| v3.0 | 2027–2028 | Full corpus migration to CC BY pending legal review (OAPI/Cameroun) |

---

## Citation

```bibtex
@dataset{kurukan2026linguapatria,
  author    = {Salouo, Armand and Kurukan Publishing},
  title     = {LINGUA PATRIA Open Subset v1.0 — African Governance Multilingual NLP Corpus},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.20578745},
  url       = {https://doi.org/10.5281/zenodo.20578745},
  license   = {CC BY 4.0}
}
```

---

## Responsible Use

This dataset is governed by a **Responsible Use Policy** (10 sections, co-signed by Kurukan Publishing and Transparency Africa). Key provisions:
- No use for surveillance, profiling, or political manipulation
- No fine-tuning for disinformation or elite-capture facilitation
- Published aggregate indicators only — no individual-level inference

→ Full policy: [`RESPONSIBLE_USE_POLICY.md`](./RESPONSIBLE_USE_POLICY.md)

---

## About

**Kurukan Publishing** · Yaoundé, Cameroun
**Transparency Africa** · [www.transparencyafrica.org](https://www.transparencyafrica.org)

Contact: a.salouo@transparencyafrica.org

---

*LINGUA PATRIA is a nominee for Digital Public Good status — [digitalpublicgoods.net](https://digitalpublicgoods.net)*
