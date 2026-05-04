# CHAPTER 4 — INTRODUCTION TO SEQUENCES

## OPENING

A sequence is not just a list of numbers; it is a highly controlled mathematical machine mapping the position of a term to its actual value. In the IB HL curriculum, sequences form the bridge between discrete logic and continuous functions. Understanding this structural mapping is the key to unlocking the entire Topic 1 syllabus.

## CONCEPT 1: THE DISCRETE FUNCTION

### 1. Plain-English Explanation

Think of a sequence as a function where the input (domain) is strictly restricted to positive integers $\mathbb{Z}^+$. You cannot have a $2.5$th term. The variable $n$ represents the position in line (1st, 2nd, 3rd), and $u_n$ represents the actual number standing in that position. Confusing the position ($n$) with the value ($u_n$) is the most common reason students fail sequence questions.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to navigate back and forth between position and value. They will give you an equation modeling a sequence and ask you to determine if a specific value belongs in the sequence—testing if the resulting $n$ is an integer.

### EXAM RADAR

Watch out for questions asking "find the number of terms." They are implicitly asking you to find the value of $n$ for the final term in the sequence.

### 2. Visual Intuition

[GRAPH REQUIRED — SCATTER PLOT SHOWING DISCRETE POINTS OF A SEQUENCE VERSUS A CONTINUOUS CURVE]

### 3. Worked Examples

**Worked Example 1: Mapping $n$ to $u_n$**
**Question:** A sequence is defined by $u_n = 3n^2 - 1$. Find the 4th term.
**Reasoning & Steps:**

1. The question gives the rule linking position to value.

2. We want the 4th term, so $n = 4$.

3. Substitute $n=4$ into the formula: $u_4 = 3(4)^2 - 1$.

4. Evaluate: $3(16) - 1 = 48 - 1 = 47$.
**Conclusion:** The value standing in the 4th position is 47.

**Worked Example 2: Checking Sequence Membership**
**Question:** The sequence $u_n = 5n + 2$ generates values. Is 137 a term in this sequence?
**Reasoning & Steps:**

1. We are given the value ($u_n = 137$) and need to find the position ($n$).

2. Set up the equation: $137 = 5n + 2$.

3. Solve for $n$: $135 = 5n$, so $n = 27$.

4. Because 27 is a positive integer, 137 is a valid term.
**Conclusion:** Yes, 137 is the 27th term.

**Worked Example 3: When a Term Fails Membership**
**Question:** For the same sequence $u_n = 5n + 2$, is 50 a term?
**Reasoning & Steps:**

1. Set up the equation: $50 = 5n + 2$.

2. Solve: $48 = 5n$, so $n = 9.6$.

3. Since position $n$ must be an integer, there is no $9.6$th term.

**Conclusion:** No, 50 is not in the sequence. It falls between the 9th and 10th terms.

### 4. Exam-Style Example

**Question:** A sequence is given by $u_n = n^2 - 8n + 20$. Find the smallest value in the sequence and state which term produces it.
**Solution:**
This is a quadratic discrete function. We need to find its minimum.
Complete the square or use the vertex formula $n = -b/(2a)$.
$n = 8 / 2 = 4$.
Since $n=4$ is an integer, the minimum value occurs at the 4th term.
Substitute $n=4$ to find the value:
$u_4 = (4)^2 - 8(4) + 20 = 16 - 32 + 20 = 4$.
The smallest value is 4, and it is the 4th term.

### 5. What Students Get Wrong

- **Solving for $u_n$ instead of $n$:** Plugging a given sequence value into the $n$ slot by mistake.

- **Accepting decimal positions:** Failing to reject a calculated $n$ value of $4.5$.

### WHERE STUDENTS LOSE MARKS

If a question asks "how many terms are greater than 50", students often solve an inequality, get $n > 8.2$, and write $8.2$ as their final answer, losing marks for failing to interpret the discrete domain.

## CONCEPT 2: RECURSIVE VS EXPLICIT

### 1. Plain-English Explanation

An explicit formula lets you jump instantly to any term in the sequence (e.g., finding the 100th term directly). A recursive formula forces you to walk step-by-step; to find the 100th term, you must first know the 99th term. The IB tests if you can translate between these two frameworks to expose the underlying pattern.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to unfold a recursive relationship. They will give you $u_{n+1}$ in terms of $u_n$, and force you to calculate the first 4 terms manually to spot a hidden pattern (like an arithmetic or geometric structure).

