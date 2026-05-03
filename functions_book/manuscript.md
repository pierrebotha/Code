# CHAPTER 1 — WHAT A FUNCTION REALLY IS

## CONCEPT 1: AN INTUITIVE EXPLANATION OF FUNCTIONS

### 1. Plain-English Explanation
A function is not some abstract mathematical mystery. Think of it as a predictable machine. You feed it a number (the input), it does some work, and it spits out exactly one number (the output).

The key phrase here is *exactly one*. If you put the number 3 into the machine and it spits out an 8 and a 14, the machine is broken. In math terms, it’s a "relation," but it’s not a function. IB questions will test whether you understand this strict reliability. If an input gives you multiple outputs, it fails the test.

### 2. Visual Intuition
When you look at a graph, you are just looking at a visual record of what the machine did. The x-axis is everything you put in. The y-axis is everything that came out. If a rule is a function, any x-value you pick will only have one corresponding y-value directly above or below it. This is why the "Vertical Line Test" works. If a vertical line hits the graph twice, your machine just spat out two answers for one input. It’s broken.

[GRAPH REQUIRED — FUNCTION FAILING VERTICAL LINE TEST, e.g., x = y^2]

### 3. Worked Examples

**Worked Example 1: The Algebraic Test**
**Question:** Determine if the equation $y^2 = x + 4$ represents a function of $x$.
**Reasoning & Steps:**
1. You need to see if one $x$ gives exactly one $y$. Let's rearrange to isolate $y$, because $y$ is our output.
2. Square rooting both sides gives $y = \pm\sqrt{x + 4}$.
3. Notice the $\pm$. If you input $x = 5$, you get $y = \pm\sqrt{9}$, which means $y = 3$ AND $y = -3$.
4. Because one input gave two outputs, the machine is broken.
**Conclusion:** This is not a function.

**Worked Example 2: Function Notation Translation**
**Question:** Given $f(x) = 2x^2 - 3x$, evaluate $f(-4)$.
**Reasoning & Steps:**
1. Function notation $f(x)$ just means "the output when the input is $x$." $f(-4)$ means "what comes out when I plug in $-4$?"
2. Whenever you substitute a negative number, use brackets. If you miss this step, IB will penalise you every time you mess up the sign.
3. Calculate: $f(-4) = 2(-4)^2 - 3(-4)$.
4. Evaluate exponents first: $(-4)^2 = 16$. So, $2(16) - 3(-4)$.
5. Multiply: $32 - (-12) = 32 + 12 = 44$.
**Conclusion:** $f(-4) = 44$. The machine took in $-4$ and spat out $44$.

**Worked Example 3: Working Backwards**
**Question:** If $g(x) = \frac{12}{x - 2}$, find the value of $x$ when $g(x) = 4$.
**Reasoning & Steps:**
1. Read the question carefully. They are not asking you to plug in $4$. They are telling you the *output* is $4$ and asking what *input* caused it.
2. Set the entire function equal to 4: $4 = \frac{12}{x - 2}$.
3. Multiply both sides by $(x - 2)$ to clear the fraction. Do not guess and check. $4(x - 2) = 12$.
4. Divide both sides by 4: $x - 2 = 3$.
5. Add 2: $x = 5$.
**Conclusion:** The input $x = 5$ produces the output $4$.

### 4. Exam-Style Example
**Question:** A relation is defined by the set of ordered pairs $\{(2, 5), (3, 7), (4, a), (2, 9)\}$. Explain why this relation cannot be a function, regardless of the value of $a$.
**Solution:**
In a set of coordinates, the first number is the input and the second is the output. Look at the inputs. We have an input of $2$ giving an output of $5$, and later, an input of $2$ giving an output of $9$. Because the input $2$ maps to more than one output, the relation fails the definition of a function. The value of $a$ doesn't matter because the rule is already broken by the input of $2$.

### 5. What Students Get Wrong
- **Treating $f(x)$ as multiplication:** Students constantly think $f(x)$ means "$f$ times $x$". It does not. $f$ is the name of the machine. $x$ is what you put inside it. You cannot "divide by $f$".
- **Dropping the negative when squaring:** Writing $-3^2 = 9$ is mathematically incorrect and your calculator will tell you it is $-9$. You must write $(-3)^2 = 9$.


## CONCEPT 2: DOMAIN AND RANGE (DECISION-BASED THINKING)

### 1. Plain-English Explanation
Domain and range sound like complicated academic terms. They aren't.
- **Domain** is simply the VIP list of numbers allowed to enter the function machine.
- **Range** is the list of all possible numbers the machine can possibly spit out.

