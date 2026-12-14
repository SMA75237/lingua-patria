# LINGUA PATRIA — Open Subset v1.0
### A Multilingual Parallel Corpus on African Constitutional Governance & Anti-Corruption

[![License: CC BY 4.0](https://img.shields.io/badge/License%20(corpus)-CC%20BY%204.0-lightgreen.svg)](https://creativecommons.org/licenses/by/4.0/)
[![License: CC0](https://img.shields.io/badge/License%20(metadata)-CC0%201.0-lightblue.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![License: Apache 2.0](https://img.shields.io/badge/License%20(code)-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20578745-blue.svg)](https://doi.org/10.5281/zenodo.20578745)
[![SDG 16](https://img.shields.io/badge/SDG-16%20Peace%20%26%20Justice-red.svg)](https://sdgs.un.org/goals/goal16)
[![SDG 10](https://img.shields.io/badge/SDG-10%20Reduced%20Inequalities-violet.svg)](https://sdgs.un.org/goals/goal10)
[![SDG 4](https://img.shields.io/badge/SDG-4%20Quality%20Education-green.svg)](https://sdgs.un.org/goals/goal4)
[![DPG Nominee](https://img.shields.io/badge/Digital%20Public%20Good-Nominee-orange.svg)](https://digitalpublicgoods.net)

---

## Overview

**LINGUA PATRIA** is a trilingually aligned parallel corpus covering African
constitutional governance, anti-corruption, and patrimonial sovereignty. This
**Open Subset v1.0** contains **77 segments** (~21,000 words per language) in
**English, French, and Portuguese**, extracted from *The Patrimonial Revolution:
Public Goods & Africa's Third Independence* (Armand Salouo, 2026).

This dataset is the open-data foundation for **GOVBENCH AFRICA**, a multilingual
NLP evaluation benchmark assessing language model performance on African
governance tasks in Twi/Akan, Wolof, and Lingala (v2.0, in development).

> **This is the DPG-nominated artefact.** The full 80,000-word LINGUA PATRIA
> corpus (CC BY-NC 4.0) is maintained separately by Kurukan Publishing. This
> open subset is independently licensed under CC BY 4.0 and constitutes the
> complete, self-contained Digital Public Good.

---

## Dataset at a Glance

| Field | Value |
|---|---|
| **Languages** | English (EN), French (FR), Portuguese (PT) |
| **Target languages (v2.0)** | Twi/Akan, Wolof, Lingala *(in development)* |
| **Segments** | 77 aligned parallel segments |
| **Words (EN)** | ~21,450 |
| **Words (FR)** | ~21,072 |
| **Words (PT)** | ~20,072 |
| **Domain** | Constitutional governance, anti-corruption, public sovereignty |
| **Format** | CSV (UTF-8), JSON-L *(coming)* |
| **License (corpus)** | CC BY 4.0 |
| **License (metadata/schemas)** | CC0 1.0 |
| **License (evaluation code)** | Apache 2.0 |
| **Version** | 1.0 — June 2026 |
| **Publisher** | Kurukan Publishing (Yaoundé, Cameroon) |
| **Governance co-signatory** | Transparency Africa (Paris, France) |

---

## Thematic Coverage

The corpus is organized into four thematic categories aligned with African
governance research and NLP benchmark design:

| Category | Theme | Words (EN) | % |
|---|---|---|---|
| **A** | Institutional Governance & Sovereignty | 5,988 | 28% |
| **B** | Anti-Corruption & Transparency | 6,539 | 30% |
| **C** | Constitutional & Legislative Texts | 4,113 | 19% |
| **D** | Independence, Development & Geopolitics | 4,810 | 22% |

### Chapters covered

- General Introduction — Patrimonial Sovereignty framework
- Chapter 1 — Colonial Roots of Corruption in Africa
- Chapter 2 — 60 Years of Postcolonial Legacy
- Chapter 3 — Anti-corruption: The Thwarted Promise
- Chapter 4 — The Great Methodological Impasse
- Chapter 5 — A New Paradigm of Public Sovereignty
- Chapter 6 — Constitutionalizing Public Goods (The Patrimonial Shield)
- Chapter 7 — New State, New Citizenship & New Humanism
- Chapter 8 — Africa's Third Independence
- Conclusion — Breaking Free from Paradoxes

### Document types

| Type | Words (EN) | Description |
|---|---|---|
| Analytical | 14,114 | Governance analysis, policy arguments, theoretical frameworks |
| Legislative | 6,153 | Constitutional provisions, legislative mechanisms, legal proposals |
| Jurisprudence | 1,183 | Court references, legal precedents, regulatory decisions |

---

## Data Structure

Each row in the CSV represents one aligned parallel segment:

```
seg_id        — Unique segment identifier (LP-001 to LP-077)
page          — Source page number (aligned across EN/FR/PT)
chapter       — Chapter name
category      — Thematic category (A / B / C / D)
subcat        — Sub-category code (A1–A5, B1–B5, C1–C4, D1–D4)
zone          — Geographic reference (PAN = Pan-African)
doc_type      — Segment type (analytical / legislative / jurisprudence)
score         — Quality score (4–8, based on terminological density,
                semantic autonomy, and translatability)
words_en      — Word count (English)
words_fr      — Word count (French)
words_pt      — Word count (Portuguese)
text_en       — Segment text in English
text_fr       — Segment text in French
text_pt       — Segment text in Portuguese
text_twi      — Twi/Akan translation [empty — v2.0]
text_wol      — Wolof translation [empty — v2.0]
text_lin      — Lingala translation [empty — v2.0]
license       — License applied to this segment (CC BY 4.0)
source_title  — Full bibliographic reference
```

### Quality scoring

Each segment was scored on three criteria (1–3 each, total 3–9):

1. **Terminological density** — richness of governance/anti-corruption terminology
2. **Semantic autonomy** — comprehensibility without adjacent segments
3. **Translatability** — suitability for translation into low-resource African languages

Score distribution in this subset: 4(×1) · 5(×10) · 6(×28) · 7(×23) · 8(×15).
Median score: 6. No segment below 4 included.

---

## Intended Uses

✅ **Appropriate uses:**
- Research on African governance, anti-corruption policy, and constitutional law
- NLP model evaluation and benchmarking in African languages
- Cross-lingual alignment and transfer learning for low-resource languages
- Civic education materials and policy literacy tools
- Open data for SDG 16 (Peace, Justice & Strong Institutions) research

❌ **Prohibited uses** (see [Responsible Use Policy](./RESPONSIBLE_USE_POLICY.md)):
- Surveillance, political targeting, or repression of activists or dissidents
- Discriminatory profiling of individuals or communities
- Manipulation of governance benchmarks to misrepresent institutional performance
- Any use that undermines democratic processes or human rights in Africa

---

## Alignment with the Sustainable Development Goals

| SDG | Relevance |
|---|---|
| **SDG 16** — Peace, Justice & Strong Institutions | Core alignment: anti-corruption, constitutional governance, rule of law, transparent institutions |
| **SDG 10** — Reduced Inequalities | Linguistic equity: making governance knowledge accessible in African languages |
| **SDG 4** — Quality Education | Civic literacy: enabling education on constitutional rights and public accountability |

---

## FAIR Principles

This dataset is designed to be **Findable, Accessible, Interoperable, and Reusable**:

- **Findable** — Persistent identifiers (Zenodo DOI + HuggingFace dataset ID + GitHub);
  structured metadata in Dublin Core and Croissant formats
- **Accessible** — Freely downloadable in CSV; mirrored on HuggingFace Datasets
  ([huggingface.co/datasets/kurukanpublishing/lingua-patria](https://huggingface.co/datasets/kurukanpublishing/lingua-patria)),
  Zenodo ([doi.org/10.5281/zenodo.20578745](https://doi.org/10.5281/zenodo.20578745)),
  and GitHub ([github.com/SMA75237/lingua-patria](https://github.com/SMA75237/lingua-patria));
  no registration required for the open subset
- **Interoperable** — UTF-8 encoding; standard CSV format; segment IDs compatible
  with future JSON-L and Croissant metadata releases
- **Reusable** — CC BY 4.0 license; full provenance documented; quality scores
  and selection methodology published

---

## Provenance & Methodology

**Source work:** *The Patrimonial Revolution: Public Goods & Africa's Third
Independence* — Armand Salouo (Kurukan Publishing, 2026). Available in English
(173 pp.), French (181 pp.), and Portuguese (156 pp.).

**Selection methodology:**
1. Full-text extraction from PDF sources using pdfplumber
2. Page-level segmentation (avg. 276 words/segment) preserving paragraph structure
3. Three-criterion quality scoring (terminological density, semantic autonomy,
   translatability)
4. Quota-based selection across four thematic categories to ensure representativeness
5. Manual verification of page-level alignment across EN/FR/PT versions
6. Exclusion of footnote-heavy pages (>3 footnote references per page)

**Related working papers (Zenodo, open access):** The source work is supported by
10 peer-reviewed working papers published on Zenodo covering the theoretical
foundations of the Patrimonial Revolution — colonial roots of corruption, the
Patrimonial Shield, anti-corruption methodology, and Africa's Third Independence.
Full list: [zenodo.org/search?q=creators.name%3A%22Salouo%2C+Armand%22](https://zenodo.org/search?q=creators.name%3A%22Salouo%2C+Armand%22&sort=bestmatch)

**IP rights:** Kurukan Publishing (PoBox 16512, Yaoundé, Cameroon) holds
full intellectual property rights over the source texts and grants the license
terms stated above.

---

## Roadmap

### v1.0 — June 2026 (current)
- 77 segments aligned in EN / FR / PT
- Thematic categorization and quality scoring
- Responsible Use Policy published

### v2.0 — Target: Q4 2026
- Translation into **Twi/Akan** (Ghana / Côte d'Ivoire)
- Translation into **Wolof** (Senegal / Gambia / Mauritania)
- Translation into **Lingala** (DRC / Republic of Congo)
- GOVBENCH AFRICA evaluation benchmark tasks (v1.0)
- JSON-L and Croissant metadata formats

### v3.0 — Target: 2027
- Extension to lusophone African languages:
  **Umbundu, Kimbundu** (Angola), **Makhuwa** (Mozambique)
- Full GOVBENCH AFRICA benchmark suite with human evaluation

---

## Governance & Responsible Use

This dataset is governed jointly by:

- **Kurukan Publishing** (IP holder, technical author) — Yaoundé, Cameroon
- **Transparency Africa** (governance co-signatory) — Paris, France (loi 1901)

A full **Responsible Use Policy** covering data privacy, prohibited uses, risk
assessment, access governance, and complaints mechanism is available at:
[RESPONSIBLE_USE_POLICY.md](./RESPONSIBLE_USE_POLICY.md)

To report a concern or request access clarification:
**info@transparencyafrica.org**

---

## Citation

If you use LINGUA PATRIA in your research, please cite:

```bibtex
@dataset{salouo2026linguapatria,
  author       = {Salouo, Armand},
  title        = {LINGUA PATRIA: Open Subset v1.0 — A Multilingual Parallel
                  Corpus on African Constitutional Governance and Anti-Corruption},
  year         = {2026},
  publisher    = {Kurukan Publishing},
  address      = {PoBox 16512, Yaoundé, Cameroon},
  version      = {1.0},
  license      = {CC BY 4.0},
  doi          = {10.5281/zenodo.20578745},
  url          = {https://doi.org/10.5281/zenodo.20578745},
  note         = {DPG Nominee — Digital Public Goods Alliance}
}
```

---

## Related Resources

- **GOVBENCH AFRICA** — Benchmark suite (in development): evaluation tasks
  for African language models on constitutional governance
- **The Patrimonial Revolution** (full text, CC BY-NC 4.0) — Available via
  Kurukan Publishing
- **Transparency Africa** — Institutional governance co-signatory:
  [www.transparencyafrica.org](http://www.transparencyafrica.org)
- **ORCID** — Principal author: [orcid.org/0009-0000-5155-5856](https://orcid.org/0009-0000-5155-5856)
- **Zenodo** — 10 working papers publiés (corpus théorique complet) :
  [zenodo.org/search?q=creators.name%3A%22Salouo%2C+Armand%22](https://zenodo.org/search?q=creators.name%3A%22Salouo%2C+Armand%22&sort=bestmatch)
- **GitHub** — Source code & dataset files:
  [github.com/SMA75237/lingua-patria](https://github.com/SMA75237/lingua-patria)
- **Zenodo DOI (ce dataset)** — [doi.org/10.5281/zenodo.20578745](https://doi.org/10.5281/zenodo.20578745)
- **SSRN** — Working papers: [ssrn.com/author=9520572](https://ssrn.com/author=9520572)

---

## Licenses

| Component | License |
|---|---|
| Corpus text (EN/FR/PT) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Metadata, schemas, annotation files | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Evaluation scripts & benchmark code | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

> The full 80,000-word LINGUA PATRIA corpus is available separately under
> CC BY-NC 4.0. Only this open subset (77 segments, ~21,000 words per language)
> is covered by CC BY 4.0 and constitutes the nominated Digital Public Good.

---

*Published by Kurukan Publishing · Yaoundé, Cameroon · June 2026*
*Governance: Transparency Africa · Paris, France*
