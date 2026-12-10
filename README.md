# 내 돈 관리 앱 (My Money & Real Estate Scanners)

경환 님 전용 개인 도구 모음입니다. 휴대폰 브라우저에서 열고 **홈 화면에 추가**하면 앱처럼 쓸 수 있습니다.

- **홈(런처)**: `index.html`
- 🏠 **부동산 급매·경매 스캐너**: `realestate.html`
- 🛒 **소싱 마진 파인더**: `sourcing.html`
- ₿ **코인 조건 스캐너**: `crypto.html` (비트겟 Bitget 공개 API v2 · USDT 현물, 60초 자동 갱신)
- 🚀 **알트 급등·급락 스캐너**: `altcoin.html` (비트겟 USDT-M 선물 · 24h 급등락 TOP 20 · 15분/1시간 RSI · 30초 순간 급변동 · 초입 전조 · 카드 미니 차트 · 15분/1시간 캔들 차트 · 롱/숏 청산가 계산기)

## 데이터는 JSON으로 분리되어 있습니다

| 파일 | 내용 |
| --- | --- |
| `data/realestate.json` | 부동산 매물·경매 35건 (`updated_at`, `items[]`) |
| `data/sourcing.json` | 도매·최저가 상품 5개 + 제외 목록 (`updated_at`, `products[]`, `excluded[]`) |
| `data/summary.json` | 홈 ‘오늘의 핵심 요약’ 박스용 요약 (`resale`, `realestate.highlights`, `sourcing`) |

## 2026-12-10 보강

- **부동산**: 경매 카드에 오늘 날짜 기준 **D-day 배지**(D-7 이내는 빨강, 당일은 D-DAY) · 기일 지난 경매 자동 숨김 · `충북 청주` 지역 추가(덕일한마음 8건) · 안산 리베르 516호 신건 · 계산기 탭에 **단기임대 vs 일반 월세 비교**(월 순수익·연 실투자 수익률·역전 가동 주수까지).
- **소싱**: 1·2·3·5개 묶음별 **순마진 배지**와 `순마진 20%+만` 필터 · 묶음 순이익·마진 정렬 · 마이너스 8종은 `excluded`로 분리 · 계산기 ‘계산기로’가 최고 마진 묶음 기준으로 자동 입력.
- **홈**: 카드 위에 **오늘의 핵심 요약** 박스(7일 안 경매 D-day·신규 포착 건수·급매 스캔 통과 건수·부동산 핵심 변동).

`부동산`·`소싱` 앱 상단의 **새로고침** 버튼은 아래 주소를 캐시 없이 다시 받아 옵니다.

```
./data/realestate.json?t=<timestamp>
./data/sourcing.json?t=<timestamp>
```

받아 온 목록과 `updated_at`을 즉시 화면에 반영하고 `최신 목록을 불러왔습니다 (N건)` 토스트를 띄웁니다.
네트워크가 없거나 파일이 없으면 각 HTML에 내장된 목록(fallback)으로 그대로 동작합니다.

## 코인 스캐너 데이터 (비트겟 USDT)

브라우저에서 바로 호출합니다. `api.bitget.com`이 `Access-Control-Allow-Origin: *`를 내려주기 때문에 프록시가 필요 없습니다.

| 용도 | 주소 |
| --- | --- |
| 현물 티커 | `https://api.bitget.com/api/v2/spot/market/tickers?symbol=BTCUSDT` |
| 일봉 (100개) | `https://api.bitget.com/api/v2/spot/market/candles?symbol=BTCUSDT&granularity=1day&limit=100` |
| 60분봉 (200개) | `https://api.bitget.com/api/v2/spot/market/candles?symbol=BTCUSDT&granularity=1h&limit=200` |
| 환율 (1 USDT → 원) | `https://api.upbit.com/v1/ticker?markets=KRW-USDT` |

- 종목: BTCUSDT · ETHUSDT · SOLUSDT · XRPUSDT · DOGEUSDT
- 응답은 `{code:"00000", data:[...]}`이고, 캔들 배열은 `[시각, 시가, 고가, 저가, 종가, …]` · 오래된 봉이 앞입니다.
- 비트겟 일봉은 UTC+8 자정(한국시간 01:00)에서 시작하므로 업비트 일봉과 하루 경계가 다릅니다.

