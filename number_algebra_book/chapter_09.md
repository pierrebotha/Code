# CHAPTER 9 — FINANCIAL MATHEMATICS

## OPENING

Financial mathematics is not a separate topic; it is the direct, real-world application of geometric sequences. The IB uses finance to test if you can handle messy, non-integer exponents and complex compounding periods under pressure. There are no clean numbers here. This chapter requires absolute calculator fluency and zero premature rounding.

## CONCEPT 1: COMPOUNDING SYSTEMS

### 1. Plain-English Explanation

Compound interest is just a geometric sequence. The principal (starting amount) is your $u_1$. The interest rate generates your common ratio $r$. If interest is 5%, your multiplier is $1.05$. The formula $FV = PV(1 + \frac{r}{100k})^{kn}$ looks intimidating, but it is just $u_n = u_1(r)^n$. The only complication is "k"—the compounding periods. If a bank pays 12% annually but compounds monthly, you don't get 12% a month. You get 1% applied 12 times a year.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to adjust the ratio ($r$) and the time exponent ($n$) simultaneously based on the compounding frequency. They will test your ability to use the TVM (Time Value of Money) solver on your GDC versus setting up the algebraic equation explicitly.

### EXAM RADAR

If the question says "interest is compounded quarterly", $k=4$. The rate must be divided by 4, and the years must be multiplied by 4. Forgetting either step ruins the calculation.

### 2. Visual Intuition

[GRAPH REQUIRED — COMPARISON CURVES SHOWING SIMPLE INTEREST (LINEAR) VS COMPOUND INTEREST (EXPONENTIAL) OVER TIME]

### 3. Worked Examples

**Worked Example 1: Basic Compounding Setup**
**Question:** \$5000 is invested at a nominal annual rate of 6%, compounded monthly. Find the value after 4 years.
**Reasoning & Steps:**

1. Identify the variables: $PV = 5000$, $r = 6$, $k = 12$ (monthly), $n = 4$ (years).

2. The interest applied per month is $6\% / 12 = 0.5\%$. The multiplier is $1.005$.

3. The total number of payments is $12 \times 4 = 48$ months.

4. Set up the equation: $FV = 5000(1 + \frac{6}{100 \times 12})^{12 \times 4}$.

5. $FV = 5000(1.005)^{48}$.

6. Calculate: $5000 \times 1.270489... = 6352.45$.
**Conclusion:** Always calculate the adjusted rate and total periods before touching the formula.

**Worked Example 2: Solving for Time (Using Logs)**
**Question:** How long will it take for an investment of €2000 to double if it is invested at 4% compounded quarterly?
**Reasoning & Steps:**

1. Double the investment means $FV = 4000$.

2. $k = 4$, $r = 4$, $PV = 2000$.

3. $4000 = 2000(1 + \frac{4}{400})^{4n}$.

4. Divide by 2000: $2 = (1.01)^{4n}$.

5. Take logs: $\ln(2) = 4n \ln(1.01)$.

6. Solve for $n$: $n = \frac{\ln(2)}{4\ln(1.01)} \approx 17.41$ years.
**Conclusion:** You must use logarithms (or the GDC solver) when the unknown is the exponent.

**Worked Example 3: Continuous Compounding**
**Question:** Calculate the value of \$1000 invested at 5% compounded continuously for 3 years.
**Reasoning & Steps:**

1. "Continuous" is a mathematical limit. As $k \rightarrow \infty$, the formula simplifies to $FV = P e^{rt}$ using Euler's number $e$.

2. The rate $r$ must be a decimal: $0.05$. Time $t = 3$.

3. $FV = 1000 \times e^{(0.05 \times 3)}$.

4. $FV = 1000 \times e^{0.15}$.

5. Calculate: $1161.83$.

**Conclusion:** The word "continuous" instantly replaces the standard compound formula with the $P e^{rt}$ formula.

### 4. Exam-Style Example

**Question:** Bank A offers 6.2% interest compounded annually. Bank B offers 6.0% compounded monthly. Which bank offers a better return, and what is the effective annual rate of Bank B?
**Solution:**
To compare, calculate the "effective annual rate" (the actual percentage growth after 1 year).
Bank A effective rate: It compounds once, so it is exactly 6.2%.
Bank B effective rate: Calculate the growth of $1 over 1 year.
$FV = 1 \times (1 + \frac{6}{1200})^{12} = (1.005)^{12} \approx 1.06167$.
This means 1 dollar grew by $0.06167$.
The effective rate is $6.167\%$.
Because $6.2\% > 6.167\%$, Bank A offers the better return despite the lower compounding frequency.

### 5. What Students Get Wrong

- **Writing currency to 3 s.f.:** IB convention requires all financial answers to be given to exactly 2 decimal places (cents), even if the general rule is 3 s.f.

- **Putting decimals into the TVM solver:** If the TVM solver asks for $I\%$, you type `5`, not `0.05`. If you use the algebraic formula, you use $5/100$ or $0.05$. Mixing these up destroys the answer.

