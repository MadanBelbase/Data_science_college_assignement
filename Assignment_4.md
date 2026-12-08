# Binomial Distribution vs Normal Distribution

## 1. Binomial Distribution

A **Binomial Distribution** is a discrete probability distribution that describes the probability of obtaining a specific number of successes in a fixed number of independent trials, where each trial has only two possible outcomes: success or failure.

### Conditions
- A fixed number of trials ($n$).
- Each trial has two possible outcomes: success or failure.
- All trials are independent of one another.
- The probability of success ($p$) remains constant for every trial.

### Probability Formula

$$
P(X=x)=\binom{n}{x}p^x(1-p)^{n-x}
$$

### Parameters

| Symbol | Description |
|:---:|---|
| $n$ | Total number of independent trials |
| $x$ | Number of successful outcomes |
| $p$ | Probability of success in each trial |
| $1-p$ | Probability of failure in each trial |

### Example: Tossing a Coin

Suppose a fair coin is tossed 5 times. Calculate the probability of obtaining exactly 3 heads.

**Given:**
- $n=5$
- $x=3$
- $p=0.5$

**Solution:**

Using the binomial probability formula,

$$
P(X=3)=\binom{5}{3}(0.5)^3(1-0.5)^{5-3}
$$

$$
=10\times(0.5)^3\times(0.5)^2
$$

$$
=10\times0.125\times0.25
$$

$$
\boxed{P(X=3)=0.3125}
$$

**Answer: 31.25%**

---

## 2. Normal Distribution

A **Normal Distribution** is a continuous probability distribution in which observations are distributed symmetrically around the mean, producing a bell-shaped curve. Most observations are concentrated near the mean, while fewer observations occur farther away from it.

### Characteristics

1. It has a bell-shaped and symmetrical curve.
2. The mean, median, and mode are equal.
3. The total area under the curve is equal to 1 (100%).
4. Approximately 68% of the observations lie within one standard deviation of the mean.
5. Approximately 95% of the observations lie within two standard deviations of the mean.
6. Approximately 99.7% of the observations lie within three standard deviations of the mean.

### Probability Density Function (PDF)

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}
e^{-\frac{(x-\mu)^2}{2\sigma^2}}
$$

### Parameters

| Symbol | Description |
|:---:|---|
| $x$ | Value of the continuous random variable |
| $\mu$ | Mean of the distribution |
| $\sigma$ | Standard deviation of the distribution |
| $\pi$ | Mathematical constant (approximately 3.14159) |
| $e$ | Euler's number (approximately 2.71828) |

### Empirical Rule (68-95-99.7 Rule)

The empirical rule describes how data is distributed around the mean in a normal distribution.

| Range | Percentage of Observations |
|---|---:|
| $\mu\pm1\sigma$ | 68% |
| $\mu\pm2\sigma$ | 95% |
| $\mu\pm3\sigma$ | 99.7% |

---

## 3. Differences Between Binomial and Normal Distribution

| Basis | Binomial Distribution | Normal Distribution |
|---|---|---|
| Type | Discrete probability distribution | Continuous probability distribution |
| Values | Takes countable integer values | Takes any real value within its range |
| Parameters | $n$ and $p$ | $\mu$ and $\sigma$ |
| Shape | Can be symmetric or skewed | Bell-shaped and symmetric |
| Application | Counting successes in repeated trials | Representing continuous measurements such as height, weight, and examination marks |
| Probability | Probability of individual outcomes or specific counts | Probability of values within a given interval |

### Conclusion

Binomial and normal distributions are two important probability distributions used in statistics. The binomial distribution is mainly used to calculate the probability of obtaining a specific number of successes in a fixed number of independent trials. In contrast, the normal distribution is used to describe continuous data that follows a symmetrical, bell-shaped pattern.

Furthermore, a binomial distribution can be approximated by a normal distribution when the number of trials is sufficiently large and the conditions $np\geq5$ and $n(1-p)\geq5$ are satisfied. This approximation makes it easier to calculate probabilities for binomial distributions involving a large number of trials.