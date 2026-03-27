# Plan: LIT/LIC Relative Trading Differential Analysis Module

## Context
The existing codebase is a React TypeScript calculator app. We will extend it with a new **LIT/LIC Analysis** module that calculates the relative trading differential between Australian Listed Investment Trusts (LITs) and Listed Investment Companies (LICs), using Net Asset Value (NTA) premium/discount and momentum as key signals for algorithmic trading.

---

## Architecture Overview

Add a new `src/analysis/` directory alongside existing calculator components. The analysis module will be self-contained with its own types, calculation logic, and UI components.

```
src/
├── analysis/
│   ├── types.ts                  # Data models for LIT/LIC instruments
│   ├── ntaCalculator.ts          # NTA premium/discount calculations
│   ├── momentumCalculator.ts     # Momentum signal calculations
│   ├── differentialEngine.ts     # Relative differential scoring engine
│   ├── signalGenerator.ts        # Trading signal generation
│   ├── components/
│   │   ├── AnalysisDashboard.tsx # Main dashboard component
│   │   ├── AnalysisDashboard.css
│   │   ├── DifferentialTable.tsx  # Table showing LIT vs LIC differentials
│   │   ├── SignalPanel.tsx        # Buy/sell/hold signal display
│   │   └── NtaChart.tsx          # NTA premium/discount visualization
│   └── data/
│       └── sampleData.ts         # Sample ASX LIT/LIC data for demo
├── components/  (existing calculator)
└── App.tsx      (updated with nav toggle)
```

---

## Implementation Steps

### Step 1: Define Data Models (`src/analysis/types.ts`)
Create TypeScript interfaces for:
- **`LitLicInstrument`** — ASX ticker, name, type (LIT|LIC), market price, NTA per share, NTA date, market cap, management fee
- **`NtaMetrics`** — premium/discount %, historical NTA values, NTA trend direction
- **`MomentumSignal`** — lookback period, rate of change, moving average crossover, momentum score
- **`TradingDifferential`** — instrument pair, spread, z-score, signal strength, direction (long/short)
- **`AnalysisConfig`** — configurable parameters (lookback periods, thresholds, rebalance frequency)

### Step 2: NTA Premium/Discount Calculator (`src/analysis/ntaCalculator.ts`)
Implement core NTA calculations:
- `calculatePremiumDiscount(marketPrice, ntaPerShare)` → percentage premium or discount
- `calculateHistoricalNtaSpread(priceHistory, ntaHistory)` → time series of premium/discount
- `calculateNtaMeanReversion(spread, lookback)` → z-score of current spread vs historical mean
- `classifyNtaRegime(zScore)` → 'deep_discount' | 'discount' | 'fair_value' | 'premium' | 'deep_premium'

### Step 3: Momentum Calculator (`src/analysis/momentumCalculator.ts`)
Implement momentum indicators:
- `calculateRateOfChange(prices, period)` → ROC momentum
- `calculateMovingAverageCrossover(prices, shortPeriod, longPeriod)` → MA crossover signal
- `calculateRelativeStrength(instrumentA, instrumentB)` → relative strength ratio
- `compositeMomentumScore(roc, maCrossover, relativeStrength)` → normalized score [-1, 1]

### Step 4: Differential Engine (`src/analysis/differentialEngine.ts`)
Core relative trading logic:
- `calculatePairwiseDifferential(lit, lic)` → spread between LIT and LIC NTA discounts
- `rankByDifferential(instruments)` → sorted list by attractiveness
- `calculateZScore(currentSpread, historicalSpreads)` → statistical deviation
- `identifyMeanReversionOpportunities(instruments, threshold)` → pairs where spread is anomalous

### Step 5: Signal Generator (`src/analysis/signalGenerator.ts`)
Combine NTA and momentum into actionable signals:
- `generateSignal(ntaMetrics, momentumScore, config)` → { action: 'BUY'|'SELL'|'HOLD', confidence, rationale }
- `applyMomentumFilter(ntaSignal, momentum)` → only act on NTA signals confirmed by momentum
- `calculatePositionSize(signal, riskBudget)` → suggested allocation weight
- `generatePortfolioSignals(allInstruments, config)` → full portfolio signal set

### Step 6: Sample Data (`src/analysis/data/sampleData.ts`)
Provide realistic sample data for demo/testing:
- ~10 real ASX-listed LITs (e.g., MXT, MOT, GCI, PGG, KKC)
- ~10 real ASX-listed LICs (e.g., AFI, ARG, MLT, BKI, WAM)
- Historical price and NTA series (simulated 12 months)
- Pre-calculated signals for demonstration

### Step 7: UI Components
Build React components to visualize the analysis:

**7a. `AnalysisDashboard.tsx`** — Main container with:
- Summary stats (avg LIT discount, avg LIC discount, spread)
- Toggle between LIT-only, LIC-only, and relative view
- Configurable parameters (lookback period, signal threshold)

**7b. `DifferentialTable.tsx`** — Sortable table showing:
- Instrument name, ticker, type, market price, NTA, premium/discount %
- Momentum score, composite signal, signal direction
- Color-coded rows (green=buy opportunity, red=sell, grey=hold)

**7c. `SignalPanel.tsx`** — Signal summary:
- Current top buy/sell signals with confidence scores
- Signal rationale text
- Historical signal accuracy (backtest summary)

**7d. `NtaChart.tsx`** — Simple visualization:
- Bar chart of NTA premiums/discounts across instruments
- Color gradient from deep discount (green) to deep premium (red)

### Step 8: App Integration
- Update `App.tsx` to add a navigation toggle between Calculator and Analysis views
- Add routing or simple state-based view switching
- Apply consistent theming (dark/light mode support)

---

## Key Design Decisions
1. **No external API dependencies** — Uses sample data; designed so real ASX data feeds can be plugged in later
2. **Pure TypeScript calculation engine** — All analysis logic is framework-agnostic and testable
3. **Modular architecture** — Each calculator module is independent and composable
4. **Consistent with existing patterns** — Follows the same React component + CSS pattern already in the codebase