### WHERE STUDENTS LOSE MARKS

Not explicitly writing down the equation or the TVM solver inputs. If you only write the final answer and hit a wrong button on the calculator, you get 0 marks. If you write $N=48, I=6, PV=5000, PMT=0$, and then the wrong answer, you get method marks.

## CONCEPT 2: AMORTISATION AND ANNUITIES

### 1. Plain-English Explanation

Amortisation is paying off a loan with regular payments. An annuity is a retirement account where you make regular deposits. These are no longer simple geometric sequences; they are geometric *series*. Every time you make a payment, it starts its own individual compound interest timeline. The total value is the sum of all these separate timelines. The math is brutal by hand, which is why the IB expects you to use the TVM solver for these questions.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your conceptual modeling of cash flow. Are you gaining money or losing money? They test if you know when a value should be positive or negative in the calculator, and whether the payment occurs at the beginning or end of the period.

### EXAM RADAR

If a question involves "monthly payments of $200", you are dealing with an annuity/loan, not simple compound interest. The `PMT` (Payment) function on the GDC must be used.

### 2. Visual Intuition

[GRAPH REQUIRED — STAIRCASE GRAPH SHOWING DEPOSIT ADDITIONS OFFSET BY COMPOUNDING CURVES]

### 3. Worked Examples

**Worked Example 1: Loan Repayment Setup (TVM)**
**Question:** You borrow €15,000 at 8% compounded monthly. You pay it off over 5 years. What is your monthly payment?
**Reasoning & Steps:**

1. Open TVM Solver on GDC.

2. $N = 5 \times 12 = 60$ total payments.

3. $I\% = 8$ (do not divide by 12, the calculator does it).

4. $PV = +15000$ (You received this cash, so it is positive).

5. $FV = 0$ (The goal is to pay off the loan).

6. $P/Y = 12, C/Y = 12$ (Payments and compounding are monthly).

7. Solve for $PMT$.

8. $PMT = -304.145...$
**Conclusion:** The monthly payment is €304.15. The negative sign means cash is leaving your pocket.

**Worked Example 2: Future Value of Annuity**
**Question:** You deposit $100 at the end of every month into an account paying 5% compounded monthly. How much is there after 10 years?
**Reasoning & Steps:**

1. Open TVM.

2. $N = 10 \times 12 = 120$.

3. $I\% = 5$.

4. $PV = 0$ (You start with nothing).

5. $PMT = -100$ (You are putting cash away, so it is negative).

6. $P/Y = 12, C/Y = 12$.

7. Solve for $FV$.

8. $FV = 15528.227...$
**Conclusion:** The account holds $15,528.23.

**Worked Example 3: Total Interest Paid**
**Question:** Using the loan from Example 1, how much total interest was paid to the bank over the 5 years?
**Reasoning & Steps:**

1. This is a logic question, not a TVM solver button.

2. Total money paid out = Monthly payment $\times$ number of payments.

3. $304.15 \times 60 = 18249.00$.

4. Total interest = Total money paid - Original loan amount.

5. $18249 - 15000 = 3249$.

**Conclusion:** The total interest paid was €3249.

### 4. Exam-Style Example

**Question:** A couple takes out a $400,000 mortgage at 4.5% compounded monthly for 25 years. They make monthly payments. After exactly 10 years, they inherit money and want to pay off the remaining balance in a single lump sum. How much do they owe?
**Solution:**
Part 1: Find the regular monthly payment.
TVM: $N=300$, $I=4.5$, $PV=400000$, $FV=0$, $P/Y=12$.
Solve $PMT = -2223.33$.
Part 2: Find the balance after 10 years (120 payments).
Do NOT calculate $2223.33 \times 120$ and subtract from 400,000. That ignores interest.
Use the TVM solver to find the Future Value ($FV$) at year 10.
Keep everything the same: $I=4.5$, $PV=400000$, $PMT=-2223.33$, $P/Y=12$.
Change $N$ to 120 (the point in time we are checking).
Solve $FV$.
$FV \approx -294,625.34$.
This means they still owe exactly $294,625.34.

### 5. What Students Get Wrong

- **Sign errors in TVM:** Making both $PV$ and $PMT$ positive. The calculator will think you took out a loan AND the bank is giving you a monthly allowance, resulting in a wildly incorrect Future Value.

- **Manual algebra errors:** Trying to solve an annuity problem using the geometric series formula by hand under time pressure. It is allowed, but it is highly prone to error. Use the GDC.

### WHERE STUDENTS LOSE MARKS

Not writing down the TVM inputs. If you do not explicitly state $N=..., I=..., PV=..., PMT=...$ on your paper, the examiner cannot award any method marks if your final answer is wrong.

## CHAPTER CHECK

Ensure you can map the flow of cash (positive in, negative out) perfectly into your GDC's TVM solver and extract the correct exact value to 2 decimal places.

## LOOKING AHEAD TO THE EXAM

This topic often forms the final 7-8 mark question in Paper 2 Section A. It guarantees that you must understand how to document GDC usage formally.
