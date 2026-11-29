# BaZi Engine Research and Validation Map / 八字引擎研究与验证地图

**Snapshot:** 2026-11-29  
**Purpose:** Connect the project's confirmed BaZi conventions, executable research modules, historical evidence, and production gates.  
**Status:** Engineering implementation exists for several foundations; historical/astronomical authority and edge-case validation remain incomplete.

## 1. How to read this document

This is a research-to-code map, not a replacement for the binding convention baseline in [BaZi Ruleset V1.0](../../../docs/BAZI_RULESET_V1.0.md). The ruleset records user-confirmed conventions. This map records what the repository currently implements and what the tests do or do not establish.

A passing test demonstrates that code behaves consistently with a specified fixture. It does not prove that the fixture represents the historically correct school or source.

## 2. Confirmed convention groups and their engineering dependencies

| Convention group | Confirmed project policy | Main implementation dependency | Remaining evidence / decision gate |
|---|---|---|---|
| 大运起运 | 3 days = 1 year; 1 day = 4 months; 1 shichen = 10 days; direction by year-stem polarity and gender convention | Jie-boundary interval, fractional conversion, calendar arithmetic | Fractional remainder conversion, sub-shichen interval, Gregorian date arithmetic, first-cycle ordering |
| Birth time / 视太阳时 | IANA historical zone rules; AST; longitude and latitude required; civil and AST branches retained separately | Wall-time resolver, longitude correction, equation of time | Pinned tzdb provenance, DST ambiguity policy, ephemeris/time-scale validation, historical coordinate/time uncertainty |
| 干支历法 | Year changes at actual 立春 instant; month at twelve Jie; JDN day calculation; local civil midnight boundary; twelve double-hours | Solar-term instant provider, JDN, stem/branch tables, Five Tigers/Five Rats | Astronomical dataset validation, cycle anchor, historical golden fixtures, boundary tests |
| 藏干 | Preserve main, middle, residual Qi | Branch-to-hidden-stem data model | Source lineage and school-specific variant audit |
| 十神 | Day Master + generating/controlling element relation + Yin/Yang polarity | Stem polarity and Five-Element relation tables | Exhaustive truth-table review and source attribution |
| 地支关系 | Detect 六合、三合、半合、三会、六冲、刑、害、破 independently | Relation detection tables | School-specific interpretation and transformation rules must remain separate |
| Analysis | Traditional 旺衰、月令取格、综合用神喜忌 are named analysis layers | Versioned interpretation policies | No silent blending of schools; domain review required |

## 3. Time-zone and solar-time pipeline

### 3.1 Civil wall time

The current resolver uses the host runtime's ECMAScript `Intl.DateTimeFormat` / ICU time-zone data. It records:
- requested IANA identifier;
- canonicalized identifier;
- resolved locale, calendar, numbering system, and hour cycle;
- explicit `tzDatabaseVersion: null` and status `not_exposed_by_ecmascript_intl`.

This is preferable to inventing a tzdb version. The exact IANA database release is not exposed by the current runtime interface. A reproducible production deployment will need a pinned runtime/container or a separately versioned time-zone provider.

### 3.2 Equation of Time

The current solar-time utility is a research-stage NOAA fractional-year approximation:
- longitude correction is east-positive at four minutes per degree;
- Local Mean Solar Time = UTC + longitude correction;
- Apparent Solar Time = Local Mean Solar Time + Equation of Time;
- date rollover and validation are represented explicitly.

It is not a production ephemeris. It needs benchmarking against a selected authoritative ephemeris, fixed time-scale conventions, and historical test fixtures. Civil time remains a separate branch; do not apply DST twice or overwrite civil time with AST.

## 4. Day-pillar date boundary and JDN

The implemented `resolveDayPillarDate(date, localTime)` applies the project-confirmed convention:
- 23:00–23:59 → preceding Gregorian civil date;
- 00:00–00:59 → supplied Gregorian civil date;
- other valid times → supplied Gregorian civil date.

It returns the input date, resolved day-pillar date, and integer JDN. Tests cover midnight boundaries, date/month/year rollover, leap-day rollover, and invalid input.

**Important limitation:** this resolver does not itself establish the absolute sexagenary-cycle anchor. JDN arithmetic, cycle-index mapping, and historical convention approval are separate gates.

## 5. Day-cycle reference-fixture gate

The code's `validateDayCycleReferenceFixtures` requires:
- at least two fixtures;
- at least two distinct `sourceDerivationGroup` labels;
- same Gregorian civil date, JDN, and cycle index across fixtures;
- valid date/JDN convention and traceable source metadata.

The result is named `candidate_supported`, not “historically validated”. The derivation-group labels are metadata claims and must be checked by a human. Two websites copying one table are not two independent witnesses.

## 6. Long-range historical cross-check: Spring and Autumn eclipse

The repository encodes the Chunqiu Duke Yin, year 3 entry:

