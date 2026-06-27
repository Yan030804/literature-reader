# Reading Framework

Use these templates when the user wants more than the default quick scan.

## Quick Scan Template

- One-sentence takeaway.
- Research problem.
- Method or argument in plain language.
- Three to six key findings.
- What is new or useful.
- Main limitations and risks.
- Relevance to the user's topic.
- Reading recommendation: skip, skim, read selected sections, or read carefully.

## Deep Read Template

1. Paper map: explain what each major section does.
2. Research question and motivation: identify the gap the authors claim.
3. Method details: describe data, participants, model, algorithm, intervention, experiment setup, baselines, metrics, and analysis.
4. Results: report the key numerical or qualitative findings that are visible in the text.
5. Figures and tables: explain the most important figures/tables and why they matter.
6. Author interpretation: summarize how the authors explain their findings.
7. Independent interpretation: assess whether the evidence supports the claims.
8. Reuse notes: identify which parts are useful for literature review, methods, discussion, or future work.

## Evidence Check Template

Evaluate:

- Claim-evidence fit: whether the main claims are directly supported.
- Design quality: sample, dataset, controls, baselines, comparison groups, confounders, and ablation tests.
- Measurement quality: whether metrics or qualitative coding match the stated problem.
- Generalizability: population, domain, language, geography, time period, and dataset limits.
- Reproducibility: code/data availability, enough implementation detail, parameter reporting.
- Threats to validity: internal, external, construct, and conclusion validity when relevant.
- Missing comparisons: important related work, baselines, alternative explanations.

End with a short verdict: strong, useful but limited, weak, or not enough information.

## Research-Use Extraction Template

For each paper, extract:

- Citation metadata: title, authors, year, venue, DOI or URL if present.
- Reusable claim: a paraphrased sentence the user could cite.
- Supports: which thesis section or argument this paper can support.
- Method/data: concise technical details.
- Limitations: what the user should not overclaim.
- Keywords: 5-10 terms useful for searching related papers.

## Review Paper Template

Use for narrative reviews, surveys, systematic reviews, and scoping reviews.

- Review type: identify whether it is a narrative review, systematic review, scoping review, survey, or meta-analysis.
- Search scope: extract search dates, databases, language limits, included publication years, and search strategy when available.
- Study selection: report initial records, final included studies, inclusion/exclusion criteria, and screening process.
- Classification framework: summarize how the paper organizes the field, such as disease area, data modality, model type, evaluation method, or application scenario.
- Main trends: identify what is growing, dominant, underexplored, or changing over time.
- Research gaps: extract limitations of the field and future directions proposed by the authors.
- Reuse notes: explain where the paper can support the user's writing, such as background, related work, taxonomy, problem statement, or future work.

## Two-Column And Complex PDF Strategy

Use when extracted text appears mixed, duplicated, out of order, or interrupted by page headers, footers, figures, tables, or references.

1. First extract metadata and page count.
2. Read the first two pages to identify title, abstract, introduction, and layout.
3. Use keyword searches for section headings such as Abstract, Methods, Results, Discussion, Limitations, Conclusion, Data availability, and PRISMA.
4. Read by page windows, not only by full extracted text, when the PDF is two-column.
5. Cross-check numeric claims with nearby captions, table text, or method sections before using them.
6. State extraction uncertainty when the summary depends on mixed or incomplete text.

## Extraction Failure Fallback

If the text layer is poor:

- Say the PDF extraction is unreliable before giving conclusions.
- Summarize only visible or confidently extracted parts.
- Prefer title, abstract, headings, captions, and conclusion over garbled body text.
- If figures or tables carry the main evidence, recommend visual inspection or OCR before making strong claims.
- Do not infer missing methods, sample sizes, datasets, statistics, or findings from the paper's topic alone.
## Local Environment Check Template

Use when preparing to read PDFs or validate this skill on the user's Windows machine.

Recommended checks:

```powershell
python -c "import sys; print(sys.executable); import yaml, pdfplumber, pypdf, reportlab; print('ok')"
where.exe pdfinfo
where.exe pdftoppm
```

Expected local setup:

- `python` resolves to `D:\anaconda3\envs\DL_Project\python.exe`.
- `yaml`, `pdfplumber`, `pypdf`, and `reportlab` import successfully.
- `pdfinfo` and `pdftoppm` are available from Codex runtime or TeX Live.
- Avoid `py` unless explicitly checked, because it may resolve to Python 2.7.

## PDF Reading Decision Tree

- Text extraction is clean: use `pdfplumber` full-text and per-page extraction, then summarize from structured sections.
- Text is mixed or two-column: read by page windows, search section headings, and cross-check numeric claims with captions or method sections.
- PDF is scanned or has weak text layer: render key pages with `pdftoppm`; summarize only visually/OCR-confirmed content.
- Figures or tables contain key evidence: render or inspect those pages before reporting methods, sample sizes, model results, or comparisons.
- Metadata is needed: use `pdfinfo` first; if unavailable, use `pypdf` to inspect title, author, page count, and document metadata.

## Regression Test Template

Use a known paper after changing this skill to verify that the reading workflow still works.

For `s44387-025-00011-z.pdf`, confirm that the workflow can identify:

- Paper type: scoping review.
- Included studies: 398.
- Databases: PubMed, CINAHL, Scopus, Web of Science, Google Scholar, ACM Digital Library, and IEEE Xplore.
- Search period: January 1, 2019 to July 18, 2024.
- Layout issue: two-column PDF text extraction may mix columns, so page-window reading is required.
## Markdown Report File Template

By default, create a Markdown report in the current workspace for every paper read.

Naming:

- Local file input: `<source-file-stem>_reader.md`.
- URL/citation input: use a safe title, DOI, or arXiv stem, then append `_reader.md`.
- Multiple papers: create one reader file per paper; if a cross-paper synthesis is requested, also create `<topic-or-date>_reader_comparison.md`.

Minimum file content:

```markdown
# <Paper title or file stem> Reader

## Metadata
- Source file: ...
- Title: ...
- Authors: ...
- Year / venue: ...
- DOI / arXiv: ...
- Extraction note: ...

## 一句话结论

## 这篇文献在研究什么

## 作者怎么做的

## 核心发现

## 主要贡献

## 局限和需要警惕的地方

## 和用户主题的关系

## 是否值得精读
```

Quality rules:

- Keep the Markdown report self-contained enough to read later without the chat history.
- Preserve uncertainty notes from PDF extraction, especially for two-column, scanned, or figure-heavy papers.
- Do not include long verbatim excerpts from the paper.
- In chat, link the created Markdown file and keep the chat summary short.
## Recommended Tone

Be direct and practical. The user is trying to decide how much time to spend. Avoid generic praise such as "this is an important paper" unless the paper's importance is evident from venue, citation context, or the content itself.
