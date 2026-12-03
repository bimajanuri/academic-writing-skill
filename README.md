# Academic Writing Skill

**Academic writing and literature-synthesis support for AI agents**, including Claude Code, OpenCode,
and other Agent Skills-compatible hosts. The skill covers the full path from literature discovery to
final format conversion. Manuscripts are produced in **English (US) academic style**, while research
input may be provided in **Bahasa Indonesia or English**.

The skill uses a **modular, multi-method pipeline** with seven stages and a human review gate at
each stage. Its **Method Selection Router** chooses the appropriate qualitative or quantitative
synthesis protocol for the task.

## Key Features

- **Method Selection Router — 6 synthesis modes**: SLR (PRISMA 2020), Scoping Review (PRISMA-ScR/PCC/JBI), Meta-Ethnography (eMERGe + Noblit & Hare), Narrative Review (SANRA), Integrative Review (Whittemore & Knafl), Critical Review (appraisal lenses)
- **7-stage pipeline with quality gates**: `Explore → Plan → Write → Cite → Revise → Validate → Output`
- **Dedicated qualitative synthesis engines**:
  - **Reciprocal Translation Engine** — 1st/2nd/3rd order constructs, reciprocal vs refutational vs line-of-argument (meta-ethnography)
  - **Conceptual Mapping Engine** — concept taxonomy, geographic/timeline/methodological distribution, research gaps (scoping)
  - **Academic Debate Engine** — pro/con clusters + timeline of idea development (narrative)
