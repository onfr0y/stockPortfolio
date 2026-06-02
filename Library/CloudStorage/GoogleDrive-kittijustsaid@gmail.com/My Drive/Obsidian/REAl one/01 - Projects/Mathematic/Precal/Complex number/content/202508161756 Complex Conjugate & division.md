---
date: 2025-08-16T17:56
tags:
  - Complex_number
  - math
---
# Complex Numbers: Conjugate and Division

## Conjugate

> [!info] Complex Conjugate
> For a complex number $z = a + bi$, its conjugate, denoted as $\bar{z}$, is given by:
> $$
> \bar{z} = a - bi
> $$
> The conjugate is used to simplify the division of complex numbers. The product of a complex number and its conjugate is always a real number:
> $$
> z\bar{z} = (a+bi)(a-bi) = a^2 - (bi)^2 = a^2 + b^2 = |z|^2
> $$

---

## Practice Problems

> [!example] Practice Problems & Solutions
>
> 1.  **Simplify $\frac{3+2i}{1-i}$**
>     > [!solution]
>     > Multiply the numerator and denominator by the conjugate of the denominator, which is $1+i$:
>     > $$
>     > \frac{3+2i}{1-i} = \frac{(3+2i)}{(1-i)} \cdot \frac{(1+i)}{(1+i)} = \frac{3+3i+2i+2i^2}{1^2+1^2} = \frac{3+5i-2}{2} = \frac{1+5i}{2} = \frac{1}{2} + \frac{5}{2}i
>     > $$
>
> 2.  **Simplify $\frac{2-i}{2+i}$**
>     > [!solution]
>     > The conjugate of the denominator is $2-i$:
>     > $$
>     > \frac{2-i}{2+i} = \frac{(2-i)}{(2+i)} \cdot \frac{(2-i)}{(2-i)} = \frac{4-2i-2i+i^2}{2^2+1^2} = \frac{4-4i-1}{5} = \frac{3-4i}{5} = \frac{3}{5} - \frac{4}{5}i
>     > $$
>
> 3.  **Simplify $\frac{1-i}{1+i} + \frac{1+i}{1-i}$**
>     > [!solution]
>     > First, simplify each term. We know that $\frac{1-i}{1+i} = -i$ and $\frac{1+i}{1-i} = i$.
>     > The expression becomes:
>     > $$
>     > (-i) + (i) = 0
>     > $$
>     > **Alternative Method:** Find a common denominator.
>     > $$
>     > \frac{(1-i)^2 + (1+i)^2}{(1+i)(1-i)} = \frac{(1-2i+i^2) + (1+2i+i^2)}{1^2+1^2} = \frac{(1-2i-1) + (1+2i-1)}{2} = \frac{-2i + 2i}{2} = 0
>     > $$
>
> 4.  **Simplify $\frac{1}{2+3i} + \frac{1}{3-2i}$**
>     > [!solution]
>     > Find a common denominator by multiplying the two denominators:
>     > $$
>     > \frac{(3-2i) + (2+3i)}{(2+3i)(3-2i)} = \frac{5+i}{6-4i+9i-6i^2} = \frac{5+i}{6+5i+6} = \frac{5+i}{12+5i}
>     > $$
>     > Now, multiply by the conjugate of the new denominator ($12-5i$):
>     > $$
>     > \frac{(5+i)}{(12+5i)} \cdot \frac{(12-5i)}{(12-5i)} = \frac{60-25i+12i-5i^2}{12^2+5^2} = \frac{60-13i+5}{144+25} = \frac{65-13i}{169} = \frac{13(5-i)}{13 \cdot 13} = \frac{5-i}{13}
>     > $$
>     

