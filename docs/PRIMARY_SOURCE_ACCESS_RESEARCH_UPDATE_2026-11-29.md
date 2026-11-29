# Primary-Source Access Research Update — 2026-11-29

**Scope:** 1590 Ming Datong Calendar; Ming Ziwei Doushu Jielan; 1861 Taiping Heavenly Kingdom calendar.  
**Status:** Access-path research only. No new original leaf has been acquired or visually collated in this update.

## Chinese

### 1. 1590《大明萬曆十八年歲次庚寅大統曆》

已重新核对《國家圖書館藏明代大統曆日彙編》目录。该目录将目标本列为：
- 书名：《大明萬曆十八年歲次庚寅大統曆》
- 年份：1590
- 版本类型：刊本
- 馆藏号：FB.108.15(7)
- 所属：第四册

同一目录将1589年本列为 FB.108.15(6)，1592年本列为 FB.108.15(8)。三者必须保持为独立馆藏记录，不能把相邻年份的叶面或目录描述合并。

**本轮结果：** 找到并再次确认了稳定的目录定位；没有找到该条目可直接打开的原始叶面影像，也没有核对第四册第195页的实体内容。现阶段不能转录该页日干支。

**证据状态：**
- Catalogue record: verified.
- Exact copy identity: catalogue-level only.
- Original image acquired: no.
- Page/leaf identity: pending.
- Day-stem-branch transcription: pending.
- Independent date mapping: pending.

国家图书馆数字资源公开说明指出，善本古籍书目及卷端书影可在网上检索，而全文影像可能仅限本馆网域阅览。该说明只能作为访问限制的制度性线索，尚不能证明 FB.108.15(7) 的具体开放状态。

### 2.《紫微斗数捷览》原彩影印本

心一堂官方商品页当前明确区分：
- 上册：古籍原彩色影印本；
- 下册：现代重排点校本；
- ISBN：9789888317127；
- 出版时间：2016；
- 页面当前库存状态：无货。

Google Books 可检索到该书的书目记录和有限预览入口，但目前可见信息只表明有标题页、目录等 selected pages 预览；不能据此认定完整原彩影印本可在线逐页检查。

**本轮结果：** 进一步确认了官方出版物的组成和当前无货状态；仍未取得项目可检查的实体或数字副本。在线整理文本继续只作为编辑整理见证，不升级为原刊影像证据。

**证据状态：**
- Publisher and edition description: verified.
- Public full facsimile scan: not confirmed.
- Project copy acquired: no.
- Original-leaf visual collation: pending.
- Rule approval based on original leaves: none.

### 3. 1861 太平天国历书 — NYPL

NYPL 官方 Digital Collections 记录仍显示：
- 标题：Tai ping tian guo xin you shi yi nian xin li ban xing tian xia
- 年份：1861
- Division：Rare Book Division
- Image ID：1707705
- 下载选项：760px、1600px、2560px、Original、High Res TIFF
- 权利说明：Free to use without restriction。

但本轮通过网页读取该官方条目时收到 HTTP 403，未能从页面本身取得下载链接或影像文件。

**重要 API 变化：** NYPL 旧 Digital Collections Repo API 文档现在声明，该 API 将自 2026-08-01 起停用，且旧文档称当时不计划提供公开 API 替代品。与此同时，NYPL 当前另有 api-collections.nypl.org Collections API 文档，列出 /search、/items/{uuid}、/captures、/captures/{uuid}/metadata 等端点。本轮未能通过网页读取工具成功查询到目标项目，因此不能声称新 API 已定位到 Image ID 1707705 或取得了其影像。

GetArchive 页面显示的高分辨率图像仍是第三方镜像呈现；其来源字段指向 NYPL，不等于本项目已从 NYPL 官方端点下载并校验文件。第三方图像可以作为定位/比对线索，但不能替代官方文件来源证明。

**证据状态：**
- NYPL catalogue item and Image ID: verified.
- Official page download options: verified as page metadata.
- Official image bytes acquired in this project: no.
- New Collections API target record resolved: no.
- Page sequence / leaf identity: pending.
- Month/date mapping: pending.
- Day-stem-branch transcription: pending.

## English

### 1. The 1590 Datong Calendar

The Ming calendar catalogue identifies the 1590 Da Ming Wanli 18, Gengyin Datong Calendar as a printed edition, shelfmark **FB.108.15(7)**, in volume four of the 2007 catalogue. The adjacent 1589 and 1592 editions are separately listed as FB.108.15(6) and FB.108.15(8), respectively; they must not be conflated.

This update reconfirms the catalogue locator but does not locate an inspectable original leaf. The reported fourth-volume page 195 has not been visually checked, and no day-stem-branch entry is transcribed.

### 2. Ziwei Doushu Jielan

The publisher's own page distinguishes the upper original-colour facsimile from the lower modern re-typeset collated text. It currently marks the set as out of stock. Google Books provides a bibliographic record and a limited preview interface, but the available metadata does not establish public access to the complete facsimile.

No project copy has been acquired, and no original leaf has been collated.

### 3. 1861 Taiping calendar at NYPL

The NYPL record identifies the 1861 item and Image ID **1707705**, and lists multiple download sizes including Original and High Res TIFF. The official page returned HTTP 403 to this research session, so no official image bytes or direct download URL were obtained.

The legacy NYPL Repo API documentation states that the service was to be discontinued on 2026-08-01. A current NYPL Collections API documentation site exists with search, item, and capture endpoints, but this research session did not resolve the target record through it. Third-party GetArchive renditions are not treated as official NYPL downloads.

## Research decisions

1. Keep the 1590 calendar at catalogue-discovery status until the actual page is inspected.
2. Keep Jielan rule extraction at editorial-transcription status until the colour facsimile is obtained and collated.
3. Keep the 1861 Taiping calendar at official-catalogue metadata status until an NYPL-origin image file and its capture/page identity are verified.
4. Do not use any of these records to unlock production calculation endpoints or claim independent historical validation.

## Sources

- Ming calendar catalogue (2007 facsimile catalogue index): https://ytliu0.github.io/ChineseCalendar/MingCalendar_index.html
- National Library digital-resource access policy overview: https://digitalarchives.tw/opendata.jsp
- Xinyitang publisher page for Ziwei Doushu Jielan: https://publish.sunyata.hk/product/972.html
- Google Books bibliographic record and limited preview: https://books.google.com/books?id=rZRcCwAAQBAJ
- Online edited Jielan transcription and editorial statement: https://tool.shixingji.club/library/ziweidoushujielan
- NYPL official item record, Image ID 1707705: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
- NYPL legacy Repo API documentation: https://api.repo.nypl.org/
- NYPL current Collections API documentation: https://api-collections.nypl.org/docs
- Third-party GetArchive rendition (discovery aid only): https://nypl.getarchive.net/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia


## 2026-11-29 Addendum — NYPL item identity and physical description

### Chinese

本轮再次检索 NYPL 官方 Digital Collections 条目，取得了比 Image ID 更稳定的项目身份信息：

- NYPL item UUID: `908e8c40-004e-0130-f94b-58d385a7bc34`
- NYPL catalog B-number: `b18005000`
- Shelf locator: `*OVQ 09-87`
- Division: Rare Book Division
- Image ID: `1707705`
- Physical description: `2, 2, 7, 24 p.`
- Binding/format note: traditional Chinese double-leaf format.
- Page layout note: month is engraved at the top; “辛酉拾壹年” at the centre; page number at the bottom; eight lines per half-page; frame approximately 19 × 10.5 cm.

这项物理描述提供了后续图像排序和叶面身份判断的可检验特征。它并不意味着已经取得或检查了原始影像，也不能仅凭第三方缩略图确定某一图像的原书叶码。

新 Collections API 文档确实列出 GET `/search`、GET `/items/{uuid}`、GET `/captures`、GET `/captures/{uuid}/metadata` 等接口。本轮尝试读取新 API 的项目及 capture 路径时，网页读取工具返回 URL inaccessible / Internal Error。这个结果只说明本轮读取工具没有成功访问 API 响应，不证明 API 服务端拒绝访问或项目不存在。

旧 Repo API 的官方文档仍要求注册/认证，并显示其服务停用通知；不要把旧 API 的认证要求直接套用到新 Collections API，也不要把新 API 文档的存在误写成已成功检索目标项目。

### English

The NYPL official Digital Collections record provides a stable item UUID and additional physical-description metadata:

- Item UUID: `908e8c40-004e-0130-f94b-58d385a7bc34`
- Catalog B-number: `b18005000`
- Shelf locator: `*OVQ 09-87`
- Division: Rare Book Division
- Image ID: `1707705`
- Physical extent: `2, 2, 7, 24 p.`
- Format: traditional Chinese double-leaf binding.
- Layout: month at the top, “辛酉拾壹年” centred, page number at the bottom, eight lines per half-page, and an approximately 19 × 10.5 cm frame.

These details provide testable visual features for future page sequencing and leaf identification. They do not establish that the project has acquired or inspected the original images, nor do they identify the leaf represented by any third-party thumbnail.

The current Collections API documentation lists search, item-detail, capture-list, and capture-metadata endpoints. Attempts in this session to read the item and capture API URLs failed at the web-reading layer with inaccessible/internal-error responses. This is a limitation of this retrieval attempt, not evidence that the API itself denied access or that the item is absent.

The legacy Repo API documentation requires registration/authentication and displays a service-discontinuation notice. Its authentication requirements must not be assumed to apply to the newer Collections API. Conversely, the existence of the new API documentation must not be represented as a successful retrieval of this item.

### Source and status

- Official NYPL item record: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
- Current Collections API docs: https://api-collections.nypl.org/docs
- Legacy Repo API documentation: https://api.repo.nypl.org/

Updated evidence status:
- Catalogue item identity and physical description: verified from NYPL record.
- Current API endpoint documentation: verified.
- Target resolved through current API: not yet.
- Official image bytes acquired by this project: no.
- Capture sequence and leaf mapping: pending.
- Calendar text transcription: pending.


## 2026-11-29 Addendum — 1590 Calendar Catalogue Cross-Records and API Boundary

### Chinese

#### A. 1590 年历书：新增的目录交叉线索

本轮检索到两个古籍目录聚合页，均以《大明萬曆十八年歲次庚寅大統曆》或近似题名著录：

1. 记录 `gj-998872wi`：题名《大明萬曆十八年歲次庚寅大統曆》，版本字段标为“明萬曆十九年（1591）刻本”，下落字段标为“國家圖書館”。
2. 记录 `gj-1919658yz`：题名《大明萬曆十八年歲次庚寅大統曆一卷》，版本字段标为“明萬曆刻本”，馆藏字段标为“南京圖書館”。
3. 另一记录 `186654r`：同题名一卷，版本字段标为“明萬曆間刻本”，未在检索摘要中给出可核验的具体馆藏号。

这些是第三方目录聚合页的检索摘要，不是国家图书馆或南京图书馆原始目录记录，也没有提供可供本项目核验的原书影像。不能把它们直接等同于国家图书馆目录中的 `FB.108.15(7)`。

**需要拆开的两个时间字段：**
- 历书所标示的历年：万历十八年、庚寅、1590；
- 目录所述的刊刻年代：其中一个聚合记录声称为万历十九年、1591。

二者可能分别描述历书适用年份与实际刊刻年份；也可能反映不同版本或目录转录差异。当前没有原书牌记、刊记或版权页图像来裁定。南京图书馆记录也暂时只能视为另一条候选馆藏线索。

**研究处理决定：**
- 新增“1591 imprint candidate”记录，不改写1590历书的既有目录身份。
- 将南京图书馆条目标记为“same-title candidate / copy identity unresolved”。
- 不将两条第三方聚合记录用作日干支校验数据。
- 下一步必须取得各馆原始目录详情或实体影像，核对馆藏号、卷册、刊记、叶面版式及序跋。

#### B. NYPL Collections API：当前可确认的边界

再次核对 NYPL 新版 Collections API 文档，可确认其 Swagger/OpenAPI 页面列有：
- `GET /`
- `GET /status`
- `GET /search`
- `GET /items/{uuid}`
- `GET /captures`
- `GET /captures/{uuid}/metadata`

但当前网页检索/读取接口只暴露了端点目录，未能读取 OpenAPI JSON 中各端点的参数定义与响应 schema；对 `/status` 的网页读取也返回不可访问。因此，本轮没有执行带有猜测参数的 API 请求，也没有把读取层错误解释成 API 服务端错误。

还需注意一个迁移文档差异：旧 Repo API 页面仍保留“2026-08-01 停用”通知及旧 API 的注册/认证说明；新 Collections API 使用不同域名和不同的端点文档。现有公开材料不足以证明两套 API 的认证策略、数据覆盖范围或迁移关系完全相同。旧 API 的 token 要求不能直接套用于新 API；新 API 文档存在也不等于已取得目标 item/capture 数据。

**当前结论：**
- NYPL item UUID `908e8c40-004e-0130-f94b-58d385a7bc34` 与 Image ID `1707705`：仍由官方馆藏记录支持。
- 新 Collections API 的端点目录：文档层面已确认。
- 新 API 的目标 item/capture 查询参数及响应 schema：本轮未能读取。
- 目标 item 经新 API 成功解析：未确认。
- 官方影像字节、capture UUID、capture 顺序：均未取得/确认。

### English

#### A. Cross-catalogue leads for the 1590 calendar

This search found three third-party catalogue-aggregator entries with the same or a closely matching title:

1. Record `gj-998872wi` describes *Da Ming Wanli 18, Gengyin Datong Calendar* and labels the edition “printed in Wanli 19 (1591),” with the holding institution field set to the National Library of China.
2. Record `gj-1919658yz` describes a one-volume item with the same title and lists Nanjing Library as the holding institution; its edition field only says “Ming Wanli imprint.”
3. Record `186654r` gives a similar one-volume title and “Ming Wanli-period imprint,” without a verifiable shelfmark in the indexed snippet.

These are discovery leads from a third-party catalogue aggregator, not original catalogue records from either holding institution and not image evidence. They cannot yet be identified with National Library shelfmark `FB.108.15(7)`.

The calendar year named in the title (1590, Wanli 18, Gengyin) must be kept separate from a catalogue's claimed imprint date (Wanli 19 / 1591). The difference may describe the calendar's applicable year versus its actual printing date, or it may reflect distinct editions or catalogue transcription differences. No imprint, colophon, or original leaf image has been inspected to decide between these possibilities.

The project therefore records a “1591 imprint candidate” and a separate “Nanjing same-title candidate,” both with unresolved copy identity. Neither is accepted as day-stem-branch validation evidence.

#### B. NYPL Collections API: confirmed boundary

