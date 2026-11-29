# Research Corpus Index / 研究资料总索引

**Snapshot:** 2026-11-29 (Chinese Almanac research baseline added)  
**Project:** Hybrid Fortune & Destiny Simulation Game

## 1. Scope and system map / 项目范围与系统地图

The product brings together five independent knowledge/calculation domains: BaZi / Four Pillars (八字), Zi Wei Dou Shu (紫微斗数), I Ching (易经), Chinese Almanac / Tongshu (中国传统历书／通书), and Western Astrology (西方占星).

本产品整合五个相互独立的知识／计算领域：八字、紫微斗数、易经、中国传统历书／通书、西方占星。五套系统不得在没有明确来源依据与决策记录的情况下混用日期边界、术语、算法或解释规则。

## 2. Current corpus inventory / 当前资料库概况

| Domain / 领域 | Material preserved / 已保存资料 | Maturity / 成熟度 | Production status / 生产状态 |
|---|---|---|---|
| BaZi / 八字 | Convention baseline; calendar/JDN/day-cycle/solar-term code and tests; 1590 Ming and 1861 Taiping source dossiers; validation map. / 规则基线、历法/JDN/干支日/节气代码与测试、1590明历及1861太平天国历书档案、验证地图。 | Substantial working corpus; primary witness verification incomplete. / 已有较完整研究资料，原始文献核验未完成。 | Gated where evidence and edge cases remain unresolved. / 未解决证据与边界问题的部分仍受限制。 |
| Zi Wei Dou Shu / 紫微斗数 | Jielan textual witnesses; source register; provisional rule extraction and comparison; governance. / 《捷览》文本见证、来源登记、暂定规则提取与比较、治理文件。 | Research framework and secondary comparison; original facsimile not inspected page-by-page. / 已有研究框架与二手比较，原刻影像尚未逐页检查。 | No school profile approved; production chart disabled. / 未批准门派配置，生产排盘关闭。 |
| I Ching / 易经 | Zhouyi textual history, manuscript witnesses, casting architecture, source register. / 《周易》文本史、出土文本见证、起卦架构及来源登记。 | Research baseline; casting method/text edition pending. / 已建立研究基线，起卦方法与文本版本待定。 | Separate user-triggered workflow; not part of daily score. / 独立用户触发流程，不纳入每日评分。 |
| Chinese Almanac / 通书 | Historical calendar layers, Datong institutional context, Xieji Bianfang Shu text structure, modern astronomical calendar distinctions, regional/edition boundaries, proposed data model. / 历史历法层次、大统历制度背景、《协纪辨方书》文本结构、现代天文历法差异、地区与版本边界、建议数据模型。 | Bilingual research baseline; original page collation, target edition, licensing, and ruleset remain unresolved. / 已建立双语研究基线；原页校勘、目标版本、许可与规则集仍待解决。 | `not_implemented`; no yi/ji output approved. / 保持 `not_implemented`，未批准宜忌输出。 |
| Western Astrology / 西方占星 | Independent engine scaffold. / 独立引擎骨架。 | Research corpus not yet populated to the same depth. / 研究资料尚未达到其他领域的深度。 | Production rules not approved. / 生产规则未获批准。 |

## 3. Subject dossiers / 专题档案

### BaZi / 八字与历史历书
- [1590 Wanli 18 Datong Calendar dossier](primary-sources/bazi/wanli-1590/RESEARCH_DOSSIER.md)
- [1590 modern month-start reference table](primary-sources/bazi/wanli-1590/modern-month-start-reference.csv)
- [1861 Taiping calendar dossier](primary-sources/bazi/taiping-1861/RESEARCH_DOSSIER.md)
- [1861 partial mirror transcription](primary-sources/bazi/taiping-1861/partial-mirror-transcription.csv)
- [BaZi engine research and validation map](primary-sources/bazi/BAZI_ENGINE_RESEARCH_AND_VALIDATION_MAP.md)
- [BaZi Ruleset V1.0](../docs/BAZI_RULESET_V1.0.md)

### I Ching / 易经
- [Zhouyi textual history and engine research](primary-sources/iching/ZHOUYI_TEXTUAL_HISTORY_AND_ENGINE_RESEARCH.md)
- [I Ching source register](primary-sources/iching/ICHING_SOURCE_REGISTER.csv)
- Current engine remains `not_implemented`; casting method and text edition are not approved. / 当前引擎保持 `not_implemented`，起卦方法与文本版本未获批准。

### Zi Wei Dou Shu / 紫微斗数
- [Textual witnesses and editorial layers](primary-sources/ziwei/JIELAN_TEXTUAL_WITNESSES.md)
- [Rule extraction and verification map](primary-sources/ziwei/ZIWEI_RULE_EXTRACTION_AND_VERIFICATION_MAP.md)
- [Zi Wei source register](../docs/ZIWEI_SOURCE_REGISTER_V0.1.md)
- [Zi Wei rule comparison](../docs/ZIWEI_RULE_COMPARISON_V0.2.md)

### Chinese Almanac / 中国历书与通书
- [Chinese Almanac historical layers, computation, and engine boundaries](primary-sources/almanac/CHINESE_ALMANAC_RESEARCH_V0.1.md)
- [Chinese Almanac bilingual source register](primary-sources/almanac/CHINESE_ALMANAC_SOURCE_REGISTER.csv)
- Current engine: `packages/engines-almanac/src/index.ts` returns `not_implemented`; no regional edition or licensed/versioned dataset is configured. / 当前引擎返回 `not_implemented`，尚未配置地区版本或获许可、可版本化的数据集。

### Ming calendrical knowledge / 明代历算知识
- [Ge Jie Zhi Yan dossier](historical-context/ming-calendar/GEJIE_ZHIYAN_DOSSIER.md)

## 4. Research evidence labels / 研究证据标签

- `PRIMARY-IMAGE-VERIFIED`: original/facsimile page image inspected and identified. / 已检查并确认原件或影印页图像。
- `PRIMARY-CATALOGUE-VERIFIED`: institutional catalogue inspected; text itself may not have been viewed. / 已检查机构目录，但未必看过正文。
- `PUBLISHER-DESCRIPTION`: publisher description only. / 仅出版社描述。
- `SECONDARY-SOURCE`: modern scholarship or editorial study. / 现代学术研究或编辑研究。
- `DERIVATIVE-MIRROR`: third-party image/text mirror. / 第三方镜像。
- `MODERN-RECONSTRUCTION`: modern calculation or reconstructed table. / 现代计算或重建表格。
- `INFERENCE`: reasoned but unverified interpretation. / 有依据但尚未核实的推论。
- `UNVERIFIED`: lead not adequately checked. / 尚未充分检查的线索。

## 5. Reading and promotion rule / 阅读与晋升规则

Read the research method, then the domain dossier, then the engineering ruleset/governance document, and finally inspect code/tests before proposing implementation changes.

先阅读研究方法，再阅读专题档案，然后阅读工程规则集／治理文件，最后检查代码与测试，之后才提出实现变更。

Research findings do not automatically become production rules. Every production rule needs source lineage, versioning, validation fixtures, review, and an explicit approval record.

研究发现不会自动成为生产规则。每条生产规则都必须具备来源谱系、版本管理、验证样例、审核记录及明确批准记录。
