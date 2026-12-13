# 밤톨의 이슈노트 — 블로그 운영 메모

GitHub Pages(`https://bamtol973.github.io/Bamtol/`)에 붙은 블로그입니다. 빌드 도구 없이 **정적 HTML 파일**만 올리면 바로 배포됩니다(Jekyll 꺼짐: 루트 `.nojekyll`).

## 구조

```
index.html                        꿀템 모아보기(특가) — 상단 SITE_NAV에 '이슈·블로그' 링크
blog/index.html                   글 목록
blog/korean-air-asiana-2026-12-17.html   글 상세
blog/blog.css                     블로그 공용 스타일 (색·폰트는 index.html과 동일)
blog/og/*.png                     OG 이미지 1200×630
blog/_template.html               새 글 템플릿 (noindex, 링크하지 않음)
sitemap.xml, robots.txt
```

## 지켜야 할 기본값

- **닉네임/글쓴이**: `밤톨` (byline, JSON-LD author 모두)
- **블로그 소개**: 방문자가 뭘 얻어 가는지 바로 보이게 — “생활에 바로 돈이 되는 최신 이슈·혜택·특가 정보를 핵심만 정리해 드립니다.”
- **문의·협업**: `bamtol.picks@gmail.com` (블로그 머리말·푸터·글 끝에 표기)
- **카테고리**: `이슈·생활경제`(이 블로그 글) / `자취·꿀템 특가`(특가 모음 `../`로 연결) 두 개만 유지한다. 빈 카테고리를 만들지 않는다.
- **가독성**: Pretendard(폴백 Noto Sans KR) 16px 안팎, 좌측 정렬, 줄간격 1.6 이상.

## 새 글 발행 순서

1. `blog/_template.html`을 복사해 `blog/{슬러그}.html`로 저장한다. 슬러그는 `주제-키워드-YYYY-MM-DD` 형식(예: `korean-air-asiana-2026-12-17`).
2. 채울 곳: `<title>`, `meta description`(80~120자), `canonical`, OG/Twitter 태그(`og:image` 포함), JSON-LD(`NewsArticle`), `h1`, 리드 문단, 3줄 요약, 목차, 본문 섹션, 태그.
3. OG 이미지: 1200×630 PNG를 `blog/og/{슬러그}.png`로 만든다. (PIL + `/usr/share/fonts/pickle-hwp/NotoSansCJKkr-Regular.ttf`, 배경 `#FFFBF5`, 강조 `#C46D2D`)
4. `blog/index.html`의 `.post-list` 맨 위에 카드 추가 → `.list-count`의 편수 갱신 → JSON-LD `blogPost` 배열에도 추가.
5. `sitemap.xml`에 `<url>` 추가(lastmod=발행일).
6. 커밋·푸시 후 `https://bamtol973.github.io/Bamtol/blog/{슬러그}.html`이 HTTP 200인지, Pages 빌드가 끝났는지 확인한다.

## 절대 지켜야 할 것

- **루트 `index.html`의 `<!-- SITE_NAV -->` 블록을 지우지 않는다.** 특가 페이지의 유일한 블로그 진입점이다.
- 특가 갱신 작업은 `site/index.html` → `github-site/` 복사 후 push 한다. 워크스페이스의 `site/index.html`에도 같은 네비게이션이 있어야 다음 갱신 때 링크가 사라지지 않는다.
- 글 본문은 공식 공지·보도자료로 확인한 사실만 쓴다. 날짜·비율·마감 시각은 원문과 대조하고, 확인 못 한 값은 쓰지 않는다.
- 하단에 특가 모음(`../`)으로 이어지는 `.deal-banner`를 두고, 글 끝에는 자료 기준·주의 문구를 남긴다.