## 알트 급등·급락 스캐너 데이터 (비트겟 USDT-M 선물)

| 용도 | 주소 |
| --- | --- |
| 전체 선물 티커 (902종목) | `https://api.bitget.com/api/v2/mix/market/tickers?productType=USDT-FUTURES` |
| 계약 정보 (가격 자릿수·taker 수수료·펀딩 주기·`isRwa`) | `https://api.bitget.com/api/v2/mix/market/contracts?productType=USDT-FUTURES` |
| 15분봉 (RSI 100개) | `https://api.bitget.com/api/v2/mix/market/candles?symbol=BTCUSDT&productType=USDT-FUTURES&granularity=15m&limit=100` |
| 1시간봉 (RSI 100개) | `https://api.bitget.com/api/v2/mix/market/candles?symbol=BTCUSDT&productType=USDT-FUTURES&granularity=1H&limit=100` |

- 티커 필드: `lastPr`(현재가) · `change24h`(비율) · `usdtVolume`(24h 거래대금) · `fundingRate` · `high24h` · `low24h` · `holdingAmount`(미결제약정, 코인 수) · `markPrice`
- `isRwa: "YES"`는 주식·원자재 토큰화 상품(TSLA·NVDA·XAU 등)입니다. 앱의 **코인만 보기**가 이 값을 걸러 냅니다.
- 캔들 배열은 `[시각, 시가, 고가, 저가, 종가, 거래량, 거래대금]`, 오래된 봉이 앞입니다. RSI(14)는 브라우저에서 직접 계산합니다.
- 통신이 막히면 `crypto.html` 안의 저장 샘플(2026-12-02 비트겟 실제 시세)로 계산하고 화면에 **저장 샘플** 배지를 달아 알려 줍니다.

### 🎯 초입 전조 탭 (15분봉)

1. 현재 필터(코인만 보기·거래대금)를 통과한 종목 중 24시간 등락률이 **−8% ~ +8%**인 종목을 거래대금 순으로 **40개** 고릅니다.
2. 각 종목의 15분봉 40개(`granularity=15m&limit=40`)를 **4개씩 나눠** 조회합니다(2분 캐시).
3. 지표: **거래량 배수**(최근 2봉 최대 ÷ 직전 20봉 평균) · **볼린저 %B**(20, 2σ) · **15분 RSI(14)** · 마지막 봉 방향/윗꼬리.
4. 분류
   - 🚀 **급등 초입 전조(강한 전조)**: 24h −6~+8% + 거래량 2배↑ + (양봉 또는 %B ≥ 0.80) + RSI 40~68
   - 📉 **하락 초입 전조(강한 전조)**: 24h −8~+6% + 거래량 2배↑ + (음봉·긴 윗꼬리 또는 %B ≤ 0.20) + RSI 32~60
   - **초입 관심(근접 전조)**: 거래량 1.5~2배 구간에서 위 방향 조건을 만족(RSI 여유 ±4). 강한 전조가 2개 이하일 때만 아래에 붙습니다.
   - 윗꼬리가 40% 이상이면 양봉이어도 급등 신호로 치지 않습니다(돌파가 아니라 거절로 해석).
5. 윗 화면에 **전조 유형 필터**(전체 / 🚀 급등 전조 / 📉 하락 전조)가 있습니다.

### 📈 카드 미니 차트 · 🕯 캔들 차트

- **종목 카드**: 이미 받아 둔 15분봉 종가를 **최근 36봉 미니 스파크라인**(상승 초록 / 하락 빨강 + 면적 그라데이션)으로 그립니다. 봉이 아직 없으면 자리를 비워 두고, 받는 대로 채웁니다.
- **단기 지표 보기 시트**: 상단에 **15분봉 / 1시간봉** 전환 버튼과 캔들 차트를 그립니다.
  - 시가·고가·저가·종가(양봉 초록 · 음봉 빨강) + **볼린저밴드 20·2σ 상/중/하단** + **하단 거래량 막대** + **현재가 가로 점선과 우측 가격 축/가격표**
