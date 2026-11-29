# Zi Wei Doushu Rule Extraction and Verification Map / 紫微斗数规则提取与验证地图

**Snapshot:** 2026-11-29  
**Status:** Secondary-source-assisted candidate extraction; no selected school, no validated chart profile, production calculation disabled.

## 1. System boundary

The project must preserve at least two distinct historical/technical systems as separate profiles:
- **十四主星 / 《紫微斗數全書》 line:** reported procedures based on 五行局, lunar birth day, 紫微/天府 and the fourteen principal stars, plus auxiliary stars, 四化 and limit layers.
- **十八飛星 / 《續道藏》 three-volume material:** a distinct corpus with different star group and 命身宮 procedures.

Shared star names do not prove shared placement algorithms. A future implementation may support multiple profiles, but must not blend their formulas into a single default.

## 2. Main evidence objects and their roles

| Evidence object | What it can currently support | What it cannot currently prove |
|---|---|---|
| National Archives of Japan catalogue item for 《新鋟希夷陳先生紫微斗数全書》, request no. 子060-0001 | Item-level catalogue metadata: two booklets, seven volumes, catalogued attribution | Authorship as historical fact; unrestricted remote access |
| NAJ IIIF manifests for upper/lower booklets | Digital object sequence and image identifiers | Original foliation or textual rule correctness without page collation |
| 266-image third-party facsimile reader | Page-image inspection candidate and image provenance/checksum claims | Independent institutional witness; complete foliation reconstruction |
| Wikisource fixed revision 1963110, 《全書》卷二 | Searchable passage locator and electronic reading text | Identified print base or character-level agreement with Ming facsimile |
| 1607 《續道藏》 volumes 167–169 metadata | Separate 十八飛星 corpus identity lead | Its detailed rules without page-level reading |
| 2016 心一堂 《捷覽》 two-volume publication description | Publisher's description of colour facsimile + edited text | That this project owns/inspected the book or that a free sample contains required pages |
| Shixingji online 《捷覽》 text | Editorial reading aid and chapter discovery | Diplomatic Ming text; supplements and normalized glyphs are not original readings |

The fuller bibliographic and witness record is in [Jielan textual witnesses](JIELAN_TEXTUAL_WITNESSES.md), [source register](../../../docs/ZIWEI_SOURCE_REGISTER_V0.1.md), and [facsimile access note](../../../docs/ZIWEI_JIELAN_FACSIMILE_ACCESS_NOTE_V0.1.md).

## 3. Candidate rule map — 十四主星 / 《全書》 reading

The following are candidate extractions recorded in [ZIWEI_RULE_COMPARISON_V0.2.md](../../../docs/ZIWEI_RULE_COMPARISON_V0.2.md). They are summarized here to make the dependencies visible; they are not approved implementation rules.

| Rule area | Reported candidate procedure | Required verification |
|---|---|---|
| 命宮 / 身宮 | Start from 寅 for lunar month; count month forward; count birth shichen backward for 命宮 and forward for 身宮 | Verify exact text, month convention, leap month, time-boundary treatment |
| 闰月 | Cited 《全書》 reading reportedly uses the following month | Inspect the corresponding original leaf; compare editions; do not substitute modern split-month rules |
| 十二宮 | Twelve palaces arranged backward from 命宮; historical label 妻妾 appears in the cited sequence | Verify exact wording/order; separate historical labels from modern UI labels |
| 五行局 | Derive 命宮 stem by 五虎遁, combine with branch, read 纳音, map to 水二/木三/金四/土五/火六局 | Verify full 60-pair 纳音 table and five bureau mappings |
| 紫微 placement | Divide lunar day by bureau number; round quotient upward by borrowing days; move from 寅; odd/even borrowing determines direction | Transcribe all five original placement diagrams and reconcile all 150 bureau/day cells, including three reported discrepancies |
| 天府 / fourteen main stars | 天府 reportedly placed symmetrically relative to 紫微 around 寅申 axis; remaining stars follow two ordered sequences | Compare every offset and sequence against source diagrams and all 12 placements |
| Auxiliary stars | Individual rules depend on hour, month, year stem/branch, 命宮, or combinations | Every star requires its own rule ID, input dependencies, direction and boundary fixtures |
| 生年四化 | Ten-stem table for 化祿、化權、化科、化忌 | Preserve reported 庚、壬 variants; do not blend tables from different witnesses |
| 大限 | Starts at 命宮; 五行局 number is reported as starting age; direction depends on 陽男/陰女 vs 陰男/陽女 | Verify age convention, endpoints, direction and source wording |
| 小限 / 流年 | Separate sex/year-branch and annual transformation/auxiliary-star procedures | Verify as independent layers; do not reuse BaZi Da Yun assumptions |

