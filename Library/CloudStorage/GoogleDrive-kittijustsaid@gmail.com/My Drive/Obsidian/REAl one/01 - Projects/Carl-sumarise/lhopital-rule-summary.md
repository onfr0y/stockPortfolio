# Research Summary: L'Hôpital's Rule

## Overview
L’Hôpital’s rule is a powerful mathematical tool in calculus that uses derivatives to evaluate the limits of functions that result in indeterminate forms. It is essential for determining the behavior of functions when direct substitution fails.

## Key Principles
- **Indeterminate Forms**: The rule is specifically used when the [[202504231330 Limit|limit]] of a quotient of two functions, $\lim_{x \to a} \frac{f(x)}{g(x)}$, results in forms such as $0/0$ or $\pm\infty/\pm\infty$.
- **The Rule**: If $f$ and $g$ are differentiable functions, the rule states that:
  $$\lim_{x \to a} \frac{f(x)}{g(x)} = \lim_{x \to a} \frac{f'(x)}{g'(x)}$$
  This holds true as long as the [[202504231330 Limit|limit]] on the right exists or is infinite.
- **Application Scope**:
    - Can be applied to one-sided limits.
    - Applicable for limits where $x$ approaches a finite value $a$ or infinity ($\pm\infty$).
    - If the first application results in another indeterminate form, the rule can be applied again (provided the functions remain differentiable).

## [[Sources]]
- **NotebookLM Database**: Retrieved from the "Calculus" notebook (April 29, 2026).
- **Primary Source Reference**: MIT 18.01 Single Variable Calculus & OpenStax Calculus Volume 1.
