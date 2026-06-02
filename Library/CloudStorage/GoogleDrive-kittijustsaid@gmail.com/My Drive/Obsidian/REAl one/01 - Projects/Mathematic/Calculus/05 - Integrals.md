---
title: Integrals
date: 2025-05-18
tags: [mathematics, calculus, integrals]
---

# Integrals

> [!abstract] Overview
> This module introduces integration, starting with Riemann sums to approximate areas under curves using finite rectangular approximations (left, right, and midpoint rules), and concluding with the formal definition of the definite integral as a mathematical [[202504231330 Limit|limit]].

---

## 1. Estimating Areas with Finite Sums

The geometric area under a continuous curve can be approximated by partitioning the region into vertical rectangles.

> [!info] Rectangular Approximation Methods
> * **Left-Endpoint Sum (LRAM):** The height of each rectangle is determined by the function value at the left boundary of each sub-interval.
> * **Right-Endpoint Sum (RRAM):** The height of each rectangle is determined by the function value at the right boundary of each sub-interval.
> * **Midpoint Rule (MRAM):** The height of each rectangle is determined by the function value at the exact midpoint of each sub-interval.

---

## 2. Sigma Notation

Sigma notation provides a concise mathematical notation to represent long sums.

> [!definition] Sigma Notation
> Let $a_1, a_2, \dots, a_n$ be a sequence. The sum of these terms is represented as:
>
> $$
> \sum_{k=1}^{n} a_k = a_1 + a_2 + \dots + a_n
> $$
>
> Where:
> * $k$ is the index of summation.
> * $1$ is the lower [[202504231330 Limit|limit]] of summation.
> * $n$ is the upper [[202504231330 Limit|limit]] of summation.

### Fundamental Summation Rules

For any constants $c$ and positive integer $n$:

> [!formula] Summation Formulas
> * **Constant Summation:**
>   $$\sum_{k=1}^{n} c = n \cdot c$$
> * **Sum of First $n$ Integers:**
>   $$\sum_{k=1}^{n} k = \frac{n(n+1)}{2}$$
> * **Sum of First $n$ Squares:**
>   $$\sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}$$

---

## 3. The Definite Integral

The definite integral is defined rigorously as the mathematical [[202504231330 Limit|limit]] of Riemann sums as the width of the partition sub-intervals approaches zero (or as the number of rectangles approaches infinity).

> [!info] Riemann Sum and Definite Integral Definition
> Let $f(x)$ be defined on a closed interval $[a, b]$. The definite integral of $f(x)$ from $a$ to $b$ is:
>
> $$
> \lim_{n \to \infty} \sum_{k=1}^{n} f(c_k) \Delta x = \int_{a}^{b} f(x) \, dx
> $$
>
> where $\Delta x = \frac{b - a}{n}$ is the sub-interval width, and $c_k$ is any sample point in the $k$-th sub-interval.
