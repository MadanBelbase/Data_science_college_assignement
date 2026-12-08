# Probability Distribution Functions (Short Notes)

## 1. Introduction

A **Probability Distribution** describes how probabilities are assigned to the possible values of a random variable.

A random variable is a variable whose value is determined by the outcome of a random experiment.

### Types of Probability Distribution

1. Discrete Probability Distribution
2. Continuous Probability Distribution

---

## 2. Discrete Probability Distribution

A **Discrete Probability Distribution** describes a random variable that takes a finite or countably infinite number of distinct values.

It is represented by the **Probability Mass Function (PMF)**, which gives the probability of each possible value of a discrete random variable.

### Formula

$$
P(X=x)=p(x)
$$

### Properties

1. **Non-negative probability:**

$$
P(X=x)\geq0
$$

2. **Sum of all probabilities equals 1:**

$$
\sum_x P(X=x)=1
$$

3. **Probability lies between 0 and 1:**

$$
0\leq P(X=x)\leq1
$$

### Example: Rolling a Fair Dice

When a fair six-sided dice is rolled, the possible outcomes are 1, 2, 3, 4, 5, and 6. Each outcome has an equal probability of occurring.

| Outcome ($X$) | Probability |
|:---:|:---:|
| 1 | $1/6$ |
| 2 | $1/6$ |
| 3 | $1/6$ |
| 4 | $1/6$ |
| 5 | $1/6$ |
| 6 | $1/6$ |

**Total probability:**

$$
\sum_x P(X=x)=6\times\frac{1}{6}=1
$$

---

## 3. Continuous Probability Distribution

A **Continuous Probability Distribution** describes a random variable that can take any real value within a specified range or interval.

It is represented by the **Probability Density Function (PDF)**, which describes the probability density of a continuous random variable.

### Formula

$$
f(x)
$$

Probability over an interval:

$$
P(a\leq X\leq b)=\int_a^b f(x)\,dx
$$

### Properties

1. **Non-negative probability density:**

$$
f(x)\geq0
$$

2. **Total area under the curve equals 1:**

$$
\int_{-\infty}^{\infty}f(x)\,dx=1
$$

3. **Probability of an exact value is zero:**

$$
P(X=a)=0
$$

### Examples

- Height of a person.
- Weight of a student.
- Temperature.
- Time taken to complete a task.

---

## 4. Cumulative Distribution Function (CDF)

The **Cumulative Distribution Function (CDF)** represents the probability that a random variable takes a value less than or equal to a specified value.

### Formula

$$
F(x)=P(X\leq x)
$$

For a discrete random variable:

$$
F(x)=\sum_{t\leq x}P(X=t)
$$

For a continuous random variable:

$$
F(x)=\int_{-\infty}^{x}f(t)\,dt
$$

---

## 5. Difference Between PMF, PDF and CDF

| Function | Full Form | Purpose |
|---|---|---|
| PMF | Probability Mass Function | Gives the probability of an individual value of a discrete random variable |
| PDF | Probability Density Function | Describes the probability density of a continuous random variable |
| CDF | Cumulative Distribution Function | Gives the cumulative probability up to a specified value |

---

## 6. Applications

1. Machine Learning and Artificial Intelligence.
2. Statistical Analysis and Data Science.
3. Weather Forecasting.
4. Risk Assessment.
5. Financial Analysis.
6. Scientific Research.

---

## 7. Conclusion

Probability distribution is a fundamental concept in statistics that describes how probabilities are assigned to the possible values of a random variable.

Discrete probability distributions use the Probability Mass Function (PMF), while continuous probability distributions use the Probability Density Function (PDF). The Cumulative Distribution Function (CDF) is used for both types of random variables to represent cumulative probability up to a specified value.