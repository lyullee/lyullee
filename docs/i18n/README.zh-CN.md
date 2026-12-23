# Ugwiyeon Lee (Lyul Lee) · 이우귀연

### Chemical Engineering Software Developer

[English](../../README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [हिन्दी](README.hi.md)

[研究主页](https://lyullee.github.io/) · [GitHub](https://github.com/lyullee) · [Google Scholar](https://scholar.google.com/citations?user=WZn0QQwAAAAJ) · [主要邮箱](mailto:lyullee@gmail.com) · [备用邮箱](mailto:lyullee@kgs.or.kr)

<!-- readme-navigation:start -->
**本页导航**

[关于我](#关于我)
[新增公开应用](#新增公开应用) · [项目](#项目)
[联系与研究使用](#联系与研究使用)
[学术期刊论文](#学术期刊论文)
<!-- readme-navigation:end -->

## 关于我

我是 **Ugwiyeon Lee（이우귀연，Lyul Lee）**，隶属于韩国的 **韩国燃气安全公社（Korea Gas Safety Corporation）** 和 **忠北大学（Chungbuk National University）**。我在化学工程、过程安全与计算研究的交叉领域开发科学软件，研究范围包括氢能设备动态模型、泄漏源项、液氢液池、扩散与火灾分析、基于文档的安全助手、原子尺度氢能量学以及量子计算方法。我重视明确的物理假设、质量与能量守恒、数值收敛、独立实验比较和数据溯源，并区分软件验证、物理有效性验证、经典基线与真实量子硬件测量。

研究还扩展到氨供应筛查、动态PSA/VPSA分离过程以及随时间变化的热暴露与敏感性分析。

近期工具还扩展到过程异常监测、人因可靠性、风险检验及生物甲烷TEA与部分环境核算。

> 本页是英文主 README 的本地化项目指南，概述41个项目的目标、功能和证据边界。详细技术信息请参阅英文主页和各项目仓库。审查日期：2026-12-22；此次简介更新未独立重新运行验证计算。

## 学术期刊论文

<!-- publications:start -->
根据作者姓名和所属机构核实的 **16 篇期刊论文**。按已核实的 2025 年期刊影响因子（JIF）降序排列。Journal of Molecular Liquids 的 2025 年 JIF 尚无可核实数值，因此单独标注 2024 年数值。未核实 JIF 的期刊列在后面，各组内按期刊出版日期降序排列。

### [CO2 absorption mechanism in aqueous ternary solutions of alkanolamines: Experimental and thermodynamic modeling approaches](https://doi.org/10.1016/j.cej.2021.132044)

Seung-Mo Kim, Kyung-Min Kim, Bong-Keun Choi, Ji-Hun Mun, Beom-Ju Shin, **Ugwiyeon Lee**, Chae-Ho Shin, Jungkyu Choi, Byoung-Moo Min, Ung Lee, Jong-Ho Moon · 共同作者 · Chemical Engineering Journal, 428, 132044 (2022) · SCIE · [2025 JIF 12.5](https://lib.nbt.edu.cn/subject/indexed/paper_print.php?sid=13830&son=if&whatdb=scie)

### [Selecting classical and quantum estimators for rare events in hydrogen process safety risk assessment](https://doi.org/10.1016/j.jlp.2026.106263)

**Ugwiyeon Lee**, Seong-Yun Bae, Hakrae Kim, Jungsu Lee, Jinseo Kim · 第一作者 · SCIE · Journal of Loss Prevention in the Process Industries, 106, 106263 (2027) · [2025 JIF 4.8](https://www.sciencedirect.com/science/journal/09504230)

利用 LPG、HyRAM+ 和 HELPR 案例比较经典与量子稀有事件估计器。研究考察相同精度和实现成本下的估计器选择，并指出理想查询比较及实际总体估计的局限。 论文报告 HELPR 重要性抽样使估计方差降低至约原来的 1/21。实际总体估计精度与端到端成本仍需验证。

相关软件 · [qsafety-qae](https://github.com/lyullee/qsafety-qae)

### [Verification of slabx against SLAB and conditional evaluation of the dense-gas dispersion model for LNG pool releases](https://doi.org/10.1016/j.jlp.2026.106239)

**Ugwiyeon Lee**, HakRae Kim, Jeongseok Oh, Jin-Han Lee · 第一作者 · SCIE · Journal of Loss Prevention in the Process Industries, 105 (Part 2), 106239 (2027) · [2025 JIF 4.8](https://www.sciencedirect.com/science/journal/09504230)

采用原版 SLAB 对5个手册案例和108个随机输入进行核对。在基准源项假设下，对10个 LNG 池释放试验的爆炸下限距离进行评价，FAC2 为0.90，并讨论转换区间与适用范围。

论文软件 · [slabx](https://github.com/lyullee/slabx) · [v1.0.6 archive](https://doi.org/10.5281/zenodo.22054073)

### [Evaluating ionic behavior of bicarbonate and carbamate species in blended Diisopropanolamine/2-amino-2-methyl propanol aqueous solutions using CO2 solubility experimental data and electrolyte activity coefficient models](https://doi.org/10.1016/j.molliq.2024.124348)

**Ugwiyeon Lee**, Ji-Hun Mun, Jin-Young Cha, Sijan Devkota, Beom-Ju Shin, Sung Jong Jo, Kyungjae Tak, Ung Lee, Tae-Hyun Bae, Shaukat Ali Mazari, Jong-Ho Moon · 共同第一作者 · Journal of Molecular Liquids, 398, 124348 (2024) · [2024 JIF 5.2](https://www.iit.comillas.edu/publicacion/info_revista/en/789/Journal_of_Molecular_Liquids) · 2025 JIF 暂缺

### [Analog Gauge Digitization for Monitoring Medical Liquid Oxygen Storage Tanks: Algorithm Development and Performance Evaluation](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003294830)

GeunYeong Kim, JiYun Kim, **Ugwiyeon Lee**, HakRae Kim · 共同作者 · KCI · Journal of the Korean Institute of Gas, 29(4), 53–68 (2025) · DOI 10.7842/kigas.2025.29.4.53

### [Development of Gas Cylinder and Charging Workers Risk Recognition System in Thermal Image Based on AI YOLO](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003294831)

JiYun Kim, GeunYoung Kim, HakRae Kim, **Ugwiyeon Lee** · 通讯作者 · KCI · Journal of the Korean Institute of Gas, 29(4), 69–82 (2025) · DOI 10.7842/kigas.2025.29.4.69

### [A Study on the Application Direction of YOLO-Based Object Recognition Technology for Gas Facility Detection and Condition Classification](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003216991)

Minsu Choi, Donghee Han, JaeWoong Lee, HakRae Kim, **Ugwiyeon Lee** · 通讯作者 · KCI · Journal of the Korean Institute of Gas, 29(2), 43–50 (2025) · DOI 10.7842/kigas.2025.29.2.43

### [Development and Validation of a User-Friendly Displacement Stress Analysis Model for City Gas Pipelines Based on KGS FS551 and ASME B31.3](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003194304)

Donghee Han, Minsu Choi, JaeWoong Lee, **Ugwiyeon Lee**, HakRae Kim · 共同作者 · KCI · Journal of the Korean Institute of Gas, 29(1), 89–100 (2025) · DOI 10.7842/kigas.2025.29.1.89

### [Study on Real-time Monitoring and Risk Prediction Model for Cryogenic Storage Tanks](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003194303)

HakRae Kim, SeokJun Kim, JaeWoong Lee, MinSu Choi, DongHee Han, **Ugwiyeon Lee** · 通讯作者 · KCI · Journal of the Korean Institute of Gas, 29(1), 74–88 (2025) · DOI 10.7842/kigas.2025.29.1.74

### [Development of Algorithm for Vibration Analysis Automation of Rotating Equipments Based on ISO 20816](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003100844)

JaeWoong Lee, **Ugwiyeon Lee**, Jeongseok Oh · 通讯作者 · KCI · Journal of the Korean Institute of Gas, 28(2), 93–104 (2024) · DOI 10.7842/kigas.2024.28.2.93

### [Smart Home Safety Platform Program for City Gas Leakage](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002551702)

HyunMin Ji, **Ugwiyeon Lee**, Jung-Suk Oh · 共同作者 · KCI · Journal of the Korean Institute of Gas, 23(6), 97–102 (2019) · DOI 10.7842/kigas.2019.23.6.97

### [A Development of Consequence Analysis System for Combustible Materials Release Events Based on HTML5 Web](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002551696)

**Ugwiyeon Lee**, HyunMin Ji, Jung-Suk Oh, Wan-Su Cho · 第一作者 · KCI · Journal of the Korean Institute of Gas, 23(6), 39–60 (2019) · DOI 10.7842/kigas.2019.23.6.39

### [Deep Learning(CNN) based Worker Detection on Infrared Radiation Image Analysis](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002429860)

Wonsik Oh, **Ugwiyeon Lee**, Jung-Suk Oh · 通讯作者 · KCI · Journal of the Korean Institute of Gas, 22(6), 8–15 (2018) · DOI 10.7842/kigas.2018.22.6.8

### [Development of Performance Test Procedure for the Excess Flow Valve for Buried Piping for the Domestic LPG Mass Supply System](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002429861)

Chanyeong Jang, **Ugwiyeon Lee**, Jin-Han Lee · 共同作者 · KCI · Journal of the Korean Institute of Gas, 22(6), 16–27 (2018) · DOI 10.7842/kigas.2018.22.6.16

### [Excess Flow Valves for Underground Gas Pipeline and their Performance Testing Equipment Development](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002382389)

**Ugwiyeon Lee**, Yukyung Joo, Jin-Han Lee · 第一作者兼通讯作者 · KCI · Journal of the Korean Institute of Gas, 22(4), 74–81 (2018) · DOI 10.7842/kigas.2018.22.4.74

### [A Study on Natural Gas Dispersion Modeling for Gas Safety Platform Development](https://doi.org/10.14257/ijca.2017.10.12.14)

**Ugwiyeon Lee**, Jeong Seok Oh · 第一作者 · International Journal of Control and Automation, 10(12), 147–164 (2017) · 2025 JIF 未核实
<!-- publications:end -->

## 新增公开应用

### [pressure-vessel-core](https://github.com/lyullee/pressure-vessel-core)

采用 MIT 许可的 Python 库，针对 ASME BPVC 第 VIII 卷第 1 分册（2017 年版）提供 37 项选定计算与证据检查。材料数据、图表读数和试验准则由调用者提供。GitHub 发布的 v0.1.0 wheel 在上游验收中使用 Python 3.12 和 3.14，通过七项合成测试与两个 README 示例。2017 年版外压图表和 UG-84 试样级报告的直接对比超出该验证范围。 [v0.1.0](https://github.com/lyullee/pressure-vessel-core/releases/tag/v0.1.0) 0.1.0 也已在 PyPI 发布，Zenodo 提供该版本的源码存档。 [PyPI 0.1.0](https://pypi.org/project/pressure-vessel-core/0.1.0/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24891668)

### [piping-core-h2](https://github.com/lyullee/piping-core-h2)

采用 MIT 许可的 Python 3.12+ 库，支持独立计算氢气管道的压力、应力和热效应。ASME B31.12-2014 目录及可选提取器需要另行提供经授权的参考数据。

发布记录显示，在 Windows CPython 3.12 上，每种安装方式进行了 10 项独立测试，并核查了 1,099 个目录链接、21 次 SQLite 执行记录往返及 136 个输出的再生成。这些检查涵盖软件与复现流程，项目工程审批不在范围内。rc3 候选版已在 GitHub 和 Zenodo 公开。 核心库和可选提取器的候选版本也已在 PyPI 发布。 [piping-core-h2](https://pypi.org/project/piping-core-h2/0.1.0rc3/) · [piping-core-h2-extract](https://pypi.org/project/piping-core-h2-extract/0.1.0rc3/) · [GitHub v0.1.0rc3](https://github.com/lyullee/piping-core-h2/releases/tag/v0.1.0rc3) · [VERIFICATION.json](https://github.com/lyullee/piping-core-h2/releases/download/v0.1.0rc3/VERIFICATION.json) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24912200)

### [piping-core](https://github.com/lyullee/piping-core)

PipingCore 0.2.0 是采用 MIT 许可的无界面 Python 3.12+ 配管工程研究引擎。标准库核心通过 `piping_core` API 提供计算与证据模块、类型化操作契约、精确算术及执行来源存储。压力设计、材料、柔性、制造、检验与试验模块注册了 4,842 个选择器；这是软件清单，并非 4,842 项独立鉴定的工程应用。

- [PyPI 核心 0.2.0](https://pypi.org/project/piping-core/0.2.0/)和[发行 wheel／源码](https://github.com/lyullee/piping-core/releases/tag/v0.2.0)已公开。可选 PDF 文本索引器为独立 wheel，其输出不是兼容的工程目录。标准原文、参照表和数据库不随附。依赖数据的操作须显式连接兼容目录和 33 个固定版本参照键；许多来源检查针对 B31.3-2008。新 PDF 本身不能替代该数据提供程序。
- [公开报告](https://github.com/lyullee/piping-core/blob/main/PUBLICATION_REPORT.json)记载核心 19 项、索引器 2 项测试、合成计算、缺失数据／配置隔离检查及部分非公开输出比较。非公开数据不是公开基准，历史完整工程验证未重跑。本简介审阅了公开代码、测试定义和发行记录，未重跑研究计算。软件检查和内容筛查不证明 ASME 认证、完整标准符合性或现场适用性。

### [lh2-process-simulator](https://github.com/lyullee/lh2-process-simulator)

提供韩语浏览器组件编辑器和可复用的 LH₂ 设备物理 API，支持图结构和单位检查、趋势、CSV 及设计保存。合成储存、规定流入和流出示例采用均相罐质量与能量衡算。

公开测试检查衡算残差、图契约和输入变化。任意网络需要额外求解逻辑。仅发布源代码并保留全部权利，未授予通用开源复用许可。Windows 冻结构建的资格检查受 SciPy 模块策略阻断。私有设施场景和验证不属于此版本。 [范围与检查](https://github.com/lyullee/lh2-process-simulator/blob/main/README.md)

### [lpg-fire-simulator](https://github.com/lyullee/lpg-fire-simulator)

韩语浏览器、桌面和 CLI 工具，用于火灾下 LPG 罐压力、温度、库存及泄压阀比较。计算采用固定组分饱和物性、均匀平衡和阀门启闭滞回。

罐和阀参数为合成示例，公开应用测试检查计算与下载。罐壁强度失效和 BLEVE 防护认定需要额外方法。源代码公开但保留全部权利，排除厂家图纸、内部报告和历史精度结果。 [范围与检查](https://github.com/lyullee/lpg-fire-simulator/blob/main/README.md)

### [pha-core-public](https://github.com/lyullee/pha-core-public)

本地设备数据工作台连接静态 FTA、LOPA 和受限低需求 SIL 计算，提供 Python CLI、SQLite 和韩语网页。ROBDD 处理共享事件，LOPA 检查重复保护抵扣，PRISM 为可选集成。

公开测试覆盖参照计算、依赖和适用性、API 与存储。缺少独立 PRISM 工作副本时跳过集成测试。数值 SIL 等级需生命周期审查。采用合成示例，源代码可见且保留全部权利，外部依赖遵循各自许可。 [范围与检查](https://github.com/lyullee/pha-core-public/blob/main/README.md)

### [hydrogen-mlip-md](https://github.com/lyullee/hydrogen-mlip-md)

Hydrogen Lab 0.1.1 结合 ASE 与 MACE 或 CHGNet，计算铁和钢中的氢扩散、缺陷俘获、NEB 迁移势垒及受约束拉伸响应。韩语浏览器与 CLI 共享运行记录和检查点哈希。

原创代码 MIT，模型权重另有许可。上游报告 2026-11-24 在 WSL/Python 3.12 上通过 22 项解析与合成测试。CHGNet CPU 记录包括未报告扩散系数的短 MD 及俘获计算。材料定量精度、MACE/GPU 和收敛仍需验证，发布电脑上的 Windows SciPy 导入受阻。 [范围与检查](https://github.com/lyullee/hydrogen-mlip-md/blob/main/docs/VALIDATION.md)

## 项目

### [monitoring-diagnostics-toolkit](https://github.com/lyullee/monitoring-diagnostics-toolkit)

通过明确 SI 单位的温度、压力、流量、库存和位置传感器进行设备专用 Python 监测。质量/热量衡算、阻力、膜渗透率、正常性能残差及因果报警同时返回有效性、决策理由和来源。11 种 CLI 诊断之外另有 Python API 及可选固定版本项目适配器。

- Python 3.11+、NumPy 核心、导入名 `equipment_diagnostics`、原创代码 MIT。研究 Alpha 0.17.1 源码和 Zenodo 存档可用；[PyPI 0.17.1](https://pypi.org/project/monitoring-diagnostics-toolkit/0.17.1/)和[GitHub 发行版](https://github.com/lyullee/monitoring-diagnostics-toolkit/releases/tag/v0.17.1)现已公开；上游新安装软件包的基本运行检查不构成新的实测故障验证。原始数据、外部引擎和训练配置另行获取。
- [证据与限制](https://github.com/lyullee/monitoring-diagnostics-toolkit/blob/main/README.md#evidence-and-current-applicability)：上游报告 286 项软件/物理测试和 7 项限定对象集成，本页未重跑。报警不是故障概率或确定根因。复用的热泵评估增益依赖会话间 0.3 K 差异，正常记录的合成 ±0.3 K 偏移导致 99.28% 报警。故障特异性、独立设备迁移及部分模块的实测故障真值仍未解决，不宣称通用准确度或认证安全运行。

[Zenodo 0.17.1](https://doi.org/10.5281/zenodo.23993237)

### [plantdesign-toolkit](https://github.com/lyullee/plantdesign-toolkit)

研究 Alpha 工具，通过 67 种明确计算方法支持工厂工艺设计、设备筛查、经济评估及环境核算。Python SDK、CLI 和本地 JSON HTTP API 支持 SQLite 历史、计算图、场景与复用；可选 DWSIM 引擎需单独安装。

- Python 3.11+，导入名 `plantdesign`，GPL-3.0-only，须保留 DWSIM 衍生模型声明。0.11.0 已公开，常规计算器无需第三方运行时依赖。
- [记录验证](https://github.com/lyullee/plantdesign-toolkit/blob/main/docs/VERIFICATION.md)报告 Windows/Ubuntu、Python 3.11/3.12 上的 364 项测试及已安装软件包全部 67 种方法检查，本页未重跑。44 个组织类别不是额外计算器。示例价格、系数和因子均为假设输入，仍需有来源的项目数据、详细物理设计及完整环境边界。不构成设计批准、完整 LCA、许可或投资/现场适用性认定。

[PyPI 0.11.0](https://pypi.org/project/plantdesign-toolkit/0.11.0/) · [GitHub](https://github.com/lyullee/plantdesign-toolkit/releases/tag/v0.11.0) · [Zenodo DOI](https://doi.org/10.5281/zenodo.23954849)

### [rotorvibe](https://github.com/lyullee/rotorvibe)

用于旋转机械的组合式 Python 振动分析：校准波形、FFT/PSD 与包络谱、轴承特征频率、限定条件的正常参考及可检查的故障候选。NumPy API 的提供程序、阶段和结果接收端可替换，本地仪表板为可选功能。

- Python 3.11+，原创代码 MIT，研究 Alpha 0.1.0a5 已公开。原始数据和装置专用训练配置需另行获取，标准限值由调用方提供。
- [证据与限制](https://github.com/lyullee/rotorvibe/blob/main/README.md#evidence-retain-the-failures)：99.82% 仅来自相同装置、轴承和严重度的故障样本，没有新的正常测试。新轴承和独立试验台迁移失败；严格 API 对全部 580 个新窗口均保留判断。这不能证明零误报率、现场诊断、剩余寿命预测或自动停机权限。公开软件检查与历史私有 547 项检查分开记录，本页未重跑。

[PyPI 0.1.0a5](https://pypi.org/project/rotorvibe/0.1.0a5/) · [GitHub](https://github.com/lyullee/rotorvibe/releases/tag/v0.1.0a5) · [Zenodo 0.1.0a5](https://doi.org/10.5281/zenodo.23941252)
- **0.1.0a5 更新：**强化配置、数值和决策契约，新增采集质量、限定条件的正常校准、实测速率角度实验、有界队列、阶段/接收端独立结果副本、固定版本的可选过程监测桥接、哈希配置、功率守恒 PSD 历史及经审查的调用方规则。寿命估计需明确选择实验功能。上游报告 224 项已安装 wheel 专项测试，并不构成新的实测分类或现场寿命认定。48 kHz/四通道突发仍有 17 次超出 250 ms 延迟预算。参见[发行记录](https://github.com/lyullee/rotorvibe/blob/main/docs/RELEASE_0_1_0a5.md)。

### [pipeline-safety-toolkit](https://github.com/lyullee/pipeline-safety-toolkit)

用于流动、热力学、结构响应、损伤、计量及风险交换的组合式管道工程研究工具，明确单位、时钟、来源及可替换提供程序的契约。

- Python 3.12+，原创代码 MIT，导入名 `pipeline_integrity`。[PyPI 0.1.0a1](https://pypi.org/project/pipeline-safety-toolkit/0.1.0a1/)及[Zenodo 存档](https://doi.org/10.5281/zenodo.23899127)已公开，外部引擎和数据另有要求。223 种方法、304 个 API 不等于独立验证的求解器数量。
- [记录证据](https://github.com/lyullee/pipeline-safety-toolkit/blob/main/research/public_validation_status.json)：限定域内的独立物理测试配置覆盖 198/223 种方法，25 种待完成，保留 4 项实测验收失败。已安装 wheel 的便携测试子集报告 276 项通过，完整风格检查仍有未解决问题。本页未重跑上游检查，结果不构成现场安全或标准认证。

### [h2physics](https://github.com/lyullee/h2physics)

用于氢气生产、储存、输送和安全研究的可组合 Python 物理模型。涵盖热力学、设备与有限输送、氢化物与吸附、电化学与分离、渗透与扩散、释放历史及设施接口；可通过 Python 对象、函数和数组替换参数与供应模块。

- 明确 SI 单位、物质与相态、能量基准及时间轴。CoolProp、Cantera、LH2DT、PSA-Dyna、HyRAM+ 等可选引擎需另行安装并核查许可。82 个目录条目和验证活动中的 78 个主题族并非独立方程数量，也不代表完整物理鉴定。
- 文档记录了选定的输入、计算、边界、连接和回归检查，以及有效渗透系数、归一化氢化物反应曲线、PEM 电压和喷嘴流量的四项条件性留出比较。指标不可合并；喷嘴平均相对误差约为 29.8%。完整物理鉴定尚未建立，部分正常连接仍被阻断或仅有拒绝证据；本次简介未重跑计算。
- [GitHub 0.2.0 Alpha](https://github.com/lyullee/h2physics/releases/tag/v0.2.0) 已提供 wheel 和源码包；[PyPI 0.2.0](https://pypi.org/project/h2physics/0.2.0/) 和 [Zenodo DOI](https://doi.org/10.5281/zenodo.23889027) 软件存档现已公开。已核查注册表与 DOI 元数据；安装检查由原仓库记录，本次简介未重跑。Python 3.12+，原创代码采用 Apache-2.0；外部观测、引擎和参考文献不随发行包分发。参见[比较报告](https://github.com/lyullee/h2physics/blob/main/docs/PHYSICAL_VALIDATION_CAMPAIGN.md)与[发布状态](https://github.com/lyullee/h2physics/blob/main/docs/PUBLICATION_STATUS.md)。

- **已发布的扩展：**[0.2.0 扩展](https://github.com/lyullee/h2physics/blob/main/docs/ENHANCEMENTS_20261102.md)新增室内积聚与按点火延迟确定的条件峰值、FA/DDT 筛查、机械膨胀与弱波载荷、线性结构响应、热循环与火用、固体氧化还原平衡、电极指标及耦合式非能动自催化复合器（PAR）。这些功能已包含在公开的 0.2.0 发行版中，可选提供程序仍需单独安装。上游报告在不同运行环境中完成了 139 项不重复的专项检查，包括已安装 wheel 的检查；另一组更广泛的重放仍有 61 项环境或产物问题导致的失败。这些是有限范围的软件检查，并非新的实验或设施适用性认定，本主页未重新运行。

### [hydrogen-station-sim](https://github.com/lyullee/hydrogen-station-sim)

物理驱动的加氢站数字孪生原型，连接储存、三级压缩机、级联供气、加注与安全逻辑。提供FastAPI、3D监控、82个HAZOP标签、故障演练及SAGA/HyRAM+接口；气体检测标签包含虚拟区域代理。组件评估不等于全回路现场验证，也不是认证控制器。

0.1.3 将网页监控和远程控制界面纳入 Python 软件包，并更新模拟灭火、喷淋可视化、放空流量计量、维修后恢复和 3D 显示重置。GitHub 记录显示，该版本通过了专项软件检查。 [GitHub 0.1.3](https://github.com/lyullee/hydrogen-station-sim/releases/tag/v0.1.3) · [PyPI 0.1.3](https://pypi.org/project/hydrogen-station-sim/0.1.3/)

### [lh2dt_models](https://github.com/lyullee/lh2dt_models)

用热力学状态及质量、能量流组合液氢储罐、管道、阀门、泵和汽化器的Python库。支持稳态/动态网络、传感器/HART观测及公开基准。验证按组件划定；发行名为lh2dt_models，同时支持lh2dt导入。

源码标签 v0.2.1 包含可选的分层储罐积分、质量与能量平衡检查及壁面传热选项，并修复 CoolProp 8.1 饱和端点和径向–轴向体积闭合问题。上游 CI 已通过。分层对比采用合成输入，压力预测精度仍需用留出的观测数据单独评估。0.2.1 已在 PyPI 和 GitHub Releases 发布。Zenodo DOI 标识此版本的源码存档。 [PyPI 0.2.1](https://pypi.org/project/lh2dt-models/0.2.1/) · [GitHub v0.2.1](https://github.com/lyullee/lh2dt_models/releases/tag/v0.2.1) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24864771) [源码变更](https://github.com/lyullee/lh2dt_models/blob/v0.2.1/CHANGELOG.md) · [CI](https://github.com/lyullee/lh2dt_models/actions/runs/47498092995)

### [prism](https://github.com/lyullee/prism)

PRISM连接过程状态、HAZOP偏差、文献初始事件频率、释放历程、扩散和条件风险。独立模型通过可追溯台账交接，并区分测量与预测输入。提供prism-risk软件包和prism命令行，但完整计算链并不代表完整设施QRA或监管认证。

### [prism-dynasense](https://github.com/lyullee/prism-dynasense)

PRISM-DynaSense是本地研究工具，计算加压氢气释放、延迟点火、上游隔离、下游残余释放和热暴露。结合PRISM热剂量/probit函数与SALib直接模型Sobol分析，导出原始样本、收敛诊断、哈希和离线仪表板。仪表板只读，需修改JSON并重新运行CLI；单一物质与情景的条件影响并非年设施风险或实验验证。

### [ammonia-safety-portfolios](https://github.com/lyullee/ammonia-safety-portfolios)

氨供应安全建模研究档案采用 CC BY 4.0 许可。v1.1.0 提供补充方法 PDF、选录的汇总结果和图件。研究在其假设下比较各方案组合的风险目标覆盖率和模型估算成本。 发布 ZIP 清单所列 74 个文件的校验和均匹配。公开资料可用于核对报告中的表格和图件。完整重跑模型需要公开档案范围之外的输入和代码。早期版本 v1.0.0 提供以韩元计的汇总结果。 [v1.1.0](https://github.com/lyullee/ammonia-safety-portfolios/releases/tag/v1.1.0) · [Zenodo](https://doi.org/10.5281/zenodo.25114459) · [v1.0.0](https://github.com/lyullee/ammonia-safety-portfolios/releases/tag/v1.0.0) v1.2.0 提供衍生风险与成本数据、绘图输入和验证代码，用于核对高流量条件下的风险目标达成情况、方案目录成本及留出条件对比。验证以衍生数据和固定目录分配为起点。源项和扩散模拟不在公开范围内。发布清单中 16 个文件的校验和均匹配。 [v1.2.0](https://github.com/lyullee/ammonia-safety-portfolios/releases/tag/v1.2.0) · [Zenodo v1.2.0](https://doi.org/10.5281/zenodo.25408190)

### [ammonia-supply-risk](https://github.com/lyullee/ammonia-supply-risk)

用于氨供应系统的Python筛查工具：比较10种材料的不确定损伤代理值，应用材料/焊接/环境/检查乘数，并将一次初始事件频率分配到互斥保护路径。七项输出的Sobol数据是归档摘要，API不重新计算。材料排名不是实测年泄漏率，也不是完整的氨扩散、后果或设施QRA模型。

### [psa-dyna](https://github.com/lyullee/psa-dyna)

PSA-Dyna是一维非等温多组分PSA/VPSA动态模型，包含有限体积床层、Ergun流动、竞争吸附/LDF动力学、气固壁能量、可压缩阀、多床多步骤及检查点/CSS。Wang单床穿透曲线的图级比较通过了声明门槛，但不验证循环VPSA或工业设计。DWSIM平均FEED/PRODUCT/TAIL接口已实现，自动放行仍关闭。

### [process-monitoring-toolkit](https://github.com/lyullee/process-monitoring-toolkit)

将过程信号转化为异常分数、故障证据和监测事件的模块化Python框架。规则、统计、机器学习、时序/图神经模型和CoolProp残差共享信号契约、独立校准、有效性掩码与报警策略。公开记录区分72种配置、117项本地测试和31次探索基准；异常不等于根因、事故频率或跨工厂有效性。

### [human-reliability-toolkit](https://github.com/lyullee/human-reliability-toolkit)

连接任务情境、人因证据、错误/响应时间和过程风险的Python模型。包含任务DAG、贝叶斯计数更新、SPAR-H/HEART/CREAM/IDHEAS参考、恢复/依赖及FTA/ETA。七个数值来源的1,334条记录含观测计数、方法组件与乘数，并非1,334次独立测量。SACADA来自核电培训模拟器，不证明化工现场HEP或年度错误频率。

0.5.0新增现场采集表、独立任务分母核对、冻结HEP预测评估及12项运行扩展。5,617次临床样本机会是单独的成功/不符合汇总，不属于工业人误测量或既有目录；保留不利的时间校准结果。

### [api581-risk-analysis](https://github.com/lyullee/api581-risk-analysis)

独立编写的非官方API-RP-581风险检验Python实现，发行名api581-engine、导入名api581。类型化计算覆盖损伤、频率、检验、释放、后果、风险和规划，附可选SLABx及独立API 520工具。509项注册和861条源章节记录体现软件验证，并非第三方认证。无API背书，标准原文不分发；原创内容为Apache-2.0。

### [adm1-tea-lca](https://github.com/lyullee/adm1-tea-lca)

保存草青贮/牛粪浆生物甲烷ADM1研究的可执行记录。连接34状态积分、重建TEA、部分温室气体核算及有限网格/Pareto、稳健性和敏感性分析。五项轻量测试和小型演示不等于实验验证或完整历史重现；环境输出并非完整LCA或已验证产品足迹，肥料抵扣可能被高估。

### [process-risk-consequence-toolkit](https://github.com/lyullee/process-risk-consequence-toolkit)

独立编写的后果筛查与重气研究工具。23项类型化计算覆盖源项、被动扩散、火灾/爆炸、暴露和条件风险，提供Python/CLI/可选HTTP及证据收据。SLABx历程与等温、固定宽度、垂直混合的一维耦合层是独立路径。基础包0.1.0已在PyPI发布，上游记录包含新环境安装检查；可选SLABx 1.0.8仍未上架，dense不能仅靠PyPI安装。原创内容为Apache-2.0，无CCPS/AIChE背书或现场认证。

### [saga-py](https://github.com/lyullee/saga-py)

面向韩国燃气标准、法规和HAZOP的Python/FastAPI知识助手。支持独立文档对话、韩英操作、证据校验及数字孪生对话/选定传感器接口。基于文档的回答需要合法本地语料及服务密钥，不控制真实设备。

2.0.2 支持与模拟器 0.1.3 直接联动分析，区分当前火焰检测、保留的告警和信号质量。两个版本都将出站网页请求限制为 HTTP(S)，并强化了 XML 解析。SAGA-PY 发布记录报告 205 项软件测试通过、1 项跳过。 [GitHub 2.0.2](https://github.com/lyullee/saga-py/releases/tag/v2.0.2)

### [saga-sts](https://github.com/lyullee/saga-sts)

独立保存的早期Java 21/Spring Boot版SAGA。整合Tika、Lucene/Nori、pgvector、Spring AI和Ollama进行文档检索与HAZOP/LPG分析。不含私有文档或索引；其运行环境与API不能直接替代SAGA-PY。

### [SwiftFlowDispersion](https://github.com/lyullee/SwiftFlowDispersion)

采用 MIT 许可的研究软件，模拟障碍物周围随时间变化的三维氢气扩散。它结合诊断风场、有限体积输运及可选的低温源模型。

公开验证记录比较了七次 FFI 液氢试验及 210 个匹配样本。六个障碍物演示使用合成输入。现场与传感器性能须另行验证。v0.1.0a4 软件存档已在 Zenodo 注册。 [验证记录](https://github.com/lyullee/SwiftFlowDispersion/blob/v0.1.0a2/docs/VALIDATION.md) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25386937) 项目报告称，使用公开的 0.1.0a4 wheel，在 Windows x64 与 Python 3.12 环境中复现了全部六个合成障碍物案例。 [PyPI 0.1.0a4](https://pypi.org/project/swiftflow-dispersion/0.1.0a4/) · [CI](https://github.com/lyullee/SwiftFlowDispersion/actions/runs/50311406974) GitHub 研究预发行版 v0.1.0a4 公开了基于 BAM 简化双建筑布局的 96 个低温蒸气筛选模拟和 24 个与 OpenFOAM 参考模型的等温对比案例。项目报告 207 项回归测试通过。耦合低温 CFD 和现场报警性能超出此次比较范围。 [v0.1.0a4](https://github.com/lyullee/SwiftFlowDispersion/releases/tag/v0.1.0a4) · [BAM](https://github.com/lyullee/SwiftFlowDispersion/tree/v0.1.0a4/research/bam-screening) GitHub 研究预发行版 v0.1.0a5 新增稳态风场复用和设备暴露筛选。项目报告的 360 个 BAM 等温被动标量基准案例中，复用与直接计算所得的超阈值云团体积和受体超阈值持续时间一致。项目报告 210 项测试和 32 项子测试通过。 [v0.1.0a5](https://github.com/lyullee/SwiftFlowDispersion/releases/tag/v0.1.0a5) · [BAM 360](https://github.com/lyullee/SwiftFlowDispersion/tree/v0.1.0a5/research/bam-screening/facility-reuse)

### [plumeswift](https://github.com/lyullee/plumeswift)

用于地形和障碍物周围三维风场及拉格朗日气体泄漏扩散的模块化 Python 研究工具，可选择湍流、积分、边界和采集组件。参照 QES v2.3.1，提供实验性液氢平衡物性与浮力/阻力耦合。

- 原 QESx 更名为 PlumeSwift，已在 PyPI、GitHub 和 Zenodo 公开。Python 3.11+，模块/CLI 为 `plumeswift`。QES 衍生代码采用 GPL-3.0-only；glibc 衍生数值组件保留 LGPL-2.1-or-later 及上游、第三方声明。加速、热力学、GIS/GPU 和可视化为需兼容环境的可选项。
- 包含合成 LH₂ 示例及可选的离线三维浓度视图。FFI 流程从用户提供的官方报告中本地读取实测值；报告和实测传感器记录不随软件分发。
- [记录证据](https://github.com/lyullee/plumeswift/blob/main/docs/DEVELOPMENT.md)：七个 FFI 工况、210 个传感器的 Python 顺序/并行浓度及质量衡算一致。实测浓度 RMSE 为 1.9843 个百分点，实测均值达到或超过 4 vol% 的九个传感器仅捕获两个。本页未重跑计算。上游完整功能移植仍未完成，报告计时的输出工作量也不同。
- 研究版 0.1.0a5 新增可选的液氢射流、液池蒸发、高密度气云和实测风场流程，以及大气稳定度、围挡尾流和湿氨模块。FFI 默认配置仍为 `legacy`。在存档的 FFI 对比中，基于 210 个实测值的 MAE 分别为 0.709 vol%（默认）、0.547 vol%（仅计地面换热）和 0.706 vol%（启用全部三个试验项）。FLADIS 氨试验结果因工况而异，模型保留默认设置。现场告警及实时数字孪生应用需要另行验证。 [Release evidence](https://github.com/lyullee/plumeswift/blob/v0.1.0a5/docs/RELEASE_0.1.0a5.md) · [FLADIS](https://github.com/lyullee/plumeswift/blob/v0.1.0a5/docs/FLADIS_VALIDATION.md)

[PyPI 0.1.0a5](https://pypi.org/project/plumeswift/0.1.0a5/) · [GitHub 0.1.0a5](https://github.com/lyullee/plumeswift/releases/tag/v0.1.0a5) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24141108)

### [slabx](https://github.com/lyullee/slabx)

SLAB重气扩散模型的Python重实现，支持蒸发池、水平/上升射流、瞬时释放及羽流到烟团转换。可选液滴、地面传热和真实流体扩展与原版复现路径分离。记录了Fortran比较及论文中37个独立试验的38项终点评估记录；部分观测数据须另行获取。 [DOI](https://doi.org/10.1016/j.jlp.2026.106239)

### [slabx-lh2](https://github.com/lyullee/slabx-lh2)

在SLABx核心上增加液氢源项物理和适用性诊断，处理低温相变、地面相互作用、浮力路径及水三相点以下热物性。论文配置采用7个FFI试验的210条记录，需要独立研究流程和输入，并非210次独立实验。

### [degadisx](https://github.com/lyullee/degadisx)

保留EPA DEGADIS 2.1原有热力学和数值路径的Python实现。支持稳态/瞬态地面释放、加压射流、输入文件及SourceLedger交接。拒绝未解析液相比例，不包含DEGALI的液氢研究扩展。

### [degali](https://github.com/lyullee/degali)

基于DEGADIS兼容路径研究液氢闪蒸、浮力、空气凝结/冻结和地面作用。分开记录EPA/Fortran及PRESLHY、FFI/DNV评估中的峰值与时间平均结果。属于Alpha研究软件，3D/障碍物扩展具有闭合和收敛限制，不代表现场或监管资格。

### [lh2poolx](https://github.com/lyullee/lh2poolx)

计算指定时间窗内准稳态液氢池的蒸发源项。可输入释放量、压力和声明沉积比例，或观测池面范围；包括闪蒸、地面导热及临界热通量限制。不预测未知撞击范围、沉积比例或瞬态液体库存。

### [DynamicLH2PoolX](https://github.com/lyullee/DynamicLH2PoolX)

根据已到达水平面的DeclaredInflow历程计算轴对称液层铺展、蒸发、液体库存和质量守恒。有限Stage C范围内记录了守恒/网格检查及JUEL/HSE比较。不涵盖射流撞击、坡面、障碍物或大气扩散，也未声称复现HSE完整胀缩轨迹。

### [pifira](https://github.com/lyullee/pifira)

根据LPG储罐升压与壁温反演热输入、有效火焰接触面积和热通量。另提供液氢正仲氢热力学、组分筛查、文献动力学和HEOS喷嘴工具。列明验证原始出处与比较限制，不再分发实验数据。

### [lh2-psv-tno-risk](https://github.com/lyullee/lh2-psv-tno-risk)

连接液氢储罐自增压、PSV开闭与排放、闪蒸/出口热状态及TNO火灾和扩散指标的研究档案。提供结果读取、条件风险面积、路径分类和图形重建。不是完整上游储罐/TNO求解器或经认证的PSV设计工具。

### [materials-corrosion-toolkit](https://github.com/lyullee/materials-corrosion-toolkit)

面向材料、腐蚀、电化学、扩散、结构完整性、制造/焊接与检测的独立 Python 模块，使用严格的输入、单位、证据及结果状态契约。

- Python 3.11+，原创代码 MIT，导入名 `matintegrity`；源码元数据为研究 Alpha 0.1.0a1。[PyPI 0.1.0a1](https://pypi.org/project/materials-corrosion-toolkit/0.1.0a1/)、[GitHub 发行版](https://github.com/lyullee/materials-corrosion-toolkit/releases/tag/v0.1.0a1)和[Zenodo 存档](https://doi.org/10.5281/zenodo.23899598)现已公开；已核查注册表可用性及 DOI 元数据。可选科学计算、物性提供程序及外部数据需另行安装并确认权利。
- [记录限制](https://github.com/lyullee/materials-corrosion-toolkit/blob/main/docs/RELEASE_STATUS_KO.md)：757 个注册 API 包括数据和工作流工具，核心计算分为 63 组；审计对象中 230/232 个核心 API 完成计算，2 个等待外部证据。已安装 wheel 数值检查报告 59 项通过，但仍有 885 项 Ruff 问题及 1 项完整示例覆盖检查未解决。计数存在重叠，不是独立物理验证数量。不宣称自动设计批准、从确定性损伤推导故障概率或现场适用性认定；本页未重跑检查。

### [hydrogen-local-energetics](https://github.com/lyullee/hydrogen-local-energetics)

局域氢能量学与晶格控制迁移率的复现档案。包含32对Quantum ESPRESSO输入输出、MACE-OMat-0/CHGNet数组、分析、赝势及校验和。无需外部模型权重即可重绘图形，但专用CHGNet NEB生成脚本未保存。

### [qsafety-qae](https://github.com/lyullee/qsafety-qae)

对有限混合安全/可靠性概率比较精确加权计算、Monte Carlo和理想最大似然QAE。提供NumPy核心、CSV/CLI、Qiskit/Grover/Aer验证和可选IBM运行。相同预言机查询预算下的理想结果不代表硬件量子优势。 [DOI](https://doi.org/10.1016/j.jlp.2026.106263)

### [psa-qae-resource-audit](https://github.com/lyullee/psa-qae-resource-audit)

将压力一致的氢PSA/膜分离与再生储备连接到概率事件和量子资源审计。包含公开留出实验、积分器/DWSIM交叉检查及10位算术预言机资源。IBM七量子位的两位缩减事件覆盖64个基态输入，并非相干QAE或完整算术电路；最终集成装置实验仍待开展。

### [nbcp-magnetocaloric-quantum-spectral-flow](https://github.com/lyullee/nbcp-magnetocaloric-quantum-spectral-flow)

研究Na₂BaCo(PO₄)₂的相互作用、样品形状和模型不确定性对亚开尔文制冷决策的影响。结合公开数据、N=12/N=18有限簇及Python/Octave检查，再测试量子谱流方法。IBM六量子位测试通过熵修正符号判定，但未通过定量幅值判定，不声称体相解或量子优势。

## 联系与研究使用

**主要邮箱: [lyullee@gmail.com](mailto:lyullee@gmail.com)** · 备用邮箱: [lyullee@kgs.or.kr](mailto:lyullee@kgs.or.kr) · [Google Scholar](https://scholar.google.com/citations?user=WZn0QQwAAAAJ)

欢迎就科研合作、氢安全建模和科学软件联系我。使用前请查阅各仓库的许可证、引用信息/DOI、数据政策与验证范围。本简介不对安全相关结果作独立认证。
