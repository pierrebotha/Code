# CHAPTER 9 — RATIONAL FUNCTIONS

## 1. Plain-English Explanation
A rational function is simply a fraction where the numerator, the denominator, or both contain polynomials (like x's and x-squareds). They look intimidating, but their behaviour is entirely dictated by one simple truth: the denominator is boss.

The denominator dictates where the function breaks down. Wherever the denominator equals zero, you get a vertical asymptote—a strict domain restriction.
The numerator dictates when the output is zero. Wherever the numerator equals zero, you get an x-intercept.

Rational functions test your ability to handle fractions algebraically and your understanding of limits—what happens to a fraction when the pieces inside it get infinitely large or infinitely small.

## 2. Visual Intuition
Rational graphs are often split into distinct pieces separated by asymptotes. The most basic rational function, $y = \frac{1}{x}$, looks like two separate boomerangs residing in opposite corners of the graph. They are avoiding the x and y axes, which act as asymptotes.

When you deal with more complex rational functions like $y = \frac{ax+b}{cx+d}$, the graph still maintains this "split" nature, but the asymptotes are shifted left, right, up, or down. The curve clings to the asymptotes at its extremities but never crosses vertical ones.

[GRAPH REQUIRED — RATIONAL FUNCTION SHOWING SPLIT BRANCHES AND ASYMPTOTES]

## 3. Worked Examples

**Worked Example 1: Finding Asymptotes and Intercepts**
**Question:** Analyze the function $f(x) = \frac{2x - 6}{x + 4}$ to find its vertical asymptote, horizontal asymptote, x-intercept, and y-intercept.
**Reasoning & Steps:**
1. **Vertical Asymptote:** Set denominator to zero. $x + 4 = 0 \implies x = -4$.
2. **Horizontal Asymptote:** Look at the ratio of the leading terms because $x$ goes to infinity. $\frac{2x}{1x} = 2$. So, $y = 2$.
3. **x-intercept:** Set the numerator to zero (because a fraction equals zero only when its top equals zero). $2x - 6 = 0 \implies 2x = 6 \implies x = 3$. Coordinate: $(3, 0)$.
4. **y-intercept:** Plug in $x = 0$. $f(0) = \frac{2(0) - 6}{0 + 4} = \frac{-6}{4} = -1.5$. Coordinate: $(0, -1.5)$.
**Conclusion:** VA: $x = -4$, HA: $y = 2$, x-int: $(3, 0)$, y-int: $(0, -1.5)$.

**Worked Example 2: Solving Rational Equations**
**Question:** Solve for $x$: $\frac{3}{x - 1} + \frac{2}{x + 1} = \frac{5}{x^2 - 1}$.
**Reasoning & Steps:**
1. First, factor any quadratics in denominators. $x^2 - 1$ is a difference of squares: $(x - 1)(x + 1)$.
2. The equation is: $\frac{3}{x - 1} + \frac{2}{x + 1} = \frac{5}{(x - 1)(x + 1)}$.
3. The lowest common denominator is $(x - 1)(x + 1)$. Multiply every single term by this to clear all fractions.
4. $3(x + 1) + 2(x - 1) = 5$.
5. Expand and simplify: $3x + 3 + 2x - 2 = 5$.
6. $5x + 1 = 5 \implies 5x = 4 \implies x = \frac{4}{5}$.
7. **Crucial check:** Does $x = 4/5$ make any original denominator zero? No. So it is a valid solution.
**Conclusion:** $x = 0.8$.

**Worked Example 3: The Oblique (Slant) Asymptote**
**Question:** Find the equation of the oblique asymptote for $g(x) = \frac{x^2 - 3x + 5}{x - 1}$.
**Reasoning & Steps:**
1. An oblique asymptote occurs when the degree of the top is exactly one higher than the degree of the bottom ($x^2$ vs $x$).
2. To find it, you must perform algebraic long division (or synthetic division). Divide $x^2 - 3x + 5$ by $x - 1$.
3. $x$ goes into $x^2$ exactly $x$ times. Multiply $x(x - 1) = x^2 - x$. Subtract this to get $-2x + 5$.
4. $x$ goes into $-2x$ exactly $-2$ times. Multiply $-2(x - 1) = -2x + 2$. Subtract this to get a remainder of $3$.
5. The result is $x - 2 + \frac{3}{x - 1}$.
6. As $x$ goes to infinity, the fraction part $\frac{3}{x-1}$ vanishes to zero. The function behaves like the linear part $y = x - 2$.
**Conclusion:** The oblique asymptote is the line $y = x - 2$.

## 4. Exam-Style Example
**Question:** The function $f(x) = \frac{kx + 5}{2x - c}$ has a vertical asymptote at $x = 3$ and passes through the point $(1, 2)$. Find the values of $k$ and $c$, and determine the horizontal asymptote.
**Solution:**
Use the vertical asymptote to find $c$. The denominator must be zero when $x = 3$.
$2(3) - c = 0 \implies 6 = c$.
The function is now $f(x) = \frac{kx + 5}{2x - 6}$.

Use the given point $(1, 2)$ to find $k$. Plug in $x = 1$ and $f(x) = 2$.
$2 = \frac{k(1) + 5}{2(1) - 6}$
$2 = \frac{k + 5}{-4}$
Multiply by -4: $-8 = k + 5 \implies k = -13$.
The function is $f(x) = \frac{-13x + 5}{2x - 6}$.

To find the horizontal asymptote, take the ratio of the leading coefficients because the degrees are equal.
$y = \frac{-13}{2} = -6.5$.
The values are $c = 6, k = -13$, and the HA is $y = -6.5$.

## 5. What Students Get Wrong
- **Forgetting to check for extraneous solutions:** When solving rational equations, multiplying by variables can create "fake" solutions. If your algebra gives you $x = 2$, but the original equation had an $(x - 2)$ in the denominator, that solution is invalid. You must reject it.
- **Crossing vertical asymptotes:** A graph can cross a horizontal or oblique asymptote near the origin, but it can NEVER cross a vertical asymptote. Vertical asymptotes represent fundamental domain restrictions.
- **Incorrect horizontal asymptotes:** If the degree on the bottom is higher (e.g., $y = \frac{x}{x^2+1}$), the horizontal asymptote is always $y = 0$. Students mistakenly try to divide coefficients and invent lines that don't exist.