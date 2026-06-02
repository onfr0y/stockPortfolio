---
tags: math, linear-algebra, matrices, determinants, gaussian-jordan, systems-of-equations
date: 2025-04-28
---
---
tags: math, linear-algebra, matrices, gaussian-elimination, matrix-multiplication
date: 2025-04-28
---

# 📐 Unlocking [[Matrices]]: Determinants & Gaussian-Jordan Wizardry ✨

Let's dive into two powerful techniques for working with square [[Matrices|matrices]]: finding the determinant and solving systems using Gaussian-Jordan elimination.

## Determinants: A Matrix's Special Number 🔢

> [!INFO] What's a Determinant?
> The determinant is a unique scalar value calculated from a **square matrix**. It tells us important things about the matrix, like whether it's invertible or the scaling factor of a linear transformation. We denote it as $\det(A)$ or $|A|$.

### 💥 2x2 Determinant: The Quick Cross-Multiply

For a 2x2 matrix:
$$
A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}
$$
The determinant is calculated as:
$$ \det(A) = \begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc $$
*(Main diagonal product minus the off-diagonal product)*

**Example:**
$$
\begin{vmatrix} -4 & -3 \\ 6 & 7 \end{vmatrix} = (-4)(7) - (-3)(6) = -28 - (-18) = -28 + 18 = \boxed{-10}
$$

### 💥 3x3 Determinant: Sarrus' Rule (The Diagonal Dance)

For a 3x3 matrix:
$$
A = \begin{bmatrix} a & b & c \\ d & e & f \\ g & h & i \end{bmatrix}
$$
We can use Sarrus' Rule (visualized by repeating the first two columns):
![[Determinant_Sarrus_Rule.png]]
*(Diagram shows repeating columns 1 & 2 to the right of the matrix)*

$$
\det(A) = (aei + bfg + cdh) - (gec + hfa + idb)
$$
*(Sum of products of forward diagonals minus sum of products of backward diagonals)*

**Example:**
Given matrix $A$:
$$
A = \begin{bmatrix} 2 & 0 & 5 \\ 1 & 3 & 0 \\ 4 & -1 & 7 \end{bmatrix}
$$
To apply Sarrus' Rule, imagine repeating columns:
$$
\begin{array}{|ccc|cc}
2 & 0 & 5 & 2 & 0 \\
1 & 3 & 0 & 1 & 3 \\
4 & -1 & 7 & 4 & -1
\end{array}
$$
* **Sum of Forward Diagonals (top-left to bottom-right):**
    * $(2)(3)(7) = 42$
    * $(0)(0)(4) = 0$
    * $(5)(1)(-1) = -5$
    * Sum = $42 + 0 - 5 = 37$

* **Sum of Backward Diagonals (top-right to bottom-left):**
    * $(5)(3)(4) = 60$
    * $(2)(0)(-1) = 0$
    * $(0)(1)(7) = 0$
    * Sum = $60 + 0 + 0 = 60$

* **Determinant:**
    $\det(A) = (\text{Sum of Forward Diagonals}) - (\text{Sum of Backward Diagonals})$
    $\det(A) = 37 - 60 = \boxed{-23}$

---

## Gaussian-Jordan Elimination: Solving Systems Like a Pro 🧑‍💻

This is a powerful method to solve systems of linear equations by transforming the augmented matrix into **Reduced Row Echelon Form (RREF)**, where the solution is directly visible.

**Goal:** Transform the coefficient part of the matrix into the **identity matrix**.

**Example System:**
$$
\begin{cases}
3x + 4y = 8 \\
6x + 7y = 16
\end{cases}
$$

**Augmented Matrix:**
$$
\left[ \begin{array}{cc|c}
3 & 4 & 8 \\
6 & 7 & 16
\end{array} \right]
$$

**Standard Gaussian-Jordan Steps:**

1.  **Initial Matrix:**
    $$ \left[ \begin{array}{cc|c} 3 & 4 & 8 \\ 6 & 7 & 16 \end{array} \right] $$
2.  **$R_1 \leftarrow \frac{1}{3}R_1$** (Make the leading entry in Row 1 a 1)
    $$ \left[ \begin{array}{cc|c} 1 & 4/3 & 8/3 \\ 6 & 7 & 16 \end{array} \right] $$
3.  **$R_2 \leftarrow R_2 - 6R_1$** (Make the entry below the leading 1 in Row 1 a 0)
    $$ \left[ \begin{array}{cc|c} 1 & 4/3 & 8/3 \\ 0 & 7 - 6(4/3) & 16 - 6(8/3) \end{array} \right] = \left[ \begin{array}{cc|c} 1 & 4/3 & 8/3 \\ 0 & 7 - 8 & 16 - 16 \end{array} \right] = \left[ \begin{array}{cc|c} 1 & 4/3 & 8/3 \\ 0 & -1 & 0 \end{array} \right] $$
4.  **$R_2 \leftarrow -1 R_2$** (Make the leading entry in Row 2 a 1)
    $$ \left[ \begin{array}{cc|c} 1 & 4/3 & 8/3 \\ 0 & 1 & 0 \end{array} \right] $$
5.  **$R_1 \leftarrow R_1 - \frac{4}{3}R_2$** (Make the entry above the leading 1 in Row 2 a 0)
    $$ \left[ \begin{array}{cc|c} 1 - \frac{4}{3}(0) & 4/3 - \frac{4}{3}(1) & 8/3 - \frac{4}{3}(0) \\ 0 & 1 & 0 \end{array} \right] = \left[ \begin{array}{cc|c} 1 & 0 & 8/3 \\ 0 & 1 & 0 \end{array} \right] $$
6.  **Solution:** The matrix is in RREF. This translates back to $x = 8/3$ and $y = 0$.

---

## Quick Summary Table 📌

| Concept              | Explanation / Formula                                                         |
| :------------------- | :---------------------------------------------------------------------------- |
| **Determinant** | $\det(A)$ or $|A|$. For $2 \times 2$: $ad-bc$.                               |
| **Gaussian Elim.** | Use row operations to reach upper triangular / row-echelon form.              |
| **Matrix Multiply** | $(AB)_{ij} = \sum_{k=1}^{n} a_{ik} b_{kj}$. Requires compatible dimensions. |
| **Application Ideas** | Solving linear systems, representing data, transformations, networks.         |

---
Mastering determinants and Gaussian-Jordan elimination unlocks deeper understanding and problem-solving capabilities in linear algebra!