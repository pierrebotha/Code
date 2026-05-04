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
