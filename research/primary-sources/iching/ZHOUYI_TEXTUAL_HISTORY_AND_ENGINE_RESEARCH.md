# Zhouyi Textual History and Engine Research / 《周易》文本史与引擎研究

**Snapshot:** 2026-11-29  
**Domain:** I Ching / Zhouyi (易经、周易)  
**Status:** Foundational research dossier; no casting method, interpretive school, or production text edition approved.

## 1. Research objective and product boundary

The I Ching component is an explicitly user-initiated divination session. It is not an automatic daily-score input and must not be invoked as a hidden part of a daily summary.

The engine must distinguish four operations:
1. **Casting:** generate a six-line result from a declared method and auditable entropy source.
2. **Structural resolution:** identify the primary hexagram, moving lines, and resulting hexagram according to the selected method.
3. **Text retrieval:** retrieve the exact judgment, line statement, and commentary from a named text edition.
4. **Interpretation:** present a named interpretive framework, keeping commentary distinct from the received text.

These are separate layers. A hexagram can be computed mechanically while its textual witness or interpretive school remains unapproved. The UI must expose that distinction.

## 2. The received text is not a single undifferentiated book

A useful baseline distinction is:
- **Zhouyi / received core text:** sixty-four hexagram figures, hexagram judgments (卦辞), and line statements (爻辞), conventionally divided into upper and lower sections.
- **Ten Wings (十翼):** the received commentarial corpus: 彖传上/下, 象传上/下, 系辞上/下, 文言, 说卦, 序卦, 杂卦.
- **Later commentaries and composite editions:** Wang Bi / Han Kangbo commentary, Kong Yingda's subcommentary, Cheng Yi's 易传, Zhu Xi's 周易本义, Cheng-Zhu combined editions, and later schools.

The Ten Wings should not automatically be treated as one author's work or as a text that was always physically attached to each hexagram. The textual history is more complex than the common received layout suggests.

Gu Yongxin's study of the separation and recombination of the Zhouyi commentaries documents that the received arrangement of text and commentary changed across transmission and editions. It discusses the integration associated with Fei Zhi, Zheng Xuan, Wang Bi, and later Song editions, and shows that Cheng Yi's 易传 and Zhu Xi's 本义 originally followed different textual arrangements before later combined editions reorganized them.

**Engineering consequence:** every quotation and interpretive statement needs a layer label (core text / Ten Wings / later commentary / modern editorial note) and an edition identifier. A renderer must not flatten all of them into one unlabelled “original I Ching text”.

## 3. Excavated witnesses and textual variation

### 3.1 Mawangdui silk manuscript

The Mawangdui tomb 3 manuscript is a major early Han witness. The tomb is dated to 168 BCE; this is a terminus associated with the burial context, not an exact copying date for every manuscript component.

The silk Zhouyi contains a complete sixty-four-hexagram text, but its sequence differs from the received King Wen sequence. It is commonly described as organized by upper-trigram groups / eight-palace-like arrangement, but it must not be silently reordered and then represented as if the manuscript itself used the received order.

The attached interpretive materials are not simply the received Ten Wings copied in the same form. Research descriptions identify several distinct texts, including 二三子问, 系辞, 易之义 / 衷, 要, 缪和, and 昭力; exact titles and segmentation vary with editorial treatment and the manuscript's damaged state. The manuscript's 易传 materials do not reproduce the received Ten Wings as a complete, identical collection.

A modern study of excavated manuscripts notes that the Shanghai Museum Warring States manuscript and the early Han Mawangdui manuscript contain many variant graphs, most often phonetic loans, alongside some substantive differences. Such differences matter for textual criticism and must be recorded rather than normalized away.

### 3.2 What the Mawangdui witness does and does not establish

It establishes:
- a materially earlier witness to the Zhouyi textual tradition than surviving late imperial printed editions;
- a different hexagram sequence;
- variant graphs and readings;
- an early Han configuration of related commentary materials.

It does not establish:
- that the Mawangdui sequence is the only correct sequence;
- that every variant is a doctrinal change;
- that the received King Wen order is invalid for a modern product;
- that its commentary collection is identical to the received Ten Wings;
- that a modern transcription can replace inspection of the manuscript images and critical edition.

The project must store manuscript order and received order as separate sequence profiles.

### 3.3 Shanghai Museum Warring States manuscript

The Shanghai Museum manuscript is another important witness, dated to the late Warring States period in scholarship. The research literature describes it as fragmentary and records textual variants. It is not a complete substitute for the Mawangdui or received text. The manuscript is held by the Shanghai Museum; access to images and a critically edited transcription must be evaluated separately.

## 4. Edition history and why layout matters

The received text's modern layout often places commentary immediately after the passages it explains. That layout is not neutral.

