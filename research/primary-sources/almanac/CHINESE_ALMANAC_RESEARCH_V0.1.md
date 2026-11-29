# Chinese Almanac / Tongshu: Historical Layers, Calendar Computation, and Engine Boundaries
# 中国历书／通书：历史层次、历法计算与引擎边界

**Research version / 研究版本:** 0.1  
**Snapshot / 截止日期:** 2026-11-29  
**Status / 状态:** Research baseline; no production rule approval. / 研究基线；不代表生产规则已获批准。  
**Evidence policy / 证据政策:** Distinguish institutional records, historical text witnesses, modern scholarship, modern astronomical reconstruction, and uninspected leads. / 区分机构目录、历史文本见证、现代学术研究、现代天文重建与尚未检查的线索。

---

## 1. Executive finding / 核心结论

A Chinese almanac query must not be modelled as one undifferentiated lookup of a date and a list of “auspicious/inauspicious” activities. The historical and technical evidence points to at least three independently versioned layers:

中国历书查询不能被建模为“输入日期，返回一组宜忌”的单一查表操作。历史与技术证据至少要求区分三个可独立版本化的层次：

1. **Astronomical and civil-calendar layer / 天文与民用历法层** — new moons (朔), lunar-month boundaries, solar terms (节气／中气), leap-month placement, Gregorian conversion, sexagenary day labels, and local time-zone interpretation.  
   **天文与民用历法层**：朔、农历月界、节气与中气、闰月安排、公农历转换、干支日标签，以及当地时区解释。
2. **Rule-text and date-selection layer / 规则文本与择日层** — day officers (建除), spirits and directional rules (神煞／方位), activity-specific selection rules, and the historical text or ruleset from which each rule is derived.  
   **规则文本与择日层**：建除十二神、神煞与方位规则、按事项区分的择日规则，以及每条规则所依据的历史文本或规则集。
3. **Regional publication and editorial layer / 地域出版与编辑层** — a named edition, compiler/publisher, region, year, language, local conventions, corrections, and the permitted data source.  
   **地域出版与编辑层**：明确的版本、编者／出版者、地区、年份、语言、地方惯例、勘误记录及获准使用的数据来源。

These layers interact, but they are not interchangeable. A correct astronomical date does not prove an activity rule; a rule in one Qing official compilation does not prove that all regional household Tongshu used it; and a contemporary commercial calendar is not a transparent reproduction of an ancient source.

这些层次会相互关联，但不能互相替代。天文日期正确，不代表宜忌规则正确；清代某部官修书中的规则，不代表所有地区的民间通书都采用该规则；现代商业黄历也不能被视为古代文献的透明复制品。

**Current project decision / 当前项目决定:** Keep the Almanac engine `not_implemented`. Research may define contracts and evidence requirements, but no general “yi/ji” output is authorized until an edition, region, rule lineage, and data licence are approved.  
**当前项目决定：**历书引擎继续保持 `not_implemented`。研究阶段可以定义接口与证据要求，但在版本、地区、规则谱系和数据许可获批前，不得输出通用“宜／忌”。

## 2. Terminology and scope / 术语与范围

| Term / 术语 | Working meaning / 本项目暂定含义 |
|---|---|
| 历法 / Calendar system | Rules and calculations that map astronomical events and civil dates into a calendar. / 将天文事件与民用日期映射为历日的规则与计算体系。 |
| 历日 / Almanac date entry | A dated entry containing calendar labels and possibly astronomical or administrative information. / 包含历法标签，并可能含天文或行政信息的日期条目。 |
| 通书 / Tongshu | A broad household reference tradition that may combine calendar data, date-selection rules, practical knowledge, and other reference material. / 一种广义家用参考书传统，可能综合历日、择日规则、实用知识及其他参考资料。 |
| 黄历／皇历 / Huangli | Modern and historical labels used for almanac products; the exact contents depend on period and edition. / 历史及现代历书产品使用的名称，具体内容取决于时代与版本。 |
| 朔 / New moon | Astronomical conjunction of Sun and Moon; calendar assignment to a civil date depends on the selected time standard and locale. / 日月合朔的天文时刻；归入哪一个民用日期取决于采用的时间标准与地区。 |
| 中气 / Major solar term | One of the twelve principal solar terms, conventionally separated by 30° of solar ecliptic longitude in the modern fixed-longitude system. / 十二个中气之一；在现代定气体系中相邻中气的太阳黄经相差30°。 |
| 无中置闰 / Leap month without a major solar term | A common lunisolar rule assigning a leap month to a lunar month without a major solar term, subject to the calendar system's full month-numbering rules. / 常见阴阳合历规则：将不含中气的朔望月置为闰月，但仍须服从该历法完整的月序规则。 |
| 建除十二神 / Twelve Jianchu officers | A traditional twelve-state day cycle associated with month/day branches and date-selection literature; the exact mapping and meanings require source-specific verification. / 与月支、日支及择日文献相关的十二日循环；具体推排方式和含义必须按来源核验。 |
| 神煞 / Shen-sha | Named calendrical or cosmological agents used by some selection systems; membership and rules vary across texts. / 部分择日体系使用的神煞名称；不同文本的成员与规则并不一致。 |

