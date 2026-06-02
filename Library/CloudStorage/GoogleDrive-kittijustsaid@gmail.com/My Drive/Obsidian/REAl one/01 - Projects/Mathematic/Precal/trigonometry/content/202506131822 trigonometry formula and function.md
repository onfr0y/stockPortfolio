---
date: 2025-06-13T18:22
tags: []
---


# 📐 Trigonometry Fundamentals

This note covers the essential concepts of trigonometry, including fundamental identities, graphs, and basic proofs.

---

## ✨ Core Identities & Ratios

### Basic Identities
* $Sin^2 \theta + Cos^2 \theta = 1$
* $Tan \theta = \frac{Sin \theta}{Cos \theta}$

### Pythagorean Theorem
* For a right-angled triangle with sides $A, B$ and hypotenuse $C$:
    $A^2 + B^2 = C^2$

### Trigonometric Ratios (SOH CAH TOA)
* **Sine (Sin):** $\frac{\text{Opposite}}{\text{Hypotenuse}} = \frac{A}{C}$
    * **Cosecant (Cosec):** $\frac{\text{Hypotenuse}}{\text{Opposite}} = \frac{C}{A} = \frac{1}{Sin \theta}$
* **Cosine (Cos):** $\frac{\text{Adjacent}}{\text{Hypotenuse}} = \frac{B}{C}$
    * **Secant (Sec):** $\frac{\text{Hypotenuse}}{\text{Adjacent}} = \frac{C}{B} = \frac{1}{Cos \theta}$
* **Tangent (Tan):** $\frac{\text{Opposite}}{\text{Adjacent}} = \frac{A}{B}$
    * **Cotangent (Cot):** $\frac{\text{Adjacent}}{\text{Opposite}} = \frac{B}{A} = \frac{1}{Tan \theta}$

### Special Angles (Examples)
<small>Visualize these with standard right triangles.</small>

* **For 30-60-90 Triangle:**
    * $Sin 30^\circ = \frac{1}{2}$
    * $Cos 30^\circ = \frac{\sqrt{3}}{2}$
    * $Tan 30^\circ = \frac{1}{\sqrt{3}}$

* **For 45-45-90 Triangle:**
    * $Sin 45^\circ = \frac{1}{\sqrt{2}}$
    * $Cos 45^\circ = \frac{1}{\sqrt{2}}$
    * $Tan 45^\circ = 1$

---

## 🧮 Fundamental Formulas

1.  $Sin^2 \theta + Cos^2 \theta = 1$
2.  $Tan \theta = \frac{Sin \theta}{Cos \theta}$

---

## 🔬 Proofs and Derivations

### Proof 1: $Cos^2 \theta - Sin^2 \theta = 2Cos^2 \theta - 1$

$$
\begin{align*}
\text{L.H.S.} &= Cos^2 \theta - Sin^2 \theta \\
&= Cos^2 \theta - (1 - Cos^2 \theta) \\
&= Cos^2 \theta - 1 + Cos^2 \theta \\
&= 2Cos^2 \theta - 1 \\
&= \text{R.H.S.}
\end{align*}
$$
$\text{Q.E.D.}$

### Proof 2 (from image - caution: potential original errors)
<small>The original image's proof steps here seem incomplete or contain discrepancies. Below is a direct transcription of the starting expression and given intermediate steps, but note it doesn't clearly lead to the conclusion shown in the image.</small>

**Intended Proof:** $\frac{Cos \theta}{1 - Sin \theta} + Tan \theta = \frac{1}{Cos \theta}$

$$
\begin{align*}
\text{L.H.S.} &= \frac{Cos \theta}{1 - Sin \theta} + Tan \theta \\
&= \frac{Cos \theta}{1 - Sin \theta} + \frac{Sin \theta}{Cos \theta} \\
&= \frac{Cos^2 \theta + Sin \theta (1 - Sin \theta)}{(1 - Sin \theta) Cos \theta} \\
&= \frac{Cos^2 \theta + Sin \theta - Sin^2 \theta}{(1 - Sin \theta) Cos \theta}
\end{align*}
$$
<small>*(The original steps in the image become unclear here and do not directly lead to the right-hand side. A common related identity is $\frac{1 + Sin \theta}{Cos \theta} = \frac{Cos \theta}{1 - Sin \theta}$. If we use this, the proof would look different.)*</small>

---

## 📉 Trigonometric Graphs

### Sine Graph: $y = Sin(x)$
* **Period:** $360^\circ$ or $2\pi$ radians
* **Range:** $[-1, 1]$
* **Key Points:**
    * $(0^\circ, 0)$
    * $(90^\circ, 1)$
    * $(180^\circ, 0)$
    * $(270^\circ, -1)$
    * $(360^\circ, 0)$

### Cosine Graph: $y = Cos(x)$
* **Period:** $360^\circ$ or $2\pi$ radians
* **Range:** $[-1, 1]$
* **Key Points:**
    * $(0^\circ, 1)$
    * $(90^\circ, 0)$
    * $(180^\circ, -1)$
    * $(270^\circ, 0)$
    * $(360^\circ, 1)$

### Tangent Graph: $y = Tan(x)$
* **Period:** $180^\circ$ or $\pi$ radians
* **Range:** $(-\infty, \infty)$
* **Asymptotes:** Vertical lines at $x = 90^\circ, 270^\circ, \dots$ (i.e., $x = (n + \frac{1}{2})\pi$ for integer $n$)
* **Key Points:**
    * $(0^\circ, 0)$
    * $(180^\circ, 0)$
    * $(360^\circ, 0)$

---

## 💡 Example Problem

**Problem:** Given $Sin(\theta) = \frac{3}{5}$, find the value of $Cos(\theta)$.

**Solution:**
We use the Pythagorean Identity: $Sin^2 \theta + Cos^2 \theta = 1$

1.  Substitute the given value of $Sin(\theta)$:
    $(\frac{3}{5})^2 + Cos^2 \theta = 1$

2.  Square the term:
    $\frac{9}{25} + Cos^2 \theta = 1$

3.  Isolate $Cos^2 \theta$:
    $Cos^2 \theta = 1 - \frac{9}{25}$
    $Cos^2 \theta = \frac{25}{25} - \frac{9}{25}$
    $Cos^2 \theta = \frac{16}{25}$

4.  Take the square root:
    $Cos \theta = \pm \sqrt{\frac{16}{25}}$
    $Cos \theta = \pm \frac{4}{5}$

### Visualizing with a Right Triangle
If we assume $\theta$ is in the first quadrant (as typically implied in such basic problems without further context), where all trigonometric ratios are positive:

* **Opposite:** 3
* **Adjacent:** 4
* **Hypotenuse:** 5

Therefore, $Cos \theta = \frac{\text{Adjacent}}{\text{Hypotenuse}} = \frac{4}{5}$.

---

## 🌐 Unit Circle Reference

<small>The unit circle is crucial for understanding trigonometric values at various angles.</small>

(If you have an image of a unit circle, you can embed it here: `![[Unit_Circle.png]]`)

---

## 🔗 Related Concepts

* [Inverse Trigonometric Functions](your-inverse-trig-note.md)
* [Trigonometric Identities List](your-identities-note.md)
* [Applications of Trigonometry](your-applications-note.md)