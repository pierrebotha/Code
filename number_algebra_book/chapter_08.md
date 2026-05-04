# CHAPTER 8 — FINITE & INFINITE SERIES

## OPENING

A finite series has a definite end. It stops. An infinite series never stops; it continues adding terms forever. At first glance, adding numbers infinitely should yield an infinite sum. But under strict mathematical conditions, the sum of an infinite series settles cleanly onto a single, exact finite value. This paradox forms the conceptual foundation for limits and calculus later in the course.

## CONCEPT 1: BOUNDED VS UNBOUNDED TOTALS

### 1. Plain-English Explanation

If an arithmetic series continues forever ($2 + 4 + 6 + 8...$), the sum explodes to infinity. It diverges. If a geometric series with a ratio $> 1$ continues forever ($2 + 4 + 8 + 16...$), it also explodes. However, if a geometric series has a ratio between -1 and 1 ($8 + 4 + 2 + 1 + 0.5...$), the terms being added become microscopically small. Eventually, you are adding "nothing." The running total hits an invisible ceiling and cannot pass it. This ceiling is the "sum to infinity" ($S_\infty$).

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to determine if $S_\infty$ actually exists before attempting to calculate it. They will embed geometric sequences inside context (like a bouncing ball or geometric shapes inside shapes) and ask for total distance or total area.

### EXAM RADAR

If an IB question asks for an exact sum but gives you NO final term and NO $n$ value, it is an infinite series question by default. They expect you to recognize the absence of bounds as a structural cue.

### 2. Visual Intuition

[GRAPH REQUIRED — BAR GRAPH OF CUMULATIVE SUM OF $0.5^N$ SHOWING AN ASYMPTOTIC CEILING AT $y=1$]

### 3. Worked Examples

**Worked Example 1: Calculating $S_\infty$**
**Question:** Evaluate the infinite series $27 - 9 + 3 - 1 + \dots$
**Reasoning & Steps:**

1. Identify the sequence type. It is geometric.

2. Find $r$: $-9 / 27 = -1/3$.

3. Check the condition: $|-1/3| < 1$. The sum exists.

4. Apply the infinite sum formula: $S_\infty = \frac{u_1}{1 - r}$.

5. Substitute values: $S_\infty = \frac{27}{1 - (-1/3)} = \frac{27}{4/3}$.

6. Calculate: $27 \times \frac{3}{4} = \frac{81}{4} = 20.25$.
**Conclusion:** The alternating signs slow the growth, allowing the series to settle exactly at 20.25.

**Worked Example 2: Working Backwards from Infinity**
**Question:** An infinite geometric series has a sum of 50. If the common ratio is $0.8$, find the first term.
**Reasoning & Steps:**

1. Set up the formula: $S_\infty = \frac{u_1}{1 - r}$.

2. Substitute the knowns: $50 = \frac{u_1}{1 - 0.8}$.

3. Simplify the denominator: $50 = \frac{u_1}{0.2}$.

4. Multiply: $u_1 = 50 \times 0.2 = 10$.
**Conclusion:** The ceiling was 50, and since we took steps of $0.8$, we had to start at 10.

**Worked Example 3: Converting Repeating Decimals**
**Question:** Express $0.444...$ as an exact fraction using infinite series.
**Reasoning & Steps:**

1. Break the decimal into a series: $0.4 + 0.04 + 0.004 + \dots$

2. Recognize this as a geometric series.

3. $u_1 = 0.4$ (or $4/10$) and $r = 0.1$ (or $1/10$).

4. Check condition: $|1/10| < 1$. Sum exists.

5. Apply formula: $S_\infty = \frac{4/10}{1 - 1/10} = \frac{4/10}{9/10}$.

6. Divide the fractions: $\frac{4}{9}$.
**Conclusion:** Infinite geometric series are the formal proof behind repeating decimal conversion.

### 4. Exam-Style Example

**Question:** The first three terms of a geometric sequence are $\sin(x)$, $\sin(x)\cos(x)$, and $\sin(x)\cos^2(x)$, where $0 < x < \frac{\pi}{2}$. Show that the sum to infinity of this series exists, and find an expression for it in simplest terms.
**Solution:**
First, find the common ratio.
$r = \frac{\sin(x)\cos(x)}{\sin(x)} = \cos(x)$.
Show it exists: The domain is $0 < x < \frac{\pi}{2}$. In this first quadrant domain, $0 < \cos(x) < 1$.
Because $|r| < 1$, the sum to infinity exists.
Now apply the formula:
$S_\infty = \frac{u_1}{1 - r} = \frac{\sin(x)}{1 - \cos(x)}$.
(Depending on the specific "simplest terms" requirement, this could be multiplied by the conjugate to yield $\frac{\sin(x)(1+\cos(x))}{\sin^2(x)} = \frac{1+\cos(x)}{\sin(x)} = \csc(x) + \cot(x)$. But the initial fraction is the core conceptual answer).

### 5. What Students Get Wrong

- **Applying the formula blindly:** Using $S_\infty = \frac{u_1}{1-r}$ when $r=2$. The math will spit out a negative number (e.g., $5 / (1-2) = -5$), which is absurd when adding positive numbers.

- **Confusing convergence of terms vs convergence of sum:** The terms of $1/n$ approach zero, but the sum to infinity actually diverges. (Only geometric series formulas are applied this way in Topic 1).

### WHERE STUDENTS LOSE MARKS

Failing to explicitly state the justification $|r| < 1$ when a "show that" question asks why an infinite sum exists.

## CONCEPT 2: THE INFINITE LIMIT

### 1. Plain-English Explanation

