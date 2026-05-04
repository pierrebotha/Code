# CHAPTER 1 — WHAT NUMBER & ALGEBRA REALLY IS

## OPENING

This chapter sets the foundation for understanding Number and Algebra strictly within the context of the IB AA HL exam. The focus is on recognizing structure, executing clean algebraic operations, and directly interpreting results. This is not about memorizing formulas; it is about mathematical control.

## CONCEPT 1: THE LOGIC OF ALGEBRAIC STRUCTURES

### 1. Plain-English Explanation

Algebra in IB HL is not just moving letters around. It is the underlying architecture of every problem you will solve. When you see an equation, you should not immediately look for a formula. You should look for the structure. Is it quadratic in hidden form? Is it a difference of squares waiting to be unpacked? Mastering algebraic logic means viewing expressions not as random symbols, but as built components that can be dismantled predictably.

### WHAT THE IB IS ACTUALLY TESTING

IB tests your ability to recognize algebraic patterns under pressure. They will disguise a standard quadratic or a linear system inside exponential or trigonometric expressions, evaluating if you can identify the underlying algebraic skeleton.

### EXAM RADAR

Watch out for layered questions where basic algebraic manipulation is the hidden first step. If you miss the structural setup, such as failing to factorise an early term, you will either hit a dead end or plunge into an abyss of horrific, unsolvable algebra.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUALIZATION OF ALGEBRAIC EQUIVALENCE AND INTERSECTING CURVES]

### 3. Worked Examples

**Worked Example 1: Hidden Quadratics**
**Question:** Solve for $x$ in the equation $e^{2x} - 5e^x + 6 = 0$.
**Reasoning & Steps:**

1. Do not panic about the exponential. Look at the structure. We have a squared term, a single term, and a constant. This is a quadratic in disguise.

2. Let $u = e^x$. The equation transforms into $u^2 - 5u + 6 = 0$.

3. Factorise the quadratic: $(u - 2)(u - 3) = 0$.

4. Solve for $u$: $u = 2$ or $u = 3$.

5. Substitute back $e^x$: $e^x = 2$ or $e^x = 3$.

6. Solve for $x$: $x = \ln(2)$ or $x = \ln(3)$.
**Conclusion:** By recognizing the quadratic structure, an intimidating exponential equation becomes trivial.

**Worked Example 2: Differences of Squares in Disguise**
**Question:** Simplify the expression $\frac{x^4 - 16}{x^2 + 4}$.
**Reasoning & Steps:**

1. The numerator looks complex but fits the structure $a^2 - b^2 = (a-b)(a+b)$. Here, $a = x^2$ and $b = 4$.

2. Factorise the numerator: $(x^2 - 4)(x^2 + 4)$.

3. Substitute this back into the fraction: $\frac{(x^2 - 4)(x^2 + 4)}{x^2 + 4}$.

4. Cancel the common term $(x^2 + 4)$.

5. The result is $x^2 - 4$.

**Conclusion:** Structural recognition allows immediate simplification without messy division.

**Worked Example 3: Algebraic Fraction Control**
**Question:** Express $\frac{3}{x-1} - \frac{2}{x+2}$ as a single fraction.
**Reasoning & Steps:**

1. To combine fractions, you must have a common denominator, which is $(x-1)(x+2)$.

2. Multiply the first fraction by $\frac{x+2}{x+2}$ and the second by $\frac{x-1}{x-1}$.

3. This gives $\frac{3(x+2)}{(x-1)(x+2)} - \frac{2(x-1)}{(x-1)(x+2)}$.

4. Combine numerators carefully, watching the negative sign: $3(x+2) - 2(x-1) = 3x + 6 - 2x + 2 = x + 8$.

5. The final fraction is $\frac{x+8}{(x-1)(x+2)}$.

**Conclusion:** Precision with negative signs during expansion is crucial.

### 4. Exam-Style Example

**Question:** Solve the system of equations: $2x + y = 7$ and $xy = 6$.
**Solution:**
This is a classic non-linear system. The structure demands substitution.
First, isolate $y$ in the linear equation: $y = 7 - 2x$.
Substitute this into the non-linear equation: $x(7 - 2x) = 6$.
Expand: $7x - 2x^2 = 6$.
Rearrange into standard quadratic form: $2x^2 - 7x + 6 = 0$.
Factorise: $(2x - 3)(x - 2) = 0$.
The solutions for $x$ are $x = 1.5$ and $x = 2$.
Substitute back to find $y$:
When $x = 1.5$, $y = 7 - 2(1.5) = 4$.
When $x = 2$, $y = 7 - 2(2) = 3$.
The solution pairs are $(1.5, 4)$ and $(2, 3)$.

### 5. What Students Get Wrong

- **Failing to distribute the negative:** When subtracting fractions, students frequently write $-(2x - 2)$ as $-2x - 2$ instead of $-2x + 2$.

- **Cancelling over addition:** Trying to cancel $x^2$ in $\frac{x^2+4}{x^2}$. You can only cancel terms that are multiplied.

### WHERE STUDENTS LOSE MARKS

Marks are dropped primarily in the initial structural identification and poor basic algebraic hygiene. If you start wrong, perfect execution of the wrong method yields zero marks.

## CONCEPT 2: EXAM THINKING VS CASUAL THINKING

### 1. Plain-English Explanation

Casual mathematical thinking is reactive: you see a number, you punch it into a calculator. Exam thinking is proactive: you look at the entire problem, anticipate the traps, and choose the most efficient path before picking up your pen. In IB AA HL, brute force will drain your time and lead to errors. You must learn to stop, analyze the required structure of the final answer, and engineer your solution to fit it.

### WHAT THE IB IS ACTUALLY TESTING

The examiner is testing your executive function. Can you hold the end goal in mind while executing the intermediate steps? They will deliberately set up problems where the "obvious" first step is a time-consuming trap, while a clever structural observation offers a shortcut.

### EXAM RADAR

If a problem seems to require three pages of algebra, you have almost certainly missed a structural shortcut. The IB does not test your ability to act as a human calculator; it tests your ability to think mathematically.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUALIZING EFFICIENCY VS BRUTE FORCE PATHWAYS]

### 3. Worked Examples

**Worked Example 1: Avoiding Expansion Traps**
**Question:** If $(x-3)^4 = 16$, find the real values of $x$.
**Reasoning & Steps:**

1. Casual thinking: Expand $(x-3)^4$. This will result in a horrific quartic equation that is a nightmare to solve.

2. Exam thinking: Recognize that we can take the fourth root of both sides immediately.

3. Take the fourth root: $x - 3 = \pm\sqrt[4]{16}$.

4. Since $16 = 2^4$, the equation becomes $x - 3 = \pm2$.

5. Solve for $x$: $x = 3 + 2 = 5$ or $x = 3 - 2 = 1$.

**Conclusion:** Stopping to think saved immense time and reduced the risk of algebraic errors.

**Worked Example 2: The "Show That" Trap**
**Question:** Show that $\frac{1}{\sqrt{2} - 1} = \sqrt{2} + 1$.
**Reasoning & Steps:**

1. A "show that" question demands absolute clarity in algebraic flow. You cannot just write the answer.

2. The structure requires rationalizing the denominator.

3. Multiply numerator and denominator by the conjugate $\sqrt{2} + 1$.

4. $\frac{1}{\sqrt{2} - 1} \times \frac{\sqrt{2} + 1}{\sqrt{2} + 1} = \frac{\sqrt{2} + 1}{(\sqrt{2})^2 - 1^2}$.

5. Simplify the denominator: $2 - 1 = 1$.

6. The result is exactly $\sqrt{2} + 1$.
**Conclusion:** In exam thinking, the intermediate steps *are* the answer.

**Worked Example 3: Anticipating the Form**
**Question:** Write $3x^2 - 12x + 7$ in the form $a(x-h)^2 + k$.
**Reasoning & Steps:**

1. This is completing the square. The casual approach is to memorize a formula. The exam approach is to force the structure.

2. Factor out the $a$ value (3) from the $x$ terms only: $3(x^2 - 4x) + 7$.

3. Inside the bracket, take half of $-4$, square it, and add/subtract it: $3(x^2 - 4x + 4 - 4) + 7$.

4. Collapse the perfect square: $3((x - 2)^2 - 4) + 7$.

5. Expand the 3 to the $-4$: $3(x - 2)^2 - 12 + 7$.

6. Final form: $3(x - 2)^2 - 5$.
**Conclusion:** By controlling the algebra step-by-step, we force the expression into the exact shape required by the examiner.

### 4. Exam-Style Example

**Question:** Given that $p, q > 0$ and $\log_2(p) + 2\log_2(q) = 3$, express $p$ in terms of $q$.
**Solution:**
Casual thinking might try to convert to exponentials immediately, causing a mess. Exam thinking uses logarithm laws first to consolidate.
Bring the 2 inside as an exponent: $\log_2(p) + \log_2(q^2) = 3$.
Combine using the addition law: $\log_2(pq^2) = 3$.
Now convert to exponential form to eliminate the log. The base is 2, the exponent is 3.
$pq^2 = 2^3$.
$pq^2 = 8$.
The question asks to express $p$ in terms of $q$, so isolate $p$.
$p = \frac{8}{q^2}$.

### 5. What Students Get Wrong

- **Rushing into expansion:** Multiplying out brackets before checking if factors can be canceled or roots taken.

- **Ignoring the required form:** Arriving at a correct answer but failing to format it as requested (e.g., leaving a surd in the denominator), costing the final A-mark.

### WHERE STUDENTS LOSE MARKS

Students lose massive amounts of time on brute-force calculations. In an IB exam, time is marks. If you take the long road, you will not finish the paper.

## CHAPTER CHECK

Ensure you can fluidly shift between recognizing algebraic structures and applying strategic, efficient pathways before touching your calculator.

## LOOKING AHEAD TO THE EXAM

This chapter's emphasis on structure connects directly to every subsequent topic, especially when dealing with advanced proof techniques and manipulating complex numbers.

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

# CHAPTER 3 — SCIENTIFIC FORM & NUMERICAL CONTROL

## OPENING

The IB HL curriculum frequently forces you to deal with numbers that are uncomfortably large or microscopically small. Writing out fourteen zeroes is not just annoying; it is an invitation for catastrophic error under exam conditions. Controlling numerical magnitude through scientific notation and exponent laws is how you maintain algebraic dominance over extreme values.

## CONCEPT 1: CONTROLLING MAGNITUDE

### 1. Plain-English Explanation

Scientific notation (standard form), written as $a \times 10^k$, where $1 \leq a < 10$ and $k \in \mathbb{Z}$, is a compression algorithm for numbers. It separates the precision of the number (the $a$ part) from its scale (the $10^k$ part). When you multiply or divide massive numbers, you process the precision components normally, but you manipulate the scale components using basic exponent laws. This turns a massive arithmetic problem into a simple addition or subtraction of small integers.

### WHAT THE IB IS ACTUALLY TESTING

The examiner is testing if you can perform algebraic manipulations on scale factors without getting bogged down in calculator overflow. They will deliberately provide variables in the form $A \times 10^B$ and ask you to find squares, roots, or ratios algebraically.

### EXAM RADAR

If you type $6 \times 10^{85}$ into some older calculators, it will yield an overflow error. You must know how to manage the indices manually when the machine fails you.

### 2. Visual Intuition

[GRAPH REQUIRED — NUMBER LINE SHOWING LOGARITHMIC SCALE TO REPRESENT MAGNITUDES]

### 3. Worked Examples

**Worked Example 1: Multiplying Magnitudes**
**Question:** Given $x = 3.2 \times 10^5$ and $y = 4.5 \times 10^8$, find $xy$ in standard form.
**Reasoning & Steps:**

1. Group the precision components and the scale components: $(3.2 \times 4.5) \times (10^5 \times 10^8)$.

2. Multiply the precision parts: $3.2 \times 4.5 = 14.4$.

3. Use exponent laws for the scale parts: $10^5 \times 10^8 = 10^{13}$.

4. Combine: $14.4 \times 10^{13}$.

5. This is not standard form because $14.4$ is not between 1 and 10.

6. Adjust the precision down by a factor of 10 ($1.44$), and compensate by adjusting the scale up by 1 ($10^{14}$).
**Conclusion:** $xy = 1.44 \times 10^{14}$.

**Worked Example 2: Dividing and Small Numbers**
**Question:** Calculate $\frac{2.5 \times 10^{-3}}{5.0 \times 10^4}$, giving the answer in standard form.
**Reasoning & Steps:**

1. Group the terms: $\left(\frac{2.5}{5.0}\right) \times \left(\frac{10^{-3}}{10^4}\right)$.

2. Divide the precision parts: $\frac{2.5}{5.0} = 0.5$.

3. Subtract exponents for the division: $-3 - 4 = -7$, giving $10^{-7}$.

4. Combine: $0.5 \times 10^{-7}$.

5. Not standard form. Adjust precision up by a factor of 10 ($5.0$), and compensate by adjusting the scale down by 1 ($10^{-8}$).

**Conclusion:** The result is $5.0 \times 10^{-8}$.

**Worked Example 3: Powers of Standard Form**
**Question:** If $A = 2 \times 10^4$, find $A^3$ in standard form.
**Reasoning & Steps:**

1. Apply the power to both components: $(2 \times 10^4)^3$.

2. This is $2^3 \times (10^4)^3$.

3. $2^3 = 8$.

4. Multiply exponents for a power to a power: $10^{4 \times 3} = 10^{12}$.

5. Combine: $8 \times 10^{12}$.

6. $8$ is between 1 and 10, so it is already in standard form.
**Conclusion:** $A^3 = 8 \times 10^{12}$.

### 4. Exam-Style Example

**Question:** The speed of light is approximately $3 \times 10^8 \text{ m/s}$. A star is located $4.5 \times 10^{16} \text{ m}$ away from Earth. Calculate the time it takes for light from the star to reach Earth, giving your answer in years (assuming 1 year = $3.15 \times 10^7 \text{ s}$). Give your answer in standard form.
**Solution:**
Time = Distance / Speed.
$t_{\text{seconds}} = \frac{4.5 \times 10^{16}}{3 \times 10^8}$.
Calculate precision: $4.5 / 3 = 1.5$.
Calculate scale: $10^{16} / 10^8 = 10^8$.
$t_{\text{seconds}} = 1.5 \times 10^8 \text{ s}$.
Convert to years by dividing by the seconds in a year:
$t_{\text{years}} = \frac{1.5 \times 10^8}{3.15 \times 10^7}$.
Calculate precision: $1.5 / 3.15 \approx 0.47619$.
Calculate scale: $10^8 / 10^7 = 10^1 = 10$.
$t_{\text{years}} = 0.47619 \times 10$.
$t_{\text{years}} = 4.7619$.
Convert to standard form to 3 s.f.: $4.76 \times 10^0$ (or just $4.76$).

### 5. What Students Get Wrong

- **Failing to re-adjust to standard form:** Leaving answers like $25 \times 10^4$ instead of $2.5 \times 10^5$. You will lose the final mark.

- **Incorrect compensation:** Moving the decimal left and *decreasing* the exponent instead of increasing it.

### WHERE STUDENTS LOSE MARKS

Students often try to type massive strings of zeros into their calculators instead of using the `EXP` or `x10^x` buttons, inevitably missing a zero and ruining the entire calculation.

## CONCEPT 2: EXPONENTIAL FLUENCY

### 1. Plain-English Explanation

Exponents are a language of multiplication and division. A negative exponent is an instruction to divide. A fractional exponent is an instruction to take a root. Fluency means you can translate a messy algebraic fraction with roots and denominators directly into a clean, single-line expression with fractional and negative indices, ready to be manipulated or differentiated.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to dismantle and reconstruct algebraic terms using exponent rules. They will rarely ask "what is $2^3 \times 2^4$?". They will ask you to simplify $\frac{(8^x)(4^{x-1})}{16^x}$ by recognizing that every base is a hidden power of 2.

### EXAM RADAR

Any equation featuring mixed bases (like 9, 27, and 81) is screaming at you to rewrite everything in terms of a single prime base (3). If you don't do this immediately, the question is unsolvable.

### 2. Visual Intuition

[GRAPH REQUIRED — EXPONENTIAL CURVES SHOWING BASE CONVERSION EQUIVALENCES]

### 3. Worked Examples

**Worked Example 1: The Common Base Strategy**
**Question:** Solve $9^x = 27^{x-1}$.
**Reasoning & Steps:**

1. Recognize the structure: 9 and 27 are both powers of 3.

2. Rewrite the bases: $(3^2)^x = (3^3)^{x-1}$.

3. Apply the power-of-a-power rule: $3^{2x} = 3^{3(x-1)}$.

4. Since the bases are identical, equate the exponents: $2x = 3(x-1)$.

5. Expand and solve: $2x = 3x - 3$, so $x = 3$.

**Conclusion:** Finding the hidden prime base is the master key to exponential equations.

**Worked Example 2: Translating Roots to Fractional Indices**
**Question:** Simplify $\sqrt[3]{x^2} \times \sqrt{x}$.
**Reasoning & Steps:**

1. Never perform algebra on root symbols. Translate them into fractional indices immediately.

2. $\sqrt[3]{x^2} = x^{2/3}$.

3. $\sqrt{x} = x^{1/2}$.

4. The expression is $x^{2/3} \times x^{1/2}$.

5. When multiplying, add the indices: $\frac{2}{3} + \frac{1}{2}$.

6. Find a common denominator (6): $\frac{4}{6} + \frac{3}{6} = \frac{7}{6}$.

7. Final expression: $x^{7/6}$.

**Conclusion:** Fractional indices turn messy roots into basic fraction addition.

**Worked Example 3: Negative Index Control**
**Question:** Express $\frac{5}{2x^3}$ in the form $ax^n$.
**Reasoning & Steps:**

1. A negative index moves a term from denominator to numerator.

2. Crucially, the power $3$ only applies to the $x$, not the $2$.

3. The coefficient is $\frac{5}{2}$.

4. Bring the $x^3$ up as $x^{-3}$.

