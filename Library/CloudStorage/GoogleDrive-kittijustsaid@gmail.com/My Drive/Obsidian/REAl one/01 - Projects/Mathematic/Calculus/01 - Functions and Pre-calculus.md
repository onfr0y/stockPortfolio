---
title: Functions and Pre-calculus
date: 2025-05-18
tags: [mathematics, calculus, functions, pre-calculus]
---

# Functions and Pre-calculus

> [!abstract] Overview
> This foundational module covers the essential algebraic and geometric properties of functions—specifically trigonometric, logarithmic, and exponential functions—as well as graph transformations that form the bedrock of Calculus.

---

## 🗺️ Visualizing Function Relationships

```mermaid
graph TD
    A["Pre-calculus Foundations"] --> B["Trigonometric Functions"]
    A --> C["Exponential & Logarithmic Functions"]
    B --> D["Graph Transformations"]
    C --> D
    D -->|Prerequisite| E["Calculus: Limits & Derivatives"]
```

---

## 1. Trigonometric Functions

Trigonometric functions model periodic behaviour in engineering and [[Physics]]. Understanding their domain, range, and symmetries is critical.

### Symmetries: Even and Odd Properties

> [!info] Even and Odd Trigonometric Identities
> * **Odd Functions:** Symmetric about the origin.
>   $$\sin(-\theta) = -\sin(\theta) \quad \csc(-\theta) = -\csc(\theta)$$
>   $$\tan(-\theta) = -\tan(\theta) \quad \cot(-\theta) = -\cot(\theta)$$
> * **Even Functions:** Symmetric about the y-axis.
>   $$\cos(-\theta) = \cos(\theta) \quad \sec(-\theta) = \sec(\theta)$$

### Graph Transformations

A general sinusoidal wave can be transformed using the following standard equation:

$$y = A \sin(\omega x + \phi) + B$$

> [!formula] Transformation Parameters
> * **Amplitude ($|A|$):** The peak deviation from the central axis.
> * **Period ($T$):** The horizontal distance required for one complete cycle:
>   $$T = \frac{2\pi}{\omega}$$
> * **Phase Shift ($-\frac{\phi}{\omega}$):** The horizontal shift of the wave.
> * **Vertical Shift ($B$):** The vertical displacement of the midline.

---

## 2. Exponential and Logarithm Functions

Logarithmic functions are the inverse operations of exponential functions. They are fundamental when analysing exponential growth, decay, and scaling.

> [!formula] Key Identities and Properties
> * **Inverse Relationship:**
>   $$y = \ln(x) \iff x = e^y$$
> * **Base Constant Identities:**
>   $$\ln(1) = 0 \quad \text{and} \quad \ln(e) = 1$$
> * **Domain and Range of $f(x) = \ln(x)$:**
>   * **Domain:** $(0, \infty)$ *(Input must be strictly positive)*
>   * **Range:** $(-\infty, \infty)$

> [!tip] Logarithmic Laws
> For any positive bases and arguments:
> * **Product Rule:** $\ln(ab) = \ln(a) + \ln(b)$
> * **Quotient Rule:** $\ln\left(\frac{a}{b}\right) = \ln(a) - \ln(b)$
> * **Power Rule:** $\ln(a^r) = r \ln(a)$

---

> [!tip] Next Study Step
> Once these foundational properties are clear, proceed to evaluate dynamic function behaviour in [[02 - Limits and Continuity]].
