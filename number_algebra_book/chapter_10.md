# CHAPTER 10 — DEDUCTIVE PROOF

## OPENING

Proof is the ultimate act of algebraic control. In the IB HL course, you are no longer just finding the answer; you are building an irrefutable argument that the answer must be true for all possible cases. A proof is not a calculation. It is an essay written in the language of algebra. If your logic jumps, if you assume what you are trying to prove, or if you use an example instead of a variable, the proof collapses and you score zero.

## CONCEPT 1: LOGICAL IMPLICATION

### 1. Plain-English Explanation

Direct proof relies on the concept of logical implication ($A \Rightarrow B$). You start with a known axiom or a given definition (A). You apply a legally valid algebraic operation. This leads inevitably to the next statement, and the next, until you arrive at the required conclusion (B). You never start with the conclusion and work backward. You must define your variables explicitly (e.g., "Let $n = 2k$ where $k \in \mathbb{Z}$" for an even number).

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your algebraic stamina and your ability to formalize definitions. If they ask you to prove something about odd numbers, they are testing if you know that an odd number MUST be written as $2k+1$ or $2k-1$.

### EXAM RADAR

If the question says "prove that...", you cannot plug in $x = 3$ and $y = 5$. Showing that it works for specific numbers is called verification, not proof. Verification earns exactly zero marks in a proof question.

### 2. Visual Intuition

[GRAPH REQUIRED — FLOWCHART SHOWING A CHAIN OF DOMINOES FALLING FROM AXIOM TO CONCLUSION]

### 3. Worked Examples

**Worked Example 1: Even and Odd Definitions**
**Question:** Prove that the square of any odd integer is always odd.
**Reasoning & Steps:**

1. Do not test $3^2 = 9$. We need variables.

2. Let $n$ be an odd integer. By definition, $n = 2k + 1$, where $k \in \mathbb{Z}$.

3. We need to analyze the square: $n^2$.

4. Substitute the definition: $n^2 = (2k + 1)^2$.

5. Expand: $n^2 = 4k^2 + 4k + 1$.

6. To prove it is odd, it must fit the form $2(\text{integer}) + 1$.

7. Factor out a 2 from the first two terms: $n^2 = 2(2k^2 + 2k) + 1$.

8. Let $m = 2k^2 + 2k$. Since $k$ is an integer, $m$ is an integer.

9. $n^2 = 2m + 1$.

**Conclusion:** Since $n^2$ fits the exact definition of an odd number, the statement is proven.

**Worked Example 2: Algebraic Identities**
**Question:** Prove the identity $(a^2 + b^2)^2 - (a^2 - b^2)^2 = 4a^2b^2$.
**Reasoning & Steps:**

1. Start with the left-hand side (LHS) because it is more complex. Never move terms across the equals sign in a proof.

2. LHS $= (a^2 + b^2)^2 - (a^2 - b^2)^2$.

3. Expand both brackets carefully: $(a^4 + 2a^2b^2 + b^4) - (a^4 - 2a^2b^2 + b^4)$.

4. Distribute the negative: $a^4 + 2a^2b^2 + b^4 - a^4 + 2a^2b^2 - b^4$.

5. Cancel like terms: $a^4$ and $b^4$ cancel out.

6. Combine remaining terms: $2a^2b^2 + 2a^2b^2 = 4a^2b^2$.

7. This exactly equals the right-hand side (RHS).

**Conclusion:** LHS = RHS, therefore the identity is proven.

**Worked Example 3: Divisibility Proofs**
**Question:** Prove that the sum of any three consecutive integers is divisible by 3.
**Reasoning & Steps:**

1. Define three consecutive integers. Let them be $n$, $n+1$, and $n+2$, where $n \in \mathbb{Z}$.

2. (Elite alternative: let them be $n-1$, $n$, $n+1$).

3. Sum them: $n + (n+1) + (n+2)$.

4. Simplify: $3n + 3$.

5. Factor: $3(n + 1)$.

