# CLAUDE.md — Smart Duty Free (면세점 가격 비교)

## 개요

브랜드명 + 상품명을 입력하면 **신라·롯데·신세계 인터넷면세점**에서 동일 상품의
할인율·가격을 조회해 비교 표로 보여주는 FastAPI 웹앱.

- 입력: 브랜드명(예: `Vedi Vero` 또는 `베디베로`), 상품명/모델(예: `VVCC25 / BR`)
- 출력: 면세점별 정가·할인율·판매가($)·판매가(원)·상품 링크 비교표 (최저가 강조, 품절 표시)

## 실행

```bash
cd smart_duty_free
pip install -r requirements.txt
python -m playwright install chromium      # 최초 1회 (신세계 조회용)
python -m uvicorn app.main:app --reload --port 8077
# http://127.0.0.1:8077
```

## 구조

| 파일 | 역할 |
|------|------|
| `app/main.py` | FastAPI 서버, `/api/compare?brand=&product=`, 3사 동시 조회·KRW 환산·정적 자산 캐시버스팅(`?v=mtime`) |
| `app/clients.py` | 3사 조회 클라이언트 + 상품 매칭 로직 |
| `app/templates/index.html` | 단일 페이지 UI (일괄 입력 textarea, 기본값 프리셋) |
| `app/static/style.css` | 항공편수·출국객수 대시보드와 동일 톤(네이비 `#0B2E5C` + 슬레이트 + Pretendard, footnote 푸터) |
| `app/static/app.js` | 일괄 입력 파싱 → 순차 조회 → 상품별 1행 표 렌더 + 엑셀(.xlsx) 다운로드 |

### UI 동작 (공기관 제출용 심플 양식)
- **일괄 비교 전용**: 한 줄=`상품명〈Tab〉브랜드명`, 순차 조회(신세계 Playwright 탓 건당 6~8초), 최대 20건, 진행표시는 "전체 비교" 버튼 옆
- **결과 표**: `상품명·브랜드명·면세가·신라/롯데/신세계 할인률·가격확인 링크` 7컬럼. 상품명·브랜드명은 입력값 그대로(줄바꿈 없음), 뱃지 없음
- **엑셀(.xlsx) 다운로드**: 서버(`/api/export`, openpyxl)에서 생성. 헤더 9컬럼 = `상품명·브랜드명·면세가·신라/롯데/신세계 할인률·신라/롯데/신세계 링크`. 웹 표처럼 **할인률(숫자만)과 '가격확인 링크'를 분리**(엑셀은 셀당 하이퍼링크 1개 제약 → 면세점별 링크 컬럼에 '바로가기'+하이퍼링크, 결측 시 `—`)

## 사이트별 조회 방식 (중요)

3사의 접근 난이도가 모두 다르다. 사이트 구조 변경 시 아래를 기준으로 디버깅한다.

| 면세점 | 방식 | 핵심 |
|--------|------|------|
| **롯데** | **지연 로그인(L.POINT/Playwright)** + HTTP GET (`curl_cffi`) | 검색 결과가 **서버 렌더링 HTML**. `kor.lottedfs.com/kr/search?comSearchWord=` → `ol#unitStyleList > li` 파싱. 상품 링크는 `onclick`의 `ga_adltCheckPrdDtlMove(prdNo,prdOptNo)`로 구성. **할인율은 상품에 따라 로그인 게이팅**(가려지면 "로그인 후 할인율 확인" 마커) → 아래 "롯데 지연 로그인" 참조 |

### 롯데 지연 로그인 (lazy login, `main.resolve_lotte`)
- **비로그인 우선 조회 → 매칭 & 할인율 가려짐일 때만 로그인 후 재조회.** 매 조회마다 무조건 선(先)로그인하던 eager 방식을 폐기(미보유·할인율 이미 노출·외국몰이 다수라 대부분 로그인 스킵).
- 판정 흐름: ① `peek_lotte_session`으로 로그인 유발 없이 캐시 세션 확인(있으면 그 쿠키로 바로 조회) → ② 비로그인 조회 → ③ 미보유(`best_match None`)·마커 없음·할인율 이미 노출이면 **로그인 스킵** → ④ 매칭됐고 할인율 가려짐(`_LOTTE_LOGIN_MARKER`)일 때만 `ensure_lotte_login` 후 재조회. 자격증명 없으면 정가만 반환 + UI "🔒 로그인 시" 힌트(`login_required`).

