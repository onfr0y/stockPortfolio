---
date: 2025-06-15T09:58
tags: []
---
# 🎯 Solving Trigonometric Equations

`Tags: #calculus/trigonometry #math/solving-equations #reference`

> [!abstract] Executive Summary
> 
> This note breaks down the strategy for solving complex trigonometric equations. The core method involves:
> 
> 1. **Simplify**: Use [[Pythagorean Identities]] to rewrite the equation with a single trigonometric function.
> 2. **Solve**: Treat the equation as an algebraic problem (often a quadratic) to find the value(s) of the trig function (e.g., sinθ=0.5).
> 3. **Find Angles**: Use the [[Unit Circle]] or inverse functions to find all angles θ within the specified domain that satisfy the values from the previous step.

---

## 💡 Example: Taming a Mixed-Trig Equation

> [!question] Problem
> 
> Find all solutions for θ in the interval 0≤θ<2π for the equation:
> 
> $$ 3\cos^2\theta + 2\sin\theta - 3 = 0 $$

### ✅ Step-by-Step Solution Breakdown

> [!tip] The Game Plan
> 
> The equation has both cos and sin, which is tricky. Our goal is to convert everything to be in terms of either sin or cos. The cos2θ term is the easiest to convert using identities.

#### **Step 1: The Substitution**

We need to replace cos2θ.

> [!info] Key Identity: The Pythagorean Link
> 
> The fundamental Pythagorean identity is:
> 
> $$ \sin^2\theta + \cos^2\theta = 1 $$
> 
> Rearranging this gives us our substitution:
> 
> $$ \cos^2\theta = 1 - \sin^2\theta $$

Now, substitute this into the main equation:

Code snippet


$$3(1 - \sin^2\theta) + 2\sin\theta - 3 = 0$$

#### **Step 2: Simplify into a Quadratic**

Expand and collect terms. Notice how it starts to look like a standard quadratic equation (ax2+bx+c=0) where x is sinθ.

Code snippet
$$
3 - 3\sin^2\theta + 2\sin\theta - 3 = 0
$$

Code snippet

$$
-3\sin^2\theta + 2\sin\theta = 0
$$```

#### **Step 3: Factor and Solve**

To make factoring cleaner, let's multiply by -1. Then, we can factor out the common sinθ term.

Code snippet

```
3\sin^2\theta - 2\sin\theta = 0
```

Code snippet

```
\sin\theta(3\sin\theta - 2) = 0
```

This gives us two possible paths to a solution:

- **Path A:** sinθ=0
- **Path B:** 3sinθ−2=0⟹sinθ=32​

#### **Step 4: Find All Angles in [0,2π)**

We now hunt for the actual angles on the [[Unit Circle]].

> [!warning] Don't Stop at One Angle!
> 
> Remember that trig functions are periodic. There are usually multiple angles that give the same value within a full circle.

- For Path A (sin(θ) = 0):
    
    Sine is the y-coordinate on the unit circle. It's zero at the horizontal extremes.
    
    - θ1​=0
    - θ2​=π
- For Path B (sin(θ) = 2/3):
    
    The value 2/3 is positive, so θ must be in Quadrant I or Quadrant II.
    
    - **Q1 Angle (Principal Value):** θ3​=arcsin(32​)≈0.73 rad
    - **Q2 Angle (Reference Angle):** θ4​=π−θ3​≈3.14159−0.73≈2.41 rad

### 🏆 Final Solutions

|   |   |   |
|---|---|---|
|**Case**|**Condition**|**Solutions (Radians)**|
|1|`sin(θ) = 0`|`0`, `π`|
|2|`sin(θ) = 2/3`|`arcsin(2/3)`, `π - arcsin(2/3)`|
|**Complete Solution**||**{ 0, π, ~0.73, ~2.41 }**|

---

## 🧬 The Reciprocal Relatives: Csc, Sec, Cot

> [!definition] The Six Functions
> 
> Every primary trig function has a reciprocal partner. Their graphs are intrinsically linked.
> 
> - **Sine** ⟷ **Cosecant**: csc(θ)=sin(θ)1​
> - **Cosine** ⟷ **Secant**: sec(θ)=cos(θ)1​
> - **Tangent** ⟷ **Cotangent**: cot(θ)=tan(θ)1​

---

## 📈 Visualizing the Functions: Graphs & Asymptotes

Understanding the graphs of reciprocal functions is all about understanding the concept of **asymptotes**.

> [!seealso] The Reciprocal Graphing Rule
> 
> The graph of a reciprocal function (like csc(x)) will have a vertical asymptote at every point where the original function (sin(x)) is equal to zero.

#### **Sine & Cosecant: The "Touching Curves"**

- **`y = csc(x)`** has U-shaped curves that "touch" the peaks and troughs of the `y = sin(x)` wave.
- **Asymptotes**: Occur at x=nπ for any integer n (...−π,0,π,2π...).

#### **Cosine & Secant: A Phase-Shifted Mirror**

- **`y = sec(x)`** is identical in shape to `csc(x)`, but shifted horizontally to align with `cos(x)`.
- **Asymptotes**: Occur where `cos(x) = 0`, so x=2π​+nπ (...−2π​,2π​,23π​...).

#### **Tangent & Cotangent: The Sloping Opposites**

- **`y = cot(x)`** has a similar repeating shape to `tan(x)` but slopes downwards instead of upwards.
- **Asymptotes**: Occur where the denominator, `sin(x)`, is zero. So at x=nπ (...−π,0,π...).