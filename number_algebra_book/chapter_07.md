# CHAPTER 7 — SERIES & SIGMA NOTATION

## OPENING

A series is simply the sum of the terms in a sequence. But writing out $u_1 + u_2 + u_3...$ is inefficient and mathematically weak. The IB demands that you communicate in the professional language of mathematics: Sigma notation ($\Sigma$). Sigma is not just a shorthand symbol; it is an operator that you can manipulate algebraically, splitting it apart or combining it to solve complex summations without ever finding the individual terms.

## CONCEPT 1: THE LANGUAGE OF SUMS

### 1. Plain-English Explanation

The symbol $\Sigma$ is the Greek letter "S" for "Sum". It acts like a "for loop" in computer programming. The number at the bottom is the starting integer ($n=1$). The number at the top is the stopping integer (e.g., $5$). The expression next to the Sigma is the rule for generating terms. You plug the starting number into the rule, get a value, then plug the next integer in, get a value, and keep going until you hit the top number. Then, you add all those values together.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to translate back and forth. Can you look at a raw list of added numbers and compress it into a $\Sigma$ expression? Can you look at a complex $\Sigma$ expression and unpack it to figure out if it represents an arithmetic or geometric series?

### EXAM RADAR

Examiners will frequently change the starting index. If a sum starts at $n=0$ and goes to $n=10$, there are actually 11 terms, not 10. Missing this "fencepost error" will ruin your use of any summation formula.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUAL DECONSTRUCTION OF SIGMA NOTATION INTO ITS FOUR PARTS: INDEX, START, STOP, AND FUNCTION]

### 3. Worked Examples

**Worked Example 1: Unpacking Sigma**
**Question:** Evaluate $\sum_{k=1}^{4} (2k + 1)$.
**Reasoning & Steps:**

1. The index variable is $k$. We start at $k=1$ and stop at $k=4$.

2. Plug in $k=1$: $2(1) + 1 = 3$.

3. Plug in $k=2$: $2(2) + 1 = 5$.

4. Plug in $k=3$: $2(3) + 1 = 7$.

5. Plug in $k=4$: $2(4) + 1 = 9$.

6. Sum the results: $3 + 5 + 7 + 9 = 24$.
**Conclusion:** Unpacking a small Sigma is often faster than using a formal arithmetic sum formula.

**Worked Example 2: Compressing a Series into Sigma**
**Question:** Write the series $5 + 10 + 20 + 40 + 80 + 160$ using Sigma notation.
**Reasoning & Steps:**

1. Identify the pattern. This is a geometric series with $u_1 = 5$ and $r = 2$.

2. The formula for the terms is $u_n = 5(2)^{n-1}$.

3. How many terms are there? Count them: there are 6 terms.

4. Set up the bounds: start at $n=1$, stop at $n=6$.

5. Combine: $\sum_{n=1}^{6} 5(2)^{n-1}$.

**Conclusion:** Finding the $n$-th term formula is the prerequisite for building the Sigma expression.

**Worked Example 3: The Fencepost Trap**
**Question:** How many terms are in the series defined by $\sum_{i=5}^{22} (3i)$?
**Reasoning & Steps:**

1. Casual thinking: $22 - 5 = 17$ terms.

2. Exam thinking: Calculate (Top - Bottom + 1).

3. $22 - 5 + 1 = 18$ terms.

**Conclusion:** Always add 1 to the difference to account for the starting term itself.

### 4. Exam-Style Example

**Question:** A series is defined by $\sum_{k=0}^{n} (4k+3)$. If the sum evaluates to 120, find the value of $n$.
**Solution:**
First, recognize the structure. Because the generating rule is linear ($4k+3$), this is an arithmetic series.
We need the first term, the common difference, and the number of terms.
Start at $k=0$: $u_1 = 4(0) + 3 = 3$.
Next term $k=1$: $u_2 = 4(1) + 3 = 7$.
The common difference $d = 4$.
How many terms? Top - Bottom + 1 = $n - 0 + 1 = n + 1$ terms.
Use the arithmetic sum formula $S_N = \frac{N}{2}[2u_1 + (N-1)d]$, replacing $N$ with $(n+1)$.
$120 = \frac{n+1}{2}[2(3) + ((n+1)-1)(4)]$
$240 = (n+1)[6 + 4n]$
Expand: $240 = 6n + 4n^2 + 6 + 4n \rightarrow 4n^2 + 10n + 6 = 240$.
Rearrange: $4n^2 + 10n - 234 = 0$.
Divide by 2: $2n^2 + 5n - 117 = 0$.
Factorise or quadratic formula: $(2n+27)(n-9) = 0$.
Since $n$ must be a positive integer, $n = 9$.

### 5. What Students Get Wrong

- **Assuming start is always 1:** Failing to notice a sum starting at $k=0$ or $k=3$ and blindly plugging the top number into a summation formula.

- **Putting the sum formula inside the Sigma:** Writing $\Sigma (\frac{n}{2}(u_1+u_n))$. Sigma *is* the sum. You put the term formula inside it, not the sum formula.

### WHERE STUDENTS LOSE MARKS

If you write down the wrong number of terms because you forgot the "+1" rule, the entire subsequent algebraic setup will be wrong, losing all method and accuracy marks.