5. Combine: $\frac{5}{2}x^{-3}$.

**Conclusion:** Do not accidentally bring the $2$ up with the $x$. $2^{-1}$ is $\frac{1}{2}$.

### 4. Exam-Style Example

**Question:** Given that $y = \frac{16^p}{8^q}$, express $\log_2(y)$ in terms of $p$ and $q$.
**Solution:**
First, recognize the bases 16 and 8 are powers of 2.
$16 = 2^4$ and $8 = 2^3$.
Substitute these into the expression for $y$:
$y = \frac{(2^4)^p}{(2^3)^q} = \frac{2^{4p}}{2^{3q}}$.
Use exponent division laws (subtract indices):
$y = 2^{4p - 3q}$.
Now, find $\log_2(y)$:
$\log_2(2^{4p - 3q})$.
By logarithm properties, $\log_a(a^x) = x$.
Therefore, $\log_2(y) = 4p - 3q$.

### 5. What Students Get Wrong

- **Adding bases:** Thinking $2^3 \times 2^4 = 4^7$. The base never changes when multiplying.

- **Applying exponents across addition:** Writing $(x+y)^2 = x^2 + y^2$. Exponents only distribute over multiplication and division.

### WHERE STUDENTS LOSE MARKS

Failing to convert roots to fractional indices immediately guarantees you will either stall out or make a mistake when calculus is introduced later in the course.

## CHAPTER CHECK

Ensure you can look at a complex fraction involving roots and powers and instantly translate it into a single line of negative and fractional indices.

## LOOKING AHEAD TO THE EXAM

Exponent fluency is the absolute prerequisite for Logarithms and Calculus. If you are weak here, the differentiation chapters will be impenetrable.

# CHAPTER 4 — INTRODUCTION TO SEQUENCES

## OPENING

A sequence is not just a list of numbers; it is a highly controlled mathematical machine mapping the position of a term to its actual value. In the IB HL curriculum, sequences form the bridge between discrete logic and continuous functions. Understanding this structural mapping is the key to unlocking the entire Topic 1 syllabus.

## CONCEPT 1: THE DISCRETE FUNCTION

### 1. Plain-English Explanation

Think of a sequence as a function where the input (domain) is strictly restricted to positive integers $\mathbb{Z}^+$. You cannot have a $2.5$th term. The variable $n$ represents the position in line (1st, 2nd, 3rd), and $u_n$ represents the actual number standing in that position. Confusing the position ($n$) with the value ($u_n$) is the most common reason students fail sequence questions.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to navigate back and forth between position and value. They will give you an equation modeling a sequence and ask you to determine if a specific value belongs in the sequence—testing if the resulting $n$ is an integer.

### EXAM RADAR

Watch out for questions asking "find the number of terms." They are implicitly asking you to find the value of $n$ for the final term in the sequence.

### 2. Visual Intuition

[GRAPH REQUIRED — SCATTER PLOT SHOWING DISCRETE POINTS OF A SEQUENCE VERSUS A CONTINUOUS CURVE]

### 3. Worked Examples

**Worked Example 1: Mapping $n$ to $u_n$**
**Question:** A sequence is defined by $u_n = 3n^2 - 1$. Find the 4th term.
**Reasoning & Steps:**

1. The question gives the rule linking position to value.

2. We want the 4th term, so $n = 4$.

3. Substitute $n=4$ into the formula: $u_4 = 3(4)^2 - 1$.

4. Evaluate: $3(16) - 1 = 48 - 1 = 47$.
**Conclusion:** The value standing in the 4th position is 47.

**Worked Example 2: Checking Sequence Membership**
**Question:** The sequence $u_n = 5n + 2$ generates values. Is 137 a term in this sequence?
**Reasoning & Steps:**

1. We are given the value ($u_n = 137$) and need to find the position ($n$).

2. Set up the equation: $137 = 5n + 2$.

3. Solve for $n$: $135 = 5n$, so $n = 27$.

4. Because 27 is a positive integer, 137 is a valid term.
**Conclusion:** Yes, 137 is the 27th term.

**Worked Example 3: When a Term Fails Membership**
**Question:** For the same sequence $u_n = 5n + 2$, is 50 a term?
**Reasoning & Steps:**

1. Set up the equation: $50 = 5n + 2$.

2. Solve: $48 = 5n$, so $n = 9.6$.

3. Since position $n$ must be an integer, there is no $9.6$th term.

**Conclusion:** No, 50 is not in the sequence. It falls between the 9th and 10th terms.

### 4. Exam-Style Example

**Question:** A sequence is given by $u_n = n^2 - 8n + 20$. Find the smallest value in the sequence and state which term produces it.
**Solution:**
This is a quadratic discrete function. We need to find its minimum.
Complete the square or use the vertex formula $n = -b/(2a)$.
$n = 8 / 2 = 4$.
Since $n=4$ is an integer, the minimum value occurs at the 4th term.
Substitute $n=4$ to find the value:
$u_4 = (4)^2 - 8(4) + 20 = 16 - 32 + 20 = 4$.
The smallest value is 4, and it is the 4th term.

### 5. What Students Get Wrong

- **Solving for $u_n$ instead of $n$:** Plugging a given sequence value into the $n$ slot by mistake.

- **Accepting decimal positions:** Failing to reject a calculated $n$ value of $4.5$.

### WHERE STUDENTS LOSE MARKS

If a question asks "how many terms are greater than 50", students often solve an inequality, get $n > 8.2$, and write $8.2$ as their final answer, losing marks for failing to interpret the discrete domain.

## CONCEPT 2: RECURSIVE VS EXPLICIT

### 1. Plain-English Explanation

An explicit formula lets you jump instantly to any term in the sequence (e.g., finding the 100th term directly). A recursive formula forces you to walk step-by-step; to find the 100th term, you must first know the 99th term. The IB tests if you can translate between these two frameworks to expose the underlying pattern.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to unfold a recursive relationship. They will give you $u_{n+1}$ in terms of $u_n$, and force you to calculate the first 4 terms manually to spot a hidden pattern (like an arithmetic or geometric structure).

### EXAM RADAR

Whenever you see a $u_{n+1}$ notation, you are dealing with a recursive relation. The immediate reflex should be to generate the first few terms manually to see what the sequence is doing.

### 2. Visual Intuition

[GRAPH REQUIRED — DIAGRAM SHOWING A DIRECT LEAP (EXPLICIT) VERSUS STEP-BY-STEP HOPS (RECURSIVE)]

### 3. Worked Examples

**Worked Example 1: Unfolding a Recursive Formula**
**Question:** A sequence is defined recursively as $u_1 = 3$ and $u_{n+1} = 2u_n - 1$. Find the first 4 terms.
**Reasoning & Steps:**

1. The rule says: "The next term is twice the current term, minus 1."

2. $u_1 = 3$.

3. $u_2 = 2(u_1) - 1 = 2(3) - 1 = 5$.

4. $u_3 = 2(u_2) - 1 = 2(5) - 1 = 9$.

5. $u_4 = 2(u_3) - 1 = 2(9) - 1 = 17$.

**Conclusion:** The terms are 3, 5, 9, 17.

**Worked Example 2: Spotting the Pattern**
**Question:** A sequence is defined by $u_1 = 5$ and $u_{n+1} = u_n + 4$. Write down an explicit formula for $u_n$.
**Reasoning & Steps:**

1. Unfold the terms: $5, 9, 13, 17...$

2. Notice the constant addition of 4. This is an arithmetic sequence (covered in the next chapter).

3. The value is growing by 4 each step, which relates to $4n$.

4. If the formula is based on $4n$, test $n=1$: $4(1) = 4$. We need 5.

5. Adjust the formula: $u_n = 4n + 1$.

**Conclusion:** The explicit rule is $u_n = 4n + 1$.

**Worked Example 3: Finding Unknowns in Recursion**
**Question:** Given $u_1 = k$, $u_{n+1} = 3u_n + 2$, and $u_3 = 29$, find the value of $k$.
**Reasoning & Steps:**

1. Build up to $u_3$ algebraically.

2. $u_1 = k$.

3. $u_2 = 3(k) + 2 = 3k + 2$.

4. $u_3 = 3(u_2) + 2 = 3(3k + 2) + 2$.

5. Expand: $u_3 = 9k + 6 + 2 = 9k + 8$.

6. Set equal to the given value: $9k + 8 = 29$.

7. Solve: $9k = 21 \rightarrow k = 21/9 = 7/3$.

**Conclusion:** $k = 7/3$.

### 4. Exam-Style Example

**Question:** A sequence is defined by $u_{n+1} = a \cdot u_n + b$. Given $u_1 = 2$, $u_2 = 8$, and $u_3 = 26$, find the values of constants $a$ and $b$.
**Solution:**
Use the recursive rule to set up a system of equations based on the jumps between terms.
From $u_1$ to $u_2$: $u_2 = a(u_1) + b \rightarrow 8 = a(2) + b \rightarrow 2a + b = 8$.
From $u_2$ to $u_3$: $u_3 = a(u_2) + b \rightarrow 26 = a(8) + b \rightarrow 8a + b = 26$.
Subtract the first equation from the second:
$(8a + b) - (2a + b) = 26 - 8$
$6a = 18$
$a = 3$.
Substitute $a=3$ back into the first equation:
$2(3) + b = 8 \rightarrow 6 + b = 8 \rightarrow b = 2$.
The constants are $a=3, b=2$.

### 5. What Students Get Wrong

- **Misunderstanding subscript notation:** Treating $u_{n+1}$ as $u_n + 1$ (adding 1 to the value instead of moving to the next position).

- **Ignoring the base case:** Trying to use a recursive formula without knowing the starting value $u_1$.

### WHERE STUDENTS LOSE MARKS

Failing to systematically write out the first 3-4 terms of a recursive relationship usually results in a complete inability to solve the second half of an exam question.

## CHAPTER CHECK

Ensure you can map positional integers to sequence values flawlessly, and translate between recursive steps and explicit jumps.

## LOOKING AHEAD TO THE EXAM

This general understanding of sequence mechanics acts as the operating system for the highly specific arithmetic and geometric sequences coming next.

# CHAPTER 5 — ARITHMETIC STRUCTURE

## OPENING

Arithmetic sequences are the simplest structural pattern in mathematics: constant addition. However, the IB will not test your ability to simply add numbers. They test your ability to manipulate the linear architecture behind the sequence, framing arithmetic problems as simultaneous equations or coordinate geometry masquerading as a list of numbers.

## CONCEPT 1: LINEAR GROWTH MECHANICS

### 1. Plain-English Explanation

An arithmetic sequence grows (or shrinks) by a constant amount every step. This constant difference is denoted by $d$. The formula $u_n = u_1 + (n-1)d$ is completely logical: to get to the $n$-th term, you start at the first term ($u_1$) and take $(n-1)$ steps of size $d$. Crucially, an arithmetic sequence is mathematically identical to a linear equation $y = mx + c$, where the common difference $d$ is the gradient $m$.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to bypass sequential counting. They will give you the 5th term and the 20th term and expect you to immediately form a system of equations to find $u_1$ and $d$.

### EXAM RADAR

Any question that says "the 4th term is $x$ and the 10th term is $y$" is an instant trigger for simultaneous equations. Do not try to guess the difference.

### 2. Visual Intuition

[GRAPH REQUIRED — POINTS OF AN ARITHMETIC SEQUENCE FORMING A PERFECT STRAIGHT LINE]

### 3. Worked Examples

**Worked Example 1: The Simultaneous Equation Setup**
**Question:** In an arithmetic sequence, $u_3 = 14$ and $u_8 = 34$. Find the first term and the common difference.
**Reasoning & Steps:**

1. Translate the given information into the formula $u_n = u_1 + (n-1)d$.

2. For $u_3$: $14 = u_1 + 2d$.

3. For $u_8$: $34 = u_1 + 7d$.

4. Subtract the first equation from the second to eliminate $u_1$: $(34 - 14) = (u_1 - u_1) + (7d - 2d)$.

5. $20 = 5d$, so $d = 4$.

6. Substitute $d$ back into equation 1: $14 = u_1 + 2(4) \rightarrow 14 = u_1 + 8 \rightarrow u_1 = 6$.
**Conclusion:** The first term is 6 and the common difference is 4.

**Worked Example 2: The Fast Difference Method**
**Question:** If the 12th term is 50 and the 17th term is 75, what is $d$?
**Reasoning & Steps:**

1. Exam thinking recognizes that the jump from the 12th to the 17th term requires exactly 5 steps ($17 - 12 = 5$).

2. The difference in value is $75 - 50 = 25$.

3. Therefore, 5 steps of $d$ equals a total change of 25: $5d = 25$.

4. $d = 5$.
**Conclusion:** This logical shortcut saves you from writing out full simultaneous equations.

**Worked Example 3: Finding the Number of Terms**
**Question:** How many terms are in the sequence 7, 10, 13, ..., 85?
**Reasoning & Steps:**

1. Identify the components: $u_1 = 7$, $d = 3$, and the final term $u_n = 85$. We need to find $n$.

2. Set up the equation: $85 = 7 + (n-1)3$.

3. Subtract 7: $78 = (n-1)3$.

4. Divide by 3: $26 = n - 1$.

5. Add 1: $n = 27$.

**Conclusion:** There are 27 terms in the sequence.

### 4. Exam-Style Example

**Question:** The sum of the first three terms of an arithmetic sequence is 24. If the first term is $u_1$ and the common difference is $d$, express the three terms algebraically and find the second term.
**Solution:**
Let the three terms be $u_1$, $u_1 + d$, and $u_1 + 2d$.
Sum them: $u_1 + (u_1 + d) + (u_1 + 2d) = 24$.
$3u_1 + 3d = 24$.
Divide everything by 3: $u_1 + d = 8$.
Look at our initial definition of the terms. The second term is exactly $u_1 + d$.
Therefore, the second term must be 8.
(Alternative elite setup: let the terms be $x-d, x, x+d$. Sum is $3x=24$, so middle term $x=8$. The IB rewards this symmetry).

### 5. What Students Get Wrong

- **Off-by-one errors:** Using $nd$ instead of $(n-1)d$ in the formula. If you take 3 steps, you land on the 4th term, not the 3rd.

- **Assuming $d$ must be positive:** Sequences can decrease. If $u_1 = 10$ and $u_2 = 6$, $d = -4$, not 4.

### WHERE STUDENTS LOSE MARKS

Relying on guess-and-check to find missing middle terms. It works for small numbers but collapses when the examiner uses fractional or algebraic terms.

## CONCEPT 2: SUMMATION LOGIC

### 1. Plain-English Explanation

The sum of an arithmetic sequence (an arithmetic series) follows a brilliant, simple logic: the average of the first and last terms multiplied by the number of terms. Think of pairing the lowest and highest numbers together; they all balance out to the exact same middle value. The formula $S_n = \frac{n}{2}(u_1 + u_n)$ is just "number of pairs times the value of each pair."

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to choose the correct summation formula. You have two options: the one using the last term $u_n$, and the expanded one using $d$, $S_n = \frac{n}{2}(2u_1 + (n-1)d)$. Selecting the wrong one creates unnecessary algebraic pain.

### EXAM RADAR

Questions stating "the sum of the first $n$ terms is equal to a quadratic expression" are heavily favored. Remember that $S_n$ for an arithmetic sequence is always a quadratic function where the $n^2$ coefficient relates to half the common difference.

### 2. Visual Intuition

[GRAPH REQUIRED — BAR CHART OF SEQUENCE TERMS SHOWING HOW THE FIRST AND LAST BARS STACK TO EQUAL THE SECOND AND SECOND-LAST BARS]

### 3. Worked Examples

**Worked Example 1: Basic Summation**
**Question:** Find the sum of the first 50 terms of the sequence 4, 9, 14, 19...
**Reasoning & Steps:**

1. We know $n = 50$, $u_1 = 4$, and $d = 5$. We do not know the 50th term.

2. Choose the $d$-based formula: $S_{50} = \frac{50}{2}[2(4) + (50-1)5]$.

3. Simplify: $25[8 + 49(5)]$.

4. Calculate: $25[8 + 245] = 25[253]$.

5. Result: 6325.

**Conclusion:** Selecting the formula that doesn't require calculating $u_n$ first saves a step.

**Worked Example 2: Working Backwards from the Sum**
**Question:** An arithmetic sequence has $u_1 = 10$ and $d = 2$. If $S_n = 252$, find $n$.
**Reasoning & Steps:**

1. Setup the equation: $252 = \frac{n}{2}[2(10) + (n-1)2]$.

2. Multiply by 2 to clear the fraction: $504 = n[20 + 2n - 2]$.

3. Simplify inside the bracket: $504 = n[2n + 18]$.

4. Expand: $2n^2 + 18n - 504 = 0$.

5. Divide by 2: $n^2 + 9n - 252 = 0$.

6. Factorise (or use quadratic formula): $(n-12)(n+21) = 0$.

7. $n = 12$ or $n = -21$. Since $n$ must be a positive integer, reject $-21$.

**Conclusion:** There are 12 terms. Setting up the quadratic correctly is crucial.

**Worked Example 3: The Given Sum Function**
**Question:** The sum of the first $n$ terms of a sequence is given by $S_n = 3n^2 - 2n$. Find the 5th term ($u_5$).
**Reasoning & Steps:**

1. Do not try to find $u_1$ and $d$ immediately. Use the logical relationship: the 5th term is the sum of the first 5 terms MINUS the sum of the first 4 terms.

2. $u_5 = S_5 - S_4$.

3. Calculate $S_5 = 3(5)^2 - 2(5) = 75 - 10 = 65$.

4. Calculate $S_4 = 3(4)^2 - 2(4) = 48 - 8 = 40$.

5. $u_5 = 65 - 40 = 25$.

**Conclusion:** $u_n = S_n - S_{n-1}$ is a master key for summation problems.

### 4. Exam-Style Example

