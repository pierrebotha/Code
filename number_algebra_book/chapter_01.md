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
