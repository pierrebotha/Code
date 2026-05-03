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
