# CHAPTER 15 — DE MOIVRE & ROOTS

## OPENING

If you need to calculate $(1+i)^8$, expanding the brackets manually would take pages of algebra and invite disaster. De Moivre's Theorem is the shortcut. By converting complex numbers from grid coordinates (Cartesian) into rotational vectors (Polar/Euler), multiplication and powers become terrifyingly simple. This chapter represents the peak of Topic 1, combining geometry, trigonometry, and exponent laws into a single framework.

## CONCEPT 1: POLAR MULTIPLICATION

### 1. Plain-English Explanation

When you multiply two complex numbers in polar form, two distinct things happen geometrically:

1. Their lengths (moduli) multiply together.

2. Their angles (arguments) add together.
If $z_1 = r_1 e^{i\theta_1}$ and $z_2 = r_2 e^{i\theta_2}$, then $z_1 z_2 = (r_1 r_2)e^{i(\theta_1 + \theta_2)}$.
De Moivre's Theorem simply extends this to powers: if you multiply a number by itself $n$ times, you raise the length to the power of $n$, and you multiply the angle by $n$. So, $z^n = r^n e^{in\theta}$.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your strategic choice of form. If they ask you to add complex numbers, you must use Cartesian ($a+bi$). If they ask you to multiply, divide, or apply powers, you MUST convert to Polar/Euler form.

### EXAM RADAR

If you calculate an angle like $\frac{10\pi}{3}$ after multiplying arguments, you are expected to reduce it back to the principal domain ($-\pi < \theta \leq \pi$) by subtracting multiples of $2\pi$.

### 2. Visual Intuition

[GRAPH REQUIRED — TWO VECTORS MULTIPLYING, SHOWING THE NEW VECTOR WITH COMBINED LENGTH AND SUMMED ANGLE]

### 3. Worked Examples

**Worked Example 1: De Moivre with Powers**
**Question:** Evaluate $(1 - i)^6$, giving your answer in Cartesian form.
**Reasoning & Steps:**

1. Do not expand brackets. Convert $1-i$ to polar form.

2. $r = \sqrt{1^2 + (-1)^2} = \sqrt{2}$.

3. Quadrant: 4th. Angle: $\tan^{-1}(1/1) = \pi/4$, so $\theta = -\pi/4$.

4. The number is $\sqrt{2} e^{-i\pi/4}$.

5. Apply De Moivre: Raise modulus to power 6, multiply angle by 6.

6. $(\sqrt{2})^6 = (2^{1/2})^6 = 2^3 = 8$.

7. $6 \times (-\pi/4) = -6\pi/4 = -3\pi/2$.

8. The result in polar is $8 e^{-3\pi i / 2}$.

9. Convert back to Cartesian: $8(\cos(-3\pi/2) + i\sin(-3\pi/2))$.

10. $\cos(-3\pi/2) = 0$, $\sin(-3\pi/2) = 1$.

11. Answer: $8(0 + 1i) = 8i$.

**Conclusion:** A massive algebraic expansion collapses into a clean, single term.

**Worked Example 2: Polar Division**
**Question:** If $z_1 = 12 \text{ cis } (\frac{3\pi}{4})$ and $z_2 = 3 \text{ cis } (\frac{\pi}{4})$, find $\frac{z_1}{z_2}$.
**Reasoning & Steps:**

1. For division, divide the moduli and subtract the arguments.

2. Modulus: $12 / 3 = 4$.

3. Argument: $\frac{3\pi}{4} - \frac{\pi}{4} = \frac{2\pi}{4} = \frac{\pi}{2}$.

4. The result is $4 \text{ cis } (\frac{\pi}{2})$.

5. In Cartesian: $4(\cos(\pi/2) + i\sin(\pi/2)) = 4(0 + 1i) = 4i$.

**Conclusion:** Polar division is vastly superior to multiplying by a Cartesian conjugate.

**Worked Example 3: Trigonometric Identities via De Moivre**
**Question:** Express $\cos(3\theta)$ in terms of powers of $\cos(\theta)$.
**Reasoning & Steps:**

1. By De Moivre: $(\cos\theta + i\sin\theta)^3 = \cos(3\theta) + i\sin(3\theta)$.

2. Also, expand LHS using binomial expansion (or manual expansion):
   $\cos^3\theta + 3\cos^2\theta(i\sin\theta) + 3\cos\theta(i\sin\theta)^2 + (i\sin\theta)^3$.

