# How Often Must a Forecaster Say "Not Yet"? Calibration and Swap Regret with a Finite Warm-Up

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/how-often-must-a-forecaster-say-not-yet-calibration-and-swap-regret-with-a-finite-warm-up.html) | [DOI](https://doi.org/10.5281/zenodo.25680229)

How often must a probability forecaster admit that a forecast does not yet have a reliable track record?

A forecast is trusted at level ε if the average outcome over all previous uses of the same value is within ε of it when the forecast is made. We give a simple randomized forecaster with O(1/ε³) untrusted forecasts in expectation against any adversary, over an infinite horizon and without knowing it. At least of order ε⁻³/log(1/ε) are necessary, even if the forecaster knows all outcome probabilities. For recommendations of one of K actions, trusted if no other action was better by more than ε on the same rounds, the optimal number of untrusted recommendations is of order K log K/ε².

Keywords: online calibration, probability forecasting, swap regret, multicalibration, correlated equilibrium, trustworthy predictions
