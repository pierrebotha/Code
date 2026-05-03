# CHAPTER 6 — COMPOSITE FUNCTIONS

## 1. Plain-English Explanation
A composite function is an assembly line. You have two function machines, and you connect the output of the first directly to the input tube of the second.

When you see $f(g(x))$ or $(f \circ g)(x)$, you are not multiplying the functions together. You are chaining processes.
You start from the inside out:
1. Drop $x$ into machine $g$. It spits out an answer.
2. Take that answer, and drop it immediately into machine $f$.

The notation $f(g(x))$ literally means "everywhere you see an $x$ in the $f$ equation, erase it, and write the entire $g$ equation in its place."

## 2. Visual Intuition
Imagine $g(x)$ is a machine that paints a car red, and $f(x)$ is a machine that adds racing stripes.
$f(g(x))$ means the car goes in, gets painted red, comes out, goes into the next machine, and gets stripes. You get a red car with stripes.
$g(f(x))$ means the car gets stripes first, then the whole thing is painted red, ruining the stripes.
The order completely changes the final result. In math, $f(g(x))$ almost never equals $g(f(x))$.

[GRAPH REQUIRED — VISUAL DIAGRAM OF MAPPING FROM X TO G(X) TO F(G(X))]

## 3. Worked Examples

**Worked Example 1: Numerical Composition**
**Question:** Given $f(x) = x^2 + 1$ and $g(x) = 3x - 2$, evaluate $f(g(4))$.
**Reasoning & Steps:**
1. Work from the inside out. We first need the output of $g(4)$.
2. Plug 4 into $g(x)$: $g(4) = 3(4) - 2 = 12 - 2 = 10$.
3. The answer from the first machine is 10.
4. Now drop that 10 into the outside machine, $f$. We are calculating $f(10)$.
5. $f(10) = (10)^2 + 1 = 100 + 1 = 101$.
**Conclusion:** $f(g(4)) = 101$.

**Worked Example 2: Algebraic Composition**
**Question:** Given $f(x) = 2x + 5$ and $g(x) = x^2 - x$, find an expression for $g(f(x))$.
**Reasoning & Steps:**
1. The notation $g(f(x))$ means the entire function $f(x)$ becomes the input for $g$.
2. The outer function is $g(x) = x^2 - x$. Everywhere there is an $x$, we must put a massive set of brackets: $(\text{stuff})^2 - (\text{stuff})$.
3. The "stuff" is the inner function, $f(x)$, which is $2x + 5$.
4. Substitute: $(2x + 5)^2 - (2x + 5)$.
5. Now, expand carefully. $(2x + 5)^2 = (2x + 5)(2x + 5) = 4x^2 + 20x + 25$.
6. Distribute the negative sign in the second bracket: $-2x - 5$.
7. Combine: $4x^2 + 20x + 25 - 2x - 5$.
8. Simplify: $4x^2 + 18x + 20$.
**Conclusion:** $g(f(x)) = 4x^2 + 18x + 20$.

**Worked Example 3: Solving Equations with Composition**
**Question:** Let $h(x) = 5x$ and $k(x) = x + 3$. Find the value of $x$ such that $h(k(x)) = 35$.
**Reasoning & Steps:**
1. First, build the composite function $h(k(x))$.
2. The outer function is $h(x) = 5x$. Replace the $x$ with $k(x)$.
3. $h(k(x)) = 5(x + 3)$.
4. Expand: $5x + 15$.
5. Now solve the equation they gave you: set this expression equal to 35.
6. $5x + 15 = 35$.
7. $5x = 20$.
8. $x = 4$.
**Conclusion:** The required input is $x = 4$.

## 4. Exam-Style Example
**Question:** Let $f(x) = \sqrt{x - 3}$ and $g(x) = x^2$. Find the domain of the composite function $(f \circ g)(x)$.
**Solution:**
First, build the algebraic expression for $(f \circ g)(x)$, which means $f(g(x))$.
$f(\text{stuff}) = \sqrt{\text{stuff} - 3}$
$f(g(x)) = \sqrt{x^2 - 3}$

Now, we must find the domain of this new machine.
As taught in Chapter 3, look for the trap. We have a square root.
The rule is: the inside of a square root must be $\geq 0$.
$x^2 - 3 \geq 0$
$x^2 \geq 3$
To solve a quadratic inequality, think of the parabola $y = x^2 - 3$. It crosses the x-axis at $\sqrt{3}$ and $-\sqrt{3}$, and opens upwards.
We want the regions where the parabola is above or equal to zero (the outer edges).
Therefore, $x \leq -\sqrt{3}$ or $x \geq \sqrt{3}$.

## 5. What Students Get Wrong
- **Multiplying instead of substituting:** When asked for $f(g(x))$, many students calculate $(x^2 + 1)(3x - 2)$. This is product, not composition. You are putting one function *inside* the other.
- **Failing to use brackets when substituting:** If $g(x) = -x$ and you must substitute $2x + 5$ into it, you must write $-(2x + 5)$ which becomes $-2x - 5$. If you write $-2x + 5$, you lose the marks.
- **Ignoring domain restrictions from the inner function:** A composite function is an assembly line. If a number causes the FIRST machine $g(x)$ to explode, the assembly line stops. That number can never enter the domain of the composite function, even if the final equation looks like it would be fine.