# CHAPTER 10 — EXPONENTIAL & LOGARITHMIC FUNCTIONS

## 1. Plain-English Explanation
Exponential functions describe runaway growth or rapid decay. Unlike quadratics where the base changes ($x^2$), in exponentials, the base is constant and the exponent is the variable ($2^x$). This means the rate of change itself is changing rapidly.

A logarithm is simply the inverse of an exponential. If $2^3 = 8$, the exponential asks "2 to the power of 3 is what?" The logarithm asks the reverse: "2 to what power gives me 8?" (written as $\log_2 8 = 3$).

Logarithms were invented as a mathematical hack to bring variables down from the exponent so we can solve for them. When you see $e^x = 20$, the only way to rescue $x$ from the sky is to trap the whole equation in a logarithm: $\ln(e^x) = \ln(20)$, which simplifies to $x = \ln(20)$.

## 2. Visual Intuition
An exponential graph ($y = e^x$) looks like a runway taking off. It starts flat, hovering just above the x-axis (a horizontal asymptote at $y=0$), crosses the y-axis at 1, and then skyrockets vertically.

Because a logarithm ($y = \ln x$) is the inverse, its graph is the reflection. It starts buried deep down the y-axis (a vertical asymptote at $x=0$), crosses the x-axis at 1, and then slowly flattens out as it moves right.

[GRAPH REQUIRED — EXPONENTIAL y=e^x AND LOGARITHMIC y=ln(x) ON SAME AXES]

## 3. Worked Examples

**Worked Example 1: Solving Exponential Equations**
**Question:** Solve exactly for $x$: $5^{2x-1} = 125^{x+2}$.
**Reasoning & Steps:**
1. The trick here is recognizing that both bases belong to the same "family". 125 is a power of 5.
2. Rewrite 125 as $5^3$: $5^{2x-1} = (5^3)^{x+2}$.
3. Use exponent laws to multiply the powers on the right: $5^{2x-1} = 5^{3x+6}$.
4. Since the bases are identical, the exponents must be equal. Drop the bases entirely.
5. $2x - 1 = 3x + 6$.
6. Move the x's to one side: $-1 - 6 = 3x - 2x$.
7. $-7 = x$.
**Conclusion:** $x = -7$.

**Worked Example 2: Using Logarithms to Solve**
**Question:** Find the exact solution to $e^{2x} - 3 = 10$.
**Reasoning & Steps:**
1. Isolate the exponential term first. Never take a log while there is still clutter around the base.
2. Add 3: $e^{2x} = 13$.
3. Now, we need to rescue $2x$. The base is $e$, so use the natural logarithm ($\ln$). Take $\ln$ of both sides.
4. $\ln(e^{2x}) = \ln(13)$.
5. The $\ln$ and $e$ cancel each other out: $2x = \ln(13)$.
6. Divide by 2: $x = \frac{\ln(13)}{2}$.
**Conclusion:** $x = \frac{\ln(13)}{2}$. (Do not convert to decimals unless asked).

**Worked Example 3: Logarithm Laws**
**Question:** Write $2\ln(x) - \ln(x - 1)$ as a single logarithm.
**Reasoning & Steps:**
1. We must use the laws of logarithms. We cannot combine them while the $2$ is sitting in front of the first log.
2. Law 1: Bring the coefficient up as an exponent. $2\ln(x) \to \ln(x^2)$.
3. The expression is now $\ln(x^2) - \ln(x - 1)$.
4. Law 2: Subtracting logarithms means dividing their arguments.
5. Combine them: $\ln\left(\frac{x^2}{x - 1}\right)$.
**Conclusion:** $\ln\left(\frac{x^2}{x - 1}\right)$.

## 4. Exam-Style Example
**Question:** The mass of a radioactive substance decays according to the model $M(t) = 50e^{-0.04t}$, where $M$ is the mass in grams and $t$ is the time in days. Find the half-life of the substance (the time taken for the mass to halve).
**Solution:**
The initial mass is found when $t = 0$. $M(0) = 50e^0 = 50$ grams.
The half-life is the time $t$ when the mass is exactly half of the initial amount, which is 25 grams.
Set the equation equal to 25:
$25 = 50e^{-0.04t}$
Isolate the exponential by dividing by 50:
$0.5 = e^{-0.04t}$
To solve for $t$, take the natural log of both sides:
$\ln(0.5) = -0.04t$
Divide to isolate $t$:
$t = \frac{\ln(0.5)}{-0.04}$
Using a calculator, $t \approx 17.3$ days.
The math confirms the concept: the half-life depends purely on the decay rate ($-0.04$) and the ratio ($0.5$), not the starting amount.

## 5. What Students Get Wrong
- **Adding numbers to logarithms:** $\ln(A) + \ln(B) = \ln(A \times B)$. It is NOT $\ln(A + B)$. This is a fundamental error that ruins entire equations.
- **Trying to take the log of a negative number:** If an equation leads to $e^x = -5$, students will try to write $x = \ln(-5)$. This is impossible. An exponential function ($e^x$) can never produce a negative output. If you reach this step, write "No real solution".
- **Cancelling e incorrectly:** $e^{\ln(x)} = x$ is correct. However, $e^{2 + \ln(x)}$ is NOT $2 + x$. You must split the exponents first: $e^2 \times e^{\ln(x)} = e^2x$.