The current NYPL Collections API Swagger page lists root/status, search, item-detail, capture-list, and capture-metadata endpoints. However, the current retrieval session could not read the OpenAPI JSON parameter definitions or response schemas, and the web reader could not access the status endpoint. No request with guessed query parameters was issued.

The legacy Repo API page still displays its 2026-08-01 discontinuation notice and legacy registration/authentication instructions. The newer Collections API uses a different hostname and endpoint documentation. Available public evidence does not establish that the two APIs share identical authentication, coverage, or migration behavior. Legacy token requirements must not be assumed to apply to the newer API, and documentation of the newer API is not evidence that the target item or its captures have been retrieved.

Current status:
- NYPL item UUID and Image ID: supported by the official catalogue record.
- New Collections API endpoint inventory: confirmed at documentation level.
- Parameter definitions and response schemas for the target retrieval path: not obtained.
- Target item resolved through the new API: unconfirmed.
- Official image bytes, capture UUIDs, and capture sequence: not acquired/confirmed.

### Sources added

- Third-party catalogue lead, National Library holding field and claimed 1591 imprint: https://www.guoxuedashi.com/shumu/gj-998872wi.html
- Third-party catalogue lead, Nanjing Library holding field: https://www.guoxuedashi.com/shumu/gj-1919658yz.html
- Third-party catalogue lead, Ming Wanli-period imprint: https://www.guoxuedashi.com/shumu/186654r.html
- Current NYPL Collections API docs: https://api-collections.nypl.org/docs
- NYPL legacy Repo API docs and deprecation/authentication notice: https://api.repo.nypl.org/
- NYPL metadata documentation for item and capture URL structure: https://nypl-research.github.io/metadata-documentation/dc/url-structure/


## 2026-11-29 Addendum — Expanded NYPL Physical Description and Rights Qualification

### Chinese

本轮重新读取 NYPL 官方 Digital Collections 项目页的完整索引记录，补充以下可用于原始影像验真的版式信息：

- 物理尺寸：23 cm。
- 传统线装双叶形式（Double leaves, in traditional Chinese style）。
- 版框约 19 × 10.5 cm。
- 八行；单黑鱼尾；四周单边；白口。
- 上镌月份；中镌“辛酉拾壹年”；下镌页码。
- 另含“天王詔旨”，记录说明该部分为朱墨印，八行二十字。
- NYPL item timeline 标示数字化年份为 2015。
- 地点字段为 “Nanjing?”，保留问号；不可将其转写为无保留的确定出版地或刊刻地。

这些信息是 NYPL 馆藏记录对该件文献的描述，不是对第三方图像逐项观察所得。后续只有在取得影像后，才能逐项标记“视觉符合 / 不符合 / 无法判断”。

**权利说明的精确处理：** NYPL 页面同时显示 “Free to use without restriction” 的下载界面提示，并在详细 Rights Statement 中说明 NYPL 认为该项目依美国法律属于公有领域，但未判定其在其他国家/地区的版权状态，且其他司法辖区可能并非公有领域。项目文档应保留这两个层次，不应将平台提示扩写为全球范围内的法律结论。

### English

The full indexed NYPL item record adds testable physical features:

- Physical height: 23 cm.
- Traditional Chinese double-leaf format.
- Frame approximately 19 × 10.5 cm.
- Eight lines, single black fish-tail, single border on all four sides, and white mouth.
- Month engraved at the top, “辛酉拾壹年” at the centre, and page number at the bottom.
- An additional “天王詔旨” section is described as red-and-black printing, eight lines of twenty characters.
- The NYPL item timeline records digitization in 2015.
- The place field reads “Nanjing?”; the question mark must be retained and must not be converted into a definitive place of publication or printing.

These are catalogue descriptions, not visual observations made from the third-party images. Each feature can only be marked visually confirmed after the project obtains and inspects the relevant image.

**Rights qualification:** The NYPL page displays the download-interface label “Free to use without restriction,” while its detailed rights statement says NYPL believes the item is in the public domain under United States law but has not determined its status in other jurisdictions. The project must preserve this distinction and must not turn the interface label into a global legal conclusion.

### Source added

- NYPL official item record with expanded physical description, digitization timeline, place field, and rights statement: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de


## 2026-11-29 Addendum — Independent Bibliography Entry for the 1590 Datong Calendar

### Chinese

本轮检索并打开了《中国古籍善本书目·子部》数字化 PDF，在其中的“明代万历大统历书目”段落找到目标题名：

- 题名：《大明萬曆十八年歲次庚寅大統曆一卷》
- 版本著录：明萬曆刻本
- 条目下方编号：二六五
- 文献： 《中國古籍善本書目》子部（数字化 PDF 文件封面题签为“中國古籍善本書目／子部／二一”）

这项证据与《國家圖書館藏明代大統曆日彙編》目录是不同的书目来源。前者提供题名和版本类别，后者提供具体的国家图书馆馆藏号 `FB.108.15(7)`。目前可以说两种书目著录相互支持目标题名属于明万历刻本，但不能据此认定二者描述的是同一实体副本；《中國古籍善本書目》该条目未在当前可见文字中提供 `FB.108.15(7)` 馆藏号。

此条目也没有给出“万历十九年（1591）刻”的明确刊年。因此，第三方聚合目录所称1591年刻本应继续作为待核的具体版本信息，不能反向覆盖这项更一般的“明万历刻本”著录。

### English

A digitized copy of *Zhongguo Guji Shanben Shumu, Zibu* (中国古籍善本书目·子部) was opened and inspected. Its section on Ming Wanli Datong calendars includes:

- Title: *Da Ming Wanli 18, Gengyin Datong Calendar, one juan*.
- Edition statement: Ming Wanli imprint.
- Entry number printed below the catalogue column: 265.
- Bibliography: *Zhongguo Guji Shanben Shumu*, Zibu (the digitized PDF cover label reads 中国古籍善本书目 / 子部 / 二一).

This is a distinct bibliographic source from the National Library calendar catalogue. The former records the title and broad edition class; the latter identifies the National Library copy as shelfmark `FB.108.15(7)`. Together they support the bibliographic identity of a Ming Wanli-imprint calendar with this title, but they do not prove that both records describe the same physical copy. The visible entry in *Zhongguo Guji Shanben Shumu* does not provide shelfmark `FB.108.15(7)`.

This bibliography does not specify a Wanli 19 (1591) printing date. The 1591 date in the third-party aggregator therefore remains an unresolved copy-specific catalogue claim and must not overwrite the broader “Ming Wanli imprint” description.

### Source added

- Digitized *Zhongguo Guji Shanben Shumu, Zibu*, section “大明萬曆大統曆書目,” including the Wanli 18 Gengyin entry: https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf
- Relevant extracted catalogue lines: 5003–5016 in the opened PDF text.


## 2026-11-29 Addendum — NYPL Collections API Authentication and Public Capture Sequence

### Chinese

#### A. 新版 Collections API 的凭证要求已从 NYPL 官方应用配置得到确认

本轮检查 NYPL 官方公开源代码仓库 `NYPL/digital-collections` 的 QA 分支配置：

- `.env.example` 将旧 Repo API 的 `AUTH_TOKEN` 与新版 Collections API 的 `COLLECTIONS_API_AUTH_TOKEN` 分开配置。
- `COLLECTIONS_API_URL` 指向 `https://api-collections.nypl.org`（或 QA 环境）。
- 同仓库的 `ENVIRONMENTVARS.md` 搜索索引说明：`COLLECTIONS_API_AUTH_TOKEN` 是 Collections API 的认证 token，由部署环境作为 GitHub repository secret 提供；QA 使用单独的 `QA_COLLECTIONS_API_AUTH_TOKEN`。
- 官方 Dockerfile 将 `COLLECTIONS_API_AUTH_TOKEN` 作为部署构建参数并写入运行环境。

因此，已确认新版 Collections API 并非可据 Swagger 页面存在就假定匿名可调用。我们当前没有 NYPL 的 API token，也没有 NYPL 内部 parameter store / repository secret 权限。此前 web reader 无法读取 API 响应，不能被当作“服务端拒绝”的证据；但现在已知道，若要执行官方应用所使用的认证查询，必须先取得相应凭证。不得尝试绕过认证，也不得猜测 token 或伪造请求头。

**实际处理决定：**
- 暂停对生产 Collections API 的认证查询，状态记为 `blocked_by_missing_authorized_token`。
- 保留公开 Swagger 文档作为端点目录，不再把它误认为匿名访问接口。
- 不向用户索要 NYPL 内部 token；这是馆方授权凭证，不应通过普通聊天收集。
- 若未来能通过 NYPL 正式公开的研究者接口或馆方授权渠道取得访问权限，再继续 API 取证。

#### B. 不依赖 capture UUID 的公开影像序号路线

NYPL 官方元数据文档《URL Structure》明确规定：
- 公开 Digital Collections item URL：`https://digitalcollections.nypl.org/items/{item UUID}`
- 单张 capture 的公开 URL：`https://digitalcollections.nypl.org/items/{item UUID}?canvasIndex={capture sequence number}`
- capture sequence 从 0 开始，并排除在 MMS 中被 suppress 的 captures。
- capture UUID 本身不在 Digital Collections 前台公开显示；官方文档要求通过 DC Linker 进入 Metadata Management System，再从 Capture record 或 Capture Inventory 获取 UUID。

这给 1861 年太平天国历书提供了一个独立于 API 的影像定位方法：如果新版 Digital Collections 前台可访问，可以逐个尝试公开的 `canvasIndex` 序号，记录每个页面对应的可见影像、版式与页码。**但当前尚未确认该 item 的新版前台页面在本工具环境中可读，也没有取得 capture 总数或任何实际 capture 图像。**不能把 URL 结构文档当成该项目 captures 已经可访问的证明。

#### C. 1861 年 NYPL item 的 API 状态修订

- 官方馆藏记录：UUID `908e8c40-004e-0130-f94b-58d385a7bc34`、Image ID `1707705`，已确认。
- 新 API endpoint inventory：文档已确认。
- 新 API token requirement：由 NYPL 官方应用配置确认。
- 本项目可用的 API token：没有。
- item detail / captures 响应：未取得。
- public `canvasIndex` 影像：尚未读取。
- capture UUID / count / sequence：尚未确认。

### English

#### A. Authentication requirement for the new Collections API

The NYPL-maintained public source repository `NYPL/digital-collections` separates the legacy Repo API credential (`AUTH_TOKEN`) from the new Collections API credential (`COLLECTIONS_API_AUTH_TOKEN`). Its environment-variable documentation identifies the latter as the Collections API authentication token supplied through deployment secrets, with a separate QA token. The official Dockerfile also passes this credential into the deployed application environment.

This confirms that the existence of a public Swagger page does not imply anonymous API access. This research session does not have an NYPL-issued token or access to NYPL's internal parameter store or repository secrets. A web-reader failure is not proof of a server-side denial, but authenticated retrieval cannot proceed without the authorized credential. No authentication bypass, guessed token, or fabricated authorization header will be attempted.

Status: `blocked_by_missing_authorized_token`. The API query is paused pending an authorized access route.

#### B. Public capture sequence route

NYPL's official URL-structure documentation specifies public item URLs and capture URLs using `?canvasIndex={capture sequence number}`. Sequence numbers start at zero and exclude captures suppressed in the Metadata Management System. Capture UUIDs are not exposed on the public Digital Collections page; NYPL directs staff to use DC Linker and the Metadata Management System to retrieve them.

This gives the 1861 item a possible public-viewer inspection route independent of API authentication. However, the current session has not confirmed that the target item's redesigned public page is readable, and has not retrieved any capture image, capture count, or sequence. The URL convention alone is not evidence that this item's images are currently accessible.

#### C. Revised status for the 1861 NYPL item

- Official item UUID and Image ID: confirmed.
- New API endpoint inventory: documented.
- New API authentication requirement: confirmed from NYPL-maintained application configuration.
- Authorized API token available to this project: no.
- Item detail / captures response: not obtained.
- Public `canvasIndex` images: not yet inspected.
- Capture UUIDs, count, and sequence: unresolved.

### Sources added

- NYPL Digital Collections application environment example: https://github.com/NYPL/digital-collections/blob/qa/.env.example
- NYPL Digital Collections environment-variable documentation: https://github.com/NYPL/digital-collections/blob/qa/ENVIRONMENTVARS.md
- NYPL Digital Collections deployment Dockerfile: https://github.com/NYPL/digital-collections/blob/qa/Dockerfile
- NYPL metadata URL structure and capture sequence rules: https://nypl-research.github.io/metadata-documentation/dc/url-structure/


---

## 2026-11-29 research addendum: facsimile acquisition route and image-derivative identity

### 中文

#### 1. 《紫微斗數捷覽》：出版社页面重新可见库存

重新检查心一堂出版社正式商品页：

- 书名：《紫微斗數捷覽（明刊孤本）[原(彩)色本]附點校本》上下册。
- ISBN：9789888317127；出版时间：2016；两册共436页。
- 上册明确标为“古籍影印（原彩色本）”；下册为现代重排点校本。
- 页面当前显示“有货”。这是本次检索时的网页状态，不代表库存长期稳定，也不代表数字版可下载。
- 出版社说明称，上册保留底本原貌；部分页面原始印刷不清，出版社没有主观描改。下册则在点校稿基础上，参照《紫微斗數全書》《紫微斗數全集》校注、重排并添加断句标点。

研究影响：
1. 已找到明确的出版社实体原彩影印本获取渠道；不再把“完全找不到影印本”作为当前状态。
2. 取得上册后，才可以开始以影印页为主证据的逐页校勘。
3. 下册可作为编辑校注的辅助参照，不能代替上册，也不能把下册整理文字回写成原刊原文。
4. 当前尚未取得实体书或完整扫描，因此原刊逐页校勘仍为 pending，任何紫微规则不得标记为已由原刊验证。

出版社页面：https://publish.sunyata.hk/product/972.html

#### 2. 1861 年 NYPL 太平天国历书：官方页面下载选项与第三方图像分级

NYPL 官方 item 页面当前被搜索索引呈现的下载菜单包含 760px、1600px、2560px、Original 和 High Res（TIF format）选项。官方 item 身份仍以 NYPL 记录为准：Image ID 1707705、UUID 908e8c40-004e-0130-f94b-58d385a7bc34。本次网页读取器打开旧版 item 页面返回 403，因此这里只能记录官方页面索引所显示的下载选项；本次没有成功下载原始 TIFF，也没有检查其字节、页序或影像内容。

