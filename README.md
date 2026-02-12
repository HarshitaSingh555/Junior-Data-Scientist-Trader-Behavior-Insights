# Junior-Data-Scientist-Trader-Behavior-Insights
Perfect — for GitHub README, you want something:

* Structured
* Concise but analytical
* Professional tone
* Clear business value
* Not too long
* Not copy-paste of raw notebook text

Below is a **clean README-ready version** you can paste directly.

---

# Hyperliquid Trader Behavior vs Market Sentiment Analysis

## Objective

This project analyzes how Bitcoin market sentiment (Fear vs Greed) influences trader behavior and performance on Hyperliquid. The goal is to uncover regime-dependent patterns that can inform more robust trading strategies.

---

# Methodology

1. **Data Preparation**

   * Merged trader-level execution data with daily Fear/Greed sentiment.
   * Converted timestamps to daily frequency.
   * Created trader-level and daily-level performance metrics.
   * Engineered behavioral features including:

     * Daily PnL
     * Win rate
     * Trade frequency
     * Average trade size
     * Risk proxy (daily PnL volatility)

2. **Regime-Based Analysis**

   * Compared performance under Fear vs Greed regimes.
   * Evaluated behavioral changes across regimes.
   * Segmented traders into:

     * Frequent vs Infrequent traders
     * Consistent vs Inconsistent traders

3. **Bonus Enhancements**

   * Built a logistic regression model to predict next-day profitability.
   * Applied KMeans clustering to identify behavioral trader archetypes.

---

# Part B — Key Findings

## 1. Performance Differences Across Regimes

| Metric               | Fear    | Greed   |
| -------------------- | ------- | ------- |
| Avg Trade PnL        | 50.05   | 69.96   |
| Win Rate             | 41.5%   | 43.4%   |
| Avg Trade Size       | 5,259   | 3,507   |
| Daily PnL Volatility | 380,424 | 242,178 |

**Observations:**

* Greed regimes produce ~40% higher average trade profitability.
* Win rates are modestly higher in Greed.
* Volatility is significantly higher in Fear.
* Traders take larger positions during Fear.

Conclusion:
Greed regimes offer stronger and more stable trading conditions, while Fear regimes are associated with elevated risk and outcome dispersion.

---

## 2. Behavioral Changes Under Sentiment Regimes

* Trade size increases during Fear.
* Daily volatility spikes during Fear.
* Overall activity is higher in Fear.
* Directional bias remains balanced but activity intensity changes.

Interpretation:
Traders exhibit increased risk-taking behavior during Fear periods, despite weaker performance outcomes.

---

## 3. Segment Analysis

### Frequent Traders

| Regime | Avg PnL | Win Rate |
| ------ | ------- | -------- |
| Fear   | 44.23   | 42.1%    |
| Greed  | 55.07   | 44.0%    |

Frequent traders demonstrate consistent but moderate profitability, with improved performance in Greed regimes.

---

### Infrequent Traders

| Regime | Avg PnL | Win Rate |
| ------ | ------- | -------- |
| Fear   | 91.44   | 37.0%    |
| Greed  | 274.01  | 35.1%    |

Infrequent traders generate significantly higher average returns but with lower win rates. Their strategy appears high-variance and conviction-based, benefiting disproportionately during Greed regimes.

---

# Part C — Strategy Recommendations

## 1. Regime-Based Capital Allocation

Given higher profitability and lower volatility during Greed regimes:

* Increase capital allocation during Greed conditions.
* Reduce exposure and tighten risk controls during Fear regimes.

This improves risk-adjusted performance.

---

## 2. Segment-Specific Strategy Deployment

* Frequent traders: Maintain steady exposure; scale moderately in Greed.
* Infrequent traders: Deploy capital selectively during Greed, apply stricter risk controls during Fear.

Sentiment can act as a regime filter to optimize capital efficiency across trader types.

---

# Bonus — Predictive Modeling

A logistic regression model was trained to predict next-day trader profitability using:

* Daily PnL
* Trade frequency
* Average trade size
* Win rate
* Sentiment regime

The results demonstrate that combining behavioral metrics with sentiment provides measurable predictive power.

---

# Bonus — Trader Archetypes

KMeans clustering identified distinct behavioral trader profiles:

* High-frequency, moderate-return traders
* Low-frequency, high-return traders
* Lower-performing traders with inconsistent returns

This segmentation framework can support differentiated risk management policies and strategy allocation.

---

# Conclusion

Market sentiment significantly influences trader performance, risk exposure, and behavioral intensity.

Greed regimes provide more favorable trading conditions, while Fear regimes are characterized by increased volatility and risk-taking behavior.

Incorporating sentiment as a regime filter and tailoring strategy allocation by trader archetype can materially improve capital efficiency and risk-adjusted returns.
