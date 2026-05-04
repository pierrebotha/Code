# CHAPTER 6 — GEOMETRIC STRUCTURE

## OPENING

While arithmetic sequences grow by addition, geometric sequences scale by multiplication. This is the mathematics of compound interest, bacterial growth, and radioactive decay. The structure shifts from linear to exponential. In the IB, geometric sequences are heavily weaponised using algebra, forcing you to manipulate fractional ratios and exponential equations to find missing terms.

## CONCEPT 1: EXPONENTIAL MULTIPLICATION

### 1. Plain-English Explanation

A geometric sequence moves from one term to the next by multiplying by a constant value called the common ratio, $r$. The formula is $u_n = u_1 r^{n-1}$. It means: start at $u_1$, and multiply by the ratio $r$, exactly $(n-1)$ times. If $r$ is greater than 1, the sequence explodes in size. If $r$ is between -1 and 1, the sequence shrinks toward zero. If $r$ is negative, the sequence oscillates back and forth between positive and negative values.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to extract the ratio $r$ from non-adjacent terms using fractional exponents and index laws. They want to see if you can solve $r^5 = 32$ without getting confused by the algebra.

### EXAM RADAR

If you see a sequence alternating signs ($+, -, +, -$ or $-, +, -, +$), it is mathematically guaranteed to be a geometric sequence with a negative common ratio.

### 2. Visual Intuition

[GRAPH REQUIRED — EXPONENTIAL CURVE SHOWING RAPID GROWTH OF GEOMETRIC POINTS]

### 3. Worked Examples

**Worked Example 1: Finding the Ratio and Terms**
**Question:** The 2nd term of a geometric sequence is 12 and the 5th term is 324. Find the common ratio and the 1st term.
**Reasoning & Steps:**

1. Set up the equations using $u_n = u_1 r^{n-1}$.

2. $12 = u_1 r^1$.

3. $324 = u_1 r^4$.

4. To eliminate $u_1$, divide the larger equation by the smaller: $\frac{324}{12} = \frac{u_1 r^4}{u_1 r^1}$.

5. $27 = r^3$.

6. Take the cube root: $r = 3$.

7. Substitute $r$ back into the first equation: $12 = u_1(3)$, so $u_1 = 4$.

**Conclusion:** The sequence starts at 4 and multiplies by 3. Division is the key to geometric systems.

**Worked Example 2: Negative Ratios**
**Question:** Find the next term in the sequence $16, -8, 4, -2...$
**Reasoning & Steps:**

1. Find $r$ by dividing any term by the previous term.

2. $r = \frac{-8}{16} = -0.5$.

3. Check it works: $4 \times (-0.5) = -2$.

4. Multiply the last term by $r$: $-2 \times -0.5 = 1$.
**Conclusion:** The next term is 1. The negative ratio causes the oscillation.

**Worked Example 3: Using Logarithms for $n$**
**Question:** A sequence is $3, 6, 12...$ Find the position of the first term that exceeds 10,000.
**Reasoning & Steps:**

1. Identify $u_1 = 3$ and $r = 2$.

2. Set up the inequality: $3(2)^{n-1} > 10000$.

3. Isolate the exponential part: $2^{n-1} > 3333.33$.

4. Take the natural logarithm of both sides: $\ln(2^{n-1}) > \ln(3333.33)$.

5. Bring the index down: $(n-1)\ln(2) > \ln(3333.33)$.

6. Divide by $\ln(2)$ (which is positive, so no sign flip): $n-1 > \frac{\ln(3333.33)}{\ln(2)}$.

7. $n-1 > 11.7$.

8. $n > 12.7$. Since $n$ must be an integer, $n = 13$.
**Conclusion:** The 13th term is the first to cross the threshold.

### 4. Exam-Style Example

**Question:** The first three terms of a geometric sequence are $x-3$, $x$, and $x+4$. Find the possible values of $x$.
**Solution:**
Because it is a geometric sequence, the ratio between consecutive terms must be equal.
Therefore, $\frac{u_2}{u_1} = \frac{u_3}{u_2}$.
Substitute the expressions: $\frac{x}{x-3} = \frac{x+4}{x}$.
Cross-multiply to solve: $x^2 = (x-3)(x+4)$.
Expand the right side: $x^2 = x^2 + x - 12$.
The $x^2$ terms cancel out.
$0 = x - 12$.
$x = 12$.
(To check: the terms are $9, 12, 16$. The ratio is $12/9 = 4/3$, and $16/12 = 4/3$. It works).

### 5. What Students Get Wrong

- **Failing to check even roots:** If you get $r^2 = 25$, students write $r = 5$. It is actually $r = \pm 5$. The sequence could be oscillating.