GetArchive 页面出现了多个尺寸不同的相关媒体记录，例如 2883×3840 和 5428×7230。GetArchive 自身说明其网站由 GetArchive/PICRYL 开发，并非 NYPL 开发或背书。因此：
- 这些尺寸只证明第三方页面列出了相应图像派生版本。
- 不能据此认定它们是 NYPL 当前官方原始 TIFF，也不能假设不同尺寸记录一定对应同一张 capture。
- 需要逐一建立第三方媒体记录 ID、来源链接、图像尺寸、文件哈希、可见页码和与 NYPL item/canvas 的对应关系。
- 在取得并核对具体图像前，之前从低分辨率缩略图读出的零散日干支仍只属于临时观察记录，不是正式转录。

NYPL item：https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
第三方媒体记录示例：https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-e09340

#### 3. 1590 年《大明萬曆十八年歲次庚寅大統曆》：南京图书馆线索未升级为独立馆藏核验

再次检索仍可找到第三方古籍书目聚合页，称同名一卷本馆藏于南京图书馆，并标注其书目来源为《中国古籍善本书目》。该页面明确声明其栏目只提供馆藏线索，不代表提供影印。当前未找到南京图书馆可直接核验的馆藏记录、索书号或原书影像。

因此，现阶段不能把这一页面计作南京图书馆官方目录的直接核验，也不能把它与国家图书馆目录中的 FB.108.15(7) 合并为同一副本。两者是否为不同馆藏副本、是否存在版本差异，仍待正式目录记录或实物信息裁定。

第三方线索：https://www.guoxuedashi.com/shumu/gj-1919658yz.html

### English

#### 1. Ziwei Doushu Jielan: publisher page currently lists the facsimile set as in stock

The publisher's product page was rechecked:
- Title: Ziwei Doushu Jielan (Ming-imprint rare edition), original-colour facsimile with collated edition, two volumes.
- ISBN: 9789888317127; publication year: 2016; 436 pages across two volumes.
- Volume 1 is explicitly described as a full-colour facsimile; Volume 2 is a modern reset and punctuated/collated text.
- The page currently displays “in stock”. This is a time-specific page state, not a guarantee of continuing stock and not evidence of a downloadable digital edition.
- The publisher says the facsimile preserves the source's condition, including areas where the original printing is unclear. The modern volume incorporates editorial collation against Ziwei Doushu Quanshu and Ziwei Doushu Quanji, with modern layout and punctuation.

Research consequence: a concrete publisher acquisition route now exists for the original-colour facsimile. However, no physical copy or complete scan has yet been obtained. Page-by-page collation against the facsimile remains pending; no Ziwei rule is approved as verified from the original imprint.

Publisher: https://publish.sunyata.hk/product/972.html

#### 2. 1861 NYPL Taiping calendar: official download menu versus third-party derivatives

The indexed NYPL item page displays download choices for 760px, 1600px, 2560px, Original, and High Res (TIF). The authoritative item identity remains NYPL Image ID 1707705, UUID 908e8c40-004e-0130-f94b-58d385a7bc34. The page reader returned HTTP 403 when opened in this session, so these options are recorded as visible in the official page's indexed representation only. No original TIFF was downloaded or inspected in this research pass.

Several GetArchive media records list different image dimensions, including 2883×3840 and 5428×7230. GetArchive states that its website is developed by GetArchive/PICRYL and is not developed or endorsed by NYPL. These are third-party derivative records, not proof of access to NYPL's current original TIFF. Different dimension records must not be presumed to represent the same capture without page-level matching.

The earlier day-stem-branch readings from low-resolution thumbnails remain provisional observations, not an approved transcription.

NYPL item: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
Third-party media example: https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-e09340

#### 3. 1590 Ming calendar: Nanjing Library lead remains unverified

A third-party bibliographic aggregator continues to report a one-volume copy at Nanjing Library and attributes the catalogue lead to Zhongguo Guji Shanben Shumu. The aggregator explicitly says it provides collection leads, not facsimiles. No directly verifiable Nanjing Library catalogue record, shelfmark, or original image was located in this pass.

This lead cannot be counted as direct verification from Nanjing Library, nor merged with the National Library of China's FB.108.15(7) as the same physical copy. Whether these represent separate copies or variant editions remains unresolved.

Third-party lead: https://www.guoxuedashi.com/shumu/gj-1919658yz.html

### Status changes

| Source track | Previous status | Current status |
|---|---|---|
| Jielan original-colour facsimile | Facsimile access route unclear | Publisher acquisition route identified; physical copy/scan still not acquired |
| 1861 NYPL calendar | Official image bytes not acquired | Official page's download menu identified in indexed record; original bytes still not acquired |
| 1861 GetArchive images | Third-party thumbnails/records | Multiple derivative dimensions identified; capture identity and file provenance still unresolved |
| 1590 Ming calendar | Nanjing Library third-party lead | Rechecked; still no direct Nanjing Library catalogue/image verification |



---

## 2026-11-29 correction: publisher stock status and bibliographic claim qualification

### 中文

重新直接打开心一堂《紫微斗數捷覽》商品页后，页面正文显示“无货”。此前搜索索引摘要曾显示“有货”，与直接打开的当前页面状态冲突。**本研究记录以本次直接打开的商品页正文为准：当前页面显示无货。** 搜索索引中的“有货”只作为缓存/索引状态差异保留，不得据此声称目前可下单。

商品页仍可确认该出版物的结构：上册为原彩色古籍影印，下册为现代重排点校本；ISBN 9789888317127，2016年出版，两册共436页。出版社称《紫微斗數捷覽》是现存唯一的明刊本紫微斗数古籍、海内孤本。此处必须标为“publisher's bibliographic claim”，目前没有完成跨馆藏联合目录、存世副本调查或版本学研究来独立证明“唯一”这一判断。

研究状态修订：
- 出版社正式书目页：已核验。
- 出版社页面当前库存：直接打开显示无货。
- 搜索索引库存摘要：曾显示有货，与页面正文冲突；不作为当前库存依据。
- 影印本实体获取：尚未完成。
- 原刊逐页校勘：pending。
- “现存唯一明刊本”判断：出版社主张，独立验证 pending。

### English

A direct re-open of the publisher's *Jielan* product page shows “out of stock”. An earlier search-index snippet showed “in stock”, creating a conflict between the indexed summary and the directly opened page. **This research record follows the directly opened page: the current page displays out of stock.** The indexed “in stock” text is retained only as evidence of a cache/index discrepancy and must not be used to claim that the book can currently be ordered.

The product page confirms the publication structure: Volume 1 is an original-colour facsimile; Volume 2 is a modern reset and collated edition; ISBN 9789888317127; published in 2016; 436 pages in two volumes. The publisher describes *Jielan* as the only surviving Ming-imprint Ziwei text and a unique copy in China. This must be labelled as a publisher's bibliographic claim. No independent union-catalogue census, surviving-copy survey, or bibliographical study has yet established the exclusivity claim.

Revised status:
- Publisher's bibliographic page: verified.
- Current stock on directly opened page: out of stock.
- Search-index stock snippet: previously showed in stock; conflicts with page body and is not authoritative for current availability.
- Physical facsimile acquisition: not completed.
- Page-by-page collation against facsimile: pending.
- “Only surviving Ming-imprint copy” claim: attributed to publisher; independent verification pending.

Source: https://publish.sunyata.hk/product/972.html



---

## 2026-11-29 source-page clarification: Zhongguo Guji Shanben Shumu, Wanli calendar entry

### 中文

本轮重新打开并检索了《中国古籍善本书目·子部》数字化 PDF，定位到“明代万历大统历书目”表格的文字化页面内容。该表列出《大明萬曆十八年歲次庚寅大統曆一卷》，版本著录为明萬曆刻本，表格底部对应标记为“二六五”；相邻条目包括万历十六年戊子、万历十九年辛卯等。

“二六五”可记录为该数字化书目表格中与该条目对应的底部标记。当前可搜索文字层并未证明它是馆藏索书号，也未能仅凭 OCR/网页抽取判断它究竟是条目序号还是原书页码；因此不得把它解释成南京图书馆索书号或具体馆藏编号。它与国家图书馆 FB.108.15(7) 是不同体系的标识，不可互换。

这条书目记录支持“该书名及明万历刻本版本曾被《中国古籍善本书目》著录”，但仍不能独立确认南京图书馆当前实物状态、实体副本身份或原书图像。页面/图版级核验仍需继续。

数字化 PDF：https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf

### English

This pass reopened and searched the digitized PDF of Zhongguo Guji Shanben Shumu, Zibu and located the text-extracted “Ming Wanli Datong Calendar bibliography” table. It lists Da Ming Wanli shiba nian suici gengyin Datong li yi juan, with the edition statement “Ming Wanli imprint” and a bottom marker 二六五 associated with the entry. Adjacent entries include Wanli 16 (wùzǐ) and Wanli 19 (xīnmǎo).

The marker 二六五 can be recorded as the marker printed beneath/associated with this entry in the digitized catalogue table. The searchable text layer does not establish that it is a shelfmark, and OCR/text extraction alone does not establish whether it is an entry number or printed page number. It must not be represented as a Nanjing Library call number or item identifier. It is not interchangeable with the National Library of China's FB.108.15(7).

This bibliographic entry supports the existence of a catalogue description for the title and a Ming Wanli imprint. It does not independently confirm the current physical holding, identity of a particular Nanjing Library copy, or access to its original images. Page-image-level verification remains pending.

Source PDF: https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf


---

## 2026-11-29 Addendum — NYPL API retirement clarified against current Collections API

### 中文

本轮重新核对 NYPL 官方旧 Repo API 首页。页面现明确声明：旧 Repo API 自 **2026-08-01** 起停用，并写明 **“No public API replacement is planned at this time.”** 旧 API 页面仍保留注册/认证说明，但这些说明只适用于旧服务，不能自动套用到新服务。

与此同时，NYPL 当前 Collections API Swagger 页面（`https://api-collections.nypl.org/docs`）仍公开列出 `/search`、`/items/{uuid}`、`/captures` 和 `/captures/{uuid}/metadata` 等端点。NYPL 官方应用仓库的环境配置另显示，NYPL 自己的应用会使用 `COLLECTIONS_API_AUTH_TOKEN`，并从参数存储或团队成员处取得凭证。该事实说明至少其内部/应用集成环境使用授权 token；但它本身不足以证明所有新 API 请求都要求相同认证，也不足以证明该 API 是面向公众开放的替代服务。

因此，项目将 API 状态精确记录为：
- Legacy Repo API: officially retired from 2026-08-01; NYPL says no public API replacement is planned.
- New Collections API: endpoint documentation publicly visible.
- New API authentication/access policy: not fully established from public evidence; NYPL application configuration demonstrates token use in its own integration.
- Target item/capture resolved through new API: not confirmed.
- Official image bytes downloaded: no.

**研究决策：** 不再把新 Collections API 描述为“旧公开 API 的公开替代品”；不猜测参数或凭证，不尝试绕过认证。继续优先检查 NYPL 官方 item viewer/download 页面及有明确来源链的图像文件。若必须访问受限 API，需通过 NYPL 正式授权渠道取得访问说明/凭证。

### English

A fresh check of NYPL's official legacy Repo API homepage confirms that the legacy service was discontinued on **1 August 2026** and states: **“No public API replacement is planned at this time.”** The page still contains registration and authentication instructions, but those belong to the legacy service and must not automatically be applied to the newer service.

NYPL's current Collections API Swagger page (`https://api-collections.nypl.org/docs`) publicly lists endpoints including `/search`, `/items/{uuid}`, `/captures`, and `/captures/{uuid}/metadata`. Separately, the environment configuration in NYPL's official application repository shows that NYPL's own application uses `COLLECTIONS_API_AUTH_TOKEN`, with credentials obtained from a parameter store or a teammate. This demonstrates token use in that application/integration context; it does not, by itself, prove that every new API request has the same authentication requirement or that the service is a public replacement for the retired API.

The project's precise status is therefore:
- Legacy Repo API: officially retired from 2026-08-01; NYPL states that no public API replacement is planned.
- New Collections API: endpoint documentation is publicly visible.
- New API authentication/access policy: not fully established from public evidence; NYPL application configuration demonstrates token use in its own integration.
- Target item/capture resolved through the new API: not confirmed.
- Official image bytes downloaded: no.

**Research decision:** Do not describe the new Collections API as a public replacement for the retired public API. Do not guess parameters or credentials or attempt to bypass authentication. Continue prioritising the official NYPL item viewer/download route and image files with a verifiable provenance chain. If restricted API access is necessary, obtain access instructions or credentials through NYPL's authorised channels.

### Sources
- NYPL legacy Repo API retirement notice: https://api.repo.nypl.org/
- NYPL current Collections API Swagger: https://api-collections.nypl.org/docs
- NYPL application environment example: https://github.com/NYPL/digital-collections/blob/main/.env.example


---

## 2026-11-29 Addendum — visual confirmation of the Wanli 18 bibliography entry and renewed publisher stock discrepancy

### 中文

#### A. 《中國古籍善本書目·子部》：万历十八年条目图版复核

本轮检索结果提供了数字化 PDF 中“明代万历大统历书目”表格的版面图像描述。图版按右至左排列，明确列出：

- 《大明萬曆十八年歲次庚寅大統曆一卷》
- 版本著录：明萬曆刻本
- 条目下方标记：二六五

该图版证据补强了此前从 OCR/文本抽取获得的条目识别，确认“二六五”确实是版面中与万历十八年条目相邻/对应的三位数字标记，而不只是文本抽取错位。但现有证据仍不能确定该标记的编目学功能（例如页码、条目序号或分类编号），更不能将其解释为南京图书馆索书号或馆藏号。

该书目图版不是1590年历书本身。它不能提供历书日干支、叶码、刊记、版框或实际馆藏副本身份。原书影像与南京图书馆直接目录记录仍待取得。

#### B. 《紫微斗数捷览》出版社库存：索引与页面正文再度冲突

本轮搜索索引结果显示心一堂商品页摘要为“有货”，但直接打开同一商品页后，页面正文库存字段仍为“无货”。因此不能声称该书当前可以下单。库存状态记录为：

- Directly opened publisher page: displays “无货”.
- Search-index result: displays “有货”.
- Current availability: unresolved due to conflicting representations; direct page body is the controlling observation for this pass.
- Bibliographic structure: ISBN 9789888317127; two volumes; Volume 1 original-colour facsimile; Volume 2 modern reset/collated text; 436 pages; 2016.
- Physical acquisition and page-level collation: pending.

出版社关于“现存唯一明刊本”的说法仍属于出版社书目主张，尚未独立验证。

### English

#### A. Visual-page check of the Wanli 18 entry in Zhongguo Guji Shanben Shumu, Zibu

This pass surfaced a visual-page description of the digitised PDF's “Ming Wanli Datong Calendar bibliography” table. Read from right to left, the page visibly lists:

