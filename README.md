# MesoSim's Strategy Library

This repository contains the strategy definitions of [MesoSim's](https://mesosim.io) built-in template library, as JSON.
They match the templates in the MesoSim portal's Templates page.

## Structure
 - [complete-strategies](complete-strategies): ready-to-use options strategies (published, classic, hedges and earlier examples)
 - [feature-examples](feature-examples): demonstrations of key MesoSim features

## How to run

Open the MesoSim portal, create a new backtest from a strategy definition, paste the JSON and run it.
You can also start from the same template on the portal's Templates page, or submit the definition through the MesoSim API.

## Contents

### Published strategies

Strategies studied on the [Deltaray blog](https://blog.deltaray.io).

| Template | Description | File |
|---|---|---|
| Boxcar | Ten 8-DTE put credit spreads with a put debit spread · Thursdays and Fridays — Dan Harvey's original Boxcar, the first trade we studied on the blog: ten short-dated put credit spreads with a put debit spread that sets the position's delta. Our VolZilla review recommends it over Boxcar-NG. | [Boxcar.json](complete-strategies/Boxcar.json) |
| Boxcar-NG | 8-DTE put credit spreads with a put debit spread — Our optimised take on Dan Harvey's Boxcar: a stack of short-dated put credit spreads with a small put debit spread underneath. | [BoxcarNG.json](complete-strategies/BoxcarNG.json) |
| Chital | Double diagonal · 4 / 7 DTE · 10Δ · up to 10 open — Our short-term SPX double diagonal: a call and a put sold 4 days out, against a call and a put of the same delta bought 7 days out. It started as a question on Reddit in 2022; today's rules open a position every day and check the exits every 5 minutes. | [Chital.json](complete-strategies/Chital.json) |
| Composite Seasonality | 10Δ short put on calendar-signal days · 5 or 1 DTE — Sells puts only on the days Quantpedia's calendar signals favour: month ends, option-expiration Mondays, FOMC-minutes days and paydays. | [QuantPedia-Seasonality.json](complete-strategies/QuantPedia-Seasonality.json) |
| GeneticRhino 25Q4 | Rhino tuned by a genetic optimiser · 99 DTE — A complete trade plan from the Rhino family, tuned by a genetic optimiser: a broken-wing put butterfly for the downside and a call calendar for the upside. | [GeneticRhino-SPX-25Q4.json](complete-strategies/GeneticRhino-SPX-25Q4.json) |
| GLD put-write | 30 DTE · 25Δ · up to 10 open — The strategy from the GLD put-write article: premium on gold, which moves differently from equities. | [GLD-PutWrite.json](complete-strategies/GLD-PutWrite.json) |
| NetZero | Delta-neutral broken-wing put butterfly · 70 DTE — Uses put skew to open a butterfly with almost no delta, for a small credit or debit. | [NetZero.json](complete-strategies/NetZero.json) |
| SuperBull, relaxed | Call debit spread · 65 DTE — A directional trade with defined risk: the relaxed exits of the SuperBull study. | [SuperBull-Relaxed.json](complete-strategies/SuperBull-Relaxed.json) |
| Theta Engine | Short puts sized from account value · 90 DTE — Sizes each short put from account value, aiming for a steady daily theta. | [ThetaEngine.json](complete-strategies/ThetaEngine.json) |
| Theta Engine, volatility hedged | Theta Engine with a long put hedge added by an adjustment — Shows what a volatility hedge costs and saves on the same short-put engine. | [VolatilityHedgedThetaEngine.json](complete-strategies/VolatilityHedgedThetaEngine.json) |
| Weekend Effect | Friday-to-Monday short strangle · 3 DTE — Tests whether options lose more value over the weekend than the market moves. | [WeekendEffect.json](complete-strategies/WeekendEffect.json) |

### Classic strategies

The well-known option strategies, most following shared 45-DTE rules.

| Template | Description | File |
|---|---|---|
| Bear call spread | 45 DTE · 30Δ / 16Δ · managed — The bull put spread mirrored to the call side: a bearish trade with capped risk, under the shared 45-DTE rules. | [SPX-45DTE-BearCallSpread.json](complete-strategies/SPX-45DTE-BearCallSpread.json) |
| Box spread | Long box · strikes 500 points apart · 90 DTE — Earns the interest rate priced into SPX options, which MesoSim doesn't pay on cash. In a Portfolio it shows what the capital you give it would earn in boxes instead of in another strategy: an allocation, not extra yield on that strategy's collateral. | [SPX-BoxSpread.json](complete-strategies/SPX-BoxSpread.json) |
| Breakeven iron condor | 0DTE · hourly entries · each side stopped at the whole credit — John Einar Sandvand's breakeven iron condor: when one side is stopped, the other side's credit brings the day back to about zero. | [SPX-0DTE-BreakevenIronCondor.json](complete-strategies/SPX-0DTE-BreakevenIronCondor.json) |
| Bull put spread | 45 DTE · 30Δ / 16Δ · managed — The defined-risk version of the short put, under the shared 45-DTE rules. | [SPX-45DTE-BullPutSpread.json](complete-strategies/SPX-45DTE-BullPutSpread.json) |
| Bull put spread, RUT | 45 DTE · 30Δ / 16Δ · managed — The 45-DTE bull put spread on the Russell 2000, with the SPX version's rules. Its options have usually priced more volatility than SPX's, so the same rules collect more credit and carry more risk. | [RUT-45DTE-BullPutSpread.json](complete-strategies/RUT-45DTE-BullPutSpread.json) |
| Call calendar | 45 / 75 DTE · same strike — A true calendar: same strike, two expirations. | [SPX-45DTE-Calendar.json](complete-strategies/SPX-45DTE-Calendar.json) |
| Call diagonal | 130 / 170 DTE · delta-neutral — A long-vega diagonal that stays delta-neutral at entry. | [SPX-Calendar.json](complete-strategies/SPX-Calendar.json) |
| Double diagonal | 4 / 7 DTE · 10Δ · up to 10 open — A short-term double diagonal: a call and a put sold 4 days out, against a call and a put of the same delta bought 7 days out. A new position opens every day. | [Double-Diagonal-SPX.json](complete-strategies/Double-Diagonal-SPX.json) |
| Iron butterfly, 0DTE | At-the-money shorts · 50-point wings — Sells the at-the-money straddle for the day and caps both sides with wings. | [SPX-0DTE-IronFly.json](complete-strategies/SPX-0DTE-IronFly.json) |
| Iron butterfly, 45 DTE | At-the-money shorts · 16Δ wings · managed — More credit than the iron condor, in exchange for a narrower range to profit in. | [SPX-45DTE-IronFly.json](complete-strategies/SPX-45DTE-IronFly.json) |
| Iron condor | 45 DTE · 16Δ / 5Δ · managed — The strangle with wings: compare what the wings cost against what they save. | [SPX-45DTE-IronCondor.json](complete-strategies/SPX-45DTE-IronCondor.json) |
| Iron condor, 0DTE | 5Δ shorts · 25-point wings — Same-day expiry: how far-out-of-the-money condors behave intraday. | [SPX-0DTE-IronCondor.json](complete-strategies/SPX-0DTE-IronCondor.json) |
| Iron condor, RUT | 45 DTE · 16Δ / 5Δ · managed — The 45-DTE iron condor on the Russell 2000, with the SPX version's rules: the same trade with richer premium and a more volatile underlying. | [RUT-45DTE-IronCondor.json](complete-strategies/RUT-45DTE-IronCondor.json) |
| Long straddle | 45 DTE · at the money · exit at 21 DTE — The first long-volatility template, honest about the cost of carry. | [SPX-45DTE-LongStraddle.json](complete-strategies/SPX-45DTE-LongStraddle.json) |
| Multiple-entry iron condor (MEIC) | 0DTE · 5 entries, 30 min apart · 25-point wings — Tammy Chambless's multiple-entry iron condor: entries spread over the afternoon smooth out the day's result. | [SPX-0DTE-MEIC.json](complete-strategies/SPX-0DTE-MEIC.json) |
| Poor man's covered call | 80Δ call a year out · short 30Δ call rolled at 21 DTE — The covered call without stock: a long-dated call stands in for the shares. | [SPX-PMCC.json](complete-strategies/SPX-PMCC.json) |
| Put butterfly | 45 DTE · body at the money · 50-point wings · managed — The even-winged butterfly that broken-wing ones such as NetZero start from: a small debit for a large payout if SPX ends near the body. | [SPX-45DTE-PutButterfly.json](complete-strategies/SPX-45DTE-PutButterfly.json) |
| Put credit spread, 0DTE | 5Δ short · 25-point wing — The put side of the 0DTE iron condor on its own. | [SPX-0DTE-PutCreditSpread.json](complete-strategies/SPX-0DTE-PutCreditSpread.json) |
| Short put | 45 DTE · 30Δ · managed — The baseline under the shared 45-DTE rules: the bull put spread's short strike without the long put. | [SPX-45DTE-ShortPut.json](complete-strategies/SPX-45DTE-ShortPut.json) |
| Short put, 10Δ | 45 DTE · no target or stop · out after 30 days — The simplest premium-selling trade: no profit target and no stop, closed after 30 days. The managed short put is the baseline under the shared rules. | [SPX-ShortPut.json](complete-strategies/SPX-ShortPut.json) |
| Short straddle | 160 DTE · exit on delta — Sells the most volatility for the money, and shows an exit on position delta. | [SPX-Straddle.json](complete-strategies/SPX-Straddle.json) |
| Short strangle | 45 DTE · 16Δ · managed — The baseline most traders expect: the 45-DTE, 16Δ strangle, managed at 50 % and 21 DTE. | [SPX-45DTE-Strangle.json](complete-strategies/SPX-45DTE-Strangle.json) |
| Short strangle, delta-balanced | 160 DTE · 10Δ · re-centred by adjustments — The clearest example of adjustments: two rules keep a short strangle close to delta-neutral. | [SPX-Strangle-Adjusting.json](complete-strategies/SPX-Strangle-Adjusting.json) |
| Weekend put-write, 1DTE | At-the-money short put · Friday to Monday — Tests the weekend premium in at-the-money puts: whether a 1DTE put sold on Friday and held over the weekend earns more than one sold on other days. | [SPX-1DTE-WeekendPutWrite.json](complete-strategies/SPX-1DTE-WeekendPutWrite.json) |

### Hedges

Positions that pay in a crash or a volatility spike.

| Template | Description | File |
|---|---|---|
| Tail puts | 5Δ puts · 120 DTE · rolled at 60 DTE — Pays in a crash. On its own it bleeds; its value shows next to a short-premium strategy. | [SPX-TailPuts.json](complete-strategies/SPX-TailPuts.json) |

### Feature examples

Small examples, each showing one MesoSim feature.

| Template | Description | File |
|---|---|---|
| Add a leg | An adjustment that adds a leg to an open position. | [SPX-AddLegAdjustment.json](feature-examples/SPX-AddLegAdjustment.json) |
| Add a put debit spread | Opens a long call, then an adjustment adds a put debit spread. | [SPX-AddPDSAdjustment.json](feature-examples/SPX-AddPDSAdjustment.json) |
| Call credit spread | Strike selection by option price, on a 60-DTE call credit spread. | [SPX-CallCreditSpread.json](complete-strategies/SPX-CallCreditSpread.json) |
| Call debit spread | Strike selection by delta, on a 30-DTE call debit spread. | [SPX-CallDebitSpread.json](complete-strategies/SPX-CallDebitSpread.json) |
| Choose the option root (SPXW) | Picks contracts from a named option root. | [SPX-Entry-RootSelector.json](feature-examples/SPX-Entry-RootSelector.json) |
| Complex strike selector: delta to theta | Picks the long strike that brings delta/theta to a target, on RUT. | [RUT-ComplexStrikeSelector-DeltaToTheta.json](feature-examples/RUT-ComplexStrikeSelector-DeltaToTheta.json) |
| Delta hedging, two ways | An unhedged 10Δ strangle to hedge two ways: with options, as [SPX-Strangle-Adjusting] does, or with the underlying in Portfolio Builder. | [FEAT-DeltaHedging.json](feature-examples/FEAT-DeltaHedging.json) |
| Enter on down days | An entry condition on the day's move, on a delta-balanced strangle. | [SPX-Entry-DownDay.json](feature-examples/SPX-Entry-DownDay.json) |
| Enter only when IV is high | An entry condition on implied volatility, on a 45-DTE short put. | [SPX-Entry-HighIV.json](feature-examples/SPX-Entry-HighIV.json) |
| Exit when theta has decayed | An exit condition on the position's remaining theta. | [SPX-Exit-ThetaDecay-Adjusting.json](feature-examples/SPX-Exit-ThetaDecay-Adjusting.json) |
| External data from a CSV | Reads your own time series into entry and exit rules. Runs only on the dates the CSV covers. | [SPX-ExternalDataCSV.json](feature-examples/SPX-ExternalDataCSV.json) |
| Multi-step adjustments | One adjustment that changes several legs in sequence. | [SPX-MultiLegAdjustment.json](feature-examples/SPX-MultiLegAdjustment.json) |
| Option valuation and solver | Prices options and solves for volatility inside expressions (options module). | [SPX-OptionValuation.json](feature-examples/SPX-OptionValuation.json) |
| Put credit spread | Strike selection by price level (StrikePrice), on a 90-DTE put credit spread whose short strike is 50 points in the money. | [SPX-PutCreditSpread.json](complete-strategies/SPX-PutCreditSpread.json) |
| Put debit spread | The Complex strike selector, on a 30-DTE put debit spread. | [SPX-PutDebitSpread.json](complete-strategies/SPX-PutDebitSpread.json) |
| Remove legs | An adjustment that closes some legs and keeps the rest. | [SPX-RemoveLegsAdjustment.json](feature-examples/SPX-RemoveLegsAdjustment.json) |
| Roll a leg to a later expiration | Keeps the strike and rolls the leg to an expiration about 30 days later, at least 190 DTE. | [SPX-MoveLegOutAdjustment.json](feature-examples/SPX-MoveLegOutAdjustment.json) |
| Staggered campaign entries | Up to four positions opened three days apart, each adjusted and closed on its own. | [SPX-Entry-Campaign-Adjusting.json](feature-examples/SPX-Entry-Campaign-Adjusting.json) |
| Timing module | Business days, calendar days and market hours in expressions. | [SPX-TimingModule.json](feature-examples/SPX-TimingModule.json) |
| Trailing stop | Exits when P&L falls from its high, tracked in a variable. | [SPX-TrailingStop.json](feature-examples/SPX-TrailingStop.json) |

### Earlier examples

Older versions of strategies that have a newer template, kept for existing work.

| Template | Description | File |
|---|---|---|
| Iron condor, 120 DTE | 15Δ shorts · 7Δ wings — A long-dated, defined-risk neutral trade with a stop loss written as an expression. | [SPX-120DTE-IronCondor.json](complete-strategies/SPX-120DTE-IronCondor.json) |
| Short put on GLD | 45 DTE · 30Δ · one position — A short put on gold. It is not the strategy from the GLD put-write article: see GLD put-write for that. | [GLD-ShortPut.json](complete-strategies/GLD-ShortPut.json) |
| Short strangle, compounding | 160 DTE · 10Δ · size grows with the account — The delta-balanced strangle with position size that grows with account value. | [SPX-Strangle-Compounding.json](complete-strategies/SPX-Strangle-Compounding.json) |

## Analyze runs in OptionNet Explorer

Once the runs are completed you can export the results from the MesoSim portal and import them to [OptionNet Explorer](https://www.optionnetexplorer.com/).
See the [MesoSim documentation](https://docs.mesosim.io) for details.

## Legal disclaimer
The content is for informational purposes only, you should not construe any such information or other material as investment, financial, or other advice. 
Nothing contained on our Site and Repository constitutes a solicitation, recommendation, endorsement, or offer to buy or sell any securities or other financial instruments 
in this or in in any other jurisdiction in which such solicitation or offer would be unlawful under the securities laws of such jurisdiction.

All Content on our Site and Repository is information of a general nature and does not address the circumstances of any particular individual or entity. 
Nothing in the Site and Repository constitutes professional and/or financial advice, nor does any information on the repository constitute a comprehensive or 
complete statement of the matters discussed or the law relating thereto. 

## License
    MesoSim's Public Strategy Library
    Copyright (C) <2022-2026>  deltaray / Tibor Kiss

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU Affero General Public License as published
    by the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU Affero General Public License for more details.

    You should have received a copy of the GNU Affero General Public License
    along with this program.  If not, see <https://www.gnu.org/licenses/>.
