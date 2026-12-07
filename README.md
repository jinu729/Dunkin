# Dunkin · Responsive Web Publishing

**던킨 브랜드 웹사이트 퍼블리싱 학습 프로젝트**

브랜드 메인 페이지의 내비게이션, 프로모션 배너, 이벤트 및 메뉴 영역을 HTML/CSS와 jQuery로 구현한 정적 웹사이트입니다. 공식 브랜드 웹사이트가 아닌 비상업적 학습 프로젝트입니다.

## Tech Stack

HTML5 · CSS3 · JavaScript · jQuery 3.6.4 · bxSlider

## Implementation Highlights

| 구현 항목 | 구현 방식 |
| --- | --- |
| 데스크톱 내비게이션 | 다단계 서브메뉴 및 CSS 전환 효과 |
| 메인 배너 | bxSlider fade 모드, 3초 간격 자동 재생 설정 |
| 모바일 레이아웃 | 700px 이하에서 별도 모바일 CSS 적용 |
| 모바일 메뉴 | 고정 위치의 오버레이 및 메뉴 표시·닫기 UI 스타일 |
| 콘텐츠 영역 | 이벤트 및 브랜드 메뉴 구성 |

## Responsive Design

`index.html`에서 화면 너비가 700px 이하일 때 `css/m.css`를 불러오도록 설정합니다. 모바일 스타일은 헤더와 내비게이션의 너비, 메뉴 배치, 오버레이 UI를 조정합니다. 실제 메뉴 조작 및 모든 해상도에서의 동작은 별도 검증이 필요합니다.

## Source Code

- [메인 페이지 HTML](index.html)
- [기본 레이아웃](css/style.css)
- [모바일 스타일](css/m.css)
- [슬라이더 설정](js/index.js)
- `images/` — 화면 이미지 리소스

## Local Preview

저장소를 내려받은 뒤 `index.html`을 브라우저에서 열거나 VS Code Live Server로 실행합니다. 별도의 서버나 DB는 필요하지 않습니다.

## Scope & Next Steps

교육 과정 당시 작성한 정적 웹페이지입니다. 최신 브라우저에서의 모바일 메뉴 조작, 다양한 화면 너비, 키보드 접근성 및 슬라이더 제어는 추가 검증 대상으로 남아 있습니다. 브랜드명과 이미지의 권리는 각 권리자에게 있습니다.

[개발자 프로필](https://github.com/jinu729)
