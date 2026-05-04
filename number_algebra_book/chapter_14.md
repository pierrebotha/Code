# CHAPTER 14 — COMPLEX PLANE

## OPENING

A complex number $a + bi$ is not just an algebraic expression; it is a physical coordinate $(a, b)$. By mapping complex numbers onto a grid called the Argand Diagram, algebra becomes geometry. Adding numbers becomes vector translation. Multiplying numbers becomes rotation and stretching. This geometric interpretation is the most powerful tool the IB expects you to wield.

## CONCEPT 1: THE ARGAND DIAGRAM

### 1. Plain-English Explanation

The Argand diagram looks exactly like a standard Cartesian x-y graph. However, the horizontal axis is the Real axis ($\text{Re}$), and the vertical axis is the Imaginary axis ($\text{Im}$). The complex number $z = 3 + 4i$ is simply plotted at the point $(3, 4)$. You can treat it as a point, or as a vector arrow starting at the origin and pointing to $(3, 4)$.

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your visual reasoning. They will give you an equation like $z_3 = z_1 + z_2$ and ask you to plot $z_3$ without doing the algebra, forcing you to use vector addition (the parallelogram rule) visually.

### EXAM RADAR

If a question asks for the geometric interpretation of multiplying by $i$, the answer is ALWAYS a $90^\circ$ (or $\frac{\pi}{2}$) counter-clockwise rotation around the origin. This is a highly tested concept.

### 2. Visual Intuition

[GRAPH REQUIRED — ARGAND DIAGRAM SHOWING A POINT Z, ITS VECTOR FROM THE ORIGIN, AND ITS CONJUGATE REFLECTED ACROSS THE REAL AXIS]

### 3. Worked Examples

**Worked Example 1: Plotting and Reflection**
**Question:** Plot $z = -2 + 3i$ and its conjugate $z^*$ on an Argand diagram. Describe their geometric relationship.
**Reasoning & Steps:**

1. The real part of $z$ is $-2$ (move left 2). The imaginary part is $3$ (move up 3). Plot the point $(-2, 3)$.

2. The conjugate is $z^* = -2 - 3i$. Plot the point $(-2, -3)$.

3. Visually, $z^*$ is directly below $z$.

4. The geometric relationship is a reflection across the Real axis.
**Conclusion:** Conjugation is a geometric reflection.

**Worked Example 2: Vector Addition**
**Question:** If $z_1 = 1 + 4i$ and $z_2 = 3 - i$, find $z_3 = z_1 + z_2$ and represent it geometrically.
**Reasoning & Steps:**

1. Algebraic addition: $(1+3) + (4-1)i = 4 + 3i$.

2. Plot $z_1$ at $(1, 4)$ and $z_2$ at $(3, -1)$.

3. Geometrically, draw a vector from $(0,0)$ to $z_1$. From the tip of $z_1$, draw the vector for $z_2$ (right 3, down 1).

4. You land exactly at $(4, 3)$, which is $z_3$.
**Conclusion:** Complex addition is exactly the same as tip-to-tail vector addition.

**Worked Example 3: The Rotation of $i$**
**Question:** Given $z = 3 + i$, calculate $iz$ and sketch both on an Argand diagram.
**Reasoning & Steps:**

1. Calculate $iz = i(3 + i) = 3i + i^2 = 3i - 1 = -1 + 3i$.

2. Plot $z$ at $(3, 1)$.

3. Plot $iz$ at $(-1, 3)$.

4. Draw lines from the origin to both points.

5. If you measure the angle between them, it is exactly $90^\circ$.

**Conclusion:** Multiplying by $i$ rotates any complex number by $\frac{\pi}{2}$ anticlockwise.

### 4. Exam-Style Example

**Question:** A complex number $z$ is represented by a point in the first quadrant of the Argand diagram. Describe the geometric transformation that maps $z$ to $-z^*$.
**Solution:**
Break the transformation down into steps based on definitions.
Step 1: The operation $z \rightarrow z^*$ reflects the point across the Real (horizontal) axis. A point in the first quadrant moves to the fourth quadrant.
Step 2: The negative sign ($-z^*$) multiplies both the real and imaginary parts by $-1$. Geometrically, this is a reflection through the origin (or a $180^\circ$ rotation). A point in the fourth quadrant reflects through the origin into the second quadrant.
Overall transformation: It is a reflection across the Imaginary (vertical) axis.
(Algebraic check: if $z = a+bi$, $z^* = a-bi$, so $-z^* = -a+bi$. The $x$-coordinate flipped, the $y$-coordinate stayed the same. This is a y-axis reflection).

### 5. What Students Get Wrong

- **Labeling axes incorrectly:** Using $x$ and $y$ instead of $\text{Re}$ and $\text{Im}$. The IB will deduct marks for incorrect axis labels on Argand diagrams.

- **Plotting $i$ on the axis:** Labeling the tick marks on the vertical axis as $1i, 2i, 3i$. The axis itself is the imaginary axis; the tick marks are just real numbers $1, 2, 3$.

### WHERE STUDENTS LOSE MARKS

Drawing sloppy parallelograms for addition. Use a ruler to ensure parallel lines if an accurate sketch is requested.

## CONCEPT 2: MODULUS AND ARGUMENT

### 1. Plain-English Explanation

Cartesian coordinates ($x, y$) tell you "how far right, how far up." Polar coordinates tell you "how far away, and in what direction."

- The **Modulus** ($|z|$) is the distance from the origin to the point. You calculate it using Pythagoras.

