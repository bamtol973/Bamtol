---
name: Bamtol-deals-site-design
description: 밤톨의 꿀템창고(bamtol973.github.io/Bamtol)의 디자인 시스템. 따뜻한 크림 종이 바탕에 앰버 오렌지 강조색을 얹은 카탈로그로, 쿠팡 꿀템 카드·검색·카테고리 칩·블로그가 한 몸처럼 보이게 한다. 구조(토큰 → 타이포그래피 → 컴포넌트 → 반응형)는 VoltAgent/awesome-design-md의 DESIGN.md 형식을 따랐고, 색·글꼴은 이 사이트의 실제 값이다.

colors:
  bg: "#FFFBF5"
  surface: "#FFFFFF"
  surface-soft: "#F7EFE4"
  ink: "#241A13"
  muted: "#7A6758"
  accent: "#C46D2D"
  accent-strong: "#A8551B"
  accent-soft: "#FDECE0"
  on-accent: "#FFFFFF"
  line: "rgba(36, 26, 19, 0.09)"
  dark-bg: "#17120E"
  dark-surface: "#221B16"
  dark-surface-soft: "#2D241E"
  dark-ink: "#F8EFE7"
  dark-muted: "#B6A395"
  dark-accent: "#E28743"
  dark-accent-strong: "#F29C58"
  dark-on-accent: "#1A1208"

typography:
  display:
    fontFamily: Jua
    fontSize: 26px
    lineHeight: 1.2
    letterSpacing: -0.02em
  section-title:
    fontFamily: Pretendard
    fontSize: 16px
    fontWeight: 800
  item-title:
    fontFamily: Pretendard
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1.35
  body-sm:
    fontFamily: Pretendard
    fontSize: 14px
    lineHeight: 1.5
  caption:
    fontFamily: Pretendard
    fontSize: 12.5px
  micro:
    fontFamily: Pretendard
    fontSize: 11px
    fontWeight: 700
  price:
    fontFamily: JetBrains Mono
    fontSize: 16px
    fontWeight: 800

rounded:
  card: 18px
  hero: 24px
  media: 14px
  control: 14px
  button: 10px
  badge: 6px
  pill: 9999px

spacing:
  xs: 6px
  sm: 10px
  md: 14px
  lg: 18px
  xl: 20px
  section: 28px

components:
  site-nav:
    background: "{colors.surface}"
    border: "1px solid {colors.line}"
    rounded: "{rounded.pill}"
    height: "48px"
  nav-link-active:
    background: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.pill}"
    minHeight: "38px"
  search-input:
    background: "{colors.surface}"
    border: "1px solid {colors.line}"
    rounded: "{rounded.control}"
    height: "48px"
  chip:
    background: "{colors.surface}"
    textColor: "{colors.muted}"
    border: "1px solid {colors.line}"
    rounded: "{rounded.pill}"
    minHeight: "40px"
  chip-active:
    background: "{colors.accent}"
    textColor: "{colors.on-accent}"
  card:
    background: "{colors.surface}"
    border: "1px solid {colors.line}"
    rounded: "{rounded.card}"
    padding: "14px"
    shadow: "0 10px 28px rgba(68, 40, 16, 0.08)"
  thumb:
    rounded: "{rounded.media}"
    size: "92px"
  ep-badge:
    background: "{colors.accent-soft}"
    textColor: "{colors.accent-strong}"
    rounded: "{rounded.badge}"
    fontSize: "11px"
  buy-btn:
    background: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.button}"
    minHeight: "40px"
    padding: "8px 14px"
---

# 밤톨의 꿀템창고 디자인 시스템

## Overview

유튜브 쇼츠에서 소개한 쿠팡 꿀템을 모아 보는 카탈로그다. 화면의 목적은 **찾고 바로 사러 가는 것** 하나뿐이라, 장식보다 대비와 밀도를 앞세운다. 따뜻한 크림 종이(`{colors.bg}`) 위에 흰 카드(`{colors.surface}`)를 얹고, 살구빛 강조색(`{colors.accent}`)을 가격·구매 버튼·선택된 칩에만 쓴다. 강조색은 한 화면에 한두 곳, 나머지는 무채색에 가까운 갈색 계열(`{colors.ink}`, `{colors.muted}`)로 눕힌다.

감성은 "동네 문구점 진열대"에 가깝다. 각진 표 대신 둥근 카드, 검정 대신 갈색 잉크, 파랑 링크 대신 주황 알약 버튼. 그래서 정보 밀도가 높은 목록인데도 딱딱하지 않다.

- 크림 바탕 + 살구 오렌지 단일 강조색
- 제목은 Jua(둥근 손글씨체), 본문은 Pretendard
- 가격만 JetBrains Mono로 숫자 폭 고정
- 카드·칩·버튼 모두 모바일 40px 이상 터치 타깃
- `blog/`와 같은 `.site-nav` 규격을 공유해 사이트가 한 몸처럼 보인다

## Colors

