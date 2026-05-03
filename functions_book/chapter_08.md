# CHAPTER 8 — QUADRATIC FUNCTIONS

## 1. Plain-English Explanation
Quadratics are the workhorses of IB Mathematics. They appear everywhere. A quadratic function is any equation where the highest power of the variable is a squared term, usually looking like $y = ax^2 + bx + c$.

The most important thing to realise about quadratics is that the same curve can be written in three different languages (forms), and each language tells you a different secret about the graph:
1. **Standard Form ($y = ax^2 + bx + c$):** Gives you the y-intercept ($c$) instantly.
2. **Factored Form ($y = a(x - p)(x - q)$):** Gives you the x-intercepts ($p$ and $q$) instantly.
3. **Vertex Form ($y = a(x - h)^2 + k$):** Gives you the turning point or "vertex" $(h, k)$ instantly.

IB questions are almost always translation tests. They give you a problem in one form and force you to use algebra to translate it into another to reveal the missing piece of information.

## 2. Visual Intuition
Every quadratic graph is a parabola—a perfectly symmetrical "U" shape or "n" shape.
- The value of $a$ controls the shape. If $a$ is positive, it smiles (U-shape). If $a$ is negative, it frowns (n-shape). If $a$ is a large number, the U is narrow and steep.
- The vertex is the absolute lowest or highest point on the curve.
- Because a parabola is perfectly symmetrical, the vertex always lies exactly halfway between the two x-intercepts.
- The "Axis of Symmetry" is an invisible vertical line dropping straight through the vertex, cutting the parabola into mirror halves.

[GRAPH REQUIRED — PARABOLA SHOWING VERTEX, AXIS OF SYMMETRY, AND INTERCEPTS]

## 3. Worked Examples

**Worked Example 1: Translating to Vertex Form (Completing the Square)**
**Question:** Express $f(x) = x^2 - 6x + 10$ in the form $y = (x - h)^2 + k$, and state the coordinates of the vertex.
**Reasoning & Steps:**
1. The goal is to force a perfect square. We focus on the $x^2 - 6x$ part.
2. Take the coefficient of $x$ (which is $-6$), cut it in half to get $-3$, and square it to get $9$. This is the magic number.
3. Add and subtract this magic number inside the equation so you don't change its value: $f(x) = (x^2 - 6x + 9) - 9 + 10$.
4. The part in brackets is now a perfect square: $(x - 3)^2$.
5. Combine the numbers on the outside: $-9 + 10 = +1$.
6. The equation is $f(x) = (x - 3)^2 + 1$.
7. In vertex form $y = a(x - h)^2 + k$, the vertex is $(h, k)$. Notice the sign of $h$ flips.
**Conclusion:** The vertex form is $y = (x - 3)^2 + 1$, and the vertex is $(3, 1)$.

**Worked Example 2: The Discriminant ($b^2 - 4ac$)**
**Question:** Find the values of $k$ for which the equation $kx^2 + 4x + 1 = 0$ has two distinct real roots.
**Reasoning & Steps:**
1. "Roots" means x-intercepts. The number of x-intercepts a quadratic has is controlled by the discriminant, $\Delta = b^2 - 4ac$ (the piece under the root in the quadratic formula).
2. "Two distinct real roots" is a mathematical code phrase meaning $\Delta > 0$.
3. Identify $a$, $b$, and $c$: $a = k$, $b = 4$, $c = 1$.
4. Plug them into the inequality: $(4)^2 - 4(k)(1) > 0$.
5. Simplify: $16 - 4k > 0$.
6. Solve for $k$: $16 > 4k \implies 4 > k \implies k < 4$.
7. Note: Because $kx^2$ is the leading term, if $k=0$ it ceases to be a quadratic. So technically $k < 4, k \neq 0$.
**Conclusion:** $k < 4$ (and $k \neq 0$).

**Worked Example 3: Finding the Equation from a Graph**
**Question:** A parabola has a vertex at $(2, 5)$ and passes through the point $(4, -3)$. Find its equation in standard form.
**Reasoning & Steps:**
1. Because we are given the vertex, we immediately start in Vertex Form: $y = a(x - h)^2 + k$.
2. Plug in the vertex $(2, 5)$: $y = a(x - 2)^2 + 5$.
3. We still need $a$. Use the other point $(4, -3)$ to find it. Plug $x=4$ and $y=-3$ into the equation.
4. $-3 = a(4 - 2)^2 + 5$.
5. $-3 = a(2)^2 + 5$.
6. $-3 = 4a + 5 \implies -8 = 4a \implies a = -2$.
7. The equation is $y = -2(x - 2)^2 + 5$.
8. The question asked for standard form, so expand it.
9. $y = -2(x^2 - 4x + 4) + 5 = -2x^2 + 8x - 8 + 5 = -2x^2 + 8x - 3$.
**Conclusion:** The equation is $y = -2x^2 + 8x - 3$.

## 4. Exam-Style Example
**Question:** A rectangular enclosure is built against a long brick wall. You have 200 metres of fencing to form the other three sides. What dimensions will maximise the enclosed area?
**Solution:**
Let the width (the two sides perpendicular to the wall) be $x$.
The total fencing is 200. Since two sides are $x$, the remaining side (parallel to the wall) must be $200 - 2x$.
Area = length $\times$ width.
$A(x) = (200 - 2x) \times x = 200x - 2x^2$.
Rearrange to standard quadratic form: $A(x) = -2x^2 + 200x$.
Because $a = -2$ (negative), this is a frown-shaped parabola. Its highest point (the maximum area) occurs at the vertex.
Use the vertex formula $x = \frac{-b}{2a}$ to find the optimal width.
$x = \frac{-200}{2(-2)} = \frac{-200}{-4} = 50$.
The width is 50m.
The length is $200 - 2(50) = 200 - 100 = 100m$.
Therefore, dimensions of 50m by 100m will yield the maximum area.

## 5. What Students Get Wrong
- **Messing up the signs in Vertex Form:** The form is $a(x - h)^2 + k$. If you have $(x + 4)^2 - 7$, the vertex is at $(-4, -7)$, not $(4, -7)$. The x-coordinate flips; the y-coordinate stays the same.
- **Solving inequalities by dividing by $x$:** If you are trying to find where $x^2 - 5x = 0$, you must factorise: $x(x - 5) = 0$, giving $x=0$ and $x=5$. If you divide both sides by $x$ to get $x = 5$, you have just illegally deleted one of your solutions and will lose marks.
- **Forgetting the $\pm$ when square rooting:** If $(x-3)^2 = 25$, students write $x - 3 = 5$, so $x = 8$. They completely forget the negative root: $x - 3 = -5$, so $x = -2$. You must include both.