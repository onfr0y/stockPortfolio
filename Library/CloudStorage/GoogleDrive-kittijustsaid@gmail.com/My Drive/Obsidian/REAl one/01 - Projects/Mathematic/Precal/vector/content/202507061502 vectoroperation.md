---
date: 2025-07-06T15:02
tags: []
---
[# [[Vector]] Analysis Notes

---

## Ⅰ. Fundamental Concepts

### ➤ Scalar vs. Vector

In physics and mathematics, quantities are classified into two main categories:

> [!NOTE]
> **Scalar:** A quantity that has **only magnitude**.
> * *Examples:* Mass, temperature, speed, distance.

> [!NOTE]
> **Vector:** A quantity that has both **magnitude and direction**.
> * *Examples:* Force, velocity, displacement, acceleration.

---

## Ⅱ. Representing Vectors

### ➤ Graphical Representation

A vector is visually represented by an arrow.
* The **tail** is the starting point (A).
* The **head** is the endpoint (B).
* The **length** of the arrow represents the vector's magnitude.
* The **arrowhead** indicates its direction.

**Vector from A to B:** $\vec{AB}$

### ➤ Coordinate Representation

A 2D vector can be represented by its components along the x and y axes. If a vector starts at point $A(x_1, y_1)$ and ends at point $B(x_2, y_2)$, the vector $\vec{AB}$ is:

$$ \vec{AB} = \begin{pmatrix} x_2 - x_1 \\ y_2 - y_1 \end{pmatrix} $$

**Example:**
For a vector from $A(1, 1)$ to $B(4, 5)$:
$$ \vec{AB} = \begin{pmatrix} 4 - 1 \\ 5 - 1 \end{pmatrix} = \begin{pmatrix} 3 \\ 4 \end{pmatrix} $$

The **magnitude** (or length) of this vector, denoted as $|\vec{AB}|$, is found using the Pythagorean theorem:
$$ |\vec{AB}| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5 $$

### ➤ Unit Vectors

A unit vector is a vector with a magnitude of exactly **1**. It specifies a direction.

> [!INFO] Formula for a Unit Vector
> The unit vector $\hat{a}$ in the direction of a vector $\vec{a}$ is found by dividing the vector by its magnitude:
> $$ \hat{a} = \frac{\vec{a}}{|\vec{a}|} $$

**Example:**
Find the unit vector of $\vec{AB} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$.
1.  **Find the magnitude:** $|\vec{AB}| = 5$.
2.  **Divide the vector by its magnitude:**
    $$ \widehat{AB} = \frac{1}{5} \begin{pmatrix} 3 \\ 4 \end{pmatrix} = \begin{pmatrix} 3/5 \\ 4/5 \end{pmatrix} $$

---

## Ⅲ. Vector Operations

### ➤ Addition and Subtraction (Head-to-Tail Rule)

To add vectors $\vec{a}$ and $\vec{b}$, place the tail of $\vec{b}$ at the head of $\vec{a}$. The resultant vector $\vec{c} = \vec{a} + \vec{b}$ is the vector drawn from the tail of $\vec{a}$ to the head of $\vec{b}$.

* **Addition:** $\vec{AC} = \vec{AB} + \vec{BC}$
* **Subtraction:** $\vec{a} - \vec{b} = \vec{a} + (-\vec{b})$, where $-\vec{b}$ is a vector with the same magnitude as $\vec{b}$ but in the opposite direction.

### ➤ Scalar Multiplication

Multiplying a vector by a scalar (a number) scales its magnitude.
* If the scalar is `k > 0`, the direction is unchanged.
* If the scalar is `k < 0`, the direction is reversed.

**Example:**
If $\vec{v} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$, then $2\vec{v} = \begin{pmatrix} 6 \\ 8 \end{pmatrix}$ and $-\frac{1}{2}\vec{v} = \begin{pmatrix} -1.5 \\ -2 \end{pmatrix}$.

---

## Ⅳ. Vector Problems & Examples

Let $\vec{AB} = \vec{u}$ and $\vec{AC} = \vec{v}$ for the triangle problems below.

### ➤ Problem 1: Median of a Triangle

**Given:** In $\triangle ABC$, D is the midpoint of the side BC.
**Find:** The median vector $\vec{AD}$.

**Solution:**
1.  We can express $\vec{AD}$ as the sum of two vectors: $\vec{AD} = \vec{AB} + \vec{BD}$.
2.  $\vec{BD}$ is half of the vector $\vec{BC}$. First, find $\vec{BC}$:
    $$ \vec{BC} = \vec{BA} + \vec{AC} = -\vec{AB} + \vec{AC} = -\vec{u} + \vec{v} $$
3.  Since D is the midpoint, $\vec{BD} = \frac{1}{2}\vec{BC} = \frac{1}{2}(-\vec{u} + \vec{v})$.
4.  Substitute this back into the equation for $\vec{AD}$:
    $$ \vec{AD} = \vec{u} + \frac{1}{2}(-\vec{u} + \vec{v}) = \vec{u} - \frac{1}{2}\vec{u} + \frac{1}{2}\vec{v} $$
    $$ \vec{AD} = \frac{1}{2}\vec{u} + \frac{1}{2}\vec{v} = \frac{1}{2}(\vec{u} + \vec{v}) $$

### ➤ Problem 2: Section Formula (Specific Ratio)

**Given:** In $\triangle ABC$, point D divides the side BC in the ratio $BD:DC = 1:2$.
**Find:** The vector $\vec{AD}$.

**Solution:**
1.  Start with the path: $\vec{AD} = \vec{AB} + \vec{BD}$.
2.  D divides BC in the ratio 1:2, so $\vec{BD}$ is $\frac{1}{1+2} = \frac{1}{3}$ of the way along $\vec{BC}$.
    $$ \vec{BD} = \frac{1}{3}\vec{BC} = \frac{1}{3}(-\vec{u} + \vec{v}) $$
3.  Substitute back into the equation for $\vec{AD}$:
    $$ \vec{AD} = \vec{u} + \frac{1}{3}(-\vec{u} + \vec{v}) = \vec{u} - \frac{1}{3}\vec{u} + \frac{1}{3}\vec{v} $$
    $$ \vec{AD} = \frac{2}{3}\vec{u} + \frac{1}{3}\vec{v} $$

### ➤ Problem 3: Section Formula (General)

**Given:** In $\triangle ABC$, point D divides the side BC in the ratio $BD:DC = m:n$.
**Find:** The vector $\vec{AD}$.

**Solution:**
Following the same logic as above:
1.  $\vec{AD} = \vec{AB} + \vec{BD}$.
2.  $\vec{BD} = \frac{m}{m+n}\vec{BC} = \frac{m}{m+n}(-\vec{u} + \vec{v})$.
3.  Substitute and simplify:
    $$ \vec{AD} = \vec{u} + \frac{m}{m+n}(-\vec{u} + \vec{v}) = \frac{(m+n)\vec{u} - m\vec{u} + m\vec{v}}{m+n} $$
    > [!SUCCESS] Section Formula
    > $$ \vec{AD} = \frac{n\vec{u} + m\vec{v}}{m+n} $$

### ➤ Problem 4: Centroid of a Triangle

**Given:** In $\triangle ABC$, D is the midpoint of BC, and point O (the centroid) divides the median AD in the ratio $AO:OD = 2:1$.
**Find:** The vector $\vec{AO}$.

**Solution:**
1.  From Problem 1, we know the median vector is $\vec{AD} = \frac{1}{2}(\vec{u} + \vec{v})$.
2.  Point O is $\frac{2}{2+1} = \frac{2}{3}$ of the way along the median $\vec{AD}$.
3.  Therefore:
    $$ \vec{AO} = \frac{2}{3}\vec{AD} = \frac{2}{3} \left( \frac{1}{2}(\vec{u} + \vec{v}) \right) $$
    $$ \vec{AO} = \frac{1}{3}(\vec{u} + \vec{v}) $$

### ➤ Problem 5: Vector Between Internal Points

**Given:** In $\triangle ABC$, E is on BC such that $BE:EC = 1:2$, and F is on AC such that $AF:FC = 2:1$.
**Find:** The vector $\vec{EF}$.

**Solution:**
1.  Express $\vec{EF}$ using a path through a vertex, for instance, vertex C: $\vec{EF} = \vec{EC} + \vec{CF}$.
2.  Find $\vec{EC}$. Since $BE:EC = 1:2$, E is $\frac{2}{3}$ of the way from C to B.
    $$ \vec{EC} = \frac{2}{3}\vec{BC} = \frac{2}{3}(-\vec{u} + \vec{v}) $$
3.  Find $\vec{CF}$. Since $AF:FC = 2:1$, F is $\frac{1}{3}$ of the way from C to A.
    $$ \vec{CF} = \frac{1}{3}\vec{CA} = \frac{1}{3}(-\vec{AC}) = -\frac{1}{3}\vec{v} $$
4.  Combine the vectors:
    $$ \vec{EF} = \frac{2}{3}(-\vec{u} + \vec{v}) - \frac{1}{3}\vec{v} = -\frac{2}{3}\vec{u} + \frac{2}{3}\vec{v} - \frac{1}{3}\vec{v} $$
    $$ \vec{EF} = -\frac{2}{3}\vec{u} + \frac{1}{3}\vec{v} $$

### ➤ Problem 6: Vectors in a Regular Hexagon

**Given:** A regular hexagon ABCDEF with $\vec{AB} = \vec{u}$ and $\vec{BC} = \vec{v}$.
**Find:** Other vectors in terms of $\vec{u}$ and $\vec{v}$.

**Solution:**
By using the geometric properties of a regular hexagon:
* $\vec{AC} = \vec{AB} + \vec{BC} = \vec{u} + \vec{v}$
* $\vec{CD} = \vec{v} - \vec{u}$
* $\vec{DE} = -\vec{AB} = -\vec{u}$
* $\vec{EF} = -\vec{BC} = -\vec{v}$
* $\vec{FA} = -\vec{CD} = \vec{u} - \vec{v}$
* The long diagonal is $$\vec{AD} = \vec{AC} + \vec{CD} = (\vec{u} + \vec{v}) + (\vec{v} - \vec{u}) = 2\vec{v}$$](<# Vector Analysis Notes

---

## Ⅰ. Fundamental Concepts

### ➤ Scalar vs. Vector

In physics and mathematics, quantities are classified into two main categories:

%3E [!NOTE]
> **Scalar:** A quantity that has **only magnitude**.
> * Examples: Mass, temperature, speed, distance.

> [!NOTE]
> **Vector:** A quantity that has both **magnitude and direction**.
> * Examples: Force, velocity, displacement, acceleration.

---

## Ⅱ. Representing Vectors

### ➤ Graphical Representation

A vector is visually represented by an arrow.
* The **tail** is the starting point (A).
* The **head** is the endpoint (B).
* The **length** of the arrow represents the [[Vector sylybus|vector]]'s magnitude.
* The **arrowhead** indicates its direction.

**[[Vector sylybus|Vector]] from A to B:** $\vec{AB}$

### ➤ Coordinate Representation

A 2D [[Vector sylybus|vector]] can be represented by its components along the x and y axes. If a [[Vector sylybus|vector]] starts at point $A(x_1, y_1)$ and ends at point $B(x_2, y_2)$, the [[Vector sylybus|vector]] $\vec{AB}$ is:

$$
\vec{AB} = \begin{pmatrix} x_2 - x_1 \\ y_2 - y_1 \end{pmatrix}
$$

**Example:**
For a [[Vector sylybus|vector]] from $A(1, 1)$ to $B(4, 5)$:
$$
\vec{AB} = \begin{pmatrix} 4 - 1 \\ 5 - 1 \end{pmatrix} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}
$$