**Question:** An arithmetic progression has first term $\log(x)$ and second term $\log(x^3)$. Given that the sum of the first 10 terms is $100$, find the value of $x$.
**Solution:**
First, determine the common difference $d$.
$d = u_2 - u_1 = \log(x^3) - \log(x)$.
Using log laws: $3\log(x) - \log(x) = 2\log(x)$.
So, $d = 2\log(x)$ and $u_1 = \log(x)$.
Set up the sum formula for 10 terms:
$S_{10} = \frac{10}{2}[2u_1 + 9d] = 100$.
$5[2\log(x) + 9(2\log(x))] = 100$.
Divide by 5: $2\log(x) + 18\log(x) = 20$.
$20\log(x) = 20$.
$\log(x) = 1$.
Since the base is implicitly 10: $x = 10^1 = 10$.

### 5. What Students Get Wrong

- **Expanding quadratics poorly:** Making sign errors when expanding the $S_n$ formula to solve for $n$.

- **Confusing $S_n$ and $u_n$:** Using a given sum value in the $u_n$ slot of the general term formula.

### WHERE STUDENTS LOSE MARKS

Failing to reject the negative root when solving for $n$ in a quadratic $S_n$ equation will cost the final interpretation mark.

## CHAPTER CHECK

Ensure you can instantly convert "the $p$-th term is $x$" into a linear equation, and comfortably extract terms from a summation formula.

## LOOKING AHEAD TO THE EXAM

Arithmetic structure is the baseline. The IB will frequently combine arithmetic sequences with logarithms (as seen in the exam example) to test multiple topics simultaneously.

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

# CHAPTER 7 — SERIES & SIGMA NOTATION

## OPENING

A series is simply the sum of the terms in a sequence. But writing out $u_1 + u_2 + u_3...$ is inefficient and mathematically weak. The IB demands that you communicate in the professional language of mathematics: Sigma notation ($\Sigma$). Sigma is not just a shorthand symbol; it is an operator that you can manipulate algebraically, splitting it apart or combining it to solve complex summations without ever finding the individual terms.

## CONCEPT 1: THE LANGUAGE OF SUMS

### 1. Plain-English Explanation

The symbol $\Sigma$ is the Greek letter "S" for "Sum". It acts like a "for loop" in computer programming. The number at the bottom is the starting integer ($n=1$). The number at the top is the stopping integer (e.g., $5$). The expression next to the Sigma is the rule for generating terms. You plug the starting number into the rule, get a value, then plug the next integer in, get a value, and keep going until you hit the top number. Then, you add all those values together.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to translate back and forth. Can you look at a raw list of added numbers and compress it into a $\Sigma$ expression? Can you look at a complex $\Sigma$ expression and unpack it to figure out if it represents an arithmetic or geometric series?

### EXAM RADAR

Examiners will frequently change the starting index. If a sum starts at $n=0$ and goes to $n=10$, there are actually 11 terms, not 10. Missing this "fencepost error" will ruin your use of any summation formula.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUAL DECONSTRUCTION OF SIGMA NOTATION INTO ITS FOUR PARTS: INDEX, START, STOP, AND FUNCTION]

### 3. Worked Examples

**Worked Example 1: Unpacking Sigma**
**Question:** Evaluate $\sum_{k=1}^{4} (2k + 1)$.
**Reasoning & Steps:**

1. The index variable is $k$. We start at $k=1$ and stop at $k=4$.

2. Plug in $k=1$: $2(1) + 1 = 3$.

3. Plug in $k=2$: $2(2) + 1 = 5$.

4. Plug in $k=3$: $2(3) + 1 = 7$.

5. Plug in $k=4$: $2(4) + 1 = 9$.

6. Sum the results: $3 + 5 + 7 + 9 = 24$.
**Conclusion:** Unpacking a small Sigma is often faster than using a formal arithmetic sum formula.

**Worked Example 2: Compressing a Series into Sigma**
**Question:** Write the series $5 + 10 + 20 + 40 + 80 + 160$ using Sigma notation.
**Reasoning & Steps:**

1. Identify the pattern. This is a geometric series with $u_1 = 5$ and $r = 2$.

2. The formula for the terms is $u_n = 5(2)^{n-1}$.

3. How many terms are there? Count them: there are 6 terms.

4. Set up the bounds: start at $n=1$, stop at $n=6$.

5. Combine: $\sum_{n=1}^{6} 5(2)^{n-1}$.

**Conclusion:** Finding the $n$-th term formula is the prerequisite for building the Sigma expression.

**Worked Example 3: The Fencepost Trap**
**Question:** How many terms are in the series defined by $\sum_{i=5}^{22} (3i)$?
**Reasoning & Steps:**

1. Casual thinking: $22 - 5 = 17$ terms.

2. Exam thinking: Calculate (Top - Bottom + 1).

3. $22 - 5 + 1 = 18$ terms.

**Conclusion:** Always add 1 to the difference to account for the starting term itself.

### 4. Exam-Style Example

**Question:** A series is defined by $\sum_{k=0}^{n} (4k+3)$. If the sum evaluates to 120, find the value of $n$.
**Solution:**
First, recognize the structure. Because the generating rule is linear ($4k+3$), this is an arithmetic series.
We need the first term, the common difference, and the number of terms.
Start at $k=0$: $u_1 = 4(0) + 3 = 3$.
Next term $k=1$: $u_2 = 4(1) + 3 = 7$.
The common difference $d = 4$.
How many terms? Top - Bottom + 1 = $n - 0 + 1 = n + 1$ terms.
Use the arithmetic sum formula $S_N = \frac{N}{2}[2u_1 + (N-1)d]$, replacing $N$ with $(n+1)$.
$120 = \frac{n+1}{2}[2(3) + ((n+1)-1)(4)]$
$240 = (n+1)[6 + 4n]$
Expand: $240 = 6n + 4n^2 + 6 + 4n \rightarrow 4n^2 + 10n + 6 = 240$.
Rearrange: $4n^2 + 10n - 234 = 0$.
Divide by 2: $2n^2 + 5n - 117 = 0$.
Factorise or quadratic formula: $(2n+27)(n-9) = 0$.
Since $n$ must be a positive integer, $n = 9$.

### 5. What Students Get Wrong

- **Assuming start is always 1:** Failing to notice a sum starting at $k=0$ or $k=3$ and blindly plugging the top number into a summation formula.

- **Putting the sum formula inside the Sigma:** Writing $\Sigma (\frac{n}{2}(u_1+u_n))$. Sigma *is* the sum. You put the term formula inside it, not the sum formula.

### WHERE STUDENTS LOSE MARKS

If you write down the wrong number of terms because you forgot the "+1" rule, the entire subsequent algebraic setup will be wrong, losing all method and accuracy marks.

## CONCEPT 2: ALGEBRAIC MANIPULATION OF SIGMA

### 1. Plain-English Explanation

Sigma operators obey distributive and scalar properties, just like integrals or derivatives. You can pull a constant multiplier out to the front of the Sigma. You can split a single Sigma containing two added terms into two separate Sigmas. This allows you to break down complex, hybrid series into a simple arithmetic part and a simple geometric part, solving them separately.

### WHAT THE IB IS ACTUALLY TESTING

The IB will give you an expression like $\sum (3^x + 5x)$ and expect you to realize that you cannot solve this with a single formula. You must split it into $\sum 3^x$ (geometric sum) plus $\sum 5x$ (arithmetic sum), applying the different formulas independently.

### EXAM RADAR

If you see a constant term inside a Sigma without an index variable (e.g., $\sum_{k=1}^{10} 7$), students often write "7". It is actually 7 added 10 times, so it evaluates to $70$.

### 2. Visual Intuition

[GRAPH REQUIRED — TWO DISTINCT SERIES OVERLAPPING AND THEN BEING SEPARATED INTO TWO CLEAN DISTINCT SUMMATIONS]

### 3. Worked Examples

**Worked Example 1: Splitting a Hybrid Series**
**Question:** Evaluate $\sum_{r=1}^{5} (2^r + 3r)$.
**Reasoning & Steps:**

1. Split the operator: $\sum_{r=1}^{5} 2^r + \sum_{r=1}^{5} 3r$.

2. The first part is geometric: $u_1 = 2$, $r = 2$, $n = 5$.

3. Geo sum: $S_5 = \frac{2(2^5 - 1)}{2 - 1} = \frac{2(31)}{1} = 62$.

4. The second part is arithmetic: $u_1 = 3$, $d = 3$, $n = 5$, or use the formula pulling the constant out: $3 \sum r$.

5. Arith sum: $S_5 = \frac{5}{2}[2(3) + 4(3)] = 2.5[18] = 45$.

6. Add the totals: $62 + 45 = 107$.
**Conclusion:** Never try to find a single formula for a hybrid sequence. Divide and conquer.

**Worked Example 2: The Constant Sum Trap**
**Question:** Evaluate $\sum_{k=1}^{20} (4k - 5)$.
**Reasoning & Steps:**

1. Split the operator: $\sum_{k=1}^{20} 4k - \sum_{k=1}^{20} 5$.

2. The second part is NOT 5. It is the number 5, added to itself 20 times. $5 \times 20 = 100$.

3. The first part: $4 \times \sum_{k=1}^{20} k = 4 \times \frac{20(21)}{2} = 4 \times 210 = 840$.

4. Final calculation: $840 - 100 = 740$.
**Conclusion:** Treat constant terms inside a Sigma as multiplication by the number of terms.

**Worked Example 3: Changing the Index**
**Question:** Rewrite $\sum_{k=3}^{8} (2k)$ so that the index starts at $n=1$.
**Reasoning & Steps:**

1. We want to shift the starting index down by 2 ($k \rightarrow n$ where $n = k-2$).

2. Therefore, substitute $k = n+2$ into the formula.

3. The new bounds: if $k=3$, $n=1$. If $k=8$, $n=6$.

4. The new formula: replace $k$ with $(n+2)$. $2(n+2) = 2n + 4$.

5. The rewritten sum is $\sum_{n=1}^{6} (2n + 4)$.

**Conclusion:** Index shifting is a powerful tool to force a series to align with standard formulas that assume starting at 1.

### 4. Exam-Style Example

**Question:** Given that $\sum_{k=1}^{n} u_k = 50$ and $\sum_{k=1}^{n} (2u_k - 3) = 40$, find the value of $n$.
**Solution:**
Use the linear properties of Sigma to expand the second equation.
$\sum_{k=1}^{n} (2u_k - 3) = \sum_{k=1}^{n} 2u_k - \sum_{k=1}^{n} 3$.
Pull the constant multiplier out of the first term, and apply the constant sum rule to the second:
$2 \left( \sum_{k=1}^{n} u_k \right) - (3 \times n) = 40$.
We are given that $\sum u_k = 50$. Substitute this in:
$2(50) - 3n = 40$.
$100 - 3n = 40$.
$60 = 3n$.
$n = 20$.

### 5. What Students Get Wrong

- **Multiplying Sigmas:** Thinking that $\sum (a_k \times b_k) = (\sum a_k) \times (\sum b_k)$. This is mathematically false. Sigma only distributes over addition and subtraction.

- **Ignoring the index variable:** If the sum is $\sum_{k=1}^{5} 3n$, the variable is $k$, not $n$. The $3n$ acts as a constant relative to $k$, evaluating to $5(3n) = 15n$.

### WHERE STUDENTS LOSE MARKS

Attempting to evaluate a Sigma algebraically without first checking if the rule represents an arithmetic or geometric sequence.

## CHAPTER CHECK

Ensure you can look at a Sigma expression, instantly categorize it as arithmetic, geometric, hybrid, or constant, and apply the appropriate separation rules.

## LOOKING AHEAD TO THE EXAM

Sigma notation is heavily utilized in the Binomial Theorem and Maclaurin Series (Calculus option). It is a core language requirement for the rest of HL.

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

# CHAPTER 9 — FINANCIAL MATHEMATICS

## OPENING

Financial mathematics is not a separate topic; it is the direct, real-world application of geometric sequences. The IB uses finance to test if you can handle messy, non-integer exponents and complex compounding periods under pressure. There are no clean numbers here. This chapter requires absolute calculator fluency and zero premature rounding.

## CONCEPT 1: COMPOUNDING SYSTEMS

### 1. Plain-English Explanation

Compound interest is just a geometric sequence. The principal (starting amount) is your $u_1$. The interest rate generates your common ratio $r$. If interest is 5%, your multiplier is $1.05$. The formula $FV = PV(1 + \frac{r}{100k})^{kn}$ looks intimidating, but it is just $u_n = u_1(r)^n$. The only complication is "k"—the compounding periods. If a bank pays 12% annually but compounds monthly, you don't get 12% a month. You get 1% applied 12 times a year.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to adjust the ratio ($r$) and the time exponent ($n$) simultaneously based on the compounding frequency. They will test your ability to use the TVM (Time Value of Money) solver on your GDC versus setting up the algebraic equation explicitly.

### EXAM RADAR

If the question says "interest is compounded quarterly", $k=4$. The rate must be divided by 4, and the years must be multiplied by 4. Forgetting either step ruins the calculation.

### 2. Visual Intuition

[GRAPH REQUIRED — COMPARISON CURVES SHOWING SIMPLE INTEREST (LINEAR) VS COMPOUND INTEREST (EXPONENTIAL) OVER TIME]

### 3. Worked Examples

**Worked Example 1: Basic Compounding Setup**
**Question:** \$5000 is invested at a nominal annual rate of 6%, compounded monthly. Find the value after 4 years.
**Reasoning & Steps:**

1. Identify the variables: $PV = 5000$, $r = 6$, $k = 12$ (monthly), $n = 4$ (years).

2. The interest applied per month is $6\% / 12 = 0.5\%$. The multiplier is $1.005$.

3. The total number of payments is $12 \times 4 = 48$ months.

4. Set up the equation: $FV = 5000(1 + \frac{6}{100 \times 12})^{12 \times 4}$.

5. $FV = 5000(1.005)^{48}$.

6. Calculate: $5000 \times 1.270489... = 6352.45$.
**Conclusion:** Always calculate the adjusted rate and total periods before touching the formula.

**Worked Example 2: Solving for Time (Using Logs)**
**Question:** How long will it take for an investment of €2000 to double if it is invested at 4% compounded quarterly?
**Reasoning & Steps:**

1. Double the investment means $FV = 4000$.

2. $k = 4$, $r = 4$, $PV = 2000$.

3. $4000 = 2000(1 + \frac{4}{400})^{4n}$.

4. Divide by 2000: $2 = (1.01)^{4n}$.

5. Take logs: $\ln(2) = 4n \ln(1.01)$.

6. Solve for $n$: $n = \frac{\ln(2)}{4\ln(1.01)} \approx 17.41$ years.
**Conclusion:** You must use logarithms (or the GDC solver) when the unknown is the exponent.

**Worked Example 3: Continuous Compounding**
**Question:** Calculate the value of \$1000 invested at 5% compounded continuously for 3 years.
**Reasoning & Steps:**

1. "Continuous" is a mathematical limit. As $k \rightarrow \infty$, the formula simplifies to $FV = P e^{rt}$ using Euler's number $e$.

2. The rate $r$ must be a decimal: $0.05$. Time $t = 3$.

3. $FV = 1000 \times e^{(0.05 \times 3)}$.

4. $FV = 1000 \times e^{0.15}$.

5. Calculate: $1161.83$.

**Conclusion:** The word "continuous" instantly replaces the standard compound formula with the $P e^{rt}$ formula.

### 4. Exam-Style Example

**Question:** Bank A offers 6.2% interest compounded annually. Bank B offers 6.0% compounded monthly. Which bank offers a better return, and what is the effective annual rate of Bank B?
**Solution:**
To compare, calculate the "effective annual rate" (the actual percentage growth after 1 year).
Bank A effective rate: It compounds once, so it is exactly 6.2%.
Bank B effective rate: Calculate the growth of $1 over 1 year.
$FV = 1 \times (1 + \frac{6}{1200})^{12} = (1.005)^{12} \approx 1.06167$.
This means 1 dollar grew by $0.06167$.
The effective rate is $6.167\%$.
Because $6.2\% > 6.167\%$, Bank A offers the better return despite the lower compounding frequency.

### 5. What Students Get Wrong

- **Writing currency to 3 s.f.:** IB convention requires all financial answers to be given to exactly 2 decimal places (cents), even if the general rule is 3 s.f.

- **Putting decimals into the TVM solver:** If the TVM solver asks for $I\%$, you type `5`, not `0.05`. If you use the algebraic formula, you use $5/100$ or $0.05$. Mixing these up destroys the answer.

### WHERE STUDENTS LOSE MARKS

Not explicitly writing down the equation or the TVM solver inputs. If you only write the final answer and hit a wrong button on the calculator, you get 0 marks. If you write $N=48, I=6, PV=5000, PMT=0$, and then the wrong answer, you get method marks.

## CONCEPT 2: AMORTISATION AND ANNUITIES

### 1. Plain-English Explanation

Amortisation is paying off a loan with regular payments. An annuity is a retirement account where you make regular deposits. These are no longer simple geometric sequences; they are geometric *series*. Every time you make a payment, it starts its own individual compound interest timeline. The total value is the sum of all these separate timelines. The math is brutal by hand, which is why the IB expects you to use the TVM solver for these questions.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your conceptual modeling of cash flow. Are you gaining money or losing money? They test if you know when a value should be positive or negative in the calculator, and whether the payment occurs at the beginning or end of the period.

### EXAM RADAR

If a question involves "monthly payments of $200", you are dealing with an annuity/loan, not simple compound interest. The `PMT` (Payment) function on the GDC must be used.

### 2. Visual Intuition

[GRAPH REQUIRED — STAIRCASE GRAPH SHOWING DEPOSIT ADDITIONS OFFSET BY COMPOUNDING CURVES]

### 3. Worked Examples

**Worked Example 1: Loan Repayment Setup (TVM)**
**Question:** You borrow €15,000 at 8% compounded monthly. You pay it off over 5 years. What is your monthly payment?
**Reasoning & Steps:**

1. Open TVM Solver on GDC.

2. $N = 5 \times 12 = 60$ total payments.

