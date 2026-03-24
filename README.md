# Decision Support System — Investment Intelligence Platform

An end-to-end investment analysis platform that ingests corporate annual reports, extracts segment-level financial performance, forecasts yearly net profit using time series models, and generates detailed investment-grade reports with risk analysis, cross-company profitability comparisons, and sector-level intelligence.

Combines structured financial data extraction, open-source market intelligence, and LLM-generated narrative synthesis to produce research-quality reports — without analyst hours.

---

## What It Does

1. **Ingests annual reports** across multiple companies (PDF, HTML, structured filings)
2. **Extracts segment performance** — identifies which business divisions drove growth or decline year-over-year
3. **Forecasts net profit** using time series models trained on multi-year financial history
4. **Compares companies** side-by-side on profitability, margin trends, and sector exposure
5. **Identifies high-performing sectors** — ranks business segments by consistent profitability across the portfolio
6. **Enriches with open-source intelligence** — news sentiment, regulatory filings, industry benchmarks
7. **Generates a structured investment report** with executive summary, risk matrix, and forward-looking analysis

---

## Architecture

```
Annual Reports (PDF / HTML)
        ↓
Document Ingestion + OCR
        ↓
Financial Entity Extraction    →  Revenue, EBITDA, Net Profit, Segment P&L
        ↓
Segment Performance Analyser   →  YoY growth, margin compression, segment contribution
        ↓
Time Series Forecasting        →  ARIMA / LSTM per company per segment
        ↓
Open-Source Intelligence Layer →  News, filings, industry benchmarks
        ↓
Cross-Company Comparison Engine
        ↓
LLM Report Synthesiser         →  Narrative + Risk Analysis + Recommendations
        ↓
Structured Investment Report (PDF / HTML)
```

---

## Key Components

### 1. Annual Report Ingestion

- Parses multi-format annual reports: scanned PDFs (OCR), digital PDFs, HTML filings
- Extracts structured financial tables: income statements, segment breakdowns, balance sheets, cash flow statements
- Normalises across reporting formats and fiscal year conventions
- Handles multi-year report batches per company for longitudinal analysis

### 2. Segment-Level Performance Analysis

Each company's business is decomposed into its reporting segments (e.g., for a conglomerate: Retail, Financial Services, Energy, Telecom). The system:

- Identifies each segment's revenue contribution and net margin
- Tracks YoY growth rates per segment across the available history
- Flags segments with consistent outperformance, margin expansion, or deterioration
- Computes segment concentration risk (over-dependence on a single division)

### 3. Time Series Profit Forecasting

For each company and segment, multi-year net profit is modelled and projected:

- **ARIMA** for stationary historical series with clear trend/seasonality
- **LSTM** for complex non-linear patterns (turnarounds, cyclical businesses)
- Confidence intervals on all forecasts — distinguishes point estimates from uncertainty ranges
- Handles missing years, restatements, and one-off items (exceptional charges stripped before modelling)

### 4. Cross-Company Profitability Comparison

Companies are benchmarked against each other and against industry peers:

| Metric | Coverage |
|--------|----------|
| Net profit margin trend | 5-year rolling |
| Revenue CAGR | Compound growth by segment |
| Return on equity / capital | Multi-year average and trend |
| Earnings quality | Cash conversion, accrual ratio |
| Sector profitability rank | Relative within peer group |

The sector-level view aggregates across companies to identify which industries in the portfolio have been consistently profitable and which carry cyclical or structural risk.

### 5. Open-Source Intelligence Enrichment

Beyond the numbers in the annual reports, the system pulls:

- **News sentiment** — recent coverage of each company and sector (earnings surprises, regulatory actions, management changes)
- **Regulatory filings** — material disclosures, litigation, related-party transactions
- **Industry benchmarks** — sector average margins, growth rates, and valuation multiples
- **Macro context** — interest rate environment, commodity prices relevant to each sector

This layer contextualises the quantitative forecasts — a strong profit forecast paired with negative regulatory news carries a different risk profile than the same forecast with clean public record.

### 6. Investment Report Generation

The final output is a structured, investment-grade report:

```
Executive Summary
  ├── Portfolio overview
  ├── Top-performing companies and sectors
  └── Key risks flagged

Company Profiles (per company)
  ├── 5-year financial summary
  ├── Segment performance breakdown
  ├── Net profit forecast (1–3 year horizon with confidence bands)
  └── Qualitative assessment from open-source intelligence

Cross-Company Analysis
  ├── Profitability ranking
  ├── Sector heatmap (margin × growth)
  └── Correlation and concentration analysis

Risk Analysis
  ├── Segment concentration risk
  ├── Forecast uncertainty by company
  ├── Regulatory and reputational flags
  ├── Macro sensitivity (interest rates, FX, commodities)
  └── Earnings quality assessment

Investment Recommendations
  ├── Sector allocation view
  ├── High-conviction vs. watch-list companies
  └── Monitoring triggers
```

---

## Challenges Solved

| Challenge | Approach |
|-----------|---------|
| Inconsistent report formats across companies | Adaptive parser with table detection and fallback OCR |
| Segment names differ across years (reclassifications) | Fuzzy segment matching + canonical segment taxonomy |
| One-off items distorting profit trends | Rule-based exceptional item stripping before forecasting |
| Missing data years | Interpolation + uncertainty widening in forecast confidence bands |
| LLM hallucination on financial figures | All numbers in the report are sourced from extracted tables, not generated |
| Short time series (< 5 years of filings) | Transfer learning from sector peers to augment sparse company history |

---

## Stack

| Component | Tool |
|-----------|------|
| PDF / OCR ingestion | pdfplumber + Tesseract |
| Financial table extraction | Custom parser + LLM-assisted structuring |
| Time series forecasting | statsmodels (ARIMA) + PyTorch (LSTM) |
| Open-source intelligence | News APIs + regulatory filing scrapers |
| Cross-company analysis | pandas + NumPy |
| Report synthesis | LLM (RAG over extracted financials) |
| Report output | HTML + PDF generation |
| API layer | FastAPI |

---

## Example Outputs

**Sector heatmap query:**
> *"Which sector delivered the highest net margin consistency across the portfolio over the last 5 years?"*
> → Financial Services: avg 18.2% net margin, low variance. Energy: avg 12.1%, high cyclicality.

**Forecast query:**
> *"What is the projected net profit for Company X in FY2026?"*
> → ₹4,240 Cr (LSTM forecast) · 90% confidence interval: ₹3,800 Cr – ₹4,680 Cr

**Risk flag:**
> *"Company Y's Retail segment has shown 3 consecutive years of margin compression from 14% to 8%. Combined with recent news of key management exits, this segment warrants a risk flag before increasing allocation."*

---

## License

MIT
