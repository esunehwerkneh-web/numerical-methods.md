# numerical-methods.md
# Math  2 — Numerical Methods

**Task Type:** AI Model Math-Evaluation (Problem + Gold-Standard Solution + Grading Notes)



Problem Statement

A structural engineer needs to find the positive real root of the equation:
$$f(x) = x^3 - 2x - 5 = 0$$

1. **(a)** Using the Newton-Raphson method with initial guess $x_0 = 2$, perform 3 iterations and report each intermediate value to 8 decimal places.
2. **(b)** State the order of convergence of Newton-Raphson near a simple root, and explain briefly why the error roughly squares at each step (quadratic convergence).
3. **(c)** Identify one situation in which Newton-Raphson would fail or converge poorly, relevant to this type of cubic equation.



## Gold-Standard Reference Solution

$$f(x) = x^3 - 2x - 5, \quad f'(x) = 3x^2 - 2$$

**Newton-Raphson Update Rule:**
$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$$

### Part (a): Iterations

| Iteration | $x_n$ | $f(x_n)$ | $f'(x_n)$ | $x_{n+1}$ |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `2.00000000` | `-1.00000000` | `10.00000000` | `2.10000000` |
| **2** | `2.10000000` | `0.06100000` | `11.23000000` | `2.09456812` |
| **3** | `2.09456812` | `0.00018572` | `11.16164684` | `2.09455148` |

> **Result:** $x_3 \approx 2.09455148$  
> *(True root to 10 decimal places is $2.0945514815$ — convergence achieved by iteration 3).*

### Part (b): Order of Convergence

Newton-Raphson exhibits **quadratic (second-order)** convergence near a simple root. Using a Taylor expansion around the root $r$ for a twice-differentiable $f$ with $f'(r) \neq 0$:

$$e_{n+1} \approx \left[ \frac{f''(r)}{2 f'(r)} \right] e_n^2$$

The error at step $n+1$ is proportional to the square of the previous error ($e_n^2$), meaning the number of correct decimal digits roughly doubles with each iteration.

### Part (c): Failure / Poor-Convergence Case

Newton-Raphson fails or converges poorly when $f'(x_n) \approx 0$, which causes a division by a near-zero value and drives a massive update jump. For this cubic:

$$f'(x) = 3x^2 - 2 = 0 \implies x = \pm \sqrt{\frac{2}{3}} \approx \pm 0.8165$$

An initial guess near these points yields extreme oscillation or instability.



## Evaluation & Grading Notes (AI-Response Review Format)

* [ ] Verify step-by-step arithmetic independently; a single decimal error in $f'(x_n)$ compounds through subsequent iterations.
* [ ] **Common Error:** Incorrectly citing convergence as "linear." Flag responses that fail to state or derive $e_{n+1} \propto e_n^2$.
* [ ] Part (c) answers stating only "a bad initial guess" without identifying $f'(x) \approx 0$ or root-jumping mechanisms are **incomplete**.
* [ ] Full credit requires internal consistency across all three parts.