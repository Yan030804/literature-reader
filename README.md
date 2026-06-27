# literature-reader

Codex skill for quickly reading and triaging academic papers. It is designed for Chinese-first literature reading workflows and writes a Markdown reader report in the current workspace by default.

## What It Does

- Summarizes a paper's core question, method, findings, contribution, limitations, and reading value.
- Distinguishes empirical papers, method papers, review papers, systematic reviews, scoping reviews, thesis chapters, and preprints.
- Uses local Python PDF tooling first, including `pdfplumber`, `pypdf`, and optional Poppler commands.
- Handles two-column or complex PDF layouts by cross-checking page text, headings, captions, and keywords.
- Avoids fabricating data, conclusions, citations, DOI values, or experimental details.

## Install

Clone or copy this folder to:

```powershell
C:\Users\Lenovo\.codex\skills\literature-reader
```

The skill directory should contain:

```text
SKILL.md
agents/openai.yaml
references/reading-framework.md
```

## Validate

```powershell
$env:PYTHONUTF8 = "1"
python "C:\Users\Lenovo\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "C:\Users\Lenovo\.codex\skills\literature-reader"
```

Expected result:

```text
Skill is valid!
```

## Default Output

When reading a local paper file such as `2506.02327v1.pdf`, the skill should create:

```text
2506.02327v1_reader.md
```

in the current Codex workspace, then reply briefly with the report path and one-sentence takeaway.
