# CHAPTER 12 — SYSTEMS OF EQUATIONS

## OPENING

A single equation gives you a value. A system of equations gives you an intersection. In the IB HL course, solving linear simultaneous equations is assumed knowledge. You will be tested on complex intersections: lines hitting parabolas, curves intersecting circles, and massive 3-variable systems requiring matrix logic. The focus is on choosing the most efficient method of substitution or elimination to avoid algebraic collapse.

## CONCEPT 1: LINEAR AND NON-LINEAR INTERSECTIONS

### 1. Plain-English Explanation

When you solve a system of two equations, you are finding the exact coordinates $(x,y)$ where the two graphs collide. If both are linear, they hit once (or are parallel). If one is quadratic (like a circle or parabola), they can hit twice, once (tangent), or never. The universal method is substitution: isolate a variable in the simpler linear equation, and force it into the non-linear equation, turning a 2-variable problem into a 1-variable quadratic.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your algebraic control. They will deliberately give you systems that result in horrible fractions if you substitute the wrong variable. You must scan the system and choose the path of least resistance.

### EXAM RADAR

If the question asks you to "find the points of intersection" between a line and a curve, and you end up with a quadratic equation that doesn't factorise easily, you must immediately use the quadratic formula. Do not waste 5 minutes trying to find magic factors.

### 2. Visual Intuition

[GRAPH REQUIRED — VISUAL OF A LINE INTERSECTING A CIRCLE AT TWO DISTINCT POINTS]

### 3. Worked Examples

**Worked Example 1: Choosing the Right Substitution**
**Question:** Solve the system: $x + 2y = 5$ and $x^2 + y^2 = 10$.
**Reasoning & Steps:**

1. Casual thinking: Isolate $y$ in the linear equation ($y = \frac{5-x}{2}$) and square a fraction.

2. Exam thinking: Isolate $x$ to avoid fractions entirely: $x = 5 - 2y$.

3. Substitute $x$ into the circle equation: $(5 - 2y)^2 + y^2 = 10$.

4. Expand carefully: $25 - 20y + 4y^2 + y^2 = 10$.

5. Simplify to standard quadratic form: $5y^2 - 20y + 15 = 0$.

6. Divide by 5: $y^2 - 4y + 3 = 0$.

7. Factorise: $(y-1)(y-3) = 0$, so $y=1$ or $y=3$.

8. Find $x$: If $y=1, x=5-2(1)=3$. If $y=3, x=5-2(3)=-1$.
**Conclusion:** The intersection points are $(3, 1)$ and $(-1, 3)$. Avoiding fractions prevented errors.

**Worked Example 2: The Tangent Condition (One Solution)**
**Question:** Find the value of $k$ such that the line $y = 2x + k$ is a tangent to the parabola $y = x^2 - 4x + 5$.
**Reasoning & Steps:**

1. Set the equations equal to find intersections: $2x + k = x^2 - 4x + 5$.

2. Rearrange to a single quadratic: $x^2 - 6x + (5 - k) = 0$.

3. A tangent means there is exactly ONE intersection point.

4. Therefore, the discriminant ($\Delta$) must equal zero.

5. $\Delta = (-6)^2 - 4(1)(5 - k) = 0$.

6. $36 - 20 + 4k = 0$.

7. $16 + 4k = 0 \rightarrow 4k = -16 \rightarrow k = -4$.

**Conclusion:** The discriminant is the ultimate tool for determining the number of intersections without actually solving the system.

**Worked Example 3: Hidden Quadratics in Systems**
**Question:** Solve: $xy = 12$ and $x - y = 4$.
**Reasoning & Steps:**

1. Isolate $x$: $x = y + 4$.

2. Substitute into the hyperbolic equation: $(y + 4)y = 12$.

3. Expand: $y^2 + 4y = 12$.

4. Rearrange: $y^2 + 4y - 12 = 0$.

5. Factorise: $(y + 6)(y - 2) = 0$.

6. Solutions: $y = -6, y = 2$.

7. Corresponding $x$: If $y=-6, x=-2$. If $y=2, x=6$.

**Conclusion:** Non-linear does not just mean squared terms; multiplied variables require the exact same substitution logic.

### 4. Exam-Style Example

**Question:** Solve the simultaneous equations: $3^x \cdot 9^y = 27$ and $\log_2(x) + \log_2(y) = 3$.
**Solution:**
This system tests logarithm and exponent laws before you can even start solving.
First, simplify the exponential equation using base 3.
$3^x \cdot (3^2)^y = 3^3$.
$3^{x + 2y} = 3^3$.
Equating the exponents: $x + 2y = 3$. (Equation 1)
Second, simplify the logarithmic equation.
$\log_2(xy) = 3$.
Convert to exponential form: $xy = 2^3 = 8$. (Equation 2)
Now solve the linear/non-linear system: $x + 2y = 3$ and $xy = 8$.
From Eq 1, $x = 3 - 2y$.
Substitute into Eq 2: $(3 - 2y)y = 8$.
$3y - 2y^2 = 8 \rightarrow 2y^2 - 3y + 8 = 0$.
Check the discriminant: $\Delta = (-3)^2 - 4(2)(8) = 9 - 64 = -55$.
Because $\Delta < 0$, there are no real solutions to the quadratic.
Therefore, the original system of equations has no real solutions.

### 5. What Students Get Wrong

- **Forgetting the corresponding variable:** Solving a massive quadratic for $x$, getting $x=2, x=5$, and stopping. You must substitute them back to find the $y$ coordinates.

- **Squaring binomials incorrectly:** When substituting $(3-y)^2$, writing $9 - y^2$ instead of $9 - 6y + y^2$.

