# CHAPTER 19 — PRACTICE QUESTIONS & FULL WORKED SOLUTIONS

## OPENING

This chapter provides a simulation of IB AA HL Paper 1 (non-calculator) and Paper 2 (calculator) conditions. Reading solutions is passive; doing mathematics is active. Attempt these questions under strict time conditions (1.2 minutes per mark) before looking at the teacher-led reasoning paths.

## CONCEPT 1: PAPER 1 EXERCISES (NON-CALCULATOR)

### 1. Plain-English Explanation

Paper 1 is a test of algebraic hygiene, structural recognition, and exact values. If you are doing long division or dealing with massive decimals, you have missed a structural shortcut. Answers should be clean fractions, surds, or expressions involving $e$ and $\pi$.

### WHAT THE IB IS ACTUALLY TESTING

Your ability to factorise, use exponent/log laws to simplify expressions, and execute complex arithmetic without machine assistance.

### EXAM RADAR

Look for difference of squares, common factors, and obvious trigonometric exact values ($30^\circ, 45^\circ, 60^\circ$).

### 2. Visual Intuition

[GRAPH REQUIRED — MENTAL MAP OF EXACT TRIG VALUES AND PERFECT SQUARES]

### 3. Worked Examples

**Worked Example 1: Logarithmic Equations**
**Question:** Solve $\log_3(x+2) + \log_3(x-4) = 3$. [5 marks]
**Reasoning & Steps:**

1. *Structure Check:* Both logs have the same base. We can combine them using addition laws.

2. Combine: $\log_3((x+2)(x-4)) = 3$.

3. *Algebraic Pivot:* Convert from log form to exponential form to eliminate the log.

4. $(x+2)(x-4) = 3^3$.

5. Expand and simplify: $x^2 - 2x - 8 = 27$.

6. Rearrange to standard quadratic: $x^2 - 2x - 35 = 0$.

7. Factorise: $(x-7)(x+5) = 0$.

8. Solutions: $x = 7$ or $x = -5$.

9. *Domain Check (Crucial):* You cannot take the log of a negative number. If $x = -5$, then $(x-4) = -9$. This is undefined.

10. Reject $x = -5$.
**Conclusion:** Final answer is exactly $x = 7$. Failing the domain check loses the final mark.

**Worked Example 2: Complex Roots and De Moivre**
**Question:** Find the smallest positive integer $n$ such that $(1 + i\sqrt{3})^n$ is a real number. [6 marks]
**Reasoning & Steps:**

1. *Structure Check:* A complex number to a high power. Must convert to polar form immediately.

2. Find modulus: $r = \sqrt{1^2 + (\sqrt{3})^2} = \sqrt{4} = 2$.

3. Find argument: 1st quadrant. $\tan^{-1}(\sqrt{3}/1) = \pi/3$.

4. Euler form: $2 e^{i\pi/3}$.

5. Apply power $n$: $(2 e^{i\pi/3})^n = 2^n e^{in\pi/3}$.

6. Convert to Cartesian to analyze "real number" condition: $2^n (\cos(n\pi/3) + i\sin(n\pi/3))$.

7. *Logic Pivot:* For the number to be purely real, the imaginary part must be zero.

8. Therefore, $\sin(n\pi/3) = 0$.

9. Sine is zero at integer multiples of $\pi$ (i.e., $0, \pi, 2\pi, 3\pi$).

10. Therefore, $n\pi/3 = k\pi$ for $k \in \mathbb{Z}^+$.

11. $n/3 = k \rightarrow n = 3k$.

12. The smallest positive integer for $k$ is $k=1$, which gives $n=3$.
**Conclusion:** $n=3$.

**Worked Example 3: Induction Refresher**
**Question:** Summarize the induction proof scoring rubric.
**Reasoning & Steps:**

1. Base case shown mathematically (1 mark).

2. Assumption stated with $k$ clearly (1 mark).

3. Substitution/Injection into $k+1$ step shown (1-2 marks).

4. Valid algebra reaching RHS (2-3 marks).

5. Final concluding statement referencing $P(1)$ and $P(k)\rightarrow P(k+1)$ (1 mark).

**Conclusion:** Secure the easy marks.

### 4. Exam-Style Example

**Question:** Prove by mathematical induction that $\sum_{r=1}^{n} r(r!) = (n+1)! - 1$ for all $n \in \mathbb{Z}^+$. [8 marks]
**Solution:**
**Base Case ($n=1$):**
LHS: $1(1!) = 1(1) = 1$.
RHS: $(1+1)! - 1 = 2! - 1 = 2 - 1 = 1$.
LHS = RHS. $P(1)$ is true.
**Assumption:**
Assume $P(k)$ is true.
$\sum_{r=1}^{k} r(r!) = (k+1)! - 1$.
**Inductive Step ($n=k+1$):**
Examine LHS for $k+1$: $\sum_{r=1}^{k+1} r(r!)$.
Split the sum: $\sum_{r=1}^{k} r(r!) + (k+1)(k+1)!$.
Inject assumption: $[(k+1)! - 1] + (k+1)(k+1)!$.
Rearrange to group factorial terms: $(k+1)! + (k+1)(k+1)! - 1$.
Factor out $(k+1)!$: $(k+1)! [ 1 + (k+1) ] - 1$.
Simplify inside bracket: $(k+1)! [ k+2 ] - 1$.
Recognize factorial property: $x! \cdot (x+1) = (x+1)!$.
Therefore, $(k+1)! \cdot (k+2) = (k+2)!$.
Result: $(k+2)! - 1$.
Rewrite to match target: $((k+1)+1)! - 1$. equals RHS.
**Conclusion:**
Since $P(1)$ is true, and $P(k) \Rightarrow P(k+1)$, by mathematical induction $P(n)$ is true for all integers $n \geq 1$.

