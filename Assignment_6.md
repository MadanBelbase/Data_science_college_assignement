# Assignment 6: Point Biserial Correlation with Numerical Example

## 1. Introduction

Point Biserial Correlation is a statistical technique used to measure the strength and direction of the relationship between one **continuous variable** and one **dichotomous variable** (a variable having exactly two categories).

It is a special case of Pearson's correlation coefficient, obtained when the dichotomous variable is numerically coded as 0 and 1.

The coefficient is represented by $r_{pb}$, and its value ranges from $-1$ to $+1$.

## 2. Concept of Point Biserial Correlation

Point Biserial Correlation determines whether the values of a continuous variable differ systematically between two groups.

**Types of variables involved:**

| Variable | Type | Examples |
|----------|------|----------|
| X | Dichotomous (two categories) | Pass/Fail, Yes/No, Selected/Not Selected |
| Y | Continuous | Examination marks, height, salary, study hours |

**Practical applications:**

1. Examining the relationship between gender categories and examination marks.
2. Studying the relationship between pass/fail status and study hours.
3. Analyzing the relationship between selection status and aptitude test scores.
4. Investigating the relationship between smoking status and lung capacity.

**Key concept:** If the two groups have clearly different means (relative to the overall spread of the data), the correlation tends to be stronger. If their means are similar, the correlation tends to be close to zero.

## 3. Assumptions of Point Biserial Correlation

1. One variable must be continuous, while the other must be genuinely dichotomous.
2. The continuous variable should be approximately normally distributed within each group, particularly for significance testing.
3. The variances of the continuous variable should be approximately equal across the two groups (homogeneity of variance), as required by the pooled-variance t-test.
4. There should be no extreme outliers in the continuous variable.
5. Observations should be independent of one another.

## 4. Mathematical Formula

The Point Biserial Correlation coefficient is calculated using:

$$
r_{pb} = \frac{M_1 - M_0}{S_y}\sqrt{pq}
$$

Where:

| Symbol | Description |
|--------|-------------|
| $M_1$ | Mean of the continuous variable for group 1 |
| $M_0$ | Mean of the continuous variable for group 0 |
| $S_y$ | Population standard deviation of all continuous observations (divisor $n$) |
| $p$ | Proportion of observations in group 1 |
| $q$ | Proportion of observations in group 0 |

The proportions are calculated as:

$$
p = \frac{n_1}{n}, \qquad q = \frac{n_0}{n}, \qquad p + q = 1
$$

where $n_1$ and $n_0$ are the numbers of observations in groups 1 and 0, and $n = n_1 + n_0$.

**Population standard deviation:**

$$
S_y = \sqrt{\frac{\sum (Y - \bar{Y})^2}{n}}
$$

**Alternative formula** using the sample standard deviation $s_y$ (divisor $n-1$):

$$
r_{pb} = \frac{M_1 - M_0}{s_y}\sqrt{\frac{n_1 n_0}{n(n-1)}}
$$

Both formulas give the same value of $r_{pb}$, provided each is used with its corresponding standard deviation.

## 5. Steps for Calculating Point Biserial Correlation

1. Assign numerical codes (0 and 1) to the two categories.
2. Calculate the mean of each group ($M_1$ and $M_0$).
3. Calculate the group proportions ($p$ and $q$).
4. Calculate the overall mean and standard deviation of the continuous variable.
5. Substitute the values into the Point Biserial Correlation formula.
6. Interpret the resulting coefficient.

## 6. Numerical Example

**Problem:** Calculate the Point Biserial Correlation between students' study status (Studied / Not Studied) and their examination marks.

The following data represents 10 students:

| Student | Study Group | Code (X) | Marks (Y) |
|---------|-------------|----------|-----------|
| 1 | Studied | 1 | 80 |
| 2 | Studied | 1 | 75 |
| 3 | Studied | 1 | 85 |
| 4 | Studied | 1 | 70 |
| 5 | Studied | 1 | 90 |
| 6 | Not Studied | 0 | 50 |
| 7 | Not Studied | 0 | 55 |
| 8 | Not Studied | 0 | 45 |
| 9 | Not Studied | 0 | 60 |
| 10 | Not Studied | 0 | 40 |

### Step 1: Calculate the Mean of Both Groups

**Group 1 (Studied):**

$$
M_1 = \frac{80+75+85+70+90}{5} = \frac{400}{5} = \mathbf{80}
$$

**Group 0 (Not Studied):**

$$
M_0 = \frac{50+55+45+60+40}{5} = \frac{250}{5} = \mathbf{50}
$$

### Step 2: Calculate the Proportions ($p$ and $q$)

$$
n = 10, \quad n_1 = 5, \quad n_0 = 5
$$

$$
p = \frac{n_1}{n} = \frac{5}{10} = 0.5, \qquad q = \frac{n_0}{n} = \frac{5}{10} = 0.5
$$

### Step 3: Calculate the Overall Mean and Standard Deviation

Overall mean:

$$
\bar{Y} = \frac{400 + 250}{10} = \mathbf{65}
$$

Deviations and squared deviations:

| Marks (Y) | $Y - \bar{Y}$ | $(Y - \bar{Y})^2$ |
|----------:|--------------:|------------------:|
| 80 | 15 | 225 |
| 75 | 10 | 100 |
| 85 | 20 | 400 |
| 70 | 5 | 25 |
| 90 | 25 | 625 |
| 50 | -15 | 225 |
| 55 | -10 | 100 |
| 45 | -20 | 400 |
| 60 | -5 | 25 |
| 40 | -25 | 625 |
| **Total** | **0** | **2750** |

Population standard deviation:

$$
S_y = \sqrt{\frac{2750}{10}} = \sqrt{275} \approx \mathbf{16.583}
$$

