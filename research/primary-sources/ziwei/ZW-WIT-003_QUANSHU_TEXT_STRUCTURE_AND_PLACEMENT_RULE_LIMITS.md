# ZW-WIT-003 — *Quan Shu* Text Structure and the Limits of Placement-Rule Extraction
# ZW-WIT-003 —《紫微斗数全书》文本结构与安星规则提取边界

**Status:** v0.1 source-structure audit. Research only; no production rule approved.
**Evidence level:** derivative digital transcription with explicit editorial disclosure; no inspected original print image.

## 1. A critical source disclosure / 关键底本说明

The Guoxue digital library states that its *Zi Wei Dou Shu Quan Shu* transcription derives from the Chinese Wikisource text, that the printed edition underlying that transcription is unidentified, and that it has not been collated against an independent second copy. The site also records 33 sense-based corrections while preserving the original digital reading in its textual notes. A previous display on the same website was copied from the same electronic transcription and is therefore not an independent witness.

This disclosure materially limits any attempt to cite the digital page as proof of a stable Ming printed reading. It is nevertheless useful for locating chapters and recording the exact state of one modern transcription.

## 2. Contents structure / 目录结构

The current digital contents list 90 chapters across three scrolls. Relevant entries include:
- 卷一: 羅序; 太微賦; 形性賦; 星垣論; 斗數準繩; 斗數發微論; 诸星问答论; 斗數骨髓賦; 十二宮諸星得地／失陷等论。
- 卷二: 安身命例 followed by the twelve palace chapters.
- 卷三: 談星要論 and further interpretive chapters on fate, limits, annual stars and related topics.

The contents establish the current transcription's organization only. They do not establish the organization of every historical print edition.

## 3. Placement-rule extraction warning / 安星规则提取警告

The chapter title **安身命例** is a navigation lead, not itself a complete algorithm. The chapter contents must be extracted and collated before any claim about the method of locating the life/body palaces is promoted.

In the current digital contents and the inspected opening section, the phrase “安紫微” was not located as a discrete rule heading. This does not prove the text contains no relevant star-placement rules: formulae may appear under other headings, in diagrams, or in passages not captured by a simple string search. The site's own disclosure says that the diagrams in 卷二 are represented as broken-up characters and are not quoted, making diagram-dependent rules especially unsafe to reconstruct from the HTML view.

Do not infer a full star-placement algorithm from general passages such as “先安星” or interpretive verses. Placement, palace assignment, transformation, and interpretation are different rule classes.

## 4. Source layer model / 来源层次模型

| Layer | What is currently available | Permitted use |
|---|---|---|
| Claimed preface | Preface signed by Luo Hongxian and dated 嘉靖庚戌 (1550) in the digital transcription | Record as a claim in the transmitted text; authorship and witness provenance remain unverified |
| Digital base transcription | Wikisource-derived text; printed exemplar unidentified | Navigation and provisional transcription |
| Sense-based emendations | 33 corrections disclosed by the host | Record original and corrected forms separately |
| Modern site editorial notes | Explanations of transcription, corrections, and contents | Modern editorial metadata only |
| Modern commentaries / tables | Site states earlier modern commentary and inserted tables were withdrawn | Do not merge into classical text |
| Missing diagram data | Volume 2 diagrams are text-cell layouts with broken vertical content | Require facsimile or reliable diagram reconstruction |

## 5. Version-control fields for future collation / 后续校勘字段

Each candidate rule must include:
- source work and exact chapter;
- claimed edition, holding institution, shelfmark and catalogue record;
- folio/page and image identifier;
- diplomatic transcription;
- normalized reading;
- emendation and reason;
- diagram/table dependency;
- rule class: calendar, palace placement, star placement, transformation, interpretation;
- competing witness and variant;
- confidence and unresolved assumptions;
- executable test fixture only after independent witness verification.

## 6. Immediate conclusion / 当前结论

The digital *Quan Shu* is not an independent second witness to itself. The preface date is not a secure date for the extant text as a whole. The 90-chapter organization and chapter titles are useful editorial navigation metadata, but cannot be generalized to all printings. The next responsible step is not to invent a placement rule: it is to obtain and identify a facsimile or library-held edition, then collate the relevant text and diagrams.

## 7. References / 参考资料

1. Guoxue digital *Zi Wei Dou Shu Quan Shu*, source and editorial disclosure: https://guoxue.app/en/library/classics/ziwei/ziwei-quanshu
2. Guoxue Chinese edition and textual notes: https://guoxue.app/zh-TW/library/classics/ziwei/ziwei-quanshu
3. Xuanji Library catalogue entry for a modern claimed collation (lead only; not independently verified in this dossier): https://xuanjishuge.com/en/books/zi-wei-dou-shu-quan-shu-11

## Revision history
- 2026-12-13 — v0.1: Added source-structure audit and explicit limits on extracting placement rules from the current digital witness.