### 로그인 UI — 온디맨드 모달 (상시 패널 폐기)
- 상단 상시 로그인 패널·수동 로그인 버튼을 모두 제거. 상단엔 **로그인 상태 칩(`#login-chip`)만**(로그인 전엔 숨김 → `.login-bar`도 `:has()`로 여백 접힘). 실제 입력은 숨김 **모달(`#login-modal`)**. 로그인 진입점은 오직 결과표 "🔒 로그인 시" 힌트.
- 할인율이 가려진 행(`login_required`)의 "🔒 로그인 시"가 **클릭 가능** → **현재 결과에서 로그인이 필요한 몰 전부**를 모달에 표시(`openLoginModal(sites)`, sites="all"|"lotte"|"ssg"|배열, `.cred-row[data-site]` 토글). 필요 몰 집합은 `gatedShops`(Set)로 추적.
- 로그인 성공(`/api/login-reset`) 후 **모달에 "다시 조회"(`#cred-refetch-btn`) 버튼 노출**(자동 닫기·자동 재조회 아님) → 클릭 시 `refreshGatedRows()`가 **가려졌던 행만 제자리 재조회**(전체 재조회 회피, `cmp-row-${num}`+`exportRows[num-1]` 동기화, 세대 토큰 `batchGeneration`으로 새 배치와의 레이스 차단) 후 모달 닫음. 이미 로그인된 상태로 모달을 다시 열면 재로그인 없이 바로 "다시 조회"가 뜬다. 게이팅 판정 `gatedShopsOf`는 롯데·신세계 둘 다 검사.
- **신세계도 롯데와 동일하게 게이팅**: 향수·화장품 등은 회원 할인가를 로그인으로 가리고 카드에 롯데와 같은 `로그인 후 할인율 확인` 마커를 노출(주류는 익명으로 할인 노출). `_SSG_EXTRACT_JS`가 마커를 잡아 `_row_to_product`에서 `login_gated` 설정 → `login_required` 실림 → "🔒 로그인 시"(data-login-site=ssg) 클릭 시 신세계 모달. ⚠️ "신세계는 익명으로 다 나온다"는 주류만 본 오판이었고 향수 케이스(예 SKU 084613000114 / REF L41501)로 정정.
- 신세계 로그인은 Playwright 회원 로그인(`_ensure_login`, KISA 폼)이라 SSG 자격증명 필요(env 폴백 없음). 자격증명은 sessionStorage(탭 한정) + X-Lotte-*/X-Ssg-* 헤더.
- 실측: 롯데 KR은 마커가 대부분 페이지에 뜨지만 일부 상품은 **비로그인에도 공개 할인율 노출**(예 발렌타인·RB3025). 이때 익명 할인율 == 회원 할인율(동일)이라 로그인 스킵해도 정확도 손실 없음. 조말론·몽블랑·투미·입생로랑 등은 전부 가려져 로그인 필요. `fetch_lotte`는 `(products, login_gated)` 튜플 반환.
- 비밀번호 클라이언트 암호화(KISA)로 raw HTTP 로그인 복제 불가 → **Playwright로 L.POINT 로그인**(`kor.lps.lottedfs.com/kr/member/login`, `#loginLpId`+`#password`→`doLpointLogin('N')`) 후 `lottedfs.com` 세션 쿠키 수확해 `fetch_lotte`의 `curl_cffi`에 재사용(30분 캐시, `ensure_lotte_login`).
- **신세계용 Chromium(`_ssg_browser`) 공유** — 새 컨텍스트만 열어 로그인(메모리 900m 가드 내). 캡차 없음.
- 자격증명은 **환경변수 `LOTTE_ID`/`LOTTE_PW`**: 로컬은 `.env`(gitignore, `~/.config/jhawk/projects/dfprice.env`를 가리키는 링크 — 원본은 `~/.config/jhawk/dutyfree.env`), VPS는 `deploy/.env.dfprice`(docker `env_file`). 관리 절차: 워크스페이스 `공용/memory/secrets_index.md`. 미설정 시 비로그인으로 graceful fallback.
| **신라** | HTTP POST (`curl_cffi`) | `ajaxProducts`가 **JSON API**. 검색 페이지 GET으로 `CSRFToken`+쿠키 획득 후 POST. `userPrice.salePrice`(정가)/`discountPrice`(판매가)/`discountRate`, `code`로 링크 |
| **신세계** | **Playwright 헤드리스** | WAF(`FECAS` httpOnly 쿠키)가 일반 HTTP를 **406/403 차단**. 쿠키는 발급 브라우저 TLS 지문에 묶여 재사용 불가. **직접 URL 진입도 차단**되므로, 홈(`/kr/main/initMain`)에서 검색 폼(`#search`)을 `submit()`해 결과로 이동해야 통과. 브라우저 컨텍스트는 캐시 재사용 |

### 신세계 주의사항
- 헤드리스 탐지 회피: `--disable-blink-features=AutomationControlled` + `navigator.webdriver` 마스킹 필수.
- 직접 `goto(resultsTotal?query=...)` 는 403("연결 문제") → 반드시 폼 submit 경유.
- 첫 조회는 브라우저 기동 때문에 수 초 소요, 이후 컨텍스트 재사용으로 빨라짐.

## 상품 매칭 로직 (`clients.best_match`)