The **magnitude** (or length) of this [[Vector sylybus|vector]], denoted as $|\vec{AB}|$, is found using the Pythagorean theorem:
$$
|\vec{AB}| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5
$$

### ➤ Unit Vectors

A unit [[Vector sylybus|vector]] is a [[Vector sylybus|vector]] with a magnitude of exactly **1**. It specifies a direction.

> [!INFO] Formula for a Unit [[Vector sylybus|Vector]]
> $$ \hat{a} = \frac{\vec{a}}{|\vec{a}|} $$

**Example:**
Find the unit [[Vector sylybus|vector]] of $\vec{AB} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$.
1.  **Find the magnitude:** $|\vec{AB}| = 5$.
2.  **Divide the [[Vector sylybus|vector]] by its magnitude:**
    $$
    \widehat{AB} = \frac{1}{5} \begin{pmatrix} 3 \\ 4 \end{pmatrix} = \begin{pmatrix} 3/5 \\ 4/5 \end{pmatrix}
    $$

---

## Ⅲ. Vector Operations

### ➤ Addition and Subtraction (Head-to-Tail Rule)

To add vectors $\vec{a}$ and $\vec{b}$, place the tail of $\vec{b}$ at the head of $\vec{a}$. The resultant vector $\vec{c} = \vec{a} + \vec{b}$ is the vector drawn from the tail of $\vec{a}$ to the head of $\vec{b}$.

