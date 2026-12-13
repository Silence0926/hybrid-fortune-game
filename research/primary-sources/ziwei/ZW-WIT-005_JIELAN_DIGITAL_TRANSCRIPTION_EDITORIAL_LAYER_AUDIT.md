# ZW-WIT-005 — *Jielan* Digital Transcription: Editorial Layers and Supplemented Sections
# ZW-WIT-005 —《捷览》数字转录本的编辑层次、残叶与补入内容审计

**Status:** v0.1 digital-witness provenance audit.
**Evidence level:** inspected digital transcription and its own editorial notes; no original 1581 copy inspected.

## 1. Why this audit is necessary / 研究目的

The online transcription is useful for locating passages, but its displayed text is not a transparent diplomatic transcription of the 1581 imprint. Its own editorial preface records substantial normalization, supplementation and cross-witness collation. This dossier separates those layers before any star-placement formula is considered for historical or software use.

网络转录本可用于定位材料，却不能直接视为1581年原刻本的逐字影印。其编校说明明确记载了文字规范化、残文补入及跨版本校勘，因此必须先拆分文本层次。

## 2. Structure: four juan versus a fifth displayed section / 四卷与第五卷显示内容

The transcription's preface describes the title as **four juan in four thread-bound volumes**. The same site's navigation displays sections for 卷一 through 卷四 and an additional 卷五 section. Its top-level synopsis also describes 卷五 as supplementary material. This is not evidence that the 1581 physical copy contained five original juan.

The safest reading is:
- bibliographic description of the underlying work: four juan;
- digital site's displayed navigation: an additional 卷五 section;
- status of that fifth section: editorially presented supplementary material whose precise physical witness and date must be established passage by passage.

This resolves the earlier Round 7 claim that the site showed 卷六/卷七: inspection of the actual page shows 卷一–卷五. The earlier note was incorrect and is superseded here.

## 3. Explicit editorial interventions / 编校说明明确披露的干预

The transcription's own preface states:
1. Feng Yi's earlier draft used the Wanli *Jielan* as its base but also combined readings from *Zi Wei Dou Shu Quan Shu* and *Zi Wei Dou Shu Quan Ji*; in juan 3, an original chart was replaced with a modern computer-generated chart.
2. The later Xinyitang editorial team reworked the draft using two identified Qing editions: Wenchengtang *Quan Shu* and Lianyuange *Quan Ji*.
3. The original *Jielan* is missing its final leaves. Missing text was supplied according to the original contents from the Lianyuange *Quan Ji* and marked with square brackets.
4. Variant graphs in the original were normalized to common forms without recording every change.
5. Damaged or illegible graphs are represented with □.
6. The punctuation follows the earlier editor's sentence segmentation and is not a strict modern punctuation system.
7. Several named sections absent from *Jielan*—including *Taiwei fu bing zhujie*, *Tanxing yaolun*, *Cuyao liuwen duan* and *Baizi qianjin jue*—were imported from *Quan Shu* and *Quan Ji*.

These are first-order editorial disclosures, not inferred defects.

## 4. Authorship and dating cautions / 作者归属与年代限制

The page's editorial note itself quotes a colophon-style comment questioning the attribution to Chen Tuan and describing it as a false attribution. The page also reproduces a preface dated Wanli xinsi (1581). Neither statement alone proves the full textual history: attribution, preface authenticity, printing date and surviving copy history must remain separate bibliographic questions.

Do not treat the traditional title attribution “Chen Tuan authored; Bai Yuchan supplemented” as established authorship.

## 5. Passage-level data model / 逐段记录字段

For every proposed rule passage, record:
- digital section and paragraph locator;
- claimed original juan and page/leaf, if known;
- whether the passage is visible in the 1581 facsimile, supplied from *Quan Ji*, or imported from *Quan Shu*;
- whether the graph is normalized, restored, damaged or editorially punctuated;
- exact parallel passage and witness in each comparator edition;
- image and transcription confidence;
- whether the passage is a computational placement instruction or interpretive prose.

No formula can be promoted to a historical *Jielan* rule until its presence in the original 1581 witness is established.

## 6. Current conclusion / 当前结论

The digital transcription is a composite scholarly reading text, not a clean surrogate for the 1581 imprint. Its own notes disclose cross-witness harmonization, modern chart replacement, normalization, missing final leaves and imported sections. It remains valuable as a finding aid and editorial witness. It is not sufficient on its own to approve a Zi Wei placement algorithm.

## 7. References / 参考资料

1. *Zi Wei Dou Shu Jielan* digital transcription and editorial preface, inspected lines 10–15, 43–76 and 107 onward: https://tool.shixingji.club/library/ziweidoushujielan
2. Xinyitang facsimile-plus-collation edition description, including the claim that the work is a four-juan, four-volume Wanli 9 imprint and that the original pages are reproduced in colour: https://www.ncc.com.tw/books/goods.php?id=12865&to_cn=1
3. Third-party bibliographic lead, *Xin Ke Zuǎnji Ziwei Doushu Jielan*: https://www.guoxuedashi.com/shumu/483070s.html — catalogue lead only, not a holding institution's authority record.

## Revision history / 修订记录

- 2026-12-13 — v0.1: Corrected the earlier mistaken 卷六/卷七 note; distinguished the four-juan bibliographic description from the site's fifth supplementary section; documented the editor's explicit cross-witness interventions.
