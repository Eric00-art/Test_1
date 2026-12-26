# 2027 연봉·성과급 실수령액 계산기 — 런치 가이드

빌드 도구 없이 **`index.html` 한 파일**로 동작하는 정적 웹앱입니다. 모든 CSS/JS가 인라인이라 파일만 올리면 바로 서비스됩니다.

```
salary-calc-2027-deploy/  (GitHub 저장소 Test_1 → Cloudflare Workers "salary2027" — https://salary2027.krcalc.workers.dev/)
├── index.html      # 계산기 본체 (연봉·성과급·연봉별 한눈표·FAQ·요율 근거·가이드 안내·광고/제휴 자리)
├── guide.html      # 2027 연봉·성과급·연말정산 실무 가이드
├── about.html      # 사이트 소개 및 계산 기준(요율과 출처)
├── privacy.html    # 개인정보처리방침
├── contact.html    # 문의 및 오류 제보
├── robots.txt
├── sitemap.xml     # 위 5개 페이지 URL 등록
├── .nojekyll       # GitHub Pages Jekyll 처리 비활성화
└── README.md
```

기준 확인일: **2026-12-26**

---

## 1. 무료 호스팅 배포 3단계

현재 `index.html`, `guide.html`, `about.html`, `privacy.html`, `contact.html`, `robots.txt`, `sitemap.xml`의 canonical·OG·JSON-LD·sitemap 주소는 Cloudflare Workers 배포 주소인 `https://salary2027.krcalc.workers.dev/`로 설정되어 있습니다. 다른 호스팅이나 커스텀 도메인으로 옮길 때는 이 파일들의 주소를 새 도메인으로 모두 바꾸세요.

> **URL 형식 참고**: Cloudflare Workers 정적 자산은 `/guide.html`을 확장자 없는 `/guide`로 자동 리다이렉트(307)합니다. 그래서 새 페이지 4개의 canonical·og:url·JSON-LD·sitemap 주소는 최종 200 주소인 `/guide`, `/about`, `/privacy`, `/contact`로 적어 두었습니다. 페이지 간 링크(`guide.html`, `about.html` …)는 그대로 두어도 리다이렉트를 거쳐 열리고, GitHub Pages처럼 `.html`만 제공하는 호스팅으로 옮길 때 바로 동작합니다.

### Cloudflare Workers (현재 배포)
1. GitHub 저장소 `Test_1`의 `main` 브랜치가 Cloudflare Workers & Pages의 Worker **`salary2027`**(계정 workers.dev 서브도메인 `krcalc.workers.dev`)에 Workers Builds로 연결되어 있습니다. 배포 명령 `npx wrangler deploy`(빌드 명령 없음, 루트 `.`, 정적 자산 전용)입니다.
2. `main`에 푸시하면 자동으로 빌드·배포되어 `https://salary2027.krcalc.workers.dev/` 에 반영됩니다.
3. 계정의 workers.dev 서브도메인은 Workers & Pages → Account details → Subdomain에서 바꿀 수 있습니다. 서브도메인을 바꾸면 모든 workers.dev 주소가 함께 바뀌므로 세 파일의 주소도 같이 고치세요.

### Cloudflare Pages (추천 — 무료·빠름·커스텀 도메인 무료)
1. Cloudflare 대시보드 → **Workers & Pages → Create → Pages**에서 `Direct Upload`(폴더 통째 업로드) 또는 `Connect to Git`을 선택합니다.
2. 프로젝트 이름을 정하고, `salary-calc-2027-deploy` 폴더의 파일 4개를 업로드합니다. (Git 연결 시: 빌드 명령 비움, 출력 디렉터리 `.`)
3. **Deploy** → `https://<프로젝트>.pages.dev` 주소가 나오면 끝. **Custom domains**에서 쓴 도메인을 연결합니다.

### GitHub Pages
1. GitHub에서 새 저장소(예: `Test_1`)를 만들고 `index.html`, `robots.txt`, `sitemap.xml`을 저장소 루트에 업로드합니다.
2. 저장소 **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
3. `https://<사용자>.github.io/<저장소>/` 주소로 열립니다. 이 저장소는 현재 Cloudflare Workers(`https://salary2027.krcalc.workers.dev/`)로 배포 중이며, canonical·og:url·JSON-LD·sitemap 주소도 그 주소로 설정되어 있습니다. GitHub Pages로 옮길 때는 세 파일의 주소를 해당 주소로 모두 바꾸세요. (앱 내부 링크는 상대 경로·해시만 쓰므로 그대로 동작)