- Da Ming Wanli shiba nian suici gengyin Datong li yi juan
- Edition statement: Ming Wanli imprint
- A three-character-number marker beneath/associated with the entry: 二六五

This visual-page evidence strengthens the earlier OCR/text-extraction identification and confirms that 二六五 is visibly associated with the Wanli 18 entry in the table. It does not establish the bibliographical function of that marker (page number, entry number, or classification marker), and it must not be represented as a Nanjing Library shelfmark or holding identifier.

The bibliography page is not the 1590 calendar itself. It provides no day stem-branch readings, leaf numbers, colophon, printing-frame details, or identity of a particular surviving copy. Original calendar images and a direct Nanjing Library catalogue record remain outstanding.

#### B. Publisher stock status for Ziwei Doushu Jielan: index/page conflict recurs

The search-index result for the publisher's product page displays “in stock”, while directly opening the same product page again displays “out of stock”. It is therefore not safe to claim that the book can currently be ordered. Record the status as:

- Directly opened publisher page: displays “无货” (out of stock).
- Search-index result: displays “有货” (in stock).
- Current availability: unresolved because the representations conflict; the direct page body is the controlling observation for this pass.
- Bibliographic structure: ISBN 9789888317127; two volumes; Volume 1 original-colour facsimile; Volume 2 modern reset/collated text; 436 pages; published 2016.
- Physical acquisition and page-level collation: pending.

The publisher's “only surviving Ming-imprint copy” statement remains an attributed bibliographical claim, not an independently established conclusion.

### Sources
- Digitised Zhongguo Guji Shanben Shumu, Zibu PDF: https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E目_%E5%AD%90%E部_2.pdf
- Ming calendar index / NLC holding list: https://ytliu0.github.io/ChineseCalendar/MingCalendar_index.html
- Publisher product page: https://publish.sunyata.hk/product/972.html


---

## 2026-11-29 Addendum — Jiangsu Ancient Books Integrated Digital Resources Platform identified as a direct Nanjing Library access route

### 中文

#### A. 新发现：南京图书馆主导的江苏省古籍数字资源集成平台

本轮找到并核对了南京图书馆（江苏省古籍保护中心）建设的“江苏省古籍数字资源集成平台”。南京大学图书馆的资源介绍说明，该平台由南京图书馆开发，包含古籍数字影像阅览、书目综合检索、展览与活化利用等模块；平台通过“联合目录”检索站内古籍影像和书目条目。该馆说明数字影像可在注册登录后在线阅览。

中国古籍保护网于2024年12月25日发布的介绍进一步给出平台规模：当时平台提供104,807条古籍目录记录；全文影像共5,035部、24,644册、3,272,938页，其中包括1,084部明本。该数据是平台整体资源规模，不代表目标《大明萬曆十八年歲次庚寅大統曆》已被收录，也不代表该书影像可公开下载。

官方平台入口：
- https://zggj.jslib.org.cn/
- 南京大学图书馆平台说明：https://lib.nju.edu.cn/info/1444/3958.htm
- 中国古籍保护网平台规模说明：https://www.nlc.cn/pcab/zx/xw/20241225_2642426.shtml

#### B. 对万历十八年历书的检索状态

本轮已尝试通过公开网页索引检索平台域名及目标书名（“大明萬曆十八年”“大明万历十八年”“萬曆十八年 大統曆”），没有得到平台内目标记录。平台主页也未能由当前网页读取环境直接打开。这些失败只表示本轮检索环境没有取得结果，不能推断平台无此书、平台不可访问或书目记录不存在。

下一步应在平台实际“联合目录”界面内分别检索：
1. 大明萬曆十八年歲次庚寅大統曆
2. 大明万历十八年岁次庚寅大统历
3. 萬曆十八年大統曆
4. 庚寅大統曆
5. 南京圖書館馆藏线索及《中國古籍善本書目》相关题名

如命中条目，必须记录平台原始书目字段、馆藏机构、索书号/登录号、影像册数、卷册/叶码和访问权限；先确认是否确为万历十八年庚寅本，再检查原始叶面。平台汇总规模或同名目录条目不能替代逐项核验。

#### C. 当前证据状态更新

- NLC Ming Calendar index: exact 1590 title and shelfmark FB.108.15(7) recorded.
- Zhongguo Guji Shanben Shumu visual bibliography plate: title and Ming Wanli imprint visually supported; marker 二六五 function unresolved.
- Jiangsu platform: authoritative institutional access route identified; platform-wide catalogue/image holdings documented; target title not yet found.
- Nanjing Library specific copy: still not independently matched to a direct catalogue record.
- Original calendar page image: not acquired.
- Day stem-branch transcription and date mapping: pending.

### English

#### A. Newly identified route: Jiangsu Ancient Books Integrated Digital Resources Platform

This pass identified the Jiangsu Ancient Books Integrated Digital Resources Platform, developed by Nanjing Library / the Jiangsu Provincial Center for the Preservation of Ancient Books. Nanjing University Library's resource guide describes its modules for digitised-book viewing, bibliographic searching, exhibitions, and knowledge activation. Its “Union Catalogue” searches both digitised holdings and catalogue records. The guide states that readers can view digitised books online after registration and login.

A 25 December 2024 notice from the National Center for the Preservation of Ancient Books reports the platform's scale at that time: 104,807 catalogue records and full-text images covering 5,035 works, 24,644 volumes, and 3,272,938 pages, including 1,084 Ming-dynasty works. These are platform-wide totals. They do not establish that the target Wanli 18 calendar is included or that its images are publicly downloadable.

Official entry point:
- https://zggj.jslib.org.cn/
- Nanjing University Library guide: https://lib.nju.edu.cn/info/1444/3958.htm
- National Center for the Preservation of Ancient Books overview: https://www.nlc.cn/pcab/zx/xw/20241225_2642426.shtml

#### B. Search status for the Wanli 18 calendar

This pass attempted public-index searches restricted to the platform domain using the title variants “大明萬曆十八年”, “大明万历十八年”, and “萬曆十八年 大統曆”. No target record was returned. The platform homepage could not be read by the current web retrieval environment. These are limitations of this search pass; they do not show that the platform lacks the item, that the platform is inaccessible to users, or that no catalogue record exists.

The next operational step is to search the platform's own Union Catalogue interface using these variants:
1. 大明萬曆十八年歲次庚寅大統曆
2. 大明万历十八年岁次庚寅大统历
3. 萬曆十八年大統曆
4. 庚寅大統曆
5. The title as cited in Zhongguo Guji Shanben Shumu, together with Nanjing Library holding clues.

If a record is found, capture its exact bibliographic fields, holding institution, call number or accession identifier, image/volume count, volume and leaf identifiers, and access conditions. Confirm that it is specifically the Wanli 18 gengyin edition before examining any calendar leaf. Platform-wide statistics or a same-title catalogue entry are not substitutes for copy-level verification.

#### C. Evidence status

- NLC Ming Calendar index: exact 1590 title and shelfmark FB.108.15(7) recorded.
- Zhongguo Guji Shanben Shumu visual bibliography plate: title and Ming Wanli imprint visually supported; function of 二六五 unresolved.
- Jiangsu platform: authoritative institutional access route identified; platform-wide catalogue and image holdings documented; target title not yet located.
- Specific Nanjing Library copy: not yet matched to a direct catalogue record.
- Original calendar page image: not acquired.
- Day stem-branch transcription and date mapping: pending.

### Sources
- Jiangsu Ancient Books Integrated Digital Resources Platform: https://zggj.jslib.org.cn/
- Nanjing University Library platform guide: https://lib.nju.edu.cn/info/1444/3958.htm
- National Center for the Preservation of Ancient Books, 2024-12-25: https://www.nlc.cn/pcab/zx/xw/20241225_2642426.shtml


---

## 2026-11-29 Addendum — exact-head Actions verification

### 中文

重新查询仓库 main 分支的 Actions 运行列表后，确认最新研究提交 `204370dcba7ddd8d949f426909b8258fb8ed8498` 对应的两项工作流均已完成且成功：
- CI run `46226456562`: success
- GitHub Pages deployment run `46226456523`: success

因此，上一版记录中“最新提交尚未发现对应 Actions run”的状态已被后续查询纠正。此状态只适用于该精确 commit SHA，不应外推为未来提交也已通过。

### English

A fresh query of the repository's main-branch Actions runs confirms that both workflows for the exact research commit `204370dcba7ddd8d949f426909b8258fb8ed8498` completed successfully:
- CI run `46226456562`: success
- GitHub Pages deployment run `46226456523`: success

This corrects the earlier note that no run had yet been found for the latest commit. The result applies only to this exact commit SHA and must not be extrapolated to later commits.


---

## 2026-11-29 Addendum — exact facsimile locator for the 1590 calendar and collation methodology

### 中文

#### A. 关键进展：国家图书馆出版社目录给出第四册第195页

本轮直接打开国家图书馆出版社的正式产品记录，核实《国家图书馆藏明代大统历日汇编（全六册）》的书目信息：
- 编者：本社古籍影印室
- ISBN：978-7-5013-3358-5/K·1421
- 出版日期：2007-09-11
- 全六册；出版社产品页当前显示“有书”（仅为该页面当前库存提示，不代表已下单或可跨境配送）
- 产品简介称全套收录明代正统至崇祯时期《大统历》99种、105册，所收历书均为明刻本。

更重要的是，出版社正式目录明确列出：
- 第四册第67项：《大明万历十八年（1590）岁次庚寅大统历》
- 起始页：195
- 下一项《大明万历二十年（1592）岁次壬辰大统历》起始页：227

因此，我们现在拥有一个直接来自出版社目录的可复核定位：**第四册，目录项67，起始页195**。这与此前国家图书馆藏明代历书目录的馆藏号 FB.108.15(7) 对应的是同一年份、同一题名，但二者属于不同层级的记录：FB.108.15(7) 是原馆藏目录标识；第四册第195页是2007年影印汇编的页码。不得把它们混作同一个编号。

出版社产品页另列“图书文件下载（TXT）”和“目录附件下载”，但本轮没有成功取得历书原始图像或完整电子书。产品页显示有库存，也不等于数字影像开放。

#### B. 影印页与原历叶的映射：重要的校勘方法

汪小虎《颁历授时的半成品——〈大明泰昌元年大统历〉残历考》在讨论《汇编》影印形式时说明：明代民历的包背装原本按月编排，每月一叶；《汇编》采用32开影印时，将原历一叶拆分为两页影印。该文并以泰昌元年残历的月份内容说明，影印本六页月份内容对应原历三叶。

该细节非常重要：未来即使取得《汇编》第四册的扫描，也不能简单将“影印页数”当作“原书叶数”。转录数据库必须分别保存：
1. 影印汇编页码（facsimile page）
2. 原历叶序（original leaf sequence）
3. 原历版面正/反或折页关系（若能判定）
4. 原图像文件及其哈希
5. 该页是否为封面、月份节气、方位图、月份日历、纪年表或官职尾页

该文也总结民历常见结构：封面、月份节气、年神方位图、逐月日历，以及纪年/宜忌/钦天监官职等尾页。此结构可作为图像整理时的检查清单，但不能预先假定1590年目标本每一部分都完整保存，仍须逐页观察。

#### C. 版本差异风险：不能只用“同年”作为等同条件

另一项研究指出，存世明代《大统历》存在民历与王历等不同用途版本；《国家图书馆藏明代大统历日汇编》还收录每月一页与每半月一页两种形制，某些年份同年有不同版本，而且宜忌内容可能不同。该研究列出的每半月一页版本年份包括嘉靖十年、十一年，万历十二年、十六年、四十一年、四十四年、四十五年；万历十八年不在其列举名单中。

这只是该研究对《汇编》样本的形制归纳，尚不能替代对1590年本实物/影印页的检查。后续规则建库必须保留版本身份字段，不能把同一公历年或同一岁次下的所有历书自动合并。

#### D. 江苏平台访问方式说明存在不一致

南京大学图书馆资源说明称，读者注册登录后可在线阅览平台古籍影像；苏州大学图书馆的2024年资源介绍则写明“以游客方式登录即可浏览全文”。两份高校图书馆资源说明对访问方式的描述不一致，可能反映不同时间、不同资源模块或平台配置差异。当前不能统一宣称平台所有影像均需注册，也不能宣称所有资源都可匿名浏览。实际权限需在平台具体条目上测试。

#### E. 证据状态更新

- Original NLC shelfmark: FB.108.15(7), recorded in the NLC Ming Calendar index.
- 2007 official facsimile set: ISBN 978-7-5013-3358-5/K·1421, six volumes, publisher record verified.
- Exact facsimile locator: Volume 4, item 67, starting page 195; next calendar begins at page 227.
- Original calendar leaves/images: not acquired.
- Mapping between facsimile pages and original leaves: methodological description available; target copy not yet collated.
- Daily stem-branch transcription: pending.
- Date mapping and computational validation: pending.

### English

#### A. Key progress: the publisher's catalogue gives an exact facsimile locator

The official National Library of China Publishing House product record for *Guojia tushuguan cang Mingdai Datong liri huibian* (six volumes) has been opened and checked. The record identifies:
- Compiler: the publisher's Ancient Books Facsimile Office
- ISBN: 978-7-5013-3358-5/K·1421
- Publication date: 11 September 2007
- Six-volume set; the publisher page currently displays “有书” (in stock), which is only a page-level stock indication and does not establish an order or international delivery.
- The publisher describes the set as containing 99 types and 105 volumes of Ming Datong calendars from the Zhengtong through Chongzhen periods, all described as Ming imprints.

Most importantly, the publisher's table of contents lists:
- Volume 4, item 67: *Da Ming Wanli shiba nian (1590) suici gengyin Datong li*
- Starting page: 195
- The next item, the Wanli 20 (1592) calendar, starts on page 227.

We therefore now have a publisher-sourced, reproducible locator: **Volume 4, item 67, starting at page 195**. This corresponds to the same year and title as the NLC catalogue entry FB.108.15(7), but the identifiers belong to different levels: FB.108.15(7) is the original holding-list identifier; page 195 is the pagination of the 2007 facsimile compilation. They must not be conflated.

The publisher page also lists “Book file download (TXT)” and “contents attachment download”, but this pass did not obtain the original calendar images or a complete digital copy. A stock notice is not evidence of digital-image access.

#### B. Mapping facsimile pages to original leaves

Wang Xiaohu's study, “A half-finished calendar promulgation: a study of the damaged *Datong li* for the first year of Taichang”, explains that the Ming civilian calendar was a butterfly/back-wrapped bound book arranged at one original leaf per month. In the 32mo facsimile format used by the compilation, one original calendar leaf was split across two reproduced pages. The article gives an example in which six reproduced monthly pages correspond to three original leaves.

