# AST-HOUSES-001 — Hellenistic Horoscopic Places and House Systems
# AST-HOUSES-001 — 希腊化占星的宫位（Places）与宫制问题

**Status:** Research dossier v0.1; no product house system selected.  
**Scope:** Distinguish zodiacal signs from horoscopic places and document why ancient practice cannot be reduced to one modern house system.

## 1. Executive summary / 摘要

**中文。** 在西方占星史研究中，十二星座（zōidia/signs）与十二宫位（topoi/places）不是天然相同的概念。二者在某些简化表达或特定计算实践中可能被对应使用，但不能据此推断所有古代占星家都把每个星座直接当作一个宫位。Martin Gansten 对《维蒂乌斯·瓦伦斯选集》的研究指出，瓦伦斯文本中的实践有时会暂以星座位置近似宫位，但原则上仍承认按度数计算宫位更准确、更有用；其研究尤其讨论以地平圈与子午圈形成的象限为基础的宫位计算。此结论来自对特定文本的细读，不应推广为所有古代作者、所有时期的统一立场。

产品工程上，宫制必须成为显式配置，不能把整宫制、象限制或现代流行宫制混成一个默认算法。若尚未决定宫制，系统应保留天体黄经、上升点、天顶及出生地点/时间等原始计算结果，不应输出伪装成确定的宫位解释。

**English.** In the history of Western astrology, the twelve zodiacal signs (*zōidia*) and the twelve horoscopic places (*topoi*) are not inherently identical concepts. Some simplified presentations or particular practices may align them, but that does not establish that every ancient astrologer treated each sign as a house. Martin Gansten’s close study of Vettius Valens argues that Valens sometimes approximated places by sign position in practice, while maintaining in principle that degree-based places—with boundaries different from zodiacal signs—were more accurate and useful. The paper particularly discusses quadrant-based calculation related to the horizon and meridian. This is a text-specific argument, not a universal statement about every ancient author or period.

For software, the house system must be an explicit configuration. Whole-sign, quadrant-based and modern popular systems must not be silently blended. Until a house system is selected, preserve raw astronomical outputs such as ecliptic longitudes, Ascendant, Midheaven, birth location and time; do not emit house interpretations that imply an approved method.

## 2. Concepts to keep separate / 必须分开的概念

- **Zodiacal sign:** one of twelve equal 30-degree divisions of the ecliptic in the chosen zodiac framework.
- **Horoscopic place / house:** one of twelve divisions used to organize topics and planetary placements in a natal chart; boundaries depend on the method.
- **Ascendant:** the ecliptic degree rising at the eastern horizon for a specified place and time.
- **Midheaven:** the ecliptic intersection with the local meridian under the relevant astronomical convention; it is not automatically identical to the tenth-house cusp in every system.
- **House ruler / domicile lord:** a planet assigned rulership by a sign-rulership scheme; it is not the same thing as a planet occupying a house.

## 3. Historical evidence and limits / 历史证据与限制

Gansten (2023) analyzes the *Anthologies* of Vettius Valens and challenges a common assumption that sign-based places were necessarily the conceptual foundation of ancient horoscopic practice. The article argues that degree-based places were regarded as more accurate and useful in principle, even when a chart was presented in signs-only form.

This research is important because historical charts and texts may present data in abbreviated formats. A diagram that displays only signs does not prove that the underlying calculation ignored degrees. Conversely, a modern software implementation should not retroject a modern quadrant house system into every ancient chart.

## 4. Engineering specification / 工程规范建议

The chart calculation pipeline should separate:

1. Birth-time normalization and uncertainty.
2. Geographic coordinates and location provenance.
3. Ephemeris calculation of planetary ecliptic positions.
4. Zodiac mode (tropical or a separately specified sidereal framework).
5. Horizon/meridian-derived angles.
6. House-system calculation as a versioned independent module.
7. Interpretation rules referencing the selected house-system profile.

Each chart result should record: house-system identifier, implementation version, coordinate frame, time scale, location source, input precision, and whether any fallback was used.

**Boundary behaviour:** add tests for planets exactly on or very near a house boundary; do not conceal floating-point tolerance or polar-latitude limitations. If a selected system is undefined at a location, return an explicit unsupported/undefined state rather than silently substituting another system.

## 5. Decision status / 决策状态

- Tropical zodiac: confirmed project default from prior product decisions.
- House system: **not selected** by this dossier.
- Sect, bounds/terms, decans, lots and time-lord techniques: not selected.
- Ancient technique profiles: must be tagged by source, author, period and reconstruction confidence.
- Psychological/modern interpretations: separate from ancient Hellenistic source profiles.

## 6. Open research questions / 待研究问题

1. Which house-system profile best matches the intended first release, and what is the documented rationale?
2. Which primary editions/translations of Valens and other authors will be used for reproducible rule extraction?
3. How should the engine represent birth-time uncertainty and borderline placements?
4. Which methods have well-defined behaviour at high latitudes?
5. How will historical chart reconstruction be distinguished from contemporary natal-chart calculation?

## 7. References / 参考文献

1. Martin Gansten (2023), “Platikos and moirikos: Ancient Horoscopic Practice in the Light of Vettius Valens’ Anthologies,” *International Journal of Divination & Prognostication* 4, 1–43. DOI: https://doi.org/10.1163/25899201-12340029. Open-access PDF: https://rjtx.hopto.org/sphaera/Gansten%20-%20Platikos%20and%20moirikos%20Ancient%20Horoscopic%20Practice%20in%20the%20Light%20of%20Vettius%20Valens%20Anthologies.pdf
2. Vettius Valens, *Anthologies* — primary textual witness; the project must register the exact Greek edition and translation before quoting or encoding techniques.
3. Oxford Research Encyclopedia of Planetary Science, “Astrology in Ancient Greek and Roman Culture” — broader historical context: https://academic.oup.com/edited-volume/62111/chapter/549096059

## Revision history

- 2026-12-13 — v0.1: Established conceptual distinctions and software governance implications. No house system was selected or implemented.
