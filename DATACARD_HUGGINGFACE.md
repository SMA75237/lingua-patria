---
# HuggingFace Dataset Card Metadata (YAML frontmatter)
# Paste this file as README.md in your HuggingFace dataset repository

language:
  - en
  - fr
  - pt

language_details:
  - English (en) — source language, ~21,450 words
  - French (fr) — parallel translation, ~21,072 words
  - Portuguese (pt) — parallel translation, ~20,072 words

license: cc-by-4.0

license_details: |
  Corpus text (EN/FR/PT): CC BY 4.0
  Metadata and annotation schemas: CC0 1.0
  Evaluation scripts and benchmark code: Apache 2.0
  Note: This open subset (77 segments) is independently licensed under CC BY 4.0.
  The full 80,000-word LINGUA PATRIA corpus is available separately under CC BY-NC 4.0
  and is NOT part of this dataset or its DPG nomination.

pretty_name: LINGUA PATRIA — Open Subset v1.0

size_categories:
  - 10K<n<100K

source_datasets:
  - original

task_categories:
  - text-generation
  - translation
  - text-classification
  - question-answering
  - summarization

task_ids:
  - machine-translation
  - multi-class-classification
  - extractive-qa

multilinguality:
  - multilingual
  - translation

paperswithcode_id: null

configs:
  - config_name: default
    data_files:
      - split: train
        path: LINGUA_PATRIA_open_subset_v1.csv

tags:
  - africa
  - governance
  - anti-corruption
  - constitutional-law
  - nlp
  - parallel-corpus
  - low-resource-languages
  - sdg16
  - digital-public-good
  - kurukan-publishing
  - govbench-africa
  - patrimonial-revolution

annotations_creators:
  - expert-generated

language_creators:
  - expert-generated

---

# Dataset Card — LINGUA PATRIA Open Subset v1.0

## Dataset Summary

**LINGUA PATRIA** is a trilingually aligned parallel corpus on African
constitutional governance, anti-corruption, and patrimonial sovereignty.
This open subset contains **77 page-level segments** (~21,000 words per language)
in **English, French, and Portuguese**, drawn from *The Patrimonial Revolution:
Public Goods & Africa's Third Independence* (Armand Salouo, Kurukan Publishing, 2026).

The dataset serves as the open-data foundation for **GOVBENCH AFRICA** — a
multilingual NLP evaluation benchmark for African language models on governance
tasks (Twi/Akan, Wolof, Lingala — translations in development, target v2.0).

This dataset is a **Digital Public Goods Alliance (DPGA) nominee**.

---

## Supported Tasks and Leaderboards

| Task | Description |
|---|---|
| **Machine Translation** | EN↔FR, EN↔PT, FR↔PT parallel alignment; future EN/FR/PT → Twi/Akan, Wolof, Lingala |
| **Text Classification** | Thematic category (A/B/C/D), document type (analytical / legislative / jurisprudence) |
| **Extractive QA** | Governance and anti-corruption knowledge extraction |
| **Cross-lingual Transfer** | Low-resource African language NLP benchmarking (GOVBENCH AFRICA v2.0) |
| **Summarization** | Governance concept summarization across languages |

---

## Languages

