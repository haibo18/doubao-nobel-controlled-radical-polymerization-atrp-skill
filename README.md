# 可逆失活自由基聚合（RDRP）与原子转移自由基聚合（ATRP）

- 日期 / date: 2026-12-05 22:11 (Asia/Shanghai)
- 学科 / field: 化学 / Chemistry
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

自由基聚合是工业上生产聚合物的主流链增长聚合方式之一。传统自由基聚合中链增长自由基寿命短、链终止与链转移难以抑制，导致分子量、分散度（Đ）和链端结构难以精确控制。

20 世纪 90 年代发展起来的可逆失活自由基聚合（reversible-deactivation radical polymerization, RDRP；早期文献常称受控自由基聚合或“活性”自由基聚合）通过在活性链自由基与休眠链之间建立快速、可逆的活化—失活平衡，使绝大多数链同时缓慢增长，从而实现可控分子量、较窄分散度、端基保留以及嵌段、接枝、星形、梯度等定制大分子结构。IUPAC 已不鼓励使用“活性自由基聚合（living radical polymerization）”这一叫法，推荐以 RDRP 表述，因为自由基聚合仍不可避免地存在少量终止与链转移反应。

主要方法家族包括：

- **原子转移自由基聚合（ATRP）**：以过渡金属（最常用铜）配合物为催化剂，在烷基卤化物休眠端与碳自由基之间可逆转移卤素原子。1995 年，Krzysztof Matyjaszewski 与王锦山（Jin-Shan Wang，卡内基梅隆大学）报道铜催化体系；同年，泽本光男（Mitsuo Sawamoto，京都大学）独立报道钌催化金属络合物活性自由基聚合，两者几乎同时、相互独立。
- **氮氧稳定自由基聚合（NMP，nitroxide-mediated polymerization）**：以稳定氮氧自由基可逆偶合/解离休眠端。
- **可逆加成—断裂链转移聚合（RAFT）**：借助硫代羰基硫类链转移剂，通过加成—断裂退化转移建立控制平衡；1998 年由 Rizzardo、Moad、Thang（澳大利亚 CSIRO）报道。

代表性学者所获公开认可包括：Matyjaszewski 获 2011 年沃尔夫化学奖（Wolf Prize in Chemistry）、2015 年 Dreyfus 化学科学奖，2006 年当选美国国家工程院院士、2019 年当选美国国家科学院院士，2023 年获美国国家科学院化学科学奖；2017 年 Matyjaszewski 与 Sawamoto 共同获富兰克林研究所化学类本杰明·富兰克林奖章（Benjamin Franklin Medal in Chemistry），以表彰他们独立发现 ATRP。

## 待解命题

本仓库以开放命题形式登记该方向，核心可形式化为：在活性自由基 Pn· 与休眠链 Pn-X 的可逆活化/失活平衡下，随转化率升高，各链增长速率被拉平，数均分子量接近目标值、分散度降低、端官能团得以保留，并可依次加料合成嵌段共聚物。

basic 平衡示意（纯文本）：

Pn-X + 金属/配体  ⇌  Pn· + X-金属/配体

在 Lean 4 中，候选命题以 `candidateStatement : Prop` 占位，证明以 `sorry` 标记为开放目标；当前并未给出完成证明。

## 预期贡献

若相关机理与设计规则被进一步严格刻画，RDRP/ATRP 可支撑：

- 定制高分子：嵌段、接枝、星形、梳形、梯度与端官能化聚合物；
- 材料与界面：粘合剂、密封剂、颜料分散剂、色谱填料、表面改性与涂料；
- 生物医用材料：药物递送载体、骨再生支架、心血管支架的生物相容涂层等；
- 工业放大：在常规工业设备上实施，推动实验室方法向连续/半连续反应工艺转化。

## 局限与风险

- 本仓库的“候选”定位是基于公开研究热度、影响力与既有奖项的选题判断，**不构成获奖预测**，也不代表原创科研结论。
- RDRP 仍属自由基聚合，残留终止与链转移反应无法完全消除，“受控”程度随单体、催化剂、溶剂和工艺条件变化。
- 早期 ATRP 催化剂用量与残留金属、氧气/水分耐受性、低活性单体适用范围等仍是工程与机理上的难点。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，**不保证 `lake build` 通过**；`sorry` 不代表已完成证明。
- 本文件不存储任何凭证（token、密码等）。

## 关键资料 References

- Carnegie Mellon University, Matyjaszewski Polymer Group — About ATRP: https://www.cmu.edu/maty/about-atrp.html
- C&EN, ACS Award in Applied Polymer Science: Matyjaszewski: https://cen.acs.org/content/cen/articles/89/i3/ACS-Award-Applied-Polymer-Science.html
- Bulletin of the Chemical Society of Japan, Step-growth irreversible deactivation radical polymerization（含 ATRP/NMP/RAFT 分类与 1995 年独立发现记录）: https://academic.oup.com/bcsj/article/97/7/uoae069/7715665
- De Gruyter, Reversible-Deactivation Radical Polymerisation: chain polymerisation made simple: https://www.degruyter.com/document/doi/10.1515/cti-2020-0025/html
- Polymers (Basel), Metal Free Reversible-Deactivation Radical Polymerizations: Advances, Challenges, and Opportunities（PMC）: https://pmc.ncbi.nlm.nih.gov/articles/PMC6415071/
- Matyjaszewski 荣誉与任职背景（Wolf Prize 2011、NAE 2006、NAS 2019 等）: https://cen.acs.org/articles/91/i4/Matyjaszewski-Wins-AkzoNobel-North-America.html

## 仓库结构

- `README.md`：中文摘要（本文件）
- `README.en.md`：英文摘要，与中文章节逐条对齐
- `Topic.lean`：Lean 4 开放命题 stub（namespace `NobelDaily`）
- `lakefile.toml`：Lake 配置，lean_lib 名为 `NobelDaily`
- `lean-toolchain`：工具链版本 `leanprover/lean4:v4.37.0-rc1`
- `.gitignore`：忽略构建产物
- `CHANGELOG.md`：版本变更记录（中英双语）

## 许可 / License

Apache-2.0。本仓库仅作课题梳理与形式化占位用途，不构成任何发明、临床或商业建议。