3. $I\% = 8$ (do not divide by 12, the calculator does it).

4. $PV = +15000$ (You received this cash, so it is positive).

5. $FV = 0$ (The goal is to pay off the loan).

6. $P/Y = 12, C/Y = 12$ (Payments and compounding are monthly).

7. Solve for $PMT$.

8. $PMT = -304.145...$
**Conclusion:** The monthly payment is €304.15. The negative sign means cash is leaving your pocket.

**Worked Example 2: Future Value of Annuity**
**Question:** You deposit $100 at the end of every month into an account paying 5% compounded monthly. How much is there after 10 years?
**Reasoning & Steps:**

1. Open TVM.

2. $N = 10 \times 12 = 120$.

3. $I\% = 5$.

4. $PV = 0$ (You start with nothing).

5. $PMT = -100$ (You are putting cash away, so it is negative).

6. $P/Y = 12, C/Y = 12$.

7. Solve for $FV$.

8. $FV = 15528.227...$
**Conclusion:** The account holds $15,528.23.

**Worked Example 3: Total Interest Paid**
**Question:** Using the loan from Example 1, how much total interest was paid to the bank over the 5 years?
**Reasoning & Steps:**

1. This is a logic question, not a TVM solver button.

2. Total money paid out = Monthly payment $\times$ number of payments.

3. $304.15 \times 60 = 18249.00$.

4. Total interest = Total money paid - Original loan amount.

5. $18249 - 15000 = 3249$.

**Conclusion:** The total interest paid was €3249.

### 4. Exam-Style Example

**Question:** A couple takes out a $400,000 mortgage at 4.5% compounded monthly for 25 years. They make monthly payments. After exactly 10 years, they inherit money and want to pay off the remaining balance in a single lump sum. How much do they owe?
**Solution:**
Part 1: Find the regular monthly payment.
TVM: $N=300$, $I=4.5$, $PV=400000$, $FV=0$, $P/Y=12$.
Solve $PMT = -2223.33$.
Part 2: Find the balance after 10 years (120 payments).
Do NOT calculate $2223.33 \times 120$ and subtract from 400,000. That ignores interest.
Use the TVM solver to find the Future Value ($FV$) at year 10.
Keep everything the same: $I=4.5$, $PV=400000$, $PMT=-2223.33$, $P/Y=12$.
Change $N$ to 120 (the point in time we are checking).
Solve $FV$.
$FV \approx -294,625.34$.
This means they still owe exactly $294,625.34.

### 5. What Students Get Wrong

- **Sign errors in TVM:** Making both $PV$ and $PMT$ positive. The calculator will think you took out a loan AND the bank is giving you a monthly allowance, resulting in a wildly incorrect Future Value.

- **Manual algebra errors:** Trying to solve an annuity problem using the geometric series formula by hand under time pressure. It is allowed, but it is highly prone to error. Use the GDC.

### WHERE STUDENTS LOSE MARKS

Not writing down the TVM inputs. If you do not explicitly state $N=..., I=..., PV=..., PMT=...$ on your paper, the examiner cannot award any method marks if your final answer is wrong.

## CHAPTER CHECK

Ensure you can map the flow of cash (positive in, negative out) perfectly into your GDC's TVM solver and extract the correct exact value to 2 decimal places.

## LOOKING AHEAD TO THE EXAM

This topic often forms the final 7-8 mark question in Paper 2 Section A. It guarantees that you must understand how to document GDC usage formally.

# CHAPTER 10 — DEDUCTIVE PROOF

## OPENING

Proof is the ultimate act of algebraic control. In the IB HL course, you are no longer just finding the answer; you are building an irrefutable argument that the answer must be true for all possible cases. A proof is not a calculation. It is an essay written in the language of algebra. If your logic jumps, if you assume what you are trying to prove, or if you use an example instead of a variable, the proof collapses and you score zero.

## CONCEPT 1: LOGICAL IMPLICATION

### 1. Plain-English Explanation

Direct proof relies on the concept of logical implication ($A \Rightarrow B$). You start with a known axiom or a given definition (A). You apply a legally valid algebraic operation. This leads inevitably to the next statement, and the next, until you arrive at the required conclusion (B). You never start with the conclusion and work backward. You must define your variables explicitly (e.g., "Let $n = 2k$ where $k \in \mathbb{Z}$" for an even number).

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your algebraic stamina and your ability to formalize definitions. If they ask you to prove something about odd numbers, they are testing if you know that an odd number MUST be written as $2k+1$ or $2k-1$.

### EXAM RADAR

If the question says "prove that...", you cannot plug in $x = 3$ and $y = 5$. Showing that it works for specific numbers is called verification, not proof. Verification earns exactly zero marks in a proof question.

### 2. Visual Intuition

[GRAPH REQUIRED — FLOWCHART SHOWING A CHAIN OF DOMINOES FALLING FROM AXIOM TO CONCLUSION]

### 3. Worked Examples

**Worked Example 1: Even and Odd Definitions**
**Question:** Prove that the square of any odd integer is always odd.
**Reasoning & Steps:**

1. Do not test $3^2 = 9$. We need variables.

2. Let $n$ be an odd integer. By definition, $n = 2k + 1$, where $k \in \mathbb{Z}$.

3. We need to analyze the square: $n^2$.

4. Substitute the definition: $n^2 = (2k + 1)^2$.

5. Expand: $n^2 = 4k^2 + 4k + 1$.

6. To prove it is odd, it must fit the form $2(\text{integer}) + 1$.

7. Factor out a 2 from the first two terms: $n^2 = 2(2k^2 + 2k) + 1$.

8. Let $m = 2k^2 + 2k$. Since $k$ is an integer, $m$ is an integer.

9. $n^2 = 2m + 1$.

**Conclusion:** Since $n^2$ fits the exact definition of an odd number, the statement is proven.

**Worked Example 2: Algebraic Identities**
**Question:** Prove the identity $(a^2 + b^2)^2 - (a^2 - b^2)^2 = 4a^2b^2$.
**Reasoning & Steps:**

1. Start with the left-hand side (LHS) because it is more complex. Never move terms across the equals sign in a proof.

2. LHS $= (a^2 + b^2)^2 - (a^2 - b^2)^2$.

3. Expand both brackets carefully: $(a^4 + 2a^2b^2 + b^4) - (a^4 - 2a^2b^2 + b^4)$.

4. Distribute the negative: $a^4 + 2a^2b^2 + b^4 - a^4 + 2a^2b^2 - b^4$.

5. Cancel like terms: $a^4$ and $b^4$ cancel out.

6. Combine remaining terms: $2a^2b^2 + 2a^2b^2 = 4a^2b^2$.

7. This exactly equals the right-hand side (RHS).

**Conclusion:** LHS = RHS, therefore the identity is proven.

**Worked Example 3: Divisibility Proofs**
**Question:** Prove that the sum of any three consecutive integers is divisible by 3.
**Reasoning & Steps:**

1. Define three consecutive integers. Let them be $n$, $n+1$, and $n+2$, where $n \in \mathbb{Z}$.

2. (Elite alternative: let them be $n-1$, $n$, $n+1$).

3. Sum them: $n + (n+1) + (n+2)$.

4. Simplify: $3n + 3$.

5. Factor: $3(n + 1)$.

6. Because $n$ is an integer, $(n+1)$ is an integer. Let $m = n+1$.

7. The sum is $3m$, which is the exact definition of a multiple of 3.

**Conclusion:** The sum is always divisible by 3.

### 4. Exam-Style Example

**Question:** Prove that if $x$ and $y$ are positive real numbers such that $x \neq y$, then $\frac{x}{y} + \frac{y}{x} > 2$.
**Solution:**
Because we are proving an inequality greater than zero (if we move the 2 over), we start with a known axiom: the square of any non-zero real number is strictly positive.
Since $x \neq y$, we know $x - y \neq 0$.
Axiom: $(x - y)^2 > 0$.
Expand: $x^2 - 2xy + y^2 > 0$.
Add $2xy$ to both sides: $x^2 + y^2 > 2xy$.
Because $x$ and $y$ are positive real numbers, $xy$ is positive. We can divide by $xy$ without flipping the inequality.
Divide all terms by $xy$: $\frac{x^2}{xy} + \frac{y^2}{xy} > \frac{2xy}{xy}$.
Simplify the fractions: $\frac{x}{y} + \frac{y}{x} > 2$.
The proof is complete.

### 5. What Students Get Wrong

- **Assuming the conclusion:** Starting the proof by writing down the equation you are trying to prove, and rearranging it until it says $0 = 0$. You get zero marks for this.

- **Working on both sides simultaneously:** You must choose one side (usually LHS), manipulate it, and show it transforms into the RHS.

### WHERE STUDENTS LOSE MARKS

Not explicitly stating the domain of variables. If you define an even number as $2k$ but fail to write $k \in \mathbb{Z}$, you lose the crucial rigor mark.

## CONCEPT 2: DIRECT AND CONTRADICTION PROOFS

### 1. Plain-English Explanation

Direct proof builds an argument forward. Proof by contradiction builds an argument backward. You assume the exact opposite of what you want to prove. You then follow the logical, algebraic rules perfectly. Eventually, you will hit a mathematical impossibility (like $1 = 0$ or an even number equaling an odd number). Because your math was perfect, the original assumption must have been fundamentally flawed. Therefore, the original statement is true.

### WHAT THE IB IS ACTUALLY TESTING

The IB will test if you can set up the contradiction assumption correctly. The most classic IB question is proving $\sqrt{2}$ is irrational. You must assume it IS rational, which means it can be written as a fully simplified fraction.

### EXAM RADAR

If a question asks you to prove something "is not" or "does not exist" or "is irrational", Proof by Contradiction is almost always the intended method.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUALIZATION OF A LOGICAL PATH HITTING A BRICK WALL (CONTRADICTION), FORCING A REVERSAL TO THE ALTERNATE PATH]

### 3. Worked Examples

**Worked Example 1: The Classic Rationality Contradiction**
**Question:** Prove by contradiction that $\sqrt{2}$ is irrational.
**Reasoning & Steps:**

1. Assume the opposite: Assume $\sqrt{2}$ IS rational.

2. This means $\sqrt{2} = \frac{p}{q}$, where $p, q \in \mathbb{Z}$, $q \neq 0$, and the fraction is fully simplified (they share no common factors).

3. Square both sides: $2 = \frac{p^2}{q^2}$.

4. Rearrange: $p^2 = 2q^2$.

5. This means $p^2$ is an even number. Therefore, $p$ must be even. Let $p = 2k$.

6. Substitute back: $(2k)^2 = 2q^2 \rightarrow 4k^2 = 2q^2 \rightarrow 2k^2 = q^2$.

7. This means $q^2$ is an even number. Therefore, $q$ must be even.

8. The Contradiction: If both $p$ and $q$ are even, they share a common factor of 2. But we defined $\frac{p}{q}$ as fully simplified.
**Conclusion:** The assumption caused an impossible paradox. Therefore, $\sqrt{2}$ must be irrational.

**Worked Example 2: Non-Existence Contradiction**
**Question:** Prove by contradiction that there are no positive integers $x$ and $y$ such that $x^2 - y^2 = 1$.
**Reasoning & Steps:**

1. Assume the opposite: Assume there DO exist positive integers $x, y$ such that $x^2 - y^2 = 1$.

2. Factorise the left side: $(x-y)(x+y) = 1$.

3. Since $x, y \in \mathbb{Z}^+$, $(x-y)$ and $(x+y)$ must be integers.

4. The only integer factors of 1 are $(1 \times 1)$ or $(-1 \times -1)$.

5. Since $x, y$ are positive, $(x+y)$ must be positive, so $(x+y) = 1$ and $(x-y) = 1$.

6. Add the equations: $2x = 2 \rightarrow x = 1$.

7. Substitute $x=1$: $1+y = 1 \rightarrow y = 0$.

8. The Contradiction: We assumed $y$ is a positive integer ($\mathbb{Z}^+$), but we found $y = 0$.
**Conclusion:** The assumption fails. There are no such positive integers.

**Worked Example 3: Direct Proof of Roots**
**Question:** Prove that the quadratic equation $x^2 + (k+1)x + k = 0$ has real roots for all real values of $k$.
**Reasoning & Steps:**

1. This is a direct proof regarding the discriminant.

2. For real roots, we must prove $\Delta \geq 0$.

3. Set up $\Delta = b^2 - 4ac$. Here, $a=1, b=(k+1), c=k$.

4. $\Delta = (k+1)^2 - 4(1)(k)$.

5. Expand: $\Delta = k^2 + 2k + 1 - 4k$.

6. Simplify: $\Delta = k^2 - 2k + 1$.

7. Factorise: $\Delta = (k - 1)^2$.

8. Axiom: The square of any real number is always greater than or equal to zero.
**Conclusion:** Since $\Delta = (k-1)^2 \geq 0$ for all real $k$, the equation always has real roots.

### 4. Exam-Style Example

**Question:** Prove by contradiction that the sum of a rational number and an irrational number is always irrational.
**Solution:**
Let $r$ be a rational number, $i$ be an irrational number, and $s$ be their sum ($s = r + i$).
Assume the opposite: Assume the sum $s$ IS rational.
By definition, $r$ can be written as $\frac{a}{b}$ ($a,b \in \mathbb{Z}, b \neq 0$).
By our assumption, $s$ can be written as $\frac{c}{d}$ ($c,d \in \mathbb{Z}, d \neq 0$).
Substitute into the equation: $\frac{c}{d} = \frac{a}{b} + i$.
Isolate the irrational number $i$:
$i = \frac{c}{d} - \frac{a}{b}$.
Find a common denominator: $i = \frac{cb - ad}{db}$.
Since $a,b,c,d$ are integers, $(cb - ad)$ is an integer, and $db$ is a non-zero integer.
Therefore, $i$ is expressed as a ratio of two integers.
This means $i$ is rational.
Contradiction! We defined $i$ as irrational.
Because our assumption led to a contradiction, the original statement holds: the sum is irrational.

### 5. What Students Get Wrong

- **Weak contradiction setups:** Failing to clearly define what the opposite state actually means mathematically before starting the algebra.

- **Forgetting the final sentence:** Stopping the proof as soon as the algebra hits the wall. You must write "This is a contradiction, therefore [original statement] is true" to secure the final mark.

### WHERE STUDENTS LOSE MARKS

Leaving out definitions like $a,b \in \mathbb{Z}$. If the variables in your contradiction proof are not locked down to specific number sets, the logic is invalid.

## CHAPTER CHECK

Ensure you can structure a proof logically, never starting with the conclusion, and execute a flawless proof by contradiction for rationality and integer domains.

## LOOKING AHEAD TO THE EXAM

Deductive proof sets the stage for Mathematical Induction (the next chapter), which is arguably the most formal, structured, and rigid proof technique in the entire syllabus.

# CHAPTER 11 — MATHEMATICAL INDUCTION

## OPENING

Mathematical Induction is the heavy artillery of IB Math HL. It is a highly formalised, recursive proof system used to prove that a statement is true for an infinite number of integers. It is not about discovering truth; it is about proving a structure. The IB examiners treat Induction questions like a strict legal contract. If you miss a single mandatory phrase or drop a step in the logic, they will withhold the marks, even if your algebra is perfect.

## CONCEPT 1: THE DOMINO EFFECT

### 1. Plain-English Explanation

Imagine an infinitely long line of dominoes. To prove that every single domino will fall, you only need to prove two things:

1. The first domino falls (The Base Case).

2. IF any particular domino falls, it is guaranteed to knock over the next one (The Inductive Step).
If you prove both, the logic chains infinitely. The first knocks over the second, the second knocks over the third, forever. In math, you prove it works for $n=1$. Then you ASSUME it works for $n=k$. Finally, you use that assumption to prove it MUST work for $n=k+1$.

### WHAT THE IB IS ACTUALLY TESTING

The IB is testing your ability to forcefully inject the $n=k$ assumption into the algebra of the $n=k+1$ step. If you manipulate the $k+1$ algebra but never actually use the $k$ assumption, your proof is completely invalid and you will lose at least 4 marks.

### EXAM RADAR

Induction questions are almost always 7-9 marks. They are free marks if you memorize the structural template. The algebra in the middle is the only variable part.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUAL OF INFINITE DOMINOES FALLING TO REPRESENT THE INDUCTION CHAIN REACTION]

### 3. Worked Examples

**Worked Example 1: The Base Case and Assumption Setup**
**Question:** Set up the induction proof to show that $\sum_{i=1}^{n} (2i-1) = n^2$ for $n \in \mathbb{Z}^+$.
**Reasoning & Steps:**

1. Let $P(n)$ be the proposition that $\sum_{i=1}^{n} (2i-1) = n^2$.

2. Step 1: Base Case ($n=1$).

3. LHS: $\sum_{i=1}^{1} (2i-1) = 2(1) - 1 = 1$.

4. RHS: $1^2 = 1$.

5. LHS = RHS, therefore $P(1)$ is true.

6. Step 2: Inductive Hypothesis.

7. "Assume $P(k)$ is true for some $k \in \mathbb{Z}^+$."

8. Write out the assumption explicitly: Assume $\sum_{i=1}^{k} (2i-1) = k^2$.
**Conclusion:** The setup must be written exactly like this. Missing the "for some $k$" will cost you a mark.

**Worked Example 2: The $k+1$ Step (Summation)**
**Question:** Complete the proof from Example 1.
**Reasoning & Steps:**

1. Step 3: Prove $P(k+1)$ is true. We need to show $\sum_{i=1}^{k+1} (2i-1) = (k+1)^2$.

2. Start with the LHS of $P(k+1)$: $\sum_{i=1}^{k+1} (2i-1)$.

3. Split the sum into the $k$-sum plus the $(k+1)$-th term:

   $= \sum_{i=1}^{k} (2i-1) + [2(k+1) - 1]$.

4. **THE CRITICAL INJECTION**: Substitute the assumption from Step 2 into the $k$-sum.

   $= k^2 + [2(k+1) - 1]$.

