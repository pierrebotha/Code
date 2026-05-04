# CHAPTER 11 — MATHEMATICAL INDUCTION

## OPENING

Mathematical Induction is the heavy artillery of IB Math HL. It is a highly formalised, recursive proof system used to prove that a statement is true for an infinite number of integers. It is not about discovering truth; it is about proving a structure. The IB examiners treat Induction questions like a strict legal contract. If you miss a single mandatory phrase or drop a step in the logic, they will withhold the marks, even if your algebra is perfect.

## CONCEPT 1: THE DOMINO EFFECT

### 1. Plain-English Explanation

Imagine an infinitely long line of dominoes. To prove that every single domino will fall, you only need to prove two things:

1. The first domino falls (The Base Case).

2. IF any particular domino falls, it is guaranteed to knock over the next one (The Inductive Step).
If you prove both, the logic chains infinitely. The first knocks over the second, the second knocks over the third, forever. In math, you prove it works for $n=1$. Then you ASSUME it works for $n=k$. Finally, you use that assumption to prove it MUST work for $n=k+1$.

### WHAT THE IB IS ACTUALLY TESTING

The IB is testing your ability to forcefully inject the $n=k$ assumption into the algebra of the $n=k+1$ step. If you manipulate the $k+1$ algebra but never actually use the $k$ assumption, your proof is completely invalid and you will lose at least 4 marks.

### EXAM RADAR

Induction questions are almost always 7-9 marks. They are free marks if you memorize the structural template. The algebra in the middle is the only variable part.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUAL OF INFINITE DOMINOES FALLING TO REPRESENT THE INDUCTION CHAIN REACTION]

### 3. Worked Examples

**Worked Example 1: The Base Case and Assumption Setup**
**Question:** Set up the induction proof to show that $\sum_{i=1}^{n} (2i-1) = n^2$ for $n \in \mathbb{Z}^+$.
**Reasoning & Steps:**

1. Let $P(n)$ be the proposition that $\sum_{i=1}^{n} (2i-1) = n^2$.

2. Step 1: Base Case ($n=1$).

3. LHS: $\sum_{i=1}^{1} (2i-1) = 2(1) - 1 = 1$.

4. RHS: $1^2 = 1$.

5. LHS = RHS, therefore $P(1)$ is true.

6. Step 2: Inductive Hypothesis.

7. "Assume $P(k)$ is true for some $k \in \mathbb{Z}^+$."

8. Write out the assumption explicitly: Assume $\sum_{i=1}^{k} (2i-1) = k^2$.
**Conclusion:** The setup must be written exactly like this. Missing the "for some $k$" will cost you a mark.

**Worked Example 2: The $k+1$ Step (Summation)**
**Question:** Complete the proof from Example 1.
**Reasoning & Steps:**

1. Step 3: Prove $P(k+1)$ is true. We need to show $\sum_{i=1}^{k+1} (2i-1) = (k+1)^2$.

2. Start with the LHS of $P(k+1)$: $\sum_{i=1}^{k+1} (2i-1)$.

3. Split the sum into the $k$-sum plus the $(k+1)$-th term:

   $= \sum_{i=1}^{k} (2i-1) + [2(k+1) - 1]$.

4. **THE CRITICAL INJECTION**: Substitute the assumption from Step 2 into the $k$-sum.

   $= k^2 + [2(k+1) - 1]$.

5. Now, use algebra to reach the target RHS.

   $= k^2 + 2k + 2 - 1$.
   $= k^2 + 2k + 1$.

6. Factorise: $= (k+1)^2$.

7. This matches the target RHS.
**Conclusion:** The proof is algebraically complete. The injection step is the most important line of the math.

**Worked Example 3: The Mandatory Final Statement**
**Question:** Write the concluding sentence for the induction proof.
**Reasoning & Steps:**

1. You cannot just stop at $= (k+1)^2$.

2. You must legally bind the logic.

3. Write: "Since $P(1)$ is true, and if $P(k)$ is true then $P(k+1)$ is true, by the principle of mathematical induction, $P(n)$ is true for all $n \in \mathbb{Z}^+$."

