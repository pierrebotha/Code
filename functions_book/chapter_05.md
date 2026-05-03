# CHAPTER 5 — FUNCTION TRANSFORMATIONS

## 1. Plain-English Explanation
Function transformations are about moving or reshaping an existing graph. Instead of calculating points from scratch, you take a "parent function" (like $y = x^2$ or $y = e^x$) and apply a set of visual instructions to it.

Transformations fall into two distinct categories based on where the algebra happens:
1. **Outside the function $y = f(x) + c$:** These affect the outputs ($y$-values). They behave exactly as you expect. Adding moves it up. Multiplying stretches it taller. A negative flips it upside down.
2. **Inside the function $y = f(x + c)$:** These affect the inputs ($x$-values) *before* the machine does its work. These behave the opposite of what you expect. Adding moves it left. Multiplying compresses it. A negative flips it horizontally.

If you remember "Outside = Y = Normal" and "Inside = X = Opposite", you can trace any transformation.

## 2. Visual Intuition
Imagine $f(x)$ as a piece of elastic wire on a graph.
- $f(x) + 3$ physically picks the wire up and shifts it 3 units higher.
- $2f(x)$ grabs the top and bottom of the wire and stretches it twice as tall away from the x-axis.
- $f(x - 4)$ slides the wire 4 units to the right (remember: inside is opposite).
- $f(2x)$ pushes the sides of the wire together, compressing it horizontally to half its width.
- $-f(x)$ reflects the wire over the x-axis, flipping it upside down.
- $f(-x)$ reflects the wire over the y-axis, swapping left and right.

[GRAPH REQUIRED — MULTIPLE TRANSFORMATIONS OF A PARABOLA]

## 3. Worked Examples

**Worked Example 1: The Basic Translation**
**Question:** Describe the sequence of transformations that maps the graph of $y = |x|$ onto $y = |x - 5| + 2$.
**Reasoning & Steps:**
1. Look at what changed from the parent function $|x|$.
2. There is a $-5$ *inside* the absolute value bars. This is an inside change affecting $x$. Inside is opposite, so $-5$ means a translation $5$ units to the right.
3. There is a $+2$ *outside* the absolute value bars. This is an outside change affecting $y$. Outside is normal, so $+2$ means a translation $2$ units up.
**Conclusion:** A horizontal translation $5$ units right, followed by a vertical translation $2$ units up. (Or as a vector: $\begin{pmatrix} 5 \\ 2 \end{pmatrix}$).

**Worked Example 2: Stretches and Compressions**
**Question:** Given the graph of $f(x)$, state the coordinates of the turning point $(4, 12)$ after the transformation $y = 3f(2x)$.
**Reasoning & Steps:**
1. We are dealing with a specific coordinate $(x, y) \to (4, 12)$.
2. Address the inside change: $f(2x)$. The $2$ is multiplying $x$. Inside does the opposite. Instead of multiplying x-coordinates by 2, you divide them by 2 (or multiply by $\frac{1}{2}$).
3. New x-coordinate: $4 \times \frac{1}{2} = 2$.
4. Address the outside change: $3f(\dots)$. The $3$ is outside. Outside acts normally. It multiplies y-coordinates by 3.
5. New y-coordinate: $12 \times 3 = 36$.
**Conclusion:** The new coordinates of the turning point are $(2, 36)$.

**Worked Example 3: Order of Transformations**
**Question:** A function $f(x)$ is stretched vertically by a factor of 4, and then translated 3 units downwards. Write the new equation in terms of $f(x)$.
**Reasoning & Steps:**
1. You must apply transformations in the order given. The sequence matters algebraically.
2. Step 1: Vertical stretch by 4. This is an outside multiplier. The function becomes $4f(x)$.
3. Step 2: Translate 3 units downwards. This is an outside subtraction. You subtract 3 from the *entire current function*.
4. The function becomes $4f(x) - 3$.
**Conclusion:** The new equation is $y = 4f(x) - 3$. (Note: If it were translated first and stretched second, the result would be $4(f(x) - 3) = 4f(x) - 12$. Order is critical).

## 4. Exam-Style Example
**Question:** The graph of $g(x)$ is formed by transforming $f(x) = e^x$. The sequence of transformations is: a reflection in the y-axis, followed by a horizontal translation 2 units to the right. Find the equation of $g(x)$.
**Solution:**
Follow the steps exactly in order.
Start: $y = e^x$
Transformation 1: Reflection in the y-axis.
This is an inside change (left/right swap), so replace every $x$ with $-x$.
New function: $y = e^{-x}$.
Transformation 2: Horizontal translation 2 units right.
This is an inside change. Inside is opposite. We must replace the $x$ variable with $(x - 2)$.
**CRITICAL STEP:** You must substitute $(x - 2)$ into the exact spot where the $x$ is, keeping the negative sign outside the brackets.
$g(x) = e^{-(x - 2)}$
$g(x) = e^{-x + 2}$
This is the correct answer. If you did not use brackets, you would get $e^{-x - 2}$, which is translating 2 units to the left, not right.

## 5. What Students Get Wrong
- **Failing to use brackets on inside translations:** As seen in the exam example, if you replace $x$ with $x-2$ in the function $f(-x)$, you must write $f(-(x-2))$. Students constantly write $f(-x - 2)$, which is entirely wrong. Always bracket your substitutions.
- **Applying horizontal stretches backward:** If you see $f(\frac{1}{3}x)$, students think the graph shrinks to a third of its size. Inside is opposite! Dividing by 3 in the equation means multiplying the graph's width by 3. It is a stretch, not a compression.
- **Ignoring the strict order of operations:** Translations and stretches interact. If IB gives you a graph of $f(x)$ and asks you to graph $f(2x + 4)$, you must factor out the 2 first: $f(2(x + 2))$. The transformations are a compression by $1/2$ and a translation $2$ units left. It is NOT $4$ units left.