면세점마다 같은 모델의 표기가 다르고(신라·롯데 `파도바`, 신세계 `VVCC25`), **취급 품목도 달라 '해당 모델 미보유'가 흔하다**. 미보유 시 사이트는 부분일치로 무관한 상품을 잔뜩 반환하므로(`HTB12` 검색 → 롯데 `장생천 키즈 시럽`), **정밀도 우선**(틀린 가격보다 정직한 '조회 안 됨')으로 설계한다.

### 검색 키워드 (`main.choose_keyword`)
1. 상품명의 **모델코드(숫자 포함 영숫자 4자+, 예 `VVCC25`·`0RB3447001`)** 우선 — 보유처는 정확히 좁혀지고, 미보유면 `best_match`가 거른다.
2. 모델코드가 없으면 **가장 긴 토큰(`GUSSETED`·`CRESCENT` 등 고유 단어)** — 브랜드명보다 고유 단어로 검색해야 원하는 상품이 결과에 직접 들어온다.
3. 상품 토큰이 없으면 정제한 브랜드명.

### 후보 채택 (`clients.best_match`) — 정밀도 우선
- **모델코드가 상품명에 그대로 등장**(`model_hit`) → 채택(확실).
- 그 외엔 **브랜드 일치(동의어 포함) AND 식별 상품 토큰**이 있어야 채택. 둘 다 없으면 `None`(조회 안 됨).
- 모델코드 검색 결과가 **25개 이상(부분일치 폭발)**이면 `BR`·`50` 같은 2자 우연일치는 무시하고 3자+/강한 토큰을 요구.
- 상품 토큰에서 **브랜드 토큰은 제외**(브랜드명이 상품명에도 들어가면 오인됨).

### 브랜드 동의어 (`clients.BRAND_ALIASES`)
- 면세점은 영문 브랜드를 한글로 인덱싱(`RAYBAN`→`레이밴`) → 한↔영 교차 일치를 위한 사전. **새 브랜드는 여기 추가**.
- `_clean_brand`는 카테고리 접미사(`EYE`/`JEW`/`BAG` 등)·`(토산)` 괄호·기호를 제거해 브랜드 본명만 남긴다.
- `_norm`은 영문·숫자·**한글**만 남긴다(한글 상품명 매칭 필수).
- ※ 동명이브랜드 주의(`HUNTER` 아이웨어 vs 헌터 부츠) — 모델코드·상품 토큰 일치로 거른다.

## 몰(언어) 선택 — KR/CN/EN/JP (2026-07-11)

상단 토글로 조회 몰을 선택하면 3사 모두 해당 언어몰 기준으로 조회한다 (`/api/compare-by-sku?mall=`).
SKU·REF.NO가 언어 공통이라 같은 상품이 몰만 바뀌어 잡힌다. `clients.MALLS`가 단일 소스.

| 몰 | 신라 | 롯데 | 신세계 |
|----|------|------|--------|
| kr | m.shilladfs.com/estore/kr/ko | kor.lottedfs.com | ssgdfs.com/kr |
| cn | m.shilladutyfree.cn/estore/kr/zh | **chn.lottedfs.cn** (.cn 도메인) | ssgdfs.com/cn |
| en | …/kr/en | eng.lottedfs.com | ssgdfs.com/en |
| jp | …/kr/ja | jpn.lottedfs.com | **미운영** (`ssg_lang=None` → UI "미운영") |

- 롯데: 4개 몰 모두 `/kr/search?comSearchWord=` + `ol#unitStyleList` 동일 구조. **중문몰 할인 표기는 `4.7折` 형식**이라 외국몰은 할인율을 정가/판매가에서 직접 계산. 비로그인 마커("로그인 후 할인율 확인")는 국문이라 KR몰에서만 세션 만료 판정. 외국몰 `price03`은 현지통화라 KRW 환산에 사용 안 함.
- 신세계: 언어몰도 같은 검색 폼(`#totalSearch`/`#search`) submit 방식으로 WAF 통과. 로그인은 KR 페이지에서 1회(세션 공유).
- 매칭: 외국몰은 상품명 언어가 달라 영문 브랜드 우선 매칭 + REF.NO 정밀 검색(결과 ≤5)일 때 최상위 후보 채택 폴백.

## KRW 환산

- 롯데는 사이트가 정확한 원화를 제공 → 그대로 사용.
- 신라·신세계는 달러 판매가만 → 롯데가 제공한 환율로 환산(추정, UI에 `≈` 표기).

## 배포 메모 (미배포)

- VPS 배포 시 Playwright Chromium(ARM) 설치 필요(`playwright install chromium --with-deps`). 컨테이너 이미지가 커지므로(`mcr.microsoft.com/playwright` 베이스 권장) 신세계 조회 비중을 고려해 결정.
- 외부 사이트 구조에 의존하므로 셀렉터/엔드포인트 변경 시 깨질 수 있음 → 파서는 사이트별로 격리되어 한 곳이 실패해도 나머지는 표시됨(`errors` 필드).