The word “almanac” in this dossier is therefore not synonymous with “fortune prediction”. It describes a family of historical publications and computational/selection practices.  
因此，本档案中的“历书”不等同于“命运预测”，而是指一类历史出版物及其历法计算、择日实践。

## 3. Historical evidence and textual layers / 历史证据与文本层次

### 3.1 Early calendrical computation is not the same as a modern Tongshu / 早期历算不等同于现代通书

Historical calendrical treatises such as the *Han shu* 律曆志 and *Song shu* 律曆志 preserve computational procedures for new moons, solar terms, and intercalation. The online Chinese Text Project transcription of *Song shu* includes a solar-term procedure and a statement that leap-month placement is governed by the absence of a zhongqi (无中气). This is evidence for a historical calendrical rule in that textual tradition; it is not evidence that every later almanac edition used an identical algorithm or epoch.

《汉书·律历志》《宋书·律历志》等历算文献保存了推朔、推节气及置闰的计算方法。中国哲学书电子化计划所载《宋书》文本包含推二十四气术，并记载以“无中气”判断闰月位置。这可以作为该历史文本传统中历算规则的证据，但不能据此认定所有后世历书版本都采用完全相同的算法、历元或参数。

### 3.2 Ming Datong calendar as an institutional calendar / 明代大统历作为国家历法

The *Datong li* 大统历 belongs to the Ming state calendrical tradition and is historically related to the Yuan *Shoushi li* 授时历. A modern peer-reviewed study of its use in Korea describes the Datong system as fundamentally based on Shoushi methods, while also showing that adoption dates and actual usage require comparison between historical records, extant almanacs, and recalculation. This is an important methodological warning: a calendar name in a chronicle is not by itself proof of the exact dates printed in a surviving almanac.

《大统历》属于明代国家历法传统，在历算方法上与元代《授时历》存在承继关系。一篇关于大统历在朝鲜使用时期的现代同行评审研究指出，大统历的基础方法源自《授时历》，同时强调其实际施行年代需要结合史籍、存世历书与重新计算进行核对。这提供了重要的方法论提醒：史书中出现某一历法名称，并不能单独证明某份存世历书的具体日期内容。

A later historical compilation records that the Ming Qintianjian 欽天監 had departments including astronomy, clepsydra/timekeeping, Datong calendar, and Huihui calendar, and that it produced the *Datong minli* 大統民曆 among other works. This is useful institutional context, but the page is a later compilation/transcription, not a directly inspected Ming administrative original.

一部后出的历史汇编记载，明代钦天监设有天文、漏刻、大统历、回回历等科，并编造《大统民历》等文献。这可用于理解制度背景，但该页面属于后出汇编的转录文本，并非本项目直接检查过的明代行政原件。

### 3.3 Qing official selection literature: *Qinding Xieji Bianfang Shu* / 清代官修择日文献：《钦定协纪辨方书》

The 36-juan *Qinding Xieji Bianfang Shu* 欽定協紀辨方書 is a major Qing official compilation concerned with date and direction selection. Its Siku Quanshu transcription preserves a preface and a table of contents. The preface criticizes contradictory and accumulated popular selection claims and frames the compilation as an attempt to examine and correct the older *Xuanze Tongshu* 選擇通書. The catalogue structure separates foundational theory, interpretive examples, ready-reference tables, yi/ji 宜忌, uses 用事, annual/monthly/daily tables, application, appendices, and correction of errors.

