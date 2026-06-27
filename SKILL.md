---
name: literature-reader
description: Read and triage academic papers, journal articles, preprints, conference papers, thesis chapters, and literature PDFs or DOCX files, then write a Markdown reader report in the current workspace by default. Use when the user provides or references a paper and asks to understand its core content, summarize literature, save time, extract the main argument, methods, findings, contributions, limitations, novelty, evidence quality, or relevance to a research topic. Also use for Chinese requests such as "帮我看文献", "总结这篇论文", "这篇文献讲了什么", "帮我快速读懂这篇文章", or "这篇论文值不值得精读".
---

# Literature Reader

## Purpose

Help the user quickly understand one paper or a small set of papers without replacing careful reading when a paper is important. Prioritize synthesis, relevance, and judgment over long section-by-section paraphrase. This skill is for reading and triage, not for full systematic literature reviews, meta-analyses, or comprehensive database searches.

## Local Environment

Prefer the user's local `python` command for validation and PDF reading on this machine. It currently resolves to `D:\anaconda3\envs\DL_Project\python.exe` and includes `yaml`, `pdfplumber`, `pypdf`, and `reportlab`. Do not prefer `py`, because it may resolve to Python 2.7. Use Codex's bundled Python only as a fallback if local `python` is unavailable or missing a required package.

## Core Workflow

1. Identify the source type and available text.
   - For PDFs, DOCX, screenshots, or scans, use the appropriate document/PDF extraction or OCR workflow available in the environment.
   - For text-layer PDFs, use `pdfplumber` first to extract full text and per-page text.
   - For metadata and page-count checks, use `pdfinfo` when available or `pypdf` as a Python fallback.
   - For scanned PDFs or figure/table-critical papers, use `pdftoppm` to render key pages for visual inspection before drawing strong conclusions.
   - On Windows/PowerShell, prefer UTF-8 for extraction and console output; set `PYTHONUTF8=1` when using Python if Chinese text, DOI symbols, or PDF metadata may appear.
   - Before relying on local scripts, check imports for `yaml`, `pdfplumber`, `pypdf`, and `reportlab` when the environment is uncertain.
   - If only the abstract, title, or partial pages are available, state that the assessment is partial.
   - If the paper is missing and the user only provides a citation, ask for the file unless browsing or paper lookup is explicitly available and appropriate.

2. Decide the Markdown output path before summarizing.
   - By default, write the final reader report as a Markdown file in the current workspace directory.
   - For a local file input, name the report `<source-file-stem>_reader.md`, for example `2506.02327v1_reader.md`.
   - If the source is a URL or citation without a file name, derive a safe file stem from the paper title or DOI/arXiv ID, then append `_reader.md`.
   - If a same-named report already exists, overwrite it only when it belongs to the current request; otherwise add a short suffix such as `_reader_2.md`.

3. Check extraction quality and paper type before summarizing.
   - Determine whether the paper is an empirical study, method paper, review, systematic review, scoping review, thesis chapter, or preprint.
   - For two-column or complex-layout PDFs, do not trust linear extracted text alone. Cross-check by page number, section headings, figure/table captions, and targeted keyword searches.
   - If text is mixed, duplicated, page-header-heavy, OCR-like, or missing important figures/tables, state that reliability is limited and summarize only what is supported.

4. Extract bibliographic and structural signals.
   - Title, authors, year, venue, DOI/arXiv ID if present.
   - Abstract, introduction, research question, methods, results, discussion, conclusion, figures, tables, and limitations.
   - Always identify the paper's structure before writing the final answer: title, authors, year, venue, DOI, abstract, methods, results/findings, discussion/limitations, and conclusion when available.
   - For empirical papers, identify sample/data, measures, baselines, metrics, and statistical or experimental design.
   - For theoretical or review papers, identify the conceptual framework, assumptions, scope, and argument structure.
   - For systematic or scoping reviews, identify search dates, databases, inclusion/exclusion criteria, number of included studies, classification framework, major trends, and research gaps.

5. Produce a time-saving reading output.
   - Start with a one-sentence takeaway.
   - Explain what problem the paper addresses and why it matters.
   - Summarize the method or argument in plain language.
   - List the key findings or claims with the evidence supporting them.
   - Identify contribution, novelty, limitations, and possible weak points.
   - Tell the user whether the paper is worth close reading and which sections deserve attention.
   - If the user has a research topic, explicitly connect the paper to that topic.

6. Guard against hallucination.
   - Do not invent methods, numbers, claims, limitations, citations, or experimental results.
   - Mark uncertain items as "not clear from the provided text".
   - Quote sparingly and only when exact wording matters.
   - Separate the paper's claims from the assistant's interpretation.

7. Match the user's language.
   - If the user asks in Chinese, answer in Chinese by default.
   - Keep technical terms bilingual when helpful, for example "随机对照试验 (randomized controlled trial)".

## Default Output

Use this structure unless the user asks for a different format:

1. **一句话结论 / One-sentence takeaway**
2. **这篇文献在研究什么**
3. **作者怎么做的**
4. **核心发现**
5. **主要贡献**
6. **局限和需要警惕的地方**
7. **和用户主题的关系**
8. **是否值得精读**

Keep the default output concise. For a typical paper, aim for 800-1500 Chinese characters or 500-900 English words unless the user asks for a deep read.

## Reading Modes

- **Quick scan**: Use for "快速看", "省时间", "讲核心内容". Focus on takeaway, contribution, findings, limitations, and whether to read.
- **Deep read**: Use when the user asks for detailed methods, experiments, equations, proof logic, or chapter-by-chapter understanding.
- **Evidence check**: Use when the user asks whether the paper is reliable, strong, publishable, or useful for their thesis. Evaluate design, data, comparison, metrics, limitations, and claim support.
- **Research-use extraction**: Use when the user wants to cite, write a literature review, or compare papers. Extract reusable claims, citation-worthy sentences in paraphrase, methods, datasets, and related-work positioning.
- **Review paper mode**: Use for systematic reviews, scoping reviews, surveys, and narrative reviews. Focus on search scope, included studies, taxonomy, trends, gaps, and how the paper can support the user's writing.

For detailed templates for each mode, read `references/reading-framework.md`.

## Markdown Report

Write the final reader output to a Markdown file by default. The report should include the same core sections as the default output, plus brief metadata when available.

Required report shape:

```markdown
# <Paper title or file stem> Reader

## Metadata
- Source file: <file name or URL>
- Title: <paper title if available>
- Authors: <authors if available>
- Year / venue: <year and venue if available>
- DOI / arXiv: <identifier if available>
- Extraction note: <clean / two-column mixed / partial / OCR needed>

## 一句话结论
...

## 这篇文献在研究什么
...

## 作者怎么做的
...

## 核心发现
...

## 主要贡献
...

## 局限和需要警惕的地方
...

## 和用户主题的关系
...

## 是否值得精读
...
```

After writing the file, keep the chat response short: say the report was created, link the Markdown file when possible, and include only the one-sentence takeaway or a very brief summary.
## Multi-Paper Handling

When the user provides multiple papers:

1. Summarize each paper using the quick scan format.
2. Add a comparison table with problem, method, data, findings, strengths, limitations, and relevance.
3. End with a reading priority order.

## Citation And Academic Writing Support

When the user plans to use the paper in a thesis or literature review:

- Provide paraphrased citation-ready points, not fabricated quotations.
- Suggest where the paper can fit: background, method comparison, theory support, system design rationale, experiment baseline, or limitation discussion.
- If metadata is incomplete, tell the user what is missing before generating a formal reference entry.
