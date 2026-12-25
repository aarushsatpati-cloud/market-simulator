# FTTP Mock Market Simulator

An interactive, browser-based market-making and probability simulation built to explore core quantitative trading concepts—specifically **Expected Value (EV)**, **Bid/Ask spreads**, and **Adverse Selection**—modeled after the mock trading games in Jane Street's First-year Trading and Technology Program (FTTP).

## Live Demo
Play it directly in your browser: https://aarushsatpati-cloud.github.io/market-simulator/

## How It Works
- **The Market:** Each round starts with 3 hidden 6-sided dice (public initial EV = **10.50**). Dice are revealed one at a time across 3 stages.
- **Your Role:** Act as the market maker by setting a **Bid** (buy price) and **Ask** (sell price) using sliders or direct inputs.
- **The Bots:** Trade against three distinct simulated counterparties:
  1. **Arbitrage Bot:** Trades strictly when your quoted price misprices the public Expected Value.
  2. **Noise Trader:** Submits randomized buy/sell flow regardless of fair value.
  3. **Informed Bot:** Receives a noisy private signal of the true hidden sum, testing your ability to widen spreads and manage **adverse selection**.
- **Analytics:** Tracks live Position, Average Entry Price, Cash Flow, Round Est. PnL, EV Accuracy, and a cumulative PnL sparkline chart.

## Math Behind the Model
At any stage of the round, the public Expected Value is calculated as:

`EV = (Sum of Revealed Dice) + (Number of Hidden Dice × 3.5)`

To stay profitable, your goal is to keep your **Bid ≤ EV ≤ Ask** and widen your spread when trading against informed order flow.

## Built With
- Single-file HTML/CSS/JavaScript (prototype designed and built with AI-assisted development to focus on modeling probability and market mechanics).
