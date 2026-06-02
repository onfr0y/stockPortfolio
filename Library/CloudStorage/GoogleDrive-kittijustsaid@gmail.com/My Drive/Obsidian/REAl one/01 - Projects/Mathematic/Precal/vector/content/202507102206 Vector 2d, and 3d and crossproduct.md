---
date: 2025-07-10T22:06
tags:
  - math
  - linear-algebra
  - vectors
  - dot-prodcuts
---


# 🚀 [[Vector]] Concepts

This note summarizes fundamental concepts and operations related to vectors.

## Vectors in 2D & 3D

> [!ABSTRACT] What is a [[Vector]]?
> A [[Vector|vector]] represents magnitude (length) and direction. It's often visualized as an arrow from an initial point to a terminal point.

### 2D [[Vector]]:
> [!EXAMPLE] Defining a 2D [[Vector]]
> * **[[Vector]] from A to B:** $\vec{AB} = B - A$
> * **Example:** If $A=(2, 3)$ and $B=(5, 1)$
>   $\vec{AB} = (5-2, 1-3) = (3, -2)$

### Magnitude of a [[Vector]]:
> [!INFO] Calculating [[Vector]] Magnitude
> The magnitude (length) of a [[Vector|vector]] $\vec{v}$ is denoted $|\vec{v}|$ or $||\vec{v}||$.
> * **For a 2D [[Vector|vector]]** $\vec{v} = \begin{bmatrix} x \\ y \end{bmatrix}$:
>   $|\vec{v}| = \sqrt{x^2 + y^2}$
> * **For a 3D [[Vector|vector]]** $\vec{v} = \begin{bmatrix} x \\ y \\ z \end{bmatrix}$:
>   $|\vec{v}| = \sqrt{x^2 + y^2 + z^2}$

### Adding Vectors:
> [!TIP] [[Vector]] Addition
> * **Geometrically:** Use the tip-to-tail method.
> * **Algebraically:** Add corresponding components.
> * **Example:**
>   $\begin{bmatrix} 2 \\ 1 \end{bmatrix} + \begin{bmatrix} 1 \\ 2 \end{bmatrix} = \begin{bmatrix} 2+1 \\ 1+2 \end{bmatrix} = \begin{bmatrix} 3 \\ 3 \end{bmatrix}$

### Scaling Vectors (Scalar Multiplication):
> [!INFO] Scalar Multiplication
> Multiplying a [[Vector|vector]] by a scalar ($c$) changes its magnitude (and possibly direction).
> * **Formula:** $c \cdot \vec{v} = c \begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} cx \\ cy \end{bmatrix}$
> * **Example:**
>   $2 \cdot \begin{bmatrix} 2 \\ 1 \end{bmatrix} = \begin{bmatrix} 4 \\ 2 \end{bmatrix}$

---

## [[Vector]] Operations: Dot Product & Cross Product

### Dot Product (Scalar Product)

> [!INFO] The Dot Product
> The dot product of two vectors results in a **scalar** (a single number). It's also known as the Scalar Product.

> [!TIP] Dot Product Formulas
> * **Component Form:**
>   For $\vec{A} = \begin{bmatrix} A_x \\ A_y \\ A_z \end{bmatrix}$ and $\vec{B} = \begin{bmatrix} B_x \\ B_y \\ B_z \end{bmatrix}$
>   $\vec{A} \cdot \vec{B} = A_x B_x + A_y B_y + A_z B_z$
> * **Geometric Form:**
>   $\vec{A} \cdot \vec{B} = |\vec{A}| |\vec{B}| \cos \theta$
>   Where $\theta$ is the angle between $\vec{A}$ and $\vec{B}$.
>   This formula is useful for finding the angle: $\cos \theta = \frac{\vec{A} \cdot \vec{B}}{|\vec{A}| |\vec{B}|}$

> [!EXAMPLE] Dot Product Calculation (2D)
> Given: $\vec{v} = [2, 5]$ and $\vec{u} = [-3, 4]$
> $\vec{v} \cdot \vec{u} = (2)(-3) + (5)(4) = -6 + 20 = 14$
> *(Note: The original image had another calculation below this example, seemingly unrelated to the given vectors, so it's omitted for clarity.)*

### Cross Product ([[Vector]] Product)

> [!INFO] The Cross Product
> The cross product of two vectors results in a **[[Vector|vector]]** that is perpendicular to both original vectors. It is only defined for 3D vectors.

> [!TIP] Cross Product Formula (Determinant Form)
> For $\vec{A} = \begin{bmatrix} A_x \\ A_y \\ A_z \end{bmatrix}$ and $\vec{B} = \begin{bmatrix} B_x \\ B_y \\ B_z \end{bmatrix}$
> $$ \vec{A} \times \vec{B} = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ A_x & A_y & A_z \\ B_x & B_y & B_z \end{vmatrix} $$
> $$ = (A_y B_z - A_z B_y)\mathbf{i} - (A_x B_z - A_z B_x)\mathbf{j} + (A_x B_y - A_y B_x)\mathbf{k} $$

> [!ABSTRACT] Geometric Interpretation of Cross Product
> * The **magnitude** of the cross product is $|\vec{A} \times \vec{B}| = |\vec{A}| |\vec{B}| \sin \theta$.
> * The **direction** is given by the right-hand rule.
> * The magnitude also represents the **area of the parallelogram** formed by $\vec{A}$ and $\vec{B}$.
>   *(You can include a diagram here, e.g., ![[right_hand_rule_diagram.png]] or ![[parallelogram_area.png]])*

---