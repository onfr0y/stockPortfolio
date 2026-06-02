# Function Basics: Domain and Range
#math #functions #algebra #domain #range

---

##  foundational Definitions

> [!info] Core Concepts
> *   **Relation:** Any set of ordered pairs \((x, y)\). It describes a relationship between two sets of values.
> *   **Function:** A special type of relation where **each input value \(x\) corresponds to exactly one output value \(y\)**. (Passes the Vertical Line Test).
> *   **Domain (\(D_f\)):** The set of all possible **input values** (\(x\)-values) for which the function is defined and produces a real number output.
> *   **Range (\(R_f\)):** The set of all possible **output values** (\(y\)-values) that the function can produce based on its domain.

---

## Function Types: Domain & Range Examples

### 1. Linear Functions

> [!abstract] Form: \(f(x) = mx + c\)
> Represents a straight line with slope \(m\) and y-intercept \(c\).

*   **Domain:** Unless restricted by context, you can input any real number.
    \(D_f = \mathbb{R} = (-\infty, \infty)\)
*   **Range:** Unless it's a constant function (\(m=0\)), the output can be any real number.
    \(R_f = \mathbb{R} = (-\infty, \infty)\) (if \(m \neq 0\))
    \(R_f = \{c\}\) (if \(m = 0\))

> [!example] \(f(x) = 2x + 3\)
> *   Domain (\(D_f\)): \(\mathbb{R}\)
> *   Range (\(R_f\)): \(\mathbb{R}\)

### 2. Quadratic Functions

> [!abstract] Form: \(f(x) = ax^2 + bx + c\), where \(a \neq 0\)
> Represents a parabola.

*   **Domain:** You can always input any real number.
    \(D_f = \mathbb{R}\)
*   **Range:** Depends on the vertex \((x_v, y_v)\) and the direction of opening (\(a\)).
    *   Vertex x-coordinate: \(x_v = -b / (2a)\)
    *   Vertex y-coordinate: \(y_v = f(x_v)\)
    *   If \(a > 0\) (opens up): \(R_f = [y_v, \infty)\)
    *   If \(a < 0\) (opens down): \(R_f = (-\infty, y_v]\)

> [!example] \(f(x) = x^2 + 3x + 2\)
> *   Domain (\(D_f\)): \(\mathbb{R}\)
> *   Vertex Calculation:
>     *   \(x_v = -3 / (2 \times 1) = -3/2\)
>     *   \(y_v = f(-3/2) = (-3/2)^2 + 3(-3/2) + 2 = 9/4 - 9/2 + 2 = 9/4 - 18/4 + 8/4 = -1/4\)
> *   Since \(a=1 > 0\), the parabola opens upwards.
> *   Range (\(R_f\)): \([-1/4, \infty)\)

### 3. Absolute Value Functions

> [!abstract] Form: \(f(x) = |g(x)| + k\) or similar
> Represents a "V" shape (or variations). The output is the distance from zero, always non-negative.

*   **Domain:** Usually \(\mathbb{R}\), unless the inner function \(g(x)\) has domain restrictions.
*   **Range:** Typically starts from the minimum value (often the vertical shift \(k\)).
    *   For \(f(x) = |ax+b| + k\), the range is \([k, \infty)\).
    *   For \(f(x) = |g(x)|\), the range is \([0, \infty)\) (assuming \(g(x)\) can be zero).

> [!example] Example 1: \(y = |x - 5|\)
> *   Domain (\(D_f\)): \(\mathbb{R}\)
> *   The minimum value occurs when \(x-5=0 \implies x=5\), giving \(y=0\).
> *   Range (\(R_f\)): \([0, \infty)\)

> [!example] Example 2: \(y = |x + 2|\)
> *   Domain (\(D_f\)): \(\mathbb{R}\)
> *   The minimum value occurs when \(x+2=0 \implies x=-2\), giving \(y=0\). Vertex is at \((-2, 0)\).
> *   Range (\(R_f\)): \([0, \infty)\)

### 4. Step Functions (Piecewise Constant)

> [!abstract] Definition
> Functions defined by different constant values over different intervals (pieces) of the domain.

*   **Domain:** The union of all the intervals specified in the function's definition. Be careful about endpoints (inclusive vs. exclusive).
*   **Range:** The set containing only the distinct constant output values specified for the pieces.

> [!example] A Step Function
> \[
> f(x) =
> \begin{cases}
> 1 & \text{if } x < 2 \\
> 2 & \text{if } x = 2 \\
> 3 & \text{if } x > 3
> \end{cases}
> \]
> *   **Domain (\(D_f\)):** The function is defined for \(x\) values less than 2, exactly at 2, and greater than 3. It is *not* defined for \(2 < x \le 3\).
>     \(D_f = (-\infty, 2] \cup (3, \infty)\)
> *   **Range (\(R_f\)):** The only possible output values are 1, 2, or 3.
>     \(R_f = \{1, 2, 3\}\)

---