### EXAM RADAR

Whenever you see a $u_{n+1}$ notation, you are dealing with a recursive relation. The immediate reflex should be to generate the first few terms manually to see what the sequence is doing.

### 2. Visual Intuition

[GRAPH REQUIRED — DIAGRAM SHOWING A DIRECT LEAP (EXPLICIT) VERSUS STEP-BY-STEP HOPS (RECURSIVE)]

### 3. Worked Examples

**Worked Example 1: Unfolding a Recursive Formula**
**Question:** A sequence is defined recursively as $u_1 = 3$ and $u_{n+1} = 2u_n - 1$. Find the first 4 terms.
**Reasoning & Steps:**

1. The rule says: "The next term is twice the current term, minus 1."

2. $u_1 = 3$.

3. $u_2 = 2(u_1) - 1 = 2(3) - 1 = 5$.

4. $u_3 = 2(u_2) - 1 = 2(5) - 1 = 9$.

5. $u_4 = 2(u_3) - 1 = 2(9) - 1 = 17$.

**Conclusion:** The terms are 3, 5, 9, 17.

**Worked Example 2: Spotting the Pattern**
**Question:** A sequence is defined by $u_1 = 5$ and $u_{n+1} = u_n + 4$. Write down an explicit formula for $u_n$.
**Reasoning & Steps:**

1. Unfold the terms: $5, 9, 13, 17...$

2. Notice the constant addition of 4. This is an arithmetic sequence (covered in the next chapter).

3. The value is growing by 4 each step, which relates to $4n$.

4. If the formula is based on $4n$, test $n=1$: $4(1) = 4$. We need 5.

5. Adjust the formula: $u_n = 4n + 1$.

**Conclusion:** The explicit rule is $u_n = 4n + 1$.

**Worked Example 3: Finding Unknowns in Recursion**
**Question:** Given $u_1 = k$, $u_{n+1} = 3u_n + 2$, and $u_3 = 29$, find the value of $k$.
**Reasoning & Steps:**

1. Build up to $u_3$ algebraically.

2. $u_1 = k$.

3. $u_2 = 3(k) + 2 = 3k + 2$.

4. $u_3 = 3(u_2) + 2 = 3(3k + 2) + 2$.

5. Expand: $u_3 = 9k + 6 + 2 = 9k + 8$.

6. Set equal to the given value: $9k + 8 = 29$.

7. Solve: $9k = 21 \rightarrow k = 21/9 = 7/3$.

**Conclusion:** $k = 7/3$.

### 4. Exam-Style Example

**Question:** A sequence is defined by $u_{n+1} = a \cdot u_n + b$. Given $u_1 = 2$, $u_2 = 8$, and $u_3 = 26$, find the values of constants $a$ and $b$.
**Solution:**
Use the recursive rule to set up a system of equations based on the jumps between terms.
From $u_1$ to $u_2$: $u_2 = a(u_1) + b \rightarrow 8 = a(2) + b \rightarrow 2a + b = 8$.
From $u_2$ to $u_3$: $u_3 = a(u_2) + b \rightarrow 26 = a(8) + b \rightarrow 8a + b = 26$.
Subtract the first equation from the second:
$(8a + b) - (2a + b) = 26 - 8$
$6a = 18$
$a = 3$.
Substitute $a=3$ back into the first equation:
$2(3) + b = 8 \rightarrow 6 + b = 8 \rightarrow b = 2$.
The constants are $a=3, b=2$.

### 5. What Students Get Wrong

- **Misunderstanding subscript notation:** Treating $u_{n+1}$ as $u_n + 1$ (adding 1 to the value instead of moving to the next position).

- **Ignoring the base case:** Trying to use a recursive formula without knowing the starting value $u_1$.

### WHERE STUDENTS LOSE MARKS

Failing to systematically write out the first 3-4 terms of a recursive relationship usually results in a complete inability to solve the second half of an exam question.

## CHAPTER CHECK

Ensure you can map positional integers to sequence values flawlessly, and translate between recursive steps and explicit jumps.

## LOOKING AHEAD TO THE EXAM

This general understanding of sequence mechanics acts as the operating system for the highly specific arithmetic and geometric sequences coming next.
