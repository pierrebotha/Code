# CHAPTER 5 — ARITHMETIC STRUCTURE

## OPENING

Arithmetic sequences are the simplest structural pattern in mathematics: constant addition. However, the IB will not test your ability to simply add numbers. They test your ability to manipulate the linear architecture behind the sequence, framing arithmetic problems as simultaneous equations or coordinate geometry masquerading as a list of numbers.

## CONCEPT 1: LINEAR GROWTH MECHANICS

### 1. Plain-English Explanation

An arithmetic sequence grows (or shrinks) by a constant amount every step. This constant difference is denoted by $d$. The formula $u_n = u_1 + (n-1)d$ is completely logical: to get to the $n$-th term, you start at the first term ($u_1$) and take $(n-1)$ steps of size $d$. Crucially, an arithmetic sequence is mathematically identical to a linear equation $y = mx + c$, where the common difference $d$ is the gradient $m$.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to bypass sequential counting. They will give you the 5th term and the 20th term and expect you to immediately form a system of equations to find $u_1$ and $d$.

### EXAM RADAR

Any question that says "the 4th term is $x$ and the 10th term is $y$" is an instant trigger for simultaneous equations. Do not try to guess the difference.

### 2. Visual Intuition

[GRAPH REQUIRED — POINTS OF AN ARITHMETIC SEQUENCE FORMING A PERFECT STRAIGHT LINE]

### 3. Worked Examples

**Worked Example 1: The Simultaneous Equation Setup**
**Question:** In an arithmetic sequence, $u_3 = 14$ and $u_8 = 34$. Find the first term and the common difference.
**Reasoning & Steps:**

1. Translate the given information into the formula $u_n = u_1 + (n-1)d$.

2. For $u_3$: $14 = u_1 + 2d$.

3. For $u_8$: $34 = u_1 + 7d$.

4. Subtract the first equation from the second to eliminate $u_1$: $(34 - 14) = (u_1 - u_1) + (7d - 2d)$.

5. $20 = 5d$, so $d = 4$.

6. Substitute $d$ back into equation 1: $14 = u_1 + 2(4) \rightarrow 14 = u_1 + 8 \rightarrow u_1 = 6$.
**Conclusion:** The first term is 6 and the common difference is 4.

**Worked Example 2: The Fast Difference Method**
**Question:** If the 12th term is 50 and the 17th term is 75, what is $d$?
**Reasoning & Steps:**

1. Exam thinking recognizes that the jump from the 12th to the 17th term requires exactly 5 steps ($17 - 12 = 5$).

2. The difference in value is $75 - 50 = 25$.

3. Therefore, 5 steps of $d$ equals a total change of 25: $5d = 25$.

4. $d = 5$.
**Conclusion:** This logical shortcut saves you from writing out full simultaneous equations.

**Worked Example 3: Finding the Number of Terms**
**Question:** How many terms are in the sequence 7, 10, 13, ..., 85?
**Reasoning & Steps:**

1. Identify the components: $u_1 = 7$, $d = 3$, and the final term $u_n = 85$. We need to find $n$.

2. Set up the equation: $85 = 7 + (n-1)3$.

3. Subtract 7: $78 = (n-1)3$.

4. Divide by 3: $26 = n - 1$.

5. Add 1: $n = 27$.

**Conclusion:** There are 27 terms in the sequence.

### 4. Exam-Style Example

**Question:** The sum of the first three terms of an arithmetic sequence is 24. If the first term is $u_1$ and the common difference is $d$, express the three terms algebraically and find the second term.
**Solution:**
Let the three terms be $u_1$, $u_1 + d$, and $u_1 + 2d$.
Sum them: $u_1 + (u_1 + d) + (u_1 + 2d) = 24$.
$3u_1 + 3d = 24$.
Divide everything by 3: $u_1 + d = 8$.
Look at our initial definition of the terms. The second term is exactly $u_1 + d$.
Therefore, the second term must be 8.
(Alternative elite setup: let the terms be $x-d, x, x+d$. Sum is $3x=24$, so middle term $x=8$. The IB rewards this symmetry).

### 5. What Students Get Wrong

- **Off-by-one errors:** Using $nd$ instead of $(n-1)d$ in the formula. If you take 3 steps, you land on the 4th term, not the 3rd.

- **Assuming $d$ must be positive:** Sequences can decrease. If $u_1 = 10$ and $u_2 = 6$, $d = -4$, not 4.

### WHERE STUDENTS LOSE MARKS

Relying on guess-and-check to find missing middle terms. It works for small numbers but collapses when the examiner uses fractional or algebraic terms.

## CONCEPT 2: SUMMATION LOGIC

### 1. Plain-English Explanation