This is a critical collation detail. If scans of Volume 4 become available, reproduced page count must not be mistaken for original leaf count. The transcription database should separately preserve:
1. Facsimile compilation page number
2. Original leaf sequence
3. Original page/verso or folded-leaf relationship, where determinable
4. Original image file and its hash
5. Page role: cover, monthly solar-term page, directional diagram, monthly calendar, chronological table, or official colophon/office list

The article also describes a common civilian-calendar structure: cover, monthly solar terms, annual deity-direction diagram, month-by-month calendar, and closing chronological/auspicious-inauspicious/official-name pages. This is a collation checklist, not proof that every component survives in the target 1590 copy.

#### C. Edition risk: the same year does not guarantee the same text

A separate study reports multiple forms and uses of surviving Ming Datong calendars, including civilian and court calendars, and calendars arranged one page per month or one page per half-month. Some years have more than one surviving form, and their almanac annotations can differ. The study's list of half-month-page examples includes Jiajing 10 and 11 and Wanli 12, 16, 41, 44, and 45; Wanli 18 is not among the listed examples.

This is a secondary-study summary of the compilation's sample, not a substitute for examining the 1590 facsimile itself. The rules database must preserve edition identity and must not merge all calendars merely because they share a Gregorian year or sexagenary year.

#### D. Conflicting descriptions of Jiangsu platform access

Nanjing University Library says readers can view platform images after registration and login. Suzhou University Library's 2024 resource guide says the full text can be browsed after entering as a guest. These institutional guides describe access differently. The discrepancy may reflect different dates, resource modules, or platform configurations. We cannot currently claim that all images require registration, nor that all resources are anonymously accessible. Permissions must be tested against the specific platform record.

#### E. Evidence status

- Original NLC shelfmark: FB.108.15(7), recorded in the NLC Ming Calendar index.
- Official 2007 facsimile set: ISBN 978-7-5013-3358-5/K·1421; six volumes; publisher record verified.
- Exact facsimile locator: Volume 4, item 67, starting page 195; next calendar starts at page 227.
- Original calendar leaves/images: not acquired.
- Facsimile-to-original-leaf mapping: methodological description available; target copy not yet collated.
- Daily stem-branch transcription: pending.
- Date mapping and computational validation: pending.

### Sources
- National Library of China Publishing House, official product and contents page: https://www.nlcpress.com/productview.aspx?id=4027
- Wang Xiaohu, “颁历授时的半成品——《大明泰昌元年大统历》残历考” (2010 journal article; authorised expanded online publication): https://m.sohu.com/n/482310049/
- “明代大统历日原来有这么多种，看看你都知道哪些！”: https://wapbaike.baidu.com/tashuo/browse/content?id=dfe13240993d5068bfb97fe9
- Nanjing University Library, Jiangsu platform guide: https://lib.nju.edu.cn/info/1444/3958.htm
- Soochow University Library, Jiangsu platform guide: https://library.suda.edu.cn/_t256/5a/6e/c4807a612974/pagem.htm
- NLC Ming calendar index: https://ytliu0.github.io/ChineseCalendar/MingCalendar_index.html

---
## Follow-up access investigation — 2026-11-29 (round 2)

### G. New access route for Ziwei Doushu Jielan: Google Play ebook and POD listing

A new, materially useful access lead was found for the 2016 two-volume publication.

1. Google Play Books product record:
   - Product page: https://play.google.com/store/books/details/%E9%A6%AE%E4%B8%80_%E5%BF%83%E4%B8%80%E5%A0%82%E8%A1%93%E6%95%B8%E5%8F%A4%E7%B1%8D%E6%95%B4%E7%90%86%E7%B7%A8%E6%A0%A1%E5%B0%8F%E7%B5%84_%E6%95%B4%E7%90%86_%E7%B4%AB%E5%BE%AE%E6%96%97%E6%95%B8%E6%8D%B7%E8%A6%BD_%E6%98%8E%E5%88%8A%E5%AD%A4%E6%9C%AC_%E5%8E%9F_%E5%BD%A9_%E8%89%B2%E6%9C%AC_%E9%99%84_%E9%BB%9E%E6%A0%A1%E6%9C%AC_%E4%BA%8C%E5%86%8A%E4%B8%8D%E5%88%86%E5%94%AE?id=rZRcCwAAQBAJ
   - Google Play identifies the item as an ebook, 462 pages, published February 2016 by 獨立作家－心一堂, with a displayed purchase price and a Free sample option.
   - Its description distinguishes the facsimile presentation from the appended modern punctuated/annotated text, and states that some source pages were already blurred in the underlying copy.
   - Limitation: the public page metadata and description do not establish that every ebook page is a direct image of the original color facsimile. The free sample has not yet been inspected page by page, and no ebook has been purchased or downloaded. Do not treat this listing as acquired source images.
   - Google Books bibliographic record: https://books.google.com/books?id=rZRcCwAAQBAJ

2. Showwe Books / publisher-distributor POD listing:
   - Product page: https://store.showwe.tw/books.aspx?b=10580
   - It explicitly labels the item POD and identifies the publisher as 心一堂 (秀威代理)(秀威經銷), ISBN 9789888317127.
   - The description identifies the underlying title as 新刻纂集紫微斗數捷覽, four juan, four thread-bound volumes, reportedly printed in Wanli 9 (1581) by the Wangshi Luochuan bookshop in Jinling/Nanjing.
   - It states the modern set includes a color facsimile and a separate punctuated/annotated text. These are publisher/distributor descriptions, not independent verification of the original imprint or the physical fidelity of a newly printed POD copy.
   - The listing provides a purchase route, not a free digitized primary source.

3. Retail availability is inconsistent and time-sensitive:
   - The publisher's own product page is currently indexed as 有貨; the directly opened page's product information and stock text should be rechecked at the time of any order.
   - Other reseller records show differing stock signals: some list one copy, while another lists sold out. These are vendor inventory claims, not confirmation that a copy can be shipped to the researcher.
   - No purchase was made and no external transaction was initiated.

Research consequence: the access problem is no longer “no known route to the color facsimile.” A paid ebook and a POD route are now documented. The next permissible step is to inspect the free sample and compare its page types against the publisher's stated two-part structure; acquisition of the complete copy requires the user's own purchase decision. Until pages are actually inspected, the rule evidence status remains unchanged: no rule is approved from this discovery alone.

### H. Reconfirmation of the 1590 calendar's official facsimile locator

The National Library of China Publishing House product page was opened directly again:
https://www.nlcpress.com/productview.aspx?id=4027

The page currently states:
- Set title: 国家图书馆藏明代大统历日汇编（全六册）
- ISBN: 978-7-5013-3358-5/K·1421
- Publication date: 2007-09-11
- Stock text: 有书
- It lists both a TXT book-file download and a contents attachment download.
- Volume 4, item 67 is 大明万历十八年（1590）岁次庚寅大统历, beginning on facsimile page 195.
- The next item, the Wanli 20 (1592) calendar, begins on page 227.

The 有书 notice indicates a publisher-side stock signal only. It is not a statement that the calendar's page images are freely downloadable. The page's visible download labels have not yielded the original calendar image files in this investigation. No scan has been acquired.

The publisher's detailed contents page also confirms the neighboring entries and their pagination. This strengthens the reproducible bibliographic locator, but does not resolve the original leaf sequence, collation, or daily stem-branch readings.

### I. Negative-search boundary for Nanjing / Jiangsu digital catalogues

Targeted public-index searches using the full traditional title, simplified title, and shortened 萬曆十八年 / 庚寅大統曆 forms did not return a directly verifiable Nanjing Library or Jiangsu Ancient Books Digital Platform item record in this pass.

This is strictly a search-result limitation. It does not establish that Nanjing Library lacks the item or that the Jiangsu platform has no digitized copy. The third-party catalogue lead that attributes a copy to Nanjing Library and cites 中國古籍善本書目 remains an unverified holding lead until checked against the institution's own catalogue or a platform record.

### J. GitHub Actions verification correction for commit 064cf7b

The repository Actions API was queried again and filtered by the exact head SHA:
064cf7b09344e1347f8bc2de67865bf80384e25e

Both push-triggered workflows are present and completed successfully:
- Deploy web app to GitHub Pages — run 46226635090 — success.
- CI — run 46226635119 — success.

This supersedes the earlier note that no matching Actions run had been found. The earlier query result was incomplete; the exact-SHA-filtered run list is the controlling evidence.

### Current evidence state after this pass

| Track | New result | What remains unverified |
|---|---|---|
| 1590 Wanli 18 calendar | Official six-volume facsimile locator reconfirmed; publisher currently displays stock | Actual page images, original leaf sequence, daily stem-branch transcription, date mapping |
| Ziwei Doushu Jielan | Paid Google Play ebook and Showwe POD access routes identified; 1581/Jinling imprint details surfaced as publisher description | Actual ebook sample pages, full facsimile page inspection, independent imprint verification, rule collation |
| 1861 Taiping calendar | No new original-image acquisition in this pass | NYPL original TIFF/image bytes, capture-level mapping, formal transcription |
| CI / Pages | Both exact-SHA workflows for 064cf7b confirmed successful | No outstanding CI claim for that commit |

### Sources added in this follow-up
- Google Play Books, Ziwei Doushu Jielan: https://play.google.com/store/books/details/%E9%A6%AE%E4%B8%80_%E5%BF%83%E4%B8%80%E5%A0%82%E8%A1%93%E6%95%B8%E5%8F%A4%E7%B1%8D%E6%95%B4%E7%90%86%E7%B7%A8%E6%A0%A1%E5%B0%8F%E7%B5%84_%E6%95%B4%E7%90%86_%E7%B4%AB%E5%BE%AE%E6%96%97%E6%95%B8%E6%8D%B7%E8%A6%BD_%E6%98%8E%E5%88%8A%E5%AD%A4%E6%9C%AC_%E5%8E%9F_%E5%BD%A9_%E8%89%B2%E6%9C%AC_%E9%99%84_%E9%BB%9E%E6%A0%A1%E6%9C%AC_%E4%BA%8C%E5%86%8A%E4%B8%8D%E5%88%86%E5%94%AE?id=rZRcCwAAQBAJ
- Showwe Books, POD listing: https://store.showwe.tw/books.aspx?b=10580
- National Library of China Publishing House, official facsimile set: https://www.nlcpress.com/productview.aspx?id=4027
- Google Books bibliographic record: https://books.google.com/books?id=rZRcCwAAQBAJ

---
## Follow-up source-access investigation — 2026-11-29 (round 3)

### K. *Ziwei Doushu Jielan*: verified preview route, but preview pages remain uninspected

The Showwe Books product page was opened directly:
https://store.showwe.tw/books.aspx?b=10580

It provides:
- ISBN 9789888317127
- POD designation
- List price NT$4,800 and displayed promotional price NT$4,320
- A “免費試閱” (free sample) link
- The free-sample link redirects to a Google Play Books search page for the ISBN, rather than exposing page images directly in the browser-readable page.

The Google Play Books item page was also opened directly:
https://play.google.com/store/books/details?id=rZRcCwAAQBAJ

It explicitly identifies:
- Ebook, 462 pages
- February 2016 publication
- A displayed purchase price and “Free sample”
- Publisher description of a two-part publication: original-color facsimile material and a separate punctuated/annotated text.
- The publisher description says some pages in the source copy were already poorly printed / blurred and were retained without alteration.

Important distinction: the product metadata and descriptive statement establish that a sample route exists, but this web inspection did not expose the sample's actual page content. No claim is made that the free sample contains original facsimile pages. No ebook was purchased and no POD order was placed.

Research procedure for the next pass:
1. Open the Google Play Books item page in a normal signed-in browser.
2. Use the visible “Free sample” action, if available in the user's region.
3. Record the sample's first and last available page, page numbering, whether each page is facsimile image or modern re-typesetting, and whether the sample includes title page, colophon, or any rule-bearing material.
4. Do not transcribe rules from the modern punctuated section as if they were direct original-print readings.
5. If the sample is inaccessible or excludes useful pages, mark the acquisition path as user-purchase-dependent; do not attempt DRM circumvention or account-restricted extraction.

### L. NYPL access model: old Repo API versus current Collections API

The NYPL legacy Repo API documentation states that API use required an access token and documents a capture-level data model:
- An item consists of one or more captures.
- Captures correspond to physical components such as book pages.
- Each capture may have corresponding image, video, or audio assets.
- The legacy API could return image derivative links and, for eligible material, a high-resolution TIFF link.
- The same documentation now displays the notice that the Repo API is deprecated from 2026-08-01 and that no public API replacement is planned.

Sources:
- Legacy API: https://api.repo.nypl.org/
- NYPL API client documentation: https://github.com/NYPL-publicdomain/api-client

A separate, currently published NYPL Collections API Swagger page is available:
https://api-collections.nypl.org/docs

Its documented endpoint inventory includes:
- GET /search
- GET /captures
- GET /captures/{uuid}/metadata
- GET /collections and related endpoints
- GET /rights/derivatives

This establishes that a current API documentation surface exists. It does not establish that the 1861 target item is resolvable through it, that all endpoints are anonymously callable, or that it returns original TIFF bytes. The OpenAPI JSON endpoint is visible, but this pass did not establish the target item's new-API identifier or obtain a successful target capture response.

Access-state correction:
- Legacy Repo API: documented as deprecated from 2026-08-01; its published docs say no public API replacement is planned.
- New Collections API: current public Swagger documentation exists.
- Target item lookup in the new API: not confirmed.
- Capture UUID mapping for target item: not confirmed.
- Original TIFF or official image bytes: not acquired.
- No token was guessed, reused, or bypassed.

The 1861 NYPL item remains catalog-confirmed:
https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
The official catalogue record advertises 760px, 1600px, 2560px, Original, and High Res TIFF download options. Browser retrieval of the item page itself returned HTTP 403 in this pass, so the menu's advertised options must not be reported as downloads completed.

### M. Additional NYPL comparison record — 1859 Taiping pamphlet

A second NYPL item in the same Taiping source collection was located:
- Title: *Tai ping tian guo ji wei jiu nian hui shi ti*
- Date issued: 1859
- NYPL B-number: b18004717
- UUID: 853d8940-004e-0130-8ef3-58d385a7bc34
- Rare Book Division, shelf locator *OVQ 09-87
- Physical description: 2 leaves; 24 cm
- Catalogue description: traditional Chinese double leaves; frame approximately 19 × 11 cm; 10 lines, 24 characters per line; single black fish-tail; double-sided borders; white mouth.

Official record:
https://old-digitalcollections.nypl.org/items/6d7dbc3d-d525-0082-e040-e00a18063a5e

