# OGDCL Financial Model – Project Brief

## Executive summary

The model values Oil & Gas Development Company Limited (OGDCL) at about Rs367 per share on a discounted-cash-flow (DCF) basis, 17% above the Rs312.89 share price of 6 November 2026. Across the Worst, Base and Best cases the value runs from Rs302 to Rs398 per share.

- **Purpose:** estimate what OGDCL is worth from its own cash flows, compare that with the market price, and show which assumptions move the answer most.
- **Method:** an integrated three-statement forecast (income statement, balance sheet, cash flow) for FY27–FY31, a DCF valuation, and a trading-multiples cross-check. All amounts are in PKR millions unless stated.
- **Result:** enterprise value of Rs816–879bn (Base case) against a market enterprise value of about Rs615bn. Cash (Rs332bn) and investments in affiliates (Rs398bn) together equal about 54% of the market capitalisation of Rs1,346bn.
- **Main message:** OGDCL looks modestly undervalued, but the upside depends on gross margin recovery, faster collection of receivables and the value placed on its investments. The Worst case sits about 3% below the market price.
- **Status:** the model passes its balance and consistency checks. Six items still need verification against source filings before external use (see Risks and limitations).

## Company overview

OGDCL (PSX: OGDC) is a Pakistani oil and gas exploration and production company. It finds and produces crude oil and natural gas and sells them to refineries and gas utilities. It is state-controlled and listed on the Pakistan Stock Exchange. OGDCL carries no borrowings and has built up a large cash balance.

Three features shape its financials:

- **Commodity and currency exposure:** revenue moves with oil prices and the PKR/USD rate, and gas prices are set under a regulated framework.
- **Large receivables:** trade receivables were Rs595bn at FY26, about 483 days of sales, reflecting delayed payment by customers in the energy chain (often called circular debt).
- **Investments outside the core business:** stakes in associates and other holdings are valued separately at about Rs398bn.

| FY26 snapshot (year to 30 June 2026) | Value |
| --- | --- |
| Revenue | Rs449.2bn |
| EBITDA (margin) | Rs231.8bn (51.6%) |
| Net income | Rs225.7bn (about Rs191.6bn excluding a one-off tax reversal of about Rs50bn) |
| Cash and equivalents | Rs332.1bn |
| Debt | Nil |
| Trade receivables | Rs594.8bn |
| Shares outstanding | 4,300.9 million |
| Market capitalisation at Rs312.89 | Rs1,345.7bn |

FY24–25 figures are consolidated and FY26 figures are from separate accounts, so year-on-year comparisons are indicative.

## Objective and scope

The objective is to build a transparent, auditable valuation of OGDCL that a corporate reader can follow, test and challenge. It answers three questions:

1. What is OGDCL worth based on the cash it is expected to generate?
2. How does that compare with the market price and with listed peers?
3. Which assumptions matter most, and how wrong can the answer be?

A valuation done on one spreadsheet of guesses cannot answer the third question. The model therefore links every forecast to one Inputs sheet, keeps the statements consistent with each other, and lets a reader change one assumption and see the result move.

**In scope:** FY27–FY31 forecast, DCF, trading comparables, scenarios and sensitivities. **Out of scope:** a full oil-price, production and reserves build, share-price targets for trading, and investment advice.

## Model architecture

The model is a three-statement model feeding a DCF, because a valuation is only as reliable as the forecast beneath it. Linking income statement, balance sheet and cash flow forces every assumption to be consistent: profit becomes cash, cash is used for capex and dividends, and the balance sheet must still balance. A DCF built on stand-alone revenue and margin guesses has no such check.

Information flows in one direction through seven sheets:

| Sheet | Role |
| --- | --- |
| Inputs | Every hard-coded assumption: market data, WACC inputs, drivers, scenario cases, peer data |
| Model | Income statement, balance sheet, cash flow, and supporting schedules (working capital, PP&E, debt, equity) |
| DCF | Unlevered free cash flow, WACC, terminal value, equity bridge, sensitivity tables |
| Comps | Trading multiples of listed peers and the implied value of OGDCL |
| Football Field | Valuation ranges from each method on one chart |
| Dashboard | Integrity checks, headline valuation and financial summary |
| Review Log | Changes made after review and items still to verify |

A scenario switch on Inputs selects the Base, Best or Worst case for revenue growth, gross margin, receivable days and capex. Forecast cells are formulas only, and input cells are in blue, so a reviewer can see what is assumed and what is calculated.

## Valuation approach

The model uses two methods that check each other: intrinsic value from the DCF, and relative value from listed peers.

**Why a DCF.** OGDCL is a long-lived, cash-generating business with no debt, so its value is the present value of the cash it can pay out. A DCF values it on its own fundamentals instead of today's market mood, and it makes every assumption visible and testable.

- **Free cash flow:** operating profit after tax (at 34%), plus depreciation, less capex and working-capital investment, for FY27–FY31. Interest income is excluded, because cash is added separately in the bridge.
- **Discount rate (WACC):** 17.95%. The risk-free rate is the 12.85% 10-year government bond yield, plus a beta of 0.85 times a 6% equity risk premium. Debt weight is zero, so WACC equals the cost of equity.
- **Terminal value:** two methods that cross-check. A perpetuity growth rate of 4.5% implies an exit multiple of 3.4x EBITDA; a 3.0x exit multiple implies 2.8% growth. Terminal value is about 55% of enterprise value.
- **Equity bridge:** enterprise value, plus cash (Rs332bn), plus investments in affiliates (Rs398bn), less debt and minority interests (both nil), divided by 4,300.9 million shares.

