---
date: 2025-08-16T18:00
tags: []
---
# Complex Number Operations

## Definitions

> [!info] Imaginary Unit and Numbers
> * **Imaginary Unit ($i$)**: The fundamental imaginary unit is defined as $i = \sqrt{-1}$. This implies $i^2 = -1$.
> * **Imaginary Number**: Any number of the form $bi$, where $b$ is a non-zero real number.
> * **Complex Number ($z$)**: A number of the form $z = a+bi$, where $a$ and $b$ are real numbers.
>     * $a = \text{Re}(z)$ is the **real part**.
>     * $b = \text{Im}(z)$ is the **imaginary part**.

---

## Basic Operations

> [!tip] Arithmetic with Complex Numbers
> Let $z_1 = a+bi$ and $z_2 = c+di$.
> 
> * **Addition / Subtraction**
>   Combine the real and imaginary parts separately.
>   $$
>   z_1 \pm z_2 = (a \pm c) + (b \pm d)i
>   $$
>   *Example*: $(1+2i) + (2+3i) = (1+2) + (2+3)i = 3+5i$
> 
> * **Multiplication**
>   Use the distributive property (like FOIL) and substitute $i^2 = -1$.
>   $$
>   z_1 z_2 = (a+bi)(c+di) = ac + adi + bci + bdi^2 = (ac-bd) + (ad+bc)i
>   $$
>   *Example*: $(1-3i)(2+4i) = 2+4i-6i-12i^2 = 2-2i+12 = 14-2i$
> 
> * **Inverse**
>   The inverse of $z$ is $z^{-1} = \frac{1}{z}$. To simplify, multiply by the conjugate.
>   $$
>   z^{-1} = \frac{1}{a+bi} = \frac{1}{(a+bi)} \cdot \frac{(a-bi)}{(a-bi)} = \frac{a-bi}{a^2+b^2}
>   $$
>   *Example*: For $z=i$, $z^{-1} = \frac{1}{i} = \frac{-i}{-i^2} = -i$.
> 
> * **Division**
>   Multiply the numerator and denominator by the conjugate of the denominator.
>   $$
>   \frac{z_1}{z_2} = \frac{a+bi}{c+di} = \frac{(a+bi)(c-di)}{(c+di)(c-di)} = \frac{(ac+bd) + (bc-ad)i}{c^2+d^2}
>   $$
>   *Example*: $\frac{2+3i}{3+5i} = \frac{(2+3i)(3-5i)}{(3+5i)(3-5i)} = \frac{6-10i+9i-15i^2}{9+25} = \frac{21-i}{34}$

---

## Practice Problems

> [!example] Exercises
>
> 1.  **Calculate $(5,-2) \cdot (3,-4)$**
>     > [!solution]
>     > Convert to standard form: $(5-2i)(3-4i)$.
>     > $$
>     > (5-2i)(3-4i) = 15 - 20i - 6i + 8i^2 = 15 - 26i - 8 = 7 - 26i
>     > $$
>
> 2.  **Calculate $(1-i)^2$**
>     > [!solution]
>     > $$
>     > (1-i)^2 = 1^2 - 2(1)(i) + i^2 = 1 - 2i - 1 = -2i
>     > $$
>
> 3.  **Simplify $\frac{1}{i^{11}} - \frac{1}{i^{12}}$**
>     > [!solution]
>     > First, simplify the powers of $i$:
>     > * $i^{11} = i^{8} \cdot i^3 = (i^4)^2 \cdot i^3 = 1^2 \cdot (-i) = -i$
>     > * $i^{12} = (i^4)^3 = 1^3 = 1$
>     >
>     > Now substitute these back into the expression:
>     > $$
>     > \frac{1}{-i} - \frac{1}{1} = \frac{1}{-i}\cdot\frac{i}{i} - 1 = \frac{i}{-i^2} - 1 = \frac{i}{1} - 1 = -1+i
>     > $$
>     