| Code | Language | Words | Role |
|---|---|---|---|
| `en` | English | ~21,450 | Source / parallel |
| `fr` | French | ~21,072 | Parallel translation |
| `pt` | Portuguese | ~20,072 | Parallel translation |
| `ak` | Twi/Akan | — | **Planned v2.0** (Ghana / Côte d'Ivoire) |
| `wo` | Wolof | — | **Planned v2.0** (Senegal / Gambia) |
| `ln` | Lingala | — | **Planned v2.0** (DRC / Republic of Congo) |

All source texts are professionally authored in EN/FR/PT. Pages are aligned 1:1
across the three language versions of the source work.

---

## Dataset Structure

### Data Fields

| Field | Type | Description |
|---|---|---|
| `seg_id` | string | Unique segment ID (LP-001 to LP-077) |
| `page` | int | Source page number (aligned across EN/FR/PT) |
| `chapter` | string | Chapter name (10 chapters + introduction/conclusion) |
| `category` | string | Thematic category — A / B / C / D |
| `subcat` | string | Sub-category code (A1–A5, B1–B5, C1–C4, D1–D4) |
| `zone` | string | Geographic reference (PAN = Pan-African) |
| `doc_type` | string | Text type: `analytical` / `legislative` / `jurisprudence` |
| `score` | int | Quality score 4–8 (terminological density + semantic autonomy + translatability) |
| `words_en` | int | Word count (English) |
| `words_fr` | int | Word count (French) |
| `words_pt` | int | Word count (Portuguese) |
| `text_en` | string | Segment text — English |
| `text_fr` | string | Segment text — French |
| `text_pt` | string | Segment text — Portuguese |
| `text_twi` | string | Twi/Akan translation — **empty in v1.0** |
| `text_wol` | string | Wolof translation — **empty in v1.0** |
| `text_lin` | string | Lingala translation — **empty in v1.0** |
| `license` | string | License applied to this segment (CC BY 4.0) |
| `source_title` | string | Full bibliographic reference |

### Thematic Categories

| Code | Category | Words (EN) | % |
|---|---|---|---|
| A | Institutional Governance & Sovereignty | 5,988 | 28% |
| B | Anti-Corruption & Transparency | 6,539 | 30% |
| C | Constitutional & Legislative Texts | 4,113 | 19% |
| D | Independence, Development & Geopolitics | 4,810 | 22% |

### Document Types

| Type | Words (EN) | Description |
|---|---|---|
| `analytical` | 14,114 | Policy analysis, theoretical frameworks, governance arguments |
| `legislative` | 6,153 | Constitutional provisions, legal mechanisms, legislative proposals |
| `jurisprudence` | 1,183 | Court references, legal precedents, regulatory decisions |

---

## Dataset Creation

### Source Data

**Primary source:** *The Patrimonial Revolution: Public Goods & Africa's Third
Independence* — Armand Salouo (Kurukan Publishing, Yaoundé, 2026).

| Version | Pages | Format |
|---|---|---|
| English | 173 | PDF / Word / ePub |
| French | 181 | PDF / Word / ePub |
| Portuguese | 156 | PDF / Word / ePub |

**IP Rights:** Kurukan Publishing (PoBox 16512, Yaoundé, Cameroon) holds
full intellectual property rights. License granted: CC BY 4.0 for this open subset.

**Supporting academic corpus (Zenodo, open access):** 10 working papers covering
the theoretical foundations of the Patrimonial Revolution, published February 2026:
colonial roots of corruption, the Patrimonial Shield, methodological impasse,
Africa's Third Independence. Available at:
[zenodo.org/search?q=creators.name%3A%22Salouo%2C+Armand%22](https://zenodo.org/search?q=creators.name%3A%22Salouo%2C+Armand%22&sort=bestmatch)

### Curation Rationale

The subset was curated to maximize representativeness across governance themes
while ensuring segment-level quality for NLP benchmark use. Selection methodology:

1. Full-text extraction from PDF (pdfplumber)
2. Page-level segmentation (~276 words/segment average)
3. Three-criterion quality scoring per segment
4. Quota-based selection across four thematic categories
5. Manual verification of 1:1 page alignment across EN/FR/PT
6. Exclusion of footnote-heavy pages (>3 citation markers per page)

### Quality Scoring

Each segment was scored on three criteria (1–3 per criterion, total 3–9):

- **Terminological density** — concentration of governance/anti-corruption terms
- **Semantic autonomy** — comprehensibility without surrounding context
- **Translatability** — suitability for rendering into low-resource African languages

Score distribution: 4(×1) · 5(×10) · 6(×28) · 7(×23) · 8(×15). No segment below 4.

### Annotation Process

Segments are annotated by the publisher (Kurukan Publishing) with:
- Thematic category and sub-category
- Document type classification
- Quality score
- Geographic zone reference

No crowdsourced or automated annotation was used for v1.0 labels.

### Personal Data

This dataset contains **no personal data**. All content consists of governance
analysis, constitutional text proposals, and policy arguments derived from
published academic and policy literature. No individuals are identified,
profiled, or targeted.

---

## Considerations for Using the Data

### Social Impact

LINGUA PATRIA addresses a critical gap: the near-total absence of high-quality,
open, legally cleared governance corpora in African languages. It directly
supports:

- African language NLP research and model development
- Civic education on constitutional rights and anti-corruption
- Cross-lingual transfer learning for Twi/Akan, Wolof, and Lingala (v2.0)
- SDG 16 research on governance quality in Sub-Saharan Africa

### Discussion of Biases

- **Geographic bias:** All content is from a single-author Pan-African perspective.
  The author (Armand Salouo) is Cameroonian; the framework reflects primarily
  francophone and central African governance contexts.
- **Thematic bias:** Anti-corruption and patrimonial sovereignty are foregrounded;
  other governance dimensions (electoral systems, federalism) are underrepresented.
- **Language bias:** v1.0 covers only EN/FR/PT. African language versions (v2.0)
  will be translations, not original-language governance texts.

Users should account for these biases in benchmark design and model evaluation.

### Other Known Limitations

- Page-level segmentation may split arguments across consecutive segments
- Some segments begin mid-sentence due to page breaks in the source PDF
- Portuguese version (156 pp.) is shorter than EN (173 pp.) and FR (181 pp.);
  minor content divergences may exist at chapter boundaries

---

## Licensing

| Component | License | URL |
|---|---|---|
| Corpus text (EN/FR/PT) | CC BY 4.0 | https://creativecommons.org/licenses/by/4.0/ |
| Metadata and schemas | CC0 1.0 | https://creativecommons.org/publicdomain/zero/1.0/ |
| Evaluation code (future) | Apache 2.0 | https://www.apache.org/licenses/LICENSE-2.0 |

> **Important:** This open subset (CC BY 4.0) is independent from the full
> 80,000-word LINGUA PATRIA corpus (CC BY-NC 4.0). Only this subset constitutes
> the nominated Digital Public Good.

---

## Citation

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

## Dataset Card Contact

**Publisher:** Kurukan Publishing · PoBox 16512, Yaoundé, Cameroon
**Governance co-signatory:** Transparency Africa · Paris, France
**Contact:** editor@cmpublishing.online
**Governance & responsible use:** [RESPONSIBLE_USE_POLICY.md](./RESPONSIBLE_USE_POLICY.md)
**Author ORCID:** [0009-0000-5155-5856](https://orcid.org/0009-0000-5155-5856)
**GitHub:** [github.com/SMA75237/lingua-patria](https://github.com/SMA75237/lingua-patria)
**Zenodo DOI:** [10.5281/zenodo.20578745](https://doi.org/10.5281/zenodo.20578745)
**Zenodo (10 working papers):** [zenodo.org/search?q=creators.name%3A%22Salouo%2C+Armand%22](https://zenodo.org/search?q=creators.name%3A%22Salouo%2C+Armand%22&sort=bestmatch)
**SSRN:** [ssrn.com/author=9520572](https://ssrn.com/author=9520572)
**Website:** [www.transparencyafrica.org](http://www.transparencyafrica.org)

---

## Example Data

```python
from datasets import load_dataset

ds = load_dataset("kurukanpublishing/lingua-patria")

# Access a segment
example = ds['train'][0]
print(example['seg_id'])    # LP-001
print(example['chapter'])   # General Introduction
print(example['category'])  # B
print(example['score'])     # 7
print(example['text_en'])   # A disruptive approach to the Third African...
print(example['text_fr'])   # Une approche disruptive de la Troisième...
print(example['text_pt'])   # Uma abordagem disruptiva da terceira...

# Filter by category
cat_b = ds['train'].filter(lambda x: x['category'] == 'B')
print(f"Anti-corruption segments: {len(cat_b)}")

# Filter high-quality segments only
high_quality = ds['train'].filter(lambda x: x['score'] >= 7)
print(f"High-quality segments (score ≥7): {len(high_quality)}")
```

### Sample Row

| Field | Value |
|---|---|
| seg_id | LP-002 |
| chapter | General Introduction |
| category | B |
| doc_type | legislative |
| score | 8 |
| words_en | 302 |
| text_en | *What we mean by this term is a nation's capacity to control, protect, and enhance the common good — that is, all the material, institutional, and symbolic resources that underpin its historical continuity and collective future...* |
| text_fr | *que nous entendons par ce terme, c'est la capacité d'une nation à maîtriser, protéger et valoriser le bien commun, c'est-à-dire l'ensemble des ressources matérielles, institutionnelles et symboliques qui sous-tendent sa continuité historique...* |
| text_pt | *também no controlo do seu património público. Por outras palavras, a capacidade de África de estabelecer uma relação lúcida, responsável e inviolável com o seu próprio bem comum...* |
| text_twi | *(v2.0 — in development)* |
| text_wol | *(v2.0 — in development)* |
| text_lin | *(v2.0 — in development)* |

---

*LINGUA PATRIA Open Subset v1.0 — Kurukan Publishing · June 2026*
*Nominated Digital Public Good — Digital Public Goods Alliance*
