# 《紫微斗数捷览》及相关文本见证档案

**Source family ID:** ZIWEI-JIELAN-WITNESS-FAMILY  
**Snapshot date:** 2026-11-29  
**Status:** Edition descriptions and editorial layers documented; original Ming facsimile not inspected page-by-page; no production school selected.

## 1. Why textual witnesses must remain separate

The project has identified several related but non-identical textual objects. They must not be merged into a generic “classical Zi Wei” source:

1. 《新刻纂集紫微斗数捷览》 — a Ming Wanli 9 (1581) printed edition as described by modern publishers/catalogues.
2. 《紫微斗数全书》 — later printed textual witness(es), including a Qing Wenchengtang edition used by a modern editor.
3. 《紫微斗数全集》 — a separate textual witness, including a Qing Lianyuange edition used by a modern editor.
4. Modern online editorial transcription — a composite, normalized, punctuated text that may supplement damaged or missing passages from other witnesses.

Shared subject matter or similar chapter titles do not establish textual identity.

## 2. 2016 publisher edition

Publisher: 心一堂  
Official product page: https://publish.sunyata.hk/product/972.html  
ISBN: 9789888317127  
Publication year: 2016  
Description: two-volume set; upper volume is a colour facsimile of the old book; lower volume is a modern rearranged and punctuated edition; total pagination is described differently across listings (436 or 462 pages), so the exact physical pagination should be verified from the actual copy.

Publisher description states that the base is a Wanli 9 (1581) Jinling Wangshi Luochuan printed edition and describes it as the only surviving Ming printed Zi Wei Doushu ancient book. This is a publisher's claim, not an independently completed census of all surviving copies.

Additional commercial listings:
- Google Play Books: https://play.google.com/store/books/details?id=rZRcCwAAQBAJ
- Showwe POD: https://store.showwe.tw/books.aspx?b=10580
- Star Bridge listing: https://www.ncc.com.tw/books/goods.php?id=12865&to_cn=1

The listings provide edition and product descriptions and a sample/purchase route. The project has not obtained the original colour facsimile pages or established that the current free sample includes the pages needed for textual collation.

## 3. Modern editorial online text

Online text:
https://tool.shixingji.club/library/ziweidoushujielan

Its editorial notes describe several interventions:
- the old book's final pages are damaged/missing;
- some missing content is supplemented from the Lianyuange edition of 《紫微斗数全集》 according to the table of contents;
- variant/archaic characters are normalized to common forms;
- illegible, missing, or blurred characters are represented by a square placeholder;
- punctuation and sentence divisions are editorial;
- some chapters not present in 《捷览》 are supplied from 《全书》 or 《全集》;
- earlier drafts combined materials from multiple witnesses and included modern computer-chart modifications; the online text was revised in March 2025.

Therefore the online text is useful as an editorial reading aid and a discovery index, but it is not a diplomatic transcription of the Ming print.

## 4. Required textual-layer labels

Every future extracted passage must carry one of these labels:

| Label | Meaning |
|---|---|
| `jielan_main_text_transcribed_editorially` | Passage presented as main Jielan text, but not yet checked against original facsimile |
| `bracketed_supplement_from_quanji` | Editorial supplement sourced from 《全集》 |
| `supplement_from_quanshu_or_quanji` | Material added from another textual witness |
| `normalized_variant_character` | Character form normalized by editor |
| `illegible_or_damaged_character` | Unreadable/damaged character placeholder |
| `editorial_punctuation_or_reconstruction` | Punctuation, sentence division, or reconstruction added by editor |

Do not strip these labels when extracting formulas or rules.

## 5. Rule extraction status

The project's existing comparison dossier is a secondary-source-assisted candidate extraction. It compares commonly used 十四主星 material with separate 十八飛星 material and lists differences and verification requirements.

No school profile has been selected. No production Zi Wei chart calculation is enabled. No formula from the online composite text should be promoted directly to production without:
1. checking the original Jielan facsimile page;
2. identifying which textual witness contains the passage;
3. recording variants and editorial supplements;
4. comparing independent editions and modern scholarship;
5. documenting school/tradition boundaries;
6. creating reproducible chart fixtures.

## 6. Existing repository assets

- `docs/ZIWEI_SOURCE_REGISTER_V0.1.md` — source discovery and witness metadata.
- `docs/ZIWEI_RULE_COMPARISON_V0.2.md` — provisional rule comparison and unresolved questions.
- `docs/ZIWEI_RULESET_RESEARCH_V0.1.md` — research framework and governance boundary.
- `docs/ZIWEI_JIELAN_FACSIMILE_ACCESS_NOTE_V0.1.md` — publisher/sample access investigation.
- `packages/engines-ziwei/src/research-sources.ts` — structured source records.
- `packages/engines-ziwei/src/iiif-manifest.ts` and `iiif-collation.ts` — digital image collation infrastructure and tests.

## 7. Unresolved questions

- Can the project obtain a lawful inspectable copy of the 2016 original colour facsimile?
- Does the Google Play sample expose any relevant original facsimile pages, or only front matter?
- What is the exact page/leaf count and original collation of the 1581 witness?
- Which passages are main Jielan text and which are supplements?
- What are the exact differences between Jielan, Quanshu, and Quanji?
- Which Zi Wei tradition should the product eventually implement, if any?

## 8. Core references

- 心一堂 official product page — PUBLISHER-DESCRIPTION.
- Google Play Books and Showwe — commercial edition/sample metadata.
- Shixingji online text — EDITORIAL-TEXT, not original facsimile.
- Existing repository source register and comparison dossier — project research artifacts, subject to future revision.