三十六卷本《钦定协纪辨方书》是清代重要的官修择日文献。其《四库全书》转录本保存了序文与目录。序文批评民间择日说法长期累积、彼此矛盾，并将该书定位为考订、纠正旧《选择通书》的工作。目录结构将本原、义例、立成、宜忌、用事、年表、月表、日表、利用、附录及辨讹分别编排。

This structure is crucial for software design: “yi/ji” is not a free-floating tag list. It is downstream of a particular body of theory, tables, temporal indexing, and activity definitions. The same book also records its own disagreement with earlier practices, proving that “traditional rule” is not a single timeless consensus.

这一结构对软件设计非常关键：“宜／忌”不是脱离上下文的标签集合，而是依赖特定理论、表格、时间索引及事项定义的下游结果。该书还明确记录了它对旧有做法的修正，说明所谓“传统规则”并非一个跨时代不变的统一共识。

**Evidence limitation / 证据限制:** The current web-accessible text is a Siku Quanshu transcription hosted by Wikisource. It is useful for navigation and preliminary textual analysis, but it is not a facsimile collation of the original Qianlong-era printed or manuscript witnesses. The project has not completed a page-image collation.  
**证据限制：**目前可访问的文本是维基文库所载《四库全书》转录本，可用于定位和初步文本分析，但并非乾隆时期原刻本或抄本的影像校勘。本项目尚未完成逐页影像核对。

### 3.4 Private and household Tongshu / 民间与家用通书

Yi-long Huang's 1996 article, “Tong Shu: The Fusion of Astronomy and Society in Late Imperial China”, describes Qing household Tongshu as privately compiled publications that combined calendar information with auspicious explanations and practical reference material. Its abstract also describes interaction between official calendar-making and private almanac production: private editors invoked official astronomy and selection texts, while official calendars could partially assimilate popular contents and forms.

黄一龙1996年的论文《Tong Shu: The Fusion of Astronomy and Society in Late Imperial China》指出，清代家用通书常由民间编纂，将历日与择吉解释、实用参考内容结合。论文摘要还描述了官历与民间通书之间的互动：民间编者借用官方天文学及择日文献的权威，而官方历书也可能吸收部分民间内容与形式。

This is a secondary-source abstract, not a full-text examination in this research session. It supports a research hypothesis that Tongshu editions must be studied as social publications with editorial lineages, not merely as neutral containers for a single official algorithm.

本次研究只取得该论文的摘要信息，并未完成全文阅读。它支持一项研究假设：通书版本必须作为具有社会传播与编辑谱系的出版物来研究，而不能仅被视为承载单一官方算法的中性容器。

### 3.5 Older almanac structures and the Jianchu system / 早期历书结构与建除体系

A modern scholarly source hosted by UC Berkeley discusses excavated early almanac materials, including Chu and Qin day-selection systems arranged by Jianchu 建除, with day-type tables and associated prognostications. This demonstrates that day-selection structures have a long and regionally differentiated history. It does not authorize copying the excavated Chu/Qin rules into a modern Tongshu engine or assuming that the later twelve-officer scheme is identical in every period.

加州大学伯克利分校托管的一项现代学术资料讨论了出土早期历书材料，其中包括按建除系统组织的楚、秦日书，包含日型表及相应占辞。这说明择日结构具有较早历史，并存在地域差异。但这并不授权我们把出土楚、秦规则直接复制进现代通书引擎，也不能假设后世建除十二神在所有时期都完全相同。

## 4. Astronomical calendar computation / 天文历法计算

### 4.1 Modern solar-term model / 现代节气模型

The Hong Kong Observatory's bilingual 2022 Almanac explains that the modern 24 solar terms are defined by the Sun's ecliptic longitude at 15-degree intervals. It contrasts the older equal-time approach (平气／恒气) with the fixed-longitude approach (定气) introduced into the official *Shixian li* 時憲曆 in 1645. Under fixed-longitude calculation, the interval between adjacent terms varies approximately from 14.71 to 15.74 days.

香港天文台《2022年年历》的双语说明指出，现代二十四节气按太阳黄经每隔15度定义。它区分了旧式按时间平均分配的“平气／恒气”，以及1645年《时宪历》正式采用的按黄经定点计算的“定气”。在定气体系下，相邻节气间隔约为14.71至15.74天，并非固定15天。

**Engineering implication / 工程含义:** A fixed “every 15 days” rule is not acceptable for modern astronomical solar-term timestamps. Store the event instant, reference time scale, longitude definition, ephemeris/model version, and conversion to the target region's civil time.  
**工程含义：**现代天文节气时刻不能用“每隔15天”近似生成。必须保存事件时刻、参考时间尺度、黄经定义、星历／模型版本，以及转换到目标地区民用时间的结果。

