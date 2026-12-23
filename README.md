# Ugwiyeon Lee (Lyul Lee)

### Chemical Engineering Software Developer

**Connecting hydrogen safety, physical models, and reproducible scientific software.**

[English](README.md) · [Korean](docs/i18n/README.ko.md) · [简体中文](docs/i18n/README.zh-CN.md) · [日本語](docs/i18n/README.ja.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Español](docs/i18n/README.es.md) · [हिन्दी](docs/i18n/README.hi.md)

[Research website](https://lyullee.github.io/) · [GitHub](https://github.com/lyullee) · [Google Scholar](https://scholar.google.com/citations?user=WZn0QQwAAAAJ) · [Primary email](mailto:lyullee@gmail.com) · [Secondary email](mailto:lyullee@kgs.or.kr)

<!-- readme-navigation:start -->
**On this page**

[About me](#about-me)
[Project guide](#project-guide) · [New public applications](#new-public-applications)
[How the projects connect](#how-the-projects-connect) · [Tools and research practice](#tools-and-research-practice)
[Contact and research use](#contact-and-research-use)
[Journal publications](#journal-publications)
<!-- readme-navigation:end -->

## About me

I am **Ugwiyeon Lee (Lyul Lee)**, affiliated with **Korea Gas Safety Corporation** and **Chungbuk National University** in the Republic of Korea. I develop scientific software at the intersection of chemical engineering, process safety, and computational research. My work turns physical models and research evidence into tools whose assumptions, inputs, and limitations can be inspected.

My public portfolio spans several scales: dynamic hydrogen-refuelling equipment, liquid-hydrogen networks and PSA/VPSA separation; ammonia supply-system screening; process-signal monitoring, human reliability and risk-based inspection; biomethane techno-economic and partial environmental analysis; release, pool, dispersion, and fire analysis; document-grounded safety assistants; atomistic hydrogen energetics; and quantum-computing methods for probability estimation and cryogenic-materials research. I connect these areas through explicit model contracts and reproducibility records rather than treating a calculated number as a complete engineering conclusion.

I focus on **traceable scientific computing**: mass and energy accounting, numerical convergence, comparison with reference implementations, independent experimental checks, and versioned data provenance. I distinguish software verification from physical validation, historical model reproduction from new extensions, and simulator results from real-device measurements. Where the evidence is incomplete, I aim to make that boundary visible.

## Journal publications

<!-- publications:start -->
**16 journal articles** identified by author name and affiliation. Ranked by verified 2025 Journal Impact Factor (JIF), descending. The Journal of Molecular Liquids has no verified 2025 JIF, so its 2024 value is shown separately. Journals without a verified JIF follow, with papers in reverse issue-date order within each group.

### [CO2 absorption mechanism in aqueous ternary solutions of alkanolamines: Experimental and thermodynamic modeling approaches](https://doi.org/10.1016/j.cej.2021.132044)

Seung-Mo Kim, Kyung-Min Kim, Bong-Keun Choi, Ji-Hun Mun, Beom-Ju Shin, **Ugwiyeon Lee**, Chae-Ho Shin, Jungkyu Choi, Byoung-Moo Min, Ung Lee, Jong-Ho Moon · Co-author · Chemical Engineering Journal, 428, 132044 (2022) · SCIE · [2025 JIF 12.5](https://lib.nbt.edu.cn/subject/indexed/paper_print.php?sid=13830&son=if&whatdb=scie)

### [Selecting classical and quantum estimators for rare events in hydrogen process safety risk assessment](https://doi.org/10.1016/j.jlp.2026.106263)

**Ugwiyeon Lee**, Seong-Yun Bae, Hakrae Kim, Jungsu Lee, Jinseo Kim · First author · SCIE · Journal of Loss Prevention in the Process Industries, 106, 106263 (2027) · [2025 JIF 4.8](https://www.sciencedirect.com/science/journal/09504230)

Compares classical and quantum rare-event estimators using LPG, HyRAM+ and HELPR examples. The study examines estimator selection at matched precision and implementation cost, and reports limitations of ideal-query comparisons and physical population estimation. The paper reports about a 21-fold reduction in estimated variance with HELPR importance sampling. Actual population-estimation accuracy and end-to-end cost remain unverified.

Related software · [qsafety-qae](https://github.com/lyullee/qsafety-qae)

### [Verification of slabx against SLAB and conditional evaluation of the dense-gas dispersion model for LNG pool releases](https://doi.org/10.1016/j.jlp.2026.106239)

**Ugwiyeon Lee**, HakRae Kim, Jeongseok Oh, Jin-Han Lee · First author · SCIE · Journal of Loss Prevention in the Process Industries, 105 (Part 2), 106239 (2027) · [2025 JIF 4.8](https://www.sciencedirect.com/science/journal/09504230)

Five manual cases and 108 randomized inputs were checked against the original SLAB implementation. For ten LNG pool trials, the primary LFL-distance evaluation yielded FAC2 0.90 under the baseline source assumptions. The article documents transition and applicability limits.

Software · [slabx](https://github.com/lyullee/slabx) · [v1.0.6 archive](https://doi.org/10.5281/zenodo.22054073)

### [Evaluating ionic behavior of bicarbonate and carbamate species in blended Diisopropanolamine/2-amino-2-methyl propanol aqueous solutions using CO2 solubility experimental data and electrolyte activity coefficient models](https://doi.org/10.1016/j.molliq.2024.124348)

**Ugwiyeon Lee**, Ji-Hun Mun, Jin-Young Cha, Sijan Devkota, Beom-Ju Shin, Sung Jong Jo, Kyungjae Tak, Ung Lee, Tae-Hyun Bae, Shaukat Ali Mazari, Jong-Ho Moon · Co-first author · Journal of Molecular Liquids, 398, 124348 (2024) · [2024 JIF 5.2](https://www.iit.comillas.edu/publicacion/info_revista/en/789/Journal_of_Molecular_Liquids) · 2025 JIF unavailable

### [Analog Gauge Digitization for Monitoring Medical Liquid Oxygen Storage Tanks: Algorithm Development and Performance Evaluation](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003294830)

GeunYeong Kim, JiYun Kim, **Ugwiyeon Lee**, HakRae Kim · Co-author · KCI · Journal of the Korean Institute of Gas, 29(4), 53–68 (2025) · DOI 10.7842/kigas.2025.29.4.53

### [Development of Gas Cylinder and Charging Workers Risk Recognition System in Thermal Image Based on AI YOLO](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003294831)

JiYun Kim, GeunYoung Kim, HakRae Kim, **Ugwiyeon Lee** · Corresponding author · KCI · Journal of the Korean Institute of Gas, 29(4), 69–82 (2025) · DOI 10.7842/kigas.2025.29.4.69

### [A Study on the Application Direction of YOLO-Based Object Recognition Technology for Gas Facility Detection and Condition Classification](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003216991)

Minsu Choi, Donghee Han, JaeWoong Lee, HakRae Kim, **Ugwiyeon Lee** · Corresponding author · KCI · Journal of the Korean Institute of Gas, 29(2), 43–50 (2025) · DOI 10.7842/kigas.2025.29.2.43

### [Development and Validation of a User-Friendly Displacement Stress Analysis Model for City Gas Pipelines Based on KGS FS551 and ASME B31.3](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003194304)

Donghee Han, Minsu Choi, JaeWoong Lee, **Ugwiyeon Lee**, HakRae Kim · Co-author · KCI · Journal of the Korean Institute of Gas, 29(1), 89–100 (2025) · DOI 10.7842/kigas.2025.29.1.89

### [Study on Real-time Monitoring and Risk Prediction Model for Cryogenic Storage Tanks](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003194303)

HakRae Kim, SeokJun Kim, JaeWoong Lee, MinSu Choi, DongHee Han, **Ugwiyeon Lee** · Corresponding author · KCI · Journal of the Korean Institute of Gas, 29(1), 74–88 (2025) · DOI 10.7842/kigas.2025.29.1.74

### [Development of Algorithm for Vibration Analysis Automation of Rotating Equipments Based on ISO 20816](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003100844)

JaeWoong Lee, **Ugwiyeon Lee**, Jeongseok Oh · Corresponding author · KCI · Journal of the Korean Institute of Gas, 28(2), 93–104 (2024) · DOI 10.7842/kigas.2024.28.2.93

### [Smart Home Safety Platform Program for City Gas Leakage](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002551702)

HyunMin Ji, **Ugwiyeon Lee**, Jung-Suk Oh · Co-author · KCI · Journal of the Korean Institute of Gas, 23(6), 97–102 (2019) · DOI 10.7842/kigas.2019.23.6.97

### [A Development of Consequence Analysis System for Combustible Materials Release Events Based on HTML5 Web](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002551696)

**Ugwiyeon Lee**, HyunMin Ji, Jung-Suk Oh, Wan-Su Cho · First author · KCI · Journal of the Korean Institute of Gas, 23(6), 39–60 (2019) · DOI 10.7842/kigas.2019.23.6.39

### [Deep Learning(CNN) based Worker Detection on Infrared Radiation Image Analysis](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002429860)

Wonsik Oh, **Ugwiyeon Lee**, Jung-Suk Oh · Corresponding author · KCI · Journal of the Korean Institute of Gas, 22(6), 8–15 (2018) · DOI 10.7842/kigas.2018.22.6.8

### [Development of Performance Test Procedure for the Excess Flow Valve for Buried Piping for the Domestic LPG Mass Supply System](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002429861)

Chanyeong Jang, **Ugwiyeon Lee**, Jin-Han Lee · Co-author · KCI · Journal of the Korean Institute of Gas, 22(6), 16–27 (2018) · DOI 10.7842/kigas.2018.22.6.16

### [Excess Flow Valves for Underground Gas Pipeline and their Performance Testing Equipment Development](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002382389)

**Ugwiyeon Lee**, Yukyung Joo, Jin-Han Lee · First and corresponding author · KCI · Journal of the Korean Institute of Gas, 22(4), 74–81 (2018) · DOI 10.7842/kigas.2018.22.4.74

### [A Study on Natural Gas Dispersion Modeling for Gas Safety Platform Development](https://doi.org/10.14257/ijca.2017.10.12.14)

**Ugwiyeon Lee**, Jeong Seok Oh · First author · International Journal of Control and Automation, 10(12), 147–164 (2017) · 2025 JIF unverified
<!-- publications:end -->

## Project guide

This profile covers **41 research/software projects**, grouped by purpose. Together with the profile and website repositories, the account has 43 public repositories at the review date. Project descriptions follow their public documentation; their validation results have not been independently rerun for this profile update.

| Area | Projects |
| --- | --- |
| Process simulation and risk integration | monitoring-diagnostics-toolkit · plantdesign-toolkit · rotorvibe · pipeline-safety-toolkit · h2physics · hydrogen-station-sim · lh2dt_models · prism · prism-dynasense · psa-dyna · process-monitoring-toolkit · process-risk-consequence-toolkit · lh2-process-simulator · pha-core-public · piping-core · piping-core-h2 · pressure-vessel-core |
| Safety knowledge systems | saga-py · saga-sts |
| Release sources and dispersion | SwiftFlowDispersion · plumeswift · slabx · slabx-lh2 · degadisx · degali · lh2poolx · DynamicLH2PoolX |
| Fire and storage-tank analysis | pifira · lh2-psv-tno-risk · lpg-fire-simulator |
| Ammonia supply-system screening | ammonia-supply-risk · ammonia-safety-portfolios |
| Human reliability and risk-based inspection | human-reliability-toolkit · api581-risk-analysis |
| Bioenergy and sustainability | adm1-tea-lca |
| Materials and quantum methods | hydrogen-mlip-md · materials-corrosion-toolkit · hydrogen-local-energetics · qsafety-qae · psa-qae-resource-audit · nbcp-magnetocaloric-quantum-spectral-flow |

## New public applications

### [pressure-vessel-core](https://github.com/lyullee/pressure-vessel-core)

MIT-licensed Python library for 37 selected calculations and evidence checks tied to ASME BPVC Section VIII, Division 1 (2017). Material data, chart readings and test criteria are supplied by the caller.

The v0.1.0 GitHub wheel passed seven synthetic tests and both README examples in the upstream release checks on Python 3.12 and 3.14. Direct comparisons with the 2017 external-pressure charts and specimen-level UG-84 reports remain outside that verification. [v0.1.0](https://github.com/lyullee/pressure-vessel-core/releases/tag/v0.1.0) Version 0.1.0 is also available on PyPI, with a versioned source archive on Zenodo. [PyPI 0.1.0](https://pypi.org/project/pressure-vessel-core/0.1.0/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24891668)

### [piping-core-h2](https://github.com/lyullee/piping-core-h2)

MIT-licensed Python 3.12+ library for standalone hydrogen piping pressure, stress and thermal calculations. The optional extractor and catalog workflows for ASME B31.12-2014 require separately supplied authorized reference data.

The Windows CPython 3.12 release record reports 10 standalone tests per installation path, 1,099 catalog links, 21 SQLite execution round trips and 136 regenerated outputs. These checks cover the software and reproduction workflow. Project engineering approval was outside scope. The rc3 candidate is available on GitHub and archived on Zenodo. The core and optional extractor are also available on PyPI as release candidates. [piping-core-h2](https://pypi.org/project/piping-core-h2/0.1.0rc3/) · [piping-core-h2-extract](https://pypi.org/project/piping-core-h2-extract/0.1.0rc3/) · [GitHub v0.1.0rc3](https://github.com/lyullee/piping-core-h2/releases/tag/v0.1.0rc3) · [VERIFICATION.json](https://github.com/lyullee/piping-core-h2/releases/download/v0.1.0rc3/VERIFICATION.json) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24912200)

### [piping-core](https://github.com/lyullee/piping-core)

PipingCore 0.2.0 is an MIT-licensed, headless Python 3.12+ engine for piping engineering research. The standard-library core exposes calculation/evidence modules, typed operation contracts, exact arithmetic and stored execution provenance through the `piping_core` API. Pressure design, materials, flexibility, fabrication, examination and testing modules register 4,842 selectors; this is a software inventory, not 4,842 independently qualified engineering applications.

- [PyPI core 0.2.0](https://pypi.org/project/piping-core/0.2.0/) and [release wheels/source](https://github.com/lyullee/piping-core/releases/tag/v0.2.0) are public. The optional PDF text indexer is a separate wheel; its output is not a compatible engineering catalog. Standards, reference tables and databases are excluded. Data-dependent operations require explicitly supplied, compatible catalogs and 33 edition-pinned reference keys; many source checks target B31.3-2008. A new PDF alone does not supply that provider.
- [Publication report](https://github.com/lyullee/piping-core/blob/main/PUBLICATION_REPORT.json): upstream reports 19 core and two extractor tests, synthetic calculations, missing-data/profile-isolation checks and selected private output comparisons. Those private datasets are not public benchmarks; the complete historical engineering-verification corpus was not rerun. This profile reviewed public code, test definitions and publication records without rerunning research calculations. Software checks and content screening do not establish ASME certification, complete standards compliance or field suitability.

### [lh2-process-simulator](https://github.com/lyullee/lh2-process-simulator)

Korean browser component editor and reusable LH₂ equipment physics APIs with graph checks, unit handling, trends, CSV export and design saving. Synthetic storage, imposed inflow and imposed outflow examples use a homogeneous tank mass/energy balance.

Public tests inspect mass/energy residuals, graph contracts and changed inputs. Arbitrary networks require additional solving logic. Source-only publication with all rights reserved and no general open-source reuse licence. Windows frozen-build qualification was blocked by a SciPy module policy. Private facility scenarios and their validation remain outside this edition. [Scope and checks](https://github.com/lyullee/lh2-process-simulator/blob/main/README.md)

### [lpg-fire-simulator](https://github.com/lyullee/lpg-fire-simulator)

Korean browser and desktop interfaces plus CLI for LPG tank pressure, temperature, inventory and relief-valve comparison under fire exposure. Fixed-composition saturation properties, uniform equilibrium and valve opening/reseating hysteresis define the calculation scope.

Synthetic tank/valve inputs and a public application test exercise calculation and downloads. Wall-strength failure and BLEVE-prevention qualification require further methods. Public source retains all rights reserved. Manufacturer drawings, private reports and historical accuracy results are excluded. [Scope and checks](https://github.com/lyullee/lpg-fire-simulator/blob/main/README.md)

### [pha-core-public](https://github.com/lyullee/pha-core-public)

Local equipment-data workbench for static FTA, LOPA and restricted low-demand SIL calculations, with Python CLI, SQLite and a Korean browser interface. ROBDD handles shared events and LOPA checks duplicate protection credit. PRISM integration is optional.

Public tests cover reference calculations, dependency/eligibility checks, APIs and storage. PRISM tests skip without the separate checkout. Numerical SIL bands require lifecycle review. Synthetic examples, source-visible all-rights-reserved publication and separately licensed dependencies define reuse and evidence limits. [Scope and checks](https://github.com/lyullee/pha-core-public/blob/main/README.md)

### [hydrogen-mlip-md](https://github.com/lyullee/hydrogen-mlip-md)

Hydrogen Lab 0.1.1 combines ASE with MACE or CHGNet for local hydrogen diffusion, defect trapping, NEB migration barriers and constrained tensile response in Fe/steels. Korean browser and CLI share execution records and checkpoint hashes.

MIT original code with separately licensed model weights. Upstream reports 22 tests passed in WSL/Python 3.12 on 2026-11-24 using analytical/synthetic fixtures. CHGNet CPU execution checks include a short MD run with diffusion withheld and a trapping run. Quantitative material accuracy, MACE/GPU operation and convergence need further validation. Windows SciPy import was blocked on the publishing PC. [Scope and checks](https://github.com/lyullee/hydrogen-mlip-md/blob/main/docs/VALIDATION.md)

## Process simulation and risk integration

### [monitoring-diagnostics-toolkit](https://github.com/lyullee/monitoring-diagnostics-toolkit)

Equipment-specific Python monitoring from explicit SI temperature, pressure, flow, inventory and position sensors. Mass/heat balances, resistance, membrane permeability, normal-performance residuals and causal alarms return validity, decision reasons and provenance. Eleven CLI diagnostic kinds complement additional Python APIs and optional pinned project adapters.

- Python 3.11+, NumPy core, import `equipment_diagnostics`, MIT original code; research Alpha 0.17.1 is available as source and a Zenodo archive. [PyPI 0.17.1](https://pypi.org/project/monitoring-diagnostics-toolkit/0.17.1/) and the [GitHub release](https://github.com/lyullee/monitoring-diagnostics-toolkit/releases/tag/v0.17.1) are now public; upstream records a fresh installed-package smoke check without new measured fault validation. Raw data, external engines and fitted corpus profiles are separate.
- [Evidence and limits](https://github.com/lyullee/monitoring-diagnostics-toolkit/blob/main/README.md#evidence-and-current-applicability): 286 software/physics tests and seven scoped object integrations are reported upstream, not rerun here. An alarm is neither fault probability nor confirmed root cause. Reused heat-pump gains depend on a 0.3 K between-session difference; synthetic ±0.3 K normal offsets caused 99.28% alarms. Fault specificity, independent equipment transfer and several modules’ measured fault truth remain unresolved; no universal accuracy or certified safety operation is claimed.

[Zenodo 0.17.1](https://doi.org/10.5281/zenodo.23993237)

### [plantdesign-toolkit](https://github.com/lyullee/plantdesign-toolkit)

Research-alpha process plant design, equipment screening, economic assessment and environmental accounting through 67 explicit calculation methods. Python SDK, CLI and local JSON HTTP APIs support SQLite histories, calculation graphs, scenarios and reuse; DWSIM is a separately installed optional engine.

- Python 3.11+, import `plantdesign`, GPL-3.0-only with required DWSIM-derived model notices. Version 0.11.0 is public; ordinary calculators require no third-party runtime dependency.
- [Recorded verification](https://github.com/lyullee/plantdesign-toolkit/blob/main/docs/VERIFICATION.md) reports 364 tests on Windows/Ubuntu Python 3.11/3.12 and installed-package checks across all 67 methods. These were not rerun here. The 44 organizing families are not additional calculators. Prices, coefficients and factors in examples are assumed inputs; source-qualified project data, detailed physical design and complete environmental boundaries remain necessary. No design approval, full LCA, permitting or investment/site qualification is established.

[PyPI 0.11.0](https://pypi.org/project/plantdesign-toolkit/0.11.0/) · [GitHub](https://github.com/lyullee/plantdesign-toolkit/releases/tag/v0.11.0) · [Zenodo DOI](https://doi.org/10.5281/zenodo.23954849)

### [rotorvibe](https://github.com/lyullee/rotorvibe)

Composable Python vibration analysis for rotating machinery: calibrated waveform blocks, FFT/PSD and envelope spectra, bearing-frequency markers, scoped normal references and inspectable fault candidates. NumPy APIs accept replaceable providers, stages and sinks; the local dashboard is optional.

- Python 3.11+, MIT original code; Alpha 0.1.0a5 is publicly available. Raw data and trained rig-specific profiles are acquired separately; standards limits must be supplied by the caller.
- [Evidence and limits](https://github.com/lyullee/rotorvibe/blob/main/README.md#evidence-retain-the-failures): the 99.82% result was fault-only on the same apparatus/bearing/severities, with no new healthy test. New-bearing and independent-rig transfer failed; the strict API held all 580 new windows. This does not establish a zero false-alarm rate, field diagnosis, remaining-life prediction or automatic shutdown authority. Public software checks are distinct from the historical private 547-check count and were not rerun here.

[PyPI 0.1.0a5](https://pypi.org/project/rotorvibe/0.1.0a5/) · [GitHub](https://github.com/lyullee/rotorvibe/releases/tag/v0.1.0a5) · [Zenodo 0.1.0a5](https://doi.org/10.5281/zenodo.23941252)
- **0.1.0a5 update:** stricter profile/numeric/decision contracts, acquisition quality and scoped normal calibration, measured-speed angle experiments, bounded queues, detached stage/sink results, an optional pinned process-monitoring bridge, hashed profiles, power-conserving PSD history and reviewed caller rules. Life estimation now requires explicit experimental opt-in. Upstream reports 224 selected installed-wheel tests; no new measured classification or field-life qualification follows. A 48 kHz/four-channel burst still missed its 250 ms latency budget 17 times. See the [release record](https://github.com/lyullee/rotorvibe/blob/main/docs/RELEASE_0_1_0a5.md).

### [pipeline-safety-toolkit](https://github.com/lyullee/pipeline-safety-toolkit)

Composable pipeline engineering research tools for flow, thermodynamics, structural response, damage, metrology and risk exchange, with explicit units, clocks, provenance and replaceable providers.

- Python 3.12+, MIT original code, import `pipeline_integrity`. [PyPI 0.1.0a1](https://pypi.org/project/pipeline-safety-toolkit/0.1.0a1/) and [Zenodo archive](https://doi.org/10.5281/zenodo.23899127) are public; external engines/data retain separate requirements. The catalog maps 223 methods to 304 APIs, not 304 independently validated solvers.
- [Recorded evidence](https://github.com/lyullee/pipeline-safety-toolkit/blob/main/research/public_validation_status.json): bounded independent physical profiles cover 198/223 methods; 25 remain pending and four empirical acceptance failures remain. The portable installed-wheel subset reports 276 passes. Full-style lint findings remain unresolved. These upstream checks were not rerun here and do not establish field safety or standards certification.

### [h2physics](https://github.com/lyullee/h2physics)

Composable Python research models for hydrogen production, storage, transfer and safety, with replaceable calculation objects and explicit physical-state and time-series contracts.

- **Capabilities:** thermodynamics, equipment and finite transfer, hydride/adsorption storage, electrochemistry and separation, material permeation/diffusion, release histories, and facility/safety interfaces. Optional adapters connect specialist engines such as CoolProp, Cantera, LH2DT, PSA-Dyna and HyRAM+; native dependencies and their licences must be acquired separately.
- **Architecture and use:** ordinary Python objects, functions and arrays let researchers replace parameters and providers without a web service. SI units, material/phase identity, energy references and aligned clocks are explicit; provider failures do not silently substitute different physics. The catalog has 82 entries and verification campaigns cover 78 scoped topic families, neither a count of independent equations nor proof of complete qualification.
- **Recorded evidence:** selected input, formula, boundary, regression and connection campaigns are documented. Four conditional measured-data holdouts cover effective permeance, normalized hydride reaction curves, PEM polarization voltage and fixed-coefficient nozzle flow. They use different metrics and cannot form one accuracy score; the nozzle comparison reports about 29.8% mean absolute relative error. Full physical qualification remains unestablished, with rejection-only and blocked native connections retained explicitly. These calculations were not rerun for this portfolio.
- **Release and reuse:** [0.2.0 Alpha](https://github.com/lyullee/h2physics/releases/tag/v0.2.0) is published on GitHub with wheel/source assets; [PyPI 0.2.0](https://pypi.org/project/h2physics/0.2.0/) and the [Zenodo DOI](https://doi.org/10.5281/zenodo.23889027) software archive are now public. Registry publication and DOI metadata were checked; installation smoke tests are reported upstream and were not rerun for this profile. Python 3.12+ and Apache-2.0 original code; external observations, engines and reference documents retain separate terms and are excluded from the distributions. See the [quickstart](https://github.com/lyullee/h2physics/blob/main/docs/QUICKSTART.md), [comparison report](https://github.com/lyullee/h2physics/blob/main/docs/PHYSICAL_VALIDATION_CAMPAIGN.md) and [publication status](https://github.com/lyullee/h2physics/blob/main/docs/PUBLICATION_STATUS.md).

- **Published extensions:** [0.2.0 extensions](https://github.com/lyullee/h2physics/blob/main/docs/ENHANCEMENTS_20261102.md) add indoor accumulation and conditional ignition-delay peaks, FA/DDT screening, mechanical expansion and weak-wave loads, linear structural response, thermal cycles/exergy, solid redox equilibrium, electrode metrics and a coupled passive autocatalytic recombiner (PAR). These are included in the published 0.2.0 release; optional providers remain separately required. Upstream reports 139 distinct focused checks completed across runtime profiles, including installed-wheel checks; a separate broader replay retains 61 environment/artifact failures. These are scoped software checks, not new experimental or facility qualification, and were not rerun here.

### [hydrogen-station-sim](https://github.com/lyullee/hydrogen-station-sim)

A physics-based hydrogen-refuelling-station digital-twin prototype that connects equipment dynamics, fueling, faults, safety logic, and monitoring.

- **Capabilities:** storage mass, energy and wall-temperature dynamics; a three-stage compressor with intercooling; three-bank cascade dispatch; valves, precooling and hose inventory; normal control and independent safety logic.
- **Interface and integration:** FastAPI simulation jobs, 3D monitoring, trends and incident exercises; outputs for 82 HAZOP sensor tags; SAGA-PY explanation APIs and a HyRAM+ consequence bridge.
- **Evidence boundary:** component and public-data evaluations are documented separately. Gas-detector tags include virtual zone proxies. This is a modelling and training prototype, not a certified physical controller or a claim of full-loop field validation.

Version 0.1.3 bundles the web monitor and remote controls in the Python package and updates simulated fire suppression, spray visualization, vent metering, recovery after repair, and 3D display reset. GitHub records a passing run of the focused software checks. [GitHub 0.1.3](https://github.com/lyullee/hydrogen-station-sim/releases/tag/v0.1.3) · [PyPI 0.1.3](https://pypi.org/project/hydrogen-station-sim/0.1.3/)

### [lh2dt_models](https://github.com/lyullee/lh2dt_models)

Composable, first-principles liquid-hydrogen equipment and process-network models for Python. Explicit thermodynamic states and mass/energy flows let researchers connect replaceable components into steady or dynamic networks.

- **Capabilities:** storage tanks, cryogenic heat transfer, valves, pipes, vaporizers, reliquefiers, pumps, compressors, vent stacks and instrumentation.
- **Architecture:** property packages, two-port components, links, networks and a sensor/HART observation layer; public-reference benchmarks, observation-loading and blind-validation documentation.
- **Use:** engineering studies, digital-twin prototyping and model-in-the-loop work. The distribution is `lh2dt_models`, with `lh2dt` and `lh2dt_models` import namespaces. Validation remains specific to each component and benchmark.
- Tagged source v0.2.1 includes opt-in layered tank integration with mass and energy checks, wall heat-transfer options, and fixes for CoolProp 8.1 saturation endpoints and radial-axial volume closure. Upstream CI passed. The layered comparison uses synthetic inputs; pressure prediction accuracy requires separate evaluation against held-out observations. Version 0.2.1 is available on PyPI and as a GitHub release. The Zenodo DOI identifies the archived source for this version. [PyPI 0.2.1](https://pypi.org/project/lh2dt-models/0.2.1/) · [GitHub v0.2.1](https://github.com/lyullee/lh2dt_models/releases/tag/v0.2.1) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24864771) [Source changes](https://github.com/lyullee/lh2dt_models/blob/v0.2.1/CHANGELOG.md) · [CI](https://github.com/lyullee/lh2dt_models/actions/runs/47498092995)

### [prism](https://github.com/lyullee/prism)

**Process Risk Integration and Scenario Modeling** connects process state, HAZOP deviations, literature-based initiating frequencies, equipment release histories, dispersion and conditional facility-risk views.

- **Capabilities:** scenario orchestration and a traceable ledger for operating mode, input origin, frequency evidence, release history, weather, ignition, population, protection and consequence output.
- **Architecture:** process and consequence models remain independent providers. Measured and predicted states are distinguished; missing accident-source information is not silently inferred from normal operating flow.
- **Use and limits:** the `prism-risk` package provides the `prism` CLI, standard-mode templates and public LH₂ backend documentation. A completed calculation chain is not proof of a complete facility QRA or regulatory certification.

### [prism-dynasense](https://github.com/lyullee/prism-dynasense)

A local research application for time-dependent hydrogen-release and thermal-exposure screening, using PRISM dose/probit functions and direct-model Sobol sensitivity analysis.

- **Calculation:** pressurized gas release, delayed ignition, upstream isolation, residual downstream release, and point-source radiation within a declared assessment horizon.
- **Outputs:** an offline dashboard, time histories, raw sensitivity samples, convergence diagnostics, input/dependency hashes, and PNG/SVG figures.
- **Boundary:** one supported substance and scenario in v0.1.0. Conditional harm probabilities and sensitivity indices do not establish annual facility risk or experimental validation. The exported dashboard displays results; inputs are changed through JSON and the CLI.

### [psa-dyna](https://github.com/lyullee/psa-dyna)

**PSA-Dyna** is a physics-based, one-dimensional, non-isothermal, multicomponent PSA/VPSA model. It resolves adsorption fronts, pressure equalisation, thermal waves and valve switching, then prepares cycle-average process streams only when the applicable numerical and evidence gates permit release.

- **Physics and numerics:** finite-volume packed beds, Ergun pressure-flow closure, competitive dual-site Langmuir equilibrium and LDF kinetics, gas/solid/wall energy balances, compressible valves, and optional Peng–Robinson properties. Multiple beds and cycle schedules, stiff integration, sparse Jacobian structure and checkpoint/restart support numerical research.
- **Evidence:** the [public validation summary](https://github.com/lyullee/psa-dyna/blob/main/validation/validation_summary.json) reports that the Wang single-bed breakthrough figure comparison passes the declared composition, temperature, mesh, time-step and conservation gates. This does not validate cyclic four-bed VPSA or an industrial PSA design; the S-015 candidate remains a numerical design screen, and the Boer biogas cycle track remains blocked by apparatus-response identification.
- **Process integration:** a guarded DWSIM contract carries cycle-average `FEED`, `PRODUCT` and `TAIL` streams with thermodynamic state, enthalpy and provenance. The interface is implemented, but automatic DWSIM release and industrial-design qualification remain closed. A single completed cycle is not cyclic steady state.
- **Research continuity:** the [research handoff](https://github.com/lyullee/psa-dyna/blob/main/docs/research-handoff.md), machine-readable research state and S-015 applicability supplement distinguish completed work, failed approaches and open validation/design gates.
- **Relationship:** a reusable dynamic separation model, distinct from the `psa-qae-resource-audit` archive of a particular engineering probability event and hardware probe. See the [physics](https://github.com/lyullee/psa-dyna/blob/main/docs/physics.md), [validation](https://github.com/lyullee/psa-dyna/blob/main/docs/validation.md) and [DWSIM bridge](https://github.com/lyullee/psa-dyna/blob/main/docs/dwsim-bridge.md) documentation.

### [process-monitoring-toolkit](https://github.com/lyullee/process-monitoring-toolkit)

A composable Python research framework for turning process signals into anomaly scores, fault evidence and monitoring events. It separates signal quality, statistical novelty, known-fault classification and physical explanation.

- **Capabilities:** rules, statistical and subspace methods, classical machine learning, temporal/graph/neural models and CoolProp residuals share an explicit signal contract. Causal windows, independent threshold calibration, validity masks and elapsed-time alarm policies preserve the meaning of an output.
- **Evidence:** the release documents 72 named configurations, six official UCI archives, 117 passing local tests and 31 exploratory benchmark runs. Configurations are not 72 independently invented algorithms, and dataset-specific scores are not a universal detector ranking. See the [benchmark results](https://github.com/lyullee/process-monitoring-toolkit/blob/main/docs/BENCHMARK_RESULTS.md).
- **Integration and limits:** adapters cover station, LH2DT, PRISM, SAGA and PSA boundaries, with actual object checks and pinned schemas distinguished from live-service tests. Invalid observations are not healthy operation; an anomaly is not a proven root cause or a calibrated accident frequency. [Integration evidence](https://github.com/lyullee/process-monitoring-toolkit/blob/main/docs/INTEGRATION.md) records scope and known mismatches.

### [process-risk-consequence-toolkit](https://github.com/lyullee/process-risk-consequence-toolkit)

An independent, typed consequence-screening and dense-gas research toolkit with dependency-traced workflows, Python/CLI contracts and optional HTTP interfaces.

- **Scope:** 23 registered calculations cover source/inventory screening, passive Gaussian dispersion, fire/explosion effects, exposure/dose/probit and conditional risk. Optional native SLABx histories and a shared coupled 1D layer are separate routes; the latter is isothermal, fixed-width and vertically mixed, not a validated thermal or two-layer replacement.
- **Reproducibility:** calculation receipts preserve context, evidence, source hashes and dependency traces. Synthetic examples and [validation records](https://github.com/lyullee/process-risk-consequence-toolkit/blob/main/verification/VALIDATION.md) separate software conservation/refinement checks from field validation. See the [manual](https://github.com/lyullee/process-risk-consequence-toolkit/blob/main/docs/MANUAL.md).
- **Availability:** Zenodo 0.1.0 and [PyPI 0.1.0](https://pypi.org/project/process-risk-consequence-toolkit/0.1.0/) are published; the upstream record documents fresh-environment installation checks. The pinned optional SLABx 1.0.8 engine is not currently available from PyPI; the dense extra cannot be installed from PyPI alone. Native-engine skips in public CI do not reproduce the local native tests.
- **Independence and rights:** original work is Apache-2.0. This is not an official or endorsed CCPS/AIChE product; the legacy `ccps_consequence` import is a compatibility identifier. Purchased standards, books and external engine sources are excluded.

## Safety knowledge systems

### [saga-py](https://github.com/lyullee/saga-py)

A Python/FastAPI assistant for Korean gas standards, law and HAZOP analysis, supporting standalone document-grounded chat and dedicated station-conversation and selected-sensor APIs.

- **Capabilities:** document indexing and retrieval, evidence validation, term aliases, and Korean/English operation. Korean regulatory retrieval and English NREL/HIAD libraries use distinct language paths.
- **Integration:** provides an advisory explanation layer for calculated process and sensor context from the independent hydrogen-station simulator.
- **Requirements and limits:** grounded answers require a lawful local document corpus and provider credentials. The public release excludes private PDFs and indexes. Outputs support analysis and training; they do not control physical equipment or replace official regulations.

Version 2.0.2 supports direct analysis for simulator 0.1.3 and distinguishes current flame detection, retained alarms, and signal quality. Both releases restrict outbound web requests to HTTP(S) and use hardened XML parsing. The SAGA-PY release reports 205 software tests passed and one skipped. [GitHub 2.0.2](https://github.com/lyullee/saga-py/releases/tag/v2.0.2)

### [saga-sts](https://github.com/lyullee/saga-sts)

The earlier Java/Spring Boot SAGA implementation, preserved as a separate source repository for reproducibility and further development.

- **Stack:** Java 21, Spring Boot, Spring AI, Apache Tika, Lucene/Nori Korean retrieval, PostgreSQL/pgvector and Ollama, with HAZOP/LPG modules and a web interface.
- **Contents:** source, tests, Gradle wrapper, dictionaries and a PDF.js viewer. Private documents, databases and indexes are excluded.
- **Relationship:** its runtime and APIs differ from SAGA-PY; it is not a drop-in replacement or a validated live-station safety controller.

## Release sources and atmospheric dispersion

### [SwiftFlowDispersion](https://github.com/lyullee/SwiftFlowDispersion)

MIT-licensed research software for time-resolved 3D hydrogen dispersion around obstacles. It combines diagnostic wind fields with finite-volume transport and optional cryogenic source physics.

The reported FFI comparison covers seven liquid-hydrogen trials and 210 matched samples. The six obstacle demonstrations use synthetic inputs. Site and sensor performance require separate validation. The v0.1.0a4 software archive is registered on Zenodo. [Validation record](https://github.com/lyullee/SwiftFlowDispersion/blob/v0.1.0a2/docs/VALIDATION.md) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25386937) The project reports reproducing all six synthetic obstacle cases from the public 0.1.0a4 wheel on Windows x64 with Python 3.12. [PyPI 0.1.0a4](https://pypi.org/project/swiftflow-dispersion/0.1.0a4/) · [CI](https://github.com/lyullee/SwiftFlowDispersion/actions/runs/50311406974) The GitHub research pre-release v0.1.0a4 documents 96 cold-vapor screening simulations and 24 isothermal comparisons with an OpenFOAM-based reference on a simplified BAM two-building layout. The project reports 207 passing regression tests. Coupled cryogenic CFD and site alarm performance remain outside the comparison. [v0.1.0a4](https://github.com/lyullee/SwiftFlowDispersion/releases/tag/v0.1.0a4) · [BAM](https://github.com/lyullee/SwiftFlowDispersion/tree/v0.1.0a4/research/bam-screening) GitHub research alpha v0.1.0a5 adds reusable stationary wind fields and equipment exposure screening. In the reported 360-case passive isothermal BAM benchmark, the reuse and direct runs agreed on threshold cloud volumes and receptor exceedance durations. The project reports 210 passing tests and 32 passing subtests. [v0.1.0a5](https://github.com/lyullee/SwiftFlowDispersion/releases/tag/v0.1.0a5) · [BAM 360](https://github.com/lyullee/SwiftFlowDispersion/tree/v0.1.0a5/research/bam-screening/facility-reuse)

### [plumeswift](https://github.com/lyullee/plumeswift)

Modular Python research tools for 3D wind fields around terrain/obstacles and Lagrangian gas-release dispersion, with selectable turbulence, integration, boundary and collection components. Includes experimental liquid-hydrogen equilibrium properties and buoyancy/drag coupling, referencing QES v2.3.1.

- Previously QESx; now published as PlumeSwift on PyPI, GitHub and Zenodo. Python 3.11+, module/CLI `plumeswift`. QES-derived code is GPL-3.0-only; glibc-derived numerical components retain LGPL-2.1-or-later, with upstream and third-party notices. Acceleration, thermodynamics, GIS/GPU and visualization are optional and require compatible environments.
- Includes a packaged synthetic LH₂ example and optional offline 3D concentration views. The FFI workflow reads measurements locally from a user-supplied official report; the report and measured sensor records are outside the software distribution.
- [Recorded evidence](https://github.com/lyullee/plumeswift/blob/main/docs/DEVELOPMENT.md): seven FFI conditions and 210 sensors showed agreement among sequential and parallel Python concentration/mass-balance paths. Measured-concentration RMSE was 1.9843 percentage points, with only 2/9 sensors whose measured means were at least 4 vol% captured. These calculations were not rerun here. Complete upstream feature parity remains unfinished, and the reported timings used differing output workloads.
- Research alpha 0.1.0a5 adds optional LH₂ jet, pool evaporation, dense-cloud and measured-wind workflows, plus modules for atmospheric stability, fence wakes and moist ammonia. The default FFI configuration remains `legacy`. In the archived 210-measurement FFI comparison, MAE was 0.709 vol% for legacy, 0.547 vol% with ground heat alone, and 0.706 vol% with all three tested terms. The FLADIS ammonia trials retained model defaults after mixed results. Site alarms and live digital-twin use require separate validation. [Release evidence](https://github.com/lyullee/plumeswift/blob/v0.1.0a5/docs/RELEASE_0.1.0a5.md) · [FLADIS](https://github.com/lyullee/plumeswift/blob/v0.1.0a5/docs/FLADIS_VALIDATION.md)

[PyPI 0.1.0a5](https://pypi.org/project/plumeswift/0.1.0a5/) · [GitHub 0.1.0a5](https://github.com/lyullee/plumeswift/releases/tag/v0.1.0a5) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24141108)

### [slabx](https://github.com/lyullee/slabx)

A Python reimplementation of the SLAB dense-gas dispersion model, with inspectable inputs, coefficients and concentration post-processing.

- **Capabilities:** evaporating pools, horizontal and rising vertical jets, instantaneous releases, and the original plume-to-puff transition.
- **Extensions:** optional rainout, finite-rate evaporation, added mass, ground heat transfer and real-fluid properties are separated from the reproduction path.
- **Evidence:** compared with the original Fortran and evaluated in the published study using 38 endpoint records from 37 unique trials. Some observation data must be obtained separately; applicability follows the documented physical assumptions and benchmark conditions. [DOI](https://doi.org/10.1016/j.jlp.2026.106239)

### [slabx-lh2](https://github.com/lyullee/slabx-lh2)

Liquid-hydrogen source physics and applicability diagnostics built around the SLABx plume/puff core, intended for rapid scenario screening within stated limits.

- **Capabilities:** cryogenic source handoff, thermodynamic extensions, ground interaction and routing checks; documents solid–vapour water treatment below the triple point and fusion-enthalpy corrections.
- **Evidence:** the current paper configuration uses seven FFI tests and 210 records. Those records are not 210 independent experiments, and reproducing them requires a separate research workflow and inputs.
- **Relationship:** complements the base `slabx` model and offers an optional LH2PoolX adapter. Package, archive and research configurations must be distinguished when reproducing results.

### [degadisx](https://github.com/lyullee/degadisx)

A Python reimplementation of EPA DEGADIS 2.1 that deliberately retains the legacy thermodynamic and numerical route.

- **Capabilities:** steady/transient ground-level releases, pressurised jets, input-deck readers and jet-touchdown handoff to the ground model.
- **Source contract:** `SourceLedger` and `SourceState` preserve resolved source-plane mass flows, area and time history. Unresolved liquid fractions are rejected; upstream flash, deposition and pool physics must be supplied separately.
- **Evidence and scope:** reproduction checks use the EPA reference distribution and benchmark listings. DEGALI research extensions are excluded; an optional pool adapter does not change the original dispersion physics.

### [degali](https://github.com/lyullee/degali)

**Dense Gas Dispersion for Liquid Hydrogen** combines a verified DEGADIS compatibility path with opt-in cryogenic-hydrogen research extensions.

- **Capabilities:** steady/transient dispersion, receptor dose, jet-to-ground workflows, flashing, buoyant trajectories, air condensation/freezing, component enthalpy and ground interaction.
- **Evidence:** EPA/Fortran checks and PRESLHY/FFI-DNV assessments are recorded in separate evidence lanes. Peak and time-mean concentration operators are not merged into one accuracy score.
- **Status:** alpha research software. Experimental 3D and obstacle-related numerical work has explicit conservation, closure and convergence limits; numerical checks do not constitute independent field validation or regulatory qualification.

### [lh2poolx](https://github.com/lyullee/lh2poolx)

An evidence-qualified, quasi-steady LH₂ pool source term for a declared time window, supplying upstream inputs to dispersion calculations.

- **Two routes:** a release/pressure/declared-deposition calculation, or conditional evaporation from an observed or declared pool footprint.
- **Physics:** isenthalpic flash, liquid reaching the ground, conduction-limited evaporation with a critical-heat-flux cap, and an equilibrium-area balance.
- **Boundary:** does not predict unknown impact footprints, deposition fractions or transient pool inventory. Source assumptions, route, version and status must accompany the result.

### [DynamicLH2PoolX](https://github.com/lyullee/DynamicLH2PoolX)

A time-dependent model of LH₂ spreading and evaporation after a declared liquid inflow has reached a horizontal surface.

- **Capabilities:** axisymmetric shallow-layer spreading, wet-contact evaporation, liquid inventory and an auditable mass balance, driven by an explicit `DeclaredInflow` history.
- **Evidence:** restricted Stage C component checks include conservation/refinement studies and JUEL/HSE comparisons. The full HSE expansion/retraction trajectory is not claimed as reproduced.
- **Boundary:** jet impact, splashing, slopes, drains, barriers, complex terrain and atmospheric dispersion are outside the qualified scope. The historical quasi-steady path is retained; substituting dynamic results into earlier FFI work requires a separate coupling study.

## Fire and storage-tank analysis

### [pifira](https://github.com/lyullee/pifira)

A toolkit for pressure-based inverse fire heat-input and effective-area analysis, with evidence-gated LH₂ thermodynamic utilities.

- **LPG workflow:** infer heat input from closed-vessel pressure rise before relief, estimate effective flame-contact angle/height/area, and calculate heat flux using pressure and wall-temperature histories.
- **LH₂ workflow:** ortho–para thermodynamics, state-point and pathwise composition screens, published conversion kinetics and a CoolProp HEOS nozzle closure.
- **Evidence:** original validation sources and comparison limits are documented. Experimental and validation datasets are not redistributed in the repository or package.

### [lh2-psv-tno-risk](https://github.com/lyullee/lh2-psv-tno-risk)

A research record and lightweight post-processing package linking LH₂ tank self-pressurisation, pressure-relief venting and conditional consequence indicators.

- **Calculation chain:** heat ingress → self-pressurisation → binary PSV opening/closing and vent history → flash/outlet thermal state → TNO-aligned jet-fire and dispersion routing indicators.
- **Public tools:** load published results, calculate flash-equivalent mass and conditional risk area, classify dispersion routes and regenerate five manuscript figures from saved ledgers.
- **Boundary:** the complete upstream tank and internal TNO solvers are not redistributed. This is a citable research/post-processing record, not a design-certified PSV sizing tool.

## Ammonia supply-system screening

### [ammonia-safety-portfolios](https://github.com/lyullee/ammonia-safety-portfolios)

CC BY 4.0 archive from a modeling study of ammonia supply safety. Version 1.1.0 adds the supplementary methods PDF, selected aggregate results and figures. The study compares risk-target coverage and modeled costs across portfolios under its stated assumptions.

All 74 files listed in the v1.1.0 release ZIP match its checksum manifest. The public files support checking reported tables and figures. A full model rerun requires inputs and code outside the public archive. The earlier v1.0.0 archive contains aggregate results in KRW. [v1.1.0](https://github.com/lyullee/ammonia-safety-portfolios/releases/tag/v1.1.0) · [Zenodo](https://doi.org/10.5281/zenodo.25114459) · [v1.0.0](https://github.com/lyullee/ammonia-safety-portfolios/releases/tag/v1.0.0) Version 1.2.0 adds derived risk and cost data, figure inputs and verification code for high-flow risk-target attainment, catalogue costs and held-out comparisons. The verification starts with derived data and fixed catalogue assignments. Source and dispersion simulations are outside the archive. All 16 files in the release checksum manifest matched. [v1.2.0](https://github.com/lyullee/ammonia-safety-portfolios/releases/tag/v1.2.0) · [Zenodo v1.2.0](https://doi.org/10.5281/zenodo.25408190)

### [ammonia-supply-risk](https://github.com/lyullee/ammonia-supply-risk)

A compact Python package publishing the reproducible core screening examples from an ammonia supply-system study.

- **Capabilities:** uncertain damage-proxy comparisons for ten materials, explicitly declared material/weld/environment/inspection multipliers, and allocation of one initiating frequency across mutually exclusive protection paths.
- **Reproduction:** seeded NumPy sampling, evidence qualifications and source identifiers, existing API tests, and an archived seven-output Sobol summary.
- **Boundary:** material rankings are conditional proxies, not observed annual leak rates. Calibrated frequencies need exposure/failure/inspection evidence; the package does not contain a complete ammonia source, dispersion, consequence, or facility-QRA solver.

## Human reliability and risk-based inspection

### [human-reliability-toolkit](https://github.com/lyullee/human-reliability-toolkit)

Composable Python models linking task context, human-performance evidence, error/response-time estimates and process-risk calculations. The offline core separates observed counts, method references and application-specific assumptions.

- **Capabilities:** task DAGs, Bayesian observed-count updates, SPAR-H/HEART/CREAM/IDHEAS-ECA references, censored response models, recovery/dependency, repeated-event-safe FTA, conditional ETA, small Bayesian networks, bounded Petri nets and optional sensitivity tools.
- **Evidence:** the retained evidence catalog provides 1,334 records from seven numeric sources, including 578 observed context-group count records. The total includes method components, multipliers, intervals and rules; it is not 1,334 independent measurements or complete human-error probabilities. See the [evidence guide](https://github.com/lyullee/human-reliability-toolkit/blob/main/docs/HUMAN_ERROR_DATA.md).
- **Version 0.5.0:** adds original field-collection forms, independent demand-register reconciliation, unknown outcomes and frozen HEP forecasts with group-leakage and calibration checks. Twelve operational extensions cover executable actions, communication/permits, causal/risk workflows, coupled dynamics, progress/deadlines and assurance lifecycle. See the [field collection manual](https://github.com/lyullee/human-reliability-toolkit/blob/main/docs/FIELD_COLLECTION.md) and [operational guide](https://github.com/lyullee/human-reliability-toolkit/blob/main/docs/OPERATIONAL_EXTENSIONS.md).
- **Additional benchmark:** 5,617 measured clinical specimen opportunities are a separate success/nonconformance aggregate, not additions to the HEP catalog. Individual human attribution and industrial transfer remain unqualified, and an unfavorable temporal calibration result is retained in the [denominator validation record](https://github.com/lyullee/human-reliability-toolkit/blob/main/docs/DENOMINATOR_VALIDATION.md).
- **Application boundary:** SACADA evidence concerns nuclear training simulators. Chemical-plant field HEP calibration and observed annual error-frequency series are not claimed; calendar frequencies need compatible exposure and explicit transfer review. Integration traces do not establish that every receiving application has been implemented. Software is MIT; catalog evidence retains source-specific terms.

### [api581-risk-analysis](https://github.com/lyullee/api581-risk-analysis)

An unofficial, independently authored implementation of API-RP-581 risk-based inspection calculations and composable workflows. The package is published as `api581-engine` and imported as `api581`.

- **Capabilities:** typed calculation contracts cover damage, failure frequency, inspection, release, effects, Level 1/2 consequence composition, financial risk and planning. Optional process-isolated SLABx/SLABx-LH2 adapters retain source fingerprints and explicit capability status; API 520 sizing utilities occupy a separate companion namespace.
- **Software evidence:** the public release reports 509 typed calculation registrations, 861 source-section records, direct-test traceability and local/Nurion verification receipts. These are software verification records, not independent experimental evaluation or third-party API conformity certification. See the [module catalog](https://github.com/lyullee/api581-risk-analysis/blob/main/docs/MODULE_CATALOG.md) and [development status](https://github.com/lyullee/api581-risk-analysis/blob/main/docs/DEVELOPMENT_STATUS.md).
- **Standards and use:** no API affiliation or endorsement is asserted. Standards and purchased source tables are excluded and must be obtained under the user's licence. Original work is Apache-2.0; outputs are not a fitness-for-service decision, inspection release or operating authorization.

## Bioenergy and sustainability

### [adm1-tea-lca](https://github.com/lyullee/adm1-tea-lca)

An executable record of earlier ADM1-based grass-silage/cattle-slurry biomethane research, combining dynamic digestion, reconstructed techno-economic analysis, partial environmental accounting and finite-grid studies.

- **Workflow:** feed characterization → direct 34-state ADM1 integration → gas/product/material ledger → CAPEX/OPEX, NPV/IRR/LCOB and partial GHG screen → grid/Pareto, robustness and sensitivity records with hashes. Original equation/input sources are preserved, while missing analysis interfaces were reconstructed from research notes.
- **Recorded evidence:** five light execution/bookkeeping tests and a small four-point demonstration grid are documented. These do not establish experimental validity, complete historical numerical reproduction or global optimization. See the [reconstruction record](https://github.com/lyullee/adm1-tea-lca/blob/main/docs/RECONSTRUCTION.md) and [test report](https://github.com/lyullee/adm1-tea-lca/blob/main/docs/TEST_REPORT.md).
- **Interpretation:** environmental outputs are a partial historical GHG screen, not a full LCA or verified product footprint; the archived fertilizer-credit assumption can overstate credits. Descriptive sampled ranks are not the original converged global sensitivity analysis. DWSIM/Aspen and downstream hydrogen optimization are outside this archive.

## Materials and quantum methods

### [materials-corrosion-toolkit](https://github.com/lyullee/materials-corrosion-toolkit)

Independent Python modules for materials, corrosion, electrochemistry, diffusion, structural integrity, fabrication/welding and inspection, with strict input, unit, evidence and result-status contracts.

- Python 3.11+, MIT original code, import `matintegrity`; source metadata identifies research Alpha 0.1.0a1. [PyPI 0.1.0a1](https://pypi.org/project/materials-corrosion-toolkit/0.1.0a1/), the [GitHub release](https://github.com/lyullee/materials-corrosion-toolkit/releases/tag/v0.1.0a1) and [Zenodo archive](https://doi.org/10.5281/zenodo.23899598) are now public; registry availability and DOI metadata were checked. Optional scientific/property providers and external data require separate installation and rights.
- [Recorded limits](https://github.com/lyullee/materials-corrosion-toolkit/blob/main/docs/RELEASE_STATUS_KO.md): 757 registered APIs include data/workflow tools, with 63 core calculation groups; 230/232 audited core APIs computed and two await external evidence. Installed-wheel numerical checks report 59 passes; 885 Ruff findings and one full-example-coverage check remain unresolved. Counts overlap and are not independent physical validations. No automatic design approval, failure probability from deterministic damage, or field qualification is claimed; checks were not rerun here.

### [hydrogen-local-energetics](https://github.com/lyullee/hydrogen-local-energetics)

A reproducibility archive for local hydrogen energetics and lattice-controlled mobility, connecting DFT and machine-learning-potential outputs to traceable analysis.

- **Contents:** 32 Quantum ESPRESSO input/output pairs, archived MACE-OMat-0 and CHGNet arrays, analysis tables, figure scripts and the exact pseudopotentials used.
- **Reproduction:** figures use archived tables and arrays without requiring external model weights. Registries and checksums identify model and pseudopotential provenance.
- **Limit:** the dedicated CHGNet NEB generation script was not retained. Archived paths, barriers, cell definitions and method records support inspection, but figure regeneration is distinct from rerunning every original calculation.

### [qsafety-qae](https://github.com/lyullee/qsafety-qae)

A research package for quantum amplitude estimation on finite-mixture safety and reliability probability models.

- **Capabilities:** exact weighted probabilities, classical Monte Carlo and ideal maximum-likelihood QAE comparisons at equivalent oracle-query budgets; Qiskit state preparation, Grover checks and Aer simulation.
- **Reproduction:** a NumPy-only core, CSV/CLI interface and optional circuit/IBM dependencies let examples run without a QPU.
- **Boundary:** the probability model, estimator, circuit validation and opt-in hardware execution remain separate. Ideal-estimator results are not a demonstration of hardware quantum advantage. [DOI](https://doi.org/10.1016/j.jlp.2026.106263)

### [psa-qae-resource-audit](https://github.com/lyullee/psa-qae-resource-audit)

A versioned research archive connecting pressure-consistent hydrogen PSA/membrane operation and regeneration reserve to a constrained probability event and quantum-oracle resource audit. It is not an installable dynamic PSA application; `psa-dyna` provides the separate dynamic-model implementation.

- **Engineering evidence:** corrected process topology, public experimental holdouts, independent integrator checks and DWSIM cross-checks; process performance and probability-discretisation errors are reported separately.
- **Quantum audit:** resource accounting for the final ten-bit arithmetic oracle and an IBM Kingston test of a seven-qubit Boolean circuit representing the same event at two-bit resolution.
- **Inspection and artifacts:** begin with [EXECUTION_BOUNDARIES.md](https://github.com/lyullee/psa-qae-resource-audit/blob/main/EXECUTION_BOUNDARIES.md) and the consolidated evidence. Inspecting archived counts does not require a new QPU submission; historical scripts can retain workstation-specific dependencies.
- **Boundary:** the hardware test covers all 64 basis inputs, not coherent QAE or the full arithmetic oracle. Manuscripts, results, circuits, raw counts and checksums are provided; synchronized validation of the final integrated apparatus remains outstanding.

### [nbcp-magnetocaloric-quantum-spectral-flow](https://github.com/lyullee/nbcp-magnetocaloric-quantum-spectral-flow)

A public-data study of how model uncertainty in the quantum refrigerant Na₂BaCo(PO₄)₂ changes sub-kelvin cooling decisions, followed by resource-gated quantum spectral-flow tests.

- **Physics and engineering:** dipolar, bond-dependent and interlayer interactions, sample shape, public experimental evidence, multimodel analysis and N=12/N=18 finite-cluster transfer checks.
- **Quantum methods:** low-energy entropy estimation, physics-informed state preparation and a complete six-qubit IBM Kingston method benchmark.
- **Evidence boundary:** hardware resolves the entropy-correction sign but fails quantitative-magnitude qualification. Finite-cluster results are not a bulk solution and no quantum advantage is claimed. Source manifests, derived data, Python/Octave checks, figures and manuscripts are public.

## How the projects connect

These are research relationships and intended information flows. Each actual coupling needs its own compatible versions, resolved source state and applicability checks.

```text
Standards / law / HAZOP ──► SAGA-PY ◄── hydrogen-station-sim
                           advisory     dynamic process + sensors

LH₂ equipment/network state ── lh2dt_models
                 │
Declared, resolved release history
                 ├── quasi-steady pool ── lh2poolx
                 └── dynamic ground pool ─ DynamicLH2PoolX
                 │
Resolved source-plane state
                 ├── SLAB family ─────── slabx / slabx-lh2
                 └── DEGADIS family ──── degadisx / degali
                 │
Scenarios + frequencies + consequences ── PRISM
Time-dependent release + sensitivity ──── PRISM-DynaSense
Ammonia material/path screening ───────── ammonia-supply-risk

Composable H₂ physics ──── h2physics
Consequence workflows ──── process-risk-consequence-toolkit
Process monitoring ─────── process-monitoring-toolkit
Human reliability ──────── human-reliability-toolkit
Risk-based inspection ──── api581-risk-analysis
Biomethane / TEA / GHG ─── adm1-tea-lca
Dynamic separation ─────── psa-dyna (guarded DWSIM contract)
Fire / tank analysis ───── pifira / lh2-psv-tno-risk
Atomistic hydrogen ─────── hydrogen-local-energetics
Probability methods ────── qsafety-qae / psa-qae-resource-audit
Magnetic refrigeration ─── nbcp-magnetocaloric-quantum-spectral-flow
```

## Tools and research practice

| Area | Tools and methods used across the public projects |
| --- | --- |
| Scientific computing | Python, NumPy, SciPy, CoolProp, finite volumes, stiff integration, mass/energy balances |
| Sensitivity and uncertainty | SALib Sobol analysis, seeded sampling, convergence diagnostics |
| Typed models and monitoring | Pydantic, scikit-learn, optional PyTorch, signal and evidence contracts |
| Services and retrieval | FastAPI, Java, Spring Boot, Spring AI, Lucene/Nori, PostgreSQL/pgvector |
| Materials | Quantum ESPRESSO, DFT, archived MACE-OMat-0 and CHGNet analysis |
| Quantum computing | Qiskit, Aer, IBM Quantum, QAE, circuit-resource accounting |
| Verification and reproducibility | pytest, Fortran comparisons, experimental holdouts, convergence studies, manifests and checksums |
| Independent cross-checks | DWSIM, alternative integrators, Octave |

## Contact and research use

For research collaboration, hydrogen-safety modelling or scientific-software discussions: **Primary email: [lyullee@gmail.com](mailto:lyullee@gmail.com)** · Secondary email: [lyullee@kgs.or.kr](mailto:lyullee@kgs.or.kr). See [Google Scholar](https://scholar.google.com/citations?user=WZn0QQwAAAAJ) for the linked research profile.

Consult each repository's licence, citation metadata/DOI, data policy and validation record before reuse. The descriptions here preserve the repositories' stated research boundaries; they do not independently certify safety-related outputs.

<sub>Public-repository review: 2026-12-22 · 41 research projects + profile and website repositories (43 public repositories).</sub>