6. Because $n$ is an integer, $(n+1)$ is an integer. Let $m = n+1$.

7. The sum is $3m$, which is the exact definition of a multiple of 3.

**Conclusion:** The sum is always divisible by 3.

### 4. Exam-Style Example

**Question:** Prove that if $x$ and $y$ are positive real numbers such that $x \neq y$, then $\frac{x}{y} + \frac{y}{x} > 2$.
**Solution:**
Because we are proving an inequality greater than zero (if we move the 2 over), we start with a known axiom: the square of any non-zero real number is strictly positive.
Since $x \neq y$, we know $x - y \neq 0$.
Axiom: $(x - y)^2 > 0$.
Expand: $x^2 - 2xy + y^2 > 0$.
Add $2xy$ to both sides: $x^2 + y^2 > 2xy$.
Because $x$ and $y$ are positive real numbers, $xy$ is positive. We can divide by $xy$ without flipping the inequality.
Divide all terms by $xy$: $\frac{x^2}{xy} + \frac{y^2}{xy} > \frac{2xy}{xy}$.
Simplify the fractions: $\frac{x}{y} + \frac{y}{x} > 2$.
The proof is complete.

### 5. What Students Get Wrong

- **Assuming the conclusion:** Starting the proof by writing down the equation you are trying to prove, and rearranging it until it says $0 = 0$. You get zero marks for this.

- **Working on both sides simultaneously:** You must choose one side (usually LHS), manipulate it, and show it transforms into the RHS.

### WHERE STUDENTS LOSE MARKS

Not explicitly stating the domain of variables. If you define an even number as $2k$ but fail to write $k \in \mathbb{Z}$, you lose the crucial rigor mark.

## CONCEPT 2: DIRECT AND CONTRADICTION PROOFS

### 1. Plain-English Explanation

Direct proof builds an argument forward. Proof by contradiction builds an argument backward. You assume the exact opposite of what you want to prove. You then follow the logical, algebraic rules perfectly. Eventually, you will hit a mathematical impossibility (like $1 = 0$ or an even number equaling an odd number). Because your math was perfect, the original assumption must have been fundamentally flawed. Therefore, the original statement is true.

### WHAT THE IB IS ACTUALLY TESTING

The IB will test if you can set up the contradiction assumption correctly. The most classic IB question is proving $\sqrt{2}$ is irrational. You must assume it IS rational, which means it can be written as a fully simplified fraction.

### EXAM RADAR

If a question asks you to prove something "is not" or "does not exist" or "is irrational", Proof by Contradiction is almost always the intended method.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUALIZATION OF A LOGICAL PATH HITTING A BRICK WALL (CONTRADICTION), FORCING A REVERSAL TO THE ALTERNATE PATH]

### 3. Worked Examples

**Worked Example 1: The Classic Rationality Contradiction**
**Question:** Prove by contradiction that $\sqrt{2}$ is irrational.
**Reasoning & Steps:**

1. Assume the opposite: Assume $\sqrt{2}$ IS rational.

2. This means $\sqrt{2} = \frac{p}{q}$, where $p, q \in \mathbb{Z}$, $q \neq 0$, and the fraction is fully simplified (they share no common factors).

3. Square both sides: $2 = \frac{p^2}{q^2}$.

4. Rearrange: $p^2 = 2q^2$.

5. This means $p^2$ is an even number. Therefore, $p$ must be even. Let $p = 2k$.

6. Substitute back: $(2k)^2 = 2q^2 \rightarrow 4k^2 = 2q^2 \rightarrow 2k^2 = q^2$.

7. This means $q^2$ is an even number. Therefore, $q$ must be even.

8. The Contradiction: If both $p$ and $q$ are even, they share a common factor of 2. But we defined $\frac{p}{q}$ as fully simplified.
**Conclusion:** The assumption caused an impossible paradox. Therefore, $\sqrt{2}$ must be irrational.

