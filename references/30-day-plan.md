# 📅 The 30-Day Plan

One focused hour a day. Each day has **one thing to read or watch**, **one thing to do**, and usually **one Claude button** to learn faster. Tick the boxes as you go (fork the repo and edit this file, or copy it into your notes).

> [!NOTE]
> Fell behind? Skip ahead. Momentum beats perfection. The full reference is the learning map.

## Week 1 · Probability intuition

- [ ] **Day 1**: Read Stage 0. Write down in one paragraph why you want to learn this.
- [ ] **Day 2**: [Bayes' theorem](https://hft.md/learn/bayes/). Do the “make your guess” puzzle.
- [ ] **Day 3**: [Expected value](https://hft.md/learn/expectation/). [![Ask Claude](https://img.shields.io/badge/Ask_Claude-D97757?style=flat-square&logo=claude&logoColor=white)](https://claude.ai/new?q=Give%20me%205%20trading-flavoured%20expected%20value%20problems%2C%20one%20at%20a%20time%2C%20including%20costs.%20Wait%20for%20my%20answer%20each%20time)
- [ ] **Day 4**: [Variance](https://hft.md/learn/variance/) and [why volatility scales with √t](https://hft.md/formulas/time-series/volatility-scaling/).
- [ ] **Day 5**: [Distributions](https://hft.md/learn/distributions/). Read fat tails.
- [ ] **Day 6**: [Correlation](https://hft.md/learn/correlation/). Read [diversification](https://hft.md/formulas/risk/diversification/).
- [ ] **Day 7**: Review. [![Ask Claude](https://img.shields.io/badge/Ask_Claude-D97757?style=flat-square&logo=claude&logoColor=white)](https://claude.ai/new?q=Quiz%20me%20with%2010%20mixed%20questions%20on%20Bayes%2C%20expected%20value%2C%20variance%2C%20distributions%20and%20correlation%20for%20trading.%20One%20at%20a%20time%3B%20keep%20score)

## Week 2 · Statistics & Python

- [ ] **Day 8**: Install Python and run your first script: code/README.md.
- [ ] **Day 9**: [LLN & CLT](https://hft.md/learn/lln-clt/). Why one lucky year proves nothing.
- [ ] **Day 10**: [Confidence intervals](https://hft.md/learn/confidence-intervals/) + [t-statistic](https://hft.md/formulas/statistics/t-statistic/).
- [ ] **Day 11**: [Regression](https://hft.md/learn/regression/). Compute a stock's beta in Python.
- [ ] **Day 12**: Data day: data sources. Download SPY, TLT, GLD; compute returns, vol, correlation, drawdown.
- [ ] **Day 13**: Time series basics: autocorrelation, mean reversion, volatility clustering.
- [ ] **Day 14**: Review and rest. Skim the glossary.

## Week 3 · Strategies

- [ ] **Day 15**: Strategy families. Who is on the other side of each trade?
- [ ] **Day 16**: Time-series momentum. Run `python code/strategies/time_series_momentum.py`.
- [ ] **Day 17**: Cross-sectional momentum. Run its script.
- [ ] **Day 18**: Value + quality.
- [ ] **Day 19**: Low volatility. Run its script; compare Sharpe, not CAGR.
- [ ] **Day 20**: FX carry + vol risk premium: “selling insurance”.
- [ ] **Day 21**: Pairs trading. Run it on two tickers you choose.

## Week 4 · Backtesting, risk, Claude

- [ ] **Day 22**: The 12 backtesting pitfalls.
- [ ] **Day 23**: Metrics that matter. Run any strategy with `--synthetic`. Does it “work” on noise?
- [ ] **Day 24**: Pre-flight checklist. Apply it to one script.
- [ ] **Day 25**: Position sizing + Kelly + [hft.md Kelly lesson](https://hft.md/learn/kelly/).
- [ ] **Day 26**: Drawdowns & crashes.
- [ ] **Day 27**: Claude Code setup. Open this repo in Claude Code and try `/learn`.
- [ ] **Day 28**: Workflow: idea → spec → backtest. Write the spec for your own idea.
- [ ] **Day 29**: Backtest your idea with a hold-out. Ask the skeptic: [![Ask Claude](https://img.shields.io/badge/Ask_Claude-D97757?style=flat-square&logo=claude&logoColor=white)](https://claude.ai/new?q=Act%20as%20a%20hostile%20quant%20reviewer.%20I%27ll%20paste%20my%20backtest%20code%20and%20results%3B%20give%20pass%2Ffix%2Freject%20with%20reasons%20and%20the%20next%203%20tests%20to%20run)
- [ ] **Day 30**: Write your rules for paper trading: max loss per day, exit criteria, what would prove you wrong. 🎉

**Finished?** Post your Day-30 backtest chart and compare it with the checklist.


