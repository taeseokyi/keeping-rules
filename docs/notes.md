# 한계와 자료

[처음으로](../README.md) · [전략 보고서](strategy.md) · [되짚기 요약](backtests/README.md)

이 문서는 전략과 검증 결과를 읽을 때 함께 고려해야 할 사항을 정리합니다.

## 1. 전략의 약점

| 약점 | 설명 |
|---|---|
| 변동이 없으면 할 일이 없습니다 | 지수가 좁은 범위에 머물렀던 2011–2020년의 성과는 연 4–5%였습니다(현금 3%). 초과 수익은 드물게 오는 큰 변동 몇 번에서 나옵니다 |
| 장기 하락 시장에 취약합니다 | 1990년 이후의 일본처럼 오랫동안 천천히 하락하는 시장에서는 싸다고 산 것이 계속 더 싸집니다. 이 전략은 시장 전체가 장기적으로 회복한다는 가정 위에 서 있습니다 |
| 한 방향으로만 오르는 시장을 놓칩니다 | 비싼 구간이 길게 이어지면 계속 쉬게 됩니다. 이에 대비해 '비싼 구간이 3년 넘게 이어지면 재검토한다'는 조건을 두었습니다 |
| 수익을 높이는 규칙이 아닙니다 | PBR에 따른 매수 속도 조절은 전체 기간에서 늘 같은 속도로 산 경우보다 낫지 않았습니다. 주식 50%를 그대로 보유한 경우보다 수익이 낮고, 대신 하락폭이 작았습니다 |
| 성과가 기간에 크게 좌우됩니다 | 전체 기간은 연 6.8%였지만 2024년 말까지는 연 4.7%였습니다. 2025–2026년의 급등이 큰 부분을 차지합니다 |
| 새로운 전략이 아닙니다 | 널리 알려진 '쌀 때 나누어 사고 넘치면 되돌리는' 방식입니다 |

## 2. 수치 해석 시 유의점

1. **사례 수가 적습니다.** 역사적 구간은 과열 두 번, 기회 두 번입니다. 경기 지표의 각 칸에서 서로 독립된 사례는 본문에 인용한 칸 기준으로 3–9번입니다. 비싼 구간의 나쁜 수치는 사실상 2007–2008년과 2021–2022년에서 나온 것입니다.
2. **많은 조건을 살폈습니다.** 지표의 상태 약 40가지를 세 구간에서 확인했습니다. 그 가운데 일부는 우연히 뚜렷하게 보였을 수 있습니다.
3. **기준값은 임의로 정한 것입니다.** 3%, 30%, 3분의 1, 3년과 같은 기준은 선택한 값입니다. 배당과 현금 수익률은 추정치이고 세금은 반영하지 않았습니다. 수익 측정 구간이 서로 겹칩니다.
4. **검증의 가정이 실제와 다른 곳이 있습니다.** 대부분의 계산은 처음에 한 번 넣은 돈을 기준으로 했고, 지수 자체의 수익으로 계산했습니다. 실제로는 자금을 나누어 넣고, 지수가 아니라 ETF를 사며, 보수와 세금이 듭니다. 금리 상품의 수익은 연 3.0%로 고정해 계산했으나 실제 금리와 채권 ETF의 가격은 변합니다. '급락 때 판 경우'는 판 가격보다 높은 가격에 되사도록 가정한 계산이어서, 지키지 못한 손해를 따로 증명하지 못합니다.
5. **숙려 기간의 효과는 검증하지 못했습니다.** '며칠 기다리면 급락 때의 매도가 줄어든다'는 것을 직접 확인한 실험은 찾지 못했습니다. 숙려 기간은 연구 결과가 아니라 상식에 근거해 넣은 장치입니다.

## 3. 자료 출처

모든 수치는 공개 통계로 계산했습니다.

| 자료 | 출처 |
|---|---|
| 코스피 지수(일별), 외국인·개인 순매수, 시가총액, 기준금리, 국고채 금리, 소비자물가 | 한국은행 경제통계시스템(ECOS) |
| 코스피 PBR·PER (월별, 한국거래소 집계) | 통계청 KOSIS |
| 원/달러 환율, 수출, 유가, 구리, 원자재 지수, 미국 금리 | FRED (Federal Reserve Bank of St. Louis) |

## 4. 참고 문헌

앞의 둘은 본문에서 인용한 자료이고, 나머지는 규칙을 정할 때 배경으로 읽은 자료입니다.

- [Morningstar, Mind the Gap 2025](https://www.morningstar.com/business/insights/research/mind-the-gap-2025)
- [Vanguard, Advisor's Alpha (2022)](https://institutional.vanguard.com/content/dam/inst/iig-transformation/insights/pdf/2022/advisor-alpha-quantifying-the-value-of-a-financial-professional.pdf)
- [Vanguard, Rational rebalancing (2022)](https://corporate.vanguard.com/content/dam/corp/research/pdf/rational_rebalancing_analytical_approach_to_multiasset_portfolio_rebalancing.pdf)
- [AQR, Market Timing: Sin a Little](https://www.aqr.com/library/journal-articles/market-timing-sin-a-little)
- [Benartzi & Thaler, Myopic Loss Aversion and the Equity Premium Puzzle](https://www.nber.org/papers/w4369)