### Vercel
1. Vercel 대시보드 → **Add New… → Project → Import Git Repository**(또는 Deploy without Git으로 폴더 끌어다 놓기).
2. Framework Preset: **Other**, Root Directory: 저장소 루트, Build Command/Output Directory: 비움(`.`).
3. **Deploy** → 커스텀 도메인은 **Settings → Domains**에서 연결합니다.

> 배포 후 확인: 모바일에서 탭 3개(연봉/성과급/한눈표)가 바뀌는지, 연봉 입력 시 숫자가 바로 갱신되는지, 새로고침해도 결과가 유지되는지(`?salary=5000` 같은 파라미터로 공유 가능) 보세요.

---

## 2. 검색 등록 (SEO)

### Google Search Console
1. https://search.google.com/search-console → **속성 추가 → URL 접두어**에 배포 주소 입력.
2. 소유권 확인: **HTML 태그** 방식을 고르면 `<meta name="google-site-verification" …>` 코드를 줍니다. `index.html`의 `<head>` 안에 붙여 넣고 재배포한 뒤 **확인**.
3. **Sitemaps**에 `sitemap.xml` 입력 → 제출.
4. **URL 검사**에 메인 주소를 넣고 **색인 요청**. 보통 몇 시간~며칠 내 반영됩니다.

### 네이버 서치어드바이저
1. https://searchadvisor.naver.com → **웹마스터 도구 → 사이트 등록**에 배포 주소 입력.
2. 소유확인: **HTML 태그**의 `<meta name="naver-site-verification" content="…">`를 `index.html` `<head>`에 붙여 넣고 재배포 → **소유확인**.
3. **요청 → 웹페이지 수집**에서 메인 URL 수집 요청 → **사이트맵 제출**에 `sitemap.xml` 입력.
4. **검색 노출 → 사이트 최적화**에서 대표 제목·설명(메타 description)이 그대로 잡혔는지 확인합니다.

> 검색 유입 키워드: "2027 연봉 실수령액", "2027 연봉 실수령액 계산기", "성과급 실수령액", "연봉 5000 실수령액", "2027 4대보험 요율". 제목·설명·FAQ 문항에 이 키워드를 이미 배치해 두었습니다.

---

## 3. 구글 애드센스 연결·승인 팁

1. **애드센스 사이트 추가**: https://adsense.google.com → **사이트 → 사이트 추가**에 배포 도메인 입력 → 소유권 확인 코드(AdSense 스크립트)를 받습니다.
2. `index.html` `<head>`의 **주석 처리된 AdSense 스크립트**를 풀고 `ca-pub-XXXXXXXXXXXXXXXX`을 본인 ID로 바꿉니다.
3. **ads.txt 추가**(승인에 도움이 됩니다): `ads.txt` 파일을 만들어 루트( 같은 폴더)에 두세요.
   ```
   google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0
   ```
4. 승인 후 광고 자리 활성화:
   - `app-config` 스크립트의 `SHOW_AD_PLACEHOLDERS = true` → **`false`** 로 변경 (미리보기 박스가 사라집니다)
   - 각 `ad-slot` 안의 **주석 처리된 `<ins class="adsbygoogle">` + `<script>`** 주석을 풀고 `data-ad-client`(ca-pub-…), `data-ad-slot`(광고 단위 ID)을 실제 값으로 교체 — 자리는 상단/본문 중간/하단 3곳입니다.

**승인 팁**
- 승인 신청 전에는 `SHOW_AD_PLACEHOLDERS = false`로 두세요. "광고 영역 미리보기" 배지가 보이는 상태로 신청하면 "콘텐츠가 아닌 광고 자리"로 오해받기 쉽습니다.
- 이 저장소에는 **`privacy.html`(개인정보처리방침), `about.html`(사이트 소개·계산 기준), `contact.html`(문의), `guide.html`(세금·절세 가이드)**가 이미 포함되어 있고, `index.html` 푸터와 가이드 안내 섹션에서 모두 연결됩니다.
- 문의 창구는 구글 폼(`https://docs.google.com/forms/d/e/1FAIpQLSeVKTJ0Toxh_OGLKiWPZYSPu5QyQ_KDLjIx_e9ns1TO6C7dkA/viewform`)으로 연결되어 있습니다. 폼을 바꾸면 `contact.html`·`privacy.html`의 링크를 함께 고치세요.
- 트래픽이 0인 새 도메인은 거절될 수 있습니다. 검색 등록·색인 후 2~4주 방문자가 쌓인 뒤 신청하는 것이 안전합니다. 거절 사유가 "가치가 낮은 콘텐츠"라면 FAQ를 실제 질문 기준으로 2~3개 보강하세요.

