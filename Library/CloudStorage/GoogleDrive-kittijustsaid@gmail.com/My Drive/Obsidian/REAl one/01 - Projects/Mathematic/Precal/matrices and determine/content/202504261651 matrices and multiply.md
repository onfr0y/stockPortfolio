---
date: 2025-04-26T16:51
tags: []
---
---
tags: math, linear-algebra, matrices, gaussian-elimination, matrix-multiplication
date: 2025-04-28
---

# 🧮 [[Matrices]]: The Grid Powerhouse of Math! 🚀

[[Matrices]] aren't just grids of numbers; they're powerful tools for solving systems of equations, representing transformations, and so much more!

## Anatomy of a Matrix: Rows & Columns 🧬

> [!INFO] Matrix Definition
> A matrix is a rectangular array of numbers, symbols, or expressions, arranged in **rows** (horizontal) and **columns** (vertical).

We denote a matrix $A$ with $m$ rows and $n$ columns ($m \times n$) like this:
$$
A = \begin{bmatrix}
a_{11} & a_{12} & \cdots & a_{1n} \\
a_{21} & a_{22} & \cdots & a_{2n} \\
\vdots & \vdots & \ddots & \vdots \\
a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}
$$

* $a_{ij}$ represents the element in the $i$-th row and $j$-th column.

**Example: A Simple 2x2 Matrix**
This matrix has 2 rows and 2 columns:
$$
\begin{bmatrix}
3 & 2 \\
4 & 5
\end{bmatrix}
$$
Here, $a_{11}=3$, $a_{12}=2$, $a_{21}=4$, and $a_{22}=5$.

---

## Solving Systems: Gaussian Elimination (Row Reduction) 🛠️

Got a system of linear equations? Matrices can help! We use Gaussian Elimination to simplify the system's augmented matrix into an easier-to-solve form (usually upper triangular or row-echelon form).

**Example System:**
$$
\begin{cases}
3x - y = 3 \\
2x - y = 6
\end{cases}
$$

**Augmented Matrix Form:**
Combine the coefficients and the constants:
$$
\left[ \begin{array}{cc|c}
3 & -1 & 3 \\
2 & -1 & 6
\end{array} \right]
$$

**The Goal:** Use **elementary row operations** to get zeros below the main diagonal.
1.  **Swap rows.**
2.  **Multiply a row by a non-zero scalar.**
3.  **Add a multiple of one row to another row.**

**Example Step:** To eliminate the $2$ in the $a_{21}$ position:
* Operation: $R_2 \leftarrow R_2 - \frac{2}{3}R_1$ (Replace Row 2 with Row 2 minus 2/3 times Row 1)
* New Row 2: $[2 - \frac{2}{3}(3) \quad -1 - \frac{2}{3}(-1) \quad | \quad 6 - \frac{2}{3}(3)] = [0 \quad -\frac{1}{3} \quad | \quad 4]$
* Resulting Matrix:
    $$
    \left[ \begin{array}{cc|c}
    3 & -1 & 3 \\
    0 & -1/3 & 4
    \end{array} \right]
    $$
* ...continue until the matrix is in upper triangular form, then use back-substitution to find $x$ and $y$.

---

## Matrix Multiplication: Combining Grids 🤝

Multiplying [[Matrices]] isn't element-by-element! It's a row-by-column operation.

> [!WARNING] Compatibility Check!
> To multiply $A \times B$, the number of **columns** in $A$ must equal the number of **rows** in $B$. If $A$ is $m \times n$ and $B$ is $n \times p$, the result $AB$ will be $m \times p$.

**The Process:** The element in the $i$-th row and $j$-th column of the product $AB$, denoted $(AB)_{ij}$, is found by taking the **dot product** of the $i$-th row of $A$ and the $j$-th column of $B$.

**General Formula:**
$$ (AB)_{ij} = \sum_{k=1}^{n} a_{ik} b_{kj} $$
*(Sum the products of corresponding elements from row $i$ of A and column $j$ of B)*