The sum of an arithmetic sequence (an arithmetic series) follows a brilliant, simple logic: the average of the first and last terms multiplied by the number of terms. Think of pairing the lowest and highest numbers together; they all balance out to the exact same middle value. The formula $S_n = \frac{n}{2}(u_1 + u_n)$ is just "number of pairs times the value of each pair."

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to choose the correct summation formula. You have two options: the one using the last term $u_n$, and the expanded one using $d$, $S_n = \frac{n}{2}(2u_1 + (n-1)d)$. Selecting the wrong one creates unnecessary algebraic pain.

### EXAM RADAR

Questions stating "the sum of the first $n$ terms is equal to a quadratic expression" are heavily favored. Remember that $S_n$ for an arithmetic sequence is always a quadratic function where the $n^2$ coefficient relates to half the common difference.

### 2. Visual Intuition

[GRAPH REQUIRED — BAR CHART OF SEQUENCE TERMS SHOWING HOW THE FIRST AND LAST BARS STACK TO EQUAL THE SECOND AND SECOND-LAST BARS]

### 3. Worked Examples

**Worked Example 1: Basic Summation**
**Question:** Find the sum of the first 50 terms of the sequence 4, 9, 14, 19...
**Reasoning & Steps:**

1. We know $n = 50$, $u_1 = 4$, and $d = 5$. We do not know the 50th term.

2. Choose the $d$-based formula: $S_{50} = \frac{50}{2}[2(4) + (50-1)5]$.

3. Simplify: $25[8 + 49(5)]$.

4. Calculate: $25[8 + 245] = 25[253]$.

5. Result: 6325.

**Conclusion:** Selecting the formula that doesn't require calculating $u_n$ first saves a step.

**Worked Example 2: Working Backwards from the Sum**
**Question:** An arithmetic sequence has $u_1 = 10$ and $d = 2$. If $S_n = 252$, find $n$.
**Reasoning & Steps:**

1. Setup the equation: $252 = \frac{n}{2}[2(10) + (n-1)2]$.

2. Multiply by 2 to clear the fraction: $504 = n[20 + 2n - 2]$.

3. Simplify inside the bracket: $504 = n[2n + 18]$.

4. Expand: $2n^2 + 18n - 504 = 0$.

5. Divide by 2: $n^2 + 9n - 252 = 0$.

6. Factorise (or use quadratic formula): $(n-12)(n+21) = 0$.

7. $n = 12$ or $n = -21$. Since $n$ must be a positive integer, reject $-21$.

**Conclusion:** There are 12 terms. Setting up the quadratic correctly is crucial.

**Worked Example 3: The Given Sum Function**
**Question:** The sum of the first $n$ terms of a sequence is given by $S_n = 3n^2 - 2n$. Find the 5th term ($u_5$).
**Reasoning & Steps:**

1. Do not try to find $u_1$ and $d$ immediately. Use the logical relationship: the 5th term is the sum of the first 5 terms MINUS the sum of the first 4 terms.

2. $u_5 = S_5 - S_4$.

3. Calculate $S_5 = 3(5)^2 - 2(5) = 75 - 10 = 65$.

4. Calculate $S_4 = 3(4)^2 - 2(4) = 48 - 8 = 40$.

5. $u_5 = 65 - 40 = 25$.

**Conclusion:** $u_n = S_n - S_{n-1}$ is a master key for summation problems.

### 4. Exam-Style Example

**Question:** An arithmetic progression has first term $\log(x)$ and second term $\log(x^3)$. Given that the sum of the first 10 terms is $100$, find the value of $x$.
**Solution:**
First, determine the common difference $d$.
$d = u_2 - u_1 = \log(x^3) - \log(x)$.
Using log laws: $3\log(x) - \log(x) = 2\log(x)$.
So, $d = 2\log(x)$ and $u_1 = \log(x)$.
Set up the sum formula for 10 terms:
$S_{10} = \frac{10}{2}[2u_1 + 9d] = 100$.
$5[2\log(x) + 9(2\log(x))] = 100$.
Divide by 5: $2\log(x) + 18\log(x) = 20$.
$20\log(x) = 20$.
$\log(x) = 1$.
Since the base is implicitly 10: $x = 10^1 = 10$.

### 5. What Students Get Wrong

- **Expanding quadratics poorly:** Making sign errors when expanding the $S_n$ formula to solve for $n$.

- **Confusing $S_n$ and $u_n$:** Using a given sum value in the $u_n$ slot of the general term formula.

### WHERE STUDENTS LOSE MARKS

Failing to reject the negative root when solving for $n$ in a quadratic $S_n$ equation will cost the final interpretation mark.

## CHAPTER CHECK

Ensure you can instantly convert "the $p$-th term is $x$" into a linear equation, and comfortably extract terms from a summation formula.

## LOOKING AHEAD TO THE EXAM

Arithmetic structure is the baseline. The IB will frequently combine arithmetic sequences with logarithms (as seen in the exam example) to test multiple topics simultaneously.
