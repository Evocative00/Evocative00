<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Evocative00/Evocative00/refs/heads/main/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/Evocative00/Evocative00/refs/heads/main/assets/banner-light.svg" width="100%" alt="고상준">
</picture>

## 삼육동행

삼육대 학생총회에 참석하는 학생들의 교통비를 동문과 시민이 나눠 후원하는 서비스입니다.  
기획부터 배포까지 주도했고, React와 Cloudflare Workers로 재학 인증과 정산을 구현했습니다.

캡처 배율에 따라 ‘재학’이라는 글자를 놓치는 경우가 있어, 여러 크기의 글자와 대조하도록 바꿨습니다.  
재학 상태를 재현한 합성 화면 1,512장 중 자동 승인 건수가 **39건에서 1,285건**으로 늘었습니다.

**[서비스 열기 ↗](https://sudonghaeng.kr/)** · [코드](https://github.com/Evocative00/Sahmyook-Unity) · [인증 테스트](https://github.com/Evocative00/Sahmyook-Unity/pull/29) · [정산 과정](https://github.com/Evocative00/Sahmyook-Unity/blob/main/docs/DEVELOPMENT.md)

## 다른 프로젝트

**[안경원 렌즈 상담](https://github.com/Evocative00/Optical-shop-automation)**　`React` `TypeScript`  
단골 안경원에 직접 제안해 앱 설치 없이 문자로 렌즈 재고를 묻는 [웹 시제품](https://github.com/Evocative00/Optical-shop-automation#한-건의-요청이-전달되는-과정)을 만들었습니다.

**[PC 업그레이드 실험실](https://github.com/Evocative00/pc-upgrade-lab)**　`Spring Boot` `MySQL`  
5인 팀을 이끌며 PC 사양 수집 기능을 만들고, 검사에서 빠진 부품까지 [‘호환’으로 표시되던 오류](https://github.com/Evocative00/pc-upgrade-lab/commit/2eb8c52bbf32e602c8bb1354b4b636f2f5c788dc)를 고쳤습니다.

**[보행자 탐지 연구](https://github.com/Evocative00/urban-crowd-vision-dev)**　`Python` `YOLO11`  
공개 영상 24프레임에 보행자를 직접 표시하고, YOLO의 [혼잡도별 탐지 결과](https://github.com/Evocative00/urban-crowd-vision-dev#사람이-많을-때-모델은-얼마나-놓쳤나)를 비교했습니다.