* **Addition:** $\vec{AC} = \vec{AB} + \vec{BC}$
* **Subtraction:** $\vec{a} - \vec{b} = \vec{a} + (-\vec{b})$, where $-\vec{b}$ is a vector with the same magnitude as $\vec{b}$ but in the opposite direction.

### ➤ Scalar Multiplication

Multiplying a vector by a scalar (a number) scales its magnitude.
* If the scalar is `k > 0`, the direction is unchanged.
* If the scalar is `k %3C 0`, the direction is reversed.

**Example:**
If $\vec{v} = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$, then $2\vec{v} = \begin{pmatrix} 6 \\ 8 \end{pmatrix}$ and $-\frac{1}{2}\vec{v} = \begin{pmatrix} -1.5 \\ -2 \end{pmatrix}$.

---

## Ⅳ. [[Vector sylybus|Vector]] Problems & Examples

Let $\vec{AB} = \vec{u}$ and $\vec{AC} = \vec{v}$ for the triangle problems below.

### ➤ Problem 1: Median of a Triangle

**Given:** In $\triangle ABC$, D is the midpoint of the side BC.
**Find:** The median [[Vector sylybus|vector]] $\vec{AD}$.

> [!SOLUTION]
> 1.  We can express $\vec{AD}$ as the sum of two vectors: $\vec{AD} = \vec{AB} + \vec{BD}$.
> 2.  $\vec{BD}$ is half of the [[Vector sylybus|vector]] $\vec{BC}$. First, find $\vec{BC}$:
>     $$
>     \vec{BC} = \vec{BA} + \vec{AC} = -\vec{AB} + \vec{AC} = -\vec{u} + \vec{v}
>     $$
> 3.  Since D is the midpoint, $\vec{BD} = \frac{1}{2}\vec{BC} = \frac{1}{2}(-\vec{u} + \vec{v})$.
> 4.  Substitute this back into the equation for $\vec{AD}$:
>     $$
>     \vec{AD} = \vec{u} + \frac{1}{2}(-\vec{u} + \vec{v}) = \vec{u} - \frac{1}{2}\vec{u} + \frac{1}{2}\vec{v}
>     $$
>     $$
>     \vec{AD} = \frac{1}{2}\vec{u} + \frac{1}{2}\vec{v} = \frac{1}{2}(\vec{u} + \vec{v})
>     $$