- **Shared Paper Review extraction contract**: Title & Authors, Journal, Year, Purpose, Method, Key Findings, Limitations, Gaps, Theory, Novelty, Future Studies, DOI & Publisher, and provenance. Each mode can add its own fields.
- **Per-mode extraction matrix**: SLR, PCC (scoping), 1st/2nd constructs (meta-ethnography), argument positions (narrative), qual+quant data (integrative), epistemological/methodological/bias lenses (critical)
- **Literature search** powered by **[Paper Search MCP](https://github.com/openags/paper-search-mcp)** (OpenAlex, Semantic Scholar, Crossref, DOAJ, PubMed, Europe PMC, arXiv, CORE, dblp, Zenodo, HAL, OpenReview, plus DOI verification, citation snowballing, and OA full-text retrieval)
- **Reference vault & citation management** powered by **[Zotero](https://www.zotero.org/) + [Zotero MCP](https://pypi.org/project/zotero-mcp-server/)** (collections, local PDF attachments, Better BibTeX citation keys, annotations, and bibliography exports)
- **Fast local PDF/document reading** powered by **[AnyMD MCP](https://github.com/SylphxAI/anymd)** (`outline`, `read`, `search`, `inspect`) — preserves two-column reading order, tables, and `<!-- page N -->` citation anchors for provenance tracking
- **Scopus Quartile filter** (Q1–Q4)
- **Gap Analysis (Gap Matrix)** — 4 gap types + anti pseudo-gap + Research Positioning Map + gap-to-contribution conversion
- **Novelty & Contribution Framing** — 5 forms of novelty, verified contribution statement (claim-first, evidence map, anti-overclaim)
- **Journal Targeting & Submission** — journal arena, Journal Positioning Blueprint, anti-predator check, cover letter
- **Reviewer Response & Rejection Handling** — minor/major revision, decision path
- **Auto-validation checklist per mode**: PRISMA 2020 (27), PRISMA-ScR (22), eMERGe (19), SANRA (6), Whittemore & Knafl (17), Critical (10)
- **Optional research frameworks** — RQ frameworks, procedural frameworks, reporting & screening checklists
- **Outline builder** + word allocation + **7-dimension reviewer self-assessment**
- **7 citation styles**: APA 7, MLA 9, Turabian, Vancouver, Harvard, Chicago, + IEEE
- **Humanizer (26 prose refinement patterns)**, **grammar check (English-US)**, **plagiarism check (English-US)**, **layered quality control** (mechanical/semantic/independent peer-review audit gates)
- **Output guardrails** for claims, evidence, citations, DOI metadata, quotations, modality, literal values, terminology, and no-fabrication
- **Paper Review–aligned exploration** with Search/Folder/Hybrid acquisition, `papers.json`, provenance markers, deduplication, and DOI verification
- **Evaluation and regression testing** with an 8-dimension rubric, pairwise comparison, and hard-failure precedence
- **Composable revision patterns** and optional LanguageTool review
- **Output conversion**: Markdown, LaTeX, DOCX (via pandoc)
- **Anti-hallucination**: never fabricate references/data; verify DOI & quartile

## Language policy

- **Skill instructions: written in English** so any Gen AI can use the skill directly.
- **Manuscript output: always English (US) in an academic register** — not optional and not bilingual. Use US spelling (`analyze`, `color`, `center`, `modeling`) throughout.
- **Input research: accepts Bahasa Indonesia OR English** depending on the Gen AI's capability — input content is understood/translated faithfully without changing meaning.
- Grammar check, humanizer, and plagiarism check all run on the **English-US** manuscript.
- Working artifacts (matrices, outlines, and logs) may be written in Indonesian for session efficiency, **except when an artifact becomes part of the final manuscript**. The manuscript and all of its components must be in English-US.

## How It Works (Modular Multi-Method Engine)

```text
GATE 0 (Method Selection) → Lock synthesis mode + reporting standard + RQ framework BEFORE searching
STAGE 1: EXPLORE      → Search/Folder/Hybrid acquisition + dedup/DOI verification + papers.json + provenance matrix per MODE + Quartile filter + Gap Matrix + Research Map
STAGE 2: PLAN         → RQ (mode framework) + outline + reviewer self-assessment (7 dims) + contribution framing + journal targeting
STAGE 3: WRITE        → Section-by-section + claim-evidence map + outputs of mode SYNTHESIS ENGINES (Reciprocal Translation / Conceptual Mapping / Academic Debate)
STAGE 4: CITE         → Citation formatting + bibliography + claim-citation validation + DOI check
STAGE 5: REVISE       → Humanizer + modular patterns + grammar (English-US) + mechanical/semantic/independent peer-review audit gates
STAGE 6: VALIDATE     → Output guardrails + evaluation rubric + claim/evidence/citation regression checks
STAGE 7: OUTPUT       → MD/LaTeX/DOCX conversion + AUTO-VALIDATION checklist per mode + plagiarism + final fit & cover letter
POST-SUBMISSION       → Reviewer response (point-by-point) + rejection decision path + re-target journal
```

Each stage **must pass its quality gate** before the workflow continues and the user confirms the result. **GATE 0** must pass before literature search because the search is calibrated to the selected mode.

## Compatibility and prerequisites

> **AI Agent CLI Only (v2.0+):** Academic Writing v2 requires **Zotero Desktop** and **three local stdio MCP servers** (`paper-search`, `zotero`, and `anymd`) and runs **exclusively on AI Agent CLI hosts**. Web, mobile, and desktop chat apps (such as **Gemini Apps**, **ChatGPT Web/App**, and **Claude.ai**) are **not supported** because they cannot run these local MCP servers.

The skill follows the folder-based Agent Skills convention. Your CLI host must support discovering
`SKILL.md`, reading all supporting modules (`protocols/`, `references/`, `templates/`), and
connecting to local stdio MCP servers. Install the complete `academic-writing/` directory.

| Supported CLI Host | Project location | Global location | Activation/verification |
|---|---|---|---|
| Claude Code | `.claude/skills/academic-writing/` | `~/.claude/skills/academic-writing/` | Ask for a literature review; use `/skills` if available |
| Antigravity CLI | `.agents/skills/academic-writing/` | `~/.gemini/config/skills/academic-writing/` | Start a matching academic-writing task |
| OpenCode | `.opencode/skills/academic-writing/` or `.agents/skills/academic-writing/` | `~/.config/opencode/skills/academic-writing/` | Ensure the `skill` tool is enabled; ask for `academic-writing` |
| Gemini CLI | `.gemini/skills/academic-writing/` or `.agents/skills/academic-writing/` | `~/.gemini/skills/academic-writing/` | Run `/skills`, then request a review |
| GitHub Copilot CLI | `.github/skills/academic-writing/` or `.agents/skills/academic-writing/` | `~/.copilot/skills/academic-writing/` | Run `/skills reload`, then `/skills info academic-writing` |
| Codex CLI & other MCP-capable CLI agents | Host-specific skills directory or `.agents/skills/academic-writing/` | Host-specific | Reload/discover skills, then invoke `academic-writing` |

### Required prerequisites (Zotero + 3 Mandatory MCP Servers)

Install **Zotero Desktop** and register **all three** MCP servers below in your AI Agent CLI host before using this skill:

1. **[Paper Search MCP](https://github.com/openags/paper-search-mcp)** (`paper-search`) — required for Stage 1 online literature acquisition (`search_papers`, `search_openalex`, `search_semantic`, `search_crossref`, `search_doaj`, `search_pubmed`, `search_europepmc`, `search_arxiv`, etc.), DOI verification (`get_crossref_paper_by_doi`), citation snowballing (`get_referenced_papers` / `get_citing_papers`), and OA full-text retrieval (`download_with_fallback`, `extract_sections`).
   - Requires **Python 3.10+** and [`uv`](https://docs.astral.sh/uv/getting-started/installation/).
   - Install persistently via `uv`:
     ```bash
     uv tool install --python 3.12 git+https://github.com/openags/paper-search-mcp.git
     ```
   - *(Optional)* Add free API keys (`PAPER_SEARCH_MCP_UNPAYWALL_EMAIL`, `PAPER_SEARCH_MCP_OPENALEX_API_KEY`, `PAPER_SEARCH_MCP_SEMANTIC_SCHOLAR_API_KEY`, `PAPER_SEARCH_MCP_CORE_API_KEY`) in `~/.config/paper-search-mcp/.env` for higher rate limits and Unpaywall lookup.

2. **[Zotero Desktop](https://www.zotero.org/download/) + [Zotero MCP](https://pypi.org/project/zotero-mcp-server/)** (`zotero`) — required as the single source of truth for your reference library, collections, local PDF attachments, annotations, notes, citation keys, and Stage 4 bibliography verification.
   - **Install Zotero Desktop**:
     - macOS (Homebrew): `brew install --cask zotero`
     - Windows / Linux: download from [zotero.org/download](https://www.zotero.org/download/).
   - **Enable Zotero Local API**: open Zotero → **Settings → Advanced** → check **"Allow other applications on this computer to communicate with Zotero"** (keep Zotero running in the background while using the skill).
   - *(Recommended plugin)* Install **[Better BibTeX for Zotero](https://retorque.re/zotero-better-bibtex/)** so every paper gets a deterministic `Citation Key` for deduplication, in-text citation consistency, and BibTeX/CSL exports.
   - **Install Zotero MCP** persistently via `uv`:
     ```bash
     uv tool install --python 3.12 zotero-mcp-server
     ```

3. **[AnyMD MCP](https://github.com/SylphxAI/anymd)** (`anymd`) — required for fast, layout-accurate local PDF/document reading (`outline`, `read`, `search`, `inspect`), preserving two-column reading order, tables, and `<!-- page N -->` markers for provenance tracking and cross-paper search.
   - Install via Homebrew (macOS/Linux):
     ```bash
     brew install sylphxai/tap/anymd
     ```
   - Or via npm / PyPI / Cargo:
     ```bash
     npm install -g @sylphx/anymd   # or: pip install anymd  /  cargo install anymd
     ```

4. **Register all 3 MCP servers in your CLI host config** (e.g., `~/.gemini/config/mcp_config.json` for Antigravity CLI, `~/.claude.json` for Claude Code, or your CLI host's MCP config):
   ```json
   {
     "mcpServers": {
       "paper-search": {
         "command": "/Users/<your-user>/.local/bin/paper-search-mcp"
       },
       "zotero": {
         "command": "/Users/<your-user>/.local/bin/zotero-mcp",
         "args": ["serve"],
         "env": {
           "ZOTERO_LOCAL": "true"
         }
       },
       "anymd": {
         "command": "/opt/homebrew/bin/anymd",
         "args": ["mcp"]
       }
     }
   }
   ```
   *(If you installed `anymd` via npm instead of Homebrew, use `"command": "npx", "args": ["-y", "@sylphx/anymd"]`. Replace `<your-user>` with your OS username or verify paths with `which paper-search-mcp zotero-mcp anymd`.)*

### Optional prerequisites

- **Tesseract** (`brew install tesseract`) or `anymd setup ocr` — optional OCR for scanned image-only PDFs.
- **LanguageTool** — optional mechanical review; AI suggestions must not change claims, terminology, or citations.
- **Python evaluation tools** — optional; the built-in rubric works without Ragas or DeepEval.

## Maximizing the Skill + 3-MCP Workflow (Recommended Playbook)

To produce publication-grade manuscripts with zero fabricated references, minimal token waste, and full provenance, assign each tool a strict non-overlapping role:

| Component | Dedicated Role | Key Tools Used |
|---|---|---|
| **Paper Search MCP** (`paper-search`) | Stage 1 discovery, multi-database screening, DOI verification, snowballing, OA PDF download | `search_papers`, `search_openalex`, `get_crossref_paper_by_doi`, `get_referenced_papers`, `get_citing_papers`, `download_with_fallback` |
| **Zotero + Zotero MCP** (`zotero`) | Single source of truth for references, collections, local PDFs, citation keys, annotations, and Stage 4 citation parity | `zotero_add_item`, `zotero_attach_file`, `zotero_get_collection_items`, `zotero_get_attachment_path`, `zotero_get_annotations`, `zotero_export_bibliography` |
| **AnyMD MCP** (`anymd`) | Native local PDF/document reader for Stage 1 extraction and cross-paper evidence checks in Stage 3–6 | `outline`, `read`, `search`, `inspect` |
| **Academic Writing Skill** | Gate 0 mode routing, synthesis engines, gap/novelty framing, English-US drafting, revision, and quality guardrails | `SKILL.md`, `protocols/`, `references/`, `templates/` |

### Recommended 6-Step Execution Flow

1. **Pre-flight check (before starting a session)**
   - Keep **Zotero Desktop open** so `ZOTERO_LOCAL=true` runs locally with instant responses and no cloud API limits.
   - Confirm all three MCP servers (`paper-search`, `zotero`, `anymd`) are connected in your CLI host.
2. **Gate 0 — Lock synthesis mode before searching**
   - Lock the synthesis mode (`SLR`, `Scoping Review`, `Meta-Ethnography`, `Narrative`, `Integrative`, or `Critical`), RQ framework, reporting standard, year range, and Scopus Quartile target in `framework_selection.md`.
3. **Stage 1A — Discover, verify & lock in Zotero (`paper-search` → `zotero`)**
   - Run mode-calibrated queries with `paper-search` (`search_papers`, `get_crossref_paper_by_doi`, snowballing, `download_with_fallback`).
   - Save every included paper and attach its PDF in a dedicated Zotero collection (`zotero_add_item`, `zotero_attach_file`). Use `detail="summary"` when listing collections to keep context lean.
4. **Stage 1B — Full-text extraction & gap synthesis (`anymd` + `academic-writing`)**
   - Resolve each PDF's local path with `zotero_get_attachment_path`.
   - Verify page 1 (`anymd:read` with `pages: "1"`) against Zotero metadata to catch preprint, year, or journal discrepancies.
   - For long papers (>15 pages), inspect structure with `anymd:outline` first, then read target sections via `anymd:read` (`pages` / `max_tokens` / `cursor`). Fall back to `anymd:inspect` (`ocr_pages` / `render_page`) for scanned pages.
   - Build `papers.json`, `literature_matrix.md` (with strict provenance markers), `gap_matrix.md` (≥3 citations per gap), and `research_map.md`.
5. **Stage 2–4 — Plan, write & cite with 1:1 parity (`anymd:search` + `zotero`)**
   - During drafting (Stage 3), use `anymd:search` across your local PDF folder to verify exact statistics, constructs, and direct quotes (e.g., 1st-order constructs in meta-ethnography) before citing them.
   - In Stage 4, export or cross-check references directly from your Zotero collection (`zotero_export_bibliography` / Better BibTeX keys) to guarantee 1:1 in-text ↔ bibliography parity and valid DOIs.
6. **Stage 5–7 — Revise, validate & export**
   - Run the 26 prose refinement patterns, English-US grammar check, mechanical/semantic/peer-review gates, and mode reporting checklist before exporting to `.md`, `.tex`, or `.docx`.
   - **Batching tip:** When extracting >5 papers in Stage 1, process in batches of **3–5 papers** (or delegate **8–10 papers per subagent**) so your main CLI context stays focused and accurate.

## Installation

> **Step 0 — Install Zotero & All 3 Required MCP Servers:** Before or right after installing this skill, install **Zotero Desktop** and register **[Paper Search MCP](https://github.com/openags/paper-search-mcp)**, **[Zotero MCP](https://pypi.org/project/zotero-mcp-server/)**, and **[AnyMD MCP](https://github.com/SylphxAI/anymd)** in your AI Agent CLI host (see [Required prerequisites](#required-prerequisites-zotero--3-mandatory-mcp-servers) above), then reload your CLI host so all three MCP servers are active.

### Claude Code

```bash
# Option 1 — symlink (canonical, update once)
mkdir -p ~/.agents/skills
ln -s $(pwd) ~/.agents/skills/academic-writing
ln -s ../../.agents/skills/academic-writing ~/.claude/skills/academic-writing

# Option 2 — direct copy
cp -R . ~/.claude/skills/academic-writing
```

### Antigravity CLI

```bash
mkdir -p ~/.gemini/config/skills
cp -R /path/to/academic-writing ~/.gemini/config/skills/academic-writing
```

### OpenCode

```bash
# Option 1 — symlink
ln -s ../../.agents/skills/academic-writing ~/.config/opencode/skills/academic-writing

# Option 2 — direct copy
cp -R . ~/.config/opencode/skills/academic-writing
```

> Recommendation: keep this repo canonical at `~/.agents/skills/academic-writing`, then **symlink** it into each CLI client's skills folder. Edit once at the source.

### Gemini CLI

```bash
mkdir -p ~/.gemini/skills
cp -R /path/to/academic-writing ~/.gemini/skills/academic-writing
# In Gemini CLI:
/skills
```

### GitHub Copilot CLI

```bash
mkdir -p ~/.copilot/skills
cp -R /path/to/academic-writing ~/.copilot/skills/academic-writing
# In Copilot CLI:
/skills reload
/skills info academic-writing
```

Project-local installation for any MCP-capable CLI host:

```bash
mkdir -p .agents/skills
cp -R /path/to/academic-writing .agents/skills/academic-writing
```

### Other MCP-capable CLI hosts

Copy the complete directory into the CLI host's documented skills folder (or `.agents/skills/academic-writing/` for project-local use). Reload the host and verify that `SKILL.md` and both MCP servers (`paper-search` and `anymd`) are active.

## Usage

The skill activates automatically when a request clearly asks for academic writing, literature
search, evidence synthesis, manuscript revision, citation formatting, journal targeting, or
reviewer-response support. Use natural language, or explicitly name `academic-writing` when you
want to make the workflow unambiguous. Before searching, the skill locks the analysis mode,
reporting standard, and RQ framework.

### Full pipeline

```text
Use academic-writing to plan and write a paper about [topic].
First lock the synthesis mode, reporting standard, and RQ framework before searching.
Preserve evidence; do not invent citations, DOI metadata, data, or findings.
Run output guardrails and report PASS, PASS_WITH_FLAGS, or FAIL before delivery.
```

### Mode-specific requests

```text
Use academic-writing for a scoping review on [topic].
Lock PCC and PRISMA-ScR first, then search, extract the evidence matrix,
map concepts, and run the final reporting checklist.
```

```text
Use academic-writing for a meta-ethnography on [topic].
Lock PICo/SPIDER and eMERGe first, then extract first- and second-order constructs
and perform reciprocal translation without inventing evidence.
```

```text
Use academic-writing to revise this manuscript for [journal].
Preserve every claim, citation, number, quotation, and modality; run grammar,
humanizer, plagiarism, and output-guardrail checks before returning the revision.
```

### Targeted requests

```text
Find and verify literature on [topic], build papers.json and the mode-specific matrix,
then identify evidence-backed research gaps. Do not start searching until GATE 0 is locked.
```

```text
Format these references in APA 7 and check citation-to-reference completeness.
Flag missing or conflicting metadata instead of inventing it.
```

```text
Review this draft as a simulated peer reviewer. Check methodology, evidence,
claims, citations, reporting compliance, English-US style, and journal fit.
```

### Common request triggers

- "Write a paper about [topic]"
- "Find literature for my thesis/dissertation" (input may be in Indonesian or English)
- "Do a scoping review on X" (Scoping mode — PRISMA-ScR/PCC)
- "Conduct a meta-ethnography / qualitative meta-synthesis" (Meta-Ethnography mode — eMERGe)
- "Write a narrative review of the X vs Y debate" (Narrative mode — SANRA)
- "Do an integrative review of qualitative & quantitative data" (Integrative mode — Whittemore & Knafl)
- "Critically appraise this literature" (Critical mode — appraisal lenses)
- "Search Scopus Q1 references on X"
- "Find research gaps from this literature" (Gap Matrix + anti pseudo-gap)
- "Formulate this paper's contribution/novelty" (5 novelty forms + anti-overclaim)
- "Pick a suitable journal for this paper" (arena + comparison + anti-predator)
- "Write a submission cover letter"
- "Respond to reviewer comments" (minor/major revision, point-by-point)
- "My manuscript was rejected, what now?" (decision path + re-target journal)
- "Build a paper outline"
- "Pick a framework for this paper" (PICO/PRISMA/CONSORT/STROBE/etc.)
- "Pick a citation style for this paper" (APA/MLA/Turabian/Vancouver/Harvard/Chicago)
- "Format citations in APA/IEEE/MLA/Chicago/Vancouver/Harvard/Turabian"
- "Revise/polish this draft" (academic prose humanizer)
- "Grammar-check this draft" (English-US)
- "Check plagiarism/similarity before submission"
- "Convert the draft to LaTeX/DOCX"
- "Review the draft before journal submission"

### Partial use (without full pipeline)

| Request | What gets done |
|-----------|-----------------|
| "Search references on X" | Stage 1 → Search/Folder/Hybrid acquisition → papers.json → matrix per mode |
| "Pick a synthesis mode / do a scoping review" | Router + `protocols/core-and-mode-protocols.md#scoping-review-mode` + Conceptual Mapping |
| "Run a meta-ethnography on these papers" | Router + `protocols/core-and-mode-protocols.md#meta-ethnography-mode` + Reciprocal Translation |
| "Write a narrative review of the X debate" | Router + `protocols/core-and-mode-protocols.md#narrative-review-mode` + Academic Debate |
| "Do an integrative qual/quant review" | Router + `protocols/core-and-mode-protocols.md#integrative-review-mode` |
| "Critically appraise this literature" | Router + `protocols/core-and-mode-protocols.md#critical-review-mode` |
| "Pick a framework for this paper" | Load research-frameworks.md → fill framework_selection.md → apply |
| "Build an outline for paper X" | Stage 1+2 → Matrix + Outline |
| "Write the methodology section" | Draft that section |
| "Format these citations" | Stage 4 |
| "Polish/rewrite this draft" | Stage 5 (humanizer) |
| "Grammar-check this draft" | Stage 5 (grammar check English-US) |
| "Check plagiarism" | Stage 7 (plagiarism check) |
| "Convert to LaTeX/docx" | Stage 7 |
| "Review this draft" | Independent peer-review audit protocol |
| "Plan a paper from scratch" | Full pipeline |

## Repo Structure

All 76 modular guides, protocols, synthesis engines, templates, and checklists are consolidated into **8 structured Markdown files** (plus `SKILL.md`) so the skill loads with minimal tool calls in CLI/IDE agents and satisfies the $\le$ 10 reference-file attachment limit in web AI platforms (such as Gemini Apps and ChatGPT Skills):

```text
academic-writing/
├── SKILL.md                                              # Entry point, Method Selection Router & 7-stage orchestrator
├── protocols/
│   ├── core-and-mode-protocols.md                        # Core universal rules + 6 mode protocols + 3 qualitative engines
│   ├── guardrails-and-evaluation.md                      # Pre-delivery output guardrails, revision patterns, evaluation & rubric
│   └── validation-and-reporting-checklists.md            # 6 mode reporting checklists (PRISMA 2020, PRISMA-ScR, eMERGe, SANRA, W&K, Critical) + 6 stage checklists
├── references/
│   ├── stage1-explore-and-extraction.md                  # Explore data contract, literature search, 6 mode matrices & gap mapping
│   ├── stage2-to-4-plan-write-cite.md                    # Frameworks, outlining, novelty, journal targeting, writing & citations
│   └── stage5-to-7-revise-output-post.md                 # Prose style refiner (26 patterns), grammar, overlap check, gates, Pandoc & reviewer response
├── templates/
│   ├── workflow-and-section-templates.md                 # 14 stage/extraction/submission templates + 7 manuscript section templates
│   └── citation-style-templates.md                       # 7 citation style templates (APA 7, MLA 9, Turabian, Vancouver, Harvard, Chicago, IEEE)
└── README.md
```

## Optional Prerequisites

- **Zotero** (optional) — export bibliography from DOI to target style
- **LanguageTool** (optional) — mechanical grammar review; never apply suggestions that change meaning

## Core Rules (enforced in the skill)

1. Never fabricate references — verify paper existence (DOI, publisher, year); if unsure, mark `UNVERIFIED`
2. Never fabricate data/facts — use the `[DATA]` placeholder when not yet available
3. Never copy journal text verbatim — use it as a structure model, not a source of sentences
4. Anti-plagiarism — quote/paraphrase + cite every sentence taken from sources; verbatim overlap must not reach submission
5. Human-in-the-loop at every quality gate — AI proposes, humans decide
6. All artifacts saved as Markdown files (literature_matrix.md, gap_analysis.md, grammar_report.md, plagiarism_report.md, etc.)
7. Synthesis mode MUST be locked before data extraction (Method Selection Router) — never mix extraction criteria across modes
8. Output guardrails MUST run before delivery; report `PASS`, `PASS_WITH_FLAGS`, or `FAIL`
9. A guardrail failure overrides aggregate quality scores

## Methodology (Attribution)

This pipeline is a combination & adaptation of open methodologies:

- **Prof. Peng Sida's open research notes** — section-writing politics — [Master-cai/Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills)
- **SNL-UCSB / paper-writing-skill** — 5-stage pipeline, dual mechanical+semantic audit — [SNL-UCSB/paper-writing-skill](https://github.com/SNL-UCSB/paper-writing-skill)
- **Humanizer 25 patterns** — refining mechanical prose patterns — [blader/humanizer](https://github.com/blader/humanizer)
- **journal-adapt** — target-journal corpus adaptation — [WantongC/journal-adapt-writing-skill](https://github.com/WantongC/journal-adapt-writing-skill)
- **Strategist quality gates** — 7-dimension reviewer self-assessment — [lishix520/academic-paper-skills](https://github.com/lishix520/academic-paper-skills)
- **Literature triage matrix** — structured metadata extraction — [WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)
- **Qualitative synthesis protocols** (modules): eMERGe (France et al., 2019), Noblit & Hare (1988), PRISMA-ScR (Tricco et al., 2018), SANRA (Baethge et al., 2019), Whittemore & Knafl (2005), PCC (JBI Manual). Sources: EQUATOR Network, prisma-statement.org, JBI Manual for Evidence Synthesis.

## License

Released under the **[MIT License](LICENSE)**.
