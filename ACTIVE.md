# Phoenix Reversal Engine v1.0 — Active Strategy

> **Operation Phoenix** | ICT-Based Multi-Timeframe Reversal System
> **Status:** 🟢 Ready for Backtest | **Updated:** 2026-02-15

---

## 1. Strategy Overview

| Attribute | Value |
|-----------|-------|
| **Name** | Phoenix Reversal Engine v1.0 |
| **Type** | Multi-confluence reversal trading |
| **Core Concept** | ICT Fair Value Gaps + Adaptive SuperTrend confirmation |
| **Asset Class** | Crypto Perpetuals (BTCUSDT/ETHUSDT) |
| **t Échangées** | Delta Exchange |

---

## 2. Indicator Stack & Weights

| Indicator | Role | Weight | Configuration |
|-----------|------|--------|---------------|
| **Adaptive SuperTrend** | Primary trend detection + Entry triggers | 30% | ATR Period: 10, Factor: 3.0, Adaptive: true |
| **FVG (Fair Value Gap)** | Entry precision (reversal zones) | 25% | Detection: 3-candle, Min gap: 0.1% |
| **IFVG (Inversion FVG)** | Reversal confirmation | 20% | Must align with S/R flip |
| **VWAP** | Institutional reference level | 15% | Standard VWAP (daily reset) |
| **EMA Ribbon** | Trend alignment check | 10% | 9/20/50/200 EMAs |

---

## 3. Timeframe Hierarchy

```
┌─────────────┬─────────────────────────────────────────────┐
│ Timeframe   │ Purpose                                     │
├─────────────┼─────────────────────────────────────────────┤
│ 30m (HTF)   │ Market Structure — Bias & Key S/R Levels    │
│ 15m (MTF)   │ Setup Confirmation — Entry Formation        │
│ 5m (LTF)    │ Entry Precision — Execution Trigger         │
└─────────────┴─────────────────────────────────────────────┘
```

### Multi-Timeframe Rules
- **30m must agree:** Price action must respect structure (BOS/CHoCH)
- **15m confirms:** FVG or IFVG forms with SuperTrend alignment
- **5m executes:** Candle close beyond trigger level initiates entry

---

## 4. Entry Rules

### LONG Entry (Bullish Reversal)
**Required Conditions (ALL must be met):**

1. **30m Structure** — Higher low formed, bullish bias established
2. **15m FVG/IFVG** — Bullish gap created after pullback (3-candle detection)
3. **SuperTrend** — 15m candle closes above SuperTrend line (bullish flip)
4. **VWAP Test** — Price touched or exceeded VWAP within last 5 candles
5. **EMA Alignment** — Price > 9 EMA > 20 EMA (short-term bullish)
6. **5m Confirmation** — Candle closes above 15m FVG high

### SHORT Entry (Bearish Reversal)
**Required Conditions (ALL must be met):**

1. **30m Structure** — Lower high formed, bearish bias established
2. **15m FVG/IFVG** — Bearish gap created after bounce
3. **SuperTrend** — 15m candle closes below SuperTrend line (bearish flip)
4. **VWAP Test** — Price touched or exceeded VWAP within last 5 candles
5. **EMA Alignment** — Price < 9 EMA < 20 EMA (short-term bearish)
6. **5m Confirmation** — Candle closes below 15m FVG low

---

## 5. Exit Rules

### Take Profit (TP)
| Level | Calculation | R:R |
|-------|-------------|-----|
| TP1 | 1.5 × Stop Distance | 1.5:1 |
| TP2 | 2.5 × Stop Distance | 2.5:1 (Final) |
| TP3 | 3.5 × Stop Distance | 3.5:1 (Runner) |

### Stop Loss (SL)
- **Placement:** Beyond opposing FVG + 5-10 pips buffer
- **Max Risk:** 10-15% of account
- **Trailing:** Move to breakeven after +1R, trail at 2.0 ATR

### Emergency Exits
- SuperTrend flips opposite direction
- VWAP retest fails (closes beyond)
- 30m structure invalidation (CHoCH against position)

---

## 6. Risk Management

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| **Risk per Trade** | 10-15% | Compensate for small $100 account |
| **Max Concurrent Trades** | 1 | Focus quality over quantity |
| **Daily Loss Limit** | 30% | Hard stop after 2-3 losses |
| **Weekly Loss Limit** | 50% | Force strategy review |
| **Min R:R** | 2:1 | Non-negotiable for setup validity |
| **Position Sizing** | Dynamic | Based on stop distance & risk % |