### ➤ Problem 2: Section Formula (Specific Ratio)

**Given:** In $\triangle ABC$, point D divides the side BC in the ratio $BD:DC = 1:2$.
**Find:** The [[Vector sylybus|vector]] $\vec{AD}$.

> [!SOLUTION]
> 1.  Start with the path: $\vec{AD} = \vec{AB} + \vec{BD}$.
> 2.  D divides BC in the ratio 1:2, so $\vec{BD}$ is $\frac{1}{1+2} = \frac{1}{3}$ of the way along $\vec{BC}$.
>     $$
>     \vec{BD} = \frac{1}{3}\vec{BC} = \frac{1}{3}(-\vec{u} + \vec{v})
>     $$
> 3.  Substitute back into the equation for $\vec{AD}$:
>     $$
>     \vec{AD} = \vec{u} + \frac{1}{3}(-\vec{u} + \vec{v}) = \vec{u} - \frac{1}{3}\vec{u} + \frac{1}{3}\vec{v}
>     $$
>     $$
>     \vec{AD} = \frac{2}{3}\vec{u} + \frac{1}{3}\vec{v}
>     $$

### ➤ Problem 3: Section Formula (General)

**Given:** In $\triangle ABC$, point D divides the side BC in the ratio $BD:DC = m:n$.
**Find:** The [[Vector sylybus|vector]] $\vec{AD}$.