5. Now, use algebra to reach the target RHS.

   $= k^2 + 2k + 2 - 1$.
   $= k^2 + 2k + 1$.

6. Factorise: $= (k+1)^2$.

7. This matches the target RHS.
**Conclusion:** The proof is algebraically complete. The injection step is the most important line of the math.

**Worked Example 3: The Mandatory Final Statement**
**Question:** Write the concluding sentence for the induction proof.
**Reasoning & Steps:**

1. You cannot just stop at $= (k+1)^2$.

2. You must legally bind the logic.

3. Write: "Since $P(1)$ is true, and if $P(k)$ is true then $P(k+1)$ is true, by the principle of mathematical induction, $P(n)$ is true for all $n \in \mathbb{Z}^+$."

**Conclusion:** Memorize this sentence perfectly. It is the final mark on every induction question.

### 4. Exam-Style Example

**Question:** Prove by mathematical induction that for all $n \in \mathbb{Z}^+$, $\frac{d^n}{dx^n} (e^{3x}) = 3^n e^{3x}$.
**Solution:**
Let $P(n)$ be the proposition.
**Base case ($n=1$):**
LHS = $\frac{d}{dx} (e^{3x}) = 3e^{3x}$ (using chain rule).
RHS = $3^1 e^{3x} = 3e^{3x}$.
LHS = RHS, $P(1)$ is true.
**Assumption:**
Assume $P(k)$ is true for some $k \in \mathbb{Z}^+$.
Assume $\frac{d^k}{dx^k} (e^{3x}) = 3^k e^{3x}$.
**Inductive Step ($n=k+1$):**
We want to prove $\frac{d^{k+1}}{dx^{k+1}} (e^{3x}) = 3^{k+1} e^{3x}$.
LHS = $\frac{d^{k+1}}{dx^{k+1}} (e^{3x})$.
By definition of derivatives, the $(k+1)$-th derivative is the derivative of the $k$-th derivative:
$= \frac{d}{dx} \left( \frac{d^k}{dx^k} (e^{3x}) \right)$.
Inject the assumption:
$= \frac{d}{dx} \left( 3^k e^{3x} \right)$.
Since $3^k$ is a constant, pull it out:
$= 3^k \cdot \frac{d}{dx} (e^{3x})$.
$= 3^k \cdot (3e^{3x})$.
$= 3^{k+1} e^{3x}$.
This equals RHS.
**Conclusion:**
Since $P(1)$ is true, and $P(k) \Rightarrow P(k+1)$, by mathematical induction $P(n)$ is true for all $n \in \mathbb{Z}^+$.

### 5. What Students Get Wrong

- **Failing to use the assumption:** Doing 10 lines of complex algebra but never substituting the $P(k)$ equation into the $P(k+1)$ equation. This is fatal.

- **Working on both sides of $P(k+1)$:** Do not write LHS = RHS at the start of the $k+1$ step. Start with LHS, manipulate it, and show it transforms into RHS.

### WHERE STUDENTS LOSE MARKS

Skipping the final sentence or getting the phrasing wrong. Writing "It is true for $n=k+1$ so it is true for all $n$" will lose the communication mark.

## CONCEPT 2: INDUCTION TRAPS AND DIVISIBILITY

### 1. Plain-English Explanation

While summation induction is the most common, the IB will test induction on divisibility to ensure you truly understand the logic. Proving $f(n)$ is divisible by 5 means proving $f(n) = 5M$ for some integer $M$. The algebraic trick here is isolating the $P(k)$ assumption so you can substitute it cleanly into the $P(k+1)$ expression.

### WHAT THE IB IS ACTUALLY TESTING

The examiner is testing your ability to factor out a constant to reveal the structure of the assumption hidden inside the $k+1$ step. This requires high-level exponent and factorization control.

### EXAM RADAR

Divisibility induction heavily relies on exponent laws. If you cannot instantly convert $4^{k+1}$ into $4 \cdot 4^k$, you will not be able to complete the injection step.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUAL OF FACTORING A LARGE BLOCK INTO SMALLER MULTIPLES SHOWING DIVISIBILITY STRUCTURE]

### 3. Worked Examples

**Worked Example 1: Defining Divisibility**
**Question:** Define the assumption $P(k)$ for the proposition "$7^n - 2^n$ is divisible by 5."
**Reasoning & Steps:**

1. "Divisible by 5" means it equals 5 times some integer.

2. Assume $P(k)$ is true: $7^k - 2^k$ is divisible by 5.

3. Write this algebraically: $7^k - 2^k = 5M$, where $M \in \mathbb{Z}$.

4. Rearrange to isolate the dominant term: $7^k = 5M + 2^k$.
**Conclusion:** Rearranging the assumption makes the injection step significantly easier later.

**Worked Example 2: The Exponent Split**
**Question:** In the $P(k+1)$ step of the above proof, simplify $7^{k+1} - 2^{k+1}$ to prepare for injection.
**Reasoning & Steps:**

1. Start with the LHS of $P(k+1)$: $7^{k+1} - 2^{k+1}$.

2. Split the exponents using index laws: $7 \cdot 7^k - 2 \cdot 2^k$.

3. This step is mandatory. You cannot substitute into $7^{k+1}$ directly.

**Conclusion:** The split exposes the $7^k$ term, ready for the assumption injection.

**Worked Example 3: The Injection and Factorisation**
**Question:** Complete the $P(k+1)$ step.
**Reasoning & Steps:**

1. We have $7 \cdot 7^k - 2 \cdot 2^k$.

2. Inject the assumption ($7^k = 5M + 2^k$):
   $= 7(5M + 2^k) - 2 \cdot 2^k$.

3. Expand:

   $= 35M + 7 \cdot 2^k - 2 \cdot 2^k$.

4. Combine the like terms ($7$ 'things' minus $2$ 'things'):

   $= 35M + 5 \cdot 2^k$.

5. We need to prove this is divisible by 5. Factor out a 5:

   $= 5(7M + 2^k)$.

6. Since $M$ and $k$ are integers, $(7M + 2^k)$ is an integer. Let it be $A$.

   $= 5A$.
**Conclusion:** The expression is a multiple of 5, so $P(k+1)$ is true.

### 4. Exam-Style Example

**Question:** Prove by mathematical induction that $n^3 + 2n$ is divisible by 3 for all $n \in \mathbb{Z}^+$.
**Solution:**
**Base Case ($n=1$):**
$1^3 + 2(1) = 3$.
$3 = 3(1)$. Since 1 is an integer, it is divisible by 3. $P(1)$ is true.
**Assumption:**
Assume $P(k)$ is true.
$k^3 + 2k = 3M$ for some integer $M$.
Isolate $k^3$: $k^3 = 3M - 2k$.
**Inductive Step ($n=k+1$):**
Examine $(k+1)^3 + 2(k+1)$.
Expand the cubic (using binomial theorem or manual expansion):
$= k^3 + 3k^2 + 3k + 1 + 2k + 2$.
Rearrange to group the $k^3$ at the front:
$= k^3 + 3k^2 + 5k + 3$.
Inject the assumption ($k^3 = 3M - 2k$):
$= (3M - 2k) + 3k^2 + 5k + 3$.
Simplify:
$= 3M + 3k^2 + 3k + 3$.
Factor out 3:
$= 3(M + k^2 + k + 1)$.
Since $M$ and $k$ are integers, $(M + k^2 + k + 1)$ is an integer.
The expression is a multiple of 3.
**Conclusion:**
Since $P(1)$ is true, and $P(k) \Rightarrow P(k+1)$, by mathematical induction $P(n)$ is true for all $n \in \mathbb{Z}^+$.

### 5. What Students Get Wrong

- **Failing to define $M$:** Writing $7^k - 2^k = 5M$ but not stating $M \in \mathbb{Z}$. If $M$ is $1.2$, the divisibility proof is meaningless.

- **Algebraic combination errors:** When expanding $7(5M + 2^k)$, students incorrectly write $35M + 14^k$. The 7 does not multiply the base of the exponent. It is $7 \times 2^k$.

### WHERE STUDENTS LOSE MARKS

Not isolating a term in the assumption before substituting. Trying to inject a whole equation into an expression creates a tangled algebraic mess that usually leads to a dead end under exam time pressure.

## CHAPTER CHECK

Ensure you have the 4-step induction template entirely memorised, and can fluently execute the exponent split required for divisibility proofs.

## LOOKING AHEAD TO THE EXAM

Induction is a guaranteed, standalone high-mark question. Once mastered, it is the most reliable source of points in the Paper 1 exam.

# CHAPTER 12 — SYSTEMS OF EQUATIONS

## OPENING

A single equation gives you a value. A system of equations gives you an intersection. In the IB HL course, solving linear simultaneous equations is assumed knowledge. You will be tested on complex intersections: lines hitting parabolas, curves intersecting circles, and massive 3-variable systems requiring matrix logic. The focus is on choosing the most efficient method of substitution or elimination to avoid algebraic collapse.

## CONCEPT 1: LINEAR AND NON-LINEAR INTERSECTIONS

### 1. Plain-English Explanation

When you solve a system of two equations, you are finding the exact coordinates $(x,y)$ where the two graphs collide. If both are linear, they hit once (or are parallel). If one is quadratic (like a circle or parabola), they can hit twice, once (tangent), or never. The universal method is substitution: isolate a variable in the simpler linear equation, and force it into the non-linear equation, turning a 2-variable problem into a 1-variable quadratic.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your algebraic control. They will deliberately give you systems that result in horrible fractions if you substitute the wrong variable. You must scan the system and choose the path of least resistance.

### EXAM RADAR

If the question asks you to "find the points of intersection" between a line and a curve, and you end up with a quadratic equation that doesn't factorise easily, you must immediately use the quadratic formula. Do not waste 5 minutes trying to find magic factors.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUAL OF A LINE INTERSECTING A CIRCLE AT TWO DISTINCT POINTS]

### 3. Worked Examples

**Worked Example 1: Choosing the Right Substitution**
**Question:** Solve the system: $x + 2y = 5$ and $x^2 + y^2 = 10$.
**Reasoning & Steps:**

1. Casual thinking: Isolate $y$ in the linear equation ($y = \frac{5-x}{2}$) and square a fraction.

2. Exam thinking: Isolate $x$ to avoid fractions entirely: $x = 5 - 2y$.

3. Substitute $x$ into the circle equation: $(5 - 2y)^2 + y^2 = 10$.

4. Expand carefully: $25 - 20y + 4y^2 + y^2 = 10$.

5. Simplify to standard quadratic form: $5y^2 - 20y + 15 = 0$.

6. Divide by 5: $y^2 - 4y + 3 = 0$.

7. Factorise: $(y-1)(y-3) = 0$, so $y=1$ or $y=3$.

8. Find $x$: If $y=1, x=5-2(1)=3$. If $y=3, x=5-2(3)=-1$.
**Conclusion:** The intersection points are $(3, 1)$ and $(-1, 3)$. Avoiding fractions prevented errors.

**Worked Example 2: The Tangent Condition (One Solution)**
**Question:** Find the value of $k$ such that the line $y = 2x + k$ is a tangent to the parabola $y = x^2 - 4x + 5$.
**Reasoning & Steps:**

1. Set the equations equal to find intersections: $2x + k = x^2 - 4x + 5$.

2. Rearrange to a single quadratic: $x^2 - 6x + (5 - k) = 0$.

3. A tangent means there is exactly ONE intersection point.

4. Therefore, the discriminant ($\Delta$) must equal zero.

5. $\Delta = (-6)^2 - 4(1)(5 - k) = 0$.

6. $36 - 20 + 4k = 0$.

7. $16 + 4k = 0 \rightarrow 4k = -16 \rightarrow k = -4$.

**Conclusion:** The discriminant is the ultimate tool for determining the number of intersections without actually solving the system.

**Worked Example 3: Hidden Quadratics in Systems**
**Question:** Solve: $xy = 12$ and $x - y = 4$.
**Reasoning & Steps:**

1. Isolate $x$: $x = y + 4$.

2. Substitute into the hyperbolic equation: $(y + 4)y = 12$.

3. Expand: $y^2 + 4y = 12$.

4. Rearrange: $y^2 + 4y - 12 = 0$.

5. Factorise: $(y + 6)(y - 2) = 0$.

6. Solutions: $y = -6, y = 2$.

7. Corresponding $x$: If $y=-6, x=-2$. If $y=2, x=6$.

**Conclusion:** Non-linear does not just mean squared terms; multiplied variables require the exact same substitution logic.

### 4. Exam-Style Example

**Question:** Solve the simultaneous equations: $3^x \cdot 9^y = 27$ and $\log_2(x) + \log_2(y) = 3$.
**Solution:**
This system tests logarithm and exponent laws before you can even start solving.
First, simplify the exponential equation using base 3.
$3^x \cdot (3^2)^y = 3^3$.
$3^{x + 2y} = 3^3$.
Equating the exponents: $x + 2y = 3$. (Equation 1)
Second, simplify the logarithmic equation.
$\log_2(xy) = 3$.
Convert to exponential form: $xy = 2^3 = 8$. (Equation 2)
Now solve the linear/non-linear system: $x + 2y = 3$ and $xy = 8$.
From Eq 1, $x = 3 - 2y$.
Substitute into Eq 2: $(3 - 2y)y = 8$.
$3y - 2y^2 = 8 \rightarrow 2y^2 - 3y + 8 = 0$.
Check the discriminant: $\Delta = (-3)^2 - 4(2)(8) = 9 - 64 = -55$.
Because $\Delta < 0$, there are no real solutions to the quadratic.
Therefore, the original system of equations has no real solutions.

### 5. What Students Get Wrong

- **Forgetting the corresponding variable:** Solving a massive quadratic for $x$, getting $x=2, x=5$, and stopping. You must substitute them back to find the $y$ coordinates.

- **Squaring binomials incorrectly:** When substituting $(3-y)^2$, writing $9 - y^2$ instead of $9 - 6y + y^2$.

### WHERE STUDENTS LOSE MARKS

Failing to state the final coordinate pairs clearly. Examiners want to see $(x_1, y_1)$ and $(x_2, y_2)$ unambiguously linked, not a random list of 4 numbers scattered on the page.

## CONCEPT 2: MATRIX APPROACHES (3-VARIABLE SYSTEMS)

### 1. Plain-English Explanation

When you have three variables ($x, y, z$) and three equations, representing three 3D planes intersecting at a point, manual substitution becomes a chaotic nightmare of algebra. Matrices act as a spreadsheet for algebra, stripping away the letters and allowing you to manipulate just the coefficients. While row-reduction is powerful, the IB heavily tests using the inverse matrix on your GDC to solve massive systems instantly.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to set up the matrix equation $AX = B$ and solve it as $X = A^{-1}B$. They will bury the three equations in a word problem and assess if you can construct the matrix correctly.

### EXAM RADAR

If an equation is missing a variable (e.g., $2x + z = 5$), students often shift the columns. You MUST insert a $0$ coefficient for the missing variable ($2x + 0y + 1z = 5$) or your matrix will fail.

### 2. Visual Intuition

[GRAPH REQUIRED — THREE PLANES INTERSECTING AT A SINGLE POINT IN 3D SPACE]

### 3. Worked Examples

**Worked Example 1: Matrix Setup**
**Question:** Write the system as a matrix equation:
$2x - y + 3z = 8$
$x + 4y - z = 2$
$3x + y = 5$
**Reasoning & Steps:**

1. Create the coefficient matrix $A$. Watch the missing $z$ in the 3rd equation.

$A = \begin{pmatrix} 2 & -1 & 3 \\ 1 & 4 & -1 \\ 3 & 1 & 0 \end{pmatrix}$

1. Create the variable matrix $X$.

$X = \begin{pmatrix} x \\ y \\ z \end{pmatrix}$

1. Create the constant matrix $B$.

$B = \begin{pmatrix} 8 \\ 2 \\ 5 \end{pmatrix}$

1. The equation is $AX = B$.

**Conclusion:** Perfect column alignment is required for a valid matrix.

**Worked Example 2: Solving via Inverse**
**Question:** Use your GDC to solve the system from Example 1.
**Reasoning & Steps:**

1. Enter Matrix A into the calculator.

2. Enter Matrix B into the calculator.

3. The algebraic solution is $X = A^{-1}B$.

4. **Warning:** Do not calculate $B \times A^{-1}$. Matrix multiplication is not commutative. The inverse MUST be on the left.

5. Compute $A^{-1}B$ on the GDC.

6. The result is a $3 \times 1$ matrix: $\begin{pmatrix} 1.45 \\ 0.65 \\ 1.9 \end{pmatrix}$.
**Conclusion:** $x = 1.45, y = 0.65, z = 1.9$.

**Worked Example 3: Singular Matrices**
**Question:** A system of 3 equations is put into matrix form $A$. The GDC returns a "Singular Matrix" error. What does this mean?
**Reasoning & Steps:**

1. A singular matrix has a determinant of zero ($\det(A) = 0$).

2. This means the matrix has no inverse ($A^{-1}$ does not exist).

3. Geometrically, it means the three planes do not intersect at a single point.

4. They could be parallel, or they could form a triangular prism shape with no common intersection.
**Conclusion:** A singular matrix means the system has either no solutions or infinite solutions.

### 4. Exam-Style Example

**Question:** A quadratic function $f(x) = ax^2 + bx + c$ passes through the points $(1, 4)$, $(-1, 10)$, and $(2, 7)$. Find the equation of the function.
**Solution:**
Use the coordinates to set up a 3-variable system for $a, b, c$.
Substitute $x=1, y=4$: $a(1)^2 + b(1) + c = 4 \rightarrow a + b + c = 4$.
Substitute $x=-1, y=10$: $a(-1)^2 + b(-1) + c = 10 \rightarrow a - b + c = 10$.
Substitute $x=2, y=7$: $a(2)^2 + b(2) + c = 7 \rightarrow 4a + 2b + c = 7$.
Set up the matrix equation $AX = B$:
$\begin{pmatrix} 1 & 1 & 1 \\ 1 & -1 & 1 \\ 4 & 2 & 1 \end{pmatrix} \begin{pmatrix} a \\ b \\ c \end{pmatrix} = \begin{pmatrix} 4 \\ 10 \\ 7 \end{pmatrix}$.
Use the GDC: $X = A^{-1}B$.
Result: $X = \begin{pmatrix} 2 \\ -3 \\ 5 \end{pmatrix}$.
Therefore, $a=2, b=-3, c=5$.
The function is $f(x) = 2x^2 - 3x + 5$.