**Conclusion:** Memorize this sentence perfectly. It is the final mark on every induction question.

### 4. Exam-Style Example

**Question:** Prove by mathematical induction that for all $n \in \mathbb{Z}^+$, $\frac{d^n}{dx^n} (e^{3x}) = 3^n e^{3x}$.
**Solution:**
Let $P(n)$ be the proposition.
**Base case ($n=1$):**
LHS = $\frac{d}{dx} (e^{3x}) = 3e^{3x}$ (using chain rule).
RHS = $3^1 e^{3x} = 3e^{3x}$.
LHS = RHS, $P(1)$ is true.
**Assumption:**
Assume $P(k)$ is true for some $k \in \mathbb{Z}^+$.
Assume $\frac{d^k}{dx^k} (e^{3x}) = 3^k e^{3x}$.
**Inductive Step ($n=k+1$):**
We want to prove $\frac{d^{k+1}}{dx^{k+1}} (e^{3x}) = 3^{k+1} e^{3x}$.
LHS = $\frac{d^{k+1}}{dx^{k+1}} (e^{3x})$.
By definition of derivatives, the $(k+1)$-th derivative is the derivative of the $k$-th derivative:
$= \frac{d}{dx} \left( \frac{d^k}{dx^k} (e^{3x}) \right)$.
Inject the assumption:
$= \frac{d}{dx} \left( 3^k e^{3x} \right)$.
Since $3^k$ is a constant, pull it out:
$= 3^k \cdot \frac{d}{dx} (e^{3x})$.
$= 3^k \cdot (3e^{3x})$.
$= 3^{k+1} e^{3x}$.
This equals RHS.
**Conclusion:**
Since $P(1)$ is true, and $P(k) \Rightarrow P(k+1)$, by mathematical induction $P(n)$ is true for all $n \in \mathbb{Z}^+$.

### 5. What Students Get Wrong

- **Failing to use the assumption:** Doing 10 lines of complex algebra but never substituting the $P(k)$ equation into the $P(k+1)$ equation. This is fatal.

- **Working on both sides of $P(k+1)$:** Do not write LHS = RHS at the start of the $k+1$ step. Start with LHS, manipulate it, and show it transforms into RHS.

### WHERE STUDENTS LOSE MARKS

Skipping the final sentence or getting the phrasing wrong. Writing "It is true for $n=k+1$ so it is true for all $n$" will lose the communication mark.

## CONCEPT 2: INDUCTION TRAPS AND DIVISIBILITY

### 1. Plain-English Explanation

While summation induction is the most common, the IB will test induction on divisibility to ensure you truly understand the logic. Proving $f(n)$ is divisible by 5 means proving $f(n) = 5M$ for some integer $M$. The algebraic trick here is isolating the $P(k)$ assumption so you can substitute it cleanly into the $P(k+1)$ expression.

### WHAT THE IB IS ACTUALLY TESTING

The examiner is testing your ability to factor out a constant to reveal the structure of the assumption hidden inside the $k+1$ step. This requires high-level exponent and factorization control.

### EXAM RADAR

Divisibility induction heavily relies on exponent laws. If you cannot instantly convert $4^{k+1}$ into $4 \cdot 4^k$, you will not be able to complete the injection step.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUAL OF FACTORING A LARGE BLOCK INTO SMALLER MULTIPLES SHOWING DIVISIBILITY STRUCTURE]

### 3. Worked Examples

**Worked Example 1: Defining Divisibility**
**Question:** Define the assumption $P(k)$ for the proposition "$7^n - 2^n$ is divisible by 5."
**Reasoning & Steps:**

1. "Divisible by 5" means it equals 5 times some integer.

2. Assume $P(k)$ is true: $7^k - 2^k$ is divisible by 5.

3. Write this algebraically: $7^k - 2^k = 5M$, where $M \in \mathbb{Z}$.