---

## 4. 제휴 링크 교체

`index.html`에서 `data-affiliate-url`을 검색하면 **2개**가 나옵니다(연금저축·IRP 세액공제 / 직장인 카드·CMA·예금).

1. 각 `<a class="aff-card" href="#" data-affiliate-url="https://YOUR-AFFILIATE-LINK.example/...">`의 `href="#"`을 **실제 제휴 URL**로 바꿉니다.
2. `rel="sponsored nofollow noopener"`와 `target="_blank"`는 그대로 두세요(광고 링크 표시·보안).
3. 상단의 `제휴(광고) 링크 자리 · 실제 URL로 교체 필요` 배지를 지우고, 하단 `.aff-note` 문구도 실제 고지(예: "이 포스팅은 제휴를 통해 일정 수수료를 받을 수 있습니다")로 바꿉니다.
4. 카드 문구는 `aff-kicker` / `strong` / `aff-desc`를 자유롭게 바꾸면 됩니다.

> 어떤 제휴를 붙일지: 연금저축·IRP는 증권사·은행 제휴 프로그램(예: 토스·미래에셋·삼성 등), 카드·CMA는 카드사 제휴나 쿠팡파트너스·링크프라이스 같은 어필리에이트 네트워크를 쓰면 됩니다.

---

## 5. 확인된 요율·출처와 수정 위치 (2026-12-26 확인)

