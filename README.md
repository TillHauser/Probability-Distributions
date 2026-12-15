# Probability Distributions

Jupyter notebooks on common probability distributions, one notebook per distribution. Each notebook proves its results and checks them by simulation.

## Notebooks

**Discrete distributions**

- [Bernoulli](Discrete_distributions/Bernoulli.ipynb): a single trial with two outcomes
- [Binomial](Discrete_distributions/Binomial.ipynb): the number of successes in $n$ independent trials
- [Geometric](Discrete_distributions/Geometric.ipynb): the number of failures before the first success
- [Poisson](Discrete_distributions/Poisson.ipynb): the number of events in a fixed interval
- [Negative binomial](Discrete_distributions/Negative_binomial.ipynb): the number of failures before the $r$-th success

**Continuous distributions**

- [Uniform](Continuous_distributions/Uniform.ipynb): all values in an interval equally likely
- [Normal](Continuous_distributions/Normal.ipynb): the bell curve
- [Exponential](Continuous_distributions/Exponential.ipynb): waiting times without memory
- [Gamma](Continuous_distributions/Gamma.ipynb): sums of exponential waiting times
- [Weibull](Continuous_distributions/Weibull.ipynb): lifetimes with decreasing, constant or increasing risk of failure
- [Beta](Continuous_distributions/Beta.ipynb): random proportions in $[0,1]$
- [Pareto](Continuous_distributions/Pareto.ipynb): heavy tails and infinite moments

## What each notebook contains

- three examples of where the distribution shows up in practice;
- the definition, the cumulative distribution function and the moment generating function;
- the expected value and the variance;
- characteristic properties, such as memorylessness, sums or scaling;
- relationships with the other distributions, linked across the notebooks;
- a simulation that compares Python's `random`, NumPy, SciPy and a sampling method built from the results of the notebook.

Every statement about a distribution is proved. Only general facts are used without proof, such as properties of moment generating functions and the large limit theorems. Every property is checked by a simulation. The notebooks assume a standard course in probability and statistics.

## Running the notebooks

The notebooks need Python 3.12 or later, NumPy, SciPy and Matplotlib:

```
pip install numpy scipy matplotlib jupyter
jupyter notebook
```

All simulations use a fixed seed, so every run gives the same results.

## License

[MIT](LICENSE)