### 5. What Students Get Wrong

- **$X = B \cdot A^{-1}$:** Attempting to multiply the constant matrix by the inverse matrix in the wrong order. Matrix dimensions will cause an error, or yield garbage data.

- **Manual calculation hubris:** Trying to solve a 3x3 system by hand in a Paper 2 exam. You will waste 10 minutes and make a sign error. Use the machine.

### WHERE STUDENTS LOSE MARKS

Not showing the matrix setup on paper. If you only write the three equations and then write the final answer, you will lose method marks. You must explicitly write $X = A^{-1}B$ to prove you used a valid mathematical method.

## CHAPTER CHECK

Ensure you can fluently pivot from manual non-linear substitution to rapid GDC matrix implementation depending on the exam paper constraints.

## LOOKING AHEAD TO THE EXAM

Systems of equations are the backbone of vectors and complex numbers. If you cannot solve a system efficiently, the final chapters of the course will be impenetrable.

# CHAPTER 13 — COMPLEX NUMBERS BASICS

## OPENING

For years, you have been told that you cannot take the square root of a negative number. The IB Math HL course breaks this rule. Complex numbers are not "imaginary" in the sense of being fake; they are an extension of the real number line into a second dimension. This allows every polynomial to have a solution. Mastering the algebraic mechanics of the imaginary unit $i$ is the prerequisite for all advanced geometry and trigonometry in the course.

## CONCEPT 1: THE IMAGINARY UNIT

### 1. Plain-English Explanation

The entire system of complex numbers is built on a single definition: $i = \sqrt{-1}$. Because it is a root, squaring it removes the root: $i^2 = -1$. This is the golden rule. Every time you see an $i^2$ in an algebraic expansion, you instantly replace it with $-1$. A complex number $z$ is written in Cartesian form as $z = a + bi$, where $a$ is the "real part" and $b$ is the "imaginary part" (note: $b$ itself is a real number, it is just the coefficient of $i$).

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to treat $i$ like any other algebraic variable ($x$ or $y$) when adding or multiplying, but with the specific triggered condition that higher powers of $i$ collapse back into real numbers or simple $i$.

### EXAM RADAR

A common trick is asking for $i^{37}$. You must know the 4-step cycle: $i^1 = i$, $i^2 = -1$, $i^3 = -i$, $i^4 = 1$. The cycle repeats forever. Divide the power by 4, and the remainder tells you where you are in the cycle.

### 2. Visual Intuition

[GRAPH REQUIRED — CYCLE DIAGRAM SHOWING THE POWERS OF i ROTATING BY 90 DEGREES]

### 3. Worked Examples

**Worked Example 1: Simplifying Negative Roots**
**Question:** Simplify $\sqrt{-25} + \sqrt{-9}$.
**Reasoning & Steps:**

1. Do not add the numbers inside the roots! $\sqrt{-34}$ is wrong.

2. Separate the negative: $\sqrt{25 \times -1} + \sqrt{9 \times -1}$.

3. Extract the $i$: $\sqrt{25}i + \sqrt{9}i$.

4. Simplify: $5i + 3i$.

5. Add like terms: $8i$.

**Conclusion:** Always convert to $i$ notation before performing any operations.

**Worked Example 2: Equating Real and Imaginary Parts**
**Question:** If $x + 2yi = 7 - 6i$, find the real numbers $x$ and $y$.
**Reasoning & Steps:**

1. A complex number can only equal another complex number if their real parts match AND their imaginary parts match.

2. Real parts: $x = 7$.

3. Imaginary parts: $2y = -6$.

4. Solve: $y = -3$.
**Conclusion:** A single complex equation actually contains two distinct real equations.

**Worked Example 3: Powers of $i$**
**Question:** Evaluate $i^{103}$.
**Reasoning & Steps:**

1. Divide 103 by 4.

2. $103 \div 4 = 25$ with a remainder of 3.

3. This means $i^{103} = (i^4)^{25} \times i^3$.

4. Since $i^4 = 1$, the expression becomes $1^{25} \times i^3 = i^3$.

5. Recall the cycle: $i^3 = i^2 \times i = -1 \times i = -i$.

**Conclusion:** $i^{103} = -i$.

### 4. Exam-Style Example

**Question:** Given that $z_1 = 3 + 2i$ and $z_2 = p - qi$, and that $z_1 + z_2 = 5$, find the values of the real numbers $p$ and $q$.
**Solution:**
Write out the addition equation: $(3 + 2i) + (p - qi) = 5$.
Group the real terms and the imaginary terms together:
$(3 + p) + (2 - q)i = 5$.
The number $5$ is a complex number with an imaginary part of zero. It can be written as $5 + 0i$.
Equate the real parts: $3 + p = 5 \rightarrow p = 2$.
Equate the imaginary parts: $2 - q = 0 \rightarrow q = 2$.
The values are $p = 2, q = 2$.

### 5. What Students Get Wrong

- **Squaring negative roots incorrectly:** Thinking $\sqrt{-2} \times \sqrt{-3} = \sqrt{6}$. You MUST convert to $i$ first: $i\sqrt{2} \times i\sqrt{3} = i^2\sqrt{6} = -\sqrt{6}$.

- **Including $i$ in the imaginary part:** If $z = 4 + 7i$, the imaginary part is $7$. It is NOT $7i$.

### WHERE STUDENTS LOSE MARKS

Failing to isolate real and imaginary components before trying to solve algebraic systems involving complex numbers.

## CONCEPT 2: ALGEBRAIC OPERATIONS

### 1. Plain-English Explanation

Adding and subtracting complex numbers is identical to collecting like terms in basic algebra. Multiplication is identical to expanding double brackets (FOIL), with the added step of turning $i^2$ into $-1$. Division is the only unique operation. You cannot divide by a complex number. You must "realize" the denominator by multiplying top and bottom by the complex conjugate (flipping the sign of the imaginary part).

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to execute complex division flawlessly. They will embed fractions like $\frac{2+3i}{1-i}$ inside larger equations to test your fundamental algebraic hygiene.

### EXAM RADAR

Whenever you see a complex number in a denominator, your absolute first instinct must be to multiply by the conjugate. Do not attempt any other algebra until the denominator is a real number.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUAL SHOWING A COMPLEX FRACTION BEING MULTIPLIED BY A CONJUGATE TO YIELD A REAL DENOMINATOR]

### 3. Worked Examples

**Worked Example 1: Expansion and Collapse**
**Question:** Expand and simplify $(4 - 3i)(2 + i)$.
**Reasoning & Steps:**

1. Expand using FOIL: $8 + 4i - 6i - 3i^2$.

2. Combine the $i$ terms: $8 - 2i - 3i^2$.

3. Apply the golden rule: $i^2 = -1$.

4. Substitute: $8 - 2i - 3(-1)$.

5. Simplify: $8 - 2i + 3$.

6. Final answer: $11 - 2i$.
**Conclusion:** Multiplication always collapses back down to the standard $a + bi$ form.

**Worked Example 2: The Complex Conjugate**
**Question:** If $z = 3 + 4i$, evaluate $z \cdot z^*$ (where $z^*$ is the conjugate).
**Reasoning & Steps:**

1. The conjugate $z^*$ is found by flipping the sign of the imaginary part: $3 - 4i$.

2. Multiply: $(3 + 4i)(3 - 4i)$.

3. This is a difference of squares structure: $3^2 - (4i)^2$.

4. Expand: $9 - 16i^2$.

5. Apply golden rule: $9 - 16(-1)$.

6. Simplify: $9 + 16 = 25$.
**Conclusion:** Multiplying a number by its conjugate ALWAYS yields a positive real integer. This is why we use it for division.

**Worked Example 3: Complex Division**
**Question:** Express $\frac{5 + i}{2 - i}$ in the form $a + bi$.
**Reasoning & Steps:**

1. Multiply numerator and denominator by the conjugate of the denominator: $2 + i$.

2. $\frac{(5 + i)(2 + i)}{(2 - i)(2 + i)}$.

3. Expand numerator: $10 + 5i + 2i + i^2 = 10 + 7i - 1 = 9 + 7i$.

4. Expand denominator (difference of squares): $2^2 + 1^2 = 4 + 1 = 5$.

5. The fraction is $\frac{9 + 7i}{5}$.

6. Split it to match the required form: $\frac{9}{5} + \frac{7}{5}i$.
**Conclusion:** Division is just multiplication twice, followed by fraction splitting.

### 4. Exam-Style Example

**Question:** Find the complex number $z$ such that $iz + 2 = 4i - z$. Give your answer in the form $a + bi$.
**Solution:**
Treat $z$ as the variable to isolate.
Bring all $z$ terms to one side: $iz + z = 4i - 2$.
Factor out the $z$: $z(i + 1) = 4i - 2$.
Divide to isolate $z$: $z = \frac{-2 + 4i}{1 + i}$.
Now perform complex division by multiplying by the conjugate $1 - i$:
$z = \frac{(-2 + 4i)(1 - i)}{(1 + i)(1 - i)}$.
Numerator: $-2 + 2i + 4i - 4i^2 = -2 + 6i - 4(-1) = -2 + 6i + 4 = 2 + 6i$.
Denominator: $1^2 + 1^2 = 1 + 1 = 2$.
$z = \frac{2 + 6i}{2}$.
Divide both terms by 2: $z = 1 + 3i$.

### 5. What Students Get Wrong

- **Flipping the wrong sign for the conjugate:** If $z = -3 + 2i$, the conjugate is $-3 - 2i$. You DO NOT flip the sign of the real part.

- **Algebraic fraction errors:** Writing $\frac{4+8i}{4}$ as $1 + 8i$. You must divide BOTH terms in the numerator by the denominator.

### WHERE STUDENTS LOSE MARKS

Leaving answers as a single fraction (e.g., $\frac{3+4i}{5}$). If the question specifies $a + bi$ form, you must explicitly separate it into $\frac{3}{5} + \frac{4}{5}i$ to get the final mark.

## CHAPTER CHECK

Ensure you can expand double brackets containing $i$ rapidly, and flawlessly execute division using the complex conjugate.

## LOOKING AHEAD TO THE EXAM

Cartesian form ($a + bi$) is terrible for multiplication and powers. The next chapter maps these numbers to a geometric plane, unlocking Polar form, which makes powers trivial.

# CHAPTER 14 — COMPLEX PLANE

## OPENING

A complex number $a + bi$ is not just an algebraic expression; it is a physical coordinate $(a, b)$. By mapping complex numbers onto a grid called the Argand Diagram, algebra becomes geometry. Adding numbers becomes vector translation. Multiplying numbers becomes rotation and stretching. This geometric interpretation is the most powerful tool the IB expects you to wield.

## CONCEPT 1: THE ARGAND DIAGRAM

### 1. Plain-English Explanation

The Argand diagram looks exactly like a standard Cartesian x-y graph. However, the horizontal axis is the Real axis ($\text{Re}$), and the vertical axis is the Imaginary axis ($\text{Im}$). The complex number $z = 3 + 4i$ is simply plotted at the point $(3, 4)$. You can treat it as a point, or as a vector arrow starting at the origin and pointing to $(3, 4)$.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your visual reasoning. They will give you an equation like $z_3 = z_1 + z_2$ and ask you to plot $z_3$ without doing the algebra, forcing you to use vector addition (the parallelogram rule) visually.

### EXAM RADAR

If a question asks for the geometric interpretation of multiplying by $i$, the answer is ALWAYS a $90^\circ$ (or $\frac{\pi}{2}$) counter-clockwise rotation around the origin. This is a highly tested concept.

### 2. Visual Intuition

[GRAPH REQUIRED — ARGAND DIAGRAM SHOWING A POINT Z, ITS VECTOR FROM THE ORIGIN, AND ITS CONJUGATE REFLECTED ACROSS THE REAL AXIS]

### 3. Worked Examples

**Worked Example 1: Plotting and Reflection**
**Question:** Plot $z = -2 + 3i$ and its conjugate $z^*$ on an Argand diagram. Describe their geometric relationship.
**Reasoning & Steps:**

1. The real part of $z$ is $-2$ (move left 2). The imaginary part is $3$ (move up 3). Plot the point $(-2, 3)$.

2. The conjugate is $z^* = -2 - 3i$. Plot the point $(-2, -3)$.

3. Visually, $z^*$ is directly below $z$.

4. The geometric relationship is a reflection across the Real axis.
**Conclusion:** Conjugation is a geometric reflection.

**Worked Example 2: Vector Addition**
**Question:** If $z_1 = 1 + 4i$ and $z_2 = 3 - i$, find $z_3 = z_1 + z_2$ and represent it geometrically.
**Reasoning & Steps:**

1. Algebraic addition: $(1+3) + (4-1)i = 4 + 3i$.

2. Plot $z_1$ at $(1, 4)$ and $z_2$ at $(3, -1)$.

3. Geometrically, draw a vector from $(0,0)$ to $z_1$. From the tip of $z_1$, draw the vector for $z_2$ (right 3, down 1).

4. You land exactly at $(4, 3)$, which is $z_3$.
**Conclusion:** Complex addition is exactly the same as tip-to-tail vector addition.

**Worked Example 3: The Rotation of $i$**
**Question:** Given $z = 3 + i$, calculate $iz$ and sketch both on an Argand diagram.
**Reasoning & Steps:**

1. Calculate $iz = i(3 + i) = 3i + i^2 = 3i - 1 = -1 + 3i$.

2. Plot $z$ at $(3, 1)$.

3. Plot $iz$ at $(-1, 3)$.

4. Draw lines from the origin to both points.

5. If you measure the angle between them, it is exactly $90^\circ$.

**Conclusion:** Multiplying by $i$ rotates any complex number by $\frac{\pi}{2}$ anticlockwise.

### 4. Exam-Style Example

**Question:** A complex number $z$ is represented by a point in the first quadrant of the Argand diagram. Describe the geometric transformation that maps $z$ to $-z^*$.
**Solution:**
Break the transformation down into steps based on definitions.
Step 1: The operation $z \rightarrow z^*$ reflects the point across the Real (horizontal) axis. A point in the first quadrant moves to the fourth quadrant.
Step 2: The negative sign ($-z^*$) multiplies both the real and imaginary parts by $-1$. Geometrically, this is a reflection through the origin (or a $180^\circ$ rotation). A point in the fourth quadrant reflects through the origin into the second quadrant.
Overall transformation: It is a reflection across the Imaginary (vertical) axis.
(Algebraic check: if $z = a+bi$, $z^* = a-bi$, so $-z^* = -a+bi$. The $x$-coordinate flipped, the $y$-coordinate stayed the same. This is a y-axis reflection).

### 5. What Students Get Wrong

- **Labeling axes incorrectly:** Using $x$ and $y$ instead of $\text{Re}$ and $\text{Im}$. The IB will deduct marks for incorrect axis labels on Argand diagrams.

- **Plotting $i$ on the axis:** Labeling the tick marks on the vertical axis as $1i, 2i, 3i$. The axis itself is the imaginary axis; the tick marks are just real numbers $1, 2, 3$.

### WHERE STUDENTS LOSE MARKS

Drawing sloppy parallelograms for addition. Use a ruler to ensure parallel lines if an accurate sketch is requested.

## CONCEPT 2: MODULUS AND ARGUMENT

### 1. Plain-English Explanation

Cartesian coordinates ($x, y$) tell you "how far right, how far up." Polar coordinates tell you "how far away, and in what direction."

- The **Modulus** ($|z|$) is the distance from the origin to the point. You calculate it using Pythagoras.

- The **Argument** ($\arg(z)$) is the angle the vector makes with the positive Real axis. You calculate it using trigonometry ($\tan^{-1}$).
This converts a complex number into Polar form ($z = r \text{ cis } \theta$) or Euler form ($z = r e^{i\theta}$).

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your quadrant awareness. Your calculator will only give you angles in the 1st or 4th quadrant when you use inverse tangent. You MUST manually adjust the angle if your complex number is in the 2nd or 3rd quadrant.

### EXAM RADAR

The principal argument must always be given in the range $-\pi < \theta \leq \pi$. If you calculate an angle as $\frac{5\pi}{4}$ (which is larger than $\pi$), you must subtract $2\pi$ to get the valid IB answer: $-\frac{3\pi}{4}$.

### 2. Visual Intuition

[GRAPH REQUIRED — RIGHT ANGLED TRIANGLE ON THE ARGAND DIAGRAM SHOWING MODULUS AS HYPOTENUSE AND ARGUMENT AS ANGLE AT THE ORIGIN]

### 3. Worked Examples

**Worked Example 1: Calculating Modulus**
**Question:** Find the modulus of $z = -3 + 4i$.
**Reasoning & Steps:**

1. The formula is $|z| = \sqrt{a^2 + b^2}$.

2. Substitute $a = -3$ and $b = 4$. Do NOT include the $i$.

3. $|z| = \sqrt{(-3)^2 + 4^2}$.

4. $|z| = \sqrt{9 + 16} = \sqrt{25} = 5$.
**Conclusion:** The modulus is always a positive real number representing distance.

**Worked Example 2: The Quadrant Trap (Argument)**
**Question:** Find the principal argument of $z = -1 - i$.
**Reasoning & Steps:**

1. Plot the point! It is in the 3rd quadrant. This is vital.

2. Find the reference angle using the positive lengths: $\alpha = \tan^{-1}(1/1) = \frac{\pi}{4}$.

3. Because the point is in the 3rd quadrant, the angle from the positive real axis must go past $\pi$, or go backwards (negative).

4. Using the principal range ($-\pi$ to $\pi$), we measure backwards: $-\pi + \frac{\pi}{4}$.

