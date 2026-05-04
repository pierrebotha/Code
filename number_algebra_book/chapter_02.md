# CHAPTER 2 — NUMBER SYSTEMS & PRECISION

## OPENING

Before manipulating complex algebraic structures, you must understand the foundational materials you are building with: numbers themselves. The IB distinguishes between different number sets ($\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$), not for academic trivia, but because the domain of a variable dictates how an equation behaves and how solutions are accepted or rejected. Furthermore, an otherwise perfect solution will lose marks if precision is ignored.

## CONCEPT 1: REAL AND IMAGINARY SYSTEMS

### 1. Plain-English Explanation

Numbers belong to hierarchical sets, like Russian nesting dolls. Natural numbers ($\mathbb{N}$) are the counting numbers $\{0, 1, 2, ...\}$. Add the negatives and you have Integers ($\mathbb{Z}$). Include fractions and you have Rational numbers ($\mathbb{Q}$). Add the messy, non-repeating decimals like $\pi$ or $\sqrt{2}$ (Irrationals) and you complete the Real numbers ($\mathbb{R}$). Finally, the complex plane ($\mathbb{C}$) encompasses everything, adding roots of negatives. When IB asks for solutions $x \in \mathbb{Z}$, they are telling you to throw away decimal answers.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to reject invalid mathematical solutions based on predefined constraints. If a model represents the number of bacteria, and your algebra yields $x = -4.5$, you must actively reject it because the context implicitly demands $x \in \mathbb{N}$.

### EXAM RADAR

Watch out for "find the integer values of $k$..." in discriminants or sequences. You might correctly find an inequality like $2 < k < 5.5$, but if you do not explicitly state $k = 3, 4, 5$, you lose the final mark.

### 2. Visual Intuition

[GRAPH REQUIRED — VENN DIAGRAM OF NUMBER SETS NESTED N -> Z -> Q -> R -> C]

### 3. Worked Examples

**Worked Example 1: Domain Restriction in Algebra**
**Question:** Find all values of $x \in \mathbb{Z}^+$ such that $x^2 - 7x + 10 \leq 0$.
**Reasoning & Steps:**

1. Solve the inequality as if it were an equation: $x^2 - 7x + 10 = 0$.

2. Factorise: $(x-2)(x-5) = 0$, giving boundary values $x = 2$ and $x = 5$.

3. The quadratic is a "U" shape, so it is $\leq 0$ between the roots: $2 \leq x \leq 5$.

4. Now apply the domain restriction $x \in \mathbb{Z}^+$ (positive integers).

5. Extract the integers in the interval: $x = 2, 3, 4, 5$.

**Conclusion:** Identifying the algebraic interval is only half the problem; selecting the valid subset is the actual test.

**Worked Example 2: Rationality Proof (Basic Concept)**
**Question:** Is the number $0.\overline{142857}$ rational or irrational? Justify your answer.
**Reasoning & Steps:**

1. A rational number is any number that can be written exactly as a fraction $\frac{p}{q}$ where $p,q \in \mathbb{Z}$ and $q \neq 0$.

2. Irrationals are non-terminating AND non-repeating.

3. The bar notation indicates the decimal repeats infinitely: $0.142857142857...$

4. Because it has a repeating pattern, it can be written as a fraction (specifically, $\frac{1}{7}$).
**Conclusion:** The number is rational because its decimal expansion is repeating.

**Worked Example 3: Contextual Rejection**
**Question:** A quadratic model $h(t) = -5t^2 + 20t + 2$ describes the height of a ball thrown from a balcony. Determine the practical domain for time $t$.
**Reasoning & Steps:**

1. Time cannot be negative in this context, so $t \geq 0$.

2. The ball stops when it hits the ground, meaning $h(t) = 0$.

3. Use the quadratic formula to solve $-5t^2 + 20t + 2 = 0$.