This is a separate 1859 pamphlet, not a calendar and not the target 1861 item. Its catalogue description can help characterize the same collection's bibliographic records and physical-description conventions, but it cannot be used to infer the 1861 calendar's layout or contents. All physical-format claims remain catalogue-derived until images are examined.

### N. Exact-SHA CI confirmation for the previous documentation commit

The previous research documentation commit:
1b5365ae106a38c24c43807017a28e376ddbc4c9

was rechecked through the Actions API by exact head SHA. Both push workflows have now completed successfully:
- CI — run 46226742700 — success.
- Deploy web app to GitHub Pages — run 46226742718 — success.

This closes the pending status reported immediately after that commit.

### Current evidence status after round 3

| Track | Confirmed in this pass | Still pending |
|---|---|---|
| *Ziwei Doushu Jielan* | Direct product page, POD price, free-sample route, Google Play 462-page ebook record and two-part publication description | Actual preview page inspection, original-page identification, complete source collation |
| 1590 Wanli 18 calendar | No new image access; official locator remains Volume 4, page 195 | Image acquisition, original leaf mapping, transcription |
| 1861 Taiping calendar | NYPL legacy API retirement boundary and current Collections API endpoint inventory clarified; related 1859 record found | Target resolution in new API, capture map, original TIFF acquisition, transcription |
| CI / Pages for prior commit | Both workflows succeeded for 1b5365a | Current commit's workflows will be checked after this update |

### Sources added in this follow-up
- Showwe Books, *Ziwei Doushu Jielan* POD page: https://store.showwe.tw/books.aspx?b=10580
- Google Play Books item page: https://play.google.com/store/books/details?id=rZRcCwAAQBAJ
- NYPL legacy Repo API: https://api.repo.nypl.org/
- NYPL Collections API Swagger: https://api-collections.nypl.org/docs
- NYPL Digital Collections API client: https://github.com/NYPL-publicdomain/api-client
- NYPL 1861 calendar catalogue record: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
- NYPL 1859 Taiping pamphlet catalogue record: https://old-digitalcollections.nypl.org/items/6d7dbc3d-d525-0082-e040-e00a18063a5e

---
## Follow-up source-access investigation — 2026-11-29 (round 4)

### O. NYPL 1861 calendar: official BookReader route discovered, but page content remains blocked to this retrieval channel

The official NYPL item record exposes a BookReader path:
https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de/book

The page is indexed by search and returns the title plus a “Page 1” / “About this book” BookReader shell. However, opening the BookReader page through the current retrieval channel returns HTTP 403. The record's main item page also advertises image download options (760px, 1600px, 2560px, Original, High Res TIFF), but no image bytes were acquired in this pass.

This is a useful distinction:
- Official BookReader URL exists and is indexed.
- Reader shell/page-one label is discoverable.
- Actual page image and page sequence are not retrievable through this channel.
- No direct original image URL or capture UUID has been established.
- Do not claim page 1 has been visually inspected.

The target's official NYPL identity remains:
- UUID 908e8c40-004e-0130-f94b-58d385a7bc34
- Image ID 1707705
- B-number b18005000
- Shelf locator *OVQ 09-87
- Date issued 1861
- Place field “Nanjing?” (question mark retained).

Official item and reader:
- https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
- https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de/book

### P. NYPL current API documentation: endpoint inventory confirmed; no target request executed successfully

The current Collections API Swagger page was freshly indexed and confirms these routes:
- GET /search
- GET /captures
- GET /captures/{uuid}/metadata
- GET /items/{uuid}
- GET /items/{uuid}/citations
- POST /rights/derivatives
and collection/division routes.

The OpenAPI document is linked as /openapi.json. This pass could not extract its parameter schemas from the browser-readable documentation, nor obtain a successful request for the 1861 item. The mere presence of public Swagger docs is not proof that all routes are anonymous or that the API returns original TIFF files.

The retired Repo API documentation is still indexed and states:
- Authentication was required, either direct login or an API access token.
- Legacy API documentation says the Repo API would be deprecated from 2026-08-01 and no public API replacement was planned.
- Legacy image links were available for eligible public-domain captures, not necessarily every item.

The current Collections API and legacy Repo API must remain separate systems in the research notes. No legacy token was attempted against the new API.

Sources:
- Current API Swagger: https://api-collections.nypl.org/docs
- Current OpenAPI URL: https://api-collections.nypl.org/openapi.json
- Legacy Repo API notice and docs: https://api.repo.nypl.org/

### Q. Google Play Books preview: metadata is confirmed; sample content is not

A fresh search result for the exact Google Play item reconfirms:
- Title: 紫微斗數捷覽(明刊孤本)[原(彩)色本] 附 點校本〖二冊不分售〗
- Ebook, 462 pages
- February 2016
- Free sample control shown
- Publisher description attributes the source to a Wanli 9 (1581) Jinling Wangshi Luochuan imprint and describes both the original-color edition and appended punctuated text.

The description also states that some original source pages were already blurred and were left unaltered in the reproduction. This is a publisher statement, not a direct inspection of the physical copy.

The search result and product page do not expose the sample page images in the current retrieval channel. Therefore:
- Preview availability: confirmed as a product feature.
- Preview page count and page range: unknown.
- Whether preview includes facsimile images: unknown.
- Whether preview includes the punctuated text: unknown.
- No full ebook was purchased or downloaded.
- No rule transcription or approval follows from this product metadata.

Source: https://play.google.com/store/books/details?id=rZRcCwAAQBAJ

### R. Nanjing Library holding lead: third-party catalogue itself warns it is not an image source

The third-party catalogue aggregator record for *大明萬曆十八年歲次庚寅大統曆一卷* states:
- Edition: 明萬曆刻本
- Category: 子部 > 天文算法類 > 曆法類
- Holding lead: 南京圖書館
- Source attribution: 中國古籍善本書目
- Explicit disclaimer: the catalogue provides holding clues and does not itself provide a facsimile.

This is still not a direct Nanjing Library catalogue record. It is one aggregated bibliographic lead and should not be counted as an independent institutional confirmation. The official National Library of China Publishing House facsimile set remains the strongest direct bibliographic locator for the 1590 calendar (Volume 4, item 67, page 195), while the original leaf images remain unacquired.

Source: https://www.guoxuedashi.com/shumu/gj-1919658yz.html

### S. Exact-SHA CI and Pages confirmation for commit 2ea2f38

The Actions API was queried by exact head SHA:
2ea2f3888b1c9565b3f02a9a653db04379511f5d

Both workflows have now completed successfully:
- CI — run 46226823824 — success.
- Deploy web app to GitHub Pages — run 46226823830 — success.

This closes the pending/queued status reported immediately after the commit.

### Current evidence status after round 4

| Track | Confirmed in this pass | Still pending |
|---|---|---|
| *Ziwei Doushu Jielan* | Exact Google Play product metadata and preview-control existence reconfirmed; publisher description of facsimile plus punctuated text | Actual sample page images, preview page range, page-type classification, full source collation |
| 1590 Wanli 18 calendar | Third-party Nanjing holding lead and its non-facsimile disclaimer documented; official NLC Press locator remains stable | Direct Nanjing catalogue confirmation, page images, original leaf mapping, daily transcription |
| 1861 Taiping calendar | Official BookReader URL discovered; reader shell is indexed; current API route inventory reconfirmed | Visual page access, capture UUID mapping, original image/TIFF bytes, transcription |
| CI / Pages for 2ea2f38 | Both exact-SHA workflows succeeded | No outstanding CI claim for that commit |

### Sources added in this follow-up
- NYPL 1861 BookReader: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de/book
- NYPL current Collections API: https://api-collections.nypl.org/docs
- NYPL OpenAPI document: https://api-collections.nypl.org/openapi.json
- NYPL legacy API: https://api.repo.nypl.org/
- Google Play Books *Ziwei Doushu Jielan*: https://play.google.com/store/books/details?id=rZRcCwAAQBAJ
- Aggregated Nanjing Library holding lead: https://www.guoxuedashi.com/shumu/gj-1919658yz.html

---
## Follow-up bibliographic collation — 2026-11-29 (round 5)

### T. *Zhongguo guji shanben shumu* entry for the 1590 Wanli calendar: title and cyclical year clarified

A fresh inspection of the digitized PDF of *中國古籍善本書目·子部* provides a readable catalogue description of the Wanli calendar sequence. The relevant block is headed “大明萬曆大統曆書目” and explicitly lists:

- 大明萬曆十八年歲次庚寅大統曆一卷
- 明萬曆刻本
- Bottom notation: 二六五

The immediately preceding and following entries are:
- Wanli 16, 戊子 — 明萬曆刻本 — 二六四
- Wanli 18, 庚寅 — 明萬曆刻本 — 二六五
- Wanli 19, 辛卯 — 明萬曆刻本 — 二六六

This is a useful correction to the earlier OCR ambiguity: in this catalogue block, the year is explicitly identified as 庚寅, not 戊寅. The sequence also places the target entry between Wanli 16 and Wanli 19.

Important qualification:
- The PDF's extracted visual description calls the bottom notation “編號” in its layout summary, but the precise bibliographic function of 二六五 has not been independently established.
- It must not be treated as the National Library of China shelfmark, a Nanjing Library call number, or the page number of the 2007 facsimile compilation.
- The exact direct catalogue entry and holding institution still require confirmation from the original *Zhongguo guji shanben shumu* print layout or an institutional catalogue.
- The third-party aggregator's Nanjing Library holding statement remains a lead only.

Source PDF:
https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf

Relevant extracted lines in the PDF text layer: 5003–5022 (Wanli calendar catalogue block).
Additional search result reproducing the exact target title: https://www.guoxuedashi.com/shumu/gj-1919658yz.html

### U. NYPL 1861 record: fresh catalogue recheck

A fresh search result for the official NYPL record again confirms:
- B-number b18005000
- UUID 908e8c40-004e-0130-f94b-58d385a7bc34
- Issued 1861
- NYPL's rights statement is limited to its assessment under US law and explicitly does not determine copyright status in other countries.

The official item page remains blocked with HTTP 403 through the current retrieval channel. This pass did not retrieve page images, capture UUIDs, or TIFF bytes. The earlier BookReader URL remains a verified route, not a verified readable facsimile.

Source:
https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de

### V. *Ziwei Doushu Jielan*: preview metadata remains distinct from preview content

A fresh Google Play Books result confirms the listing still exposes a “Free sample” / “免费试阅” control and identifies the 462-page 2016 ebook. Its description says the product contains an original-colour facsimile portion and a separately punctuated/rearranged text portion. Google Books also indexes “Selected pages” including Title Page and Table of Contents.

This does not establish that the currently accessible free sample contains any particular selected page or rule section. No page image or sample range was inspected. The publisher's claim that this is the only surviving Ming-printed Ziwei text remains a publisher claim, not an independently completed census of surviving copies.

Sources:
- https://play.google.com/store/books/details?id=rZRcCwAAQBAJ
- https://books.google.com/books/about/%E7%B4%AB%E5%BE%AE%E6%96%97%E6%95%B8%E6%8D%B7%E8%A6%BD_%E6%98%8E%E5%88%8A%E5%AD%A4%E6%9C%AC_%E5%8E%9F_%E5%BD%A9.html?hl=en&id=rZRcCwAAQBAJ&output=html_text

### W. Evidence-state adjustments

- The 1590 Wanli calendar's bibliographic title and cyclical year in *Zhongguo guji shanben shumu* are now classified as: catalogue entry text confirmed from digitized PDF.
- The notation 二六五 remains classified as: catalogue notation uninterpreted.
- The third-party Nanjing Library holding lead remains classified as: institutional holding unverified.
- No original 1590 calendar leaf has been acquired; no daily ganzhi transcription is authorized.
- NYPL BookReader availability remains classified as: official reader route confirmed, content unreadable.
- Google Play sample remains classified as: sample control confirmed, sample content uninspected.

### Sources added in round 5
- *中國古籍善本書目·子部* digitized PDF: https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf
- NYPL 1861 item record: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
- Google Play Books *Ziwei Doushu Jielan*: https://play.google.com/store/books/details?id=rZRcCwAAQBAJ

---
## Follow-up URL scheme check — 2026-11-29 (round 6)

### X. NYPL Digital Collections URL migration: legacy and preferred routes distinguished

NYPL's current metadata documentation states that Digital Collections URL structures changed with the 2025 redesign. It recommends the preferred item URL form:
https://digitalcollections.nypl.org/items/{item UUID}

For the 1861 calendar UUID 908e8c40-004e-0130-f94b-58d385a7bc34, the preferred URL is therefore:
https://digitalcollections.nypl.org/items/908e8c40-004e-0130-f94b-58d385a7bc34

The current documentation also specifies capture-page URLs as:
https://digitalcollections.nypl.org/items/{item UUID}?canvasIndex={capture sequence number}

Capture sequence numbers begin at zero and exclude captures suppressed in NYPL's Metadata Management System. Capture UUIDs are not exposed in the public Digital Collections interface; NYPL directs users to DC Linker / the Metadata Management System to obtain them.

The new preferred item URL was tested through the current retrieval channel but was not accessible (tool-level fetch error). The legacy old-digitalcollections item URL also remains HTTP 403 in this channel. Thus the URL migration clarifies the correct canonical form but does not resolve actual image access.

Do not guess canvasIndex values or capture UUIDs. No target capture order has yet been confirmed.

Source:
https://nypl-research.github.io/metadata-documentation/dc/url-structure/

### Y. NYPL access-state correction

- Old URL: legacy item route, HTTP 403 in this retrieval channel.
- New URL: preferred 2025-redesign item route, not accessible in this retrieval channel.
- Old /book BookReader route: indexed/known, but page content not visually inspected.
- Capture URL scheme: officially documented, but no sequence number has been established for this item.
- Capture UUID: not publicly displayed; requires NYPL MMS/DC Linker route.
- Image bytes: not acquired.

This separates a URL-documentation discovery from successful access to the underlying item.

---
## Follow-up catalogue numbering and cross-catalogue discrepancy — 2026-11-29 (round 7)

### Z. Reassessment of the bottom notation in the *Zhongguo guji shanben shumu* Wanli calendar table

Earlier notes treated the target column's bottom notation as 二六五 based on the PDF text-layer description. That interpretation is now withdrawn as an unverified OCR reading.

The same PDF's immediately preceding chronology provides a strong pagination cross-check:
- The JiaJing/Lungqing sequence is explicitly described with catalogue page numbers 265–278.
- The Wanli table follows it and contains 14 consecutive entries, beginning with Wanli 3 and ending with Wanli 29.
- The expected next page sequence is therefore 279–292.
- The text-layer visual description repeatedly reads the Wanli bottom digits as 269, 260, 261, 262, 263, 264, 265, 266, etc., which is consistent with systematic OCR confusion of the second digit 8 as 6.
- Under that pagination reconstruction, the Wanli 18 entry's bottom mark would be 285, not 265.