5. The argument is $-\frac{3\pi}{4}$.

**Conclusion:** If you just typed $\tan^{-1}(-1/-1)$ into your calculator, it would say $\frac{\pi}{4}$ (1st quadrant), which is totally wrong.

**Worked Example 3: Converting to Euler Form**
**Question:** Express $z = -2\sqrt{3} + 2i$ in the form $r e^{i\theta}$.
**Reasoning & Steps:**

1. Find $r$ (modulus): $r = \sqrt{(-2\sqrt{3})^2 + 2^2} = \sqrt{12 + 4} = \sqrt{16} = 4$.

2. Find quadrant: Left and Up $\rightarrow$ 2nd quadrant.

3. Find reference angle: $\alpha = \tan^{-1}(2 / 2\sqrt{3}) = \tan^{-1}(1/\sqrt{3}) = \frac{\pi}{6}$.

4. 2nd quadrant angle: $\theta = \pi - \frac{\pi}{6} = \frac{5\pi}{6}$.

5. Construct form: $4 e^{i(5\pi/6)}$.

**Conclusion:** Euler form compresses complex geometry into exponent rules.

### 4. Exam-Style Example

**Question:** Let $z = 1 + i\sqrt{3}$. Find the modulus and argument of $z^2$.
**Solution:**
Method 1 (Algebra then geometry):
Square the number: $z^2 = (1 + i\sqrt{3})^2 = 1 + 2i\sqrt{3} + 3i^2 = 1 + 2i\sqrt{3} - 3 = -2 + 2i\sqrt{3}$.
Modulus: $|z^2| = \sqrt{(-2)^2 + (2\sqrt{3})^2} = \sqrt{4 + 12} = \sqrt{16} = 4$.
Quadrant: 2nd quadrant.
Argument: Reference angle $\tan^{-1}(2\sqrt{3}/2) = \tan^{-1}(\sqrt{3}) = \frac{\pi}{3}$.
2nd quadrant arg: $\pi - \frac{\pi}{3} = \frac{2\pi}{3}$.

Method 2 (Elite Polar Method - De Moivre Preview):
Find modulus of original $z$: $r = \sqrt{1^2 + (\sqrt{3})^2} = 2$.
Find arg of original $z$: 1st quadrant, $\tan^{-1}(\sqrt{3}/1) = \frac{\pi}{3}$.
When you square a complex number, you square the modulus and double the argument.
New modulus: $2^2 = 4$.
New arg: $2 \times \frac{\pi}{3} = \frac{2\pi}{3}$.
Both methods yield the same result.

### 5. What Students Get Wrong

- **Including $i$ in the modulus:** Writing $|z| = \sqrt{3^2 + (4i)^2} = \sqrt{9 - 16} = \sqrt{-7}$. This is completely wrong. Modulus uses the coefficients $a$ and $b$ only.

- **Degrees instead of radians:** The exponential form $e^{i\theta}$ is mathematically invalid if $\theta$ is in degrees. You must use radians.

### WHERE STUDENTS LOSE MARKS

Giving arguments outside the principal domain. If you write $\frac{5\pi}{4}$ instead of $-\frac{3\pi}{4}$, you lose the final accuracy mark.

## CHAPTER CHECK

Ensure you can always draw a quick sketch to confirm the quadrant of a complex number before finalizing its argument.

## LOOKING AHEAD TO THE EXAM

Euler form ($r e^{i\theta}$) is the absolute required syntax for the next chapter. It turns horrific Cartesian multiplication into basic exponent addition.

# CHAPTER 15 — DE MOIVRE & ROOTS

## OPENING

If you need to calculate $(1+i)^8$, expanding the brackets manually would take pages of algebra and invite disaster. De Moivre's Theorem is the shortcut. By converting complex numbers from grid coordinates (Cartesian) into rotational vectors (Polar/Euler), multiplication and powers become terrifyingly simple. This chapter represents the peak of Topic 1, combining geometry, trigonometry, and exponent laws into a single framework.

## CONCEPT 1: POLAR MULTIPLICATION

### 1. Plain-English Explanation

When you multiply two complex numbers in polar form, two distinct things happen geometrically:

1. Their lengths (moduli) multiply together.

2. Their angles (arguments) add together.
If $z_1 = r_1 e^{i\theta_1}$ and $z_2 = r_2 e^{i\theta_2}$, then $z_1 z_2 = (r_1 r_2)e^{i(\theta_1 + \theta_2)}$.
De Moivre's Theorem simply extends this to powers: if you multiply a number by itself $n$ times, you raise the length to the power of $n$, and you multiply the angle by $n$. So, $z^n = r^n e^{in\theta}$.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your strategic choice of form. If they ask you to add complex numbers, you must use Cartesian ($a+bi$). If they ask you to multiply, divide, or apply powers, you MUST convert to Polar/Euler form.

### EXAM RADAR

If you calculate an angle like $\frac{10\pi}{3}$ after multiplying arguments, you are expected to reduce it back to the principal domain ($-\pi < \theta \leq \pi$) by subtracting multiples of $2\pi$.

### 2. Visual Intuition

[GRAPH REQUIRED — TWO VECTORS MULTIPLYING, SHOWING THE NEW VECTOR WITH COMBINED LENGTH AND SUMMED ANGLE]

### 3. Worked Examples

**Worked Example 1: De Moivre with Powers**
**Question:** Evaluate $(1 - i)^6$, giving your answer in Cartesian form.
**Reasoning & Steps:**

1. Do not expand brackets. Convert $1-i$ to polar form.

2. $r = \sqrt{1^2 + (-1)^2} = \sqrt{2}$.

3. Quadrant: 4th. Angle: $\tan^{-1}(1/1) = \pi/4$, so $\theta = -\pi/4$.

4. The number is $\sqrt{2} e^{-i\pi/4}$.

5. Apply De Moivre: Raise modulus to power 6, multiply angle by 6.

6. $(\sqrt{2})^6 = (2^{1/2})^6 = 2^3 = 8$.

7. $6 \times (-\pi/4) = -6\pi/4 = -3\pi/2$.

8. The result in polar is $8 e^{-3\pi i / 2}$.

9. Convert back to Cartesian: $8(\cos(-3\pi/2) + i\sin(-3\pi/2))$.

10. $\cos(-3\pi/2) = 0$, $\sin(-3\pi/2) = 1$.

11. Answer: $8(0 + 1i) = 8i$.

**Conclusion:** A massive algebraic expansion collapses into a clean, single term.

**Worked Example 2: Polar Division**
**Question:** If $z_1 = 12 \text{ cis } (\frac{3\pi}{4})$ and $z_2 = 3 \text{ cis } (\frac{\pi}{4})$, find $\frac{z_1}{z_2}$.
**Reasoning & Steps:**

1. For division, divide the moduli and subtract the arguments.

2. Modulus: $12 / 3 = 4$.

3. Argument: $\frac{3\pi}{4} - \frac{\pi}{4} = \frac{2\pi}{4} = \frac{\pi}{2}$.

4. The result is $4 \text{ cis } (\frac{\pi}{2})$.

5. In Cartesian: $4(\cos(\pi/2) + i\sin(\pi/2)) = 4(0 + 1i) = 4i$.

**Conclusion:** Polar division is vastly superior to multiplying by a Cartesian conjugate.

**Worked Example 3: Trigonometric Identities via De Moivre**
**Question:** Express $\cos(3\theta)$ in terms of powers of $\cos(\theta)$.
**Reasoning & Steps:**

1. By De Moivre: $(\cos\theta + i\sin\theta)^3 = \cos(3\theta) + i\sin(3\theta)$.

2. Also, expand LHS using binomial expansion (or manual expansion):
   $\cos^3\theta + 3\cos^2\theta(i\sin\theta) + 3\cos\theta(i\sin\theta)^2 + (i\sin\theta)^3$.

3. Apply $i^2 = -1$ and $i^3 = -i$:

   $\cos^3\theta + 3i\cos^2\theta\sin\theta - 3\cos\theta\sin^2\theta - i\sin^3\theta$.

4. Group Real and Imaginary parts:

   $(\cos^3\theta - 3\cos\theta\sin^2\theta) + i(3\cos^2\theta\sin\theta - \sin^3\theta)$.

5. Equate Real parts from step 1 and step 4:

   $\cos(3\theta) = \cos^3\theta - 3\cos\theta\sin^2\theta$.

6. Substitute $\sin^2\theta = 1 - \cos^2\theta$ to get everything in terms of $\cos$:

   $\cos^3\theta - 3\cos\theta(1 - \cos^2\theta) = \cos^3\theta - 3\cos\theta + 3\cos^3\theta = 4\cos^3\theta - 3\cos\theta$.
**Conclusion:** De Moivre provides a master framework to derive any multiple angle trig identity.

### 4. Exam-Style Example

**Question:** Solve the equation $z^3 = 8i$, giving your answers in exponential form $r e^{i\theta}$.
**Solution:**
We are looking for the cube roots of $8i$.
First, express $8i$ in Euler form.
Modulus is 8. It lies on the positive imaginary axis, so the angle is $\frac{\pi}{2}$.
$8i = 8 e^{i(\pi/2 + 2k\pi)}$ (We add the $2k\pi$ because rotating a full circle lands on the same point, which is crucial for finding multiple roots).
We want $z = (8 e^{i(\pi/2 + 2k\pi)})^{1/3}$.
Apply De Moivre: take the cube root of the modulus, and divide the angle by 3.
$r = 8^{1/3} = 2$.
$\theta = \frac{\pi/2 + 2k\pi}{3} = \frac{\pi}{6} + \frac{2k\pi}{3}$.
To find the 3 unique roots, substitute $k = 0, 1, 2$.
If $k=0$: $\theta = \frac{\pi}{6}$. Root: $2 e^{i\pi/6}$.
If $k=1$: $\theta = \frac{\pi}{6} + \frac{4\pi}{6} = \frac{5\pi}{6}$. Root: $2 e^{i5\pi/6}$.
If $k=2$: $\theta = \frac{\pi}{6} + \frac{8\pi}{6} = \frac{9\pi}{6} = \frac{3\pi}{2}$.
Adjust $3\pi/2$ to principal domain: $3\pi/2 - 2\pi = -\pi/2$. Root: $2 e^{-i\pi/2}$.
The three roots are $2 e^{i\pi/6}$, $2 e^{i5\pi/6}$, and $2 e^{-i\pi/2}$.

### 5. What Students Get Wrong

- **Forgetting the $2k\pi$ periodicity:** If you just divide the angle by 3, you find ONE root. A cubic equation MUST have THREE roots. Adding $2k\pi$ before dividing is the only way to find the others.

- **Applying De Moivre to Cartesian:** Trying to calculate $(3+4i)^5$ by doing $3^5 + (4i)^5$. This is a catastrophic failure of basic algebra.

### WHERE STUDENTS LOSE MARKS

Leaving final answers with arguments outside the principal domain. If your third root evaluates to $\frac{11\pi}{6}$, you will lose the final mark unless you convert it to $-\frac{\pi}{6}$.

## CONCEPT 2: N-TH ROOTS OF UNITY

### 1. Plain-English Explanation

When you solve $x^3 = 1$ in real numbers, the only answer is $x=1$. In the complex plane, there are 3 answers. They are called the "roots of unity" (unity meaning 1). Geometrically, these roots are spaced perfectly evenly around a circle of radius 1. The three cube roots form a perfect equilateral triangle. The four fourth-roots form a perfect square. The $n$-th roots always sum to exactly zero, because pulling perfectly evenly in all directions results in no movement.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your geometric intuition. They will ask you to plot the 5 roots of $z^5 = 32$ and find the area of the pentagon they form. You must realize that roots are just vertices of a regular polygon.

### EXAM RADAR

A classic 1-mark question is "Find the sum of the roots of $z^7 = 1$." The answer is always 0. Do not calculate the roots.

### 2. Visual Intuition

[GRAPH REQUIRED — UNIT CIRCLE SHOWING THE 5 FIFTH ROOTS OF UNITY FORMING A PERFECT REGULAR PENTAGON]

### 3. Worked Examples

**Worked Example 1: Finding Roots of Unity**
**Question:** Find the three cube roots of 1 in Euler form.
**Reasoning & Steps:**

1. Write 1 in Euler form: $1 = 1 e^{i(0 + 2k\pi)}$.

2. Apply the $1/3$ power: $z = 1^{1/3} e^{i(2k\pi / 3)}$.

3. Evaluate for $k=0, 1, 2$.

4. $k=0 \rightarrow 1 e^{0i} = 1$.

5. $k=1 \rightarrow 1 e^{i(2\pi/3)}$.

6. $k=2 \rightarrow 1 e^{i(4\pi/3)}$, adjust to principal: $1 e^{-i(2\pi/3)}$.
**Conclusion:** The roots are spaced exactly $\frac{2\pi}{3}$ ($120^\circ$) apart.

**Worked Example 2: Geometric Area of Roots**
**Question:** The solutions to $z^4 = 16$ form a polygon in the complex plane. Find its area.
**Reasoning & Steps:**

1. Since the modulus is 16, the roots will have a modulus of $16^{1/4} = 2$.

2. This means the roots lie on a circle of radius 2.

3. Since it is $z^4$, there are 4 roots, forming a square.

4. The roots lie on the axes (distance 2 from origin): $(2,0), (0,2), (-2,0), (0,-2)$.

5. The square is made of 4 triangles, each with base 2 and height 2.

6. Area of one triangle = $\frac{1}{2}(2)(2) = 2$.

7. Total area = $4 \times 2 = 8$.

**Conclusion:** Linking roots to polygon geometry bypasses complex algebra.

**Worked Example 3: The Factor Theorem with Complex Roots**
**Question:** If $w = e^{i(2\pi/3)}$ is a cube root of unity, show that $1 + w + w^2 = 0$.
**Reasoning & Steps:**

1. Since $w$ is a root of $z^3 = 1$, we know $w^3 - 1 = 0$.

2. Factor the difference of cubes: $(w - 1)(w^2 + w + 1) = 0$.

3. Since $w \neq 1$ (it is the complex root), the first bracket is not zero.

4. Therefore, the second bracket must equal zero: $w^2 + w + 1 = 0$.
**Conclusion:** The sum of the roots of unity is always zero.

### 4. Exam-Style Example

**Question:** By considering the roots of $z^5 - 1 = 0$, prove that $\cos(72^\circ) + \cos(144^\circ) = -0.5$.
**Solution:**
The 5 roots of unity sum to 0.
The roots are $1, w, w^2, w^3, w^4$ where $w = e^{i(2\pi/5)}$. Note $2\pi/5$ is $72^\circ$.
So, $1 + w + w^2 + w^3 + w^4 = 0$.
Look at the real parts of these roots. The sum of the real parts must also equal 0.
Real part of 1 is 1.
Real part of $w$ is $\cos(72^\circ)$.
Real part of $w^2$ is $\cos(144^\circ)$.
Real part of $w^3$ is $\cos(216^\circ)$. But by symmetry, $\cos(216^\circ) = \cos(144^\circ)$.
Real part of $w^4$ is $\cos(288^\circ)$. By symmetry, $\cos(288^\circ) = \cos(72^\circ)$.
Sum of real parts: $1 + \cos(72) + \cos(144) + \cos(144) + \cos(72) = 0$.
$1 + 2\cos(72) + 2\cos(144) = 0$.
$2(\cos(72) + \cos(144)) = -1$.
$\cos(72^\circ) + \cos(144^\circ) = -0.5$.

### 5. What Students Get Wrong

- **Calculating the root instead of the geometry:** Spending 10 minutes finding exact surd forms for 5 roots when the question only asks for the perimeter of the shape they form (which can be found using basic trig on a single triangle).

- **Misidentifying the spacing:** The angular spacing between $n$-th roots is ALWAYS $\frac{2\pi}{n}$.

### WHERE STUDENTS LOSE MARKS

Not realizing that roots of real coefficients always come in conjugate pairs. If $a+bi$ is a root, $a-bi$ MUST be a root.

## CHAPTER CHECK

Ensure you can map any algebraic power to its corresponding polar multiplier, and visualize roots as vertices of symmetrical polygons.

## LOOKING AHEAD TO THE EXAM

This marks the end of the explicit Complex Numbers syllabus, but these tools (specifically $e^{i\theta}$) will be heavily utilized in calculus to solve complex integrals.

# CHAPTER 16 — BINOMIAL THEOREM

## OPENING

Expanding $(x + y)^2$ is trivial. Expanding $(2x - \frac{3}{x^2})^8$ manually is a recipe for catastrophic failure. The Binomial Theorem is a structural algorithm that allows you to instantly pinpoint and extract any specific term from a massive expansion without calculating the rest of it. In the IB HL exam, you will rarely be asked to expand a full bracket; you will be asked to act as a sniper, calculating only the exact coefficient the examiner requests.

## CONCEPT 1: COMBINATORIAL EXPANSION

### 1. Plain-English Explanation

The Binomial Theorem is built on three components that interact for every term in the expansion of $(a + b)^n$:

