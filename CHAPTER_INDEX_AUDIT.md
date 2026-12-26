# 章节索引审计 / Chapter Index Audit

**审计轮次：** Round 224（目录基线复核）  
**状态：** 初步索引审计完成；重复编号待处置。

## 索引完整性
- 已核对目录中的第1—197章编号。
- README 已补齐第54、164、165章入口。
- 已修复第194章的相对路径，使其指向本卷目录。
- 当前 README 有198条章节链接，覆盖197个不同编号；第61章出现两次。

## 重复编号：第61章
1. [主限推运：球面天文学、时间换算与方向法的历史](books/volume-01-foundations/chapter-61-primary-directions-spherical-astronomy-and-the-history-of-directional-techniques.md)
2. [太阳回归、年度星图与年度主题的解释](books/volume-01-foundations/chapter-61-solar-returns-annual-revolution-and-the-interpretation-of-yearly-themes.md)

两章研究对象不同，不能视为重复文件或直接删除其一。暂不擅自重编号，以免破坏既有章节引用、内部链接或历史记录。

## 后续处置
1. 搜索全仓库对两个文件名、章节编号和标题的引用。
2. 检查卷内叙事顺序及其他编号是否受影响。
3. 决定将其中一章重编号、移入专题附录，或重新设计卷结构。
4. 同步修正 README、交叉引用、引用锚点和审计记录。
5. 复核后再将索引状态标记为通过。

**结论：** 目录入口已修复，但全书编号尚未通过最终审计。

## Round 224 — 目录基线复核

- 当前分支上的书籍目录文件已成功读取；本轮没有重新抓取或解析全部章节正文，因此本次属于目录/治理文件基线复核，不是全仓库链接自动化测试。
- 既有索引记录仍显示198条章节链接、197个不同章节编号，第61章重复；该历史统计尚未通过本轮独立全量重算。
- 第61章重复编号继续保留为未解决问题；不在未完成全仓库引用扫描前擅自重编号。
- 第54、164、165、194章入口修复属于既有记录；本轮不把历史记录当作新的链接验证结果。

**Round 224结论：** Index status remains Needs Revision. Next required operation is repository-wide filename/number reference search followed by link-target verification and a documented renumbering decision.
