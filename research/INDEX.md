# Research Corpus Index / 研究资料总索引

**Snapshot:** 2026-12-13  
**Project:** Hybrid Fortune & Destiny Simulation Game

## 1. Scope and system map / 项目范围与系统地图

The product brings together five independent knowledge/calculation domains: BaZi / Four Pillars (八字), Zi Wei Dou Shu (紫微斗数), I Ching (易经), Chinese Almanac / Tongshu (中国传统历书／通书), and Western Astrology (西方占星).

本产品整合五个相互独立的知识／计算领域：八字、紫微斗数、易经、中国传统历书／通书、西方占星。五套系统不得在没有明确来源依据与决策记录的情况下混用日期边界、术语、算法或解释规则。

## 2. Current corpus inventory / 当前资料库概况

| Domain / 领域 | Material preserved / 已保存资料 | Maturity / 成熟度 | Production status / 生产状态 |
|---|---|---|---|
| BaZi / 八字 | Convention baseline; calendar/JDN/day-cycle/solar-term code and tests; 1590 Ming and 1861 Taiping source dossiers; validation map. | Substantial working corpus; primary witness verification incomplete. | Gated where evidence and edge cases remain unresolved. |
| Zi Wei Dou Shu / 紫微斗数 | Jielan textual witnesses; source register; provisional rule extraction and comparison; governance. | Research framework and secondary comparison; original facsimile not inspected page-by-page. | No school profile approved; production chart disabled. |
| I Ching / 易经 | Zhouyi textual history, manuscript witnesses, casting architecture, source register. | Research baseline; casting method/text edition pending. | Separate user-triggered workflow; not part of daily score. |
| Chinese Almanac / 通书 | Historical calendar layers, Datong institutional context, Xieji Bianfang Shu text structure, modern astronomical calendar distinctions, regional/edition boundaries, proposed data model. | Bilingual research baseline; original page collation, target edition, licensing, and ruleset remain unresolved. | `not_implemented`; no yi/ji output approved. |
| Western Astrology / 西方占星 | Independent engine scaffold; new historical foundations dossier on Hellenistic astrology and tropical/sidereal zodiac distinction. | Initial bilingual historical baseline; primary text editions, ephemeris decisions and technique comparison remain open. | Production rules not approved; tropical zodiac remains the confirmed project default. |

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
- Current engine remains `not_implemented`; casting method and text edition are not approved.

### Zi Wei Dou Shu / 紫微斗数
- [Textual witnesses and editorial layers](primary-sources/ziwei/JIELAN_TEXTUAL_WITNESSES.md)
- [Rule extraction and verification map](primary-sources/ziwei/ZIWEI_RULE_EXTRACTION_AND_VERIFICATION_MAP.md)
- [Zi Wei source register](../docs/ZIWEI_SOURCE_REGISTER_V0.1.md)
- [ZW-WIT-002 — Zi Wei Quan Shu and Jielan: Digital Witnesses and Editorial Provenance](primary-sources/ziwei/ZW-WIT-002_ZIWEI_QUANSHU_JIELAN_DIGITAL_WITNESSES.md)
- [Zi Wei rule comparison](../docs/ZIWEI_RULE_COMPARISON_V0.2.md)
- [ZW-RULE-001 — Passage-Level Audit of Digital Quan Shu Rule Claims](primary-sources/ziwei/ZW-RULE-001_QUANSHU_DIGITAL_PASSAGE_AUDIT.md)
- [ZW-WIT-003 — Quan Shu Text Structure and the Limits of Placement-Rule Extraction](primary-sources/ziwei/ZW-WIT-003_QUANSHU_TEXT_STRUCTURE_AND_PLACEMENT_RULE_LIMITS.md)

### Chinese Almanac / 中国历书与通书
- [Chinese Almanac historical layers, computation, and engine boundaries](primary-sources/almanac/CHINESE_ALMANAC_RESEARCH_V0.1.md)
- [Chinese Almanac bilingual source register](primary-sources/almanac/CHINESE_ALMANAC_SOURCE_REGISTER.csv)
- Current engine remains `not_implemented`; no regional edition or licensed/versioned dataset is configured.

### Western Astrology / 西方占星
- [Western Astrology Historical Foundations V0.1](primary-sources/astrology/WESTERN_ASTROLOGY_HISTORICAL_FOUNDATIONS_V0.1.md)
- [AST-HOUSES-001 — Hellenistic Horoscopic Places and House Systems](primary-sources/astrology/AST-HOUSES-001_HOROSCOPIC_PLACES_AND_HOUSE_SYSTEMS.md)
- [AST-TRANS-001 — Dunhuang P.4071, Yusi Jing, and Astral Knowledge in Tang–Song Eurasia](primary-sources/astrology/AST-TRANS-001_DUNHUANG_P4071_AND_YUSI_JING.md)

## 4. Research evidence labels / 研究证据标签

- `PRIMARY-IMAGE-VERIFIED`: original/facsimile page image inspected and identified.
- `PRIMARY-CATALOGUE-VERIFIED`: institutional catalogue inspected; text itself may not have been viewed.
- `PUBLISHER-DESCRIPTION`: publisher description only.
- `SECONDARY-SOURCE`: modern scholarship or editorial study.
- `DERIVATIVE-MIRROR`: third-party image/text mirror.
- `MODERN-RECONSTRUCTION`: modern calculation or reconstructed table.
- `INFERENCE`: reasoned but unverified interpretation.
- `UNVERIFIED`: lead not adequately checked.

## 5. Reading and promotion rule / 阅读与晋升规则

Read the research method, then the domain dossier, then the engineering ruleset/governance document, and finally inspect code/tests before proposing implementation changes.

先阅读研究方法，再阅读专题档案，然后阅读工程规则集／治理文件，最后检查代码与测试，之后才提出实现变更。

Research findings do not automatically become production rules. Every production rule needs source lineage, versioning, validation fixtures, review, and an explicit approval record.

研究发现不会自动成为生产规则。每条生产规则都必须具备来源谱系、版本管理、验证样例、审核记录及明确批准记录。
- [ZW-WIT-004 — Jielan 1581 Edition: Catalogue-Lead and Bibliographic Consistency Audit](primary-sources/ziwei/ZW-WIT-004_JIELAN_1581_EDITION_CATALOGUE_LEAD_AUDIT.md)
- [ZW-WIT-005 — Jielan Digital Transcription: Editorial Layers, Missing Leaves and Supplemented Sections](primary-sources/ziwei/ZW-WIT-005_JIELAN_DIGITAL_TRANSCRIPTION_EDITORIAL_LAYER_AUDIT.md)
- [ZW-WIT-006 — Jielan Original-Witness Acquisition and Rule-Extraction Gate](primary-sources/ziwei/ZW-WIT-006_JIELAN_ORIGINAL_WITNESS_ACQUISITION_AND_RULE_EXTRACTION_GATE.md)
- [ZW-WIT-007 — Jielan Catalogue Authority and Holding Leads](primary-sources/ziwei/ZW-WIT-007_JIELAN_CATALOGUE_AUTHORITY_AND_HOLDING_LEADS.md)