Gu Yongxin's article describes a transmission history in which:
- early catalogues recorded the Jing and commentary as separate textual units;
- Fei Zhi is associated in later bibliographic accounts with integrating commentary into the hexagram text;
- Zheng Xuan's arrangement is described as attaching image commentary to the passages it explains;
- Wang Bi further reorganized commentary placement;
- later Song scholars attempted to restore a separated Jing / Zhuan arrangement;
- Zhu Xi's Zhouyi Benyi followed Lü Zuqian's 古文周易 arrangement;
- the Song-end / Yuan-period Cheng-Zhu combined editions rearranged Cheng Yi and Zhu Xi materials together, producing further differences in order, volume division, and typography.

This is not merely bibliographic trivia. A text parser that assumes every “象曰” or “彖曰” block appears in the same position across editions will mis-segment some witnesses.

**Data rule:** preserve a source-faithful transcription and a normalized reading as separate artifacts. Keep punctuation, chapter headings, and commentary attachment as editorial metadata, not as invisible transformations.

## 5. Casting method is a separate decision from textual edition

The existing engine accepts a method field but returns `not_implemented`. This is correct until the project explicitly selects and validates the methods.

Candidate methods to evaluate independently:

| Method | Common description | Decisions still required |
|---|---|---|
| Three-coin method | Cast six lines, usually from bottom to top, using three coins per line | Coin-face values, probability model, mapping to old/new yin/yang, randomness source, number of draws, reproducibility |
| Yarrow-stalk method | Traditional 50-stalk procedure with one stalk set aside and repeated division/counting | Exact ritual algorithm, counting conventions, probability distribution, user interaction vs simulation |
| Appointed / time-based methods | Derive a hexagram from date/time or other inputs in particular later systems | Named school, formula source, calendar/time-zone policy, whether this method is in scope |

No candidate should be labelled “the authentic method” without a named historical or doctrinal basis. The project should initially support one clearly named and versioned method rather than mixing several methods into an unexplained generic cast button.

### 5.1 Entropy and reproducibility contract

A casting record should preserve:
- method ID and semantic version;
- exact procedure version;
- entropy source type (physical user input, cryptographic random source, or deterministic test seed);
- raw draw outcomes, if permitted by the selected method;
- mapping from raw outcomes to line states;
- cast order (bottom-to-top or otherwise);
- timestamp and time-zone only when relevant to the selected method;
- input digest and output digest;
- whether the result is reproducible from stored evidence.

Do not claim cryptographic randomness merely because a runtime offers a random-number API. Do not persist a secret seed if it would compromise an intended fairness or privacy property. The product must state whether a session is reproducible, auditable, or intentionally non-replayable.

### 5.2 Line-state model

The engine should not store only a rendered yin/yang glyph. It needs a typed state capable of distinguishing:
- young yang (少阳);
- young yin (少阴);
- old yang (老阳; changing);
- old yin (老阴; changing).

The mapping between the casting method's raw result and these states is method-specific. Changing-line behavior must be a separate policy. A moving line is not merely a visual highlight; it determines a resulting hexagram under a declared transformation convention.

## 6. Canonical structural data model

Recommended logical records (not yet a migration or approved schema):

### Hexagram definition
- `hexagramId`: stable internal identifier independent of sequence number.
- `nameTraditional`, `nameSimplified`, optional transliterations.
- `upperTrigramId`, `lowerTrigramId`.
- `linePatternBottomToTop`: exactly six typed yin/yang positions.
- `sequenceProfiles`: one or more named sequence positions, such as received King Wen order or a manuscript witness order.
- `sourceEditionIds`: source editions supporting the displayed text.

### Text passage
- `passageId`, `hexagramId`, `passageType` (judgment, line, Tuan, Xiang, Wenyan, Xici, etc.).
- `linePosition` where applicable.
- `witnessId`, `editionId`, `originalText`, `normalizedText`.
- `editorialInterventions`, `damageMarkers`, `punctuationPolicy`.
- `translationId` and translator attribution if a translation is used.

### Casting session
- `sessionId`, `methodId`, `methodVersion`, `entropyMetadata`.
- Six line-state records in cast order and canonical bottom-to-top order.
- `primaryHexagramId`, `movingLinePositions`, `resultingHexagramId`.
- `textEditionId`, `interpretationProfileId`.
- `warnings`, `provenance`, `createdAt`.

### Interpretation profile
- Named school / commentator / edition.
- Rules for reading the judgment, line text, moving lines, resulting hexagram, and any relating / mutual / nuclear hexagrams.
- Explicit precedence rules where multiple interpretive layers are combined.
- Version, sources, and review state.

## 7. Rules that must not be silently assumed