This is a strong internal pagination inference, not yet a direct glyph-level reading from the scan. Until the relevant PDF page image is visually checked at sufficient resolution, record the value as:
likely catalogue page 285; OCR layer reads 265; image-level confirmation pending.

The notation should not be used as a shelfmark or holding identifier. The exact printed page number must remain provisional until the original page image is inspected.

Source PDF and relevant text layer:
https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf
Relevant extracted lines: 4940–5022.

### AA. A second catalogue produces a conflicting cyclical-year string for Wanli 18

The digitized *明代版刻綜錄* (Volume 8) search-index text includes a table entry reading:
“大明萬曆十八年歲次戊寅大統曆”.

This conflicts with:
- *中國古籍善本書目·子部*: Wanli 18, 庚寅.
- National Library of China Press's six-volume Ming calendar facsimile contents: Wanli 18, 1590, 庚寅.
- The calendar-year arithmetic: Wanli 18 corresponds to 1590, whose sexagenary year is 庚寅; 戊寅 corresponds to a different year (e.g. Wanli 6 / 1578), not 1590.

The conflict is now logged as a bibliographic discrepancy. Possible explanations include a typo in the printed *明代版刻綜錄*, OCR or table-extraction error, or a record-level title error. The actual printed page has not yet been inspected closely enough to distinguish these possibilities. Do not silently normalize the conflicting string or treat it as evidence of a second Wanli-18 edition.

Sources:
- *明代版刻綜錄* Volume 8 digitized PDF: https://upload.wikimedia.org/wikipedia/commons/3/37/SSID-11559803_%E6%98%8E%E4%BB%A3%E7%89%88%E5%88%BB%E7%B6%9C%E9%8C%84_%E7%AC%AC8%E5%86%8A.pdf
- *中國古籍善本書目·子部*: https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf
- NLC Press collection contents: https://www.nlcpress.com/productview.aspx?id=4027
- NLC Ming calendar index: https://ytliu0.github.io/ChineseCalendar/MingCalendar_index.html

### AB. NYPL downloader route assessed: it is not an unauthenticated replacement

The NYPL-maintained/associated nypl-spacetime/dc-download command-line tool was inspected. Its source imports the legacy digital-collections client, requires a DIGITAL_COLLECTIONS_TOKEN or --token, and downloads image assets based on capture metadata. Its full-size TIFF mode is marked public-domain-only and errors if highResLink is absent.

This tool therefore does not provide a token-free workaround or establish access to the target 1861 item. It depends on the legacy authenticated API client and must not be described as a new public replacement for the retired Repo API.

Source repository:
https://github.com/nypl-spacetime/dc-download
Source code:
https://github.com/nypl-spacetime/dc-download/blob/master/index.js

### AC. Updated evidence states

- 1590 title/year: confirmed in the *Zhongguo guji shanben shumu* PDF text layer and NLC Press contents.
- Bottom notation: likely catalogue page 285 by sequential pagination; exact glyph pending image-level check; definitely not a proven shelfmark.
- *Mingdai Banke Zonglu* “Wanli 18 戊寅”: conflicting catalogue string; cause unresolved.
- Nanjing Library holding: still only a third-party catalogue lead, not an institutional catalogue record.
- NYPL downloader: legacy token-dependent route; no anonymous access path found.
- NYPL 1861 images: still not acquired.

### Sources added in round 7
- *Mingdai Banke Zonglu*, Volume 8: https://upload.wikimedia.org/wikipedia/commons/3/37/SSID-11559803_%E6%98%8E%E4%BB%A3%E7%89%88%E5%88%BB%E7%B6%9C%E9%8C%84_%E7%AC%AC8%E5%86%8A.pdf
- NYPL dc-download: https://github.com/nypl-spacetime/dc-download

---
## Institutional catalogue cross-check — 2026-11-29 (round 8)

### AD. Academia Sinica Fu Ssu-nien Library: public digital-collection list checked

The Fu Ssu-nien Library Digital Archives Project provides a public subject list for 子部 → 曆算類. The currently displayed list includes the following digitized Ming-calendar items:
- Barcode 175998: 明正德九年至十二年曆書, Ming manuscript, digitized.
- Barcode 175999: 大明萬曆元年歲次癸酉大統曆, Ming Wanli-period imprint, digitized.
- Barcode 176000: 大明萬曆十五年歲次丁亥大統曆, Ming Wanli-period imprint, digitized.
- Barcode 176001: 大明萬曆三十四年歲次丙午大統曆, Ming Wanli-period imprint, digitized.
- Barcode 176002: 大明崇禎十一年大統曆, digitized.

The list does not show a Wanli 18 (1590) calendar entry. This is a bounded negative finding: the target is absent from this specific public digital-collection subject list as currently rendered. It does not prove that the library has no physical or uncatalogued copy, nor that other Sinica databases contain no record.

This provides useful comparative primary-source leads for other Ming almanacs, especially Wanli 1, 15, and 34, but none is a substitute for the target 1590 calendar.

Official subject list:
https://dap.ihp.sinica.edu.tw/digitization/41/

Relevant lines:
- Zhengde manuscript: 249–255
- Wanli 1: 257–263
- Wanli 15: 265–270
- Wanli 34: 272–278
- Chongzhen 11: 280–286

### AE. NYPL 1861 record: current indexed item page confirms download choices, not downloaded image files

A fresh current search-index rendering of the official NYPL item page exposes:
- 760px, 1600px, and 2560px image choices
- Original
- High Res (TIF format)
- Rights statement “Free to use without restriction” in the page's download-options area

The full rights note still says NYPL's public-domain assessment is under US law and does not determine status under other countries' laws. Preserve this jurisdictional qualification.

No download link target, capture UUID, image bytes, or TIFF file was acquired in this pass. Search-index visibility of the download labels must not be represented as a successful download or as a verified unrestricted right in every jurisdiction.

Official item:
https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de

### AF. Comparative Ming calendrical text located at Library of Congress / National Central Library

The Library of Congress hosts digitized page records for 戴庭槐《革節巵言》, a Wanli-period calendrical and astronomical treatise from the National Central Library collection. Its catalogue description says the work discusses Da Tong Li, the 24 solar terms, new moons, and methods for determining the first day of each month.

This is not a yearly almanac and not the 1590 Wanli 18 calendar. It is a separate contemporary technical text that may help contextualize Ming calendrical concepts and terminology. It is a comparative secondary-to-primary research path only; it cannot validate the daily entries of the target calendar.

Sources:
- https://www.loc.gov/resource/gdcwdl.wdl_18724_001/?sp=2
- https://www.loc.gov/resource/gdcwdl.wdl_18724_002/?sp=33

### AG. Updated access and evidence status

- 1590 Wanli calendar: no direct page image acquired.
- Catalogue page notation: likely page 285 by internal sequence, but image-level reading still pending; earlier OCR reading “265” remains an OCR-layer artifact, not a verified printed reading.
- Conflicting 戊寅 string in *Mingdai Banke Zonglu*: still requires printed-page inspection.
- Academia Sinica: public Fu Ssu-nien digitized subject list checked; Wanli 18 target not listed; related Wanli 1/15/34 digitized almanacs are comparative references only.
- NYPL 1861: download-option labels reconfirmed in indexed official item page; no image file downloaded.
- L0C/National Central Library *Ge jie zhi yan*: a relevant Wanli-period calendrical treatise, not the target almanac.

### Sources added in round 8
- Academia Sinica Fu Ssu-nien Library, 子部—曆算類: https://dap.ihp.sinica.edu.tw/digitization/41/
- NYPL 1861 calendar: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
- Library of Congress / National Central Library, *Ge jie zhi yan*: https://www.loc.gov/item/2021666532/


---
## Bibliographic disambiguation and primary-source route — 2026-11-29 (round 9)

### AH. Important distinction: two institutional records for the same title are not the same physical witness

A cross-check exposed a bibliographic distinction that must be preserved:

1. **National Central Library (Taiwan), 《革節巵言五卷》**
   - Official record identifies (明)戴庭槐 as author and (明)徐楚 as preface author.
   - Edition: 明萬曆間(1573–1620)刊本.
   - Call number: 305.3 06276; accession: rarecatx0534723; book no. 06276.
   - Physical description in the catalogue: 9 lines per page, 19 characters per line, small double lines, single column, white mouth, single white fish-tail; book title at top of the central fold and engravers' names at bottom.
   - The catalogue notes microfilm (有微捲) and provides an “進入影像瀏覽” entry. This is an access lead, not proof that the full image viewer is accessible anonymously in the present research environment.
   - Official record: https://rbook.ncl.edu.tw/NCLSearch/Search/SearchDetail?HasImage=&SourceID=1&item=1d73577ace1e4debbdccfc3ab5481297fDE3MjU1OA2.Hrw1XW9tQQtAzeRLJOzVpZ8g_4oFBsTTRk8QKoylDS0_

2. **Library of Congress / World Digital Library partner item**
   - LOC item 2021666532 presents the National Central Library copy as a Wanli-period printed edition, five juan in two volumes; the LOC description says the digital presentation includes two prefaces and juan 1–2.
   - LOC's description notes the 1576 Wanli 4 preface by Xu Chu and describes calendrical material including Da Tong Li, the 24 solar terms, new moons, and month-start calculation.
   - LOC page-level resource records include https://www.loc.gov/resource/gdcwdl.wdl_18724_001/?sp=2 and https://www.loc.gov/resource/gdcwdl.wdl_18724_002/?sp=33 . The current web access channel returned 403 when opening the page image, so no page image was inspected in this round.
   - Item record: https://www.loc.gov/item/2021666532/

3. **Academia Sinica Fu Ssu-nien Library, 《革節巵言一卷》**
   - This is a separate catalogue entry: barcode 174811, described as (清)戴庭槐著, manuscript (鈔本), marked digitized.
   - It must not be conflated with the National Central Library's five-juan Wanli printed edition. Same author/title family does not establish identical text, edition, or physical witness.
   - Official list: https://dap.ihp.sinica.edu.tw/digitization/41/

The previous round's broad wording that placed “Ge jie zhi yan” under the Wanli printed witness should be read specifically as the National Central Library / LOC item. The Fu Ssu-nien Library entry is a different Qing manuscript record.

### AI. Scholarly context located: 2024 study on Ge jie zhi yan and Ming daily almanacs

A 2024 article in *Journal of Chinese Science and Technology History* (vol. 45, no. 3, pp. 411–422), by Cheng Qiuxia, Chu Longfei, and Shi Yunli, is titled “戴庭槐《革节卮言》与明代日用历书的知识影响”. Its abstract characterizes the work as a calendrical treatise intended to connect Yi learning and calendrical knowledge, covering “天地七政”, “四时气候”, and “历术闰法”; it also reports correspondences with Ming daily almanacs and notes Dai's criticism of almanac taboos and avoidances.

This is modern scholarly interpretation, not a substitute for the primary text. It supplies a targeted reading framework for comparing the treatise with actual Ming almanacs, without treating every theoretical statement as an official calendrical rule.

Article record: https://zgks.cbpt.cnki.net/portal/journal/portal/client/paper/24ada31b68068b4ee62080301b0b1f19

### AJ. Fu Ssu-nien digital library route clarified

The Fu Ssu-nien Library Digital Archives Project's database page explicitly states that its Rare Books Database provides bibliographic search and full-text image browsing for digitized rare books. The “善本古籍資料庫” link leads to https://ihparchive.ihp.sinica.edu.tw/ihpkmc/ihpkm_op?!!FUNC330= . Its landing page exposes an integrated search form with fields for title, creator, edition description, accession number, shelving control number, call number, and physical format.

This is a stronger acquisition route than relying only on the public digitization-status list. The list's barcode values (e.g. 175999–176001) are useful candidate identifiers, but the database's accession-number field may use a different identifier scheme; do not assume the barcode can be entered directly without checking the interface instructions. The web text extraction could not submit the form or verify result records, so the digitized images for those items remain uninspected.

Official database landing page: https://ihparchive.ihp.sinica.edu.tw/ihpkmc/ihpkm_op?!!FUNC330=
Official database overview: https://dap.ihp.sinica.edu.tw/database/

### AK. Updated evidence states

- NCL Wanli-period 《革節巵言五卷》: official institutional catalogue record and edition description confirmed; microfilm note and image-viewer entry visible; image contents not inspected.
- LOC/WDL copy: bibliographic description and partial digital presentation confirmed; direct image page access blocked in this web session; no image-level collation performed.
- Fu Ssu-nien 《革節巵言一卷》: separate Qing manuscript record, not the NCL Wanli imprint.
- 2024 article: useful modern scholarly framework; not primary evidence.
- Fu Ssu-nien Rare Books Database: official full-text image-browsing portal located; search form not submitted and no candidate almanac images acquired.
- 1590 Wanli 18 calendar: still no direct image acquired; page number 285 remains inferred pending printed-page inspection.

### Sources added in round 9
- National Central Library, 《革節巵言五卷》 official record: https://rbook.ncl.edu.tw/NCLSearch/Search/SearchDetail?HasImage=&SourceID=1&item=1d73577ace1e4debbdccfc3ab5481297fDE3MjU1OA2.Hrw1XW9tQQtAzeRLJOzVpZ8g_4oFBsTTRk8QKoylDS0_
- Library of Congress, *Ge jie zhi yan*: https://www.loc.gov/item/2021666532/
- Fu Ssu-nien Rare Books Database: https://ihparchive.ihp.sinica.edu.tw/ihpkmc/ihpkm_op?!!FUNC330=
- Cheng Qiuxia, Chu Longfei, and Shi Yunli, 2024 article: https://zgks.cbpt.cnki.net/portal/journal/portal/client/paper/24ada31b68068b4ee62080301b0b1f19


---
## Reassessment of catalogue numeral and image-access policy — 2026-11-29 (round 10)

### AL. Correction: withdraw the inferred catalogue page 285

A fresh visual-result rendering of the *Zhongguo guji shanben shumu* PDF's Wanli almanac table exposes the bottom numerals in the columns. The Wanli 18 / 庚寅 entry is represented with the numeral **二六五 (265)** in that rendering, not 二八五 (285). The earlier inference that the sequence must run 279–292 and place Wanli 18 at 285 was not supported by the actual table layout and is withdrawn.

Important qualification: this is an image-derived visual interpretation surfaced by the search/PDF rendering, not yet a pixel-level inspection of the downloaded source page at full resolution. The numeral should now be recorded as **visual-rendering reading: 265; full-resolution glyph verification pending**. Do not call it a shelfmark, and do not retain 285 as the preferred reading. The prior OCR text-layer reading “265” is therefore no longer safely dismissible as an OCR artifact.