### 4.2 New moons and lunar-month assignment / 朔与农历月归属

A lunar month is associated with a new-moon event, but the event is an instant, whereas a calendar day is a civil-time interval. The same astronomical conjunction can fall on different civil dates under different time zones. Therefore the system must explicitly name its calendar authority/edition and its local time convention before converting an instant to a month start.

一个朔望月与合朔事件相关，但合朔是一个时刻，历日则是一个民用时间区间。同一次天文合朔在不同的时区可能落入不同的民用日期。因此，在将合朔时刻转换为农历月首之前，系统必须明确采用的历法权威／版本与当地时间约定。

The HKO almanac presents new-moon timestamps alongside the lunar date and local calendar pages. It is a useful modern example of separating the astronomical event from its printed civil-date label. It is not evidence for historical Ming or Qing time-conversion conventions.

香港天文台年历会同时列出朔的天文时刻、农历日期及当地日历页面，是现代出版物中区分天文事件与印刷历日标签的良好例子。但它不能作为明清时期时间换算惯例的直接证据。

### 4.3 Leap months and the “no major solar term” rule / 闰月与“无中置闰”

The HKO explanation states that a common Chinese lunisolar arrangement assigns a leap month to a lunar month without a major solar term (中气). This is a useful modern explanatory rule, but production logic must implement the complete selected calendar authority, including month 11/winter-solstice anchoring, month numbering, exceptional cases, time standard, and historical regime changes. “Find a month with no zhongqi and mark it leap” is not a sufficient standalone algorithm specification.

香港天文台说明，一般阴阳合历体系会将不含中气的朔望月置为闰月。这是有用的现代解释，但生产逻辑必须实现所选历法权威的完整规则，包括冬至所在十一月的锚定、月份编号、特殊情况、时间标准及历史历制变化。“找到一个没有中气的月份就标为闰月”并不足以构成完整算法规格。

### 4.4 Sexagenary day labels / 干支日标签

The sexagenary day label is a separate calendrical index that must be validated against an explicitly selected epoch and day-boundary convention. A modern astronomical lunar-calendar conversion table may provide a convenient comparison, but it must be labelled as a modern reconstruction, not silently treated as a historical primary witness. Historical calendar pages should be transcribed independently where image evidence exists, then compared against the modern calculation.

干支日是独立的历日索引，必须依据明确选定的历元与换日规则进行验证。现代天文农历转换表可以作为对照，但必须标注为现代重建，不能悄悄当作历史原始见证。若存在历史历书影像，应先独立转录，再与现代计算结果比较。

## 5. Regional and edition variation / 地域与版本差异

A deployable almanac result needs more than a country code. At minimum, it needs a named regional calendar profile and a named edition or ruleset. Differences may arise from:

可部署的历书结果不能只依赖国家代码。至少需要明确的地区历法配置与具体版本／规则集。差异可能来自：

- **Time zone and civil-date boundary / 时区与民用日期边界:** the same new-moon or solar-term instant can map to different local dates.
- **Calendar authority / 历法权威:** official state calendars, historical dynastic calendars, and modern national or regional conversion services may not be interchangeable.
- **Edition year and compiler / 版本年份与编者:** tables, corrections, omissions, and activity labels can change between annual editions.
- **Selection lineage / 择日规则谱系:** a rule attributed to *Xieji Bianfang Shu* is not automatically the rule used by every publisher or community.
- **Local custom and language / 地方习俗与语言:** terminology and the scope of activities may differ by locality, language, and readership.
- **Commercial editorial additions / 商业编辑增补:** modern products may include proprietary interpretations or additions not found in the historical source.

The current project has not selected a Malaysian, Singaporean, Hong Kong, Taiwanese, or Mainland Chinese commercial almanac edition. No region-specific activity table should be generated by assumption.

本项目目前尚未选定马来西亚、新加坡、香港、台湾或中国大陆的商业通书版本。不得凭假设生成任何地区专属的宜忌表。

## 6. Proposed engine architecture / 建议引擎架构

### 6.1 Separate services and data domains / 服务与数据域分离

