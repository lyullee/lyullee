# Ugwiyeon Lee (Lyul Lee) · 이우귀연

### Chemical Engineering Software Developer

[English](../../README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [हिन्दी](README.hi.md)

[연구 홈페이지](https://lyullee.github.io/) · [GitHub](https://github.com/lyullee) · [Google Scholar](https://scholar.google.com/citations?user=WZn0QQwAAAAJ) · [주 이메일](mailto:lyullee@gmail.com) · [보조 이메일](mailto:lyullee@kgs.or.kr)

<!-- readme-navigation:start -->
**이 문서에서**

[소개](#소개)
[새 공개 응용 프로그램](#새-공개-응용-프로그램) · [프로젝트](#프로젝트)
[연락 및 연구 활용](#연락-및-연구-활용)
[학술지 논문](#학술지-논문)
<!-- readme-navigation:end -->

## 소개

저는 **이우귀연(Ugwiyeon Lee, Lyul Lee)**이며 **한국가스안전공사(Korea Gas Safety Corporation)**와 **충북대학교(Chungbuk National University)**에 소속되어 있습니다. 화학공학·공정안전·전산 연구의 접점에서 과학 소프트웨어를 개발합니다. 수소 설비 동특성, 누출원·풀·확산·화재, 문서 기반 안전 지식, 원자 규모 수소 물성 및 양자계산 방법을 연구합니다. 물리적 가정, 질량·에너지 수지, 수치 수렴, 독립 실험 비교와 데이터 출처를 명확히 남기는 것을 중요하게 생각합니다. 구현 검증과 물리 검증, 고전 계산과 실제 QPU 결과를 구분합니다.

수소 설비 외에도 암모니아 공급계통 스크리닝, 동적 PSA/VPSA 분리공정과 시간별 열 노출·민감도 분석으로 연구 범위를 확장하고 있습니다.

최근에는 공정 이상 탐지, 인적 신뢰도, 위험기반검사와 바이오메탄 TEA·부분 환경 회계까지 연구 도구를 확장하고 있습니다.

> 이 페이지는 영어 메인 README의 현지화된 프로젝트 안내입니다. 41개 프로젝트의 목적·기능·근거 범위를 요약하며 상세 기술 설명은 영어 메인과 각 저장소에서 확인할 수 있습니다. 검토일: 2026-12-22. 이번 프로필 수정에서 검증 계산을 독립적으로 재실행하지 않았습니다.

## 학술지 논문

<!-- publications:start -->
저자명과 소속을 대조해 확인한 **학술지 논문 16편**입니다. 2025년 Journal Impact Factor(JIF) 확인값의 내림차순으로 정리했습니다. Journal of Molecular Liquids는 2025년 JIF가 확인되지 않아 2024년 수치를 별도로 표시합니다. JIF를 확인하지 못한 학술지는 뒤에 배치하며, 같은 그룹 내 논문은 최신 발행호부터 나열합니다.

### [CO2 absorption mechanism in aqueous ternary solutions of alkanolamines: Experimental and thermodynamic modeling approaches](https://doi.org/10.1016/j.cej.2021.132044)

Seung-Mo Kim, Kyung-Min Kim, Bong-Keun Choi, Ji-Hun Mun, Beom-Ju Shin, **Ugwiyeon Lee**, Chae-Ho Shin, Jungkyu Choi, Byoung-Moo Min, Ung Lee, Jong-Ho Moon · 공동저자 · Chemical Engineering Journal, 428, 132044 (2022) · SCIE · [2025 JIF 12.5](https://lib.nbt.edu.cn/subject/indexed/paper_print.php?sid=13830&son=if&whatdb=scie)

### [Selecting classical and quantum estimators for rare events in hydrogen process safety risk assessment](https://doi.org/10.1016/j.jlp.2026.106263)

**Ugwiyeon Lee**, Seong-Yun Bae, Hakrae Kim, Jungsu Lee, Jinseo Kim · 제1저자 · SCIE · Journal of Loss Prevention in the Process Industries, 106, 106263 (2027) · [2025 JIF 4.8](https://www.sciencedirect.com/science/journal/09504230)

LPG, HyRAM+ 및 HELPR 사례를 통해 고전·양자 희귀사건 추정기를 비교했습니다. 동일 정밀도와 구현 비용을 고려한 추정기 선택 기준을 검토하고 이상적 질의 비교 및 실제 모집단 추정의 한계를 제시했습니다. HELPR 중요도 표본추출에서 추정 분산이 약 21분의 1로 감소했다고 보고했습니다. 실제 모집단 추정 정확도와 전체 계산 비용은 추가 검증이 필요합니다.

관련 소프트웨어 · [qsafety-qae](https://github.com/lyullee/qsafety-qae)

### [Verification of slabx against SLAB and conditional evaluation of the dense-gas dispersion model for LNG pool releases](https://doi.org/10.1016/j.jlp.2026.106239)

**Ugwiyeon Lee**, HakRae Kim, Jeongseok Oh, Jin-Han Lee · 제1저자 · SCIE · Journal of Loss Prevention in the Process Industries, 105 (Part 2), 106239 (2027) · [2025 JIF 4.8](https://www.sciencedirect.com/science/journal/09504230)

원본 SLAB과 매뉴얼 예제 5건 및 무작위 입력 108건을 비교했습니다. LNG 풀 시험 10건의 폭발하한계(LFL) 거리 평가에서 기준 방출원 가정하에 FAC2 0.90을 얻었으며 전이 구간과 적용 범위의 한계를 제시했습니다.

논문 소프트웨어 · [slabx](https://github.com/lyullee/slabx) · [v1.0.6 archive](https://doi.org/10.5281/zenodo.22054073)

### [Evaluating ionic behavior of bicarbonate and carbamate species in blended Diisopropanolamine/2-amino-2-methyl propanol aqueous solutions using CO2 solubility experimental data and electrolyte activity coefficient models](https://doi.org/10.1016/j.molliq.2024.124348)

**Ugwiyeon Lee**, Ji-Hun Mun, Jin-Young Cha, Sijan Devkota, Beom-Ju Shin, Sung Jong Jo, Kyungjae Tak, Ung Lee, Tae-Hyun Bae, Shaukat Ali Mazari, Jong-Ho Moon · 공동 제1저자 · Journal of Molecular Liquids, 398, 124348 (2024) · [2024 JIF 5.2](https://www.iit.comillas.edu/publicacion/info_revista/en/789/Journal_of_Molecular_Liquids) · 2025 JIF 미확인

### [의료용 액화 산소 저장탱크 상태 모니터링을 위한 아날로그 게이지 디지털화 알고리즘 개발 및 성능 분석](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003294830)

GeunYeong Kim, JiYun Kim, **Ugwiyeon Lee**, HakRae Kim · 공동저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 29(4), 53–68 (2025) · DOI 10.7842/kigas.2025.29.4.53

### [인공지능 YOLO 기반 열화상 이미지 내 가스 실린더 및 충전 작업자 위험 인식 시스템 개발](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003294831)

JiYun Kim, GeunYoung Kim, HakRae Kim, **Ugwiyeon Lee** · 교신저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 29(4), 69–82 (2025) · DOI 10.7842/kigas.2025.29.4.69

### [가스시설 탐지 및 상태 분류를 위한 YOLO 기반 객체 인식 기술 적용 방향 검토 연구](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003216991)

Minsu Choi, Donghee Han, JaeWoong Lee, HakRae Kim, **Ugwiyeon Lee** · 교신저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 29(2), 43–50 (2025) · DOI 10.7842/kigas.2025.29.2.43

### [KGS FS551 및 ASME B31.3 기반 현장 친화적 가스배관 변위 응력 해석 모델 개발 및 검증](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003194304)

Donghee Han, Minsu Choi, JaeWoong Lee, **Ugwiyeon Lee**, HakRae Kim · 공동저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 29(1), 89–100 (2025) · DOI 10.7842/kigas.2025.29.1.89

### [초저온 저장탱크 실시간 모니터링 및 위험 예측 모델 연구](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003194303)

HakRae Kim, SeokJun Kim, JaeWoong Lee, MinSu Choi, DongHee Han, **Ugwiyeon Lee** · 교신저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 29(1), 74–88 (2025) · DOI 10.7842/kigas.2025.29.1.74

### [ISO 20816 기반 회전기기 진동분석 자동화 알고리즘 개발](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003100844)

JaeWoong Lee, **Ugwiyeon Lee**, Jeongseok Oh · 교신저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 28(2), 93–104 (2024) · DOI 10.7842/kigas.2024.28.2.93

### [도시가스 누출에 따른 스마트 홈 안전 플랫폼 프로그램 구축](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002551702)

HyunMin Ji, **Ugwiyeon Lee**, Jung-Suk Oh · 공동저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 23(6), 97–102 (2019) · DOI 10.7842/kigas.2019.23.6.97

### [HTML5 웹 기반 가연성 물질 누출 피해영향평가 시스템 개발](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002551696)

**Ugwiyeon Lee**, HyunMin Ji, Jung-Suk Oh, Wan-Su Cho · 제1저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 23(6), 39–60 (2019) · DOI 10.7842/kigas.2019.23.6.39

### [딥러닝(CNN)기반 저해상도 IR이미지 분석을 통한 작업자 인식](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002429860)

Wonsik Oh, **Ugwiyeon Lee**, Jung-Suk Oh · 교신저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 22(6), 8–15 (2018) · DOI 10.7842/kigas.2018.22.6.8

### [국내 LPG 집단공급시설 환경에 적합한 매몰배관용 과류차단밸브 성능시험 절차 개발](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002429861)

Chanyeong Jang, **Ugwiyeon Lee**, Jin-Han Lee · 공동저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 22(6), 16–27 (2018) · DOI 10.7842/kigas.2018.22.6.16

### [연료가스 매몰배관용 과류차단밸브와 성능시험 장치 개발](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002382389)

**Ugwiyeon Lee**, Yukyung Joo, Jin-Han Lee · 제1·교신저자 · KCI · 한국가스학회지 (Journal of the Korean Institute of Gas), 22(4), 74–81 (2018) · DOI 10.7842/kigas.2018.22.4.74

### [A Study on Natural Gas Dispersion Modeling for Gas Safety Platform Development](https://doi.org/10.14257/ijca.2017.10.12.14)

**Ugwiyeon Lee**, Jeong Seok Oh · 제1저자 · International Journal of Control and Automation, 10(12), 147–164 (2017) · 2025 JIF 미확인
<!-- publications:end -->

## 새 공개 응용 프로그램

### [pressure-vessel-core](https://github.com/lyullee/pressure-vessel-core)

ASME BPVC Section VIII, Division 1(2017)의 일부 계산과 근거 확인을 위한 MIT 라이선스 Python 라이브러리입니다. 지원 선택자는 37개이며 재료 데이터·도표 판독값·시험 기준은 사용자가 제공합니다. GitHub에 공개된 v0.1.0 wheel은 원본 배포 검증에서 Python 3.12와 3.14로 합성 테스트 7개와 README 예제 2개를 통과했습니다. 2017년 외압 도표와 UG-84 시험편별 보고서의 직접 비교는 검증 범위 밖입니다. [v0.1.0](https://github.com/lyullee/pressure-vessel-core/releases/tag/v0.1.0) 0.1.0은 PyPI에도 공개됐으며, Zenodo에서 이 버전의 소스 보존본을 인용할 수 있습니다. [PyPI 0.1.0](https://pypi.org/project/pressure-vessel-core/0.1.0/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24891668)

### [piping-core-h2](https://github.com/lyullee/piping-core-h2)

수소 배관의 압력·응력·열 계산을 제공하는 MIT 라이선스 Python 3.12+ 라이브러리입니다. ASME B31.12-2014 카탈로그와 선택형 추출기를 사용하려면 이용 권한이 있는 참조 데이터를 별도로 준비해야 합니다.

공개 기록에 따르면 Windows CPython 3.12에서 설치 방식별 독립 테스트 10개, 카탈로그 링크 1,099개, SQLite 실행 기록 왕복 21건과 산출물 136개 재생성을 확인했습니다. 검증 범위는 소프트웨어와 재현 절차이며, 프로젝트 설계 승인은 평가 범위 밖입니다. rc3 후보판은 GitHub와 Zenodo에 공개됐습니다. 코어와 선택형 추출기의 릴리스 후보판도 PyPI에서 받을 수 있습니다. [piping-core-h2](https://pypi.org/project/piping-core-h2/0.1.0rc3/) · [piping-core-h2-extract](https://pypi.org/project/piping-core-h2-extract/0.1.0rc3/) · [GitHub v0.1.0rc3](https://github.com/lyullee/piping-core-h2/releases/tag/v0.1.0rc3) · [VERIFICATION.json](https://github.com/lyullee/piping-core-h2/releases/download/v0.1.0rc3/VERIFICATION.json) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24912200)

### [piping-core](https://github.com/lyullee/piping-core)

PipingCore 0.2.0은 배관 공학 연구용 MIT 라이선스 Python 3.12+ 엔진입니다. 표준 라이브러리 기반 코어와 `piping_core` API로 계산·근거 모듈, 형식화된 입출력 계약, 정확 산술과 실행 출처 저장을 제공합니다. 압력 설계·재료·유연성·제작·검사·시험 영역의 등록 선택자 4,842개는 소프트웨어 목록이며 독립적으로 적격성을 검증한 공학 적용 건수가 아닙니다.

- [PyPI 코어 0.2.0](https://pypi.org/project/piping-core/0.2.0/)과 [wheel·소스 릴리스](https://github.com/lyullee/piping-core/releases/tag/v0.2.0)가 공개됐습니다. 선택 PDF 텍스트 색인기는 별도 wheel이며 결과는 공학 엔진용 호환 카탈로그가 아닙니다. 기준 원문·참조표·DB는 제외됩니다. 데이터 의존 연산에는 명시적으로 연결한 호환 카탈로그와 판본 고정 참조 키 33개가 필요하며 다수 출처 검사는 B31.3-2008을 대상으로 합니다. 새 PDF만으로 이 제공자를 대체할 수 없습니다.
- [공개 보고서](https://github.com/lyullee/piping-core/blob/main/PUBLICATION_REPORT.json)는 코어 19개·색인기 2개 테스트, 합성 계산, 데이터 누락·프로필 격리 검사 및 일부 비공개 출력 비교를 보고합니다. 비공개 데이터는 공개 벤치마크가 아니며 과거 전체 공학 검증은 재실행하지 않았습니다. 이번 안내는 공개 코드·테스트 정의·출시 기록을 검토했으며 연구 계산을 재실행하지 않았습니다. 소프트웨어 검사와 콘텐츠 점검이 ASME 인증·기준 전체 적합성·현장 적용성을 입증하지는 않습니다.

### [lh2-process-simulator](https://github.com/lyullee/lh2-process-simulator)

한국어 브라우저 구성요소 편집기와 재사용 LH₂ 설비 물리 API를 제공합니다. 그래프·단위 검사, 결과 추이, CSV와 설계 저장을 지원하며 가상 저장·유입·유출 예제는 균질 탱크의 질량·에너지 수지를 사용합니다.

공개 테스트는 수지 잔차·그래프 계약·입력 변경을 검사합니다. 임의 네트워크에는 추가 풀이가 필요합니다. 소스만 공개하며 저작권을 유보하고 일반 오픈소스 재사용 허가를 부여하지 않습니다. Windows 실행파일 적격성 확인은 SciPy 모듈 정책으로 막혔습니다. 비공개 시설 시나리오와 검증은 이 판에 포함되지 않습니다. [범위와 검사](https://github.com/lyullee/lh2-process-simulator/blob/main/README.md)

### [lpg-fire-simulator](https://github.com/lyullee/lpg-fire-simulator)

화재 노출 시 LPG 탱크 압력·온도·재고와 안전밸브를 비교하는 한국어 브라우저·데스크톱 화면 및 CLI입니다. 고정 조성 포화물성, 균일 평형, 밸브 개방·재폐쇄 이력으로 계산 범위를 정합니다.

탱크·밸브는 가상 입력이며 공개 앱 테스트가 계산과 다운로드를 검사합니다. 탱크 벽 강도 파손·BLEVE 방지 적격성에는 추가 방법이 필요합니다. 소스 공개와 저작권 유보를 적용하며 제조사 도면·내부 보고서·과거 정확도 결과는 제외합니다. [범위와 검사](https://github.com/lyullee/lpg-fire-simulator/blob/main/README.md)

### [pha-core-public](https://github.com/lyullee/pha-core-public)

공통 설비 자료, 정적 FTA·LOPA·제한된 저요구 SIL 계산을 연결하는 로컬 도구입니다. Python CLI·SQLite·한국어 웹 화면을 제공하고 ROBDD 공유사건과 보호계층 중복 공제를 검사하며 PRISM을 선택적으로 연결합니다.

공개 테스트에 참조 계산·의존성·적격성·API·저장 검사가 있습니다. 별도 PRISM 체크아웃이 없으면 통합 시험을 건너뜁니다. 수치 SIL 등급에는 생애주기 검토가 필요합니다. 예제는 합성이며 소스 공개·저작권 유보와 외부 의존성별 라이선스를 유지합니다. [범위와 검사](https://github.com/lyullee/pha-core-public/blob/main/README.md)

### [hydrogen-mlip-md](https://github.com/lyullee/hydrogen-mlip-md)

Hydrogen Lab 0.1.1은 ASE와 MACE 또는 CHGNet으로 Fe·강의 수소 확산, 결함 포획, NEB 이동장벽과 구속 인장응답을 계산합니다. 한국어 브라우저와 CLI가 실행 기록·체크포인트 해시를 공유합니다.

원본 코드는 MIT이며 모델 가중치는 별도 라이선스입니다. 원 저장소는 2026-11-24 WSL/Python 3.12에서 해석·합성 자료 기반 시험 22건 통과를 보고합니다. CHGNet CPU 실행 기록에는 확산계수를 보류한 짧은 MD와 포획 계산이 있습니다. 재료 정량 정확도·MACE/GPU·수렴은 추가 검증이 필요하며 배포 PC의 Windows SciPy 가져오기는 차단됐습니다. [범위와 검사](https://github.com/lyullee/hydrogen-mlip-md/blob/main/docs/VALIDATION.md)

## 프로젝트

### [monitoring-diagnostics-toolkit](https://github.com/lyullee/monitoring-diagnostics-toolkit)

SI 단위의 온도·압력·유량·재고·위치 센서로 설비별 물리 상태를 감시하는 Python 도구입니다. 질량·열 수지, 저항, 막 투과도, 정상 성능 잔차와 인과적 경보에 유효성·판정 이유·출처를 함께 반환합니다. CLI 진단 종류 11개 외에 추가 Python API와 버전 고정 선택적 프로젝트 연결을 제공합니다.

- Python 3.11+, NumPy 코어, import `equipment_diagnostics`, 원본 코드 MIT. 연구용 알파 0.17.1의 소스와 Zenodo 기록을 확인했으며 [PyPI 0.17.1](https://pypi.org/project/monitoring-diagnostics-toolkit/0.17.1/)와 [GitHub 릴리스](https://github.com/lyullee/monitoring-diagnostics-toolkit/releases/tag/v0.17.1)도 공개됐습니다. 원 저장소의 새 설치본 기본 동작 검사는 새로운 실측 고장 검증과 구분됩니다. 원자료·외부 엔진·학습 프로필은 별도입니다.
- [근거와 한계](https://github.com/lyullee/monitoring-diagnostics-toolkit/blob/main/README.md#evidence-and-current-applicability): 원 저장소가 소프트웨어·물리 시험 286건과 범위가 한정된 객체 연결 7건을 보고하며 여기서 재실행하지 않았습니다. 경보는 고장확률이나 확정 원인이 아닙니다. 재사용 열펌프 평가의 개선은 세션 간 0.3 K 차이에 의존하고 정상 자료에 합성 ±0.3 K 오프셋을 주면 경보가 99.28% 발생했습니다. 고장 특이성·독립 설비 전이와 여러 모듈의 실측 고장 정답은 미해결이며 보편적 정확도·인증 안전 운전을 주장하지 않습니다.

[Zenodo 0.17.1](https://doi.org/10.5281/zenodo.23993237)

### [plantdesign-toolkit](https://github.com/lyullee/plantdesign-toolkit)

67개 명시적 계산 방법으로 공장설계·설비 선별·경제성·환경 회계를 지원하는 연구용 알파 도구입니다. Python SDK·CLI·로컬 JSON HTTP API에서 SQLite 이력, 계산 그래프, 시나리오와 재사용을 연결하며 DWSIM 엔진은 선택적으로 별도 설치합니다.

- Python 3.11+, import `plantdesign`, GPL-3.0-only이며 DWSIM 유래 모델의 필수 고지를 유지해야 합니다. 0.11.0이 공개됐고 일반 계산기는 제3자 런타임 의존성이 없습니다.
- [기록된 검증](https://github.com/lyullee/plantdesign-toolkit/blob/main/docs/VERIFICATION.md)은 Windows/Ubuntu·Python 3.11/3.12 시험 364건과 설치본 67개 방법 검사를 보고하며 여기서 재실행하지 않았습니다. 44개 분류군은 추가 계산기가 아닙니다. 예제 가격·계수·배출인자는 가정값이며 출처가 확인된 사업 자료, 상세 물리설계와 완전한 환경 경계가 필요합니다. 설계 승인·전체 LCA·인허가·투자 또는 현장 적격성의 근거가 아닙니다.

[PyPI 0.11.0](https://pypi.org/project/plantdesign-toolkit/0.11.0/) · [GitHub](https://github.com/lyullee/plantdesign-toolkit/releases/tag/v0.11.0) · [Zenodo DOI](https://doi.org/10.5281/zenodo.23954849)

### [rotorvibe](https://github.com/lyullee/rotorvibe)

회전기계의 교정된 파형에서 FFT/PSD·포락선 스펙트럼, 베어링 특성 주파수, 조건이 명시된 정상 기준과 검토 가능한 고장 후보를 계산하는 Python 도구입니다. NumPy API의 공급자·단계·결과 수신자를 교체할 수 있으며 로컬 대시보드는 선택 사항입니다.

- Python 3.11+, 원본 코드 MIT, 연구용 알파 0.1.0a5이 공개됐습니다. 원자료와 장치별 학습 프로필은 별도 취득하며 규격 한계값은 호출자가 제공합니다.
- [근거와 한계](https://github.com/lyullee/rotorvibe/blob/main/README.md#evidence-retain-the-failures): 99.82%는 같은 장치·베어링·고장 심각도의 고장 자료만 평가한 결과이며 새로운 정상 시험은 없었습니다. 새 베어링·독립 장치로의 전이는 실패했고 엄격한 API는 새 580개 구간 모두를 보류했습니다. 오경보율 0·현장 진단·잔여수명 예측·자동 정지 권한의 근거가 아닙니다. 공개 소프트웨어 검사는 과거 비공개 547건 집계와 구분하며 여기서 재실행하지 않았습니다.

[PyPI 0.1.0a5](https://pypi.org/project/rotorvibe/0.1.0a5/) · [GitHub](https://github.com/lyullee/rotorvibe/releases/tag/v0.1.0a5) · [Zenodo 0.1.0a5](https://doi.org/10.5281/zenodo.23941252)
- **0.1.0a5 갱신:** 프로필·수치·판정 계약 강화, 취득 품질과 조건별 정상 보정, 실측 속도 기반 각도 실험, 제한된 대기열, 단계·수신자별 결과 복사, 버전이 고정된 선택적 공정 모니터링 연결, 해시 프로필, 전력 보존 PSD 이력과 검토된 사용자 규칙을 추가했습니다. 수명 추정은 명시적인 실험 사용 동의가 필요합니다. 원 저장소는 설치 wheel 선택 시험 224건을 보고하지만 새로운 실측 분류·현장 수명 적격성을 뜻하지 않습니다. 48 kHz·4채널 버스트는 250 ms 지연 한계를 17회 초과했습니다. [릴리스 기록](https://github.com/lyullee/rotorvibe/blob/main/docs/RELEASE_0_1_0a5.md)을 참고하세요.

### [pipeline-safety-toolkit](https://github.com/lyullee/pipeline-safety-toolkit)

유동·열역학·구조 응답·손상·계측·위험 교환을 연결하는 배관 공학 연구 도구입니다. 단위·시계·출처와 교체 가능한 공급자 계약을 명시합니다.

- Python 3.12+, 원본 코드 MIT, import `pipeline_integrity`. [PyPI 0.1.0a1](https://pypi.org/project/pipeline-safety-toolkit/0.1.0a1/)와 [Zenodo 기록](https://doi.org/10.5281/zenodo.23899127)이 공개됐습니다. 외부 엔진·자료의 요구조건은 별도입니다. 223개 방법·304개 API는 독립 검증된 솔버 수가 아닙니다.
- [기록된 근거](https://github.com/lyullee/pipeline-safety-toolkit/blob/main/research/public_validation_status.json): 제한 영역 독립 물리 프로필은 198/223개이며 25개가 보류되고 실측 적합성 실패 4건이 남습니다. 설치 wheel의 공개 부분집합은 276건 통과를 보고하나 전체 스타일 지적은 미해결입니다. 원 저장소의 검사를 여기서 재실행하지 않았으며 현장 안전·규격 인증을 뜻하지 않습니다.

### [h2physics](https://github.com/lyullee/h2physics)

수소 생산·저장·이송·안전 연구를 위한 조립형 Python 물리 모델입니다. 열역학, 장치·유한 이송, 수소화물·흡착, 전기화학·분리, 투과·확산, 누출 이력과 시설 인터페이스를 제공하며 Python 객체·함수·배열로 계수와 공급자를 교체합니다.

- SI 단위, 물질·상·에너지 기준과 시간축을 명시합니다. CoolProp·Cantera·LH2DT·PSA-Dyna·HyRAM+ 등 선택 엔진은 별도 설치·권리 확인이 필요합니다. 카탈로그 82개 항목과 검증 캠페인의 78개 주제군은 독립 방정식 수나 전체 물리 검증 완료를 뜻하지 않습니다.
- 문서에는 선택 입력·계산·경계·연결·회귀 검사와 투과계수·정규화 수소화물 반응곡선·PEM 전압·노즐 유량의 조건부 분리 평가가 기록돼 있습니다. 서로 다른 오차 지표를 합산하지 않으며 노즐 평균 상대오차는 약 29.8%입니다. 전체 물리 자격 검증과 일부 정상 연결은 미완료이며 이번 프로필에서 계산을 재실행하지 않았습니다.
- [GitHub 0.2.0 Alpha](https://github.com/lyullee/h2physics/releases/tag/v0.2.0)는 wheel·소스 자산과 함께 공개됐고 [PyPI 0.2.0](https://pypi.org/project/h2physics/0.2.0/)와 [Zenodo DOI](https://doi.org/10.5281/zenodo.23889027) 소프트웨어 기록도 공개됐습니다. 레지스트리·DOI 메타데이터를 확인했으며 설치 검사는 원 저장소의 기록으로, 이번 프로필에서 재실행하지 않았습니다. Python 3.12+, 원본 코드 Apache-2.0이며 외부 관측자료·엔진·참고문헌은 배포에서 제외됩니다. [비교 근거](https://github.com/lyullee/h2physics/blob/main/docs/PHYSICAL_VALIDATION_CAMPAIGN.md)와 [출판 상태](https://github.com/lyullee/h2physics/blob/main/docs/PUBLICATION_STATUS.md)를 확인하세요.

- **공개된 확장:** [0.2.0 확장](https://github.com/lyullee/h2physics/blob/main/docs/ENHANCEMENTS_20261102.md)은 실내 축적과 점화 지연별 조건부 피크, FA/DDT 선별, 기계적 팽창과 약한 파동 하중, 선형 구조 응답, 열 사이클·엑서지, 고체 산화환원 평형, 전극 지표, 결합형 수동 촉매식 재결합기(PAR)를 추가합니다. 공개된 0.2.0 배포본에 포함되며 선택적 공급자는 별도로 필요합니다. 상위 저장소는 설치된 휠 검사를 포함해 실행 환경별로 구분되는 집중 검사 139건의 완료를 보고합니다. 별도의 광범위 재실행에는 환경·산출물 문제로 실패한 61건이 남습니다. 이는 범위가 한정된 소프트웨어 검사이며 새로운 실험·시설 적격성 근거가 아니고, 여기서는 재실행하지 않았습니다.

### [hydrogen-station-sim](https://github.com/lyullee/hydrogen-station-sim)

수소충전소의 저장·3단 압축기·캐스케이드·충전·안전 로직을 연결하는 물리 기반 디지털 트윈입니다. FastAPI, 3D 화면, 82개 HAZOP 태그, 고장 훈련과 SAGA/HyRAM+ 연계를 제공하며, 가스검지기에는 가상 프록시가 포함됩니다. 구성요소 평가와 전체 현장 루프 검증을 구분하는 연구·교육용 프로토타입입니다.

0.1.3은 웹 모니터와 원격 조작 화면을 Python 패키지에 포함하고, 모의 화재 진압, 살수 시각화, 벤트 유량 계측, 수리 후 복구, 3D 표시 초기화를 갱신합니다. GitHub의 해당 버전 소프트웨어 검사 실행은 통과했습니다. [GitHub 0.1.3](https://github.com/lyullee/hydrogen-station-sim/releases/tag/v0.1.3) · [PyPI 0.1.3](https://pypi.org/project/hydrogen-station-sim/0.1.3/)

### [lh2dt_models](https://github.com/lyullee/lh2dt_models)

열역학 상태와 질량·에너지 흐름으로 액체수소 탱크·배관·밸브·펌프·기화기 등을 조립하는 Python 장치·네트워크 라이브러리입니다. 정상·동적 해석, 센서/HART 관측과 공개 벤치마크를 제공합니다. 검증 범위는 구성요소별이며 배포명 lh2dt_models와 import명 lh2dt를 함께 지원합니다.

소스 태그 v0.2.1에는 질량·에너지 수지를 확인하는 선택형 층별 탱크 적분과 벽면 열전달 옵션이 포함됩니다. CoolProp 8.1 포화 경계와 반경·축 방향 체적 수지 처리도 수정됐습니다. 원본 저장소의 CI는 통과했습니다. 층별 비교는 합성 입력을 사용하며 압력 예측 정확도는 별도로 보류한 관측값으로 평가해야 합니다. 0.2.1은 PyPI와 GitHub 릴리스에 공개됐습니다. Zenodo DOI로 이 버전의 소스 보존본을 인용할 수 있습니다. [PyPI 0.2.1](https://pypi.org/project/lh2dt-models/0.2.1/) · [GitHub v0.2.1](https://github.com/lyullee/lh2dt_models/releases/tag/v0.2.1) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24864771) [소스 변경 기록](https://github.com/lyullee/lh2dt_models/blob/v0.2.1/CHANGELOG.md) · [CI](https://github.com/lyullee/lh2dt_models/actions/runs/47498092995)

### [prism](https://github.com/lyullee/prism)

Process Risk Integration and Scenario Modeling은 공정 상태·HAZOP 편차·문헌 빈도·시간별 방출·확산·조건부 위험을 연결합니다. 독립 모델 공급자를 사용하고 측정·예측 입력, 근거와 결과를 원장으로 추적합니다. prism-risk/CLI prism을 제공하지만 완전한 시설 QRA나 인허가 인증을 뜻하지 않습니다.

### [prism-dynasense](https://github.com/lyullee/prism-dynasense)

PRISM-DynaSense는 가압 수소 방출→지연 점화→상류 격리→하류 잔류 방출→열 노출을 시간에 따라 계산하는 로컬 연구 도구입니다. PRISM 열량·probit 함수와 SALib 직접 모델 Sobol 분석을 결합해 원시 표본·수렴 진단·해시·오프라인 대시보드를 내보냅니다. 대시보드는 결과 뷰어이며 입력은 JSON/CLI로 변경합니다. 단일 물질·시나리오의 조건부 영향 계산으로 연간 시설 위험이나 실험 검증을 뜻하지 않습니다.

### [ammonia-safety-portfolios](https://github.com/lyullee/ammonia-safety-portfolios)

암모니아 공급 안전 모형 연구의 CC BY 4.0 아카이브입니다. v1.1.0은 보충 방법론 PDF, 선별된 집계 결과와 그림을 제공합니다. 연구 가정에 따라 포트폴리오별 위험 목표 충족 범위와 모형 비용을 비교합니다. 릴리스 ZIP 명세의 74개 파일이 모두 체크섬과 일치했습니다. 공개 자료로 보고된 표와 그림을 대조할 수 있습니다. 모형 전체를 재실행하려면 공개 범위 밖의 입력과 코드가 필요합니다. 기존 v1.0.0은 원화 기준 집계 결과를 제공합니다. [v1.1.0](https://github.com/lyullee/ammonia-safety-portfolios/releases/tag/v1.1.0) · [Zenodo](https://doi.org/10.5281/zenodo.25114459) · [v1.0.0](https://github.com/lyullee/ammonia-safety-portfolios/releases/tag/v1.0.0) v1.2.0은 고유량 조건의 위험 목표 달성 여부, 포트폴리오 카탈로그 비용, 별도 평가 조건의 비교를 확인할 수 있도록 산출된 위험·비용 데이터, 그림 입력 자료, 검증 코드를 제공합니다. 검증은 산출 데이터와 고정된 카탈로그 배정에서 시작합니다. 방출원 및 확산 모의는 공개 범위 밖입니다. 릴리스 명세에 있는 파일 16개의 체크섬이 모두 일치했습니다. [v1.2.0](https://github.com/lyullee/ammonia-safety-portfolios/releases/tag/v1.2.0) · [Zenodo v1.2.0](https://doi.org/10.5281/zenodo.25408190)

### [ammonia-supply-risk](https://github.com/lyullee/ammonia-supply-risk)

암모니아 공급계통 연구의 Python 스크리닝 도구입니다. 10개 재료의 불확실 손상 대리점수, 재료·용접·환경·검사 조건부 배수와 하나의 초기사건 빈도를 상호 배타적 보호 경로에 배분하는 계산을 제공합니다. 7개 출력의 Sobol 결과는 보관 요약이며 API가 재계산하지 않습니다. 재료 순위는 실측 연간 누출률이 아니며 완전한 암모니아 확산·영향·시설 QRA 모델도 아닙니다.

### [psa-dyna](https://github.com/lyullee/psa-dyna)

PSA-Dyna는 1차원 비등온 다성분 PSA/VPSA 동적 모델입니다. 유한체적 흡착층, Ergun 유동, 경쟁 흡착·LDF 속도, 기체/고체/벽 에너지, 압축성 밸브, 다중 흡착탑·단계와 checkpoint/CSS를 제공합니다. Wang 단일탑 파과 곡선의 그림 수준 비교는 선언된 게이트를 통과했지만 순환 VPSA·산업 설계 검증은 별개입니다. DWSIM 평균 FEED/PRODUCT/TAIL 계약은 구현됐으나 자동 전달 승인은 닫혀 있습니다.

### [process-monitoring-toolkit](https://github.com/lyullee/process-monitoring-toolkit)

공정 신호를 이상 점수·고장 근거·모니터링 이벤트로 바꾸는 조합형 Python 연구 프레임워크입니다. 규칙·통계·머신러닝·시계열/그래프 신경 모델과 CoolProp 잔차에 공통 신호 계약, 독립 보정, 유효성 마스크와 경보 정책을 적용합니다. 공개 기록은 72개 구성, 117개 로컬 테스트, 31개 탐색 벤치마크를 구분하며, 이상을 실제 원인·사고 빈도·현장 성능으로 해석하지 않습니다.

### [human-reliability-toolkit](https://github.com/lyullee/human-reliability-toolkit)

작업 맥락·인적 수행 근거·오류/응답시간·공정 위험을 연결하는 Python 모델입니다. 작업 DAG, 베이지안 관측수 갱신, SPAR-H/HEART/CREAM/IDHEAS 참조, 회복·의존성, FTA/ETA와 동적 모델을 제공합니다. 7개 수치 출처의 1,334개 기록은 관측수·방법 성분·계수 등을 포함하며 독립 측정 1,334개가 아닙니다. SACADA는 원자력 훈련 시뮬레이터 근거이며 화학 플랜트 현장 HEP·연간 오류 빈도 검증은 별도입니다.

버전 0.5.0은 현장 수집 양식·독립 작업 분모 대조·동결 HEP 예측 평가와 12개 운영 확장을 추가합니다. 임상 검체 기회 5,617건은 별도 성공/부적합 집계이며 산업 인적 오류나 기존 카탈로그 측정으로 합치지 않습니다. 불리한 시간분할 보정 결과도 보존합니다.

### [api581-risk-analysis](https://github.com/lyullee/api581-risk-analysis)

API-RP-581 기반 위험기반검사 계산과 워크플로를 독립 작성한 비공식 Python 구현입니다. 배포명 api581-engine/import api581로 손상·빈도·검사·누출·영향·위험·계획을 형식화하며 선택적 SLABx 연계와 별도 API 520 유틸리티를 제공합니다. 509개 계산 등록·861개 출처 구간의 소프트웨어 검증은 외부 적합성 인증이 아닙니다. API의 승인·제휴를 주장하지 않고 표준 원문은 제외하며, 원저작물은 Apache-2.0입니다.

### [adm1-tea-lca](https://github.com/lyullee/adm1-tea-lca)

목초 사일리지·우분 슬러리 바이오메탄의 기존 ADM1 연구를 실행 가능한 기록으로 보존합니다. 34상태 직접 적분, 재구성 TEA, 부분 GHG 회계와 유한 격자/Pareto·강건성·민감도 분석을 연결합니다. 5개 경량 테스트와 소규모 실행은 실험 검증·완전한 과거 수치 재현을 뜻하지 않으며, 환경 출력은 전체 LCA나 검증 탄소발자국이 아닙니다. 비료 크레딧 과대평가 가능성과 재구성 범위를 공개합니다.

### [process-risk-consequence-toolkit](https://github.com/lyullee/process-risk-consequence-toolkit)

독립 작성된 영향평가 스크리닝·고밀도 가스 연구 도구입니다. 23개 형식화 계산이 누출원·수동 확산·화재/폭발·노출·조건부 위험을 다루며 Python/CLI/선택적 HTTP와 근거 추적 영수증을 제공합니다. SLABx 이력과 등온·고정폭·수직혼합 1D 결합층은 별도 경로입니다. 기본 패키지 0.1.0은 PyPI에 공개되었으며 원 저장소에 새 환경 설치 점검이 기록되어 있습니다. 선택적 SLABx 1.0.8은 아직 PyPI에 없어 dense 기능은 PyPI만으로 설치할 수 없습니다. Apache-2.0의 비공식 구현으로 CCPS/AIChE 승인·현장 인증을 주장하지 않습니다.

### [saga-py](https://github.com/lyullee/saga-py)

국내 가스 기준·법규·HAZOP 문서를 검색하는 Python/FastAPI 안전 지식 서비스입니다. 독립 채팅, 한영 지원, 근거 검증과 디지털 트윈 대화·선택 센서 API를 제공합니다. 문서 기반 답변에는 합법적으로 확보한 자체 문서와 제공자 키가 필요하며 실제 장치를 제어하지 않습니다.

2.0.2는 시뮬레이터 0.1.3의 직접 분석을 지원하고 현재 화염 감지, 유지된 경보, 신호 품질을 구분합니다. 두 버전 모두 외부 웹 요청을 HTTP(S)로 제한하고 XML 파싱을 강화했습니다. SAGA-PY 출시 기록에는 소프트웨어 테스트 205개 통과, 1개 건너뜀이 보고됐습니다. [GitHub 2.0.2](https://github.com/lyullee/saga-py/releases/tag/v2.0.2)

### [saga-sts](https://github.com/lyullee/saga-sts)

Java 21/Spring Boot 기반 SAGA 초기 구현을 독립 보존합니다. Tika, Lucene/Nori, pgvector, Spring AI와 Ollama로 문서 검색·대화 및 HAZOP/LPG 기능을 구성합니다. 비공개 문서·인덱스는 제외하며 SAGA-PY와 API·런타임이 달라 바로 대체할 수 없습니다.

### [SwiftFlowDispersion](https://github.com/lyullee/SwiftFlowDispersion)

장애물 주변의 시간별 3차원 수소 확산을 모델링하는 MIT 라이선스 연구 소프트웨어입니다. 진단 바람장, 유한체적 수송, 선택형 극저온 방출원 모델을 결합합니다.

공개 검증 기록은 FFI 액체수소 시험 7건과 대응 표본 210개를 비교합니다. 장애물 실증 예시 6개에는 합성 입력을 사용합니다. 현장 및 센서 성능에는 별도 검증이 필요합니다. v0.1.0a4 소프트웨어 보존본은 Zenodo에 등록됐습니다. [검증 기록](https://github.com/lyullee/SwiftFlowDispersion/blob/v0.1.0a2/docs/VALIDATION.md) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25386937) 프로젝트는 Windows x64의 Python 3.12에서 공개 0.1.0a4 wheel로 합성 장애물 사례 6개를 모두 재현했다고 보고합니다. [PyPI 0.1.0a4](https://pypi.org/project/swiftflow-dispersion/0.1.0a4/) · [CI](https://github.com/lyullee/SwiftFlowDispersion/actions/runs/50311406974) GitHub 연구용 프리릴리스 v0.1.0a4는 BAM의 단순화된 2동 배치에서 저온 증기 선별 모의 96건과 OpenFOAM 기반 참조 모델을 이용한 등온 비교 24건을 공개합니다. 프로젝트는 회귀 시험 207건 통과를 보고합니다. 결합 극저온 CFD와 현장 경보 성능은 비교 범위 밖입니다. [v0.1.0a4](https://github.com/lyullee/SwiftFlowDispersion/releases/tag/v0.1.0a4) · [BAM](https://github.com/lyullee/SwiftFlowDispersion/tree/v0.1.0a4/research/bam-screening) GitHub 연구용 알파 v0.1.0a5는 정상 바람장 재사용과 설비 노출 선별을 추가했습니다. 프로젝트가 보고한 BAM 수동 스칼라 등온 벤치마크 360건에서 재사용 방식과 직접 계산의 임계 농도 이상 구름 부피 및 수용점별 임계값 초과 시간이 일치했습니다. 프로젝트는 시험 210건과 하위 시험 32건 통과를 보고합니다. [v0.1.0a5](https://github.com/lyullee/SwiftFlowDispersion/releases/tag/v0.1.0a5) · [BAM 360](https://github.com/lyullee/SwiftFlowDispersion/tree/v0.1.0a5/research/bam-screening/facility-reuse)

### [plumeswift](https://github.com/lyullee/plumeswift)

지형·장애물 주변 3차원 풍장과 라그랑지안 가스 누출 확산을 조립하는 Python 연구 도구입니다. 난류·적분기·경계·수집기를 선택하며 QES v2.3.1을 참조한 연구용 액화수소 평형 물성·부력·항력 결합을 제공합니다.

- 기존 QESx가 PlumeSwift로 이름을 바꿔 PyPI·GitHub·Zenodo에 공개되었습니다. Python 3.11+, 모듈/CLI `plumeswift`. QES 유래 코드는 GPL-3.0-only, glibc 유래 수치 구성요소는 LGPL-2.1-or-later이며 원본·제3자 고지를 유지합니다. 가속·열역학·GIS/GPU·시각화는 호환 환경이 필요한 선택 사항입니다.
- 패키지 내 합성 LH₂ 예제와 선택적 오프라인 3D 농도 표시를 제공합니다. FFI 절차는 사용자가 제공한 공식 보고서에서 실측값을 로컬로 읽으며 보고서와 실측 센서 기록은 소프트웨어 배포에 포함되지 않습니다.
- [기록된 근거](https://github.com/lyullee/plumeswift/blob/main/docs/DEVELOPMENT.md): FFI 7개 조건·210개 센서에서 Python 순차·병렬 경로의 농도·질량수지가 일치했습니다. 실측 농도 RMSE는 1.9843 %p이며 실측 평균 4 vol% 이상 센서 9개 중 2개만 포착했습니다. 여기서 재실행하지 않았습니다. 원본 전체 기능 이식은 미완료이며 보고된 실행시간의 출력 작업도 달랐습니다.
- 연구용 알파 0.1.0a5에는 선택형 액화수소 제트·액체 풀 증발·고밀도 가스운·실측 풍속 적용과 대기 안정도·차폐벽 후류·습윤 암모니아 모듈이 추가되었습니다. FFI 기본 설정은 `legacy`입니다. 실측값 210개를 대조한 FFI 기록에서 MAE는 기본 설정 0.709 vol%, 지면 열교환만 적용할 때 0.547 vol%, 시험한 세 항을 모두 적용할 때 0.706 vol%였습니다. FLADIS 암모니아 시험은 사례별 결과가 달라 모델 기본값을 유지했습니다. 현장 경보와 실시간 디지털 트윈에는 별도 검증이 필요합니다. [Release evidence](https://github.com/lyullee/plumeswift/blob/v0.1.0a5/docs/RELEASE_0.1.0a5.md) · [FLADIS](https://github.com/lyullee/plumeswift/blob/v0.1.0a5/docs/FLADIS_VALIDATION.md)

[PyPI 0.1.0a5](https://pypi.org/project/plumeswift/0.1.0a5/) · [GitHub 0.1.0a5](https://github.com/lyullee/plumeswift/releases/tag/v0.1.0a5) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24141108)

### [slabx](https://github.com/lyullee/slabx)

SLAB 고밀도 가스 확산 모델을 Python으로 재구현했습니다. 증발 풀·수평/수직 제트·순간 방출·plume–puff 전이와 선택적 열전달·액적·실유체 확장을 제공합니다. 원본 Fortran 비교 및 논문의 고유 시험 37건에서 얻은 평가 지표 기록 38건를 문서화하며 관측 데이터 일부는 별도 확보해야 합니다. [DOI](https://doi.org/10.1016/j.jlp.2026.106239)

### [slabx-lh2](https://github.com/lyullee/slabx-lh2)

SLABx 코어에 액체수소 소스 물리와 적용성 진단을 추가합니다. 극저온 상변화·지면 상호작용·부력 경로와 삼중점 이하 수분 처리를 다룹니다. 논문 구성은 FFI 7시험·210기록으로, 패키지 설치 외에 연구 입력·워크플로가 필요하고 210개 독립 실험을 의미하지 않습니다.

### [degadisx](https://github.com/lyullee/degadisx)

EPA DEGADIS 2.1의 기존 열역학·수치 경로를 유지한 Python 재현 구현입니다. 정상·비정상 지면 방출, 가압 제트와 입력 덱, SourceLedger 소스 전달을 제공합니다. 미해결 액상 분율을 거부하며 DEGALI의 LH₂ 연구 확장은 포함하지 않습니다.

### [degali](https://github.com/lyullee/degali)

DEGADIS 호환 경로를 바탕으로 플래싱·부력·공기 응축/동결·지면 상호작용을 연구합니다. EPA/Fortran 및 PRESLHY·FFI/DNV 평가에서 피크와 시간평균 결과를 구분합니다. Alpha 단계로 3D·장애물 확장의 폐쇄·수렴 한계를 명시하며 현장 검증이나 규제 적합성을 보장하지 않습니다.

### [lh2poolx](https://github.com/lyullee/lh2poolx)

선언한 시간 구간의 준정상 액체수소 풀 증발 소스항을 계산합니다. 방출·압력·침착 분율 경로 또는 관측 footprint 경로에 플래시·지면 전도·열유속 제한을 적용합니다. 충돌 면적·미지 침착률·시간별 풀 재고를 예측하는 모델은 아닙니다.

### [DynamicLH2PoolX](https://github.com/lyullee/DynamicLH2PoolX)

지면에 도달한 DeclaredInflow 이력으로 축대칭 액층 퍼짐·증발·액체 재고·질량수지를 계산합니다. 제한된 Stage C 범위에서 보존·수렴과 JUEL/HSE 비교를 기록합니다. 제트 충돌·경사·장애물·대기 확산은 범위 밖이며 HSE 전체 팽창·수축 궤적을 재현했다는 주장은 하지 않습니다.

### [pifira](https://github.com/lyullee/pifira)

LPG 탱크 압력 상승과 벽 온도에서 열유입·유효 화염 접촉면적·열유속을 역해석합니다. LH₂ 오르토–파라 열역학, 조성 진단, 문헌 반응속도와 HEOS 노즐 유틸리티도 제공합니다. 원본 검증 출처와 한계를 기록하며 실험 데이터 자체는 재배포하지 않습니다.

### [lh2-psv-tno-risk](https://github.com/lyullee/lh2-psv-tno-risk)

액체수소 탱크의 자체가압→PSV 개폐·방출→플래시·벤트 열상태→TNO 기반 화재·확산 지표를 연결한 연구 아카이브입니다. 공개 결과 읽기·조건부 위험면적·경로 분류와 그림 재생성을 제공합니다. 상류 탱크·내부 TNO 전체 솔버나 인증된 PSV 설계 도구는 아닙니다.

### [materials-corrosion-toolkit](https://github.com/lyullee/materials-corrosion-toolkit)

재료·부식·전기화학·확산·구조 건전성·제작/용접·검사를 위한 독립 Python 모듈입니다. 입력·단위·근거·결과 상태를 엄격한 계약으로 연결합니다.

- Python 3.11+, 원본 코드 MIT, import `matintegrity`; 소스 메타데이터의 연구용 알파 버전은 0.1.0a1입니다. [PyPI 0.1.0a1](https://pypi.org/project/materials-corrosion-toolkit/0.1.0a1/)·[GitHub 릴리스](https://github.com/lyullee/materials-corrosion-toolkit/releases/tag/v0.1.0a1)·[Zenodo 기록](https://doi.org/10.5281/zenodo.23899598)이 공개됐으며 레지스트리 공개와 DOI 메타데이터를 확인했습니다. 선택적 과학·물성 공급자와 외부 자료는 별도 설치·권리 확인이 필요합니다.
- [기록된 한계](https://github.com/lyullee/materials-corrosion-toolkit/blob/main/docs/RELEASE_STATUS_KO.md): 등록 API 757개에는 자료·워크플로 도구가 포함되며 핵심 계산군은 63개입니다. 감사 대상 핵심 API 230/232개가 계산됐고 2개는 외부 근거 보류입니다. 설치 wheel 수치 시험 59건 통과와 별개로 Ruff 지적 885건 및 전체 예제 포함 검사 1건이 미해결입니다. 집계는 중복되며 독립 물리 검증 수가 아닙니다. 자동 설계 합격·결정론적 손상의 고장확률 변환·현장 적격성을 주장하지 않으며 여기서 검사를 재실행하지 않았습니다.

### [hydrogen-local-energetics](https://github.com/lyullee/hydrogen-local-energetics)

수소 국소 에너지와 격자 지배 이동성의 재현 자료입니다. Quantum ESPRESSO 32개 입출력 쌍, MACE-OMat-0/CHGNet 배열·분석·그림·의사퍼텐셜과 체크섬을 제공합니다. 외부 모델 가중치 없이 그림을 재현하지만 CHGNet NEB 생성 전용 스크립트는 보존되지 않았습니다.

### [qsafety-qae](https://github.com/lyullee/qsafety-qae)

유한 혼합 안전·신뢰성 확률에서 정확 가중합·Monte Carlo·이상적 최대우도 QAE를 비교합니다. NumPy 코어, CSV/CLI, Qiskit·Grover·Aer 검증과 선택적 IBM 실행을 제공합니다. 같은 오라클 질의 예산을 비교하며 이상적 결과를 하드웨어 양자 우위와 구분합니다. [DOI](https://doi.org/10.1016/j.jlp.2026.106263)

### [psa-qae-resource-audit](https://github.com/lyullee/psa-qae-resource-audit)

수소 PSA/막 공정의 압력 일관성과 재생 여유를 확률 사건·양자 자원 감사에 연결합니다. 공개 holdout·적분기·DWSIM 비교와 10비트 오라클 자원을 기록합니다. IBM 7큐비트·2비트 축소 사건의 64입력 시험은 coherent QAE나 전체 산술 회로 실행이 아니며 통합 장치 실험은 남은 과제입니다.

### [nbcp-magnetocaloric-quantum-spectral-flow](https://github.com/lyullee/nbcp-magnetocaloric-quantum-spectral-flow)

Na₂BaCo(PO₄)₂ 자기냉각 소재의 상호작용·시료 형상·모델 불확실성이 극저온 냉각 판단에 미치는 영향을 연구합니다. 공개 데이터, N=12/N=18 클러스터와 Python/Octave 비교 후 양자 spectral-flow를 평가합니다. IBM 6큐비트 시험은 엔트로피 보정 부호만 통과했으며 크기 정량 검증·벌크 해·양자 우위를 주장하지 않습니다.

## 연락 및 연구 활용

**주 이메일: [lyullee@gmail.com](mailto:lyullee@gmail.com)** · 보조 이메일: [lyullee@kgs.or.kr](mailto:lyullee@kgs.or.kr) · [Google Scholar](https://scholar.google.com/citations?user=WZn0QQwAAAAJ)

연구 협업 및 과학 소프트웨어 관련 연락을 환영합니다. 재사용 전 각 저장소의 라이선스, 인용 정보/DOI, 데이터 정책과 검증 범위를 확인해 주세요. 연구용 안전 결과를 독립적으로 인증하는 프로필은 아닙니다.