Source PDF:
https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf

### AM. NCL image-access procedure confirmed

The National Central Library's official FAQ states that its image-search system supports searching bibliographic records and viewing scanned book images. If an item already has a scanned image, online viewing is the primary route; if no image exists and there is a research need, the detailed record offers an “到館調閱古籍” request path. The FAQ separately explains that image licensing applications are available only when a digital image exists.

This clarifies the next step for the Wanli-period *Ge jie zhi yan*: enter through the NCL image-search system and determine whether the item has an online scan. The catalogue record's “進入影像瀏覽” link is a navigation lead, but the FAQ does not prove that this particular record's full image is available without login or other conditions.

Official FAQ: https://rbook.ncl.edu.tw/NCLSearch/FAQ

### AN. Astronomical/civil-calendar cross-check resource identified

The Chinese Calendar project's Ming-period朔閏 table lists 1590 (Wanli 18) with lunar month-start dates and associated ganzhi, and totals 354 days for the year. This is a modern reconstructed/reference table, not the 1590 printed almanac. It can serve as a cross-check layer after transcription, but must not replace the historical witness or be silently merged with the almanac's printed day entries.

Resource: https://ytliu0.github.io/ChineseCalendar/table_period_chinese.html?period=ming

### AO. Target calendar institutional holdings remain unconfirmed

The National Library Ming-calendar index continues to identify the 1590 target as FB.108.15(7), distinct from 1589 FB.108.15(6) and 1592 FB.108.15(8). The third-party catalogue lead for a Nanjing Library holding remains unverified by a direct Nanjing Library institutional record. No target 1590 page image was acquired in this round.

### AP. Updated evidence states

- *Zhongguo guji shanben shumu* Wanli 18 bottom numeral: visual rendering reads 二六五 (265); full-resolution source-image verification pending. The prior 285 inference is withdrawn.
- Numeral function: still not established; do not treat it as shelfmark or pagination without examination of the printed catalogue's conventions and adjacent page context.
- NCL *Ge jie zhi yan*: official FAQ confirms the institution's online image-viewing and request workflows; target item scan availability not confirmed.
- 1590 almanac: no direct page image acquired.
- Ming朔閏 table: useful independent modern cross-check, not a primary source.

### Sources added in round 10
- National Central Library rare-books FAQ: https://rbook.ncl.edu.tw/NCLSearch/FAQ
- Ming-period朔閏 table: https://ytliu0.github.io/ChineseCalendar/table_period_chinese.html?period=ming
- *Zhongguo guji shanben shumu*, 子部 PDF: https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf


---
## Institutional image-access routes and catalogue workflow — 2026-11-29 (round 11)

### AQ. National Central Library (Taiwan): image-search workflow verified at the institutional interface

The NCL official FAQ states:
- Search the title in the **古籍影像檢索系統** first.
- If a scanned image exists, online viewing is the primary route; the library does not provide in-person consultation for that already-scanned item.
- If no image exists and there is a research need, the detailed catalogue record provides an **到館調閱古籍** application route. The application requires a research description and explanation of why the physical original is necessary; up to three records may be included in one application.
- Digital-image licensing can be requested only when a digital image already exists; no-image records are not eligible for that licensing workflow.
- The FAQ confirms the system can search bibliographic records and view scanned images.

Official FAQ:
https://rbook.ncl.edu.tw/NCLSearch/FAQ

The linked official **古籍影像檢索** interface was opened and its visible search fields were inspected. The simple-search interface exposes title, pinyin title, creator, edition, book number, image-availability status, and original holding location. This is a concrete search route for the NCL *Ge jie zhi yan* record and for testing whether the item has an image. No search form was submitted in this round; therefore no item-level image availability or access permission is claimed.

Search interface:
https://rbook.ncl.edu.tw/NCLSearch/Search/Index/1

### AR. Fu Ssu-nien Library: direct rare-book database interface and searchable metadata fields

The official Fu Ssu-nien Library Digital Archives page confirms that its rare-book database offers bibliographic search and full-text image browsing, with metadata including series/single-work structure, volume, juan, and contents. It reports more than 20,000 records in the integrated database.

The live database landing page was opened. Its visible query form separates:
- Any-word search;
- Title;
- Creator and creator dynasty;
- Subject heading;
- Edition description and edition type;
- Accession number;
- Shelving control number;
- Call number / shelving number;
- Physical format/style;
- Seals.

This gives a reproducible route to test the Qing manuscript record for *Ge jie zhi yan* (barcode 174811) while keeping it distinct from the NCL five-juan Wanli-period printed edition. The field labels are observed from the interface; no search submission or image retrieval occurred in this round.

Official database overview:
https://dap.ihp.sinica.edu.tw/database/1/
Live database:
https://ihparchive.ihp.sinica.edu.tw/ihpkmc/ihpkm_op?!!FUNC330=

### AS. NYPL 1861 Taiping calendar: download options are visible, but image acquisition remains blocked

The NYPL item record was re-opened and its metadata still lists five download choices: 760px, 1600px, 2560px, Original, and High Res (TIF format). The record also gives the stable item UUID 908e8c40-004e-0130-f94b-58d385a7bc34 and Image ID 1707705.

This is stronger than a third-party mirror lead: NYPL itself advertises original and high-resolution TIFF download options on the item page. However, the current research environment has not retrieved the TIFF bytes or inspected any NYPL capture image. The previous direct-page access failure remains a limitation of this access route, not evidence that the NYPL image is missing.

Official item:
https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de

### AT. Ming dynasty *Mingdai banke zonglu*, volume 8: PDF endpoint opens, but no readable page text was exposed

The volume-8 PDF endpoint was opened successfully as a 97-page PDF resource, but the web extraction returned no readable text lines. This does not resolve the catalogue/OCR discrepancy in which an indexed text string appears to read “戊寅” for the Wanli 18 title. No page-level screenshot or full-resolution glyph inspection was obtained in this round.

Accordingly:
- Keep the “戊寅” string classified as an unresolved OCR/catalogue transcription conflict.
- Do not assert that the printed source itself contains a typo.
- Do not treat it as evidence of an alternative 1590 edition.
- The calendrical mismatch remains: Wanli 18 (1590) corresponds to 庚寅, while 戊寅 is incompatible with that year designation.

PDF endpoint:
https://upload.wikimedia.org/wikipedia/commons/3/37/SSID-11559803_%E6%98%8E%E4%BB%A3%E7%89%88%E5%88%BB%E7%B6%9C%E9%8C%84_%E7%AC%AC8%E5%86%8A.pdf

### AU. Evidence-state update

| Target | New verified result | Still not verified |
|---|---|---|
| NCL *Ge jie zhi yan* | Official FAQ and live image-search fields establish a concrete item-image lookup and physical-reading request workflow. | Whether this specific record has a scan; whether its scan is publicly viewable; actual page contents. |
| Fu Ssu-nien *Ge jie zhi yan* | Live database fields support title/edition/accession/call-number searches; official overview confirms full-image browsing capability. | Whether barcode 174811 can be searched in the accession field; whether the Qing manuscript images can be opened; any textual relationship to the NCL Wanli print. |
| NYPL 1861 calendar | NYPL item page advertises original and high-resolution TIFF options and provides stable identifiers. | Actual TIFF bytes, capture count, capture sequence, page images, and transcription. |
| Wanli 18 1590 calendar | Volume-8 PDF endpoint is a 97-page PDF resource. | The “戊寅” glyph in the printed page; the 265 catalogue numeral at full resolution; target calendar leaf images and day-by-day transcription. |

### Sources added in round 11
- NCL Rare Books FAQ: https://rbook.ncl.edu.tw/NCLSearch/FAQ
- NCL Ancient Books Image Search: https://rbook.ncl.edu.tw/NCLSearch/Search/Index/1
- Fu Ssu-nien Library rare-books database overview: https://dap.ihp.sinica.edu.tw/database/1/
- Fu Ssu-nien Library live database: https://ihparchive.ihp.sinica.edu.tw/ihpkmc/ihpkm_op?!!FUNC330=
- NYPL 1861 item record: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
- *Mingdai banke zonglu*, vol. 8 PDF: https://upload.wikimedia.org/wikipedia/commons/3/37/SSID-11559803_%E6%98%8E%E4%BB%A3%E7%89%88%E5%88%BB%E7%B6%9C%E9%8C%84_%E7%AC%AC8%E5%86%8A.pdf


---
## Third-party derivative image-resolution leads for the 1861 Taiping calendar — 2026-11-29 (round 12)

### AV. GetArchive exposes more than one image-resolution record for the NYPL-attributed 1861 item

A targeted search of GetArchive's NYPL-attributed records surfaced at least two separately indexed image-resolution groups for *Tai ping tian guo xin you shi yi nian xin li ban xing tian xia*:

| GetArchive page | Listed “Original” dimensions | Listed 2× derivative | Evidentiary status |
|---|---:|---:|---|
| https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-e09340 | 5,428 × 7,230 | 10,856 × 14,460 | Third-party listing; bytes not retrieved |
| https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-752614 | 5,428 × 7,230 | 10,856 × 14,460 | Third-party listing; bytes not retrieved |
| https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-1f2599 | 2,883 × 3,840 | 5,766 × 7,680 | Third-party listing; bytes not retrieved |

The GetArchive pages identify NYPL as the source, but explicitly state that the archive is developed by GetArchive/PICRYL and is not developed or endorsed by NYPL. These are derivative/aggregator access leads, not NYPL's original TIFF and not independent institutional witnesses.

The existence of multiple resolution records does **not** establish that they are different physical pages, different captures, or the same capture at different processing stages. No pixel data, embedded metadata, checksums, capture UUIDs, or page sequence identifiers were obtained in this round. Do not merge these records or use the dimensions alone to infer completeness or legibility.

### AW. Research implication and next acquisition test

This finding improves the practical lead for locating a larger derivative image than the previously recorded 320-pixel fragments. It does not yet authorize transcription or a claim that the source image has been acquired.

If image bytes become accessible, preserve each GetArchive record separately and record:
1. exact source page URL and retrieval timestamp;
2. actual downloaded byte count and cryptographic hash;
3. pixel dimensions read from the file itself (not merely the page label);
4. image format and embedded metadata;
5. visible page content and whether it matches another record;
6. any NYPL capture identifier that can be independently matched.

Only after image-to-image comparison should records be grouped as duplicate crops, alternate derivatives, or distinct captures. Any transcription based solely on a GetArchive derivative must be labelled as such and separately checked against the NYPL item/capture record.

### AX. Evidence-state update

- NYPL official item record still remains the authoritative catalogue witness for the 1861 item and advertises Original and High Res TIFF download options.
- GetArchive now supplies multiple derivative image records, including pages advertising 5,428 × 7,230 pixels.
- No NYPL TIFF or GetArchive image bytes were acquired or inspected in this round.
- No new calendar text, date, ganzhi, or physical-page transcription is approved.
- The 1861 calendar remains **catalogued / derivative-image lead identified / primary image acquisition pending**.

### Sources added in round 12
- GetArchive record advertising 5,428 × 7,230: https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-e09340
- GetArchive alternate record advertising 5,428 × 7,230: https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-752614
- GetArchive record advertising 2,883 × 3,840: https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-1f2599
- NYPL official item record: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de


---
## Catalogue-number interpretation and live derivative-page cross-check — 2026-11-29 (round 13)

### AY. The *Zhongguo guji shanben shumu* numeral 265 is best interpreted as a catalogue sequence number, not pagination

A fresh visual-indexed rendering of the relevant catalogue table identifies the Wanli 18 (1590) entry as:

- 大明萬曆十八年歲次庚寅大統曆一卷
- 明萬曆刻本
- bottom numeral: 二六五 (265)

The same rendered table places the Wanli 16 entry at 264 and the Wanli 19 entry at 266. The consecutive numbering across adjacent catalogue entries strongly supports interpreting 265 as the catalogue's entry/sequence number, rather than a page number or the Nanjing/National Library shelfmark. This resolves the earlier uncertainty about the likely *function* of the numeral, while not turning it into a physical holding identifier.

Evidence limitation: the visual-indexed PDF result exposes a structured description of the page, but this round did not independently download and inspect the original high-resolution PDF page image. Retain the interpretation as **high-confidence catalogue-sequence inference pending direct glyph/page-image inspection**, not a confirmed shelfmark. The previous unsupported 285 inference remains withdrawn.

PDF:
https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf

### AZ. GetArchive page records: current live pages resolve to 2,883 × 3,840, with a 2× upscale option

Three related GetArchive records were opened individually. The live pages currently expose:
- Original: 2,883 × 3,840
- Upscale 2×: 5,766 × 7,680

This is important because an earlier search-result snippet had displayed 5,428 × 7,230 for another indexed record. Opening that record redirected to a live page displaying 2,883 × 3,840. Therefore the dimensions in search snippets and the current live page are not stable enough to use as proof of a specific file's pixel dimensions. Do not describe these as verified 5,428 × 7,230 source files, and do not assume that similarly titled records are distinct physical captures.

The three individually opened records are:
- https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-8c05c9
- https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-286f4f
- https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-74e82e

The pages state that the source is NYPL, while also disclaiming that GetArchive/PICRYL is not developed or endorsed by NYPL. No image bytes, checksum, EXIF, or NYPL capture UUID were obtained. These remain derivative access leads only.

### BA. Evidence-state correction

- *Zhongguo guji shanben shumu* numeral: 265 is now best read as the catalogue sequence number, not pagination or shelfmark; direct high-resolution page-image inspection remains pending.
- NYPL 1861 calendar: multiple GetArchive records were opened, but the current live page metadata shows 2,883 × 3,840 and a 2× upscale. Actual file bytes and page identity remain unverified.
- NYPL Original/High Res TIFF: still not acquired.
- No new calendar text or daily ganzhi transcription is approved.

### Sources added in round 13
- *Zhongguo guji shanben shumu*, 子部 PDF visual-indexed result: https://upload.wikimedia.org/wikipedia/commons/f/f1/SSID-13990656_%E4%B8%AD%E5%9C%8B%E5%8F%A4%E7%B1%8D%E5%96%84%E6%9C%AC%E6%9B%B8%E7%9B%AE_%E5%AD%90%E9%83%A8_2.pdf
- GetArchive live page (record 8c05c9): https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-8c05c9
- GetArchive live page (record 286f4f): https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-286f4f
- GetArchive live page (record 74e82e): https://nypl.getarchive.net/amp/media/tai-ping-tian-guo-xin-you-shi-yi-nian-xin-li-ban-xing-tian-xia-74e82e
- NYPL official catalogue record: https://old-digitalcollections.nypl.org/items/6d7f2f1d-b7e1-ae9f-e040-e00a180648de