### 5. What Students Get Wrong

- Panic in the algebra of factorials. Remember that $(k+2)!$ is literally just $(k+1)!$ multiplied by the next number, $(k+2)$.

### WHERE STUDENTS LOSE MARKS

Not writing explicitly what they are factoring out in the induction step.

## CONCEPT 2: PAPER 2 EXERCISES (CALCULATOR)

### 1. Plain-English Explanation

Paper 2 tests your ability to model real-world scenarios and extract data using technology. Algebra should be used to set up the equation, but the GDC should be used to solve it.

### WHAT THE IB IS ACTUALLY TESTING

Your judgment. If you use the quadratic formula by hand on Paper 2, you are failing the implicit test of efficiency.

### EXAM RADAR

Always set your calculator to RADIANS unless the question explicitly contains a degree symbol ($^\circ$).

### 2. Visual Intuition

[GRAPH REQUIRED — GDC SCREENSHOT SHOWING INTERSECTION POINT FINDING]

### 3. Worked Examples

**Worked Example 1: Financial Annuity**
**Question:** A retirement account offers 5.5% compounded monthly. How much must be deposited at the end of each month to reach \$1,000,000 in 30 years? [4 marks]
**Reasoning & Steps:**

1. *Setup Check:* Annuity problem. Use TVM Solver.

2. $N = 30 \times 12 = 360$.

3. $I\% = 5.5$.

4. $PV = 0$.

5. $FV = 1000000$.

6. $P/Y = 12, C/Y = 12$.

7. Solve $PMT$.

8. $PMT = -1085.53$.
**Conclusion:** The monthly deposit is \$1085.53. Writing down the TVM inputs secures 2 method marks immediately.

**Worked Example 2: Intersection via GDC**
**Question:** Find the sum of the roots of the equation $e^x = x^3 + 2$.
**Reasoning & Steps:**

1. Do not attempt algebra.

2. Graph $Y_1 = e^x$ and $Y_2 = x^3 + 2$.

3. Find intersections using GDC.

4. $x_1 \approx -1.16$, $x_2 \approx 1.39$, $x_3 \approx 4.54$.

5. Sum them up: $-1.16 + 1.39 + 4.54 = 4.77$.

**Conclusion:** GDC graphs bypass impossible algebra.

**Worked Example 3: Systems of Equations via Matrix**
**Question:** Solve $x+y+z = 6$, $2x-y+3z=14$, $x-2y-z=-2$.
**Reasoning & Steps:**

1. Matrix $A$ = [[1,1,1], [2,-1,3], [1,-2,-1]].

2. Matrix $B$ = [[6], [14], [-2]].

3. Calculate $A^{-1}B$ on GDC.

4. Result: $x=1, y=2, z=3$.
**Conclusion:** Always use matrices for 3x3 systems on Paper 2.

### 4. Exam-Style Example

**Question:** The sum of the first $n$ terms of a geometric sequence is given by $S_n = 5(1 - 0.8^n)$.
(a) Find the first term. [2 marks]
(b) Find the sum to infinity. [2 marks]
(c) Find the least value of $n$ such that $S_n > 4.99$. [3 marks]
**Solution:**
(a) The first term $u_1$ is exactly equal to the sum of the first 1 term ($S_1$).
$S_1 = 5(1 - 0.8^1) = 5(0.2) = 1$.
So $u_1 = 1$.
(b) As $n \rightarrow \infty$, the term $0.8^n \rightarrow 0$ because $0.8 < 1$.
$S_\infty = 5(1 - 0) = 5$.
(c) Set up inequality: $5(1 - 0.8^n) > 4.99$.
In Paper 2, graph $Y_1 = 5(1 - 0.8^x)$ and $Y_2 = 4.99$.
Find intersection: $x \approx 27.85$.
Since $n$ must be an integer, the least value is $n = 28$.

### 5. What Students Get Wrong

- Rounding to 3 s.f. too early in financial or intersection problems.

### WHERE STUDENTS LOSE MARKS

Failing to write down the equation they typed into the calculator. A naked answer of "$n=28$" with no preceding equation $5(1 - 0.8^n) > 4.99$ will lose method marks.

## CHAPTER CHECK

Review these solutions and confirm you understand exactly where the "Exam Thinking" shortcut diverges from the "Casual Thinking" brute-force method.

## LOOKING AHEAD TO THE EXAM

You are now structurally and operationally prepared for Topic 1: Number & Algebra. Apply this rigorous, structural mindset to Functions, Calculus, and Vectors.