- The **Argument** ($\arg(z)$) is the angle the vector makes with the positive Real axis. You calculate it using trigonometry ($\tan^{-1}$).
This converts a complex number into Polar form ($z = r \text{ cis } \theta$) or Euler form ($z = r e^{i\theta}$).

### WHAT THE IB IS ACTUALLY TESTING

The IB tests your quadrant awareness. Your calculator will only give you angles in the 1st or 4th quadrant when you use inverse tangent. You MUST manually adjust the angle if your complex number is in the 2nd or 3rd quadrant.

### EXAM RADAR

The principal argument must always be given in the range $-\pi < \theta \leq \pi$. If you calculate an angle as $\frac{5\pi}{4}$ (which is larger than $\pi$), you must subtract $2\pi$ to get the valid IB answer: $-\frac{3\pi}{4}$.

### 2. Visual Intuition

[GRAPH REQUIRED — RIGHT ANGLED TRIANGLE ON THE ARGAND DIAGRAM SHOWING MODULUS AS HYPOTENUSE AND ARGUMENT AS ANGLE AT THE ORIGIN]

### 3. Worked Examples

**Worked Example 1: Calculating Modulus**
**Question:** Find the modulus of $z = -3 + 4i$.
**Reasoning & Steps:**

1. The formula is $|z| = \sqrt{a^2 + b^2}$.

2. Substitute $a = -3$ and $b = 4$. Do NOT include the $i$.

3. $|z| = \sqrt{(-3)^2 + 4^2}$.

4. $|z| = \sqrt{9 + 16} = \sqrt{25} = 5$.
**Conclusion:** The modulus is always a positive real number representing distance.

**Worked Example 2: The Quadrant Trap (Argument)**
**Question:** Find the principal argument of $z = -1 - i$.
**Reasoning & Steps:**

1. Plot the point! It is in the 3rd quadrant. This is vital.

2. Find the reference angle using the positive lengths: $\alpha = \tan^{-1}(1/1) = \frac{\pi}{4}$.

3. Because the point is in the 3rd quadrant, the angle from the positive real axis must go past $\pi$, or go backwards (negative).

4. Using the principal range ($-\pi$ to $\pi$), we measure backwards: $-\pi + \frac{\pi}{4}$.

5. The argument is $-\frac{3\pi}{4}$.

**Conclusion:** If you just typed $\tan^{-1}(-1/-1)$ into your calculator, it would say $\frac{\pi}{4}$ (1st quadrant), which is totally wrong.

**Worked Example 3: Converting to Euler Form**
**Question:** Express $z = -2\sqrt{3} + 2i$ in the form $r e^{i\theta}$.
**Reasoning & Steps:**

1. Find $r$ (modulus): $r = \sqrt{(-2\sqrt{3})^2 + 2^2} = \sqrt{12 + 4} = \sqrt{16} = 4$.

2. Find quadrant: Left and Up $\rightarrow$ 2nd quadrant.

3. Find reference angle: $\alpha = \tan^{-1}(2 / 2\sqrt{3}) = \tan^{-1}(1/\sqrt{3}) = \frac{\pi}{6}$.

4. 2nd quadrant angle: $\theta = \pi - \frac{\pi}{6} = \frac{5\pi}{6}$.

5. Construct form: $4 e^{i(5\pi/6)}$.

**Conclusion:** Euler form compresses complex geometry into exponent rules.

### 4. Exam-Style Example

**Question:** Let $z = 1 + i\sqrt{3}$. Find the modulus and argument of $z^2$.
**Solution:**
Method 1 (Algebra then geometry):
Square the number: $z^2 = (1 + i\sqrt{3})^2 = 1 + 2i\sqrt{3} + 3i^2 = 1 + 2i\sqrt{3} - 3 = -2 + 2i\sqrt{3}$.
Modulus: $|z^2| = \sqrt{(-2)^2 + (2\sqrt{3})^2} = \sqrt{4 + 12} = \sqrt{16} = 4$.
Quadrant: 2nd quadrant.
Argument: Reference angle $\tan^{-1}(2\sqrt{3}/2) = \tan^{-1}(\sqrt{3}) = \frac{\pi}{3}$.
2nd quadrant arg: $\pi - \frac{\pi}{3} = \frac{2\pi}{3}$.

Method 2 (Elite Polar Method - De Moivre Preview):
Find modulus of original $z$: $r = \sqrt{1^2 + (\sqrt{3})^2} = 2$.
Find arg of original $z$: 1st quadrant, $\tan^{-1}(\sqrt{3}/1) = \frac{\pi}{3}$.
When you square a complex number, you square the modulus and double the argument.
New modulus: $2^2 = 4$.
New arg: $2 \times \frac{\pi}{3} = \frac{2\pi}{3}$.
Both methods yield the same result.

### 5. What Students Get Wrong

- **Including $i$ in the modulus:** Writing $|z| = \sqrt{3^2 + (4i)^2} = \sqrt{9 - 16} = \sqrt{-7}$. This is completely wrong. Modulus uses the coefficients $a$ and $b$ only.

- **Degrees instead of radians:** The exponential form $e^{i\theta}$ is mathematically invalid if $\theta$ is in degrees. You must use radians.

### WHERE STUDENTS LOSE MARKS

Giving arguments outside the principal domain. If you write $\frac{5\pi}{4}$ instead of $-\frac{3\pi}{4}$, you lose the final accuracy mark.

## CHAPTER CHECK

Ensure you can always draw a quick sketch to confirm the quadrant of a complex number before finalizing its argument.

## LOOKING AHEAD TO THE EXAM

Euler form ($r e^{i\theta}$) is the absolute required syntax for the next chapter. It turns horrific Cartesian multiplication into basic exponent addition.