**Why comparables.** Trading multiples show how the market prices similar companies, so they test whether the DCF is out of line. The model uses EV/EBITDA of three listed peers (PPL, MARI, POL). The peer median is 2.3x against OGDCL at about 2.7x. With only three peers the result is indicative, so the Football Field uses the 25th–75th percentile range rather than the full spread.

**Football Field.** It plots the enterprise value range from each method next to the current market value of about Rs615bn, so the reader sees where methods agree and where they do not.

## Key assumptions and forecast

The Base case assumes revenue grows from Rs449bn in FY26 to Rs613bn in FY31, EBITDA rises to Rs329bn, and free cash flow reaches Rs145bn by FY31. Net income dips in FY27 to Rs190bn because the FY26 figure included a one-off tax reversal and associates' profits, which the model values in the bridge instead of in earnings.

| Driver | FY24–26 actual | Base-case forecast |
| --- | --- | --- |
| Revenue growth | −13.5% (FY25), +12.0% (FY26) | +15% FY27, then 2% to 6% a year |
| Gross margin | 68.6%, 66.1%, 63.5% | 67.5% in FY27, fading to 64.0% |
| SG&A (% of sales) | 1.9%, 1.9%, 2.5% | 2.3% |
| Other operating costs (% of sales) | 6.0%, 8.3%, 9.4% | 8.0% |
| Capex (% of sales) | 9.8%, 18.3%, 25.4% | 20% fading to 15% |
| Receivable days | 500, 558, 483 | 420 falling to 375 |
| Tax rate | 30.2%, 41.0%, 6.9% (one-off) | 34% |
| Dividend payout | 17.6%, 64.4%, 30.5% | 45% |

The FY27 growth and margin step-up are analyst assumptions and are not yet backed by Q1 FY27 results. Because OGDCL pays out less than it earns, cash on the balance sheet grows to about Rs664bn by FY31 in the Base case.

## What the model tells us

On Base-case assumptions the DCF puts OGDCL at Rs360–374 per share, 15–20% above the Rs312.89 market price. The market is valuing the operating business at about 2.7x EBITDA, which is low for a company with no debt and a large cash balance.

| Base case, Rs millions unless stated | Perpetuity growth | Exit multiple | Average |
| --- | --- | --- | --- |
| Enterprise value | 878,849 | 816,429 | 847,639 |
| Equity value | 1,609,215 | 1,546,795 | 1,578,005 |
| Value per share (Rs) | 374.2 | 359.6 | 366.9 |
| Upside to Rs312.89 | 19.6% | 14.9% | 17.3% |

Four points matter most when reading the result:

- **Scenarios:** average value per share is Rs302 in the Worst case, Rs367 in Base and Rs398 in Best. The Worst case combines lower growth and margins, slower receivable collection and higher capex, and it lands about 3% below the market price. The upside is therefore not guaranteed.
- **Investments drive a large share of value:** the Rs398bn of affiliates and investments is about 30% of the market capitalisation. If only half were counted, value falls to about Rs321 per share, roughly the market price.
- **Peers give a wider range:** applying the 25th–75th percentile of peer multiples to OGDCL's FY26 EBITDA gives Rs291–424 per share. The median (2.3x) gives Rs296, below the market price, and the upper end is lifted by one outlier peer.
- **Timing:** the value is as at 30 June 2026, while the price is from 6 November 2026. Rolling the value forward at the cost of equity gives about Rs389 per share, before deducting dividends paid in between.

The Football Field puts the DCF enterprise value at Rs800–977bn (perpetuity method) and Rs651–995bn (exit multiple), against Rs520–1,095bn from peers and Rs615bn at market. The market value sits below both DCF ranges and in the lower half of the peer range, which is consistent with modest undervaluation.

## Risks and limitations

The valuation is only as good as its assumptions, and several are still unsupported. The main limits are:

- **No explicit commodity drivers.** Revenue is forecast as a growth rate and margin, not from oil price, exchange rate and production volumes. Oil price or PKR moves are tested only through the Best and Worst cases.
- **Receivables and circular debt.** The Base case assumes receivable days fall from 483 to 375. If collection does not improve, free cash flow is lower.
- **Discount rate.** The beta of 0.85 and equity risk premium of 6% are assumptions. A one-point change in WACC moves value per share by about Rs8–15.
- **Terminal value.** About 55% of enterprise value comes after FY31.
- **Thin peer data.** Three peers, with aggregator-sourced figures (one with implied cash and one stale).
- **Mixed accounting basis.** FY24–25 are consolidated and FY26 is separate, and some FY26 lines are estimates.

Items to verify against source filings before the model is used externally:

1. Whether the Rs398bn of investments overlaps cash or other current assets.
2. FY26 on a consistent accounting basis.
3. Support for the FY27 growth and margin assumptions, for example Q1 FY27 results.
4. Peer data, and whether to add peers or consensus EBITDA.
5. Dividends paid since 30 June 2026, before using the roll-forward option.
6. Support for the beta and equity risk premium.

The forecast also drops finance cost (about Rs5bn in FY26) because debt is zero. This does not change the DCF but overstates forecast net income.

