# CHAPTER 17 — COMBINATORICS

## OPENING

Combinatorics is the math of counting possibilities without actually listing them out. While the Binomial Theorem utilizes combinatorial coefficients mechanically, combinatorics itself focuses on logical constraints. In IB HL, you will have to combine these logical structures with restrictions (e.g., "how many committees can be formed if person A and person B refuse to work together?").

## CONCEPT 1: PERMUTATIONS VS COMBINATIONS

### 1. Plain-English Explanation

Combinatorics is the math of counting possibilities without actually listing them out.

- **Permutations ($nPr$)** are used when order matters (e.g., electing a President and VP, or lining up books).

- **Combinations ($nCr$)** are used when order does not matter (e.g., picking a committee of 3 people from 10).
In IB HL, you will have to combine these logical structures with restrictions (e.g., "how many committees can be formed if person A and person B refuse to work together?").

Combinatorics is the math of counting possibilities without actually listing them out.

- **Permutations ($nPr$)** are used when order matters (e.g., electing a President and VP, or lining up books).

- **Combinations ($nCr$)** are used when order does not matter (e.g., picking a committee of 3 people from 10).
In IB HL, you will have to combine these logical structures with restrictions (e.g., "how many committees can be formed if person A and person B refuse to work together?").

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to break a complex restriction into separate, simpler logical cases (Case 1: Person A is on, Person B is off. Case 2...). They test your understanding of "AND" (multiply) versus "OR" (add).

### EXAM RADAR

If a question says "how many arrangements have the two math books together," you treat the two books as ONE single object, arrange the whole group, and then multiply by $2!$ because the two books can swap places inside their block.

### 2. Visual Intuition

[GRAPH REQUIRED — TREE DIAGRAM SHOWING HOW CHOICES MULTIPLY (BRANCH OUT) TO CREATE MASSIVE NUMBERS OF PERMUTATIONS]

### 3. Worked Examples

**Worked Example 1: Basic Committee (Combinations)**
**Question:** A committee of 4 is to be chosen from 6 men and 5 women. How many committees contain exactly 2 men and 2 women?
**Reasoning & Steps:**

1. Order on a committee does not matter. Use $nCr$.

2. Choose 2 men from 6: $\binom{6}{2} = 15$.

3. Choose 2 women from 5: $\binom{5}{2} = 10$.

4. Because we want men AND women, we multiply the possibilities.

5. $15 \times 10 = 150$.

**Conclusion:** The word "AND" demands multiplication.

**Worked Example 2: Restrictions (Permutations)**
**Question:** How many ways can the letters of the word "COMPUTER" be arranged if the vowels must be together?
**Reasoning & Steps:**

1. Vowels: O, U, E (3 letters). Consonants: C, M, P, T, R (5 letters).

2. Treat the vowels as a single block: [OUE].

3. We now have 6 items to arrange: 5 consonants + 1 vowel block.

4. Arrange the 6 items: $6! = 720$.

5. Arrange the vowels inside their block: $3! = 6$.

6. Multiply: $720 \times 6 = 4320$.
**Conclusion:** Treating restrictions as single blocks is the most efficient counting method.

**Worked Example 3: The "At Least" Trap**
**Question:** From 10 people, how many ways can you choose a team of 4 that contains at least 1 doctor, if there are 3 doctors available?
**Reasoning & Steps:**

1. Casual thinking: Calculate 1 doctor, 2 doctors, 3 doctors, and add them up. (Slow).

2. Exam thinking: Use the complement rule. Total possible teams MINUS teams with zero doctors.

3. Total teams (no restrictions): $\binom{10}{4} = 210$.

4. Teams with zero doctors (choose 4 from the 7 non-doctors): $\binom{7}{4} = 35$.

5. Teams with at least one doctor = $210 - 35 = 175$.

**Conclusion:** The complement rule ("Total - Opposite") saves immense time in probability and combinatorics.

### 4. Exam-Style Example

**Question:** A password consists of 5 different digits chosen from $0, 1, 2, ..., 9$. It must be an even number and cannot start with 0. How many passwords can be formed?
**Solution:**
A number is even if it ends in 0, 2, 4, 6, or 8.
Because 0 has a special restriction (cannot be first), we MUST split into two cases.
**Case 1: The password ends in 0.**
Slot 5 (last): 1 option (it is 0).
Slot 1 (first): 9 options (any digit 1-9, since 0 is used at the end).
Slots 2, 3, 4: Choose 3 digits from the remaining 8. Arrange them: $8 \times 7 \times 6 = 336$.
Total Case 1: $1 \times 9 \times 336 = 3024$.
**Case 2: The password ends in 2, 4, 6, or 8.**
Slot 5: 4 options.
Slot 1: Cannot be 0, and cannot be the digit used at the end. So from 10 total digits, 2 are restricted. 8 options.
Slots 2, 3, 4: Choose from remaining 8. $8 \times 7 \times 6 = 336$.
Total Case 2: $4 \times 8 \times 336 = 10752$.
Total passwords = Case 1 + Case 2 = $3024 + 10752 = 13776$.

### 5. What Students Get Wrong

- **Confusing Permutations and Combinations:** Using $nPr$ for a committee. If John and Sarah are chosen, it is the same committee as Sarah and John. Order doesn't matter.

- **Double Counting:** Attempting "at least" questions by saying "choose 1 doctor, then choose 3 people from the remaining 9." This double-counts scenarios and drastically inflates the answer. Use the complement method.

### WHERE STUDENTS LOSE MARKS

Not breaking restricted zero problems into two distinct cases. If zero has a rule at the start AND the end of a sequence, it must be isolated.

## CHAPTER CHECK

Ensure you can isolate a specific binomial coefficient algebraically without expanding, and calculate "at least" combinatorics problems using the complement rule.

## LOOKING AHEAD TO THE EXAM

Combinatorics transitions directly into the Probability topic. $\binom{n}{r}$ is the mechanical engine for the Binomial Distribution in statistics.
