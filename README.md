# 📈 StockLens — 주식 종합 분석 대시보드

CAN SLIM 방법론 + 기술 지표 + 재무 지표를 한 화면에서 분석하는 단일 HTML 파일 도구입니다.

![Preview](./preview.png)

## ✨ 기능

| 기능 | 설명 |
|------|------|
| **주가 차트** | EMA 20/50/200 이동평균 포함, 1M/3M/6M 전환 |
| **CAN SLIM 분석** | 8개 항목 자동 채점 (C/A/N/S/L/I/M/R) |
| **기술 지표** | RSI, MACD, ATR, 거래량 비율, 추세 상태 |
| **재무 지표** | EPS/매출 성장률, PER, ROE, 기관 보유율 등 |
| **52주 범위 바** | 현재가의 52주 고저가 대비 위치 시각화 |
| **종합 점수** | CAN SLIM + 기술 지표 합산 0~100점 |

## 🚀 사용법

### 방법 1: GitHub Pages (권장)

1. 이 저장소를 Fork
2. `Settings → Pages → Branch: main / root` 설정
3. `https://<username>.github.io/<repo>/` 접속

### 방법 2: 로컬 실행

```bash
git clone https://github.com/<username>/<repo>
# 그냥 index.html을 브라우저로 열면 됩니다
open index.html
```

## 🔑 API 키 설정

[Alpha Vantage](https://www.alphavantage.co/support/#api-key)에서 **무료 API 키**를 발급받으세요.

- 무료 플랜: 분당 5회, 하루 500회
- 발급 즉시 사용 가능
- 화면 상단의 API 키 입력창에 붙여넣기 → **저장** 클릭

> API 키는 브라우저 localStorage에 저장되며 외부로 전송되지 않습니다.

## 📊 CAN SLIM 지표 설명

| 지표 | 의미 | 기준 |
|------|------|------|
| **C** Current EPS | 분기 EPS 성장률 | ✓ ≥25%, △ ≥10% |
| **A** Annual EPS | 연간 EPS 성장 추이 | ✓ ≥25%, △ ≥10% |
| **N** New High | 52주 고가 대비 위치 | ✓ ≥75%, △ ≥50% |
| **S** Supply/Demand | 거래량 비율 (vs 20일 평균) | ✓ ≥150%, △ ≥80% |
| **L** Leader | 순이익률 기반 업종 위치 | ✓ ≥15%, △ ≥5% |
| **I** Institutional | 기관 보유 비율 | ✓ ≥50%, △ ≥20% |
| **M** Market | EMA20 > EMA200 추세 | ✓ 상승, ✗ 하락 |
| **R** Revenue | 연간 매출 성장률 | ✓ ≥20%, △ ≥5% |

## 🛠 기술 스택

- **Vanilla HTML/CSS/JS** — 빌드 불필요, 단일 파일
- **Chart.js 4** — 주가 차트
- **Alpha Vantage API** — 주가·재무 데이터
- **Google Fonts** (Noto Sans KR + JetBrains Mono)

## ⚠ 주의사항

- 이 도구는 **참고용**이며 투자 조언이 아닙니다.
- Alpha Vantage 무료 키는 호출 제한이 있습니다 (분당 5회).
- 재무 데이터는 Alpha Vantage 제공 기준이며 지연될 수 있습니다.

## 📄 라이선스

MIT License