### Position Size Formula
```
Position Size (USD) = (Account Balance × Risk %) / (Stop Distance %)
Minimum: 0.001 BTC equivalent (platform constraint)
```

---

## 7. Backtest Plan

### Test Parameters

| Duration | Timeframes | Purpose |
|----------|------------|---------|
| **3 Months** | Daily aggregation | Long-term edge verification |
| **1 Month** | 4h + 1h MTF setups | Consistency check |
| **1 Week** | Live conditions | Fine-tune execution |
| **1 Day** | All timeframe drill | Entry precision validation |

### Success Criteria

| Metric | Target | Minimum | Excellent |
|--------|--------|---------|-----------|
| **Win Rate** | >70% | 65% | 75%+ |
| **Average R:R** | >2:1 | 1.8:1 | 3:1+ |
| **Profit Factor** | >1.5 | 1.3 | 2.0+ |
| **Max Drawdown** | <30% | 40% | 20% |
| **Sharpe Ratio** | >1.2 | 1.0 | 1.5+ |
| **Expected Value** | Positive | >+0.3R/trade | >+0.5R/trade |

### Expected Performance (Projected)

| Period | Trades | Win Rate | Avg R:R | Net R | Equity Projection ($100) |
|--------|--------|----------|---------|-------|--------------------------|
| Week 1 | 5-7 | 70% | 2.2:1 | +7.7R | ~$269 |
| Month 1 | 25-35 | 70% | 2.3:1 | +41R | ~$435 |
| Month 2 | 25-35 | 72% | 2.4:1 | +45R | ~$918 |
| Month 3 | 25-35 | 73% | 2.5:1 | +50R | ~$1,715 |

---

## 8. Trading Schedule

| Session | Time (IST) | Priority | Notes |
|---------|------------|----------|-------|
| London Open | 13:00-14:30 | HIGH | Best volatility, liquidity |
| NYC Open | 17:00-19:00 | HIGH | Volume confirmation |
| London Close | 21:00-22:00 | MEDIUM | Avoid end-of-day noise |
| Asian | 05:00-10:00 | LOW | Avoid low volatility |

---

## 9. Setup Checklist (Pre-Trade)

- [ ] 30m structure analyzed (BOS/CHoCH)
- [ ] 15m FVG/IFVG clearly identified
- [ ] SuperTrend direction confirmed
- [ ] VWAP level marked
- [ ] EMA alignment checked
- [ ] 5m trigger candle confirmed
- [ ] R:R calculated (must be ≥2:1)
- [ ] Position size within risk limits
- [ ] SL/TP levels set in platform
- [ ] Correlated assets checked (BTC/ETH correlation <0.8)

---

## 10. Abort Conditions

**Immediate Trade Cancellation:**
- High-impact news within 30 minutes (FOMC, NFP, CPI)
- Price gaps >2% on any timeframe
- Correlated assets diverging significantly
- Platform/connection issues

**Strategy Pause:**
- 3 consecutive losses — reduce risk to 5%, review
- Daily loss limit hit — STOP for 24h
- Equity < $40 (60% drawdown) — full reassessment

---

## 11. Alert Configuration

### TradingView Alerts → Webhook

| Alert Name | Condition | Payload |
|------------|-----------|---------|
| `PHX_LONG_SETUP` | Bullish FVG + SuperTrend flip | `{"signal":"LONG","symbol":"{{ticker}}","price":"{{close}}","sl":"{{lowest}}","tp":"{{projection}}"}` |
| `PHX_SHORT_SETUP` | Bearish FVG + SuperTrend flip | `{"signal":"SHORT","symbol":"{{ticker}}","price":"{{close}}","sl":"{{highest}}","tp":"{{projection}}"}` |
| `PHX_EXIT_TP1` | Price reaches 1.5R | `{"action":"CLOSE_50%","id":"{{strategy.order.id}}"}` |
| `PHX_EXIT_SL` | Stop triggered | `{"action":"CLOSE_FULL","id":"{{strategy.order.id}}"}` |

---

## 12. Version History

| Version | Date | Changes |
|---------|------|---------|
| v1.0 | 2026-02-15 | Initial release for Operation Phoenix |

---

## Appendix: Pine Script Reference

See `phoenix_reversal_engine.pine` for complete TradingView implementation.

Key functions exposed:
- `isBullFVG()` — Bullish FVG detection
- `isBearFVG()` — Bearish FVG detection  
- `isSuperTrendBull()` — Bullish SuperTrend state
- `getConfluenceScore()` — Aggregated signal strength (0-100)
- `calculatePositionSize()` — Risk-adjusted sizing

---

*"From the ashes of risk, we build alpha."*  
**— Operation Phoenix**