3. Apply $i^2 = -1$ and $i^3 = -i$:

   $\cos^3\theta + 3i\cos^2\theta\sin\theta - 3\cos\theta\sin^2\theta - i\sin^3\theta$.

4. Group Real and Imaginary parts:

   $(\cos^3\theta - 3\cos\theta\sin^2\theta) + i(3\cos^2\theta\sin\theta - \sin^3\theta)$.

5. Equate Real parts from step 1 and step 4:

   $\cos(3\theta) = \cos^3\theta - 3\cos\theta\sin^2\theta$.

6. Substitute $\sin^2\theta = 1 - \cos^2\theta$ to get everything in terms of $\cos$:

   $\cos^3\theta - 3\cos\theta(1 - \cos^2\theta) = \cos^3\theta - 3\cos\theta + 3\cos^3\theta = 4\cos^3\theta - 3\cos\theta$.
**Conclusion:** De Moivre provides a master framework to derive any multiple angle trig identity.

### 4. Exam-Style Example

**Question:** Solve the equation $z^3 = 8i$, giving your answers in exponential form $r e^{i\theta}$.
**Solution:**
We are looking for the cube roots of $8i$.
First, express $8i$ in Euler form.
Modulus is 8. It lies on the positive imaginary axis, so the angle is $\frac{\pi}{2}$.
$8i = 8 e^{i(\pi/2 + 2k\pi)}$ (We add the $2k\pi$ because rotating a full circle lands on the same point, which is crucial for finding multiple roots).
We want $z = (8 e^{i(\pi/2 + 2k\pi)})^{1/3}$.
Apply De Moivre: take the cube root of the modulus, and divide the angle by 3.
$r = 8^{1/3} = 2$.
$\theta = \frac{\pi/2 + 2k\pi}{3} = \frac{\pi}{6} + \frac{2k\pi}{3}$.
To find the 3 unique roots, substitute $k = 0, 1, 2$.
If $k=0$: $\theta = \frac{\pi}{6}$. Root: $2 e^{i\pi/6}$.
If $k=1$: $\theta = \frac{\pi}{6} + \frac{4\pi}{6} = \frac{5\pi}{6}$. Root: $2 e^{i5\pi/6}$.
If $k=2$: $\theta = \frac{\pi}{6} + \frac{8\pi}{6} = \frac{9\pi}{6} = \frac{3\pi}{2}$.
Adjust $3\pi/2$ to principal domain: $3\pi/2 - 2\pi = -\pi/2$. Root: $2 e^{-i\pi/2}$.
The three roots are $2 e^{i\pi/6}$, $2 e^{i5\pi/6}$, and $2 e^{-i\pi/2}$.

### 5. What Students Get Wrong

- **Forgetting the $2k\pi$ periodicity:** If you just divide the angle by 3, you find ONE root. A cubic equation MUST have THREE roots. Adding $2k\pi$ before dividing is the only way to find the others.

- **Applying De Moivre to Cartesian:** Trying to calculate $(3+4i)^5$ by doing $3^5 + (4i)^5$. This is a catastrophic failure of basic algebra.

### WHERE STUDENTS LOSE MARKS

Leaving final answers with arguments outside the principal domain. If your third root evaluates to $\frac{11\pi}{6}$, you will lose the final mark unless you convert it to $-\frac{\pi}{6}$.

## CONCEPT 2: N-TH ROOTS OF UNITY

### 1. Plain-English Explanation

When you solve $x^3 = 1$ in real numbers, the only answer is $x=1$. In the complex plane, there are 3 answers. They are called the "roots of unity" (unity meaning 1). Geometrically, these roots are spaced perfectly evenly around a circle of radius 1. The three cube roots form a perfect equilateral triangle. The four fourth-roots form a perfect square. The $n$-th roots always sum to exactly zero, because pulling perfectly evenly in all directions results in no movement.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your geometric intuition. They will ask you to plot the 5 roots of $z^5 = 32$ and find the area of the pentagon they form. You must realize that roots are just vertices of a regular polygon.

### EXAM RADAR

A classic 1-mark question is "Find the sum of the roots of $z^7 = 1$." The answer is always 0. Do not calculate the roots.

### 2. Visual Intuition

[GRAPH REQUIRED — UNIT CIRCLE SHOWING THE 5 FIFTH ROOTS OF UNITY FORMING A PERFECT REGULAR PENTAGON]

### 3. Worked Examples

