# 에스테티아 첨단1호점 — 공식 홈페이지 (GitHub Pages 공개판)

광주광역시 광산구 임방울대로826번길 19-20, 보이저첨단 304호 **에스테티아 첨단1호점**의 공개 홈페이지입니다.
GitHub Pages 정적 호스팅에 그대로 올라가는 한 장짜리 사이트입니다.

- 공개 주소: <https://dmstjd82-dev.github.io/estethia-cheomdan/>
- 원본(미니앱 + Flask 백엔드)은 `estethia-cheomdan/` 폴더에 그대로 있습니다. 이 폴더는 그 사본에서 서버 기능만 걷어낸 정적 버전입니다.

## 폴더 구성

```
index.html                 페이지 한 장 (스크립트는 자체 포함, 폰트만 웹폰트로 로드)
columns.json               에디토리얼 칼럼 8편 (페이지가 이 파일을 읽어 그립니다 · 최신 2편은 index.html에도 정적으로 포함)
events.json                이달의 이벤트 내용 (매달 이 파일만 고치면 홈페이지의 이달의 이벤트가 바뀝니다)
robots.txt                 검색·AI 크롤러 허용 + sitemap 위치
sitemap.xml                사이트맵 (이미지 포함)
.nojekyll                  GitHub Pages가 Jekyll로 가공하지 않도록
images/                    매장·관리 사진, 프로모션 이미지
  ├─ hero-calm.jpg              히어로
  ├─ og-cover-1200x630.jpg      링크 공유용 대표 이미지 (Open Graph)
  ├─ contour-preview.mp4 / .gif 현장 미리보기 (mp4 실패 시 gif로 자동 대체)
  └─ …                          프로그램·이벤트·원장 이미지
```

## 폰트

미니앱에서는 앱이 Hahmlet·Pretendard·Bodoni Moda를 제공하지만 공개 웹에는 없습니다. 그래서 `index.html`의 `<head>`에서 같은 폰트를 웹폰트로 불러옵니다(Google Fonts의 Hahmlet·Bodoni Moda, jsDelivr의 Pretendard 가변 폰트). 차단된 환경에서도 시스템 폰트로 자동 대체되어 글자는 그대로 보입니다.

## 백엔드가 없는 부분은 이렇게 동작합니다

| 미니앱(원본) | 공개 정적판 |
|---|---|
| 상담 신청 → `POST api/inquiries` 저장 | **지점 구글 설문지(Google Forms)로 실제 전송**해 접수합니다. 설문지 ID `1xEuLuCPdKmrpSMk3RhCM5-OPG8dMs2KC93zbHnFHyp0` (소유: dmstjd82@gmail.com, 편집: https://docs.google.com/forms/d/1xEuLuCPdKmrpSMk3RhCM5-OPG8dMs2KC93zbHnFHyp0/edit). 전송이 실패하거나 응답을 확인하지 못하면 요약과 함께 `문자(010-9662-9104)`·`카카오톡 채널`·`전화 062-575-1117`·`네이버예약` 연결 버튼을 보여 줍니다. 접수 내용 확인은 `gog forms responses list 1xEuLuCPdKmrpSMk3RhCM5-OPG8dMs2KC93zbHnFHyp0` 또는 설문지 응답 탭에서 합니다. |
| 사장님 확인(PIN) 상담함 | 서버가 없어 제거했습니다. 홈페이지 상담 접수는 위 구글 설문지 응답에서 확인합니다. |
| 칼럼 `GET api/columns` | `columns.json` 파일을 그대로 읽습니다. 이 파일만 고쳐 커밋하면 새 글이 반영됩니다. |

## 시크릿 첫 방문 체험가 (재방문·외부 링크 전용)

- `index.html` 맨 아래 `<script>`의 `SECRET_OFFER_PRICES` 상수에서 금액을 고칩니다(1줄 수정).
  현재 값: 윤곽 관리 정가 120,000원 → 첫 방문 50% 60,000원 / 입체 윤곽 정가 150,000원 → 75,000원 / 신부 관리 정가 240,000원 → 120,000원.
- 노출 조건: `localStorage.es_visit_count`가 2 이상(재방문) **또는** URL에 `utm_source=...`, `from=...`, `offer=secret`이 있을 때만 배너·모달이 뜹니다. 1회차 직접 유입 화면에는 표시되지 않습니다.
- 상담 폼의 구글 설문지 `유입 정보(자동 기록)` 칸에 `visits=n`, `secret=재방문 시크릿 / 외부 링크(...)`가 자동으로 담기고, `상담 경로` 칸에도 `시크릿 체험가 · 재방문 시크릿 · <프로그램>`이 함께 기록됩니다.

## 이달의 이벤트 (매달 바꾸기)

홈페이지의 `이달의 이벤트` 칸은 `events.json` 한 파일을 읽어 그립니다. 다음 달에는 이 파일만 고쳐 커밋하면 됩니다.

- `visible`: `true`면 표시, `false`면 칸 전체를 숨김
- `eyebrow` / `title`: 영문 눈썹 문구와 제목(`이달의 이벤트`)
- `period`: 기간 표시 (예: `2026년 12월`)
- `subtitle`: 한 줄 부제
- `items`: 항목 배열 (`[{ "title": "...", "desc": "..." }]`)
- `note`: 하단 안내 문구
- `cta` / `ctaSub`: 버튼 (`label`, `href`, 상담 폼으로 보낼 때는 `program`·`source`)

`index.html` 안에도 같은 내용의 기본 폴백이 들어 있어 `events.json`을 읽지 못해도 칸이 비지 않습니다. 이벤트 문구는 `자세한 구성은 상담 시 안내`처럼 안내형으로만 적어 주세요.

## 고칠 때

- 문구·디자인은 `index.html` 한 파일에서 고칩니다. 저장하면 1~2분 안에 공개 주소에 반영됩니다.
- 하단 고정 바는 모든 화면 폭에서 `전화`(`tel:062-575-1117`)와 `네이버 예약` 버튼을 화면 아래에 고정합니다.
- 새 칼럼 글은 `columns.json`의 `columns` 배열 맨 앞에 추가합니다(`slug`, `date`, `tag`, `title`, `summary`, `body`).
- 도메인이 생기면 `index.html`의 `canonical`, `og:url`, `og:image`, `twitter:image`, JSON-LD의 `url`·`image`, 그리고 `robots.txt`·`sitemap.xml`의 주소를 함께 바꿔 주세요.

## 배포

```bash
git add -A && git commit -m "홈페이지 수정" && git push
```

`main` 브랜치 루트가 GitHub Pages로 배포됩니다.
