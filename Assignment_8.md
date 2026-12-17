# Assignment 8: Linear Regression

## 1. Definition

**Linear Regression** is a statistical (and supervised machine learning) technique that models the relationship between a **dependent variable** ($y$) and one or more **independent variables** ($x$) by fitting a **straight line**. It is used to **predict continuous values**.

> **Example:** Predicting a student's marks from the number of hours studied.

---

## 2. Types of Linear Regression

### (a) Simple Linear Regression

Uses **one** independent variable.

$$
\hat{y} = b_0 + b_1 x
$$

### (b) Multiple Linear Regression

Uses **two or more** independent variables.

$$
\hat{y} = b_0 + b_1 x_1 + b_2 x_2 + \cdots + b_k x_k
$$

| Symbol | Meaning |
| :-: | --- |
| $\hat{y}$ | Predicted value of the dependent variable |
| $x$ | Independent (predictor) variable |
| $b_0$ | Intercept: value of $\hat{y}$ when $x = 0$ |
| $b_1$ | Slope (regression coefficient): change in $\hat{y}$ for a one-unit increase in $x$ |
| $e = y - \hat{y}$ | Residual (error) |

---

## 3. Least Squares Method

The best-fit line is the one that **minimizes the sum of squared errors (SSE)** between the actual and predicted values:

$$
SSE = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2
$$

Minimizing SSE gives the formulas for the slope and intercept:

$$
b_1 = \frac{\sum (x - \bar{x})(y - \bar{y})}{\sum (x - \bar{x})^2} = \frac{n\sum xy - \sum x \sum y}{n\sum x^2 - \left(\sum x\right)^2}
$$

$$
b_0 = \bar{y} - b_1 \bar{x}
$$

**Properties of the least squares line:**

- It always passes through the mean point $(\bar{x}, \bar{y})$.
- The residuals sum to zero: $\sum e_i = 0$.

**Geometric idea:** The line is positioned so that the total squared vertical distance from the data points to the line is as small as possible.

---

## 4. Goodness of Fit ($R^2$)

The **coefficient of determination** shows how much of the variation in $y$ is explained by the line:

$$
R^2 = 1 - \frac{SSE}{SST}, \qquad SST = \sum (y - \bar{y})^2
$$

Equivalently, $SST = SSR + SSE$, so $R^2 = \dfrac{SSR}{SST}$, where $SSR = \sum (\hat{y} - \bar{y})^2$ is the variation explained by the regression.

- $R^2$ lies between **0** and **1**.
- $R^2 = 1$ means a perfect fit, and $R^2 = 0$ means the line explains nothing.
- In simple linear regression, $R^2 = r^2$ (the square of Pearson's correlation).
- In multiple regression, **adjusted $R^2$** is preferred because it penalizes the addition of unnecessary predictors.

---

## 5. Numerical Example

**Question:** The table shows the study hours and marks of 5 students. Fit a regression line of $y$ on $x$, predict the marks for 6 hours of study, and find $R^2$.

| Study Hours ($x$) | 1 | 2 | 3 | 4 | 5 |
| --- | :-: | :-: | :-: | :-: | :-: |
| **Marks ($y$)** | 2 | 4 | 5 | 4 | 5 |

### Step 1: Means

$$
\bar{x} = \frac{1 + 2 + 3 + 4 + 5}{5} = \frac{15}{5} = 3, \qquad \bar{y} = \frac{2 + 4 + 5 + 4 + 5}{5} = \frac{20}{5} = 4
$$

### Step 2: Calculation table

| $x$ | $y$ | $x - \bar{x}$ | $y - \bar{y}$ | $(x - \bar{x})(y - \bar{y})$ | $(x - \bar{x})^2$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | 2 | -2 | -2 | 4 | 4 |
| 2 | 4 | -1 | 0 | 0 | 1 |
| 3 | 5 | 0 | 1 | 0 | 0 |
| 4 | 4 | 1 | 0 | 0 | 1 |
| 5 | 5 | 2 | 1 | 2 | 4 |
| **Total** | | | | **6** | **10** |

### Step 3: Slope and intercept

$$
b_1 = \frac{\sum (x - \bar{x})(y - \bar{y})}{\sum (x - \bar{x})^2} = \frac{6}{10} = 0.6
$$

$$
b_0 = \bar{y} - b_1 \bar{x} = 4 - 0.6 \times 3 = 2.2
$$

**Check using the computational formula** ($\sum x = 15$, $\sum y = 20$, $\sum xy = 66$, $\sum x^2 = 55$):

$$
b_1 = \frac{5(66) - (15)(20)}{5(55) - (15)^2} = \frac{330 - 300}{275 - 225} = \frac{30}{50} = 0.6 \quad ✔
$$

### Step 4: Regression equation

$$
\boxed{\hat{y} = 2.2 + 0.6x}
$$

**Interpretation:**

- Each extra hour of study increases the predicted marks by **0.6**.
- The intercept 2.2 is the predicted mark at 0 hours of study.

### Step 5: Prediction for $x = 6$

$$
\hat{y} = 2.2 + 0.6(6) = 5.8
$$

**Caution:** The data cover only 1 to 5 hours, so $x = 6$ lies slightly outside the observed range. Such a prediction is an **extrapolation** and is less reliable than predictions within the range.

### Step 6: Coefficient of determination

| $x$ | $y$ | $\hat{y} = 2.2 + 0.6x$ | $e = y - \hat{y}$ | $(y - \hat{y})^2$ | $(y - \bar{y})^2$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | 2 | 2.8 | -0.8 | 0.64 | 4 |
| 2 | 4 | 3.4 | 0.6 | 0.36 | 0 |
| 3 | 5 | 4.0 | 1.0 | 1.00 | 1 |
| 4 | 4 | 4.6 | -0.6 | 0.36 | 0 |
| 5 | 5 | 5.2 | -0.2 | 0.04 | 1 |
| **Total** | | | **0** | **SSE = 2.4** | **SST = 6** |

The residuals sum to 0, as expected for a least squares line.

$$
R^2 = 1 - \frac{SSE}{SST} = 1 - \frac{2.4}{6} = 1 - 0.4 = 0.6
$$

Cross-check: $SSR = SST - SSE = 6 - 2.4 = 3.6$, and $\dfrac{3.6}{6} = 0.6$ ✔

> **Answer:** $\hat{y} = 2.2 + 0.6x$, the predicted marks for 6 hours are $5.8$, and $R^2 = 0.6$. So **60%** of the variation in marks is explained by study hours (correlation $r = +\sqrt{0.6} \approx 0.775$, positive because the slope is positive).

---

## 6. Assumptions

1. **Linearity:** The relationship between $x$ and $y$ is linear.
2. **Independence:** Observations (and their errors) are independent of each other.
3. **Homoscedasticity:** Residuals have constant variance.
4. **Normality:** Residuals are approximately normally distributed (mainly needed for tests and confidence intervals).
5. **No multicollinearity:** Independent variables are not highly correlated (multiple regression only).

---

## Conclusion

Linear Regression fits the straight line $\hat{y} = b_0 + b_1 x$ that minimizes the sum of squared errors. The slope and intercept are found by the least squares method, and $R^2$ measures how well the line fits the data. In the example, $\hat{y} = 2.2 + 0.6x$ with $R^2 = 0.6$, and the predicted marks for 6 hours of study are 5.8.