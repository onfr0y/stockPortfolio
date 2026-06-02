---
title: Derivatives and Differentiation Rules
date: 2025-05-18
tags: [mathematics, calculus, derivatives, differentiation]
---

# Derivatives and Differentiation Rules

> [!abstract] Overview
> This module covers the fundamental mechanics of finding instantaneous rates of change. We define the derivative from first principles and establish core differentiation shortcuts, including the Power, Product, Quotient, and Chain Rules, alongside derivatives of transcendental functions and implicit differentiation.

---

## 1. Definition of the Derivative

The derivative of a function $f(x)$ at any point $x$ measures the instantaneous rate of change and is formally defined as the limit of secant slopes (first principles):

$$
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
$$

*For a step-by-step geometric walkthrough of this limit process, see: [[02 - Limits and Continuity|Limits and Continuity]].*

---

## 2. Basic Rules of Differentiation

Let $u$ and $v$ be differentiable functions of $x$, and let $c$ and $n$ be real constants.

> [!formula] Fundamental Rules
> * **Constant Rule:**
>   $$\frac{d}{dx}(c) = 0$$
> * **Power Rule:**
>   $$\frac{d}{dx}(x^n) = n x^{n-1}$$
> * **Sum/Difference Rule:**
>   $$\frac{d}{dx}(u \pm v) = u' \pm v'$$
> * **Product Rule:**
>   $$\frac{d}{dx}(u \cdot v) = u'v + uv'$$
> * **Quotient Rule:**
>   $$\frac{d}{dx}\left(\frac{u}{v}\right) = \frac{u'v - uv'}{v^2}$$

---

## 3. The Chain Rule

The Chain Rule is used to differentiate composite functions of the form $y = f(g(x))$.

> [!formula] Chain Rule
> If $y = f(g(x))$, then:
>
> $$
> \frac{dy}{dx} = f'(g(x)) \cdot g'(x)
> $$
>
> Alternatively, using differential Leibniz notation, let $u = g(x)$:
>
> $$
> \frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}
> $$

---

## 4. Derivatives of Transcendental Functions

These key derivatives form the standard building blocks for complex differentiation tasks.

> [!tip] Essential Derivative Sheet
> * **Trigonometric Functions:**
>   $$\frac{d}{dx}(\sin x) = \cos x \quad \frac{d}{dx}(\cos x) = -\sin x$$
> * **Exponential and Logarithmic Functions:**
>   $$\frac{d}{dx}(e^x) = e^x \quad \frac{d}{dx}(\ln x) = \frac{1}{x} \quad (\text{for } x > 0)$$
> * **Inverse Trigonometric Functions:**
>   $$\frac{d}{dx}(\arcsin x) = \frac{1}{\sqrt{1-x^2}} \quad \frac{d}{dx}(\arctan x) = \frac{1}{1+x^2}$$

---

## 5. Implicit Differentiation

When a relationship between $x$ and $y$ is defined implicitly by an equation (e.g., $x^2 + y^2 = 25$) rather than explicitly ($y = f(x)$), we use implicit differentiation.

> [!example] Methodical Procedure
> 1. **Differentiate:** Differentiate both sides of the equation with respect to $x$.
> 2. **Apply Chain Rule:** When differentiating terms involving $y$, apply the Chain Rule by appending a factor of $\frac{dy}{dx}$ (or $y'$).
> 3. **Isolate:** Group all terms containing $\frac{dy}{dx}$ on one side of the equation and solve for $\frac{dy}{dx}$.
