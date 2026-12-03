# Stage 1 (Explore): Data Contract, Literature Search, Mode Extraction Matrices, and Gap Mapping

## 1. Shared Explore Data Contract (`Search` / `Folder` / `Hybrid`)

### 1.1 Input Modes & Deduplication
- **Search**: Acquire papers via **Paper Search MCP** ([`openags/paper-search-mcp`](https://github.com/openags/paper-search-mcp)) using `search_papers` or targeted source connectors (`search_openalex`, `search_semantic`, `search_crossref`, `search_doaj`, `search_pubmed`, `search_europepmc`, `search_arxiv`, `search_core`, `search_dblp`). Verify DOIs with `get_crossref_paper_by_doi`, expand via `get_referenced_papers` / `get_citing_papers` when needed, and retrieve OA PDFs with `download_with_fallback`. Lock retained papers and attached PDFs into **Zotero MCP** (`zotero_add_item`, `zotero_attach_file`, `zotero_set_item_collections`), then read local PDFs via **AnyMD MCP** (`anymd:outline` + `anymd:read`). Collect ~1.5x target count, score title/abstract relevance `0–10`, retain `>= 7/10`.
- **Folder / Zotero**: Recursively scan local `.pdf`, Office, and `.tex` files, or load a Zotero collection via **Zotero MCP** (`zotero_get_collections` → `zotero_get_collection_items(detail="summary")` → `zotero_get_attachment_path` and optional `zotero_get_annotations`). Read PDFs and Office documents via **AnyMD MCP** ([`SylphxAI/anymd`](https://github.com/SylphxAI/anymd): `outline`, `read`, `search`, `inspect`), cross-checking page 1 (`pages: "1"`) against Zotero metadata; read `.tex` files directly.
- **Hybrid**: Merge Paper Search MCP, Zotero MCP, and local folder pools; local full text read via **AnyMD MCP** supersedes abstract-only metadata. Deduplicate by `Citation Key` (when locked in Zotero), then normalized DOI, then normalized title; log duplicate removals in `candidate_papers.md`.

### 1.2 Master Dataset Schema (`papers.json`)
`papers.json` is the single source of truth for `literature_matrix.md` and all bibliography exports:

```json
{
  "meta": {
    "synthesis_mode": "Scoping Review",
    "input_mode": "Search",
    "rq_framework": "PCC",
    "reporting_standard": "PRISMA-ScR",
    "topic": "...",
    "queries": ["..."],
    "date": "YYYY-MM-DD",
    "quartile_filter": "Q1-Q2",
    "counts": {"identified": 45, "deduplicated": 38, "screened": 38, "included": 20}
  },
  "papers": [
    {
      "id": "P01",
      "citation_key": "author2025keyword",
      "zotero_item_key": "ABCD1234",
      "title": "...",
      "authors": ["Surname, Given", "Surname2, Given2"],
      "year": "2025",
      "journal": "...", "volume": "", "issue": "", "pages": "",
      "doi": "10.xxxx/...", "publisher": "...", "url": "",
      "quartile": "Q1", "verification_status": "VERIFIED",
      "evidence_source": "abstract_only | full_text",
      "purpose": "... [AB]",
      "method": "... [M-1]",
      "key_findings": "... [R-2]",
      "limitations": "... [L-1]",
      "gaps": "... [I-3]",
      "theory": "... [I-2]",
      "novelty": "... [C-1]",
      "future_work": "... [F-1]",
      "mode_fields": {}
    }
  ]
}
```

### 1.3 Provenance Markers (Required on Every Factual Extraction Sentence)
- `[AB]` Abstract or metadata only (do not claim full-text methods, subgroup results, or limitations when `evidence_source == "abstract_only"`).
- Full-text section + paragraph markers: `[I-n]` Introduction, `[M-n]` Methods, `[R-n]` Results, `[D-n]` Discussion, `[L-n]` Limitations, `[C-n]` Conclusion, `[F-n]` Future Work.
- Unavailable fields in a source must be rendered as `—` (never inferred or fabricated).

---

## 2. Literature Search & Scopus Quartile Triage

### 2.1 Mode-Calibrated Query Construction
Derive Boolean search strings (`AND` / `OR`) directly from the locked Gate 0 framework:
- **SLR (`PICO`/`SPIDER`)**: `(Population terms) AND (Intervention/Exposure terms) AND (Outcome/Design terms)`
- **Scoping (`PCC`)**: `(Participant terms) AND (Concept/Phenomenon terms) AND (Context/Setting terms)`
- **Meta-Ethnography (`PICo`/`SPIDER`)**: `(Phenomenon/Experience terms) AND (Context terms) AND ("qualitative" OR "phenomenolog*" OR "ethnograph*" OR "grounded theory" OR "interview*")`
- **Narrative (`5W+1H`/`CIMO`)**: `(Core Topic terms) AND ("debate" OR "framework" OR "paradigm" OR "controvers*" OR "review")`
- **Integrative**: `(Concept terms) AND ("empirical" OR "qualitative" OR "quantitative" OR "mixed method*")`
- **Critical**: `(Concept terms) AND ("critique" OR "limitation*" OR "methodological" OR "bias" OR "validity")`

### 2.2 Paper Search MCP Tools (Primary Acquisition Layer — Required for Search & Hybrid)
Use **[Paper Search MCP](https://github.com/openags/paper-search-mcp)** (`paper-search` MCP server) as the primary search, verification, and retrieval interface:
- **Unified multi-source search & deduplication**: `search_papers(query, ...)`
- **Source-specific connectors**:
  - Broad scholarly metadata: `search_openalex`, `search_semantic`, `search_crossref`, `search_doaj`, `search_dblp`, `search_acm`
  - Biomedical & life sciences: `search_pubmed`, `search_europepmc`, `search_pmc`, `search_biorxiv`, `search_medrxiv`
  - Preprints & open repositories: `search_arxiv`, `search_core`, `search_openaire`, `search_zenodo`, `search_hal`, `search_openreview`, `search_iacr`, `search_ssrn`
- **DOI verification & OA lookup**: `get_crossref_paper_by_doi(doi)` (required to verify bibliographic metadata), `search_unpaywall` (when `PAPER_SEARCH_MCP_UNPAYWALL_EMAIL` is set)
- **Citation snowballing**: `get_referenced_papers` (backward) and `get_citing_papers` (forward)
- **Reference locking (`zotero`) & local document parsing (`anymd`)**: store verified items and OA PDFs in a Zotero collection (`zotero_add_item`, `zotero_attach_file`, `zotero_get_attachment_path`), then parse PDFs with **[AnyMD MCP](https://github.com/SylphxAI/anymd)** (`anymd:outline` to map section headings, `anymd:read` with `pages: "1"` to cross-check metadata and `max_tokens`/`cursor` for clean Markdown with `<!-- page N -->` anchors, `anymd:search` for cross-PDF verification, and `anymd:inspect` for scanned/image pages).

> **CLI-Only Requirement**: **Paper Search MCP** (`paper-search`), **Zotero Desktop + Zotero MCP** (`zotero`), and **AnyMD MCP** (`anymd`) are all mandatory prerequisites. This skill runs exclusively on AI Agent CLI hosts that support local stdio MCP servers; web/mobile/desktop chat apps without local MCP support are not supported.

### 2.3 Scopus Quartile Verification (`Q1`–`Q4`)
- Quartile refers specifically to **Scopus CiteScore / SCImago Journal Rank (SJR)** (`Q1`, `Q2`, `Q3`, `Q4`), not local national tiers.
- Verify journal ISSN/title against SJR/Scopus data or OpenAlex venue metrics. If exact quartile cannot be verified online, tag as `Q? [UNVERIFIED]` (or `Preprint / Non-Scopus` for arXiv/working papers) and report a Quartile Triage Summary (`Q1: n, Q2: n, Q3: n, Q4: n, Unverified: n`).

---

## 3. Shared + Mode-Specific Extraction Matrices (`literature_matrix.md`)

Every mode extracts the **12 Shared Paper Review Columns** (`No`, `Title & Authors`, `Journal & Quartile`, `Year`, `Purpose`, `Method (Variables/Samples)`, `Key Findings`, `Limitations`, `Gaps`, `Theory Used`, `Novelty/Contribution`, `Future Studies`, `DOI & Publisher`) **plus** the mode-specific columns stored in `mode_fields`:

| Synthesis Mode | Additional Mode-Specific Columns in `literature_matrix.md` |
|---|---|
| **1. SLR** | `Study Design & Setting` · `Intervention / Comparator` · `Outcome Measures & Effect Estimates` · `Risk of Bias / Quality Rating` |
| **2. Scoping Review (PCC)** | `Population (P)` · `Core Concept & Definition (C)` · `Context / Geographic & Institutional Setting (C)` · `Evidence Type` · `Mapped Theme Cluster` |
| **3. Meta-Ethnography** | `Qualitative Methodology & Paradigm` · `1st-Order Constructs (Direct Participant Quotes + Page)` · `2nd-Order Constructs (Author Themes & Metaphors)` · `Translation Role (Index / Reciprocal / Refutational)` |
| **4. Narrative Review** | `Argument Camp / School of Thought` · `Core Thesis / Claim` · `Primary Evidence Relied Upon` · `Counter-Arguments Addressed` · `Conceptual Era / Milestone` |
| **5. Integrative Review** | `Paradigm (Qual / Quant / Mixed)` · `Subgroup Classification` · `Quant Variables & Statistical Results` · `Qual Themes & Interpretations` · `Rigor Score (1–2 / MMAT)` |
| **6. Critical Review** | `Epistemological Assumptions` · `Sampling & Design Flaws` · `Measurement & Validity Critique` · `Systemic Biases / Blind Spots` · `Credibility Tier (High / Moderate / Low)` |

---

## 4. Research Gap Mapping & Positioning Map (`gap_matrix.md`, `research_map.md`)

### 4.1 Four Valid Gap Taxonomies
Every gap in `gap_matrix.md` must cite **>= 3 included papers** and classify into one or more of:
1. **Theoretical / Conceptual Gap**: Existing theories fail to explain mechanism X, or competing frameworks remain unreconciled.
2. **Methodological Gap**: Prior studies rely overwhelmingly on a single design (e.g., cross-sectional self-report) with documented validity limits.
3. **Contextual / Population Gap**: Evidence is reconsistented to specific geographies, institutions, or demographics where structural moderators differ.
4. **Empirical Inconsistency / Contradiction Gap**: Studies report conflicting effects (`Paper A, B` show positive effect; `Paper C, D` show null/negative effect) without a moderating explanation.

### 4.2 Anti-Pseudo-Gap Rules
- Never claim `"No study has ever examined X"` without documenting the systematic database queries that returned zero results and explaining *why* the absence matters theoretically or practically.
- Reject trivial gaps ("combining variable A and B for the first time without theoretical rationale").

### 4.3 Four-Quadrant Research Positioning Map (`research_map.md`)
Plot the literature along two orthogonal axes relevant to the review (e.g., *Axis X: Methodological Rigor / Scope [Descriptive -> Causal/Interpretive]*; *Axis Y: Conceptual Integration [Isolated Variable -> Multi-Level System]*), placing existing study clusters in Quadrants I–III and positioning the current manuscript in the target frontier quadrant.
