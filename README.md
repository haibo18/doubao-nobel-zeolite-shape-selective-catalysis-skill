# 沸石分子筛择形催化：微孔晶体、Weisz–Frilette 概念与 Mobil ZSM-5/MTG（诺贝尔化学奖轨道追踪）

- **日期 Date**：2026-12-13 12:15（Asia/Shanghai）
- **学科 Field**：Chemistry / 化学（微孔结晶铝硅酸盐沸石；分子筛分；Weisz–Frilette 择形催化；Barrer 水热合成；Mobil ZSM-5/MFI；甲醇制汽油 MTG、甲醇制烯烃 MTO；迄今未获诺贝尔化学奖）
- **状态 Status**：Open — formal statement, NOT proved（开放命题占位，未完成证明）
- **许可 License**：Apache-2.0

> 诚实边界：本仓库「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。本课题为化学奖轨道的多相催化与微孔材料档案，`candidateStatement` 为占位 `True`，化学问题（孔道拓扑—酸度—扩散协同下的目标产物选择性调控）未在此形式化为单一封闭定理，Lean 脚手架仅为仓库一致性保留，云端不编译、不验证。特别说明：沸石择形催化方向迄今未获得诺贝尔化学奖，本仓为化学奖轨道记录，而非对未来获奖的预测。

## 一、研究背景

沸石（zeolite）是一类微孔结晶铝硅酸盐，由 SiO₄ 与 AlO₄ 四面体通过氧桥连接成三维骨架，内部具有尺寸均匀、可重复的亚纳米级孔道与笼。1756 年瑞典矿物学家 A. F. Cronstedt 观察到某些矿物受热释放结晶水时「沸腾」，遂以希腊语 zein（煮沸）+ lithos（石）命名 zeolite。天然沸石的可逆水合/脱水（1840 Damour）与阳离子交换（1858）很早就被认识；1924 年 Weigel 与 Steinhoff 观察到菱沸石（chabazite）只吸附水、甲醇、乙醇、甲酸而排斥丙酮、乙醚、苯，首次描述了按分子大小选择性吸附、排斥的「分子筛分」效应；1932 年 J. W. McBain 提出「molecular sieve（分子筛）」一词。

当催化活性酸位被限制在沸石孔道内部时，只有尺寸小于临界值的反应物能进入孔道接触活性位并反应，只有能扩散出孔道的分子才出现在最终产物中，而过渡态空间需求超过腔内可用空间的反应被排除——这就是「择形催化」（shape-selective catalysis），分为反应物择形、产物择形与受限过渡态择形三类。沸石既是吸附分离剂（干燥、正/异构烷烃分离），也是炼油与石化中用量最大的固体酸催化剂之一：流化催化裂化（FCC）沸石催化剂参与了约三分之一汽油的生产，另用于加氢裂化、异构化、脱蜡、烷基化、选择性催化还原（SCR）脱硝及甲醇制烃。

## 二、待解命题（化学开放问题，非可证明定理）

本课题追踪的核心化学问题：如何通过孔道拓扑（孔口尺寸、孔道连通性、笼腔容积）、Brønsted/Lewis 酸度分布与晶内扩散的协同设计，让沸石只允许目标反应物进入、只放出目标产物、并排除空间上过大的副反应过渡态，从而把热力学上本可分布很宽的烃类转化「剪裁」成高收率的目标异构体或轻质产物。这是多相催化与微孔材料设计问题，涉及择形类型的判定、积碳与失活、扩散限制与纳米/介孔复合改性；本仓不将其形式化为单一封闭数学定理，仅作轨道档案。

## 三、里程碑事件与证据（据公开与学术来源）