**Worked Example 1: Finding Roots of Unity**
**Question:** Find the three cube roots of 1 in Euler form.
**Reasoning & Steps:**

1. Write 1 in Euler form: $1 = 1 e^{i(0 + 2k\pi)}$.

2. Apply the $1/3$ power: $z = 1^{1/3} e^{i(2k\pi / 3)}$.

3. Evaluate for $k=0, 1, 2$.

4. $k=0 \rightarrow 1 e^{0i} = 1$.

5. $k=1 \rightarrow 1 e^{i(2\pi/3)}$.

6. $k=2 \rightarrow 1 e^{i(4\pi/3)}$, adjust to principal: $1 e^{-i(2\pi/3)}$.
**Conclusion:** The roots are spaced exactly $\frac{2\pi}{3}$ ($120^\circ$) apart.

**Worked Example 2: Geometric Area of Roots**
**Question:** The solutions to $z^4 = 16$ form a polygon in the complex plane. Find its area.
**Reasoning & Steps:**

1. Since the modulus is 16, the roots will have a modulus of $16^{1/4} = 2$.

2. This means the roots lie on a circle of radius 2.

3. Since it is $z^4$, there are 4 roots, forming a square.

4. The roots lie on the axes (distance 2 from origin): $(2,0), (0,2), (-2,0), (0,-2)$.

5. The square is made of 4 triangles, each with base 2 and height 2.

6. Area of one triangle = $\frac{1}{2}(2)(2) = 2$.

7. Total area = $4 \times 2 = 8$.

**Conclusion:** Linking roots to polygon geometry bypasses complex algebra.

**Worked Example 3: The Factor Theorem with Complex Roots**
**Question:** If $w = e^{i(2\pi/3)}$ is a cube root of unity, show that $1 + w + w^2 = 0$.
**Reasoning & Steps:**

1. Since $w$ is a root of $z^3 = 1$, we know $w^3 - 1 = 0$.

2. Factor the difference of cubes: $(w - 1)(w^2 + w + 1) = 0$.

3. Since $w \neq 1$ (it is the complex root), the first bracket is not zero.

4. Therefore, the second bracket must equal zero: $w^2 + w + 1 = 0$.
**Conclusion:** The sum of the roots of unity is always zero.

### 4. Exam-Style Example

**Question:** By considering the roots of $z^5 - 1 = 0$, prove that $\cos(72^\circ) + \cos(144^\circ) = -0.5$.
**Solution:**
The 5 roots of unity sum to 0.
The roots are $1, w, w^2, w^3, w^4$ where $w = e^{i(2\pi/5)}$. Note $2\pi/5$ is $72^\circ$.
So, $1 + w + w^2 + w^3 + w^4 = 0$.
Look at the real parts of these roots. The sum of the real parts must also equal 0.
Real part of 1 is 1.
Real part of $w$ is $\cos(72^\circ)$.
Real part of $w^2$ is $\cos(144^\circ)$.
Real part of $w^3$ is $\cos(216^\circ)$. But by symmetry, $\cos(216^\circ) = \cos(144^\circ)$.
Real part of $w^4$ is $\cos(288^\circ)$. By symmetry, $\cos(288^\circ) = \cos(72^\circ)$.
Sum of real parts: $1 + \cos(72) + \cos(144) + \cos(144) + \cos(72) = 0$.
$1 + 2\cos(72) + 2\cos(144) = 0$.
$2(\cos(72) + \cos(144)) = -1$.
$\cos(72^\circ) + \cos(144^\circ) = -0.5$.

### 5. What Students Get Wrong

- **Calculating the root instead of the geometry:** Spending 10 minutes finding exact surd forms for 5 roots when the question only asks for the perimeter of the shape they form (which can be found using basic trig on a single triangle).

- **Misidentifying the spacing:** The angular spacing between $n$-th roots is ALWAYS $\frac{2\pi}{n}$.

### WHERE STUDENTS LOSE MARKS

Not realizing that roots of real coefficients always come in conjugate pairs. If $a+bi$ is a root, $a-bi$ MUST be a root.

## CHAPTER CHECK

Ensure you can map any algebraic power to its corresponding polar multiplier, and visualize roots as vertices of symmetrical polygons.

## LOOKING AHEAD TO THE EXAM

This marks the end of the explicit Complex Numbers syllabus, but these tools (specifically $e^{i\theta}$) will be heavily utilized in calculus to solve complex integrals.
