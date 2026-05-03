# CHAPTER 3 — DOMAIN, RANGE & FUNCTION RESTRICTIONS

## 1. Plain-English Explanation
We introduced domain and range in Chapter 1, but now we must master the restrictions. Domain is the set of allowed inputs. Range is the set of possible outputs.

In IB Math, finding the domain is almost entirely an exercise in looking for "illegal moves." There are three major illegal moves you must train yourself to spot immediately:
1. **The Denominator Trap:** You cannot divide by zero. Ever. If there is an $x$ in the bottom of a fraction, you must ensure that bottom piece never hits zero.
2. **The Even Root Trap:** You cannot take a square root (or 4th root, etc.) of a negative number and get a real result. The stuff *inside* the root must be zero or positive.
3. **The Logarithm Trap:** You cannot take the log of zero or a negative number. The inside of a log must be *strictly greater* than zero.

If you don't see any of these three traps, the domain is generally all real numbers ($x \in \mathbb{R}$).

Finding the range is harder. You have to picture the graph, or think logically about the maximum and minimum limits of the equation.

## 2. Visual Intuition
When a domain restriction occurs because of a denominator, you get a "vertical asymptote" — an invisible vertical wall on the graph that the function can never touch. The graph will bend and curve aggressively to avoid it.

When a domain restriction occurs because of a square root or logarithm, the graph simply ceases to exist in that region. It looks like it was chopped off with a knife.

[GRAPH REQUIRED — RATIONAL FUNCTION SHOWING VERTICAL ASYMPTOTE, e.g., y = 1/(x-3)]

## 3. Worked Examples

**Worked Example 1: The Combined Domain Trap**
**Question:** Find the domain of $f(x) = \frac{\sqrt{x - 2}}{x - 5}$.
**Reasoning & Steps:**
1. Scan for traps. We have a square root AND a denominator. We must satisfy both restrictions simultaneously.
2. Trap 1 (Square Root): The inside must be $\geq 0$. So, $x - 2 \geq 0$, which means $x \geq 2$.
3. Trap 2 (Denominator): The bottom cannot be zero. So, $x - 5 \neq 0$, which means $x \neq 5$.
4. Now, combine the rules. The inputs must be greater than or equal to 2, but they are absolutely not allowed to be 5.
**Conclusion:** The domain is $x \geq 2, x \neq 5$.

**Worked Example 2: Determining Range from Algebraic Structure**
**Question:** State the range of $g(x) = 4 - |x + 1|$.
**Reasoning & Steps:**
1. Range is about outputs ($y$-values). Look at the core structure of the function.
2. The absolute value function, $|x + 1|$, will *always* output a positive number or zero. Its minimum value is $0$. It can go up to infinity.
3. So, you are starting with $4$ and subtracting a number that is $0$ or positive.
4. If you subtract $0$, you get $4$. This is the largest possible output.
5. If you subtract larger and larger positive numbers, the result gets smaller and smaller, heading towards negative infinity.
**Conclusion:** The maximum value is 4, and it can be any number lower than that. The range is $y \leq 4$.

**Worked Example 3: Domain of a Logarithm**
**Question:** Determine the domain of $h(x) = \ln(8 - 2x)$.
**Reasoning & Steps:**
1. Scan for traps. We see a natural logarithm ($\ln$).
2. The rule for logarithms is that the inside argument must be strictly positive. It cannot be negative, and it cannot be zero.
3. Set up the inequality: $8 - 2x > 0$.
4. Solve: $8 > 2x$.
5. Divide by 2: $4 > x$, which is the same as $x < 4$.
**Conclusion:** The domain is $x < 4$. If you try $x = 4$, you get $\ln(0)$, which breaks the calculator.

## 4. Exam-Style Example
**Question:** A function is defined as $f(x) = \frac{1}{\sqrt{x^2 - 9}}$. Find the domain of $f$.
**Solution:**
We have a square root in the denominator.
Normally, a square root requires the inside to be $\geq 0$.
However, because it's in the denominator, it cannot equal $0$.
Therefore, we require the inside to be strictly greater than zero:
$x^2 - 9 > 0$
This is a quadratic inequality. First, find the critical points by solving $x^2 - 9 = 0$.
$(x - 3)(x + 3) = 0 \implies x = 3, x = -3$.
Now, picture the graph of $y = x^2 - 9$. It is an upward-facing parabola (a "U" shape) crossing the x-axis at $-3$ and $3$.
We want the regions where this parabola is strictly above zero ($> 0$).
Looking at the U-shape, the curve is above the axis on the outer edges: to the left of $-3$ and to the right of $3$.
Therefore, the domain is $x < -3$ or $x > 3$.

## 5. What Students Get Wrong
- **Solving quadratic inequalities like linear ones:** In the exam example above, students often write $x^2 > 9$, so $x > \pm 3$. This is mathematically nonsensical. You MUST sketch the parabola or use a sign chart to solve quadratic inequalities.
- **Forgetting the difference between $\geq$ and $>$:** If a square root is in the numerator, the domain uses $\geq$. If it is in the denominator, it uses $>$. IB deliberately tests whether you know this distinction.
- **Guessing the range based on the domain limits:** Just because the domain stops at $x = 5$ does not mean the range stops at $y = 5$. You have to actively evaluate the function at those boundary points to see what the outputs are doing.