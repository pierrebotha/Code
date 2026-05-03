# CHAPTER 2 — STRAIGHT LINES & LINEAR FUNCTIONS

## 1. Plain-English Explanation
A linear function is the simplest machine in IB Math. It has one defining characteristic: a constant rate of change. This means that for every single step you take forward on the x-axis, the machine moves the exact same amount up or down on the y-axis. It never speeds up or slows down.

When you see $y = mx + c$, don't just see letters.
- $c$ is your starting point. It's the output when the input is zero (the y-intercept).
- $m$ is your movement. It tells you exactly how much the output changes for every single jump in the input.

If you understand that $m$ is just "how fast is the y-value changing," you can solve almost any linear problem.

## 2. Visual Intuition
A straight line graph is a visual staircase. The "gradient" ($m$) is simply the steepness of that staircase. If $m$ is positive, the stairs go up. If $m$ is negative, they go down. If $m$ is a large number like 10, the stairs are dangerously steep. If $m$ is a fraction like $1/5$, it's a gentle ramp.

Parallel lines are staircases with the exact same steepness; they will never crash into each other. Perpendicular lines hit at exactly 90 degrees. Their gradients are "negative reciprocals"—meaning if one goes up by 2/3, the other goes down by 3/2.

[GRAPH REQUIRED — TWO PARALLEL LINES AND ONE PERPENDICULAR LINE]

## 3. Worked Examples

**Worked Example 1: Finding the Equation from Two Points**
**Question:** A line passes through $(2, 5)$ and $(6, 17)$. Find the equation of the line.
**Reasoning & Steps:**
1. To write the equation of a line, you always need two things: the gradient ($m$) and a starting point ($c$).
2. First, find $m$. The formula is "change in y divided by change in x".
3. Change in y: $17 - 5 = 12$. The graph moved up 12 units.
4. Change in x: $6 - 2 = 4$. The graph moved right 4 units.
5. $m = \frac{12}{4} = 3$. This means for every 1 step right, it goes up 3.
6. Now, use the equation $y = mx + c$ and plug in one of your points to find $c$. Let's use $(2, 5)$.
7. $5 = 3(2) + c$
8. $5 = 6 + c$, so $c = -1$.
**Conclusion:** The equation is $y = 3x - 1$.

**Worked Example 2: The Perpendicular Condition**
**Question:** Find the equation of the line perpendicular to $y = \frac{1}{2}x + 4$ that passes through the point $(3, -2)$.
**Reasoning & Steps:**
1. "Perpendicular" is a mathematical code word. It means the new line's gradient is the negative reciprocal of the old one.
2. The old gradient is $\frac{1}{2}$.
3. Flip the fraction to get $\frac{2}{1}$ (which is 2), and change the sign to make it negative. The new gradient is $-2$.
4. We now know our new line is $y = -2x + c$. We don't care about the $+4$ from the old line; that was its starting point, not ours.
5. We need to find *our* starting point, $c$. The problem says our line passes through $(3, -2)$. Plug these coordinates in.
6. $-2 = -2(3) + c$
7. $-2 = -6 + c$, so $c = 4$.
**Conclusion:** The equation of the perpendicular line is $y = -2x + 4$.

**Worked Example 3: Interpreting Linear Models**
**Question:** The cost to rent a car is modelled by the function $C(d) = 0.15d + 45$, where $C$ is the cost in dollars and $d$ is the distance driven in kilometres. Interpret the meaning of the numbers $0.15$ and $45$ in this context.
**Reasoning & Steps:**
1. This is $y = mx + c$ disguised in a real-world scenario.
2. The $c$ value is $45$. This is the "starting point" or the y-intercept. In real terms, if you drive $0$ kilometres, you plug in $d = 0$ and the cost is $\$45$. This is the fixed flat fee just to rent the car.
3. The $m$ value (gradient) is $0.15$. The gradient is a rate of change. It tells you how much $y$ changes for every 1 unit of $x$.
4. The units of $x$ are kilometres. The units of $y$ are dollars. Therefore, the cost increases by $\$0.15$ for every additional $1$ kilometre driven.
**Conclusion:** The $45$ represents the initial flat rental fee. The $0.15$ represents the per-kilometre cost.

## 4. Exam-Style Example
**Question:** Line $L_1$ has the equation $3x - 4y = 12$. Line $L_2$ is parallel to $L_1$ and passes through the origin. Find the coordinates of the point where $L_2$ intersects the line $x = 8$.
**Solution:**
First, we cannot easily read the gradient from $3x - 4y = 12$. We must rearrange it into $y = mx + c$ form.
$3x - 12 = 4y$
$y = \frac{3}{4}x - 3$
The gradient of $L_1$ is $\frac{3}{4}$.
Since $L_2$ is parallel, it has the exact same gradient: $m = \frac{3}{4}$.
$L_2$ passes through the origin $(0,0)$. This means its y-intercept, $c$, is $0$.
The equation for $L_2$ is $y = \frac{3}{4}x$.
The question asks where $L_2$ intersects the vertical line $x = 8$. This means we just need the y-coordinate when $x = 8$.
Substitute $x = 8$ into $L_2$:
$y = \frac{3}{4}(8) = 6$.
The coordinates of the intersection point are $(8, 6)$.

## 5. What Students Get Wrong
- **Failing to rearrange into $y = mx + c$:** If IB gives you $2x + 5y = 10$, the gradient is NOT 2. You must isolate $y$ first to find the true gradient. In this case, $y = -\frac{2}{5}x + 2$, so the gradient is $-\frac{2}{5}$.
- **Mixing up x and y coordinates when finding the gradient:** The formula is $\frac{y_2 - y_1}{x_2 - x_1}$ (rise over run). Students constantly flip this and calculate $\frac{x_2 - x_1}{y_2 - y_1}$, which gives the complete wrong answer.
- **Assuming perpendicular lines intersect at the y-intercept:** Just because lines are perpendicular does not mean they share the same $c$ value. They only share a relationship between their gradients.