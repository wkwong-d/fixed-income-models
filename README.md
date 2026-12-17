# Fixed income models in Excel

These were university assignments. I did all the analysis and built the Excel models myself.

There are two workbooks:

1. **`bond_portfolio_risk.xlsx`**: yield curve, duration and convexity of two $50 million bond portfolios, a duration-convexity hedge, and a stress test with a non-parallel rate shock.
2. **`bdt_callable_bond.xlsx`**: a Black-Derman-Toy (BDT) interest rate tree fitted to the discount curve. It prices a callable corporate bond and measures its spot-rate duration and convexity.

Both use live formulas, so you can change any blue input and the workbook updates. Blue on yellow = input, black = formula, green = link to another sheet.

## 1. Bond portfolio risk

### Yield curve

32 discount factors, from 3 months to 8 years, are turned into continuously compounded yields: r = −ln Z / T.

| Measure | Value | Meaning |
|---|---:|---|
| Level (average yield) | 6.28% | |
| Slope (8y − 3m) | −0.76% | Inverted: long yields are below short yields |
| Curvature (2 × 4y − 3m − 8y) | +1.88% | Humped in the middle |

![Yield curve](charts/yield_curve.png)

### Two portfolios

| Portfolio A | Weight | | Portfolio B | Weight |
|---|---:|---|---|---:|
| A1: 9-month zero-coupon bond | 10% | | B1: 7% coupon bond, 5.75 years | 10% |
| A2: 7-year zero-coupon bond | 15% | | B2: 2.75-year zero-coupon bond | 20% |
| A3: floating-rate note, 6.5 years, +0.20% | 20% | | B3: floating-rate note, 4.5 years, +0.40% | 30% |
| A4: floating-rate note, 2.5 years | 25% | | B4: 5% coupon bond, 7.25 years | 40% |
| A5: 4% coupon bond, 8 years, quarterly | 30% | | | |

Each bond is priced off the discount curve. Duration is Σ(PV × T) / price and convexity is Σ(PV × T²) / price. A floating-rate note has just reset, so its floating part is worth par and carries rate risk only until the next reset in 6 months. Only its fixed spread behaves like a bond.

| | Portfolio A | Portfolio B |
|---|---:|---:|
| Duration (years) | 3.411 | 3.623 |
| Convexity | 23.11 | 20.82 |
| Predicted change for a 1% rise in rates | −3.30% (−$1.65m) | −3.52% (−$1.76m) |

**Portfolio A is the safer choice.** It has the lower duration and the higher convexity, so it loses less when rates rise.

### Hedging with zero-coupon bonds

Each portfolio is hedged with 1-year and 8-year zero-coupon bonds. The number of each to sell short is solved from two equations, so the hedge offsets **both** dollar duration and dollar convexity:

| | Portfolio A | Portfolio B |
|---|---:|---:|
| 1-year zeros to sell short | 31,920 | 62,402 |
| 8-year zeros to sell short | 26,682 | 23,289 |
| Net cash after buying the portfolio and selling the zeros | −$2.57m (pays) | +$23.68m (receives) |

Duration and convexity left after the hedge are zero in both cases. Portfolio B's higher duration needs more short sales, and these raise more cash than the portfolio costs.

### Stress test: a non-parallel shock

Rates rise by 0.75% up to 4 years and by 1.25% beyond. The average rise is still 1%, but the curve steepens. Each bond is repriced on the shocked curve:

| | Portfolio A | Portfolio B |
|---|---:|---:|
| Duration-convexity estimate (1% parallel) | −3.30% | −3.52% |
| Actual change (repriced) | −3.73% | −3.83% |
| Loss the estimate misses | −0.43% | −0.31% |

![Loss in value](charts/shock_loss.png)

The estimate assumes every rate moves by the same amount. Here the long rates rise most, and the long bonds (A2, A5, B1 and B4) carry most of the duration, so the actual loss is bigger. A single duration number hides how a portfolio's risk is spread along the curve.

## 2. BDT tree and a callable bond

The holding is $500 million face value of a 5% AAA corporate bond with 10 years left. The issuer can call it at par from year 3.

### Fitting the tree

The simple BDT model has semi-annual steps (h = 0.5) out to 10 years. The short rate moves up or down with equal probability:

- r(i+1, up) = r(i) × exp(θ(i+1)·h + σ√h)
- r(i+1, down) = r(i) × exp(θ(i+1)·h − σ√h)

σ = 13.74%, and r(0) comes from the 6-month discount factor. Each drift θ(i) is then chosen, one maturity at a time, so that the tree prices the next zero-coupon bond exactly; in Excel, Solver minimises the squared pricing error.

The **Calibration check** sheet confirms the fit. State prices built forward through the tree reproduce all 20 discount factors, with a largest difference of 3 × 10⁻¹⁶.

![BDT short-rate tree](charts/bdt_rate_tree.png)

### Pricing

The bond is valued backwards from maturity. At each node, the continuation value is the discounted average of the two next-step values plus the coupon. From year 3 the issuer calls whenever that value is above par, so the node value is min(100, continuation).

| | Per 100 face | Portfolio ($500m face) |
|---|---:|---:|
| Straight (non-callable) bond | 98.432 | $492.2m |
| Callable bond | **96.040** | **$480.2m** |
| Call option (held by the issuer) | 2.392 | $12.0m |

The straight bond's tree value equals its discount-curve price, which is another check on the calibration.

### Spot-rate risk

| Measure | Value |
|---|---:|
| Spot-rate duration D(0) | 5.522 |
| Duration at the up node D(1,u) | 6.117 |
| Duration at the down node D(1,d) | 4.711 |
| Spot-rate convexity C(0) | −1.430 |

Duration is −(V(1,u) − V(1,d)) / (r(1,u) − r(1,d)) / V(0). Convexity applies the same step to the two durations, using the formula set in the assignment.

- **Duration is about 5.5 years**, well under the bond's 10-year maturity, because the call is likely to end the bond early.
- **Duration falls as rates fall:** 6.1 at the up node and 4.7 at the down node. Lower rates make the call more likely.
- **Negative convexity:** when rates fall, the call caps the price near par. The investor is short this option, so they gain little from falling rates but still lose fully when rates rise.

## Files

| File | Sheets |
|---|---|
| `bond_portfolio_risk.xlsx` | Assets, Yield curve, Cash flows, Portfolio risk, Hedge, Rate shock |
| `bdt_callable_bond.xlsx` | Inputs, Rate tree, Calibration check, Callable bond, Straight bond, Value and risk |
| `charts/` | The three charts above |
