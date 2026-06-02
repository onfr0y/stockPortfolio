---
date: 2025-07-11T14:57
tags: []
---
# [[Matrices]]: Transformations, Determinant, and Inverse

---

> [!INFO] What are Matrices?
> A matrix can be understood as a function that performs a linear transformation on a vector or a space.

> [!EXAMPLE] Example: Scaling Matrix
> Applying a scaling matrix to a basis vector.
>
> Let vector $B = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$ and matrix $A = \begin{bmatrix} 4 & 0 \\ 0 & 4 \end{bmatrix}$.
>
> The transformation is:
> $$
> \begin{bmatrix} 4 & 0 \\ 0 & 4 \end{bmatrix} \begin{pmatrix} 1 \\ 0 \end{pmatrix} = \begin{pmatrix} 4 \\ 0 \end{pmatrix}
> $$
> This transformation scales the vector by a factor of 4.

---

## The Determinant

> [!ABSTRACT] What is a Determinant?
> The determinant of a transformation matrix represents the factor by which the area (in 2D) or volume (in 3D) of a shape changes.
> - A determinant of 1 means the area is unchanged (e.g., a pure rotation).
> - A negative determinant (e.g., -2) means the area is scaled and the orientation of the space is flipped.

> [!EXAMPLE] Calculating a 2x2 Determinant
> Let matrix $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$.
> The determinant is calculated as $ad - bc$.
> $$
> det(A) = (1)(4) - (2)(3) = 4 - 6 = -2
> $$

> [!EXAMPLE] Determinant of a Rotation Matrix
> Let matrix $d = \begin{bmatrix} \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} \\ \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \end{bmatrix}$.
> $$
> det(d) = \left(\frac{1}{\sqrt{2}}\right)\left(\frac{1}{\sqrt{2}}\right) - \left(-\frac{1}{\sqrt{2}}\right)\left(\frac{1}{\sqrt{2}}\right) = \frac{1}{2} - \left(-\frac{1}{2}\right) = 1
> $$

---

## The Inverse

> [!TIP] The Inverse of a Matrix
> The inverse of a matrix, denoted $A^{-1}$, is a transformation that "undoes" the transformation of $A$. Applying $A$ and then $A^{-1}$ returns the original vector.
> Not all matrices have an inverse. A matrix is invertible only if its determinant is non-zero.

> [!SOLUTION] Finding the Inverse of a 2x2 Matrix
> Let's find the inverse for $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$.
>
> 1.  **Calculate the determinant.**
>     > As calculated before, $det(A) = -2$.
>
> 2.  **Find the adjugate matrix.**
>     > Swap the diagonal elements and negate the off-diagonal elements.
>     > For a matrix $\begin{bmatrix} a & b \\ c & d \end{bmatrix}$, the adjugate is $\begin{bmatrix} d & -b \\ -c & a \end{bmatrix}$.
>     >
>     > $$
>     > adj(A) = \begin{bmatrix} 4 & -2 \\ -3 & 1 \end{bmatrix}
>     > $$
>
> 3.  **Multiply the adjugate by $\frac{1}{det(A)}$**.
>     > The formula for the inverse is $A^{-1} = \frac{1}{det(A)} adj(A)$.
>     >
>     > $$
>     > A^{-1} = \frac{1}{-2} \begin{bmatrix} 4 & -2 \\ -3 & 1 \end{bmatrix} = \begin{bmatrix} -2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \end{bmatrix}
>     > $$

---

## Original Notes


![[Matrices-7.jpg]]
