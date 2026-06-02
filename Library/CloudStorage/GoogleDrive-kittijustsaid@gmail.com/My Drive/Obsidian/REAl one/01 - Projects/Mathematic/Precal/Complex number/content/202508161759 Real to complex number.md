---
date: 2025-08-16T17:58
tags: []
---
# From Real to Complex Numbers

Complex numbers often arise when solving polynomial equations that do not have real solutions. A common example is a quadratic equation whose parabola does not intersect the x-axis.

![[Pasted image 20250816180110.png]]


---

## Quadratic with No Real Roots

> [!example] Example: $y = 2x^2 + 1$
> To find the roots (or x-intercepts), we set $y=0$:
> $$
> 2x^2 + 1 = 0
> $$
> Solving for $x$:
> $$
> 2x^2 = -1
> $$
> $$
> x^2 = -\frac{1}{2}
> $$
> In the real number system, this equation has no solution. However, in the complex number system, we can take the square root of a negative number.
> $$
> x = \pm\sqrt{-\frac{1}{2}} = \pm\sqrt{-1 \cdot \frac{1}{2}} = \pm i\sqrt{\frac{1}{2}} = \pm \frac{i}{\sqrt{2}}
> $$
> Rationalizing the denominator gives the two complex roots:
> $$
> x = \pm \frac{\sqrt{2}}{2}i
> $$

> [!info] The Discriminant
> For a quadratic equation $ax^2+bx+c=0$, the discriminant is $\Delta = b^2-4ac$.
> * If $\Delta > 0$, there are two distinct real roots.
> * If $\Delta = 0$, there is exactly one real root.
> * If $\Delta < 0$, there are two complex conjugate roots.
>
> For $2x^2+1=0$, we have $a=2, b=0, c=1$. The discriminant is:
> $$
> \Delta = 0^2 - 4(2)(1) = -8 < 0
> $$
> This confirms there are no real roots.

---

## Cubic with Complex Roots

> [!example] Example: $x^3 - 2x^2 + x - 2 = 0$
> We can solve this equation by factoring by grouping:
> $$
> (x^3 - 2x^2) + (x - 2) = 0
> $$
> $$
> x^2(x - 2) + 1(x - 2) = 0
> $$
> Factoring out the common term $(x-2)$:
> $$
> (x^2 + 1)(x - 2) = 0
> $$
> This gives two possible cases for the roots:
> 1.  $x - 2 = 0 \implies x = 2$ (a real root)
> 2.  $x^2 + 1 = 0 \implies x^2 = -1 \implies x = \pm i$ (two complex roots)
>
> The complete solution set is $\{2, i, -i\}$.

