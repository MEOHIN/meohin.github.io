# MEOHIN — 공개 이력서 및 포트폴리오

Java/Spring Boot 웹 개발자 · Product Engineering 지향 **MEOHIN(홍민애)**의 공개 이력서 및 포트폴리오 정적 웹사이트 저장소입니다.

## 바로가기

- **이력서 (국문)**: https://meohin.github.io/
- **Resume (English)**: https://meohin.github.io/en/

## 포트폴리오 덱

각 폴더에는 국문(`index.html`), 영문(`en.html`) 슬라이드 덱과 시각 자료(`assets/`)가 포함되어 있습니다.

| 번호 | 프로젝트 | 경로 |
| --- | --- | --- |
| 00 | 종합 포트폴리오 (13장) | `portfolio/00_종합_포트폴리오/` |
| 01 | SSOUL (7장) | `portfolio/01_SSOUL/` |
| 02 | TimeTrainer (8장) | `portfolio/02_TimeTrainer/` |
| 03 | Threads 게시물 자동화 도구 (9장) | `portfolio/03_Threads_자동화도구/` |
| 04 | BOOKBOOK (8장) | `portfolio/04_BOOKBOOK/` |
| 05 | Grids & Circles (7장) | `portfolio/05_Grids_and_Circles/` |
| 06 | MEBOARD (6장) | `portfolio/06_MEBOARD/` |
| 07 | SBB / SpringBootBoard (6장) | `portfolio/07_SBB/` |
| 08 | 제조 현장 재고 관리 개선 (8장) | `portfolio/08_Inventory/` |
| 09 | VOICE-WORKLOG / 음성 업무일지 (9장) | `portfolio/09_voice-worklog/` |

## 저장소 구조

```text
.
├── index.html          # 국문 이력서 메인 페이지
├── en/index.html       # 영문 이력서 페이지
├── portfolio/          # 프로젝트별 국문·영문 포트폴리오 덱 (00 ~ 09)
├── assets/             # Open Graph 이미지 등 공용 정적 자원
├── 404.html            # 404 안내 페이지
├── favicon.ico         # 파비콘 (ICO)
├── favicon.svg         # 파비콘 (SVG)
├── llms.txt            # LLM/검색용 사이트 요약 문서
├── robots.txt          # 크롤러 설정
├── sitemap.xml         # 사이트맵
└── .nojekyll           # GitHub Pages Jekyll 비활성화 설정
```

## 특징

- 별도 빌드 도구 없이 순수 HTML/CSS/JS로 구성되어 GitHub Pages로 바로 배포됩니다.
- 기본 테마는 라이트 모드이며, 상단 토글 버튼으로 다크 모드 전환 및 `localStorage` 저장을 지원합니다.
- 이력서 및 포트폴리오 덱 모두 `@media print` 인쇄 스타일을 포함합니다.

## 연락처

- Email: hong-minae@naver.com
- GitHub: https://github.com/meohin
- 기술 블로그: https://blog.naver.com/meohin