| 항목 | 2027년 적용값 | 상태 | 출처 |
|---|---|---|---|
| 국민연금 | 총 10.0% · 근로자 5.0% | 확정 | 국민연금법 부칙(법률 제20903호) · [국민연금공단](https://www.nps.or.kr/pnsinfo/ntpsklg/getOHAF0038M0.do) · [국민연금 온에어](https://www.npsonair.kr/advantages/3923) |
| 국민연금 기준소득월액 | 상한 659만원 / 하한 41만원 (2026.7~2027.6) | 확정(상반기) · 2027.7~ 미고시 | 보건복지부 고시 · [국민연금공단 안내](https://www.nps.or.kr/pnsinfo/ntpsklg/getOHAF0038M0.do) |
| 건강보험 | 총 7.19% · 근로자 3.595% (동결) | 확정 | 건정심 2026.9.8. 의결 · [정책브리핑](https://www.korea.kr/briefing/policyBriefingView.do?newsId=156780681) |
| 장기요양 | 0.9994% (건보료의 13.90%) · 근로자 0.4997% | 확정(2026.12.22. 국무회의 의결, 2027.1.1. 시행) | [이투데이 2026.12.22.](https://www.etoday.co.kr/news/view/2663614) |
| 고용보험(실업급여) | 총 1.8% · 근로자 0.9% | 현행 법령 · 2.0%(1.0%) 개정안은 시행령 공포 전 | 고용산재보험료징수법 시행령 제12조 · 고용노동부 입법예고 공고 제2026-450호 |
| 소득세율 | 6·15·24·35·38·40·42·45% (8구간) | 확정 | 소득세법 제55조 (법률 제22151호, 2026.12.22. 공포) |
| 근로소득공제 | 70/40/15/5/2% 구간, 한도 2,000만원 | 확정 | 소득세법 제47조 |
| 기본공제 | 1인당 150만원 · 배우자·부양가족 소득요건 300만원/총급여 750만원 | 확정(2027.1.1. 시행) | 소득세법 제50조 · 법률 제22151호 |
| 근로소득세액공제 | 55% / 71.5만+30%, 한도 74·66·50·20만원 | 확정 | 소득세법 제59조 |
| 자녀세액공제 | 1명 25만 · 2명 55만 · 3명+ 55만+40만/명 (2027년 귀속 10세 이상) | 확정 | 소득세법 제59조의2 (2026.4.21. 개정) |
| 표준세액공제 | 13만원 (보험료 특별소득공제와 택일) | 확정 | 소득세법 제59조의4 제9항 |
| 비과세 식대 | 월 20만원 | 확정 | 소득세법 제12조 제3호 러목 |
| 지방소득세 | 소득세의 10% | 확정 | 지방세법 제92조 |
| 월 원천징수 소득세 | 2026.2.27. 개정 간이세액표(별표 2) 산식으로 추정 | 추정 (2027년 표 미발표) | 소득세법 시행령 별표 2 · [국세청 안내](https://www.nts.go.kr/nts/cm/cntnts/cntntsView.do?cntntsId=7862) |

### 요율을 수정할 때
- `index.html`의 **`calc-core` 스크립트 안 `RATES` 객체** 한 곳만 고치면 연봉 계산·성과급 계산·한눈표가 모두 함께 바뀝니다.
  - `pension.employee`(국민연금 근로자), `pension.capMonthly/floorMonthly`(기준소득월액 상·하한)
  - `health.employee`(건강보험 근로자), `ltc.employee`(장기요양 근로자)
  - `employment.confirmedEmployee` / `proposedEmployee`
  - `brackets`(소득세율·누진공제), `basicDeductionPerPerson`, `standardTaxCredit`, `mealTaxFreeMonthly`, `childCredit`, `childWithholding`
- 화면의 **요율·근거 표**(`#rates` 섹션)와 상단 tagline, FAQ 문구도 같은 값으로 맞춰 주세요.
- **매년 바뀌는 것 체크리스트(12월 말~1월)**: ① 국민연금 요율·7월 상·하한 ② 건강보험·장기요양 요율 및 상·하한 고시 ③ 고용보험 시행령 공표 여부 ④ 2월 말 개정 간이세액표 → `childWithholding`·월 원천징수 산식 갱신 ⑤ 소득세법 개정(법률 공포 12월) ⑥ 비과세 식대·기본공제 등 공제 금액.
- 수정 후 `verify.py`를 다시 돌려 계산·문법·표 일치·FAQ 숫자를 확인하세요.

---

## 6. 검증 스크립트

`verify.py`는 로컬 작업 폴더에만 두는 검증용 스크립트로, 이 공개 저장소에는 포함하지 않았습니다.

```bash
pip install quickjs esprima
python3 verify.py
```

검사 항목: ① 인라인 JS 3개(설정·엔진·UI) 문법 ② JSON-LD(WebApplication·FAQPage)와 화면 FAQ 일치 ③ 3,500만/5,000만/8,000만/1억/1억 2,000만 + 성과급(1억+2,000만 등) 계산, NaN/Infinity·합계 불일치, 독립 Python 구현과 교차 검증 ④ 한눈표 ↔ 메인 계산 100% 일치 ⑤ 경계값(0원, 5억, 비과세 초과, 자녀 수 초과 등) ⑥ SEO 메타·광고 자리 3개·제휴 링크 2개 ⑦ robots.txt·sitemap.xml·README 문구 ⑧ FAQ 예시 숫자와 실제 계산값 대조.

---

## 7. 계산 방식 요약 · 면책

- **월 실수령액**: 세전 월급 − 4대보험(국민연금·건강보험·장기요양·고용보험) − 월 원천징수 소득세(간이세액표 산식) − 지방소득세(소득세의 10%).
- **연 실수령액(연말정산 후)**: 연간 급여 − 연간 4대보험 − 결정세액 − 지방소득세. 결정세액은 근로소득공제·기본공제·국민연금보험료 공제·(건강·장기요양·고용보험료 공제 vs 표준세액공제 13만원 중 유리한 쪽)·근로소득세액공제·자녀세액공제를 반영합니다. 신용카드·의료비·교육비·연금저축 등 추가 공제는 반영하지 않습니다.
- **성과급**: (a) 지급 시점 = 상여 원천징수(연간 소득을 월평균으로 환산한 간이세액표 산식 차이분) + 지방소득세 + 건강보험·장기요양·고용보험 추가분 (국민연금은 지급 시점 미원천) → 수령액. (b) 연간 합산 = 연말정산 결정세액 차이 + 지방소득세 차이 + 4대보험 차이(국민연금 포함) → 체감 세후 수령액.
- 이 계산기는 참고용 추정치이며 법적 효력이 없습니다. 실제 급여명세서·연말정산 금액은 회사 규정, 상여·수당 구성, 국민연금 기준소득월액 결정 시점, 추가 공제에 따라 달라집니다.
