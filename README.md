# literature-reader

一个用于快速阅读和筛选学术文献的 Codex Skill。它面向中文文献阅读场景：你给一篇论文或少量文献，它会提炼核心问题、方法、发现、贡献、局限和值不值得精读，并默认在当前工作区生成一份 Markdown 速读报告。

[English README](README.en.md)

## 主要功能

- 快速总结论文的研究问题、方法、核心发现、主要贡献、局限和阅读价值。
- 区分实验论文、方法论文、综述论文、系统综述、范围综述、学位论文章节和预印本。
- 优先使用本地 Python PDF 工具，包括 `pdfplumber`、`pypdf`，必要时配合 Poppler 命令。
- 面对双栏或复杂排版 PDF，会结合页码、章节标题、图表说明和关键词交叉确认，不完全依赖线性文本抽取。
- 明确避免编造实验数据、结论、引用、DOI 或论文中没有出现的细节。

## 安装方式

克隆或复制本仓库到：

```powershell
C:\Users\Lenovo\.codex\skills\literature-reader
```

Skill 目录应包含：

```text
SKILL.md
agents/openai.yaml
references/reading-framework.md
```

## 验证

```powershell
$env:PYTHONUTF8 = "1"
python "C:\Users\Lenovo\.codex\skills\.system\skill-creator\scripts\quick_validate.py" "C:\Users\Lenovo\.codex\skills\literature-reader"
```

预期输出：

```text
Skill is valid!
```

## 默认输出

读取本地论文文件时，例如 `2506.02327v1.pdf`，默认会在当前 Codex 工作区生成：

```text
2506.02327v1_reader.md
```

聊天窗口中只简短回复报告路径和一句话结论，详细内容保存在 Markdown 文件里。

## 适合的使用方式

可以这样调用：

```text
$literature-reader 帮我看这篇文献
$literature-reader 总结这篇论文，告诉我值不值得精读
$literature-reader 快速读懂这篇文章，并生成 reader md
```

默认输出结构包括：

- 一句话结论
- 这篇文献在研究什么
- 作者怎么做的
- 核心发现
- 主要贡献
- 局限和需要警惕的地方
- 和用户主题的关系
- 是否值得精读