- **Logarithm inequality trap:** If you divide by $\ln(0.5)$ while solving for $n$, you must flip the inequality sign because $\ln(0.5)$ is a negative number.

### WHERE STUDENTS LOSE MARKS

Forgetting the power is $(n-1)$, not $n$. If a student writes $u_1 r^n = 324$, the entire remainder of the algebraic derivation will be marked incorrect.

## CONCEPT 2: CONVERGENCE BEHAVIOUR

### 1. Plain-English Explanation

If you multiply by a number bigger than 1, things grow. If you multiply by a fraction between -1 and 1, things shrink. As $n$ approaches infinity, a sequence with a ratio like $0.5$ will have terms that get closer and closer to zero. This is called convergence. If the ratio is outside this bounds, it diverges (heads to infinity).

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your conceptual understanding of bounds. They will give you an algebraic expression for $r$, such as $r = \cos(x)$ or $r = \frac{k}{3}$, and ask you to find the domain of $x$ or $k$ for which the sequence converges.

### EXAM RADAR

If the question mentions a "sum to infinity" or asks if a sequence "converges," it is a coded instruction telling you to set up the inequality $|r| < 1$.

### 2. Visual Intuition

[GRAPH REQUIRED — DECAYING EXPONENTIAL CURVE APPROACHING THE X-AXIS AS AN ASYMPTOTE]

### 3. Worked Examples

**Worked Example 1: Identifying Convergence**
**Question:** Does the sequence $100, -50, 25, -12.5...$ converge?
**Reasoning & Steps:**

1. Find the ratio $r$: $-50 / 100 = -0.5$.

2. The condition for convergence is that the absolute value of the ratio is strictly less than 1 ($|r| < 1$).

3. $|-0.5| = 0.5$, which is less than 1.

4. Therefore, the terms will approach zero as $n$ increases.
**Conclusion:** Yes, the sequence converges to 0.

**Worked Example 2: Algebraic Bounds for Convergence**
**Question:** A geometric sequence has a common ratio $r = \frac{2x - 1}{5}$. Find the range of values for $x$ such that the sequence converges.
**Reasoning & Steps:**

1. Apply the convergence condition: $|r| < 1$, which means $-1 < r < 1$.

2. Substitute the expression for $r$: $-1 < \frac{2x - 1}{5} < 1$.

3. Multiply everything by 5: $-5 < 2x - 1 < 5$.

4. Add 1 to all parts: $-4 < 2x < 6$.

5. Divide by 2: $-2 < x < 3$.

**Conclusion:** The sequence will only converge if $x$ is chosen strictly between -2 and 3.

**Worked Example 3: Trigonometric Ratios**
**Question:** If $r = \sin(\theta)$, under what condition will the sequence fail to converge?
**Reasoning & Steps:**

1. The sequence converges if $-1 < \sin(\theta) < 1$.

2. It fails to converge if $\sin(\theta) = 1$ or $\sin(\theta) = -1$.

3. This occurs when $\theta = \frac{\pi}{2} + k\pi$ for $k \in \mathbb{Z}$.

**Conclusion:** At the peaks and troughs of the sine wave, the ratio becomes 1 or -1, causing divergence or infinite oscillation without decaying to zero.

### 4. Exam-Style Example

**Question:** The common ratio of a geometric sequence is $e^{2k}$. Determine the values of $k$ for which the terms of the sequence will converge to zero.
**Solution:**
For a geometric sequence to converge to zero, we require $-1 < r < 1$.
Since $r = e^{2k}$, and the exponential function is always positive, we only need to worry about the upper bound:
$e^{2k} < 1$.
To solve for $k$, take the natural logarithm of both sides:
$\ln(e^{2k}) < \ln(1)$.
$2k < 0$.
$k < 0$.
The terms will converge to zero for any negative value of $k$.

### 5. What Students Get Wrong

- **Writing $\leq$ instead of $<$:** If $|r| = 1$, the sequence is constant ($5, 5, 5...$) or oscillating ($5, -5, 5...$) and does not converge to zero. The inequality must be strict.

- **Solving absolute value inequalities poorly:** Writing $|x| < 3$ as $x < 3$ and forgetting the lower bound $x > -3$.

### WHERE STUDENTS LOSE MARKS

Students frequently confuse the condition for a sequence converging to zero ($|r| < 1$) with the formula for an infinite series. Keep the terms and their total sum conceptually separate.

## CHAPTER CHECK

Ensure you can isolate $r$ via division of terms and cleanly set up the $-1 < r < 1$ inequality for any algebraic ratio given to you.

## LOOKING AHEAD TO THE EXAM

Geometric sequences are the mechanical engine for Financial Mathematics (compound interest) and Infinite Series. Absolute mastery of the ratio $r$ is required before moving forward.
