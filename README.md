# 주식회사 랜드3연구소 · LAND3 LAB — 소개·링크 허브

`land3lab.com` 대표 도메인에 연결하는 랜드3연구소 공식 소개 및 서비스 허브 페이지입니다.
빌드 도구 없이 정적 파일만으로 동작합니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 소개·서비스 링크 허브 (단일 페이지) |
| `styles.css` | 디자인 시스템 — 랜드3연구소 시그니처 컬러 주황 `#F77235` · 차콜 `#23292B` |
| `img/land3-icon.png` | 로고 아이콘 (파비콘 겸용) |
| `img/land3-logo.png` | 가로형 로고 |
| `img/og.png` | 소셜 공유 이미지 (1200×630) |

## 담긴 서비스

| 서비스 | 주소 | 분류 |
| --- | --- | --- |
| 중개 통합 앱 (비서 데스크) | https://junggae-app.vercel.app | 중개 실무 |
| 매통이 | https://land3lab.github.io/mrhomesga/callnote/ | 중개 실무 |
| 매찍이 | https://maejjigi-field.kilmoonsoo.chatgpt.site/ | 중개 실무 |
| 양성이 | https://yangseongi.land3lab.com | 분석 |
| 발축이 | https://balchuk.land3lab.com | 분석 · 3D |
| 재건동이 | https://land3lab.github.io/mrhomesga/ | 분석 |
| 재건둥이 | https://rsar-land3-jaeturi.ktma9028.workers.dev/ | 분석 |
| 경투리 | https://gyeongturi-rsar-land3.kilmoonsoo.chatgpt.site/ | 분석 |
| 동문이 | https://rsa-dongmuni.vercel.app | 동문회 |

## 배포

Vercel에서 이 저장소를 가져와 Framework Preset을 **Other**로 두면 `index.html`이 그대로 배포됩니다.
`land3lab.com` 도메인은 Vercel 프로젝트의 Domains에서 연결합니다.

## 수정

- 서비스 카드 추가·삭제: `index.html`의 `<div class="grid" id="grid">` 안 `article.card` 복사 후
  `data-cat`(`work` · `analysis` · `community`), 제목, 설명, 링크만 바꾸면 됩니다.
- 카드 개수를 바꾸면 히어로의 `운영 중인 도구 9곳` 숫자와 `지금 열리는 도구 9` 표기도 함께 고칩니다.
- 색·간격은 `styles.css` 맨 위 `:root` 변수에서 조정합니다.
