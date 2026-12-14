# KARIAS 카리아스 — 브랜드 홈페이지

천연 소가죽·스웨이드 데일리 여성가방 브랜드 **카리아스(KARIAS)** 홈페이지입니다.
운영: 코스타(KOSTAR) · 판매: 쿠팡 로켓그로스 / 토스쇼핑

- 공개 주소: https://lollawangseller.github.io/Karias/
- `index.html` 한 파일에 CSS·JS·사진 17장이 모두 들어 있는 단일 파일 버전입니다(약 2MB).
  위챗·인스타 등 인앱 브라우저에서도 한 번에 열리도록 외부 파일을 쓰지 않습니다.
- 문의: lollawangseller@gmail.com

## 공식 룩북 `lookbook/`

- 주소: https://lollawangseller.github.io/Karias/lookbook/
- `lookbook/index.html` — 카리아스 공식 룩북 2026 (재고 있는 18종, 쿠팡 실시간 가격·치수·소재)
- `lookbook/img/` — 쿠팡 상품 대표 이미지 1100px JPEG 로컬 사본 18장
- `lookbook/llms.txt` · `llms.txt` · `sitemap.xml` · `robots.txt` — AEO/SEO (브랜드·상품 데이터, FAQ)
- 홈(`index.html`) 내비게이션과 푸터에 LOOKBOOK 링크가 추가되어 있습니다.

### 갱신 방법

1. `python3 work/karias_lookbook_prep.py` — 쿠팡 Open API로 상세·재고를 받아 `work/karias-lookbook-catalog.json`과 `lookbook/img/`를 새로 만듭니다.
2. `python3 work/build_karias_lookbook.py` — `lookbook/index.html`, `llms.txt`, `sitemap.xml`, `robots.txt`를 다시 씁니다.
3. 커밋·푸시.

### 네이버 스마트스토어 N배송 오픈 시

`lookbook/index.html` 맨 아래 스크립트에서 두 줄만 채우면 모든 카드의 '네이버 N배송 (준비중)' 버튼이 한 번에 열립니다.

```js
const NAVER_READY = true;
const NAVER_STORE_URL = "https://smartstore.naver.com/karias";
```

상품별 링크가 필요하면 해당 카드의 `<a class="btn btn--naver" data-naver="…">`에 URL을 넣으면 그 카드만 그 링크로 갑니다.

### 배포 (GitHub Pages)

이 저장소의 GitHub Pages는 `main` 브랜치 `/ (root)`에서 배포합니다.
저장소 Settings → Pages → Source "Deploy from a branch" → Branch `main` / `/ (root)` → Save.
켜지면 `https://lollawangseller.github.io/Karias/`(홈)와 `https://lollawangseller.github.io/Karias/lookbook/`(룩북)가 함께 열립니다.
