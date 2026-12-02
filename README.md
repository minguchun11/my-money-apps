# 내 돈 관리 앱 (My Money & Real Estate Scanners)

경환 님 전용 개인 도구 모음입니다. 휴대폰 브라우저에서 열고 **홈 화면에 추가**하면 앱처럼 쓸 수 있습니다.

- **홈(런처)**: `index.html`
- 🏠 **부동산 급매·경매 스캐너**: `realestate.html`
- 🛒 **소싱 마진 파인더**: `sourcing.html`
- ₿ **코인 조건 스캐너**: `crypto.html` (업비트 공개 API, 60초 자동 갱신)

## 데이터는 JSON으로 분리되어 있습니다

| 파일 | 내용 |
| --- | --- |
| `data/realestate.json` | 부동산 매물·경매 28건 (`updated_at`, `items[]`) |
| `data/sourcing.json` | 도매·최저가 상품 12개 (`updated_at`, `products[]`) |

`부동산`·`소싱` 앱 상단의 **⟳ 새로고침** 버튼은 아래 주소를 캐시 없이 다시 받아 옵니다.

```
./data/realestate.json?t=<timestamp>
./data/sourcing.json?t=<timestamp>
```

받아 온 목록과 `updated_at`을 즉시 화면에 반영하고 `최신 목록을 불러왔습니다 (N건)` 토스트를 띄웁니다.
네트워크가 없거나 파일이 없으면 각 HTML에 내장된 목록(fallback)으로 그대로 동작합니다.

## 데이터 갱신 방법

1. `data/realestate.json`(또는 `sourcing.json`)의 `items`/`products` 배열을 새 내용으로 바꿉니다.
2. `updated_at`을 `"YYYY-MM-DD HH:MM KST"` 형식으로 고칩니다.
3. 커밋·푸시합니다. (GitHub Pages가 1분 안에 반영)
4. 앱에서 **⟳ 새로고침**을 누르면 새 목록이 바로 뜹니다. 앱 파일은 고칠 필요가 없습니다.

### realestate.json 항목 필드

`id, name, region(음성|안산|시흥|기타), addr, m2, py, floor, type(deal|auction|tenant), price, ref, refLabel, market, marketLabel, occ, dep, rent, rentLabel, reserve, tax, link, linkLabel, source, note, risk(선택), auc{case,court,date,fail,bidDep}` — 금액 단위는 만원, `tax`만 %.

### sourcing.json 항목 필드

`id, name, cat, unit, whole, ship, retail, basis, q` — 금액 단위는 원(배송비 포함 판매가 `retail`).

## 통계

- 부동산: 28건 (경매 10건 · 권리 위험 표시 2건)
- 소싱: 12개 상품

> 매물·상품 가격은 조회 시점 기준이며 수시로 바뀝니다. 투자 판단과 결과는 본인 책임입니다.