> 春，王二月，己巳，日有食之。

The primary transmitted text records the cyclical day 己巳. Historical-astronomy scholarship reconstructs the eclipse as 22 February 720 BCE in the Julian calendar. The implementation converts 720 BCE to astronomical year -719 (no year zero), computes the Julian JDN, and compares the result against a modern cycle anchor of 1949-10-01 (JDN 2,433,191; index 0).

The code's arithmetic assertion checks:
- Julian JDN = 1,458,496;
- computed cycle index = 5;
- stem/branch = 己巳.

### Evidence interpretation

This is a valuable long-range corroboration candidate because the historical chronicle supplies a day-cycle label and astronomy scholarship supplies an independently reconstructed Julian date. It is still one event, not a complete day-cycle table or proof of every calendar boundary convention.

Sources recorded in code:
- 《春秋左传·隐公三年》 transmitted text: https://ctext.org/chun-qiu-zuo-zhuan/yin-gong-san-nian/ens
- F. Richard Stephenson & Kevin K. C. Yau, “Astronomical Records in the Ch'un-ch'iu Chronicle,” *Journal for the History of Astronomy* 23 (1992): https://caeno.org/pdf/Stephenson_Yau%20Chun%20chiu.pdf
- “Solar Eclipses in the First Half of the Chunqiu Period,” *Publications of the Astronomical Society of Japan* 62(3) (2010): https://doi.org/10.1093/pasj/62.3.797

Limitations:
- the primary chronicle does not itself print the Julian date;
- the date is a scholarly historical/astronomical reconstruction;
- eclipse visibility and Delta-T assumptions belong to the historical astronomy evidence;
- this check does not alter the project's local-civil-midnight day-boundary convention;
- this single event does not replace multiple independent anchor references.

## 7. 1590 and 1861 source candidates: what they can currently prove

### 1590 Wanli 18 calendar

The source dossier and code candidate record identify catalogue routes, including NLC `FB.108.15(7)` and 2007 facsimile Volume 4, p.195. The original daily page and Ganzhi cell have not been collated. It currently contributes **zero** independent historical day-cycle gate credit.

See [1590 dossier](wanli-1590/RESEARCH_DOSSIER.md).

### 1861 Taiping calendar

The source dossier and code candidate record preserve NYPL item metadata and partial image readings. One image fragment visibly provides day numbers, Heavenly Stems, and 28 lunar mansions for days 8–15, but not Earthly Branches, month heading, folio, or Gregorian date mapping. A separate group of thumbnail fragments is also recorded. None is a complete day-Ganzhi transcription.

The candidate 乙丑 for Taiping month 10 day 1 / 1861-11-11 remains a secondary-source/calendar-structure reconstruction, not a directly transcribed primary-source cell. It currently contributes **zero** independent historical day-cycle gate credit.

See [1861 dossier](taiping-1861/RESEARCH_DOSSIER.md).

## 8. Test and evidence status

| Component | What current tests can establish | What they cannot establish |
|---|---|---|
| Gregorian/JDN conversion | Arithmetic and date-range consistency | Historical calendar correctness |
| Day-pillar date resolver | Project's 23:00 / 00:00 boundary behavior | Correct absolute sexagenary anchor |
| Day-cycle fixture validator | Metadata, JDN, and cross-fixture agreement | True independence or source authority |
| 720 BCE eclipse cross-check | Arithmetic agreement with a published historical candidate | A complete historical day-cycle model |
| 1590 candidate record | Source lead and metadata structure | Original daily calendar content |
| 1861 candidate record | Catalogue and partial fragment provenance | Month/date mapping or full Ganzhi cells |
| Solar-time approximation | Formula pipeline and input validation | Ephemeris-grade accuracy |

## 9. Production promotion checklist

Do not enable historical day-cycle calculation until:
1. the selected civil-date/JDN convention is explicit;
2. the cycle anchor is supported by at least two genuinely independent source derivation groups;
3. each source's edition, page, date basis, and reading are documented;
4. historical calendar conversion is separated from Julian/Gregorian civil-date conversion;
5. the 720 BCE eclipse case and additional independent references are reviewed;
6. boundary and leap-year fixtures pass;
7. a domain reviewer approves the evidence package.

Do not enable AST-dependent chart calculation until the ephemeris, time scale, zone-data provenance, and historical-location policy are fixed.

## 10. Source-code traceability

Primary code records:
- `packages/engines-bazi/src/day-cycle-fixtures.ts`
- `packages/engines-bazi/src/historical-day-cycle-cross-check.ts`
- `packages/engines-bazi/src/tensho-1590-primary-source-candidates.ts`
- `packages/engines-bazi/src/taiping-1861-primary-source-candidate.ts`
- `docs/BAZI_RULESET_V1.0.md`

The source code is part of the research record, but this document is the human-readable explanation of the current validation boundary.