Where does the formula $\frac{u_1}{1-r}$ come from? It comes from taking the standard finite geometric formula $S_n = \frac{u_1(1 - r^n)}{1 - r}$ and imagining what happens as $n$ becomes impossibly large. If $r = 0.5$, what is $0.5^{1000}$? It is essentially zero. As $n \rightarrow \infty$, the $r^n$ term simply vanishes from the equation, leaving only $\frac{u_1(1 - 0)}{1 - r}$, which simplifies to the infinite sum formula.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your conceptual linkage between finite and infinite bounds. They will ask questions like "Find the minimum number of terms required for the finite sum to be within $0.001$ of the infinite sum." This forces you to use both formulas simultaneously.

### EXAM RADAR

Questions involving "error" or "difference between the sum and the infinite limit" are testing this exact algebraic boundary.

### 2. Visual Intuition

[GRAPH REQUIRED — CUMULATIVE SUM APPROACHING THE LIMIT LINE SHOWING THE 'ERROR' OR GAP SHRINKING TO ZERO]

### 3. Worked Examples

**Worked Example 1: Bounding the Error**
**Question:** A geometric series has $u_1 = 10$ and $r = 0.5$. Find the infinite sum, and determine how many terms are needed for the finite sum to exceed 19.9.
**Reasoning & Steps:**

1. Find $S_\infty = \frac{10}{1 - 0.5} = \frac{10}{0.5} = 20$.

2. The limit is 20. We want the finite sum $S_n > 19.9$.

3. Set up the finite inequality: $\frac{10(1 - 0.5^n)}{1 - 0.5} > 19.9$.

4. Simplify: $\frac{10(1 - 0.5^n)}{0.5} = 20(1 - 0.5^n) > 19.9$.

5. Divide by 20: $1 - 0.5^n > 0.995$.

6. Rearrange: $0.005 > 0.5^n$.

7. Use logs: $\ln(0.005) > n\ln(0.5)$.

8. Divide by $\ln(0.5)$ (negative, so flip sign!): $n > \frac{\ln(0.005)}{\ln(0.5)} \approx 7.64$.

9. So $n = 8$.

**Conclusion:** It takes exactly 8 terms to get within 0.1 of the absolute ceiling.

**Worked Example 2: Ratio Impact on Speed of Convergence**
**Question:** If Series A has $r = 0.9$ and Series B has $r = 0.1$, which series approaches its infinite sum faster?
**Reasoning & Steps:**

1. Look at the $r^n$ term in the finite formula.

2. For Series A, $0.9^{10} \approx 0.34$. It is shrinking slowly.

3. For Series B, $0.1^{10} = 0.0000000001$. It shrinks instantly.

4. Because the $r^n$ term in Series B drops to zero much faster, it converges to the limit faster.
**Conclusion:** Ratios closer to zero converge aggressively. Ratios closer to 1 or -1 converge agonizingly slowly.

**Worked Example 3: Contextual Infinite Geometry**
**Question:** A square has side length $x$. A new square is drawn by connecting the midpoints of the sides, repeating infinitely. Find the total perimeter of all squares.
**Reasoning & Steps:**

1. The first perimeter is $P_1 = 4x$.

2. The side length of the second square (using Pythagoras on the triangles at the corners) is $\sqrt{(x/2)^2 + (x/2)^2} = \sqrt{x^2/2} = x/\sqrt{2}$.

3. The second perimeter is $P_2 = 4(x/\sqrt{2}) = \frac{4x}{\sqrt{2}}$.

4. The ratio $r$ between perimeters is $P_2 / P_1 = \frac{1}{\sqrt{2}}$.

5. Since $1/\sqrt{2} \approx 0.707 < 1$, the infinite sum exists.

6. Total Perimeter = $\frac{4x}{1 - 1/\sqrt{2}}$.

7. Rationalize the denominator to clean it up: $\frac{4\sqrt{2}x}{\sqrt{2} - 1}$.

**Conclusion:** Geometry often disguises infinite geometric series.

### 4. Exam-Style Example

**Question:** A sequence is given by $u_n = 2\left(\frac{1}{3}\right)^n$. Find an expression for $S_\infty - S_n$.
**Solution:**
Identify the components: $u_1 = 2(1/3)^1 = 2/3$. The ratio $r = 1/3$.
Calculate $S_\infty$: $\frac{2/3}{1 - 1/3} = \frac{2/3}{2/3} = 1$.
Calculate $S_n$: $\frac{(2/3)(1 - (1/3)^n)}{1 - 1/3} = \frac{(2/3)(1 - (1/3)^n)}{2/3} = 1 - (1/3)^n$.
Now find the difference:
$S_\infty - S_n = 1 - \left(1 - (1/3)^n\right)$.
$= (1/3)^n$.
This beautiful, simple result shows exactly how the "error" (the remaining distance to infinity) shrinks exactly as the sequence itself does.

### 5. What Students Get Wrong

- **Forgetting to flip the inequality:** When taking logs of fractions to solve for bounds, dividing by $\ln(0.5)$ means dividing by a negative. Not flipping the sign results in answers like $n < 7.6$.

- **Incorrect $u_1$ in contexts:** In bouncing ball problems, students often use the drop height as $u_1$ instead of the first bounce height when calculating total upward travel.

### WHERE STUDENTS LOSE MARKS

Losing track of the algebra in the $1 - r^n$ term when dealing with fractions. Clean, multi-line working is the only defense against dropping the final A-mark.

## CHAPTER CHECK

Ensure you can mathematically prove why an infinite sum exists, calculate it, and set up an inequality to find how close a finite sum is to that limit.

## LOOKING AHEAD TO THE EXAM

The conceptual leap from "adding forever" to "hitting a finite limit" is the exact mental framework required for the Calculus limits coming in Topic 5.
