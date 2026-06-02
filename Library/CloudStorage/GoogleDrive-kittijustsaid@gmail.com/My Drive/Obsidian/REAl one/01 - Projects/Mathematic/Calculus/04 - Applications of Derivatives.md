---
title: Applications of Derivatives
date: 2025-05-18
tags: [mathematics, calculus, derivatives, applications]
---

# Applications of Derivatives

> [!abstract] Overview
> This module explores how derivatives are applied practically. We discuss how to locate extreme values, analyse general function behaviour (intervals of increase/decrease, concavity, and points of inflection), and evaluate indeterminate limits using L'Hôpital's Rule.

---

## 1. Extreme Values of Functions

Derivatives allow us to locate absolute and local maximum and minimum values of functions, which is the mathematical foundation of optimisation.

> [!theorem] Extreme Value Theorem (EVT)
> If a function $f(x)$ is continuous on a closed interval $[a, b]$, then $f$ must attain an absolute maximum value $M$ and an absolute minimum value $m$ at least once within $[a, b]$.

### Critical Points

A point $c$ in the domain of a function $f$ is defined as a **critical point** if:

$$f'(c) = 0 \quad \text{or} \quad f'(c) \text{ is undefined}$$

---

## 2. The Mean Value Theorem

The Mean Value Theorem bridges the relationship between the average rate of change over an interval and the instantaneous rate of change at a specific point.

> [!theorem] Mean Value Theorem (MVT)
> If a function $f(x)$ is continuous on the closed interval $[a, b]$ and differentiable on the open interval $(a, b)$, then there exists at least one number $c$ in $(a, b)$ such that:
>
> $$
> f'(c) = \frac{f(b) - f(a)}{b - a}
> $$
>
> *Geometrically, this states that there is at least one point where the tangent line to the curve is parallel to the secant line passing through the endpoints $(a, f(a))$ and $(b, f(b))$.*

---

## 3. First and Second Derivative Tests

We use first and second derivatives to map the geometric shape and concavity of a function's graph.

> [!info] Monotonicity and Concavity Rules
> * **First Derivative Test:**
>   * $f'(x) > 0$ for all $x \in (a, b) \implies f$ is **strictly increasing** on $[a, b]$.
>   * $f'(x) < 0$ for all $x \in (a, b) \implies f$ is **strictly decreasing** on $[a, b]$.
> * **Second Derivative Test (Concavity):**
>   * $f''(x) > 0$ for all $x \in (a, b) \implies f$ is **concave up** on $(a, b)$.
>   * $f''(x) < 0$ for all $x \in (a, b) \implies f$ is **concave down** on $(a, b)$.
> * **Point of Inflection:** A point on the curve where the concavity changes sign (either from concave up to down or vice versa). At this point, $f''(c) = 0$ or is undefined.

---

## 4. Indeterminate Forms and L'Hôpital's Rule

L'Hôpital's Rule allows us to evaluate limits that result in indeterminate forms.

> [!tip] L'Hôpital's Rule
> Let $f$ and $g$ be differentiable functions. If $\lim_{x \to c} f(x) = \lim_{x \to c} g(x) = 0$, or if both limits approach $\pm\infty$, then:
>
> $$
> \lim_{x \to c} \frac{f(x)}{g(x)} = \lim_{x \to c} \frac{f'(x)}{g'(x)}
> $$
>
> provided that the [[202504231330 Limit|limit]] on the right exists (or is $\pm\infty$) and $g'(x) \neq 0$ on an open interval around $c$ (except possibly at $c$).
>
> *See also: [[lhopital-rule-summary|Carl's Research Summary on L'Hôpital's Rule]]*
