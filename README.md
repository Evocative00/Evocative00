<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Sang Jun KOH · Web &amp; Computer Vision">
</picture>

## 삼육동행

삼육대 학생총회에 참석하는 학생들의 교통비를 동문과 시민이 나눠 후원하는 서비스입니다.  
기획부터 배포까지 주도했고, React와 Cloudflare Workers로 재학 인증과 후원금 정산을 구현했습니다.

화면 배율에 따라 ‘재학’이라는 글자를 놓치는 문제를 발견해 여러 크기와 글꼴로 대조하도록 바꿨습니다.  
재학 상태를 재현한 합성 화면 1,512장 중 자동 승인 건수가 **39건에서 1,285건**으로 늘었습니다.

**[서비스 열기 ↗](https://sudonghaeng.kr/)** · [코드 보기](https://github.com/Evocative00/Sahmyook-Unity) · [재학 인증 테스트](https://github.com/Evocative00/Sahmyook-Unity/pull/29) · [후원금 정산 과정](https://github.com/Evocative00/Sahmyook-Unity/blob/main/docs/DEVELOPMENT.md)

## 다른 프로젝트

**[안경원 렌즈 상담](https://github.com/Evocative00/Optical-shop-automation)** · [고객과 매장 화면](https://github.com/Evocative00/Optical-shop-automation#한-건의-요청이-전달되는-과정)　<sub>React · TypeScript · Playwright</sub>  
단골 안경원에 직접 제안해 앱 설치 없이 문자로 렌즈 재고를 묻는 웹 시제품을 만들었습니다.

**[PC 업그레이드 실험실](https://github.com/Evocative00/pc-upgrade-lab)** · [호환성 표시 수정](https://github.com/Evocative00/pc-upgrade-lab/commit/2eb8c52bbf32e602c8bb1354b4b636f2f5c788dc)　<sub>Spring Boot · React · MySQL</sub>  
5인 팀을 이끌며 PC 사양 수집 기능을 만들고, 검사에서 빠진 부품이 ‘호환’으로 표시되는 오류를 고쳤습니다.

**[보행자 탐지 연구](https://github.com/Evocative00/urban-crowd-vision-dev)** · [혼잡도별 평가 결과](https://github.com/Evocative00/urban-crowd-vision-dev#사람이-많을-때-모델은-얼마나-놓쳤나)　<sub>Python · OpenCV · YOLO11</sub>  
공개 영상 24프레임에 보행자를 직접 표시하고, 혼잡도에 따라 YOLO가 놓친 인원을 비교했습니다.