1. **Sequence:** received King Wen order versus manuscript-specific order.
2. **Orientation:** line arrays and diagrams must explicitly state bottom-to-top or top-to-bottom.
3. **Trigram mapping:** binary encoding conventions vary; never infer a hexagram from an undocumented integer bit pattern.
4. **Changing lines:** whether all moving lines are read, which text is primary, and how the resulting hexagram is used must be declared by the interpretation profile.
5. **Textual authority:** received text, Mawangdui reading, later commentary, and modern translation are distinct.
6. **Attribution:** traditional attribution to Fu Xi, King Wen, the Duke of Zhou, or Confucius is a historical tradition, not a proven single-author production model.
7. **Prediction language:** the product is cultural-computing / reflection, not scientifically validated prediction.

## 8. Recommended staged validation

### Stage A — Text corpus
- Select a public-domain / licensed base edition for the initial received-text profile.
- Record all 64 hexagrams and six line statements, plus selected commentaries only after scope approval.
- Preserve original Chinese text, source edition, passage boundaries, and editorial notes.
- Verify character coverage, line count, and sequence with a second reference.
- Do not copy a modern copyrighted translation without permission.

### Stage B — Structure
- Validate all 64 six-line patterns.
- Validate upper/lower trigram decomposition.
- Validate sequence profile mappings and inverse lookup.
- Exhaustively test all 64 × 6 line references.
- Test conversion between one hexagram and another through each supported changing-line pattern.

### Stage C — Casting
- Approve one method and exact procedure.
- Build deterministic fixtures for all possible line states.
- Test probability distribution analytically and empirically.
- Store enough metadata to explain each result.
- Distinguish production entropy from test fixtures.

### Stage D — Interpretation
- Select a named commentary profile.
- Separate original passage, translation, commentary, and generated explanation.
- Add human-reviewed golden cases.
- Never train or generate an “ancient quotation” without exact source retrieval.

## 9. Existing software state and integration contract

Current file:
`packages/engines-iching/src/index.ts`

Current behavior:
- accepts an `IChingSessionRequest`;
- returns `lines: null`;
- reports `status: "not_implemented"`;
- explicitly states that entropy source, line-generation rules, and text edition require approval.

This is the correct safe state. This dossier does not authorize a code change or production result.

The technical specification also requires I Ching to remain separate from the daily reflection score and to be invoked only through an explicit session request.

## 10. Current research decisions

| Decision | State |
|---|---|
| Base received text edition | Pending |
| Mawangdui witness transcription / edition | Research lead identified; page-level collation pending |
| Shanghai Museum manuscript witness | Research lead identified; access and collation pending |
| King Wen order as default display profile | Not formally approved |
| Three-coin casting | Candidate only |
| Yarrow-stalk casting | Candidate only |
| Time-based methods | Unscoped pending named school |
| Changing-line interpretation | Pending |
| Translation / commentary rights | Pending |
| Production casting | Disabled |

## 11. References and evidence notes

1. Gu Yongxin 顾永新, 《周易》传、义分合考, DOI: 10.13540/b.cnki.scct.2012.00.025. PDF copy hosted by Peking University Faculty of Humanities: https://fh.pku.edu.cn/docs/2019-03/20190309232021380834.pdf. The article is directly inspected for the history of Jing/Zhuan separation, attachment, and later combined editions.
2. Geoffrey Redmond and Tze-Ki Hon, *Teaching the I Ching (Book of Changes)*, chapter 4, “Recently Excavated Manuscripts,” Oxford University Press, 2014, pp. 93–121, DOI: https://doi.org/10.1093/acprof:oso/9780199766819.003.0005. Abstract inspected; full chapter access not established.
3. Dong Yanshou 董延寿 and Shi Shangang 史善刚, 《论帛书〈易经〉中的卦画与爻画》, 《哲学研究》, 2014(1), pp. 36–43. Bibliographic record and abstract: https://zxyj.cbpt.cnki.net/portal/journal/portal/client/paper/d506661c45d742ea273747394b3907f6. Full text not inspected.
4. 《马王堆汉墓帛书》 / 《长沙马王堆汉墓简帛集成》 bibliographic and manuscript leads. The latter's editorial collection is identified by the Open Guji catalogue record: https://www.openguji.com/item/988g95crur. This is a modern catalogue description, not a substitute for the printed critical edition or manuscript images.
5. Existing project boundary: [Technical Specification V1.0](../../../docs/TECHNICAL_SPEC_V1.0.md), section 2, 5, 8, 10 and 11.

## 12. Next source-level tasks

- Obtain and inspect the selected received-text edition before entering all 64 passages.
- Identify the exact Mawangdui critical-edition volume and passage/page references for the 64-hexagram manuscript and each relevant 易传 piece.
- Build a witness comparison schema with original graph, editor's reading, received-text equivalent, and confidence.
- Determine whether the initial product needs a manuscript-comparison feature or only uses excavated witnesses as research provenance.
- Evaluate three-coin and yarrow-stalk methods against primary / scholarly procedural sources before selecting one.
