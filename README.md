# 고배당 상위 20종목 동일가중 전략

**High Dividend-Yield Top-20 Strategy in the Korean Equity Market**

매월 말 **배당수익률(DPS ÷ 주가)이 가장 높은 20종목**을 동일가중으로 편입하는 Long-Only 전략입니다. 재무 데이터의 공시 시점을 고려해 **DPS를 15개월 시차로 사용**하여 미래정보편향을 제거했고, KOSPI 대비 성과와 CAPM·Fama-French 3요인 회귀로 초과수익의 원천을 분석했습니다.

> **English summary** — A long-only strategy that holds the 20 highest dividend-yield stocks each month, equal-weighted. Dividend per share is lagged 15 months to avoid look-ahead bias in DataGuide's back-filled data. From 2006.05 to 2026.04 it delivered a 14.4% CAGR (KOSPI: 8.0%). The FF3 regression shows a significant monthly alpha of 0.56% (t = 2.52) with a strong small-cap tilt (SMB = 0.80).

---

## 핵심 결과

![NAV vs KOSPI](assets/nav_vs_kospi.png)

**성과 요약** (2006.05–2026.04, 240개월, 거래비용 미반영, Sharpe는 Rf = 0 기준)

| 구분 | CAGR | 연 변동성 | Sharpe | MDD |
|---|---|---|---|---|
| **고배당 Top 20** | **14.4%** | 20.6% | **0.79** | −50.9% |
| KOSPI | 8.0% | 21.2% | 0.47 | −48.5% |

**요인 회귀** (월별 초과수익률, Newey-West HAC 12개월, n = 239)

| 모형 | α (월) | t(α) | MKT | SMB | HML | R² |
|---|---|---|---|---|---|---|
| CAPM | 0.75% | 2.49 | 0.60 | – | – | 0.38 |
| Fama-French 3 | **0.56%** | **2.52** | 0.73 | **0.80** | 0.23 | 0.66 |

- 시장 베타가 1보다 낮으면서도 KOSPI를 크게 앞섰습니다.
- FF3에서 SMB 적재가 0.80으로 커서, 성과의 상당 부분이 **소형주 노출**에서 나옵니다. 규모·가치 요인을 통제한 뒤에도 월 0.56%의 알파가 유의하게 남습니다.
- 한계: 거래비용·유동성 필터가 없고, 2008년·2020년에 KOSPI와 비슷한 큰 낙폭(MDD −50.9%)을 보입니다.

---

## 전략 설계

```math
DY_{i,t} = \frac{DPS_{i,\,t-15}}{P_{i,t}}
```

| 항목 | 설정 |
|---|---|
| 신호 | 15개월 시차 수정 DPS ÷ 월말 수정주가(현금배당 미반영) |
| 미래정보편향 처리 | DataGuide의 과거 DPS는 실제 공시 이전 시점까지 채워져 있으므로 `shift(15)`로 당시 알 수 있던 값만 사용 |
| 이상치 | 무한대·음수 배당수익률 제거, 상단 극단값 처리 |
| 종목 선정 | 월말 배당수익률 상위 20종목, 동일가중 |
| 수익률 | 현금배당 반영 수정주가의 월말 간 변화 |
| 벤치마크·회귀 | KOSPI, CAPM, Fama-French 3요인 (FnGuide 팩터 지수) |

리밸런싱 로직의 예시는 [`docs/rebalancing_logic.xlsx`](docs/rebalancing_logic.xlsx)에 정리했습니다.

## 노트북 구성

[`DPS_strategy.ipynb`](DPS_strategy.ipynb)

1. 전략 수립 — 배당수익률 정의, 시차 처리 근거
2. 데이터 불러오기 · 월말 리샘플링
3. 배당수익률 팩터 구축 및 이상치 처리
4. 상위 20종목 동일가중 백테스트 (NAV)
5. KOSPI 비교 · 성과지표 (CAGR, 변동성, Sharpe, MDD)
6. CAPM · Fama-French 3요인 회귀

---

## 데이터

원천 데이터(FnGuide DataGuide)는 라이선스와 용량(최대 89MB) 때문에 포함하지 않았습니다. 아래 파일을 `data/` 폴더에 두면 노트북을 재현할 수 있습니다.

| 파일 | 내용 | 형태 |
|---|---|---|
| `adj_close.csv` | 일별 수정주가 (현금배당 미반영) | 1999.12–2026.05, 4,040종목 |
| `adj_close_dividend.csv` | 일별 수정주가 (현금배당 반영) | 1999.12–2026.05 |
| `adj_dps.csv` | 수정 DPS | 1999.12–2026.05 |
| `factor.csv` | KOSPI, Rf, HML, SMB, Mom 지수 | 일별 |

## 실행 방법

```bash
pip install -r requirements.txt
jupyter notebook DPS_strategy.ipynb
```

## Tech

Python · pandas · NumPy · statsmodels · matplotlib