### Step 4: Apply the Point Biserial Correlation Formula

$$
r_{pb} = \frac{80 - 50}{16.583}\sqrt{0.5 \times 0.5}
= \frac{30}{16.583} \times 0.5
= 1.809 \times 0.5
$$

$$
\boxed{r_{pb} \approx +0.905}
$$

**Final Result:** The Point Biserial Correlation coefficient is approximately **+0.905**.

### Step 5: Verification Using the Alternative Formula

Sample standard deviation:

$$
s_y = \sqrt{\frac{2750}{10-1}} = \sqrt{305.556} \approx 17.480
$$

Applying the alternative formula:

$$
r_{pb} = \frac{30}{17.480}\sqrt{\frac{5 \times 5}{10 \times 9}}
= 1.716 \times 0.527
\approx +0.905
$$

Both methods give the same result, which verifies the calculation.

## 7. Interpretation of the Result

### A. Interpretation of the Sign

| Sign of $r_{pb}$ | Interpretation |
|------------------|----------------|
| Positive | Group 1 has a higher mean than Group 0. |
| Negative | Group 1 has a lower mean than Group 0. |
| Zero | Both groups have equal means. |

**Note:** The direction of the correlation depends on how the two groups are coded. Reversing the codes changes the sign but not the magnitude.

### B. Interpretation of Correlation Strength

A commonly used descriptive guideline (cut-offs vary between textbooks):

| Absolute Value $\lvert r_{pb} \rvert$ | Strength |
|--------------------------------------|----------|
| Less than 0.10 | Negligible |
| 0.10 to less than 0.30 | Weak |
| 0.30 to less than 0.50 | Moderate |
| 0.50 and above | Strong |

### C. Interpretation of the Numerical Example

$$
r_{pb} = +0.905
$$

This indicates a **strong positive relationship** between study status and examination marks.

- Students who studied obtained an average of 80 marks.
- Students who did not study obtained an average of 50 marks.
- The positive coefficient shows that the "Studied" group (coded 1) scored higher on average.

**Coefficient of determination:**

$$
r_{pb}^2 = (0.905)^2 \approx 0.818 \;\Rightarrow\; \mathbf{81.8\%}
$$

Approximately 81.8% of the variation in examination marks is statistically associated with the difference between the two study-status groups in this dataset. This does not establish a causal relationship.

## 8. Testing Statistical Significance

**Hypotheses:**

- $H_0$: $\rho_{pb} = 0$ (no relationship; the two population means are equal)
- $H_1$: $\rho_{pb} \neq 0$

A t-test can be used to determine whether the observed correlation is statistically significant:

$$
t = r_{pb}\sqrt{\frac{n-2}{1-r_{pb}^2}}, \qquad df = n - 2
$$

**For the given example** ($r_{pb} = 0.9045$, $n = 10$):

$$
t = 0.9045\sqrt{\frac{10-2}{1-(0.9045)^2}}
= 0.9045\sqrt{\frac{8}{0.1819}}
\approx 0.9045 \times 6.631
\approx \mathbf{6.00}
$$

Degrees of freedom: $df = 10 - 2 = 8$.

At the 5% significance level (two-tailed), the critical t-value for 8 degrees of freedom is approximately **2.306**.

Since $6.00 > 2.306$ (equivalently, $p < 0.001$), the null hypothesis is rejected. The correlation is statistically significant at the 5% level.

**Cross-check with the independent-samples t-test:** The t-test for $r_{pb}$ is mathematically equivalent to the pooled-variance independent-samples t-test.

- Sum of squares within each group: $250$ (Studied) and $250$ (Not Studied)
- Pooled variance: $s_p^2 = \dfrac{250 + 250}{8} = 62.5$, so $s_p \approx 7.906$
- Standard error: $s_p\sqrt{\dfrac{1}{5}+\dfrac{1}{5}} = 7.906 \times 0.6325 \approx 5.0$

$$
t = \frac{80 - 50}{5.0} = 6.00
$$

This matches the value obtained from $r_{pb}$.

## 9. Comparison with Related Correlation Methods

| Correlation Method | Variable 1 | Variable 2 |
|--------------------|------------|------------|
| Pearson Correlation | Continuous | Continuous |
| Point Biserial Correlation | Continuous | Naturally dichotomous |
| Biserial Correlation | Continuous | Artificially dichotomized (underlying variable is continuous and normal) |
| Phi Correlation | Dichotomous | Dichotomous |

## 10. Advantages and Limitations

### Advantages

1. Simple to calculate and interpret.
2. Measures both the strength and direction of the relationship.
3. Suitable for analyzing a continuous variable against a two-category variable.
4. Equivalent to Pearson's correlation when one variable is coded as 0 and 1.
5. Allows significance testing using established methods.

### Limitations

1. Applicable only when one variable has exactly two categories.
2. Sensitive to extreme values and outliers.
3. Statistical inference may be unreliable when the normality or equal-variance assumptions are seriously violated.
4. Does not establish causation between the variables.
5. Unequal group sizes reduce the maximum attainable magnitude of the coefficient.

## 11. Conclusion

Point Biserial Correlation is an important statistical method for measuring the strength and direction of the relationship between a continuous variable and a naturally dichotomous variable.

Its coefficient ranges from $-1$ to $+1$:

- **+1:** Perfect positive relationship.
- **0:** No linear relationship (equal group means).
- **−1:** Perfect negative relationship.

In the numerical example, the calculated coefficient is **+0.905**, indicating a strong positive association between students' study status and examination marks. The significance test ($t \approx 6.00$, $df = 8$, $p < 0.001$) confirms that the relationship is statistically significant at the 5% level.

Point Biserial Correlation therefore provides a useful way to understand how a continuous measurement differs between two distinct groups.