> [!SOLUTION]
> Following the same logic as above:
> 1.  $\vec{AD} = \vec{AB} + \vec{BD}$.
> 2.  $\vec{BD} = \frac{m}{m+n}\vec{BC} = \frac{m}{m+n}(-\vec{u} + \vec{v})$.
> 3.  Substitute and simplify:
>     $$
>     \vec{AD} = \vec{u} + \frac{m}{m+n}(-\vec{u} + \vec{v}) = \frac{(m+n)\vec{u} - m\vec{u} + m\vec{v}}{m+n}
>     $$
>     > [!SUCCESS] Section Formula
>     > $$
>     > \vec{AD} = \frac{n\vec{u} + m\vec{v}}{m+n}
>     > $$

### ➤ Problem 4: Centroid of a Triangle

**Given:** In $\triangle ABC$, D is the midpoint of BC, and point O (the centroid) divides the median AD in the ratio $AO:OD = 2:1$.
**Find:** The [[Vector sylybus|vector]] $\vec{AO}$.

> [!SOLUTION]
> 1.  From Problem 1, we know the median [[Vector sylybus|vector]] is $\vec{AD} = \frac{1}{2}(\vec{u} + \vec{v})$.
> 2.  Point O is $\frac{2}{2+1} = \frac{2}{3}$ of the way along the median $\vec{AD}$.
> 3.  Therefore:
>     $$
>     \vec{AO} = \frac{2}{3}\vec{AD} = \frac{2}{3} \left( \frac{1}{2}(\vec{u} + \vec{v}) \right)
>     $$
>     $$
>     \vec{AO} = \frac{1}{3}(\vec{u} + \vec{v})
>     $$

### ➤ Problem 5: [[Vector sylybus|Vector]] Between Internal Points

**Given:** In $\triangle ABC$, E is on BC such that $BE:EC = 1:2$, and F is on AC such that $AF:FC = 2:1$.
**Find:** The [[Vector sylybus|vector]] $\vec{EF}$.

> [!SOLUTION]
> 1.  Express $\vec{EF}$ using a path through a vertex, for instance, vertex C: $\vec{EF} = \vec{EC} + \vec{CF}$.
> 2.  Find $\vec{EC}$. Since $BE:EC = 1:2$, E is $\frac{2}{3}$ of the way from C to B.
>     $$
>     \vec{EC} = \frac{2}{3}\vec{BC} = \frac{2}{3}(-\vec{u} + \vec{v})
>     $$
> 3.  Find $\vec{CF}$. Since $AF:FC = 2:1$, F is $\frac{1}{3}$ of the way from C to A.
>     $$
>     \vec{CF} = \frac{1}{3}\vec{CA} = \frac{1}{3}(-\vec{AC}) = -\frac{1}{3}\vec{v}
>     $$
> 4.  Combine the vectors:
>     $$
>     \vec{EF} = \frac{2}{3}(-\vec{u} + \vec{v}) - \frac{1}{3}\vec{v} = -\frac{2}{3}\vec{u} + \frac{2}{3}\vec{v} - \frac{1}{3}\vec{v}
>     $$
>     $$
>     \vec{EF} = -\frac{2}{3}\vec{u} + \frac{1}{3}\vec{v}
>     $$

### ➤ Problem 6: Vectors in a Regular Hexagon

**Given:** A regular hexagon ABCDEF with $\vec{AB} = \vec{u}$ and $\vec{BC} = \vec{v}$.
**Find:** Other vectors in terms of $\vec{u}$ and $\vec{v}$.

> [!SOLUTION]
> By using the geometric properties of a regular hexagon:
> * $\vec{AC} = \vec{AB} + \vec{BC} = \vec{u} + \vec{v}$
> * $\vec{CD} = \vec{v} - \vec{u}$
> * $\vec{DE} = -\vec{AB} = -\vec{u}$
> * $\vec{EF} = -\vec{BC} = -\vec{v}$
> * $\vec{FA} = -\vec{CD} = \vec{u} - \vec{v}$
> * The long diagonal is
>   $$
>   \vec{AD} = \vec{AC} + \vec{CD} = (\vec{u} + \vec{v}) + (\vec{v} - \vec{u}) = 2\vec{v}
>   $$>)