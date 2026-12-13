# ZW-WIT-002 — *Zi Wei Dou Shu Quan Shu* and *Zi Wei Dou Shu Jielan*: Digital Witnesses, Editorial Layers, and Rule Provenance
# ZW-WIT-002 —《紫微斗数全书》与《紫微斗数捷览》：数字文本见证、编辑层次与规则溯源

**Status:** Research dossier v0.1; no Zi Wei school profile or production chart rules approved.  
**Method:** Witness comparison and editorial-provenance audit. Online transcriptions are research aids, not substitutes for inspected facsimiles.

## 1. Research question / 研究问题

How can the project distinguish the historical text, a surviving printed witness, a modern transcription, editorial corrections, and contemporary rule summaries when extracting Zi Wei Dou Shu chart-construction rules?

项目在提取紫微斗数排盘规则时，如何区分历史文本、现存刻本见证、现代数字转录、编辑校改与当代规则摘要？

## 2. Witness register / 文本见证登记

| Witness or resource | Reported basis | What it can support | Limitation / status |
|---|---|---|---|
| *Zi Wei Dou Shu Quan Shu* 紫微斗数全书, digital transcription hosted by Guoxue.app | Site states that it reproduces a public-domain transcription copied from Chinese Wikisource; preface signed by Luo Hongxian and dated 嘉靖庚戌 (1550). | A searchable lead for chapter structure and wording in the transmitted three-volume text. | Site explicitly says it has not been checked against an independent second edition; the printed edition underlying the transcription is not identified. Treat as DERIVATIVE-MIRROR, not a verified primary witness. |
| *Xin Ke Zuanji Ziwei Doushu Jielan* 新刻纂集紫微斗数捷览, digital text at Tianji | Searchable text described as a verbatim transcription; 246 sections/chapters shown in its contents. | A navigation aid for identifying sections such as 十干例, 十二支例, 十二宫分图位, 十二宫对冲例 and 十二宫三合例. | The digital presentation alone does not establish the physical edition, completeness, or accuracy of every character. |
| *Jielan* witness description at Qiankun Youshu | Site describes a Wanli 9 (1581) Jinling Wang Luochuan printed edition, four volumes/four booklets, and says its base text is a rare surviving copy mediated through another collection and punctuated/annotated by a modern editor. | A lead for locating a specific Ming printed witness and identifying the editorial chain. | This is a secondary catalogue description, not direct inspection of the original. Modern punctuation and notes must be separated from the printed text. |
| Modern teaching/rule summaries | Contemporary authors identify *Quan Shu* and *Jielan* as sources for different rule families. | Research leads for locating disputed rules. | Never treat a modern course page as proof of what a Ming witness says without a passage-level citation. |

## 3. Key methodological finding / 关键方法结论

A digital transcription is not automatically an independent witness. Two websites that reproduce the same Wikisource text do not constitute two independent textual witnesses. Likewise, a transcription with silent normalization, simplified-character conversion, corrected errors, or modern headings must preserve the raw reading and record every intervention.

The Guoxue.app *Quan Shu* page is unusually transparent about its limitations: it reports one digital witness, no independent second edition, uncertain underlying print edition, and a list of sense-based corrections. This transparency makes it useful for research, but its own warning prevents it from being promoted to a verified critical text.

数字转录不自动构成独立版本。两个网站若复制同一份 Wikisource 文本，并不能算作两个独立文本见证。简繁转换、据义改字、现代标点、补入标题等编辑操作，必须与底本文字分开记录。

## 4. Rule-extraction protocol / 规则提取流程

For every candidate chart rule, create a traceable record:

1. **Rule ID:** stable identifier, e.g. ZW-LOC-001.
2. **Text witness:** exact title, volume, chapter/section, edition, collection or digital resource.
3. **Raw reading:** diplomatic transcription preserving original graphs and line breaks where possible.
4. **Normalized reading:** modern character normalization, stored separately.
5. **Editorial interventions:** correction, supplementation, punctuation, conversion, or omitted diagram.
6. **Rule interpretation:** explicit algorithm inferred from the passage; distinguish quotation from interpretation.
7. **Parallel witness:** exact parallel passage in another independently identified edition, if available.
8. **Variant classification:** lexical, numerical, calendrical, sequence, diagrammatic, or interpretive.
9. **Confidence:** primary-image verified / catalogue verified / secondary source / digital transcription / inference / unresolved.
10. **Test fixture:** a minimal worked example only after the underlying rule and calendar assumptions are independently checked.

## 5. Priority comparison targets / 优先比对项目

The following sections are useful starting points because they contain explicit chart-construction language in the digital contents, but no rule should be finalized from a heading alone:

- *Jielan*: 十干例; 十二支例; 十二月建例; 十二宫分图位; 十二宫对冲例; 十二宫三合例; 五行相生相克例.
- *Quan Shu*: 安身命例; 十二宫; 安星 and related chart-construction passages; 四化 and 大限 material where the exact witness can be identified.

Compare not only wording but also the assumptions behind the rule: year boundary, lunar month convention, leap-month handling, time-of-day boundary, sex/gender assumptions in historical text, and the treatment of missing or ambiguous birth time.

## 6. Current assessment / 当前判断

**Supported:** the available digital resources expose useful textual structures and identify specific editorial limitations; the Guoxue transcription cannot be treated as a second independent witness; the reported Wanli 9 *Jielan* edition requires direct catalogue/facsimile verification.

**Not established:** a definitive stemma between *Quan Shu* and *Jielan*; the complete original edition history; whether every contemporary rule attributed to these works appears in the cited printed witnesses; approval of any one Zi Wei school’s rules for production.

## 7. References / 参考文献

1. Guoxue.app, “Zi Wei Dou Shu Quan Shu 紫微斗数全书,” digital transcription and editorial note: https://guoxue.app/en/library/classics/ziwei/ziwei-quanshu. The site itself states that its text is not checked against an independent second edition.
2. Tianji, “《紫微斗数捷览》,” digital text and contents: https://www.tianjihq.com/en/learn/books/ziwei-jielan. Use as a navigation/transcription lead, not a verified facsimile.
3. Qiankun Youshu, “紫微斗数捷览,” bibliographic description of the reported Wanli 9 Jinling edition: https://qiankunyoushu.com/library/ziwei-doushu-jielan. Catalogue lead only; verify against the original holding institution.
4. Gengxu Academy, “紫微斗数,” contemporary bibliography and rule-source claims: https://academy.gengxutang.cn/learn?shufa=ziwei. Secondary lead, not a primary witness.

## Revision history

- 2026-12-13 — v0.1: Added a witness-provenance audit and rule-extraction protocol. No Zi Wei production profile was approved.