| Component / 组件 | Responsibility / 职责 | Must not do / 禁止行为 |
|---|---|---|
| Calendar adapter / 历法适配器 | Convert dates and resolve calendar labels using a named authority and version. / 按指定历法权威与版本转换日期及历法标签。 | Must not generate yi/ji rules. / 不得生成宜忌规则。 |
| Astronomical event provider / 天文事件提供器 | Supply new moons and solar-term instants with model/time-scale provenance. / 提供朔与节气时刻及模型、时间尺度来源。 | Must not decide regional printed date without a declared time zone. / 未声明时区不得决定地区印刷日期。 |
| Day-cycle resolver / 日序解析器 | Resolve sexagenary day and other explicitly approved cycles. / 推算干支日及其他明确获批的日序。 | Must not infer selection suitability. / 不得推断择日吉凶。 |
| Selection ruleset engine / 择日规则引擎 | Evaluate one versioned ruleset against one date and named activity taxonomy. / 对指定日期与事项分类执行版本化规则集。 | Must not mix rule lineages without explicit disclosure. / 不得在未披露的情况下混合不同规则谱系。 |
| Edition renderer / 版本呈现层 | Present outputs using a named region/edition, translations, and editorial notes. / 按指定地区／版本呈现结果、翻译与编辑说明。 | Must not present one edition as universal tradition. / 不得把单一版本呈现为普遍传统。 |
| Provenance ledger / 来源记录层 | Retain source references, version IDs, data hashes, transformations, and uncertainty. / 保存来源、版本号、数据哈希、转换过程与不确定性。 | Must not discard the chain from output back to source. / 不得丢失输出到来源的追溯链。 |

### 6.2 Proposed query and result shape / 建议查询与结果结构

The current code accepts `localDate`, `region`, and `editionId`, but those fields alone do not guarantee reproducibility. The future contract should add or resolve the following metadata:

当前代码只接受 `localDate`、`region` 与 `editionId`，但仅有这些字段不足以保证可复现性。未来接口应补充或解析以下元数据：

- `calendarAuthorityId` and `calendarVersion`
- `timeZone` and `civilDatePolicy`
- `astronomicalDatasetId`, `ephemerisModel`, and `timeScale`
- `selectionRulesetId` and `selectionRulesetVersion`
- `editionPublisher`, `editionYear`, and `language`
- `activityTaxonomyVersion`
- `sourceDatasetLicense` and `sourceDatasetHash`

A result should distinguish:
- `calendarStatus`: complete / partial / unverified / not_implemented
- `selectionStatus`: complete / partial / unverified / not_implemented
- `editionStatus`: identified / unresolved
- `calendarFacts`: lunar date, month length, leap-month status, solar terms, new moon, sexagenary day, each with provenance
- `activityAssessment`: null unless a named approved ruleset and data source exist
- `warnings` and `provenance`

结果必须分别表达历法状态、择日状态与版本状态。若只有历法日期数据而没有获批的择日规则，`activityAssessment` 必须为 null，不能把“未知”伪装成“无禁忌”。

### 6.3 Data entities / 数据实体

| Entity / 实体 | Essential fields / 核心字段 |
|---|---|
| `CalendarAuthority` | id, name, period, regionScope, algorithmVersion, sourceRefs |
| `AstronomicalEvent` | eventType, instant, timeScale, modelId, uncertainty, sourceDatasetId |
| `LunarMonth` | startInstant, localStartDate, monthNumber, leapFlag, majorTermIds, calendarAuthorityId |
| `CalendarDay` | localDate, lunarDate, sexagenaryDay, regionProfileId, calendarVersion |
| `SelectionRuleset` | id, lineage, textEdition, rulesVersion, effectiveScope, approvalStatus |
| `ActivityCategory` | id, canonicalKey, labels, taxonomyVersion |
| `ActivityRule` | rulesetId, activityId, condition, outcome, sourcePassage, confidence |
| `AlmanacEdition` | id, publisher, compiler, editionYear, region, language, licence, datasetHash |
| `SourceWitness` | sourceId, witnessType, catalogueRecord, pageLocator, imageStatus, transcriptionStatus |

No entity should collapse `sourceWitness`, `modernReconstruction`, and `editorialRule` into one undifferentiated “source” field.

任何实体都不得将原始文献见证、现代重建数据与编辑性规则合并成一个含糊的“来源”字段。

## 7. Data licensing and provenance / 数据许可与来源追溯

