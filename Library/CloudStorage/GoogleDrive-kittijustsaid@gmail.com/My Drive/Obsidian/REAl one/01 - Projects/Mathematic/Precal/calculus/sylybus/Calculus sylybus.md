---
date: 2025-04-22
tags: [calculus, differentiation, engineering, mathematics]
---

# Calculus - Differentiation Syllabus

---

## 🤔 What is Differentiation?

> [!abstract] Definition: Differentiation
> **Differentiation** is a fundamental concept in calculus used to find the **instantaneous rate of change** of a function. Geometrically, it determines the **slope** of the tangent line to the curve of the function at a specific point.
>
> * **Linear Functions:** For a straight line $y = mx + b$, the slope $m$ is constant everywhere. The derivative is simply $m$.
> * **Non-Linear Functions:** For curves, the slope changes from point to point. Differentiation gives us a new function, the **derivative** (denoted $\frac{dy}{dx}$ or $f'(x)$), which evaluates the slope at any given value of $x$.

---

## 🔬 Example: Differentiation from First Principles ([[202504231330 Limit|Limit]] Definition)

> [!example] Finding the Derivative of $y = f(x) = x^2`
> Let's find the derivative using the definition of the derivative.
>
> 1. **Choose Two Points:** Select a point $(x, f(x))$ and a nearby point $(x+h, f(x+h))$ on the curve:
>    $$(x, x^2) \quad \text{and} \quad (x+h, (x+h)^2)$$
> 2. **Calculate the Slope of the Secant Line:** Find the slope (rise over run) between these two points to approximate the tangent slope:
>
>    $$
>    \begin{aligned}
>    \text{Slope}_{\text{secant}} = \frac{\Delta y}{\Delta x} &= \frac{f(x+h) - f(x)}{(x+h) - x} \\
>    &= \frac{(x+h)^2 - x^2}{h} \\
>    &= \frac{(x^2 + 2xh + h^2) - x^2}{h} \\
>    &= \frac{2xh + h^2}{h} \\
>    &= \frac{h(2x+h)}{h} \\
>    &= 2x + h \quad (\text{assuming } h \neq 0)
>    \end{aligned}
>    $$
>
> 3. **Take the [[202504231330 Limit|Limit]] as $h \to 0$:** To find the slope of the tangent line at point $x$, let the distance $h$ between the points shrink to zero:
>
>    $$
>    \frac{dy}{dx} = f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} = \lim_{h \to 0} (2x + h) = 2x
>    $$

> [!success] Derivative of $y = x^2$
> The derivative is:
> $$\frac{dy}{dx} = 2x$$
> This function tells us the slope of $y=x^2$ at any point $x$.
> * **Example Calculation:** At $x = -4$, the slope is $\frac{dy}{dx} = 2(-4) = -8$.

---

## 📜 Basic Differentiation Rules (Principles)

> [!info] Core Principles
> These rules simplify the process of finding derivatives:
>
> * **Constant Rule:**
>   If $y = c$ (a constant), then:
>   $$\frac{dy}{dx} = 0$$
>   * **Example:** If $y = 4$, then $\frac{dy}{dx} = 0$
>
> * **Power Rule:**
>   If $y = x^n$, then:
>   $$\frac{dy}{dx} = nx^{n-1}$$
>   * **Example:** If $y = x^5$, then $\frac{dy}{dx} = 5x^4$
>
> * **Constant Multiple Rule:**
>   If $y = c \cdot u(x)$ (where $c$ is a constant), then:
>   $$\frac{dy}{dx} = c \cdot \frac{du}{dx}$$
>   * **Example:** If $y = 2x^5$, then $\frac{dy}{dx} = 2 \cdot (5x^4) = 10x^4$
>
> * **Sum/Difference Rule:**
>   If $y = u(x) \pm v(x)$, then:
>   $$\frac{dy}{dx} = \frac{du}{dx} \pm \frac{dv}{dx}$$
>   * **Example:** If $y = 2x^5 + 3x$, then $\frac{dy}{dx} = 10x^4 + 3$

---

## ✨ Product Rule: Differentiating $u(x)v(x)$

> [!tip] Application
> Used for functions that are the product of two other functions.
>
> > [!formula] Product Rule
> > If $y = u(x) \cdot v(x)$, then:
> > $$
> > \frac{d}{dx}(uv) = \frac{du}{dx}v + u\frac{dv}{dx}
> > $$
> > Using prime notation:
> > $$
> > (uv)' = u'v + uv'
> > $$
>
> > [!example] Applying the Product Rule
> > Find the derivative of $y = (2x)(x^2+1)$.
> > Let $u = 2x \implies u' = 2$
> > Let $v = x^2+1 \implies v' = 2x$
> >
> > Using the Product Rule:
> > $$
> > \begin{aligned}
> > \frac{dy}{dx} &= u'v + uv' \\
> > &= (2)(x^2+1) + (2x)(2x) \\
> > &= 2x^2 + 2 + 4x^2 \\
> > &= 6x^2 + 2
> > \end{aligned}
> > $$
> > * **Alternative (Expand First):**
> >   $$y = 2x^3 + 2x \implies \frac{dy}{dx} = 6x^2 + 2$$

---

## ➗ Quotient Rule: Differentiating $u(x)/v(x)$

> [!tip] Application
> Used for functions that are the ratio (quotient) of two other functions.
>
> > [!formula] Quotient Rule
> > If $y = \frac{u(x)}{v(x)}$, then:
> > $$
> > \frac{d}{dx}\left(\frac{u}{v}\right) = \frac{v\frac{du}{dx} - u\frac{dv}{dx}}{v^2}
> > $$
> > Using prime notation:
> > $$
> > \left(\frac{u}{v}\right)' = \frac{vu' - uv'}{v^2}
> > $$
> > * **Mnemonic:** *"Low D-High minus High D-Low, Square the Bottom and Away We Go!"*
>
> > [!example] Applying the Quotient Rule
> > Find the derivative of $y = \frac{x^2}{2x}$.
> > Let $u = x^2 \implies u' = 2x$
> > Let $v = 2x \implies v' = 2$
> >
> > $$
> > \begin{aligned}
> > \frac{dy}{dx} &= \frac{vu' - uv'}{v^2} \\
> > &= \frac{(2x)(2x) - (x^2)(2)}{(2x)^2} \\
> > &= \frac{4x^2 - 2x^2}{4x^2} \\
> > &= \frac{2x^2}{4x^2} \\
> > &= \frac{1}{2} \quad (\text{for } x \neq 0)
> > \end{aligned}
> > $$
> > *(Matches derivative of simplified $y = \frac{x}{2} \implies \frac{dy}{dx} = \frac{1}{2}$)*

---

## 🔗 Chain Rule: Differentiating Composite Functions $f(g(x))$

> [!tip] Application
> Used for functions nested inside other functions (function composition).
>
> > [!formula] Chain Rule
> > If $y = f(u)$ and $u = g(x)$ (i.e., $y = f(g(x))$), then:
> > $$
> > \frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}
> > $$
> > Using prime notation:
> > $$
> > [f(g(x))]' = f'(g(x)) \cdot g'(x)
> > $$
> > * **Mnemonic:** *Derivative of the outer function (evaluated at the inner function), times the derivative of the inner function.*
>
> > [!example] Applying the Chain Rule
> > Find the derivative of $y = (x^2+1)^5$.
> > Let the outer function be $f(u) = u^5$ and the inner function be $g(x) = x^2+1$.
> >
> > **Direct Application:**
> > * Outer derivative: $f'(u) = 5u^4 \implies f'(g(x)) = 5(x^2+1)^4$
> > * Inner derivative: $g'(x) = 2x$
> >
> > $$
> > \begin{aligned}
> > \frac{dy}{dx} &= f'(g(x)) \cdot g'(x) \\
> > &= 5(x^2+1)^4 \cdot (2x) \\
> > &= 10x(x^2+1)^4
> > \end{aligned}
> > $$
> > **Alternative (Substitution):**
> > Let $u = x^2+1 \implies \frac{du}{dx} = 2x$.
> > Then $y = u^5 \implies \frac{dy}{du} = 5u^4$.
> > $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} = (5u^4) \cdot (2x) = 10x(x^2+1)^4$$

---

## 📝 Formulas Summary

> [!summary] Key Differentiation Formulas
> * **Power Rule:** $(x^n)' = nx^{n-1}$
> * **Product Rule:** $(uv)' = u'v + uv'$
> * **Quotient Rule:** $\left(\frac{u}{v}\right)' = \frac{vu' - uv'}{v^2}$
> * **Chain Rule:** $[f(g(x))]' = f'(g(x)) \cdot g'(x)$

---

## 💡 Applications & Related Concepts

Differentiation is crucial for:
* Finding rates of change (velocity, acceleration).
* Optimisation problems (finding minimum or maximum values).
* Understanding function behaviour (increasing/decreasing intervals, concavity).
* Approximating functions (tangent line approximations).
* Algorithms in various fields:
  * [[202503301100 Mathematic for Machine learning|Mathematics for Machine Learning]] (e.g., Gradient Descent relies heavily on derivatives)
  * [[Computer Science]] (e.g., numerical methods for solving differential equations, simulations in engineering/science)