### WHERE STUDENTS LOSE MARKS

Failing to state the final coordinate pairs clearly. Examiners want to see $(x_1, y_1)$ and $(x_2, y_2)$ unambiguously linked, not a random list of 4 numbers scattered on the page.

## CONCEPT 2: MATRIX APPROACHES (3-VARIABLE SYSTEMS)

### 1. Plain-English Explanation

When you have three variables ($x, y, z$) and three equations, representing three 3D planes intersecting at a point, manual substitution becomes a chaotic nightmare of algebra. Matrices act as a spreadsheet for algebra, stripping away the letters and allowing you to manipulate just the coefficients. While row-reduction is powerful, the IB heavily tests using the inverse matrix on your GDC to solve massive systems instantly.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your ability to set up the matrix equation $AX = B$ and solve it as $X = A^{-1}B$. They will bury the three equations in a word problem and assess if you can construct the matrix correctly.

### EXAM RADAR

If an equation is missing a variable (e.g., $2x + z = 5$), students often shift the columns. You MUST insert a $0$ coefficient for the missing variable ($2x + 0y + 1z = 5$) or your matrix will fail.

### 2. Visual Intuition

[GRAPH REQUIRED — THREE PLANES INTERSECTING AT A SINGLE POINT IN 3D SPACE]

### 3. Worked Examples

**Worked Example 1: Matrix Setup**
**Question:** Write the system as a matrix equation:
$2x - y + 3z = 8$
$x + 4y - z = 2$
$3x + y = 5$
**Reasoning & Steps:**

1. Create the coefficient matrix $A$. Watch the missing $z$ in the 3rd equation.

$A = \begin{pmatrix} 2 & -1 & 3 \\ 1 & 4 & -1 \\ 3 & 1 & 0 \end{pmatrix}$

1. Create the variable matrix $X$.

$X = \begin{pmatrix} x \\ y \\ z \end{pmatrix}$

1. Create the constant matrix $B$.

$B = \begin{pmatrix} 8 \\ 2 \\ 5 \end{pmatrix}$

1. The equation is $AX = B$.

**Conclusion:** Perfect column alignment is required for a valid matrix.

**Worked Example 2: Solving via Inverse**
**Question:** Use your GDC to solve the system from Example 1.
**Reasoning & Steps:**

1. Enter Matrix A into the calculator.

2. Enter Matrix B into the calculator.

3. The algebraic solution is $X = A^{-1}B$.

4. **Warning:** Do not calculate $B \times A^{-1}$. Matrix multiplication is not commutative. The inverse MUST be on the left.

5. Compute $A^{-1}B$ on the GDC.

6. The result is a $3 \times 1$ matrix: $\begin{pmatrix} 1.45 \\ 0.65 \\ 1.9 \end{pmatrix}$.
**Conclusion:** $x = 1.45, y = 0.65, z = 1.9$.

**Worked Example 3: Singular Matrices**
**Question:** A system of 3 equations is put into matrix form $A$. The GDC returns a "Singular Matrix" error. What does this mean?
**Reasoning & Steps:**

1. A singular matrix has a determinant of zero ($\det(A) = 0$).

2. This means the matrix has no inverse ($A^{-1}$ does not exist).

3. Geometrically, it means the three planes do not intersect at a single point.

4. They could be parallel, or they could form a triangular prism shape with no common intersection.
**Conclusion:** A singular matrix means the system has either no solutions or infinite solutions.

### 4. Exam-Style Example

**Question:** A quadratic function $f(x) = ax^2 + bx + c$ passes through the points $(1, 4)$, $(-1, 10)$, and $(2, 7)$. Find the equation of the function.
**Solution:**
Use the coordinates to set up a 3-variable system for $a, b, c$.
Substitute $x=1, y=4$: $a(1)^2 + b(1) + c = 4 \rightarrow a + b + c = 4$.
Substitute $x=-1, y=10$: $a(-1)^2 + b(-1) + c = 10 \rightarrow a - b + c = 10$.
Substitute $x=2, y=7$: $a(2)^2 + b(2) + c = 7 \rightarrow 4a + 2b + c = 7$.
Set up the matrix equation $AX = B$:
$\begin{pmatrix} 1 & 1 & 1 \\ 1 & -1 & 1 \\ 4 & 2 & 1 \end{pmatrix} \begin{pmatrix} a \\ b \\ c \end{pmatrix} = \begin{pmatrix} 4 \\ 10 \\ 7 \end{pmatrix}$.
Use the GDC: $X = A^{-1}B$.
Result: $X = \begin{pmatrix} 2 \\ -3 \\ 5 \end{pmatrix}$.
Therefore, $a=2, b=-3, c=5$.
The function is $f(x) = 2x^2 - 3x + 5$.

### 5. What Students Get Wrong

- **$X = B \cdot A^{-1}$:** Attempting to multiply the constant matrix by the inverse matrix in the wrong order. Matrix dimensions will cause an error, or yield garbage data.

- **Manual calculation hubris:** Trying to solve a 3x3 system by hand in a Paper 2 exam. You will waste 10 minutes and make a sign error. Use the machine.

### WHERE STUDENTS LOSE MARKS

Not showing the matrix setup on paper. If you only write the three equations and then write the final answer, you will lose method marks. You must explicitly write $X = A^{-1}B$ to prove you used a valid mathematical method.

## CHAPTER CHECK

Ensure you can fluently pivot from manual non-linear substitution to rapid GDC matrix implementation depending on the exam paper constraints.

## LOOKING AHEAD TO THE EXAM

Systems of equations are the backbone of vectors and complex numbers. If you cannot solve a system efficiently, the final chapters of the course will be impenetrable.