## CONCEPT 2: ALGEBRAIC MANIPULATION OF SIGMA

### 1. Plain-English Explanation

Sigma operators obey distributive and scalar properties, just like integrals or derivatives. You can pull a constant multiplier out to the front of the Sigma. You can split a single Sigma containing two added terms into two separate Sigmas. This allows you to break down complex, hybrid series into a simple arithmetic part and a simple geometric part, solving them separately.

### WHAT THE IB IS ACTUALLY TESTING

The IB will give you an expression like $\sum (3^x + 5x)$ and expect you to realize that you cannot solve this with a single formula. You must split it into $\sum 3^x$ (geometric sum) plus $\sum 5x$ (arithmetic sum), applying the different formulas independently.

### EXAM RADAR

If you see a constant term inside a Sigma without an index variable (e.g., $\sum_{k=1}^{10} 7$), students often write "7". It is actually 7 added 10 times, so it evaluates to $70$.

### 2. Visual Intuition

[GRAPH REQUIRED — TWO DISTINCT SERIES OVERLAPPING AND THEN BEING SEPARATED INTO TWO CLEAN DISTINCT SUMMATIONS]

### 3. Worked Examples

**Worked Example 1: Splitting a Hybrid Series**
**Question:** Evaluate $\sum_{r=1}^{5} (2^r + 3r)$.
**Reasoning & Steps:**

1. Split the operator: $\sum_{r=1}^{5} 2^r + \sum_{r=1}^{5} 3r$.

2. The first part is geometric: $u_1 = 2$, $r = 2$, $n = 5$.

3. Geo sum: $S_5 = \frac{2(2^5 - 1)}{2 - 1} = \frac{2(31)}{1} = 62$.

4. The second part is arithmetic: $u_1 = 3$, $d = 3$, $n = 5$, or use the formula pulling the constant out: $3 \sum r$.

5. Arith sum: $S_5 = \frac{5}{2}[2(3) + 4(3)] = 2.5[18] = 45$.

6. Add the totals: $62 + 45 = 107$.
**Conclusion:** Never try to find a single formula for a hybrid sequence. Divide and conquer.

**Worked Example 2: The Constant Sum Trap**
**Question:** Evaluate $\sum_{k=1}^{20} (4k - 5)$.
**Reasoning & Steps:**

1. Split the operator: $\sum_{k=1}^{20} 4k - \sum_{k=1}^{20} 5$.

2. The second part is NOT 5. It is the number 5, added to itself 20 times. $5 \times 20 = 100$.

3. The first part: $4 \times \sum_{k=1}^{20} k = 4 \times \frac{20(21)}{2} = 4 \times 210 = 840$.

4. Final calculation: $840 - 100 = 740$.
**Conclusion:** Treat constant terms inside a Sigma as multiplication by the number of terms.

**Worked Example 3: Changing the Index**
**Question:** Rewrite $\sum_{k=3}^{8} (2k)$ so that the index starts at $n=1$.
**Reasoning & Steps:**

1. We want to shift the starting index down by 2 ($k \rightarrow n$ where $n = k-2$).

2. Therefore, substitute $k = n+2$ into the formula.

3. The new bounds: if $k=3$, $n=1$. If $k=8$, $n=6$.

4. The new formula: replace $k$ with $(n+2)$. $2(n+2) = 2n + 4$.

5. The rewritten sum is $\sum_{n=1}^{6} (2n + 4)$.

**Conclusion:** Index shifting is a powerful tool to force a series to align with standard formulas that assume starting at 1.

### 4. Exam-Style Example

**Question:** Given that $\sum_{k=1}^{n} u_k = 50$ and $\sum_{k=1}^{n} (2u_k - 3) = 40$, find the value of $n$.
**Solution:**
Use the linear properties of Sigma to expand the second equation.
$\sum_{k=1}^{n} (2u_k - 3) = \sum_{k=1}^{n} 2u_k - \sum_{k=1}^{n} 3$.
Pull the constant multiplier out of the first term, and apply the constant sum rule to the second:
$2 \left( \sum_{k=1}^{n} u_k \right) - (3 \times n) = 40$.
We are given that $\sum u_k = 50$. Substitute this in:
$2(50) - 3n = 40$.
$100 - 3n = 40$.
$60 = 3n$.
$n = 20$.

### 5. What Students Get Wrong

- **Multiplying Sigmas:** Thinking that $\sum (a_k \times b_k) = (\sum a_k) \times (\sum b_k)$. This is mathematically false. Sigma only distributes over addition and subtraction.

- **Ignoring the index variable:** If the sum is $\sum_{k=1}^{5} 3n$, the variable is $k$, not $n$. The $3n$ acts as a constant relative to $k$, evaluating to $5(3n) = 15n$.

### WHERE STUDENTS LOSE MARKS

Attempting to evaluate a Sigma algebraically without first checking if the rule represents an arithmetic or geometric sequence.

## CHAPTER CHECK

Ensure you can look at a Sigma expression, instantly categorize it as arithmetic, geometric, hybrid, or constant, and apply the appropriate separation rules.

## LOOKING AHEAD TO THE EXAM

Sigma notation is heavily utilized in the Binomial Theorem and Maclaurin Series (Calculus option). It is a core language requirement for the rest of HL.