1. A combinatorial coefficient (from Pascal's Triangle, or $\binom{n}{r}$).

2. The first term ($a$) raised to a descending power.

3. The second term ($b$) raised to an ascending power.

The crucial rule is that the powers of $a$ and $b$ must ALWAYS add up to $n$. If you are expanding to the power of 8, and the $a$ term is to the power of 5, the $b$ term MUST be to the power of 3.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to handle negative signs and algebraic coefficients within the $a$ and $b$ slots. If $b = -2x$, you must raise the ENTIRE $(-2x)$ to the power, meaning negative signs will alternate depending on whether the power is even or odd.

### EXAM RADAR

If the question asks for the "coefficient of $x^3$", it is asking for the NUMBER in front of the $x^3$. If you write $56x^3$ on the answer line instead of just $56$, you will lose the final accuracy mark.

### 2. Visual Intuition

[GRAPH REQUIRED — PASCAL'S TRIANGLE SHOWING THE SYMMETRICAL RISE AND FALL OF COEFFICIENTS]

### 3. Worked Examples

**Worked Example 1: Extracting a Specific Term**
**Question:** Find the term containing $x^4$ in the expansion of $(2x + 3)^6$.
**Reasoning & Steps:**

1. Identify components: $a = 2x$, $b = 3$, $n = 6$.

2. We need the $x^4$ term. This means the $a$ component ($2x$) must be raised to the power of 4.

3. If $a$ has power 4, $b$ must have power $6 - 4 = 2$.

4. The combination coefficient is $\binom{6}{2}$ (or $\binom{6}{4}$, they are identical).

5. Assemble the term: $\binom{6}{2} (2x)^4 (3)^2$.

6. Calculate parts: $\binom{6}{2} = 15$. $(2x)^4 = 16x^4$. $(3)^2 = 9$.

7. Multiply: $15 \times 16 \times 9 \times x^4 = 2160x^4$.

**Conclusion:** The term is $2160x^4$. By isolating the term, we ignored 6 other complex calculations.

**Worked Example 2: Negative and Fractional Components**
**Question:** Find the coefficient of $x^2$ in $(x - \frac{2}{x})^8$.
**Reasoning & Steps:**

1. $a = x$, $b = -2x^{-1}$, $n = 8$. (Always bring fractions up with negative indices).

2. Set up the general term: $\binom{8}{r} (x)^{8-r} (-2x^{-1})^r$.

3. We only care about the $x$ powers to find $r$. We need the total power of $x$ to be 2.

4. Set up an equation for the indices: $(8-r) + (-1)(r) = 2$.

5. $8 - 2r = 2 \rightarrow 6 = 2r \rightarrow r = 3$.

6. Now plug $r=3$ back into the full general term: $\binom{8}{3} (x)^5 (-2x^{-1})^3$.

7. Calculate parts: $56 \times x^5 \times -8x^{-3} = -448x^2$.

8. The question asked for the coefficient.
**Conclusion:** The coefficient is $-448$. Finding $r$ via an index equation is the most reliable method.

**Worked Example 3: The Constant Term (Independent of x)**
**Question:** Find the term independent of $x$ in $(x^2 + \frac{1}{x^3})^{10}$.
**Reasoning & Steps:**

1. "Independent of $x$" means the power of $x$ is 0.

2. $a = x^2$, $b = x^{-3}$, $n = 10$.

3. General term indices: $(x^2)^{10-r} (x^{-3})^r$.

4. Multiply powers: $20 - 2r - 3r = 0$.

5. $20 - 5r = 0 \rightarrow r = 4$.

6. Calculate term: $\binom{10}{4} (x^2)^6 (x^{-3})^4 = 210(x^{12})(x^{-12}) = 210$.
**Conclusion:** The constant term is 210.

### 4. Exam-Style Example

**Question:** In the expansion of $(1 + kx)^n$, the first three terms are $1 - 12x + 60x^2$. Find the values of $n$ and $k$.
**Solution:**
Write out the general expansion for the first three terms.
Term 1: $\binom{n}{0}(1)^n(kx)^0 = 1$. (Matches given).
Term 2: $\binom{n}{1}(1)^{n-1}(kx)^1 = n(kx) = nkx$.
Term 3: $\binom{n}{2}(1)^{n-2}(kx)^2 = \frac{n(n-1)}{2} k^2 x^2$.
Equate the coefficients to the given polynomial:
From Term 2: $nk = -12$.
From Term 3: $\frac{n(n-1)}{2} k^2 = 60 \rightarrow n(n-1)k^2 = 120$.
We have a system of equations. Isolate $k$ in the first: $k = \frac{-12}{n}$.
Substitute into the second: $n(n-1)(\frac{-12}{n})^2 = 120$.
$n(n-1)(\frac{144}{n^2}) = 120$.
$\frac{144(n-1)}{n} = 120$.
$144n - 144 = 120n$.
$24n = 144 \rightarrow n = 6$.
Substitute back to find $k$: $k = \frac{-12}{6} = -2$.

### 5. What Students Get Wrong

- **Forgetting to apply the power to the coefficient:** Writing $(2x)^4$ as $2x^4$ instead of $16x^4$. This destroys the calculation instantly.

- **Dropping the negative sign:** If $b = -3$, raising it to an odd power keeps it negative. Students frequently ignore the negative entirely.

### WHERE STUDENTS LOSE MARKS

Attempting to guess the $r$ value in fractional expansions instead of setting up the linear equation for the indices ($8 - 2r = 2$). Guessing works for small numbers but fails under exam pressure.

## CHAPTER CHECK

Ensure you can isolate a specific binomial coefficient algebraically without expanding.

## LOOKING AHEAD TO THE EXAM

The next chapter extends these combinatorial principles to more general counting problems.

# CHAPTER 17 — COMBINATORICS

## OPENING

Combinatorics is the math of counting possibilities without actually listing them out. While the Binomial Theorem utilizes combinatorial coefficients mechanically, combinatorics itself focuses on logical constraints. In IB HL, you will have to combine these logical structures with restrictions (e.g., "how many committees can be formed if person A and person B refuse to work together?").

## CONCEPT 1: PERMUTATIONS VS COMBINATIONS

### 1. Plain-English Explanation

Combinatorics is the math of counting possibilities without actually listing them out.

- **Permutations ($nPr$)** are used when order matters (e.g., electing a President and VP, or lining up books).

- **Combinations ($nCr$)** are used when order does not matter (e.g., picking a committee of 3 people from 10).
In IB HL, you will have to combine these logical structures with restrictions (e.g., "how many committees can be formed if person A and person B refuse to work together?").

Combinatorics is the math of counting possibilities without actually listing them out.

- **Permutations ($nPr$)** are used when order matters (e.g., electing a President and VP, or lining up books).

- **Combinations ($nCr$)** are used when order does not matter (e.g., picking a committee of 3 people from 10).
In IB HL, you will have to combine these logical structures with restrictions (e.g., "how many committees can be formed if person A and person B refuse to work together?").

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to break a complex restriction into separate, simpler logical cases (Case 1: Person A is on, Person B is off. Case 2...). They test your understanding of "AND" (multiply) versus "OR" (add).

### EXAM RADAR

If a question says "how many arrangements have the two math books together," you treat the two books as ONE single object, arrange the whole group, and then multiply by $2!$ because the two books can swap places inside their block.

### 2. Visual Intuition

[GRAPH REQUIRED — TREE DIAGRAM SHOWING HOW CHOICES MULTIPLY (BRANCH OUT) TO CREATE MASSIVE NUMBERS OF PERMUTATIONS]

### 3. Worked Examples

**Worked Example 1: Basic Committee (Combinations)**
**Question:** A committee of 4 is to be chosen from 6 men and 5 women. How many committees contain exactly 2 men and 2 women?
**Reasoning & Steps:**

1. Order on a committee does not matter. Use $nCr$.

2. Choose 2 men from 6: $\binom{6}{2} = 15$.

3. Choose 2 women from 5: $\binom{5}{2} = 10$.

4. Because we want men AND women, we multiply the possibilities.

5. $15 \times 10 = 150$.

**Conclusion:** The word "AND" demands multiplication.

**Worked Example 2: Restrictions (Permutations)**
**Question:** How many ways can the letters of the word "COMPUTER" be arranged if the vowels must be together?
**Reasoning & Steps:**

1. Vowels: O, U, E (3 letters). Consonants: C, M, P, T, R (5 letters).

2. Treat the vowels as a single block: [OUE].

3. We now have 6 items to arrange: 5 consonants + 1 vowel block.

4. Arrange the 6 items: $6! = 720$.

5. Arrange the vowels inside their block: $3! = 6$.

6. Multiply: $720 \times 6 = 4320$.
**Conclusion:** Treating restrictions as single blocks is the most efficient counting method.

**Worked Example 3: The "At Least" Trap**
**Question:** From 10 people, how many ways can you choose a team of 4 that contains at least 1 doctor, if there are 3 doctors available?
**Reasoning & Steps:**

1. Casual thinking: Calculate 1 doctor, 2 doctors, 3 doctors, and add them up. (Slow).

2. Exam thinking: Use the complement rule. Total possible teams MINUS teams with zero doctors.

3. Total teams (no restrictions): $\binom{10}{4} = 210$.

4. Teams with zero doctors (choose 4 from the 7 non-doctors): $\binom{7}{4} = 35$.

5. Teams with at least one doctor = $210 - 35 = 175$.

**Conclusion:** The complement rule ("Total - Opposite") saves immense time in probability and combinatorics.

### 4. Exam-Style Example

**Question:** A password consists of 5 different digits chosen from $0, 1, 2, ..., 9$. It must be an even number and cannot start with 0. How many passwords can be formed?
**Solution:**
A number is even if it ends in 0, 2, 4, 6, or 8.
Because 0 has a special restriction (cannot be first), we MUST split into two cases.
**Case 1: The password ends in 0.**
Slot 5 (last): 1 option (it is 0).
Slot 1 (first): 9 options (any digit 1-9, since 0 is used at the end).
Slots 2, 3, 4: Choose 3 digits from the remaining 8. Arrange them: $8 \times 7 \times 6 = 336$.
Total Case 1: $1 \times 9 \times 336 = 3024$.
**Case 2: The password ends in 2, 4, 6, or 8.**
Slot 5: 4 options.
Slot 1: Cannot be 0, and cannot be the digit used at the end. So from 10 total digits, 2 are restricted. 8 options.
Slots 2, 3, 4: Choose from remaining 8. $8 \times 7 \times 6 = 336$.
Total Case 2: $4 \times 8 \times 336 = 10752$.
Total passwords = Case 1 + Case 2 = $3024 + 10752 = 13776$.

### 5. What Students Get Wrong

- **Confusing Permutations and Combinations:** Using $nPr$ for a committee. If John and Sarah are chosen, it is the same committee as Sarah and John. Order doesn't matter.

- **Double Counting:** Attempting "at least" questions by saying "choose 1 doctor, then choose 3 people from the remaining 9." This double-counts scenarios and drastically inflates the answer. Use the complement method.

### WHERE STUDENTS LOSE MARKS

Not breaking restricted zero problems into two distinct cases. If zero has a rule at the start AND the end of a sequence, it must be isolated.

## CHAPTER CHECK

Ensure you can isolate a specific binomial coefficient algebraically without expanding, and calculate "at least" combinatorics problems using the complement rule.

## LOOKING AHEAD TO THE EXAM

Combinatorics transitions directly into the Probability topic. $\binom{n}{r}$ is the mechanical engine for the Binomial Distribution in statistics.

# CHAPTER 18 — EXAM STRATEGY & APPLICATION

## OPENING

The IB Math AA HL exam does not just test your knowledge of Number and Algebra; it tests your executive functioning under severe time pressure. You can understand every concept in this book perfectly and still achieve a Level 4 if you cannot manage your time, triage questions, and interpret the precise commands of the examiner. This chapter shifts focus from mathematics to exam mechanics.

## CONCEPT 1: TIMING AND TRIAGE

### 1. Plain-English Explanation

You have roughly 1.2 minutes per mark. A 5-mark question should take 6 minutes. If you are stuck on a 5-mark algebra question for 15 minutes, you are mathematically guaranteeing you will not finish the paper, sacrificing easy marks at the end of Section A. Triage is the medical practice of treating the most survivable patients first. In the exam, you must scan the paper and secure all the standard, algorithmic marks before engaging with the heavy, abstract proofs.

### WHAT THE IB IS ACTUALLY TESTING

The IB designs the paper to induce panic. Question 4 might be a brutal, unfamiliar proof by contradiction, while Question 8 might be a standard matrix calculation. They are testing if you have the discipline to skip Question 4 and come back to it.

### EXAM RADAR

If you write more than half a page of algebra for a 3-mark question, you have missed a structural shortcut (like canceling a term or using an identity). Stop immediately, cross it out, and look for the trick.

### 2. Visual Intuition

[GRAPH REQUIRED — TIME VS MARKS GRAPH SHOWING DIMINISHING RETURNS WHEN GETTING STUCK ON A SINGLE PROBLEM]

### 3. Worked Examples

**Worked Example 1: The "Show That" Escape Hatch**
**Question:**
(a) Show that $z^3 - 1 = (z-1)(z^2+z+1)$. [2 marks]
(b) Hence, find the complex roots of $z^3 = 1$. [5 marks]
**Reasoning & Steps:**

1. Suppose you freeze on part (a) and cannot remember how to factor a cubic.

2. Casual thinking: Stare at part (a) for 10 minutes, panic, and leave the entire 7-mark question blank.

3. Exam thinking: Abandon part (a). The examiner gave you the answer to part (a) specifically so you could use it in part (b).

4. Jump straight to (b): Set $z-1 = 0 \rightarrow z = 1$. Set $z^2+z+1 = 0$ and use quadratic formula.
**Conclusion:** "Show that" questions are fire doors. Even if you cannot pick the lock, the IB leaves the door open for the next part of the question.

**Worked Example 2: Command Terms**
**Question:** "Write down the value of the common ratio." [1 mark]
**Reasoning & Steps:**

1. "Write down" means exactly that. The answer should be instantly obvious or require zero calculation.

2. If you find yourself setting up simultaneous equations for a "write down" question, you are doing it wrong.
**Conclusion:** Obey the command terms. "Find" means show working. "Hence" means use the previous answer exclusively.

**Worked Example 3: The GDC Reset**
**Question:** You are in Paper 2 and need to solve $e^{2x} - 5x = 0$.
**Reasoning & Steps:**

1. Do not try to solve this algebraically. It is impossible to isolate $x$ when it is both in the exponent and on the baseline (requires Lambert W function, not in IB).

2. It is Paper 2. Graph it. Find the x-intercept.
**Conclusion:** In Paper 2, your first instinct for any non-standard equation should be the graph screen, not algebra.

### 4. Exam-Style Example

**Question:** Evaluate the strategic approach to a 9-mark Induction question that appears as Question 3 on Paper 1.
**Solution:**
Induction is a highly predictable, algorithmic process. The first 4 marks are awarded for:

- Stating the base case correctly.

- Stating the assumption correctly.

- Setting up the $k+1$ expression.

- Writing the final conclusion sentence.
Even if the algebra in the middle (the injection step) is completely beyond your ability, you can secure 4 or 5 out of 9 marks in under 2 minutes just by writing out the formal template. A student who skips the question because the algebra looks hard gets 0. A strategic student writes the template, gets 5 marks, and moves on.

### 5. What Students Get Wrong

- **Erasing working out:** If you get stuck, draw a single line through your work. Do not furiously erase it. If you run out of time and don't replace it, examiners can still award method marks for crossed-out work if it is legible and partially correct.

### WHERE STUDENTS LOSE MARKS

Spending 8 minutes trying to get the final 1 accuracy mark on a question, sacrificing an entire 6-mark question at the end of the paper.

## CONCEPT 2: CONNECTING TOPICS UNDER PRESSURE

### 1. Plain-English Explanation

IB HL questions in Section B do not stay in one topic. A question will start as a complex numbers problem, turn into a trigonometric identity, and finish as an infinite geometric series. You must be able to recognize the mathematical hinges that connect these domains.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to pivot. When you see an exponential function with an $i$ in the exponent, you must instantly switch your brain from "exponent laws" to "trigonometric unit circle."

### EXAM RADAR

Roots of unity (Complex Numbers) and geometric series (Sequences) are the most frequently combined topics in the syllabus.

### 2. Visual Intuition

[GRAPH REQUIRED — VENN DIAGRAM SHOWING THE OVERLAP BETWEEN COMPLEX NUMBERS, TRIGONOMETRY, AND SEQUENCES]

### 3. Worked Examples

**Worked Example 1: The Trig/Complex Hinge**
**Question:** Expand $( \cos\theta + i\sin\theta )^3$.
**Reasoning & Steps:**

1. The binomial theorem (Topic 1) tells you how to expand the bracket algebraically.

2. De Moivre's Theorem (Topic 1) tells you how to expand it trigonometrically.

3. Equating them links algebra to geometry.

**Conclusion:** Recognize that Euler form is the hinge between algebra and geometry.

**Worked Example 2: The Sequence/Logarithm Hinge**
**Question:** The terms $\ln(x), \ln(x^2), \ln(x^4)...$ form a sequence. Identify it.
**Reasoning & Steps:**

1. At first glance, it involves exponents ($x^2, x^4$). You might think it is geometric.

2. Apply log laws (Topic 1): $\ln(x), 2\ln(x), 4\ln(x)...$

3. Now the pattern is clear. To get from term 1 to term 2, you multiply by 2.

4. It is a geometric sequence with ratio $r=2$.
**Conclusion:** Always simplify using log/exponent laws before declaring the structure of a sequence.

**Worked Example 3: Matrix/Geometry Connection**
**Question:** A system of 3 equations has no unique solution. What does this mean geometrically?
**Reasoning & Steps:**

1. Algebraically: The determinant is 0.

2. Geometrically: The three planes do not intersect at a single point (they could be parallel, or form a prism).
**Conclusion:** Linking algebra to geometry provides intuition when formulas fail.

### 4. Exam-Style Example

**Question:** No specific question. This is a directive.
**Solution:**
When entering Section B of the exam, read the final part of the 15-mark question first. It will usually say something like "Hence, prove that the area of the polygon is $n\sin(2\pi/n)$."
Knowing the final destination allows you to make better choices in parts (a) and (b). If you know you need a sine function at the end, you won't waste time trying to convert everything into cosines early on.

### 5. What Students Get Wrong

- **Compartmentalization:** Treating Chapter 1 and Chapter 9 as unrelated fields. The IB views math as a single, connected web.

### WHERE STUDENTS LOSE MARKS

Giving up on multi-part questions because the first part looks unfamiliar.

## CHAPTER CHECK

Ensure your primary exam strategy is securing all method marks and standard templates before fighting for the elite algebra marks.

## LOOKING AHEAD TO THE EXAM

The next chapter provides full worked solutions to standard IB problems to demonstrate these strategies in action.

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