- **Cream paper (`{colors.bg}`)**: 페이지 바탕. 상단에 아주 옅은 방사형 그라데이션 2겹으로 빛을 얹는다.
- **Surface (`{colors.surface}`)**: 카드, 네비게이션, 입력창. 순백이지만 바탕이 크림이라 살짝 따뜻하게 읽힌다.
- **Surface soft (`{colors.surface-soft}`)**: 소셜 버튼, 썸네일 바탕.
- **Ink (`{colors.ink}`)**: 제목과 가격. 순수 검정을 쓰지 않아 눈이 편하다.
- **Muted (`{colors.muted}`)**: 설명, 카운트, 푸터.
- **Accent (`{colors.accent}`)** / **Accent strong (`{colors.accent-strong}`)**: 강조·포인트. 버튼 바탕에는 accent, 작은 배지 글자에는 accent-strong을 쓴다.
- **Accent soft (`{colors.accent-soft}`)**: 배지 바탕, 포커스 링.
- **Line (`{colors.line}`)**: 1px 테두리와 구분선. 먹색 9% 투명도라 어느 바탕에서도 튀지 않는다.
- 다크 모드에서는 바탕이 초콜릿색(`{colors.dark-bg}`)으로 뒤집히고 강조색이 한 단 밝아진다(`{colors.dark-accent}`). 강조색 위 글자는 흰색 대신 어두운 색(`{colors.dark-on-accent}`)을 써서 대비를 지킨다.

## Typography

| 토큰 | 크기 | 굵기 | 쓰임 |
|---|---|---|---|
| `{typography.display}` | 26px | 400 (Jua) | 사이트 제목 |
| `{typography.section-title}` | 16px | 800 | "영상 속 꿀템 모음" |
| `{typography.item-title}` | 15px | 700 | 상품명 (2줄 말줄임) |
| `{typography.body-sm}` | 14px | 400 | 소개 문장 |
| `{typography.caption}` | 12.5px | 400 | 할인·정가 설명 |
| `{typography.micro}` | 11px | 700 | EP 배지, 카테고리 |
| `{typography.price}` | 16px | 800 (JetBrains Mono) | 가격 |

원칙: 제목만 Jua, 나머지는 Pretendard. 숫자가 나란히 서는 가격만 고정폭. 본문은 13px 아래로 내려가지 않는다.

## Layout

- 컨테이너 최대 840px, 좌우 16px 여백, 카드 사이 12px.
- 620px 이상에서 목록이 2열.
- 세로 리듬: 네비 18px → 히어로 → 조작부 18px → 섹션 머리 20/12px → 목록 → 푸터 28px.

## Elevation

| 레벨 | 처리 | 쓰임 |
|---|---|---|
| 0 | 테두리만 | 칩, 배지 |
| 1 | `0 4px 14px rgba(68,40,16,.05)` | 네비게이션 |
| 2 | `0 10px 28px rgba(68,40,16,.08)` | 카드 |

그림자는 갈색 계열로 틴트해 크림 바탕에서 회색으로 뜨지 않게 한다.

## Components

- **site-nav**: 흰 알약 바. 왼쪽 브랜드(점 + "밤톨"), 오른쪽 링크 2개(꿀템 모아보기 / 이슈·블로그). 현재 페이지 링크만 accent 알약.
- **hero**: 흰 카드 안에 아바타 78px, Jua 제목, 핸들, 소개 2줄, 소셜 버튼 2개.
- **search-input**: 48px 높이, 왼쪽 돋보기. 포커스 시 accent 테두리 + accent-soft 3px 링.
- **chip**: 카테고리 필터. 가로 스크롤, 40px 높이, 선택 시 accent 알약.
- **card**: 썸네일 92px + 본문. 본문은 EP 배지·카테고리 → 상품명 2줄 → 할인 설명 1줄 → 가격 + "쿠팡 보기".
- **buy-btn**: accent 바탕 10px 라운드. 링크는 항상 `rel="noopener"`.
- **empty**: 점선 테두리 안내 카드.
- **footer**: 쿠팡 파트너스 고지와 가격 기준일. 문구는 지우거나 줄이지 않는다.

## Do's and Don'ts

- Do: 강조색은 가격·구매 버튼·선택된 칩에만.
- Do: 상품명은 2줄까지만, 그 아래 설명은 1줄 말줄임으로 카드 높이를 일정하게.
- Do: 터치 타깃은 40px 이상, 포커스는 `:focus-visible` 외곽선으로 보이게.
- Don't: 상품 링크·이미지 경로(`img/…`)·파트너스 고지 문구를 바꾸지 않는다.
- Don't: 카드에 그림자를 겹겹이 얹지 않는다(레벨 2 하나).
- Don't: Jua를 본문에 쓰지 않는다.

## Responsive

| 이름 | 폭 | 변화 |
|---|---|---|
| 모바일 | < 620px | 1열, 카드 썸네일 92px |
| 데스크톱 | ≥ 620px | 2열, 나머지 동일 |

- 상단 `env(safe-area-inset-bottom)`만큼 아래 여백을 둔다.
- 칩 줄은 옆으로 스크롤되며 페이지 전체가 가로로 밀리지 않는다.
- `data-wide`는 미니앱 뷰어에서 넓은 화면 레이아웃을 허용한다는 표시다.

## 유지보수 규칙

1. 상품을 추가할 때는 `PRODUCTS` 배열에 `ep / category / name / note / price / image / url` 7개 필드를 모두 채운다.
2. 이미지는 `img/`에 넣고 파일명을 소문자·하이픈으로 맞춘다.
3. 가격 기준일은 푸터 문구와 함께 갱신한다.
4. `index.html`을 고치면 `site/index.html`(미니앱 「밤톨의 꿀템창고」의 원본)도 같은 내용으로 맞춘다.
5. 이 문서의 토큰 이름을 바꾸면 CSS 변수 이름도 같이 바꾼다.
