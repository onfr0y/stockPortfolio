---
title: Limits and Continuity
date: 2025-05-18
tags: [mathematics, calculus, limits, continuity]
---

# Limits and Continuity

> [!abstract] Overview
> This module explores the behaviour of functions as they approach specific points or infinity. We introduce the precise mathematical definition of limits, establish conditions for continuity, and discuss horizontal and vertical asymptotes.

---

## 1. Rates of Change and Tangent Lines

Calculus provides the mathematical tools to understand how change in one quantity relates to another. These concepts build directly upon the [[01 - Functions and Pre-calculus|foundational properties of functions]].

> [!info] Average Rate of Change
> The average rate of change of $y = f(x)$ with respect to $x$ over the interval $[x_1, x_2]$ is the slope of the secant line:
>
> $$
> \frac{\Delta y}{\Delta x} = \frac{f(x_2) - f(x_1)}{x_2 - x_1}
> $$
>
> *As this interval shrinks ($x_2 \to x_1$), this secant slope converges to the instantaneous rate of change, leading directly to the [[03 - Derivatives and Differentiation Rules|Definition of the Derivative]].*

---

## 2. Precise Definition of a [[202504231330 Limit|Limit]]

The intuitive concept of a [[202504231330 Limit|limit]] is made mathematically rigorous by the Cauchy $(\epsilon, \delta)$ definition.

> [!definition] [[202504231330 Limit|Limit]] of a Function
> Let $f(x)$ be defined on an open interval about $c$, except possibly at $c$ itself. We say that:
>
> $$
> \lim_{x \to c} f(x) = L
> $$
>
> if for every number $\epsilon > 0$, there exists a corresponding number $\delta > 0$ such that:
>
> $$
> 0 < |x - c| < \delta \implies |f(x) - L| < \epsilon
> $$

---

## 3. Continuity

A function is continuous if its graph has no abrupt jumps, breaks, or holes.

> [!tip] The Three-Part Test for Continuity
> A function $f(x)$ is continuous at a point $x = c$ if and only if it satisfies all three of the following conditions:
>
> 1. **Existence of Value:** $f(c)$ is defined ($c$ lies within the domain of $f$).
> 2. **Existence of Limit:** $\lim_{x \to c} f(x)$ exists.
> 3. **Equivalence:** The limit equals the function value:
>    $$\lim_{x \to c} f(x) = f(c)$$

### The Intermediate Value Theorem (IVT)

The IVT is a crucial theorem that relies directly on the continuity of a function.

> [!theorem] Intermediate Value Theorem
> If $f$ is a continuous function on the closed interval $[a, b]$, and $k$ is any number strictly between $f(a)$ and $f(b)$, then there exists at least one value $c$ in the open interval $(a, b)$ such that:
>
> $$
> f(c) = k
> $$

---

## 4. Limits Involving Infinity

Limits at infinity help describe the long-term behaviour of functions and define geometric asymptotes.

> [!info] Asymptotes
> * **Horizontal Asymptote:** The line $y = L$ is a horizontal asymptote if either:
>   $$\lim_{x \to \infty} f(x) = L \quad \text{or} \quad \lim_{x \to -\infty} f(x) = L$$
> * **Vertical Asymptote:** The line $x = c$ is a vertical asymptote if the function grows without bound as it approaches $c$:
>   $$\lim_{x \to c^+} f(x) = \pm\infty \quad \text{or} \quad \lim_{x \to c^-} f(x) = \pm\infty$$