- **1756 Cronstedt 命名 zeolite**：瑞典矿物学家 Cronstedt 由受热起泡的矿物命名沸石，结晶水受热释放被归为孔道内水。
- **1924 Weigel–Steinhoff 分子筛分效应**：观察到菱沸石吸附水、甲醇、乙醇、甲酸而排斥丙酮、乙醚、苯，首次记录按分子大小的选择性吸附/排斥。
- **1932 McBain 提出「molecular sieve」**：把沸石这类高选择吸附材料命名为分子筛，推动后续合成研究。
- **1940 年代 R. M. Barrer 开创沸石水热合成（「沸石科学之父」）**：Barrer 于 1930 年代末至 1940 年代在强碱性高温水热条件下首次系统合成出天然沸石类似物（如丝光沸石 mordenite 类似物）与无天然对应的新型沸石 P、Q（后识别为 KFI 拓扑），把分子筛从天然矿物带入可合成材料时代。
- **1949–1954 Milton 与 Breck（Union Carbide/Linde，纽约 Tonawanda）合成并商业化 A、X、Y 型沸石**：用反应性硅铝凝胶在较低温压下结晶出 A、X、Y；1954 年 Union Carbide 将合成沸石作为新型工业分离/干燥材料商业化；1959 年推出 ISOSIV 正/异构烷烃分离工艺（首个大规模真正分子筛筛分过程），同年 Y 型沸石用作异构化催化剂，首次以催化属性大规模工业应用。
- **1960 Weisz 与 Frilette 提出择形催化概念（J. Phys. Chem. 64, 382）**：Paul B. Weisz 与 V. J. Frilette 在 Mobil 发表「Intracrystalline and Molecular-Shape-Selective Catalysis by Zeolite Salts」，首次把晶内孔道尺寸—形状对反应物、产物与中间体的筛选表述为普遍的催化原理；1962 年 Weisz 等在 J. Catal. 1, 307 发表分子择形反应的系统研究。
- **1962 Mobil 将 X 型沸石用于烃类裂化**：合成沸石首次进入炼油催化裂化；1967 年 Mobil 的 Selectoforming（Ni/erionite）成为首个工业择形工艺，1967-08 在法国 Frontignan 炼厂投产，选择性裂化重整液中的正构烷烃以提高辛烷值。
- **1967–1969 Mobil 合成高硅沸石 beta 与 ZSM-5；1972 Argauer 与 Landolt 合成 ZSM-5（MFI 拓扑）**：ZSM-5 具 MFI 三维中等孔道——直十元环孔道约 5.1×5.5 Å、正弦（zigzag）十元环孔道约 5.3×5.6 Å，交叉处笼腔直径约 8.9 Å；高硅/低铝比可调 Brønsted 酸密度。
- **1975 Chang 等发现甲醇制汽油（MTG）；Mobil 1977 发展 MTO**：在第一次石油危机（1973）背景下，Mobil 研究人员发现 ZSM-5 可把甲醇转化为高辛烷值汽油；1970 年代末发展甲醇制烯烃（MTO/MTP）路线。
- **1985 新西兰 Motunui 首座大规模商业化 MTG 工厂**：以 Maui 气田天然气经合成气—甲醇—ZSM-5 制汽油，是择形催化从实验室走向大型工业装置的标志；此后 ZSM-5 与 SAPO-34 仍是 MTH（甲醇制烃）主催化剂。
- **后续工业应用**：Y/USY 沸石用于流化催化裂化（FCC，约占全球汽油三分之一）与加氢裂化；ZSM-5 用于二甲苯异构化、脱蜡、烷基化与 MTH；A 型沸石 1974 年起在洗涤剂中替代含磷助剂；沸石还用于气体干燥、空气分离与 NOx 选择性催化还原。

## 四、人物与机构

- **Richard M. Barrer（1910–1996，新西兰出生、英国）**：「沸石科学之父」，1940 年代首创沸石水热合成，Barrer 压力（bar，渗透/膜化学单位）即以其命名。
- **Robert M. Milton 与 Donald W. Breck**：Union Carbide/Linde（Tonawanda, NY），1949–1954 合成并商业化 A、X、Y 型沸石。
- **Paul B. Weisz（1919–2012，匈牙利裔美国，Mobil）**：1960 与 Frilette 提出择形催化概念，1960 论文成为该领域被引最广的奠基文献之一，后获美国国家工程院相关荣誉。
- **V. J. Frilette**：Mobil，择形催化概念共同提出者。
- **R. J. Argauer 与 G. R. Landolt（Mobil）**：1972 年合成 ZSM-5（MFI）。
- **C. D. Chang 等（Mobil）**：1975 年发现 ZSM-5 甲醇制汽油；J. Silvestri、N. Y. Chen、W. O. Haag 等 Mobil 研究者发展了择形工艺群。
- **E. M. Flanigen、J. A. Rabo** 等：Union Carbide/Mobil 沸石合成与催化先驱群体。

## 五、认可（非诺贝尔奖）

- 沸石择形催化是现代炼油与石化工业的技术基石之一，FCC 沸石、ZSM-5/MTG、Y/USY 裂化与 ISOSIV 筛分构成了 20 世纪多相催化与分子筛工程的主干，论文与工艺被高度引用、长期规模化运行。
- Weisz–Frilette 1960 年的择形概念被视为把「孔道尺寸—形状」从吸附分离推广到催化选择性的范式性工作。
- 截至建仓，沸石分子筛择形催化方向**从未获得诺贝尔化学奖**。本仓为化学奖轨道的多相催化与微孔材料记录，不主张其将获奖。

## 六、预期贡献

