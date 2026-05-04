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