4. $t = \frac{-20 \pm \sqrt{400 - 4(-5)(2)}}{-10} = \frac{-20 \pm \sqrt{440}{-10}$.

5. The positive root is $t \approx 4.098$.

6. The practical domain is the duration the ball is in flight.
**Conclusion:** The practical domain is $t \in [0, 4.10]$.

### 4. Exam-Style Example

**Question:** Given the equation $3x^2 - kx + 12 = 0$, find the values of $k \in \mathbb{Z}$ for which the equation has no real roots.
**Solution:**
For a quadratic to have no real roots, the discriminant must be strictly less than zero: $\Delta < 0$.
$\Delta = b^2 - 4ac$.
Here, $a=3$, $b=-k$, $c=12$.
$(-k)^2 - 4(3)(12) < 0$
$k^2 - 144 < 0$
$k^2 < 144$
Take the square root, remembering the absolute value property: $-12 < k < 12$.
The question specifically asks for $k \in \mathbb{Z}$.
Therefore, $k = -11, -10, ..., 0, ..., 10, 11$.

### 5. What Students Get Wrong

- **Ignoring the domain constraint:** Failing to convert an inequality into a list of integers when specifically requested.

- **Confusing $\mathbb{Z}$ and $\mathbb{Z}^+$:** Including $0$ or negative numbers when only positive integers are asked for. Note that $0$ is an integer, but it is neither positive nor negative.

### WHERE STUDENTS LOSE MARKS

Examiners deliberately use number sets to test attention to detail. If you leave your answer as $1 < x < 5$ when the question specified $x \in \mathbb{N}$, you will drop the final accuracy mark.

## CONCEPT 2: PRECISION AND ROUNDING TRAPS

### 1. Plain-English Explanation

In the IB, $3.14$ is not $\pi$, and $1.41$ is not $\sqrt{2}$. When you round numbers prematurely in the middle of a calculation, you introduce a tiny error. As you continue to calculate, that tiny error multiplies, compounds, and snowballs until your final answer is entirely wrong. You must maintain exact values (surds, fractions, in terms of $\pi$) or use the memory function on your GDC until the very last line of working.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your control over exact forms versus approximate forms. If a question says "give your answer in the form $a + b\sqrt{c}$", any decimal answer will receive zero marks for the final solution.

### EXAM RADAR

If you write down a rounded decimal from your calculator screen in step 2 of a 5-step problem, your final answer will likely be inaccurate in the 3rd significant figure, automatically losing the final A1 mark.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUALIZING PREMATURE ROUNDING ERROR DIVERGENCE COMPARED TO EXACT VALUE OVER MULTIPLE STEPS]

### 3. Worked Examples

**Worked Example 1: The Premature Rounding Trap**
**Question:** Calculate $y = (x^3 + 2)^5$ when $x = 1.23$, giving your answer to 3 significant figures.
**Reasoning & Steps:**

1. Casual thinking: Calculate $1.23^3 = 1.860867$, round it to $1.86$, add 2 to get $3.86$, then calculate $3.86^5$. $3.86^5 \approx 864$.

2. Exam thinking: Keep the exact value. $x^3 = 1.23^3$.

3. $1.23^3 + 2 = 3.860867$. Do not round.

4. $(3.860867)^5 \approx 865.04...$

5. Round ONLY at the end: $865$ (to 3 s.f.).

**Conclusion:** The casually rounded intermediate step resulted in an answer off by an entire unit.

**Worked Example 2: Exact Value Extraction**
**Question:** Solve $4^{2x} = 7$, giving your answer exactly.
**Reasoning & Steps:**

1. Take the natural logarithm of both sides: $\ln(4^{2x}) = \ln(7)$.

2. Bring the power down: $2x\ln(4) = \ln(7)$.

3. Isolate $x$: $x = \frac{\ln(7)}{2\ln(4)}$.

4. A decimal approximation like $x \approx 0.702$ is incorrect here because "exactly" was specified.
**Conclusion:** The answer must remain as a logarithmic fraction.

**Worked Example 3: Significant Figures vs Decimal Places**
**Question:** Round $0.04059$ to 3 significant figures.
**Reasoning & Steps:**

1. Significant figures start at the first non-zero digit. The first non-zero digit is 4.

2. Count three digits from the 4: 4, 0, 5. The next digit is 9.

3. Because the next digit is 5 or higher, round up the 5 to a 6.

4. The result is $0.0406$.
**Conclusion:** Do not count leading zeros as significant figures.

### 4. Exam-Style Example

**Question:** A triangle has sides $a = 5.2$, $b = 7.1$, and an included angle $C = 42^\circ$. Find the length of side $c$, giving your answer in the form $p\sqrt{q}$ where $p, q$ are rational, or if not possible, to 3 significant figures.
**Solution:**
Use the cosine rule: $c^2 = a^2 + b^2 - 2ab\cos(C)$.
Substitute values: $c^2 = (5.2)^2 + (7.1)^2 - 2(5.2)(7.1)\cos(42^\circ)$.
$c^2 = 27.04 + 50.41 - 73.84\cos(42^\circ)$.
$c^2 = 77.45 - 73.84\cos(42^\circ)$.
Because $\cos(42^\circ)$ is irrational, we cannot write this in a simple exact surd form $p\sqrt{q}$. We must evaluate it.
Calculate the exact value on the GDC: $c^2 \approx 22.573...$
Take the square root of the UNROUNDED $c^2$ value in the calculator memory.
$c \approx 4.7511...$
Round to 3 s.f.
$c = 4.75$.

### 5. What Students Get Wrong

- **Writing down rounded values to re-type:** Students clear their GDC screen and re-type $1.33$ instead of using the `ANS` key or storing the variable.

- **Confusing exactly with arbitrarily precise:** Writing 8 decimal places is not "exact". $\frac{4}{3}$ is exact; $1.33333333$ is an approximation.

### WHERE STUDENTS LOSE MARKS

The standard IB penalty is dropping 1 mark per paper for a rounding error or failure to use 3 s.f. when unspecified. However, premature rounding can completely alter your final trajectory, losing multiple marks.

## CHAPTER CHECK

Ensure you can fluently switch between exact analytical forms and appropriate calculator usage without losing precision.

## LOOKING AHEAD TO THE EXAM

Precision control is the quiet killer of A grades in IB Math. This discipline will be heavily tested in Financial Mathematics and complex geometric trigonometry.