The project must distinguish the age of a historical work from the rights status of a modern transcription, scan, database, or commercial edition. A public-domain historical text does not automatically make a modern publisher's dataset, typesetting, annotations, translation, or database export free to redistribute.

项目必须区分历史作品的年代与现代转录文本、扫描图像、数据库或商业版本的权利状态。历史原文属于公有领域，并不自动意味着现代出版社的数据集、排版、注释、翻译或数据库导出也可以自由再分发。

Required record for every ingested dataset:
- provider and exact resource URL;
- access date and version/edition;
- licence or terms of use, including redistribution and commercial-use permissions;
- transformation code/version and input checksum;
- whether data was transcribed from an image, copied from a text edition, or generated by a modern algorithm;
- reviewer and verification status;
- known gaps, normalization, and editorial interventions.

每份导入数据都必须记录：提供方与准确网址、访问日期及版本、许可条款、转换代码版本与输入校验值、数据来自影像转录／文本版本／现代算法的哪一种方式、审核者与核验状态，以及已知缺漏、规范化和编辑介入。

## 8. Validation strategy / 验证策略

1. **Calendar authority fixtures / 历法权威测试样例:** choose named historical and modern authorities; test new-moon dates, month starts, leap months, month numbering, and solar-term boundaries separately.
2. **Time-zone fixtures / 时区测试样例:** include events near local midnight and compare at least two time zones; never silently convert UTC to a local calendar date.
3. **Historical witness fixtures / 历史文献见证样例:** transcribe visible original page images with page and line locators; retain uncertain glyphs rather than guessing.
4. **Independent recalculation / 独立重算:** compare the chosen algorithm with independent astronomical or published reference data; record model differences and tolerances.
5. **Rule-text fixtures / 规则文本测试样例:** every rule must cite a specific edition, juan/section/page, activity definition, and effective condition.
6. **Edition comparison / 版本比较:** compare at least two editions before claiming regional or cross-edition invariance.
7. **Reproducibility / 可复现性:** same input + same authority/version + same dataset/ruleset must reproduce the same output and provenance digest.
8. **Negative tests / 负向测试:** missing edition, missing licence, unknown region, unsupported year, conflicting rules, and incomplete source text must return partial/unverified/not_implemented—not invented activities.

## 9. Research gaps and next verification actions / 研究缺口与下一步核验

| Gap / 缺口 | Why it matters / 重要性 | Next action / 下一步 |
|---|---|---|
| Original Ming Datong calendar pages not yet inspected / 明代大统历原页尚未检查 | Cannot validate historical day labels or editorial content from catalogues alone. / 仅凭目录无法核验历史干支日及编辑内容。 | Acquire/inspect the NLC facsimile pages and record exact page images. / 获取并检查国家图书馆影印页，记录具体页码与图像。 |
| No named modern target edition / 尚无指定现代版本 | No defensible regional yi/ji output. / 无法负责任地生成地区宜忌。 | Compare candidate editions from Malaysia, Singapore, Hong Kong, Taiwan, and Mainland China; inspect terms and licensing. / 比较候选版本并核查条款及许可。 |
| *Xieji Bianfang Shu* witness collation incomplete / 《协纪辨方书》版本校勘未完成 | Siku transcription alone cannot establish all textual variants. / 仅凭四库转录本无法确定所有异文。 | Locate an institutional scan or catalogue-identified Qianlong print; collate preface, contents, yi/ji, day tables, and error-correction sections. / 寻找机构影像或明确著录的乾隆刻本并校勘关键卷。 |
| Jianchu rule lineage unresolved / 建除规则谱系未厘清 | Similar names may hide period-specific mappings. / 相同名称可能对应不同历史推排规则。 | Compare excavated daybooks, later selection texts, and the selected edition independently. / 分别比较出土日书、后世择日文献与目标版本。 |
| Modern ephemeris source/licence not approved / 现代星历来源与许可未获批 | Astronomical correctness and redistribution rights are separate requirements. / 天文准确性与再分发权利是两项独立要求。 | Evaluate candidate ephemerides and public institutional reference tables; record model and licence. / 评估候选星历及机构参考表，记录模型与许可。 |

## 10. Production gates / 生产准入门槛

The Almanac engine may move from `not_implemented` only when all applicable gates pass:

历书引擎只有在适用门槛全部通过后，才可从 `not_implemented` 转为可用状态：