You do not memorise domain and range. You *decide* what they are by looking for danger. In IB Math, the domain is "all real numbers" *unless* a number breaks the math. What breaks math? Dividing by zero and taking the even root (like a square root) of a negative number. When you are asked for the domain, you are really being asked: "What numbers will cause this machine to crash?"

### 2. Visual Intuition
Graphically, domain is how far left and right the graph reaches. Range is how far up and down it goes. If a graph abruptly stops on the left, that means numbers past that point are not on the VIP list (they aren't in the domain). If a graph never dips below the x-axis, its range is strictly positive.

[GRAPH REQUIRED — SQUARE ROOT FUNCTION y = sqrt(x-2)]

### 3. Worked Examples

**Worked Example 1: The Denominator Trap**
**Question:** Find the domain of $h(x) = \frac{2x + 1}{x - 5}$.
**Reasoning & Steps:**
1. Ask yourself: "What breaks this math?" You cannot divide by zero.
2. Therefore, the bottom of the fraction cannot equal zero.
3. Write this as a mathematical statement: $x - 5 \neq 0$.
4. Solve it like a normal equation: $x \neq 5$.
**Conclusion:** The domain is all real numbers, $x \neq 5$. Any other number works perfectly fine.

**Worked Example 2: The Square Root Trap**
**Question:** Find the domain of $p(x) = \sqrt{3x + 12}$.
**Reasoning & Steps:**
1. Ask yourself: "What breaks a square root?" You cannot square root a negative number and get a real result.
2. Therefore, the stuff *inside* the square root must be zero or positive.
3. Write this as an inequality: $3x + 12 \geq 0$.
4. Solve it: $3x \geq -12$, which means $x \geq -4$.
**Conclusion:** The domain is $x \in \mathbb{R}, x \geq -4$. If you plug in $-5$, the machine crashes.

**Worked Example 3: Finding Range from a Graph's Behaviour**
**Question:** Determine the range of $f(x) = x^2 + 3$.
**Reasoning & Steps:**
1. Range is about outputs. Instead of algebra, think about the behaviour of $x^2$.
2. What is the smallest value $x^2$ can ever be? When you square any real number, the lowest possible result is $0$.
3. If the minimum value of $x^2$ is $0$, then the minimum value of $x^2 + 3$ must be $0 + 3 = 3$.
4. Can it get bigger? Yes, infinitely big.
**Conclusion:** The range is $y \geq 3$.

### 4. Exam-Style Example
**Question:** State the domain of the function $f(x) = \frac{5}{\sqrt{10 - 2x}}$.
**Solution:**
This question combines both traps. We have a square root AND a denominator.
Normally, the inside of a square root must be $\geq 0$. However, because this square root is in the denominator, it cannot equal zero either, otherwise we divide by zero.
Therefore, the inside must be *strictly greater than* zero.
$10 - 2x > 0$
$10 > 2x$
$5 > x$ or $x < 5$.
The domain is $x < 5$.

### 5. What Students Get Wrong
- **Flipping the inequality sign:** When solving for domain, if you divide by a negative number, you MUST flip the inequality sign. IB examiners know you will forget this and they design questions specifically to catch you.
- **Assuming range is always all real numbers:** Students often calculate domain perfectly but guess the range. You have to actively think about the maximum or minimum possible outputs.
- **Using strict inequalities incorrectly:** Writing $x > 0$ when the square root is in the numerator, instead of $x \geq 0$. Zero is a perfectly fine output for a square root.


## CONCEPT 3: GRAPH MEANING (WHAT GRAPHS REPRESENT)

### 1. Plain-English Explanation
A graph is not just a squiggly line on a grid. It is an infinite database of coordinates. Every single point on that line represents an input and its corresponding output. When IB asks you to find where two graphs intersect, they are not asking an abstract geometry question. They are asking: "At what exact input do these two different machines spit out the exact same output?"

If you view a graph as just a shape, you will struggle. If you view it as millions of $(x, y)$ pairs where $y = f(x)$, you will have total control.

### 2. Visual Intuition
Think of a graph as a trail left behind by a moving particle. The $x$-axis tells you the time, and the $y$-axis tells you the height. When the graph crosses the $x$-axis (the x-intercept), the output is zero. When it crosses the $y$-axis (the y-intercept), the input is zero.

[GRAPH REQUIRED — FUNCTION WITH CLEAR X AND Y INTERCEPTS]

### 3. Worked Examples

**Worked Example 1: Reading the Intercepts**
**Question:** The graph of $y = f(x)$ passes through the points $(0, 4)$ and $(3, 0)$. Evaluate $f(0)$ and find the value of $x$ such that $f(x) = 0$.
**Reasoning & Steps:**
1. The question asks for $f(0)$. This means "what is the output when the input is 0?". Look at the coordinate where $x = 0$.
2. The coordinate is $(0, 4)$. Therefore, $f(0) = 4$. This is the y-intercept.
3. The next part asks for $x$ when $f(x) = 0$. This means "what input gives an output of 0?".
4. Look at the coordinate where $y = 0$. It is $(3, 0)$.
**Conclusion:** $f(0) = 4$, and when $f(x) = 0$, $x = 3$. This is the x-intercept.

**Worked Example 2: Comparing Two Functions Graphically**
**Question:** Using a graph, how would you solve $g(x) > h(x)$?
**Reasoning & Steps:**
1. Translate the math into plain English. This statement asks: "For what inputs (x-values) is the output of machine $g$ larger than the output of machine $h$?"
2. On a graph, "larger output" simply means "physically higher up."
3. You need to find the sections where the line for $g(x)$ is drawn above the line for $h(x)$.
4. The solutions will be the $x$-intervals where this occurs.
**Conclusion:** Identify the points of intersection first. Then, pick the interval on the $x$-axis where the $g(x)$ curve sits visually higher than the $h(x)$ curve.

**Worked Example 3: The Meaning of Asymptotes on a Graph**
**Question:** A graph approaches the vertical line $x = 2$ but never touches it. What does this mean algebraically for the function $f(x)$?
**Reasoning & Steps:**
1. An asymptote is a visual representation of a mathematical restriction. It is a brick wall that the graph cannot cross.
2. If the graph cannot touch $x = 2$, it means the input $x = 2$ is not allowed in the function.
3. Why wouldn't it be allowed? Most commonly in IB, it means plugging in $x = 2$ causes a division by zero.
**Conclusion:** It means $x = 2$ is not in the domain of $f(x)$, likely because it creates a zero in the denominator of the function's equation.

### 4. Exam-Style Example
**Question:** The functions $f(x) = x^2 - 4x$ and $g(x) = 5$ are shown on a set of axes. Find the coordinates of the points where $f(x) = g(x)$ and interpret what this means.
**Solution:**
To find where $f(x) = g(x)$, we set the equations equal to each other:
$x^2 - 4x = 5$
Rearrange to form a standard quadratic equation:
$x^2 - 4x - 5 = 0$
Factorise:
$(x - 5)(x + 1) = 0$
The inputs are $x = 5$ and $x = -1$.
To find the coordinates, we need the outputs. Since they intersect at $g(x) = 5$, the outputs must be $5$.
Coordinates are $(5, 5)$ and $(-1, 5)$.
Interpretation: These are the exact two points on the graph where the quadratic curve physically intersects the horizontal line $y = 5$. At these specific inputs, both machines produce the identical output of $5$.

### 5. What Students Get Wrong
- **Confusing inputs and outputs on the graph:** When asked to solve $f(x) = 3$ graphically, students often look at $x = 3$ on the horizontal axis. You must look at $y = 3$ on the vertical axis and read across to find the curve.
- **Writing coordinates backwards:** X comes before Y. Input comes before output. If the y-intercept is $7$, the coordinate is $(0, 7)$, not $(7, 0)$. IB will mark $(7, 0)$ completely wrong.
- **Solving algebraically when asked to use the graph:** If an IB question says "Hence, use your graph to solve...", and you use algebra, you will receive zero marks. You must show how the visual intersection gives you the answer.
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
- **Assuming perpendicular lines intersect at the y-intercept:** Just because lines are perpendicular does not mean they share the same $c$ value. They only share a relationship between their gradients.# CHAPTER 3 — DOMAIN, RANGE & FUNCTION RESTRICTIONS

## 1. Plain-English Explanation
We introduced domain and range in Chapter 1, but now we must master the restrictions. Domain is the set of allowed inputs. Range is the set of possible outputs.

In IB Math, finding the domain is almost entirely an exercise in looking for "illegal moves." There are three major illegal moves you must train yourself to spot immediately:
1. **The Denominator Trap:** You cannot divide by zero. Ever. If there is an $x$ in the bottom of a fraction, you must ensure that bottom piece never hits zero.
2. **The Even Root Trap:** You cannot take a square root (or 4th root, etc.) of a negative number and get a real result. The stuff *inside* the root must be zero or positive.
3. **The Logarithm Trap:** You cannot take the log of zero or a negative number. The inside of a log must be *strictly greater* than zero.

If you don't see any of these three traps, the domain is generally all real numbers ($x \in \mathbb{R}$).

Finding the range is harder. You have to picture the graph, or think logically about the maximum and minimum limits of the equation.

## 2. Visual Intuition
When a domain restriction occurs because of a denominator, you get a "vertical asymptote" — an invisible vertical wall on the graph that the function can never touch. The graph will bend and curve aggressively to avoid it.

When a domain restriction occurs because of a square root or logarithm, the graph simply ceases to exist in that region. It looks like it was chopped off with a knife.

[GRAPH REQUIRED — RATIONAL FUNCTION SHOWING VERTICAL ASYMPTOTE, e.g., y = 1/(x-3)]

## 3. Worked Examples

**Worked Example 1: The Combined Domain Trap**
**Question:** Find the domain of $f(x) = \frac{\sqrt{x - 2}}{x - 5}$.
**Reasoning & Steps:**
1. Scan for traps. We have a square root AND a denominator. We must satisfy both restrictions simultaneously.
2. Trap 1 (Square Root): The inside must be $\geq 0$. So, $x - 2 \geq 0$, which means $x \geq 2$.
3. Trap 2 (Denominator): The bottom cannot be zero. So, $x - 5 \neq 0$, which means $x \neq 5$.
4. Now, combine the rules. The inputs must be greater than or equal to 2, but they are absolutely not allowed to be 5.
**Conclusion:** The domain is $x \geq 2, x \neq 5$.

**Worked Example 2: Determining Range from Algebraic Structure**
**Question:** State the range of $g(x) = 4 - |x + 1|$.
**Reasoning & Steps:**
1. Range is about outputs ($y$-values). Look at the core structure of the function.
2. The absolute value function, $|x + 1|$, will *always* output a positive number or zero. Its minimum value is $0$. It can go up to infinity.
3. So, you are starting with $4$ and subtracting a number that is $0$ or positive.
4. If you subtract $0$, you get $4$. This is the largest possible output.
5. If you subtract larger and larger positive numbers, the result gets smaller and smaller, heading towards negative infinity.
**Conclusion:** The maximum value is 4, and it can be any number lower than that. The range is $y \leq 4$.

**Worked Example 3: Domain of a Logarithm**
**Question:** Determine the domain of $h(x) = \ln(8 - 2x)$.
**Reasoning & Steps:**
1. Scan for traps. We see a natural logarithm ($\ln$).
2. The rule for logarithms is that the inside argument must be strictly positive. It cannot be negative, and it cannot be zero.
3. Set up the inequality: $8 - 2x > 0$.
4. Solve: $8 > 2x$.
5. Divide by 2: $4 > x$, which is the same as $x < 4$.
**Conclusion:** The domain is $x < 4$. If you try $x = 4$, you get $\ln(0)$, which breaks the calculator.

## 4. Exam-Style Example
**Question:** A function is defined as $f(x) = \frac{1}{\sqrt{x^2 - 9}}$. Find the domain of $f$.
**Solution:**
We have a square root in the denominator.
Normally, a square root requires the inside to be $\geq 0$.
However, because it's in the denominator, it cannot equal $0$.
Therefore, we require the inside to be strictly greater than zero:
$x^2 - 9 > 0$
This is a quadratic inequality. First, find the critical points by solving $x^2 - 9 = 0$.
$(x - 3)(x + 3) = 0 \implies x = 3, x = -3$.
Now, picture the graph of $y = x^2 - 9$. It is an upward-facing parabola (a "U" shape) crossing the x-axis at $-3$ and $3$.
We want the regions where this parabola is strictly above zero ($> 0$).
Looking at the U-shape, the curve is above the axis on the outer edges: to the left of $-3$ and to the right of $3$.
Therefore, the domain is $x < -3$ or $x > 3$.

## 5. What Students Get Wrong
- **Solving quadratic inequalities like linear ones:** In the exam example above, students often write $x^2 > 9$, so $x > \pm 3$. This is mathematically nonsensical. You MUST sketch the parabola or use a sign chart to solve quadratic inequalities.
- **Forgetting the difference between $\geq$ and $>$:** If a square root is in the numerator, the domain uses $\geq$. If it is in the denominator, it uses $>$. IB deliberately tests whether you know this distinction.
- **Guessing the range based on the domain limits:** Just because the domain stops at $x = 5$ does not mean the range stops at $y = 5$. You have to actively evaluate the function at those boundary points to see what the outputs are doing.# CHAPTER 4 — GRAPH FEATURES & INTERPRETATION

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
- **Thinking a graph can NEVER cross a horizontal asymptote:** A graph can cross a horizontal asymptote in the middle. The horizontal asymptote only dictates the behaviour at the extreme left and right ends of the graph ($x \to \pm\infty$). It is a long-term trend, not an unbreakable wall. Vertical asymptotes, however, are unbreakable.# CHAPTER 5 — FUNCTION TRANSFORMATIONS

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
- **Ignoring the strict order of operations:** Translations and stretches interact. If IB gives you a graph of $f(x)$ and asks you to graph $f(2x + 4)$, you must factor out the 2 first: $f(2(x + 2))$. The transformations are a compression by $1/2$ and a translation $2$ units left. It is NOT $4$ units left. # CHAPTER 6 — COMPOSITE FUNCTIONS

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
- **Ignoring domain restrictions from the inner function:** A composite function is an assembly line. If a number causes the FIRST machine $g(x)$ to explode, the assembly line stops. That number can never enter the domain of the composite function, even if the final equation looks like it would be fine.# CHAPTER 7 — INVERSE FUNCTIONS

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
- **Getting stuck on the algebra of rational inverses:** When isolating $y$ in a fraction (like Example 2), students panic when they get $xy$ and $y$ terms separated. You MUST collect all $y$ terms on one side and factor out the $y$. This is the only way forward.# CHAPTER 8 — QUADRATIC FUNCTIONS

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
- **Forgetting the $\pm$ when square rooting:** If $(x-3)^2 = 25$, students write $x - 3 = 5$, so $x = 8$. They completely forget the negative root: $x - 3 = -5$, so $x = -2$. You must include both.# CHAPTER 9 — RATIONAL FUNCTIONS

## 1. Plain-English Explanation
A rational function is simply a fraction where the numerator, the denominator, or both contain polynomials (like x's and x-squareds). They look intimidating, but their behaviour is entirely dictated by one simple truth: the denominator is boss.

The denominator dictates where the function breaks down. Wherever the denominator equals zero, you get a vertical asymptote—a strict domain restriction.
The numerator dictates when the output is zero. Wherever the numerator equals zero, you get an x-intercept.

Rational functions test your ability to handle fractions algebraically and your understanding of limits—what happens to a fraction when the pieces inside it get infinitely large or infinitely small.

## 2. Visual Intuition
Rational graphs are often split into distinct pieces separated by asymptotes. The most basic rational function, $y = \frac{1}{x}$, looks like two separate boomerangs residing in opposite corners of the graph. They are avoiding the x and y axes, which act as asymptotes.

When you deal with more complex rational functions like $y = \frac{ax+b}{cx+d}$, the graph still maintains this "split" nature, but the asymptotes are shifted left, right, up, or down. The curve clings to the asymptotes at its extremities but never crosses vertical ones.

[GRAPH REQUIRED — RATIONAL FUNCTION SHOWING SPLIT BRANCHES AND ASYMPTOTES]

## 3. Worked Examples

**Worked Example 1: Finding Asymptotes and Intercepts**
**Question:** Analyze the function $f(x) = \frac{2x - 6}{x + 4}$ to find its vertical asymptote, horizontal asymptote, x-intercept, and y-intercept.
**Reasoning & Steps:**
1. **Vertical Asymptote:** Set denominator to zero. $x + 4 = 0 \implies x = -4$.
2. **Horizontal Asymptote:** Look at the ratio of the leading terms because $x$ goes to infinity. $\frac{2x}{1x} = 2$. So, $y = 2$.
3. **x-intercept:** Set the numerator to zero (because a fraction equals zero only when its top equals zero). $2x - 6 = 0 \implies 2x = 6 \implies x = 3$. Coordinate: $(3, 0)$.
4. **y-intercept:** Plug in $x = 0$. $f(0) = \frac{2(0) - 6}{0 + 4} = \frac{-6}{4} = -1.5$. Coordinate: $(0, -1.5)$.
**Conclusion:** VA: $x = -4$, HA: $y = 2$, x-int: $(3, 0)$, y-int: $(0, -1.5)$.

**Worked Example 2: Solving Rational Equations**
**Question:** Solve for $x$: $\frac{3}{x - 1} + \frac{2}{x + 1} = \frac{5}{x^2 - 1}$.
**Reasoning & Steps:**
1. First, factor any quadratics in denominators. $x^2 - 1$ is a difference of squares: $(x - 1)(x + 1)$.
2. The equation is: $\frac{3}{x - 1} + \frac{2}{x + 1} = \frac{5}{(x - 1)(x + 1)}$.
3. The lowest common denominator is $(x - 1)(x + 1)$. Multiply every single term by this to clear all fractions.
4. $3(x + 1) + 2(x - 1) = 5$.
5. Expand and simplify: $3x + 3 + 2x - 2 = 5$.
6. $5x + 1 = 5 \implies 5x = 4 \implies x = \frac{4}{5}$.
7. **Crucial check:** Does $x = 4/5$ make any original denominator zero? No. So it is a valid solution.
**Conclusion:** $x = 0.8$.

**Worked Example 3: The Oblique (Slant) Asymptote**
**Question:** Find the equation of the oblique asymptote for $g(x) = \frac{x^2 - 3x + 5}{x - 1}$.
**Reasoning & Steps:**
1. An oblique asymptote occurs when the degree of the top is exactly one higher than the degree of the bottom ($x^2$ vs $x$).
2. To find it, you must perform algebraic long division (or synthetic division). Divide $x^2 - 3x + 5$ by $x - 1$.
3. $x$ goes into $x^2$ exactly $x$ times. Multiply $x(x - 1) = x^2 - x$. Subtract this to get $-2x + 5$.
4. $x$ goes into $-2x$ exactly $-2$ times. Multiply $-2(x - 1) = -2x + 2$. Subtract this to get a remainder of $3$.
5. The result is $x - 2 + \frac{3}{x - 1}$.
6. As $x$ goes to infinity, the fraction part $\frac{3}{x-1}$ vanishes to zero. The function behaves like the linear part $y = x - 2$.
**Conclusion:** The oblique asymptote is the line $y = x - 2$.

## 4. Exam-Style Example
**Question:** The function $f(x) = \frac{kx + 5}{2x - c}$ has a vertical asymptote at $x = 3$ and passes through the point $(1, 2)$. Find the values of $k$ and $c$, and determine the horizontal asymptote.
**Solution:**
Use the vertical asymptote to find $c$. The denominator must be zero when $x = 3$.
$2(3) - c = 0 \implies 6 = c$.
The function is now $f(x) = \frac{kx + 5}{2x - 6}$.

Use the given point $(1, 2)$ to find $k$. Plug in $x = 1$ and $f(x) = 2$.
$2 = \frac{k(1) + 5}{2(1) - 6}$
$2 = \frac{k + 5}{-4}$
Multiply by -4: $-8 = k + 5 \implies k = -13$.
The function is $f(x) = \frac{-13x + 5}{2x - 6}$.

To find the horizontal asymptote, take the ratio of the leading coefficients because the degrees are equal.
$y = \frac{-13}{2} = -6.5$.
The values are $c = 6, k = -13$, and the HA is $y = -6.5$.

## 5. What Students Get Wrong
- **Forgetting to check for extraneous solutions:** When solving rational equations, multiplying by variables can create "fake" solutions. If your algebra gives you $x = 2$, but the original equation had an $(x - 2)$ in the denominator, that solution is invalid. You must reject it.
- **Crossing vertical asymptotes:** A graph can cross a horizontal or oblique asymptote near the origin, but it can NEVER cross a vertical asymptote. Vertical asymptotes represent fundamental domain restrictions.
- **Incorrect horizontal asymptotes:** If the degree on the bottom is higher (e.g., $y = \frac{x}{x^2+1}$), the horizontal asymptote is always $y = 0$. Students mistakenly try to divide coefficients and invent lines that don't exist.# CHAPTER 10 — EXPONENTIAL & LOGARITHMIC FUNCTIONS

## 1. Plain-English Explanation
Exponential functions describe runaway growth or rapid decay. Unlike quadratics where the base changes ($x^2$), in exponentials, the base is constant and the exponent is the variable ($2^x$). This means the rate of change itself is changing rapidly.

A logarithm is simply the inverse of an exponential. If $2^3 = 8$, the exponential asks "2 to the power of 3 is what?" The logarithm asks the reverse: "2 to what power gives me 8?" (written as $\log_2 8 = 3$).

Logarithms were invented as a mathematical hack to bring variables down from the exponent so we can solve for them. When you see $e^x = 20$, the only way to rescue $x$ from the sky is to trap the whole equation in a logarithm: $\ln(e^x) = \ln(20)$, which simplifies to $x = \ln(20)$.

## 2. Visual Intuition
An exponential graph ($y = e^x$) looks like a runway taking off. It starts flat, hovering just above the x-axis (a horizontal asymptote at $y=0$), crosses the y-axis at 1, and then skyrockets vertically.

Because a logarithm ($y = \ln x$) is the inverse, its graph is the reflection. It starts buried deep down the y-axis (a vertical asymptote at $x=0$), crosses the x-axis at 1, and then slowly flattens out as it moves right.

[GRAPH REQUIRED — EXPONENTIAL y=e^x AND LOGARITHMIC y=ln(x) ON SAME AXES]

## 3. Worked Examples

**Worked Example 1: Solving Exponential Equations**
**Question:** Solve exactly for $x$: $5^{2x-1} = 125^{x+2}$.
**Reasoning & Steps:**
1. The trick here is recognizing that both bases belong to the same "family". 125 is a power of 5.
2. Rewrite 125 as $5^3$: $5^{2x-1} = (5^3)^{x+2}$.
3. Use exponent laws to multiply the powers on the right: $5^{2x-1} = 5^{3x+6}$.
4. Since the bases are identical, the exponents must be equal. Drop the bases entirely.
5. $2x - 1 = 3x + 6$.
6. Move the x's to one side: $-1 - 6 = 3x - 2x$.
7. $-7 = x$.
**Conclusion:** $x = -7$.

**Worked Example 2: Using Logarithms to Solve**
**Question:** Find the exact solution to $e^{2x} - 3 = 10$.
**Reasoning & Steps:**
1. Isolate the exponential term first. Never take a log while there is still clutter around the base.
2. Add 3: $e^{2x} = 13$.
3. Now, we need to rescue $2x$. The base is $e$, so use the natural logarithm ($\ln$). Take $\ln$ of both sides.
4. $\ln(e^{2x}) = \ln(13)$.
5. The $\ln$ and $e$ cancel each other out: $2x = \ln(13)$.
6. Divide by 2: $x = \frac{\ln(13)}{2}$.
**Conclusion:** $x = \frac{\ln(13)}{2}$. (Do not convert to decimals unless asked).

**Worked Example 3: Logarithm Laws**
**Question:** Write $2\ln(x) - \ln(x - 1)$ as a single logarithm.
**Reasoning & Steps:**
1. We must use the laws of logarithms. We cannot combine them while the $2$ is sitting in front of the first log.
2. Law 1: Bring the coefficient up as an exponent. $2\ln(x) \to \ln(x^2)$.
3. The expression is now $\ln(x^2) - \ln(x - 1)$.
4. Law 2: Subtracting logarithms means dividing their arguments.
5. Combine them: $\ln\left(\frac{x^2}{x - 1}\right)$.
**Conclusion:** $\ln\left(\frac{x^2}{x - 1}\right)$.

## 4. Exam-Style Example
**Question:** The mass of a radioactive substance decays according to the model $M(t) = 50e^{-0.04t}$, where $M$ is the mass in grams and $t$ is the time in days. Find the half-life of the substance (the time taken for the mass to halve).
**Solution:**
The initial mass is found when $t = 0$. $M(0) = 50e^0 = 50$ grams.
The half-life is the time $t$ when the mass is exactly half of the initial amount, which is 25 grams.
Set the equation equal to 25:
$25 = 50e^{-0.04t}$
Isolate the exponential by dividing by 50:
$0.5 = e^{-0.04t}$
To solve for $t$, take the natural log of both sides:
$\ln(0.5) = -0.04t$
Divide to isolate $t$:
$t = \frac{\ln(0.5)}{-0.04}$
Using a calculator, $t \approx 17.3$ days.
The math confirms the concept: the half-life depends purely on the decay rate ($-0.04$) and the ratio ($0.5$), not the starting amount.

## 5. What Students Get Wrong
- **Adding numbers to logarithms:** $\ln(A) + \ln(B) = \ln(A \times B)$. It is NOT $\ln(A + B)$. This is a fundamental error that ruins entire equations.
- **Trying to take the log of a negative number:** If an equation leads to $e^x = -5$, students will try to write $x = \ln(-5)$. This is impossible. An exponential function ($e^x$) can never produce a negative output. If you reach this step, write "No real solution".
- **Cancelling e incorrectly:** $e^{\ln(x)} = x$ is correct. However, $e^{2 + \ln(x)}$ is NOT $2 + x$. You must split the exponents first: $e^2 \times e^{\ln(x)} = e^2x$.# CHAPTER 11 — SOLVING EQUATIONS (FUNCTION-BASED)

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
- **Losing the $\pm$ in hidden quadratics:** If you use $u$-substitution and get $u^2 = 9$, then $u = 3$ and $u = -3$. If $u$ was $x^2$, then $x^2 = 3$ and $x^2 = -3$. (The second one has no real solutions, but you must show you considered it).# CHAPTER 12 — EXAM STRATEGY & APPLICATION

## 1. Plain-English Explanation
You can know every rule in this book and still fail the IB HL Math exam. Why? Because the exam doesn't test rules; it tests recognition.

An IB question is designed to disguise the actual math required. Your job is not just to compute; your job is to translate the examiner's code words into mathematical actions. Strategy is about reading a 7-mark question, identifying the "anchor points" (the clues hidden in the text), and knowing immediately which tools to pull from your toolbox.

This chapter bridges the gap between knowing the math and passing the test.

## 2. Visual Intuition
Think of an exam question as a locked door.
- The text of the question contains the shape of the keyhole.
- Your knowledge is the keyring.
- If you see the word "tangent," the key is derivative/gradient.
- If you see the word "intersection," the key is setting equations equal.
- If you see "maximum," the key is vertex or derivative.
You do not try every key; you look at the lock first.

[GRAPH REQUIRED — FLOWCHART OF EXAM QUESTION TO MATHEMATICAL TOOL]

## 3. Worked Examples

**Worked Example 1: Translating Examiner Code**
**Question:** A quadratic function $f(x)$ has a local minimum at $(3, -4)$ and passes through the origin. What three pieces of mathematical information are explicitly hidden in this sentence?
**Reasoning & Steps:**
1. Look for the mathematical code words.
2. **Code 1: "Local minimum at $(3, -4)$."** This tells you two things. First, it is a coordinate, so $f(3) = -4$.
3. Second, "minimum" means it is the vertex of the parabola. Therefore, the vertex form is $y = a(x - 3)^2 - 4$.
4. **Code 2: "Passes through the origin."** This is a coordinate. The origin is $(0,0)$. This means $f(0) = 0$.
5. With these three pieces of information, you can solve for any unknown in the equation.
**Conclusion:** The three facts are: Vertex is $(3, -4)$, equation is $y = a(x - 3)^2 - 4$, and $f(0) = 0$.

**Worked Example 2: The "Show That" Trap**
**Question:** Given $g(x) = \frac{2x - 1}{x + 3}$, show that the inverse function is $g^{-1}(x) = \frac{3x + 1}{2 - x}$.
**Reasoning & Steps:**
1. A "Show that" question means the answer is already given to you. You get ZERO marks for the answer. All marks are for the steps.
2. You cannot work backward from the answer. You must start at the beginning and logically arrive at their answer.
3. Write $y = \frac{2x - 1}{x + 3}$.
4. Swap variables: $x = \frac{2y - 1}{y + 3}$. (This gets 1 mark for method).
5. Multiply by denominator: $x(y + 3) = 2y - 1$.
6. Expand: $xy + 3x = 2y - 1$.
7. Collect $y$ terms on one side: $xy - 2y = -3x - 1$.
8. Factor out $y$: $y(x - 2) = -3x - 1$.
9. Isolate $y$: $y = \frac{-3x - 1}{x - 2}$.
10. The examiner's answer looks different. Multiply top and bottom by $-1$ to force it to match: $y = \frac{3x + 1}{2 - x}$.
**Conclusion:** You have shown every logical step without jumping to the conclusion.

**Worked Example 3: The Multi-Part Cascade**
**Question:** Part (a) asks you to find the domain of $f(x)$. Part (b) says "Hence, solve the equation $f(x) = 5$."
**Reasoning & Steps:**
1. The word "Hence" is an aggressive IB command. It means "Using ONLY the result from the previous part."
2. If you solve Part (b) using a completely new method and ignore Part (a), you will lose marks, even if the math is correct.
3. If Part (a) gave you a domain restriction of $x > 2$, and Part (b) gives you algebraic solutions of $x = 4$ and $x = -1$, you MUST explicitly state "Reject $x = -1$ due to domain."
**Conclusion:** Always link parts together. The exam is a story, not random isolated questions.

## 4. Exam-Style Example
**Question:** (Past Paper Style, 8 Marks)
Let $f(x) = \ln(x - 2)$ and $g(x) = \ln(x) + \ln(3)$.
(a) Find the domain of $f(x)$. (1 mark)
(b) Solve the equation $f(x) = g(x)$. (5 marks)
(c) State, with a reason, why your solution to (b) is valid. (2 marks)

**Solution:**
(a) The inside of the logarithm must be strictly positive. $x - 2 > 0 \implies x > 2$.
(b) Set them equal: $\ln(x - 2) = \ln(x) + \ln(3)$.
Use log laws to combine the right side: $\ln(x) + \ln(3) = \ln(3x)$.
Equation becomes: $\ln(x - 2) = \ln(3x)$.
Since both sides are a single natural log, drop the logs:
$x - 2 = 3x$.
Subtract $x$ from both sides: $-2 = 2x$.
Divide by 2: $x = -1$.
(c) Wait. Look at the solution from (b). $x = -1$.
Look at the domain from (a). $x > 2$.
Therefore, the solution $x = -1$ is INVALID because it falls outside the domain of $f(x)$. If we plug $x = -1$ into $f(x)$, we get $\ln(-3)$, which is undefined.
Therefore, there are no real solutions to the equation $f(x) = g(x)$.

## 5. What Students Get Wrong
- **Ignoring the word "Hence":** If you use a fresh method when the exam says "Hence", you score zero. If it says "Hence or otherwise", you can choose your method, but the "Hence" path is always intended to be faster.
- **Blanking out on multi-part questions:** If you can't do part (a), DO NOT skip part (b). Often, part (a) asks you to "Show that $k = 5$." If you can't prove it, just assume $k=5$ and use it to solve part (b). You will get full follow-through marks for the rest of the question.
- **Over-relying on the GDC:** If a question says "Find the exact value," and you write down $1.414$ from your calculator instead of $\sqrt{2}$, you lose marks. "Exact" means algebra, surds, fractions, and logarithms. It means keep your calculator in your bag.