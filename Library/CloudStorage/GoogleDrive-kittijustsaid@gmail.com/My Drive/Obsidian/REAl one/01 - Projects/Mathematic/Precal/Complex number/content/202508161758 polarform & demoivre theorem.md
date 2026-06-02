---
date: 2025-08-16T17:58
tags: []
---
# Polar Form & De Moivre's Theorem

This note covers the representation of complex numbers in polar coordinates and the powerful theorems that simplify multiplication, division, powers, and roots.

![[Pasted image 20250816180147.png]]


> [!info] Polar Form of a Complex Number
> A complex number $z = a+bi$ can be written in polar form as:
> $$
> z = r(\cos\theta + i\sin\theta)
> $$
> Where:
> * **Modulus ($r$)**: The distance from the origin to the point $(a,b)$. $r = |z| = \sqrt{a^2+b^2}$.
> * **Argument ($\theta$)**: The angle from the positive real axis to the [[Vector|vector]] representing $z$. $\tan\theta = \frac{b}{a}$.

---

## Theorems for Polar Form

> [!abstract] De Moivre's Theorem
> For any real number $\theta$ and integer $n$:
> $$
> [r(\cos\theta + i\sin\theta)]^n = r^n[\cos(n\theta) + i\sin(n\theta)]
> $$
> This is fundamental for finding powers and roots of complex numbers.

> [!tip] Operations in Polar Form
> Let $z_1 = r_1(\cos\theta_1 + i\sin\theta_1)$ and $z_2 = r_2(\cos\theta_2 + i\sin\theta_2)$.
> 
> * **Multiplication**: Multiply the moduli and add the arguments.
>   $$
>   z_1 z_2 = r_1 r_2[\cos(\theta_1+\theta_2) + i\sin(\theta_1+\theta_2)]
>   $$
> * **Division**: Divide the moduli and subtract the arguments.
>   $$
>   \frac{z_1}{z_2} = \frac{r_1}{r_2}[\cos(\theta_1-\theta_2)+i\sin(\theta_1-\theta_2)]
>   $$
> * **Roots (n-th root)**: The $n$ distinct roots of $z$ are given by:
>   $$
>   z_k^{1/n} = r^{1/n}\left[\cos\left(\frac{\theta+2k\pi}{n}\right) + i\sin\left(\frac{\theta+2k\pi}{n}\right)\right]
>   $$
>   for $k = 0, 1, 2, ..., n-1$.

---

## Practice Problems

> [!example] Worked Examples
>
> 1.  **Find the polar form of $z = 1 - i\sqrt{3}$**
>     > [!solution]
>     > * **Modulus**: $r = \sqrt{1^2 + (-\sqrt{3})^2} = \sqrt{1+3} = \sqrt{4} = 2$.
>     > * **Argument**: $\tan\theta = \frac{-\sqrt{3}}{1} = -\sqrt{3}$. Since the point $(1, -\sqrt{3})$ is in the 4th quadrant, $\theta = 300^\circ$ or $\frac{5\pi}{3}$.
>     > * **Polar Form**: $z = 2(\cos(300^\circ) + i\sin(300^\circ))$.
>
> 2.  **Calculate $(\frac{\sqrt{3}}{2} + \frac{1}{2}i)^6$**
>     > [!solution]
>     > First, convert to polar form.
>     > * $r=1$, $\theta=30^\circ$. So, $z = \cos(30^\circ)+i\sin(30^\circ)$.
>     > Now, apply De Moivre's Theorem:
>     > $$
>     > z^6 = 1^6[\cos(6 \cdot 30^\circ) + i\sin(6 \cdot 30^\circ)] = \cos(180^\circ) + i\sin(180^\circ) = -1
>     > $$
>
> 3.  **Find the cube roots of $z=i$**
>     > [!solution]
>     > First, write $i$ in polar form: $r=1$, $\theta = 90^\circ$. So $i = \cos(90^\circ)+i\sin(90^\circ)$.
>     > Use the root formula with $n=3$, $k=0,1,2$:
>     > $$
>     > z_k = 1^{1/3}\left[\cos\left(\frac{90^\circ+k \cdot 360^\circ}{3}\right) + i\sin\left(\frac{90^\circ+k \cdot 360^\circ}{3}\right)\right]
>     > $$
>     > * **k=0**: $z_0 = \cos(30^\circ)+i\sin(30^\circ) = \frac{\sqrt{3}}{2} + \frac{1}{2}i$
>     > * **k=1**: $z_1 = \cos(150^\circ)+i\sin(150^\circ) = -\frac{\sqrt{3}}{2} + \frac{1}{2}i$
>     > * **k=2**: $z_2 = \cos(270^\circ)+i\sin(270^\circ) = -i$