- **Gate A — Calendar authority:** a named calendar authority, supported date range, and conversion policy are approved.
- **Gate B — Astronomical data:** new-moon and solar-term source/model, time scale, precision, and licence are recorded and tested.
- **Gate C — Region and edition:** the target region, local time zone, edition identity, language, and publisher/editorial provenance are explicit.
- **Gate D — Selection rules:** every activity rule has a traceable source passage, normalized condition, taxonomy, and independent review.
- **Gate E — Reproducibility:** fixtures and source-data hashes pass; output can be reproduced.
- **Gate F — User-facing disclosure:** the UI identifies the selected edition and distinguishes astronomical facts from traditional selection interpretations.

- **门槛A——历法权威：**批准明确的历法权威、支持年份范围及日期转换政策。
- **门槛B——天文数据：**记录并测试朔、节气来源／模型、时间尺度、精度与许可。
- **门槛C——地区与版本：**明确目标地区、当地时区、版本身份、语言及出版／编辑来源。
- **门槛D——择日规则：**每条事项规则都具备可追溯原文、规范化条件、事项分类及独立审核。
- **门槛E——可复现性：**测试样例与来源数据哈希通过，输出可重复生成。
- **门槛F——用户披露：**界面明确标识所用版本，并区分天文事实与传统择日解释。

## 11. Source notes / 来源说明

See [the bilingual source register](CHINESE_ALMANAC_SOURCE_REGISTER.csv) for source type, evidence class, supported claims, and limitations. Key references:

请参阅[中英双语来源登记表](CHINESE_ALMANAC_SOURCE_REGISTER.csv)，其中记录来源类型、证据等级、支持的论点与局限。主要来源如下：

1. Hong Kong Observatory, *Hong Kong Observatory Almanac 2022*, especially “History of the Chinese Calendar” and “The Relationship between Astronomy and the 24 Solar Terms”. Official bilingual publication; modern explanatory source. https://www.weather.gov.hk/tc/gts/astron2022/files/HKO_almanac_2022.pdf
2. Lee Ki-Won, Ahn Young-Sook, Mihn Byeong-Hee & Lim Young-Ryan, “Study on the Period of the Use of Datong-li in Korea”, *Journal of Astronomy and Space Sciences* 27(1), 2010, pp.55–68. Peer-reviewed secondary research. https://oak.go.kr/central/journallist/journaldetail.do?article_seq=10247
3. Huang Yi-long, “Tong Shu: The Fusion of Astronomy and Society in Late Imperial China”, *Chinese Studies / Hanxue Yanjiu* 14(2), 1996, p.159 onward. Abstract-level access in this session. https://openurl.ebsco.com/contentitem/gcd%3A44810737?id=ebsco%3Agcd%3A44810737&jrnl=02544466&sid=ebsco%3Aplink%3Acrawler
4. *Qinding Xieji Bianfang Shu* 欽定協紀辨方書, Siku Quanshu transcription hosted by Wikisource. Text transcription; not an inspected original scan. https://zh.wikisource.org/zh-hans/欽定協紀辨方書_(四庫全書本)
5. *Song shu* 宋書, “Li zhi” 曆志, Chinese Text Project transcription. Historical text transcription; textual witness and edition require further bibliographic control. https://ctext.org/wiki.pl?chapter=847785&if=gb&remap=gb
6. *Han shu* 漢書, “Lü li zhi” 律曆志, Chinese Text Project transcription. Historical text transcription. https://ctext.org/han-shu/lv-li-zhi-xia/zh
7. Yi-long Huang (1996) source metadata record. EBSCO abstract record; full text not inspected. (See item 3.)
8. Excavated early almanac discussion, UC Berkeley eScholarship PDF. Secondary scholarly source; exact dissertation metadata and full contextual citation require verification. https://escholarship.org/content/qt6kb9z85g/qt6kb9z85g.pdf
9. *Qinding Xu Wenxian Tongkao* 欽定續文獻通考, juan 210, Chinese Text Project transcription. Later historical compilation describing Ming Qintianjian offices and outputs. https://ctext.org/wiki.pl?chapter=939547&if=en&remap=gb

---

**Research status / 研究状态:** This dossier establishes the separation of calendar computation, selection rules, and regional publication editions. It does not yet specify a complete algorithm for a particular modern almanac, nor does it approve any activity recommendation.  
**研究状态：**本档案确立了历法计算、择日规则与地区出版版本的分层边界；尚未为某一现代历书指定完整算法，也未批准任何事项宜忌建议。