**Example 1: 2x2 Multiplication**
Given:
$$
A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}, \quad
B = \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix}
$$
Calculate $AB$:
$$
AB = \begin{bmatrix}
(\text{Row 1 of A}) \cdot (\text{Col 1 of B}) & (\text{Row 1 of A}) \cdot (\text{Col 2 of B}) \\
(\text{Row 2 of A}) \cdot (\text{Col 1 of B}) & (\text{Row 2 of A}) \cdot (\text{Col 2 of B})
\end{bmatrix}
$$
$$
AB = \begin{bmatrix}
(1)(5) + (2)(7) & (1)(6) + (2)(8) \\
(3)(5) + (4)(7) & (3)(6) + (4)(8)
\end{bmatrix}
= \begin{bmatrix}
5 + 14 & 6 + 16 \\
15 + 28 & 18 + 32
\end{bmatrix}
= \begin{bmatrix}
19 & 22 \\
43 & 50
\end{bmatrix}
$$

**Example 2: Non-Square Multiplication (2x3 times 3x2)**
Given:
$$
A = \begin{bmatrix}
1 & 2 & 3 \\
4 & 0 & 5
\end{bmatrix}, \quad
B = \begin{bmatrix}
5 & -1 \\
7 & 2 \\
3 & 9
\end{bmatrix}
$$
Calculate $AB$ (Result will be 2x2):
$$
AB = \begin{bmatrix}
1(5) + 2(7) + 3(3) & 1(-1) + 2(2) + 3(9) \\
4(5) + 0(7) + 5(3) & 4(-1) + 0(2) + 5(9)
\end{bmatrix}
$$
$$
AB = \begin{bmatrix}
5 + 14 + 9 & -1 + 4 + 27 \\
20 + 0 + 15 & -4 + 0 + 45
\end{bmatrix}
= \begin{bmatrix}
28 & 30 \\
35 & 41
\end{bmatrix}
$$

## Applications: Word Problem Example 🛒💰

[[Matrices]] can organize real-world data.

**Scenario:** A store tracks sales ($X$) for 3 goods over 2 periods (columns) and knows the price ($G$) of each good.

* **Sales Matrix ($3 \times 2$):** Goods in rows, periods in columns.
    $$
    X = \begin{bmatrix}
    1 & 10 \\
    30 & 24 \\
    14 & 20
    \end{bmatrix}
    $$
    *(Note: Removed the text labels inside the matrix definition as they are typically not part of the matrix itself, but defined outside or by context.)*
* **Price [[Vector]] ($3 \times 1$):** Price per good.
    $$
    G = \begin{bmatrix}
    300 \\
    10 \\
    30
    \end{bmatrix}
    $$
    *(Note: Removed the text labels inside the matrix definition.)*

> [!NOTE] Calculation Issue
> The provided example tries to calculate $E = X \cdot G$. However, a $3 \times 2$ matrix cannot be multiplied by a $3 \times 1$ matrix (columns of $X \neq$ rows of $G$).
>
> To calculate total revenue **per period**, you would need to multiply a $1 \times 3$ price row [[Vector|vector]] by the $3 \times 2$ sales matrix. For example, let $G_{row} = \begin{bmatrix} 300 & 10 & 30 \end{bmatrix}$. Then $G_{row} \cdot X$ would give a $1 \times 2$ matrix representing total revenue for Period 1 and Period 2.
>
> If you wanted total revenue **per good** across both periods, you'd need to sum the sales for each good first, or structure the problem differently. This highlights the importance of matrix dimensions!

## Quick Summary Table 📌

| Concept               | Explanation / Formula                                                       |
| :-------------------- | :-------------------------------------------------------------------------- |
| **Matrix Notation**   | $A_{m \times n}$, elements $a_{ij}$                                         |
| **Gaussian Elim.**    | Use row operations to reach upper triangular / row-echelon form.            |
| **Matrix Multiply**   | $(AB)_{ij} = \sum_{k=1}^{n} a_{ik} b_{kj}$. Requires compatible dimensions. |
| **Application Ideas** | Solving linear systems, representing data, transformations, networks.       |

---
[[Matrices]] are fundamental in many fields, from computer graphics to quantum mechanics!