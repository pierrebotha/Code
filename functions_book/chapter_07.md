# CHAPTER 7 — INVERSE FUNCTIONS

## 1. Plain-English Explanation
An inverse function is a machine running in reverse. If the original function $f$ takes an input $x$ and turns it into an output $y$, the inverse function $f^{-1}$ takes that output $y$ and turns it back into the original $x$. It undoes everything the first machine did.

Algebraically, an inverse swaps the roles of inputs and outputs. You physically swap the letters $x$ and $y$ in the equation, and then use algebra to isolate the new $y$.

However, not all functions have an inverse. A machine can only be run in reverse if every output came from exactly one input (a "one-to-one" function). If you put 3 and -3 into an $x^2$ machine, both give you 9. If you try to run the machine in reverse and put 9 in, the machine doesn't know whether to spit out 3 or -3. It crashes. To fix this, we have to restrict the original domain to chop off the confusing half of the graph.

## 2. Visual Intuition
Graphically, swapping x and y coordinates creates a specific visual effect: reflection across the diagonal line $y = x$.
If the original graph has a point at $(2, 8)$, the inverse graph will have a point at $(8, 2)$.
Because it's a reflection, the domain of the original becomes the range of the inverse, and the range of the original becomes the domain of the inverse.

[GRAPH REQUIRED — FUNCTION AND ITS INVERSE REFLECTED OVER Y=X]

## 3. Worked Examples

**Worked Example 1: Algebraic Inversion of a Linear Function**
**Question:** Find the inverse function, $f^{-1}(x)$, for $f(x) = \frac{3x - 4}{2}$.
**Reasoning & Steps:**
1. Write the function with $y$ instead of $f(x)$: $y = \frac{3x - 4}{2}$.
2. **The Swap:** Physically swap the $x$ and $y$ variables. This is the moment the inversion actually happens. $x = \frac{3y - 4}{2}$.
3. Now, your goal is to isolate the new $y$. Multiply both sides by 2 to clear the fraction: $2x = 3y - 4$.
4. Add 4 to both sides: $2x + 4 = 3y$.
5. Divide by 3: $y = \frac{2x + 4}{3}$.
6. Replace $y$ with proper inverse notation.
**Conclusion:** $f^{-1}(x) = \frac{2x + 4}{3}$.

**Worked Example 2: Inverting a Rational Function**
**Question:** Find the inverse of $g(x) = \frac{2x + 1}{x - 3}$.
**Reasoning & Steps:**
1. Write as $y = \dots$ and swap variables: $x = \frac{2y + 1}{y - 3}$.
2. We need to isolate $y$, but $y$ is trapped in a fraction. Multiply both sides by the denominator $(y - 3)$: $x(y - 3) = 2y + 1$.
3. Expand the bracket: $xy - 3x = 2y + 1$.
4. We need all the $y$ terms on one side, and everything else on the other. Move $2y$ to the left, and move $-3x$ to the right: $xy - 2y = 3x + 1$.
5. **The Trick:** Factor out the $y$ on the left side: $y(x - 2) = 3x + 1$.
6. Divide by $(x - 2)$ to isolate $y$: $y = \frac{3x + 1}{x - 2}$.
**Conclusion:** $g^{-1}(x) = \frac{3x + 1}{x - 2}$.

**Worked Example 3: Domain Restrictions for Inverses**
**Question:** The function $h(x) = x^2 - 4x$ does not have an inverse. Determine a restricted domain for $h(x)$ such that its inverse exists.
**Reasoning & Steps:**
1. Why doesn't it have an inverse? It's a parabola (U-shape). A horizontal line hits it twice. It fails the "horizontal line test," meaning it's not one-to-one.
2. To fix this, we must cut the parabola in half exactly at its lowest point (the vertex).
3. Where is the vertex? For a quadratic $y = ax^2 + bx + c$, the x-coordinate of the vertex is $x = \frac{-b}{2a}$.
4. $x = \frac{-(-4)}{2(1)} = \frac{4}{2} = 2$.
5. The turning point is at $x = 2$.
6. We can keep either the left side or the right side. Usually, we take the right side.
**Conclusion:** Restrict the domain to $x \geq 2$. On this restricted domain, the graph only goes up, is one-to-one, and therefore has an inverse.

## 4. Exam-Style Example
**Question:** Let $f(x) = e^{2x} + 5$. Find $f^{-1}(x)$ and state its domain.
**Solution:**
Step 1: Find the inverse algebraically.
$y = e^{2x} + 5$
Swap variables: $x = e^{2y} + 5$
Isolate $y$. First, subtract 5: $x - 5 = e^{2y}$.
To rescue $2y$ from the exponent, take the natural logarithm ($\ln$) of both sides:
$\ln(x - 5) = 2y$
Divide by 2:
$y = \frac{\ln(x - 5)}{2}$
So, $f^{-1}(x) = \frac{\ln(x - 5)}{2}$.

Step 2: Find the domain of the inverse.
You can find this by looking at the equation of the inverse. It contains a logarithm.
The inside of a log must be strictly greater than zero.
$x - 5 > 0 \implies x > 5$.
Alternatively, the domain of the inverse is the range of the original function. The original function $f(x) = e^{2x} + 5$ has a horizontal asymptote at $y = 5$ and goes upwards. Its range is $y > 5$. Therefore, the domain of the inverse is $x > 5$. Both methods confirm the answer.

## 5. What Students Get Wrong
- **Confusing $f^{-1}(x)$ with $\frac{1}{f(x)}$:** The $-1$ here is NOT a negative exponent. It is functional notation. $f^{-1}(x)$ means the inverse machine. $\frac{1}{f(x)}$ is the reciprocal. They are completely different things.
- **Failing to state domain and range:** In 7-mark IB questions, you will be asked to find the inverse AND state its domain and range. Students forget that the Domain of $f^{-1}$ = Range of $f$.
- **Getting stuck on the algebra of rational inverses:** When isolating $y$ in a fraction (like Example 2), students panic when they get $xy$ and $y$ terms separated. You MUST collect all $y$ terms on one side and factor out the $y$. This is the only way forward.