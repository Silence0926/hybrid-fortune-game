# Research Knowledge Base / 研究知识库

**Repository:** Hybrid Fortune & Destiny Simulation Game  
**Snapshot date:** 2026-11-29  
**Purpose:** Preserve substantial, reusable research content before and throughout software implementation. / 在软件实现前及实现过程中，持续保存可复用的实质性研究成果。

## Language policy / 语言规范

New research dossiers, technical research notes, data dictionaries, validation plans, and conclusions must be written in **Chinese and English**. Use paired Chinese/English headings and explanations. Preserve original-language titles, quotations, and bibliographic metadata. Code identifiers and schema keys remain stable English identifiers, with bilingual explanations.

所有新增研究档案、技术研究笔记、数据字典、验证计划与结论必须采用**中英双语**。使用中英并列标题与说明；原始书名、引文及书目信息保留原文。代码标识符与数据结构字段名保持稳定英文，并提供双语解释。

Existing documents are not silently treated as bilingual. They will be audited and supplemented in controlled batches; avoid machine-translating uncertain historical quotations without identifying the translation as editorial.

现有文件不会被默认视为双语文件。后续将分批审查并补充；对存在疑义的历史引文，不得在未标明编辑性翻译的情况下直接机器翻译。

## How to use this repository / 如何使用本仓库

The `research/` directory is the human-readable research corpus. The `docs/` directory is the engineering governance/specification layer, while `packages/` contains executable code and test fixtures. Research notes must not silently become production rules.

`research/` 保存面向研究者阅读的资料；`docs/` 保存工程治理与技术规格；`packages/` 保存可执行代码与测试样例。研究笔记不得未经批准直接转化为生产规则。

## Evidence labels / 证据标签

| Label | Meaning / 含义 |
|---|---|
| `PRIMARY-IMAGE-VERIFIED` | Original/facsimile page image inspected. / 已检查原件或影印页图像。 |
| `PRIMARY-CATALOGUE-VERIFIED` | Institutional catalogue inspected; text may not have been viewed. / 已检查机构目录，正文可能尚未查看。 |
| `PUBLISHER-DESCRIPTION` | Publisher's description only. / 仅出版社描述。 |
| `SECONDARY-SOURCE` | Modern scholarship or editorial study. / 现代学术研究或编辑研究。 |
| `DERIVATIVE-MIRROR` | Third-party image or text mirror. / 第三方图像或文本镜像。 |
| `MODERN-RECONSTRUCTION` | Modern calculation or reconstructed table. / 现代计算或重建表格。 |
| `INFERENCE` | Reasoned interpretation not yet verified. / 尚未核实的合理推论。 |
| `UNVERIFIED` | Lead not adequately checked. / 尚未充分检查的线索。 |

## Repository map / 仓库地图

- [Research index / 研究总索引](INDEX.md)
- [Research method and data policy / 研究方法与数据政策](RESEARCH_METHOD_AND_DATA_POLICY.md)
- [Chinese Almanac dossier / 中国历书研究档案](primary-sources/almanac/CHINESE_ALMANAC_RESEARCH_V0.1.md)
- [Chinese Almanac source register / 中国历书来源登记表](primary-sources/almanac/CHINESE_ALMANAC_SOURCE_REGISTER.csv)
- [BaZi historical calendar dossiers / 八字历史历书档案](primary-sources/bazi/)
- [I Ching research / 易经研究](primary-sources/iching/)
- [Zi Wei textual witnesses / 紫微斗数文本见证](primary-sources/ziwei/)

## Important boundary / 重要边界

This corpus preserves what has been responsibly established. It does not contain complete original books, page scans, or complete diplomatic transcriptions unless explicitly stated. Catalogue descriptions are not substitutes for inspected primary pages.

本资料库保存目前能够负责任确认的研究成果。除非明确注明，否则它不包含完整原书、原始页图像或完整外交式转录。目录描述不能代替实际检查过的原始页面。

## Update rule / 更新规则

Each research session should update the relevant subject dossier and, when useful, a machine-readable dataset. Partial but traceable findings belong in the repository; unresolved questions must record evidence, uncertainty, and the next verification action.

每次研究都应更新对应专题档案，并在适当时更新机器可读数据集。阶段性但可追溯的发现也应写入仓库；尚未解决的问题必须记录证据、不确定性与下一步核验行动。