- 为化学奖轨道提供一份可追溯的沸石择形催化档案：1756 命名、1924 分子筛分、1932 分子筛术语、1940 年代 Barrer 合成、1949–1954 Milton/Breck 商业化 A/X/Y、1960 Weisz–Frilette 择形概念、1962 X 沸石裂化、1967 Selectoforming、1972 ZSM-5/MFI、1975 MTG、1985 Motunui 商业化，年份、人物与文献可回溯；
- 展示「天然矿物 → 人工合成分子筛 → 吸附分离 → 孔道约束下的择形催化 → 炼油/MTG 工业」的概念链条，与已覆盖的 Nørskov 计算催化（d-band/CHE 理论）、单原子催化、介孔材料（Kresge–Stucky–Ryoo 无序介孔硅）、metallocene/MAO 烯烃聚合、SERS、COF、LNP、dendrimer、graphdiyne 等课题相互补充而不重复；
- 为微孔拓扑—酸度—扩散协同的多相催化设计提供事实基线。

## 七、局限与风险

- 「有望获奖」为公开热度与影响力选题判断，不构成获奖预测；沸石择形催化迄今未获诺贝尔化学奖，本仓仅作化学奖轨道记录，须避免任何「预测其将获奖」的表述；
- 本课题属多相催化与微孔材料研究，`candidateStatement` 为占位 `True`、`sorry` 未完成证明，云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build`；
- 本方向为成熟工业技术，诺奖呼声属学界讨论而非官方信号；不同综述对个别年份（如 ZSM-5 首次评估、MTG 商业化细节）记载略有出入，本仓采用主流学术来源；
- 择形催化与 2007 年诺贝尔化学奖（Ertl，单晶表面化学与吸附反应机理）对象不同：Ertl 奖表彰二维单晶表面的基元反应机理，沸石择形是三维微孔骨架内的尺寸—形状筛选，二者不可混同；亦不与 1918 Haber 合成氨、1932 Langmuir 表面吸附重复；
- 与已覆盖方向划界：本仓与已建的 Nørskov 计算催化 d-band/CHE、单原子催化、介孔材料模板合成、metallocene/MAO、SERS、COF、LNP 递送、dendrimer、graphdiyne、DSSC、纳米孔测序、ABPP、FLP、配位笼 Fujita、ATRP 聚合、m6A RNA 甲基化、糖合成等化学课题主题不重复。

## 八、References（关键资料，可追溯）

1. Weisz P. B., Frilette V. J.,「Intracrystalline and molecular-shape-selective catalysis by zeolite salts」, *J. Phys. Chem.* 64(3), 382 (1960)；Weisz P. B. 等，「Catalysis by crystalline aluminosilicates II. Molecular-shape selective reactions」, *J. Catal.* 1, 307–312 (1962)。
2. National Academy of Sciences, Memorial Tributes Vol. 19, biography of Paul B. Weisz（Mobil 择形催化奠基、1960 论文）：https://www.nationalacademies.org/read/21785/chapter/56
3. Csicsery S. M.,「Shape-Selective Catalysis – Heterogeneous」, Wiley Encyclopedia of Catalysis（反应物/产物/受限过渡态三类择形定义）：https://onlinelibrary.wiley.com/doi/abs/10.1002/0471227617.eoc208
4. *Chemical Reviews* 2022,「Zeolites in Adsorption Processes: State of the Art and Future Prospects」（Cronstedt 1756、Weigel–Steinhoff 1924、McBain 1932、Barrer 1940s、Milton/Breck A/X/Y 简史）：https://pubs.acs.org/doi/10.1021/acs.chemrev.2c00140
5. 中国科学院大连化学物理研究所 DICP，甲醇制烯烃 MTO/ZSM-5 综述（Argauer–Landolt 1972 合成、Chang 1975 MTG、Mobil 1977 MTO、MFI 孔道尺寸）：https://dmto.dicp.ac.cn/dnl12eng/2017-18.PDF
6. Wiley《Fossil Fuels: Zeolite Catalyst Morphology in Methanol-to-Hydrocarbons》章节（ZSM-5 MFI 直/正弦孔道、1973 石油危机、1985 新西兰 Motunui 首座大型 MTG 商业化）：https://application.wiley-vch.de/books/sample/3527340149_c01.pdf
7. 诺贝尔基金会化学奖历届得主名录（核对本方向未获奖）：https://www.nobelprize.org/prizes/chemistry/

## 九、仓库结构

```
doubao-nobel-zeolite-shape-selective-catalysis-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 与中文章节逐条对齐的英文版
├── Topic.lean        # Lean 4 开放命题占位 stub（namespace NobelDaily，sorry 未证）
├── lakefile.toml     # Lake 构建配置，lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 许可 / License

Apache-2.0。本仓库为公开的诺奖轨道追踪与学习档案，不代表任何机构立场，亦不构成获奖预测或原创科研成果声明。