4. Rearrange to isolate the dominant term: $7^k = 5M + 2^k$.
**Conclusion:** Rearranging the assumption makes the injection step significantly easier later.

**Worked Example 2: The Exponent Split**
**Question:** In the $P(k+1)$ step of the above proof, simplify $7^{k+1} - 2^{k+1}$ to prepare for injection.
**Reasoning & Steps:**

1. Start with the LHS of $P(k+1)$: $7^{k+1} - 2^{k+1}$.

2. Split the exponents using index laws: $7 \cdot 7^k - 2 \cdot 2^k$.

3. This step is mandatory. You cannot substitute into $7^{k+1}$ directly.

**Conclusion:** The split exposes the $7^k$ term, ready for the assumption injection.

**Worked Example 3: The Injection and Factorisation**
**Question:** Complete the $P(k+1)$ step.
**Reasoning & Steps:**

1. We have $7 \cdot 7^k - 2 \cdot 2^k$.

2. Inject the assumption ($7^k = 5M + 2^k$):
   $= 7(5M + 2^k) - 2 \cdot 2^k$.

3. Expand:

   $= 35M + 7 \cdot 2^k - 2 \cdot 2^k$.

4. Combine the like terms ($7$ 'things' minus $2$ 'things'):

   $= 35M + 5 \cdot 2^k$.

5. We need to prove this is divisible by 5. Factor out a 5:

   $= 5(7M + 2^k)$.

6. Since $M$ and $k$ are integers, $(7M + 2^k)$ is an integer. Let it be $A$.

   $= 5A$.
**Conclusion:** The expression is a multiple of 5, so $P(k+1)$ is true.

### 4. Exam-Style Example

**Question:** Prove by mathematical induction that $n^3 + 2n$ is divisible by 3 for all $n \in \mathbb{Z}^+$.
**Solution:**
**Base Case ($n=1$):**
$1^3 + 2(1) = 3$.
$3 = 3(1)$. Since 1 is an integer, it is divisible by 3. $P(1)$ is true.
**Assumption:**
Assume $P(k)$ is true.
$k^3 + 2k = 3M$ for some integer $M$.
Isolate $k^3$: $k^3 = 3M - 2k$.
**Inductive Step ($n=k+1$):**
Examine $(k+1)^3 + 2(k+1)$.
Expand the cubic (using binomial theorem or manual expansion):
$= k^3 + 3k^2 + 3k + 1 + 2k + 2$.
Rearrange to group the $k^3$ at the front:
$= k^3 + 3k^2 + 5k + 3$.
Inject the assumption ($k^3 = 3M - 2k$):
$= (3M - 2k) + 3k^2 + 5k + 3$.
Simplify:
$= 3M + 3k^2 + 3k + 3$.
Factor out 3:
$= 3(M + k^2 + k + 1)$.
Since $M$ and $k$ are integers, $(M + k^2 + k + 1)$ is an integer.
The expression is a multiple of 3.
**Conclusion:**
Since $P(1)$ is true, and $P(k) \Rightarrow P(k+1)$, by mathematical induction $P(n)$ is true for all $n \in \mathbb{Z}^+$.

### 5. What Students Get Wrong

- **Failing to define $M$:** Writing $7^k - 2^k = 5M$ but not stating $M \in \mathbb{Z}$. If $M$ is $1.2$, the divisibility proof is meaningless.

- **Algebraic combination errors:** When expanding $7(5M + 2^k)$, students incorrectly write $35M + 14^k$. The 7 does not multiply the base of the exponent. It is $7 \times 2^k$.

### WHERE STUDENTS LOSE MARKS

Not isolating a term in the assumption before substituting. Trying to inject a whole equation into an expression creates a tangled algebraic mess that usually leads to a dead end under exam time pressure.

## CHAPTER CHECK

Ensure you have the 4-step induction template entirely memorised, and can fluently execute the exponent split required for divisibility proofs.

## LOOKING AHEAD TO THE EXAM

Induction is a guaranteed, standalone high-mark question. Once mastered, it is the most reliable source of points in the Paper 1 exam.