### Critical finite-state test

The modern technical study reports comparing 150 紫微 placement cells (five bureaus × thirty lunar days), with 147 matching and three suspected transcription omissions/corruptions. This report is a secondary-source claim. The project must independently transcribe all five diagrams and account for every one of the 150 cells before any placement algorithm can be considered validated.

## 4. Variant ledger to preserve

At minimum, retain these issues as explicit alternatives:
- Leap-month handling: following-month reading versus other modern conventions.
- Twelve-palace historical terms: 妻妾 versus later labels such as 夫妻; 相貌 / 子息 variants in a reported manuscript.
- Four transformations: reported 庚年 and 壬年 differences across textual witnesses and modern practice.
- Auxiliary-star direction: at least one cited 火星 / 鈴星 passage reportedly gives a starting palace without explicit count direction.
- Main-star placement: three of 150 cells reported as discrepant in the modern study.
- 廟旺 / star-strength tables: edition and school-specific differences must not be normalized without evidence.

A variant record must include witness ID, exact passage/page, original reading, normalized reading, editor intervention, and decision status.

## 5. Source lineage and independence

The same Wikisource text reproduced on multiple websites remains one electronic-text lineage. The 266-image reader is a derivative facsimile route associated with the NAJ item; it is not a second physical witness. Catalogue metadata, IIIF manifest, and page image are different evidence layers for the same archival object, not three independent textual witnesses.

The engine's `lineageId` field exists to prevent a naïve count of URLs as independent evidence. Human provenance review remains mandatory.

## 6. Required review pipeline

For each rule:
1. Identify exact physical edition and digital object.
2. Record page image ID, original folio if known, checksum and image dimensions.
3. Produce a diplomatic transcription preserving original glyphs and line breaks.
4. Produce a separate normalized reading.
5. Mark supplements, illegible text, punctuation and reconstructed text explicitly.
6. Compare independent manuscripts/editions where available.
7. Convert the rule into pseudocode with explicit inputs and boundary cases.
8. Generate fixtures from source examples and exhaustive finite-state tables.
9. Record variants and choose a named school profile only through explicit approval.
10. Have a domain reviewer assess the evidence; code validation alone is insufficient.

## 7. Software contract already present

The current `packages/engines-ziwei/src/ruleset.ts` defines 16 required decisions:
- textual_basis
- school_identity
- calendar_input
- leap_month
- birth_time
- solar_time_policy
- day_boundary
- life_body_palaces
- five_element_bureau
- ziwei_tianfu_placement
- main_auxiliary_stars
- four_transformations
- twelve_palaces
- decade_limits
- annual_layers
- interpretation_sources

The manifest validator checks structural integrity (unique IDs, valid HTTPS URLs and dates, edition references, source linkage for selected decisions). Its strongest result is `candidate_for_domain_review`. It does not determine textual accuracy, source authority, witness independence, doctrinal correctness, or production readiness.

## 8. Current release gate

| Gate | State |
|---|---|
| Named school selected | No |
| Exact source edition fully collated | No |
| 命宮 / 身宮 approved | No |
| 五行局 and 150 紫微 placements approved | No |
| Main and auxiliary star rules approved | No |
| 四化 variants resolved | No |
| 大限 / 小限 / 流年 approved | No |
| Independently reviewed golden charts | None approved |
| Production chart calculation | Disabled |

## 9. Core references

- [Rule comparison V0.2](../../../docs/ZIWEI_RULE_COMPARISON_V0.2.md)
- [Ruleset research V0.1](../../../docs/ZIWEI_RULESET_RESEARCH_V0.1.md)
- [Source register V0.1](../../../docs/ZIWEI_SOURCE_REGISTER_V0.1.md)
- [Jielan textual witnesses](JIELAN_TEXTUAL_WITNESSES.md)
- National Archives of Japan catalogue: https://www.digital.archives.go.jp/file/1078787
- National Archives of Japan viewer: https://www.digital.archives.go.jp/img/1078787
- NAJ upper booklet IIIF manifest: https://www.digital.archives.go.jp/api/iiif/4468520/manifest.json
- NAJ lower booklet IIIF manifest: https://www.digital.archives.go.jp/api/iiif/4469314/manifest.json
- Wikisource fixed revision 1963110, 《紫微斗數全書》卷二: https://zh.wikisource.org/wiki/紫微斗數全書/卷二
- 1607 《續道藏》 volumes 167–169 metadata: https://commons.wikimedia.org/wiki/File:NLC892-411999007380-139580_%E7%BA%8C%E9%81%93%E8%97%8F_%E7%AC%AC167%E5%86%8A.pdf