**Worked Example 2: Non-Existence Contradiction**
**Question:** Prove by contradiction that there are no positive integers $x$ and $y$ such that $x^2 - y^2 = 1$.
**Reasoning & Steps:**

1. Assume the opposite: Assume there DO exist positive integers $x, y$ such that $x^2 - y^2 = 1$.

2. Factorise the left side: $(x-y)(x+y) = 1$.

3. Since $x, y \in \mathbb{Z}^+$, $(x-y)$ and $(x+y)$ must be integers.

4. The only integer factors of 1 are $(1 \times 1)$ or $(-1 \times -1)$.

5. Since $x, y$ are positive, $(x+y)$ must be positive, so $(x+y) = 1$ and $(x-y) = 1$.

6. Add the equations: $2x = 2 \rightarrow x = 1$.

7. Substitute $x=1$: $1+y = 1 \rightarrow y = 0$.

8. The Contradiction: We assumed $y$ is a positive integer ($\mathbb{Z}^+$), but we found $y = 0$.
**Conclusion:** The assumption fails. There are no such positive integers.

**Worked Example 3: Direct Proof of Roots**
**Question:** Prove that the quadratic equation $x^2 + (k+1)x + k = 0$ has real roots for all real values of $k$.
**Reasoning & Steps:**

1. This is a direct proof regarding the discriminant.

2. For real roots, we must prove $\Delta \geq 0$.

3. Set up $\Delta = b^2 - 4ac$. Here, $a=1, b=(k+1), c=k$.

4. $\Delta = (k+1)^2 - 4(1)(k)$.

5. Expand: $\Delta = k^2 + 2k + 1 - 4k$.

6. Simplify: $\Delta = k^2 - 2k + 1$.

7. Factorise: $\Delta = (k - 1)^2$.

8. Axiom: The square of any real number is always greater than or equal to zero.
**Conclusion:** Since $\Delta = (k-1)^2 \geq 0$ for all real $k$, the equation always has real roots.

### 4. Exam-Style Example

**Question:** Prove by contradiction that the sum of a rational number and an irrational number is always irrational.
**Solution:**
Let $r$ be a rational number, $i$ be an irrational number, and $s$ be their sum ($s = r + i$).
Assume the opposite: Assume the sum $s$ IS rational.
By definition, $r$ can be written as $\frac{a}{b}$ ($a,b \in \mathbb{Z}, b \neq 0$).
By our assumption, $s$ can be written as $\frac{c}{d}$ ($c,d \in \mathbb{Z}, d \neq 0$).
Substitute into the equation: $\frac{c}{d} = \frac{a}{b} + i$.
Isolate the irrational number $i$:
$i = \frac{c}{d} - \frac{a}{b}$.
Find a common denominator: $i = \frac{cb - ad}{db}$.
Since $a,b,c,d$ are integers, $(cb - ad)$ is an integer, and $db$ is a non-zero integer.
Therefore, $i$ is expressed as a ratio of two integers.
This means $i$ is rational.
Contradiction! We defined $i$ as irrational.
Because our assumption led to a contradiction, the original statement holds: the sum is irrational.

### 5. What Students Get Wrong

- **Weak contradiction setups:** Failing to clearly define what the opposite state actually means mathematically before starting the algebra.

- **Forgetting the final sentence:** Stopping the proof as soon as the algebra hits the wall. You must write "This is a contradiction, therefore [original statement] is true" to secure the final mark.

### WHERE STUDENTS LOSE MARKS

Leaving out definitions like $a,b \in \mathbb{Z}$. If the variables in your contradiction proof are not locked down to specific number sets, the logic is invalid.

## CHAPTER CHECK

Ensure you can structure a proof logically, never starting with the conclusion, and execute a flawless proof by contradiction for rationality and integer domains.

## LOOKING AHEAD TO THE EXAM

Deductive proof sets the stage for Mathematical Induction (the next chapter), which is arguably the most formal, structured, and rigid proof technique in the entire syllabus.
