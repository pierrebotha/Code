# CHAPTER 4 — GRAPH FEATURES & INTERPRETATION

## 1. Plain-English Explanation
Reading a graph is like reading a dashboard. You don’t need to know every single data point; you just need to know how to spot the critical warning lights. In IB Math, the "warning lights" of a function are its key features: the intercepts, the asymptotes, the turning points, and its long-term behaviour.

When you look at a graph, you must train your eyes to jump immediately to these features:
- **Where does it cross the axes?** (Intercepts)
- **Where does it physically stop or crash?** (Vertical Asymptotes/Domain boundaries)
- **Where does it flatten out over time?** (Horizontal Asymptotes)
- **Where does it change direction?** (Turning points/Local maximums and minimums)

IB exam questions will rarely just say "draw this." They will ask you to *interpret* what these specific features mean in the context of an equation or a real-world model.

## 2. Visual Intuition
Imagine you are flying a plane.
- The y-intercept is your altitude at takeoff ($t=0$).
- The x-intercept is the exact moment you crash into the ground ($h=0$).
- A horizontal asymptote is your cruising altitude — no matter how long you fly, you level off at that specific height.
- A vertical asymptote is a wall you can never fly through; the plane is forced to violently pull up or dive straight down to avoid it.

[GRAPH REQUIRED — FUNCTION WITH ALL FEATURES: y-intercept, x-intercept, turning point, vertical and horizontal asymptotes]

## 3. Worked Examples

**Worked Example 1: Finding Intercepts Algebraically**
**Question:** Given $f(x) = x^2 - 5x + 6$, find the coordinates of the x-intercepts and the y-intercept.
**Reasoning & Steps:**
1. A y-intercept happens when the input $x$ is exactly $0$.
2. Plug in $0$: $f(0) = (0)^2 - 5(0) + 6 = 6$.
3. The coordinate is $(0, 6)$.
4. An x-intercept happens when the output $y$ (or $f(x)$) is exactly $0$.
5. Set the whole equation to zero: $0 = x^2 - 5x + 6$.
6. This is a quadratic equation. Factorise it: $0 = (x - 2)(x - 3)$.
7. The solutions are $x = 2$ and $x = 3$.
**Conclusion:** The y-intercept is $(0, 6)$. The x-intercepts are $(2, 0)$ and $(3, 0)$.

**Worked Example 2: Locating Asymptotes**
**Question:** Find the equations of the vertical and horizontal asymptotes of $g(x) = \frac{3x - 1}{x + 2}$.
**Reasoning & Steps:**
1. **Vertical Asymptotes** occur where the machine breaks (domain restrictions). Where does the denominator equal zero?
2. $x + 2 = 0 \implies x = -2$. The vertical asymptote is the vertical line $x = -2$.
3. **Horizontal Asymptotes** define the "long-term behaviour." What happens as $x$ gets infinitely huge?
4. If $x$ is a billion, the $-1$ on top and $+2$ on bottom are essentially meaningless. The function behaves like $\frac{3x}{x}$.
5. The $x$'s cancel out, leaving just $3$.
6. Therefore, as $x$ goes to infinity, the output levels off at $y = 3$.
**Conclusion:** Vertical asymptote is $x = -2$. Horizontal asymptote is $y = 3$.

**Worked Example 3: Extracting Equations from Graph Features**
**Question:** A quadratic function $y = ax^2 + bx + c$ has a y-intercept of $4$ and x-intercepts at $x = 1$ and $x = 4$. Find the values of $a, b,$ and $c$.
**Reasoning & Steps:**
1. You are given the intercepts, so use the factored form of a quadratic: $y = a(x - p)(x - q)$.
2. The x-intercepts are $1$ and $4$, so plug them in: $y = a(x - 1)(x - 4)$.
3. Now we need to find $a$. We haven't used the y-intercept yet. The coordinate is $(0, 4)$.
4. Substitute $x = 0$ and $y = 4$ into our equation: $4 = a(0 - 1)(0 - 4)$.
5. $4 = a(-1)(-4)$
6. $4 = 4a \implies a = 1$.
7. Now rewrite the equation: $y = 1(x - 1)(x - 4)$.
8. Expand it to find $b$ and $c$: $y = x^2 - 4x - 1x + 4 = x^2 - 5x + 4$.
**Conclusion:** $a = 1$, $b = -5$, $c = 4$.

## 4. Exam-Style Example
**Question:** The function $f(x) = \frac{ax + b}{cx - 4}$ has a vertical asymptote at $x = 2$ and a horizontal asymptote at $y = 3$. The graph passes through the origin. Determine the values of $a, b,$ and $c$.
**Solution:**
Break the problem down feature by feature.
**Feature 1: Vertical Asymptote at $x = 2$.**
This means the denominator is zero when $x = 2$.
$c(2) - 4 = 0$
$2c = 4 \implies c = 2$.
The function is now $f(x) = \frac{ax + b}{2x - 4}$.

**Feature 2: Horizontal Asymptote at $y = 3$.**
For rational functions where the highest power of $x$ is the same on top and bottom, the horizontal asymptote is the ratio of the leading coefficients.
Here, it is $\frac{a}{c}$.
We know $c = 2$ and the asymptote is $y = 3$.
$\frac{a}{2} = 3 \implies a = 6$.
The function is now $f(x) = \frac{6x + b}{2x - 4}$.

**Feature 3: Passes through the origin.**
This means the coordinate $(0, 0)$ works in the equation.
$0 = \frac{6(0) + b}{2(0) - 4}$
$0 = \frac{b}{-4}$
Multiply both sides by $-4$: $0 = b$.
The values are $a = 6, b = 0, c = 2$.

## 5. What Students Get Wrong
- **Writing asymptotes as numbers instead of equations:** An asymptote is a line. If the vertical asymptote is at 5, and you write "5", IB will mark it wrong. You must write the equation of the line: $x = 5$. Horizontal asymptotes must be written as $y = \text{number}$.
- **Confusing long-term behaviour with domain restrictions:** Vertical asymptotes happen because of illegal inputs (dividing by zero). Horizontal asymptotes happen because of extreme inputs (infinity). Do not mix up the methods for finding them.
- **Thinking a graph can NEVER cross a horizontal asymptote:** A graph can cross a horizontal asymptote in the middle. The horizontal asymptote only dictates the behaviour at the extreme left and right ends of the graph ($x \to \pm\infty$). It is a long-term trend, not an unbreakable wall. Vertical asymptotes, however, are unbreakable.