- 봉이 캐시에 없으면 시트를 여는 즉시 `candles?symbol=…&productType=USDT-FUTURES&granularity=15m|1H&limit=60`으로 조회합니다(90초 캐시). 전조 스캔에서 받아 둔 15분봉이 있으면 그걸 그대로 씁니다.
- 통신이 막혀 **저장 샘플**로 떨어져도, 저장된 24h 시가·고가·저가·현재가로 같은 종목·같은 주기면 항상 같은 모양의 **샘플 봉**을 만들어 차트를 보여 줍니다('샘플 봉' 표시).
- 차트는 외부 라이브러리 없이 **순수 SVG**로 그립니다.

## 데이터 갱신 방법

1. `data/realestate.json`(또는 `sourcing.json`)의 `items`/`products` 배열을 새 내용으로 바꿉니다.
2. `updated_at`을 `"YYYY-MM-DD HH:MM KST"` 형식으로 고칩니다.
3. 커밋·푸시합니다. (GitHub Pages가 1분 안에 반영)
4. 앱에서 **새로고침**을 누르면 새 목록이 바로 뜹니다. 앱 파일은 고칠 필요가 없습니다.

### realestate.json 항목 필드

`id, name, region(음성|안산|시흥|청주|기타), addr, m2, py, floor, type(deal|auction|tenant), price, ref, refLabel, market, marketLabel, occ, dep, rent, rentLabel, reserve, tax, link, linkLabel, source, note, risk(선택), added(선택: 새로 포착한 날 YYYY-MM-DD), auc{case,court,date,fail,bidDep}` — 금액 단위는 만원, `tax`만 %.

- `auc.date`는 반드시 `YYYY-MM-DD HH:MM` 형식으로 넣습니다. 카드의 **D-day 배지**와 홈의 **7일 안 경매**가 이 값으로 오늘 날짜 기준 자동 계산됩니다.
- 기일이 지난 경매(`auc.date`가 오늘 이전)는 앱이 목록에서 자동으로 숨기고 `기일 지난 경매 N건 숨김`으로 표시합니다.
- `added`는 새로 포착한 날입니다. 3일 안에 추가된 물건은 카드에 `오늘 포착` 배지가 붙고 홈 요약의 ‘새로 포착’ 건수에 잡힙니다.

### sourcing.json 항목 필드

`id(오너클랜 상품코드), name, cat, unit, whole(1개 공급가), ship(오너클랜 배송비), retail(배송비 포함 온라인 최저가), shipBuyer(그 최저가에 포함된 구매자 배송비, 무료배송이면 0), basis, q` — 금액 단위는 원.

- 묶음 계산: `묶음 판매가 = (retail − shipBuyer) × 개수 + shipBuyer` (배송 1회). `순마진 = (판매가 − (whole × 개수 + ship)) − 부가세(일반 10/110) − 수수료`.
- **`shipBuyer` 필드를 지우지 마세요.** 없으면 0으로 보고 계산해 마진이 실제보다 크게 나옵니다.
- `excluded[]`는 20% 미달·마이너스로 뺀 품목과 이유입니다. 갱신할 때 여기 있는 품목을 다시 20% 통과로 확인하지 않으면 `products[]`로 되돌리지 않습니다.

### summary.json 필드

`updated_at, headline, resale{last_scan, next_scan, passed, borderline, note, basis}, realestate{new_today, highlights[], note}, sourcing{passing, total, best, note}`. 홈 요약 박스는 `resale`과 `realestate.highlights`를 읽고, 임박 경매·신규 건수는 `realestate.json`에서 직접 계산합니다.

## 통계

- 부동산: 37건 (경매 10건 · 권리 위험 4건 · 충북 청주 덕일한마음 8건 · 안산 리베르 516호 신건)
- 소싱: 6개 상품 중 4개가 2·3·5개 묶음 기준 순마진 20% 통과 (배변패드 100매·묵칼·세차 타월·고양이 낚시대)

> 매물·상품 가격은 조회 시점 기준이며 수시로 바뀝니다. 투자 판단과 결과는 본인 책임입니다.
