# CHAPTER 11 — SOLVING EQUATIONS (FUNCTION-BASED)

## 1. Plain-English Explanation
In lower-level math, solving an equation meant isolating $x$. In IB HL Math, you will encounter equations that are physically impossible to solve with algebra. For instance, $e^x = x + 3$. You cannot isolate $x$ here. If you try logarithms, you trap the other $x$. If you try dividing, you ruin the exponential.

This chapter teaches you that equations are not just algebraic puzzles; they are collisions between functions.
To solve $f(x) = g(x)$, you are simply looking for the exact moment where the $f$ machine and the $g$ machine output the exact same number. You have two methods:
1. **Algebraic Solutions:** Used when both functions belong to the same family (e.g., two quadratics, or two logarithms).
2. **Graphical Solutions:** Used when functions belong to different families (e.g., a trig function and a linear function), or when the exam explicitly says "use your GDC."

## 2. Visual Intuition
Picture two completely different rollercoasters built on the same grid.
Solving $f(x) = g(x)$ is asking: "At what horizontal distance (x-value) do these two tracks intersect?"
Solving $f(x) = 0$ is asking: "At what horizontal distance does the track hit the ground?"

If you move everything to one side algebraically to create $f(x) - g(x) = 0$, you are visually creating a brand new rollercoaster track, and you just have to find where it hits the ground.

[GRAPH REQUIRED — TWO INTERSECTING FUNCTIONS WITH INTERSECTION POINTS HIGHLIGHTED]

## 3. Worked Examples

**Worked Example 1: The Algebraic Approach (Same Family)**
**Question:** Solve exactly for $x$: $\ln(2x) + \ln(x - 3) = \ln(8)$.
**Reasoning & Steps:**
1. These are all logarithms, so we can solve this algebraically.
2. First, compress the left side into a single logarithm using log laws. Addition outside means multiplication inside.
3. $\ln(2x(x - 3)) = \ln(8)$.
4. $\ln(2x^2 - 6x) = \ln(8)$.
5. Since we have $\ln(\text{something}) = \ln(\text{something})$, the arguments must be equal. Drop the logs.
6. $2x^2 - 6x = 8$.
7. This is a quadratic. Move everything to one side: $2x^2 - 6x - 8 = 0$.
8. Divide by 2: $x^2 - 3x - 4 = 0$.
9. Factorise: $(x - 4)(x + 1) = 0 \implies x = 4, x = -1$.
10. **CRITICAL CHECK:** You must check original domain restrictions. If $x = -1$, the original equation has $\ln(-2)$, which is undefined. We must reject $x = -1$.
**Conclusion:** $x = 4$ is the only solution.

**Worked Example 2: The Graphical Substitution (Hidden Quadratics)**
**Question:** Solve $e^{2x} - 5e^x + 6 = 0$.
**Reasoning & Steps:**
1. This looks exponential, but structurally, it is a quadratic in disguise.
2. Notice that $e^{2x}$ is the exact same as $(e^x)^2$.
3. The equation is actually $(e^x)^2 - 5(e^x) + 6 = 0$.
4. Use a dummy variable. Let $u = e^x$.
5. Substitute: $u^2 - 5u + 6 = 0$.
6. Factorise the simple quadratic: $(u - 2)(u - 3) = 0$.
7. The solutions for $u$ are $u = 2$ and $u = 3$.
8. Swap $e^x$ back in: $e^x = 2$ and $e^x = 3$.
9. Solve for $x$ using natural logs: $x = \ln(2)$ and $x = \ln(3)$.
**Conclusion:** $x = \ln(2)$ and $x = \ln(3)$.

**Worked Example 3: Solving via GDC (Different Families)**
**Question:** Find the number of solutions to the equation $x^3 - 4x = \cos(x)$.
**Reasoning & Steps:**
1. We have a polynomial on the left and a trigonometric function on the right. Algebra will fail here.
2. We must use the graphical method.
3. Define two functions: $Y1 = x^3 - 4x$ and $Y2 = \cos(x)$.
4. Graph both on your GDC. Ensure your calculator is in Radian mode (always use radians in calculus and functions unless degrees are specified).
5. Adjust the window so you can clearly see the intersections.
6. Count how many times the two graphs physically cross each other.
**Conclusion:** By observing the graph, there are 3 distinct points of intersection. Therefore, there are 3 solutions.

## 4. Exam-Style Example
**Question:** Let $f(x) = x^2 - 1$ and $g(x) = \frac{3}{x}$. Find the coordinates of the points where the graphs of $f$ and $g$ intersect, and hence solve the inequality $f(x) < g(x)$.
**Solution:**
To find the intersections, set the functions equal:
$x^2 - 1 = \frac{3}{x}$
Multiply by $x$ to clear the fraction: $x^3 - x = 3$.
$x^3 - x - 3 = 0$.
This is a cubic equation without an obvious integer root. Use your GDC's root-finding tool (or intersect tool).
Graph $Y1 = x^2 - 1$ and $Y2 = 3/x$. Find the intersection.
There is one intersection at $x \approx 1.67$.
The y-coordinate is $y = \frac{3}{1.67} \approx 1.80$.
Coordinate: $(1.67, 1.80)$.

To solve the inequality $f(x) < g(x)$, we are looking for the x-intervals where the parabola ($f$) is drawn physically lower than the rational curve ($g$).
Look at the graph.
The rational function has a vertical asymptote at $x = 0$.
For $x < 0$, the rational function is entirely negative, while the parabola is mostly positive. $f(x) > g(x)$ here, which we don't want.
Between $x = 0$ and $x = 1.67$, the rational function shoots up from positive infinity and curves down. The parabola is below it. Here, $f(x) < g(x)$.
After $x = 1.67$, the parabola shoots upward faster than the rational curve, so $f(x) > g(x)$.
Therefore, $f(x) < g(x)$ occurs only between the asymptote and the intersection point.
Solution: $0 < x < 1.67$.

## 5. What Students Get Wrong
- **Attempting algebra on mixed-family equations:** Spending 10 minutes trying to isolate $x$ in $x = \sin(x)$ is a complete waste of exam time. If the families are mixed, reach for the calculator immediately.
- **Forgetting to check the original domain:** As seen in Example 1, algebraic methods can generate mathematical "ghosts"—answers that work in the final factored equation but crash the original equation. If you have logs or fractions, you MUST test your final answers against the original domain.
- **Losing the $\pm$ in hidden quadratics:** If you use $u$-substitution and get $u^2 = 9$, then $u = 3$ and $u = -3$. If $u$ was $x^2$, then $x^2 = 3$ and $x^2 = -3$. (The second one has no real solutions, but you must show you considered it).