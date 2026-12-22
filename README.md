<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-light.svg" width="100%" alt="EVOCATIVE — Stay curious. Make things.">
</picture>

<p align="center"><sub>code &nbsp; / &nbsp; design &nbsp; / &nbsp; everyday discoveries</sub></p>

## 주요 프로젝트

반복되는 일을 줄이는 웹 도구를 만듭니다. 직접 사용자를 만나 필요한 기능을 정하고, 여러 사람이 동시에 조작하거나 데이터가 불완전할 때 어떤 결과가 나오는지 테스트합니다.

### [안경원 렌즈 재고 상담 자동화](https://github.com/Evocative00/Optical-shop-automation)

단골로 다니던 안경원에 렌즈 재고 문의를 전화 대신 문자로 받는 방식을 제안했습니다. 사장님의 요청을 반영해 별도 앱 없이 문자 링크로 상담을 요청하고 매장이 처리 상태를 기록하는 웹 시제품을 만들었습니다.

**React, TypeScript, Cloudflare D1, Playwright**<br>
[고객과 매장 화면](https://github.com/Evocative00/Optical-shop-automation#한-건의-요청이-전달되는-과정) · [중복 접수 검증](https://github.com/Evocative00/Optical-shop-automation/blob/main/lens-pilot/qa/online.cjs#L145-L161)

### [PC 업그레이드 실험실](https://github.com/Evocative00/pc-upgrade-lab)

5인 팀을 이끌며 PC 사양을 자동으로 수집하는 기능을 구현하고 부품 검색 화면을 API에 연결했습니다. 팀원 코드를 검토하면서 검사에서 빠진 부품까지 호환된다고 표시하는 오류를 고쳤습니다.

**React, TypeScript, Spring Boot, MySQL**<br>
[화면과 API 연동](https://github.com/Evocative00/pc-upgrade-lab/pull/15) · [호환성 표시 수정](https://github.com/Evocative00/pc-upgrade-lab/commit/2eb8c52bbf32e602c8bb1354b4b636f2f5c788dc) · [동시 수정 테스트](https://github.com/Evocative00/pc-upgrade-lab/blob/dev/backend/src/test/java/com/pcupgradelab/catalog/identity/CatalogIdentityBindingConcurrencyTests.java)

### [보행자 탐지와 군중 밀집도 분석](https://github.com/Evocative00/urban-crowd-vision-dev)

공개 교차로 영상에서 24프레임을 뽑아 수작업으로 확인한 사람 객체 1,491개와 YOLO의 탐지 결과를 비교했습니다. 선정한 모델이 놓친 470건 중 348건이 80명 이상인 6프레임에 집중됐습니다.

**Python, YOLO11**<br>
[모델 선정 과정](https://github.com/Evocative00/urban-crowd-vision-dev/blob/main/docs/experiments/EXP-001-mixkit-lowconf.md) · [밀도별 평가 결과](https://github.com/Evocative00/urban-crowd-vision-dev/blob/main/reports/metrics/V2_2_3_density_stratified_metrics.csv)
