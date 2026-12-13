# Western Astrology: Historical Foundations and Technical Boundaries / 西方占星历史基础与技术边界

**Record ID:** AST-HIST-001  
**Status:** Research baseline v0.1; not a production ruleset.  
**Scope:** Historical formation of Hellenistic natal astrology and the distinction between tropical and sidereal zodiac frameworks.

## 1. Executive summary / 摘要

**中文。** 西方占星并非单一时代、单一民族一次性创立的完整体系。现有学术综述指出，希腊化占星术的技术基础与公元前第一千纪的美索不达米亚天文学—占星传统密切相关，并在希腊哲学思想及希腊化埃及宗教文化环境中发展。埃及也对其形成作出重要贡献。到公元一世纪，现存希腊—罗马占星文献已经呈现复杂的本命盘解释体系。重要文本见证包括马尼利乌斯《天文学》、多罗修斯《占星术》、维蒂乌斯·瓦伦斯《选集》及托勒密《四书》。

本档案只记录历史与技术语境，不把古代作者的宇宙论或预测主张当作经现代科学验证的事实。项目已确认采用热带黄道作为默认西方占星框架；该产品决策必须与“历史上所有占星传统都使用热带黄道”的错误说法严格区分。

**English.** Western astrology was not invented as a single, finished system by one people at one moment. A scholarly overview traces the technical foundations of Hellenistic astrology to first-millennium BCE Mesopotamian astral sciences, followed by interaction with Greek philosophical schools and the religious environment of Hellenistic Egypt. Egyptian contributions were also significant. By the first century CE, surviving Greco-Roman texts describe a sophisticated natal astrology. Important textual witnesses include Manilius’ *Astronomica*, Dorotheus of Sidon’s *Carmen Astrologicum*, Vettius Valens’ *Anthologies*, and Ptolemy’s *Tetrabiblos*.

This dossier records historical and technical context; it does not treat ancient cosmological or predictive claims as scientifically validated facts. The project’s confirmed default is the tropical zodiac. That product decision must not be confused with the inaccurate claim that every historical astrological tradition used the tropical zodiac.

## 2. Historical formation / 历史形成

- Mesopotamian astral traditions supplied important technical antecedents, including zodiacal divisions, planetary significations and birth-chart practices.
- Hellenistic astrology emerged through cultural and intellectual exchange rather than an isolated Greek invention.
- Greek philosophical interpretation and Egyptian temple contexts helped shape later technical and theoretical forms.
- Surviving first-century CE texts show that natal astrology was already technically elaborate; the earlier transmission period is less directly documented.

中文说明：上述是学术史叙述，不代表各项技术在同一时间、同一地点一次完成。对具体概念必须追溯其最早可确认的文本见证，不应仅凭后世体系反推古代起源。

## 3. Primary textual witnesses / 主要文本见证

| Text | Author / attribution | Research use | Caution |
|---|---|---|---|
| *Astronomica* | Manilius | Early Latin poetic presentation of astrology | Literary form; not a neutral technical manual |
| *Carmen Astrologicum* | Dorotheus of Sidon | Hellenistic natal techniques and later transmission | Survives through a complex transmission history |
| *Anthologies* | Vettius Valens | Practitioner-oriented examples and techniques | Must identify edition, translation and textual layer |
| *Tetrabiblos* | Claudius Ptolemy | Systematic theoretical treatment and zodiacal framework | Ptolemy’s synthesis is influential, not a universal description of all traditions |

## 4. Tropical and sidereal zodiacs / 热带黄道与恒星黄道

The zodiac divides the ecliptic into twelve equal signs of 30 degrees. The signs are historically related to constellations but are not identical to the unequal astronomical constellations.

- **Tropical zodiac:** anchored to the equinoxes; 0° Aries is defined by the northern vernal equinox.
- **Sidereal zodiac:** anchored to a stellar reference framework; its relation to the equinox shifts through precession.
- These are distinct coordinate conventions, not merely two names for the same calculation.
- Historical practice varied by period and tradition. The Oxford overview notes that many classical astrologers continued to use a sidereal framework into late antiquity, while Ptolemy’s tropical definition became influential.

**Project boundary:** the product’s tropical default is an explicit modern configuration choice. It does not erase historical sidereal traditions, nor does it imply that Indian sidereal astrology and ancient Mesopotamian systems are interchangeable.

## 5. Engineering implications / 工程含义

1. Store zodiac mode as an explicit, versioned configuration; never infer it silently.
2. Keep astronomical longitude calculations separate from sign-label conversion.
3. Record epoch, coordinate frame, ayanamsa (only when sidereal mode is selected), ephemeris source and time-scale assumptions.
4. Test positions close to sign boundaries and equinoxes.
5. Label interpretation content by tradition and source; do not merge Hellenistic, medieval, modern psychological and Indian techniques into one undifferentiated ruleset.
6. No astrological prediction should be presented as scientific diagnosis or guaranteed outcome.

## 6. Open questions / 待研究问题

- Which primary-text editions and translations will be used for the initial Hellenistic technique corpus?
- Which ephemeris and astronomical time-scale implementation will be used, and how will reproducibility be tested?
- Will the product support only tropical Western astrology initially, or later expose separately governed historical/sidereal profiles?
- Which house-system and sect conventions, if any, will be selectable, and what source justifies each?
- How will modern psychological astrology be kept distinct from ancient technical doctrine?

## 7. Sources / 参考来源

1. Oxford Research Encyclopedia of Planetary Science, “Astrology in Ancient Greek and Roman Culture.” https://academic.oup.com/edited-volume/62111/chapter/549096059 — scholarly overview of Mesopotamian, Greek and Egyptian contributions, primary texts, and tropical/sidereal history. Accessed 2026-12-13.
2. Rochberg-Halton, F. (1988), “Elements of the Babylonian Contribution to Hellenistic Astrology,” *Journal of the American Oriental Society* — foundational scholarship cited in the Oxford overview; retrieve and register the exact edition before quoting.
3. Brennan, C. (2017), *Hellenistic Astrology: The Study of Fate and Fortune* — modern technical study; use as secondary scholarship, not a substitute for primary witnesses.

## Revision history / 修订记录

- 2026-12-13 — v0.1: Created a bilingual historical baseline, distinguished tropical and sidereal coordinates, recorded project configuration implications and open research questions. No production calculation rules were approved.
