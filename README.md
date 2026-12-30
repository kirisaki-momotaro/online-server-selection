# Choosing a Server with Online Learning

**Reinforcement Learning · Homework 2 · April 2023**<br>
Python · NumPy · Matplotlib

Which of 30 servers should handle the next request? The answer changes over time. I used the [Milano time series](Milano_timeseries.csv) to explore how much it helps to see the results for servers I didn’t choose.

## Three ways to choose

- **Multiplicative weights** starts every server with the same weight. After each round, servers with higher losses become less likely to be chosen.
- **Bandit feedback** reveals only the loss of the selected server. This version updates just that server’s weight, taking its selection probability into account.
- **Upper Confidence Bound (UCB)** converts loss into a gain with `1 − loss` and gives less frequently tried servers an exploration bonus.

## Results from the assignment

![Six plots comparing both weighting methods and UCB over two time horizons](docs/server-selection.png)

*From left to right, full feedback, bandit feedback and UCB. The top row uses a horizon of 1,000 rounds and the bottom row uses 7,000.*

In the longer run, the two weighting curves finished near **0.03 and 0.02**, with UCB near **0.08**. The weighting methods compare their losses with the baseline from the previous round, while UCB uses the current round. UCB also carries its earlier observations into the longer run. These details limit direct comparisons between the curves.

## Recreate the plots

Keep the CSV beside [main.py](main.py). With NumPy, pandas and Matplotlib installed, run `python main.py`. The weighted choices are random, so individual curves will vary.
