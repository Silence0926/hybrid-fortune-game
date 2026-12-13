# ZW-RULE-001 — Passage-Level Audit of Digital *Quan Shu* Rule Claims
# ZW-RULE-001 —《紫微斗数全书》数字文本规则主张逐段审计

**Status:** v0.1 research audit. Not a critical edition; no production algorithm approved.
**Scope:** Two consecutive digital pages presented as *Zi Wei Dou Shu Quan Shu* 卷一·总论 and 卷二·紫微星论.

## 1. Why this audit exists / 审计目的

The available online text is useful for locating rule-like statements, but its presentation combines purported classical wording, modern vernacular explanations, and explicitly attributed modern commentary. The page heading “明代刊本（历代传承）” is a hosting-site claim; without a facsimile, colophon, holding institution, or independent edition comparison, it does not by itself establish the exact printed witness behind every displayed sentence.

## 2. Passage register / 段落登记

| ID | Digital location | Displayed text (short identifying phrase) | Layer assessment | Research use |
|---|---|---|---|---|
| QST-01 | 卷一·总论 §01 | “先安星，次定命宫身宫” | Presented as main text; witness not independently verified | Evidence that this digital transcription presents a four-stage workflow; not proof of a universal historical rule |
| QST-02 | 卷一·总论 §02 | “先以出生之年干，起紫微于某宫” | Presented as main text but under-specified and lacks an explicit calculation table here | Do not implement; requires the actual 安紫微诀, calendar assumptions, and independent witness |
| QST-03 | 卷一·总论 §03 | “命宫为本…身宫为辅” | Presented as main text, followed by a modern explanatory gloss | Treat “三十后之归向” as a textual claim requiring historical interpretation, not an empirically validated life-stage rule |
| QST-04 | 卷二·紫微星论 §01 | “紫微属土…化气为尊” | Main text display followed by modern vernacular paraphrase and “倪师注” | Useful for documenting later interpretive layers; not a chart-placement algorithm |
| QST-05 | 卷二·紫微星论 §02 | “紫微得左右昌曲魁钺夹持” | Main text display mixes interpretive claims about configurations and transformations | Requires source-level verification and school-specific classification before use |
| QST-06 | 卷二·紫微星论 §03 | “紫微在子午…丑未…寅申” | Positional/configuration statements | Could be converted into test cases only after verification against an identified print witness |
| QST-07 | 卷二·紫微星论 §04 | “紫微居官禄…居田宅…居夫妻” | Interpretive statements about house placement | Not an astronomical placement rule; do not confuse interpretation with chart construction |

## 3. Layer separation / 文本层次区分

The online page visually separates the main numbered passage, a “白话” paraphrase, and “倪师注” commentary. The latter two are not part of the classical wording unless an edition explicitly demonstrates otherwise. Any future corpus ingestion must store them in separate fields:
- `source_text`: only the transcribed main-text layer;
- `modern_paraphrase`: host-provided modern explanation;
- `commentary`: named contemporary annotation;
- `editorial_metadata`: host title, date claim, transcription lineage, and access date.

## 4. What can and cannot be inferred / 可推断范围

**Can be recorded:** this digital resource presents the above statements as part of its *Quan Shu* text; it exposes a modern commentary layer; it is useful as a search lead for locating relevant chapters.

**Cannot yet be claimed:** that every passage is present in a specific verified Ming print; that the page is an independent witness from the Guoxue/Wikisource transcription; that its wording is stable across editions; that a statement such as “以出生之年干起紫微” fully specifies the algorithm; or that the modern gloss represents a historical commentary tradition.

## 5. Required next verification / 后续核验

1. Identify a library-held copy and obtain catalogue record plus title page/colophon.
2. Compare the exact characters and sequence against a page image, not another derivative transcription.
3. Locate the detailed 安紫微诀 and the complete star-placement tables in the same edition.
4. Record variants in calendar-year boundary, leap-month treatment, birth-hour boundary, and order of star placement.
5. Keep interpretive chapters separate from placement rules.
6. Only then create deterministic test fixtures and compare independent implementations.

## 6. References / 参考资料

1. Digital *Zi Wei Dou Shu Quan Shu*, 卷一·总论: https://ziwei.abn.cn/library/quanji/0/
2. Digital *Zi Wei Dou Shu Quan Shu*, 卷二·紫微星论: https://ziwei.abn.cn/library/quanji/1/
3. Guoxue.app digital *Quan Shu* transcription and its own editorial caveat: https://guoxue.app/en/library/classics/ziwei/ziwei-quanshu
4. Tianji digital *Jielan* contents, useful as a navigation lead only: https://www.tianjihq.com/en/learn/books/ziwei-jielan

## Revision history
- 2026-12-13 — v0.1: Audited the displayed digital passage layers and prevented modern glosses from being misclassified as classical source text.
