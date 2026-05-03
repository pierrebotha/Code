# CHAPTER 12 — EXAM STRATEGY & APPLICATION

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