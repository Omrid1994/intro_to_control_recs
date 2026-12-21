---
title: Introduction to Control -- Recitation 1
---

# Introduction to Control -- Recitation 1

## Transfer Functions

Consider the second-order homogeneous differential equation with constant coefficients $a,b\in\mathbb{R}$:

```{math}
\ddot{y}+a\dot{y}+by=0.
```

If its characteristic roots $\lambda_1,\lambda_2$ are distinct, the general solution is

```{math}
:label: my_label
y(t)=C_1e^{\lambda_1t}+C_2e^{\lambda_2t}.
```

Here, $C_1$ and $C_2$ depend on the initial conditions, and $\lambda_1,\lambda_2$ are the roots of the characteristic polynomial:

```{math}
:label: eq:cp
\lambda^2+a\lambda+b=0.
```

The behavior of the solution depends on the roots of {eq}`eq:cp`.

:::{note}
The roots of {eq}`eq:cp` can be complex. Write $\lambda_i=a_i+ib_i$, where $a_i,b_i\in\mathbb{R}$. For distinct real roots, $C_1,C_2\in\mathbb{R}$ for real initial conditions. If the roots are a complex-conjugate pair $\lambda_{1,2}=\sigma\pm i\omega$, the coefficients $C_1,C_2$ are also conjugates for real initial conditions. Equivalently, the real solution has the form $y(t)=e^{\sigma t}(A\cos(\omega t)+B\sin(\omega t))$, where $A,B\in\mathbb{R}$.

If the characteristic polynomial has a repeated root $\lambda$, the general solution is $y(t)=(C_1+C_2t)e^{\lambda t}$.
:::

The interactive plot below allows us to explore the relationship between the characteristic roots and the homogeneous response of a second-order system. Select real, complex-conjugate or repeated roots and vary the coefficients of the corresponding solution.

```{raw} html
<p><a href="_static/rec1/homogeneous_response.html" target="_blank" rel="noopener">Open this interactive demonstration in a full browser tab</a></p>
<iframe src="_static/rec1/homogeneous_response.html" title="Characteristic roots and the homogeneous response" width="100%" height="960" style="width:100%;border:0;display:block;" loading="lazy" onload="try{const el=this;const d=el.contentDocument;const lab=d.querySelector('.lab');const resize=()=>{el.style.height=Math.ceil(lab.getBoundingClientRect().height+4)+'px';};resize();new ResizeObserver(resize).observe(lab);}catch(e){}"></iframe>
```

:::{important}
For nonreal characteristic roots, a nonzero real solution is oscillatory, with its amplitude governed by the real part of the roots. The solution converges to zero for **every** initial condition if and only if both characteristic roots have strictly negative real parts, i.e., $\operatorname{Re}(\lambda_1)<0$ and $\operatorname{Re}(\lambda_2)<0$.
:::

### Important Laplace Transforms

```{math}
\begin{aligned}
\mathcal{L}\{\delta(t-t_0)\}&=e^{-st_0}, & \mathcal{L}\{1(t)\}&=\frac{1}{s},\\
\mathcal{L}\{u(t-\tau)\}&=\hat{u}(s)e^{-s\tau}, & \mathcal{L}\{e^{at}\}&=\frac{1}{s-a}.
\end{aligned}
```

Here, $t_0,\tau\geq0$, $1(t)$ denotes the unit step, $u$ is causal (zero for negative time), and $\hat{u}(s)=\mathcal{L}\{u(t)\}$. The formulas hold in their respective regions of convergence. We use the causal Laplace transform, including impulses at $t=0$ and taking initial values at $0^-$.

For zero initial conditions ($f^{(k)}(0^-)=0$ for $k=0,\ldots,n-1$):

```{math}
\mathcal{L}\{f^{(n)}(t)\}=s^n\mathcal{L}\{f(t)\}.
```

## Stability Theorems for Transfer Functions

A system is bounded-input bounded-output (BIBO) stable if every bounded input produces a bounded output from zero initial conditions.

**Frequency Domain Criterion:** A causal proper rational transfer function is BIBO stable if and only if all its poles lie in the open left half-plane.

**Time Domain Criterion:** A causal strictly proper rational transfer function is BIBO stable if and only if its impulse response $h(t)$ is absolutely integrable:

```{math}
\int_0^\infty |h(t)|\,\mathrm{d}t<\infty.
```

For a proper transfer function with a direct feedthrough term, the impulse response can also contain an impulse at the origin. The direct feedthrough term maps bounded inputs to bounded outputs, so the absolute-integrability test applies to the ordinary impulse response of the strictly proper part.

### Exercise -- Damped and Driven Harmonic Oscillator

Consider the damped and driven harmonic oscillator with mass $m=1$:

```{figure} images/output.png
---
width: 60%
name: fig-mass-spring-damper
---
Diagram of the mass-spring-damper system.
```

The differential equation representing this system is:

```{math}
:label: eq:spring_damper
\ddot{x}(t) + 2\gamma\dot{x}(t) + \omega^2x(t) = a\dot{u}(t)-bu(t).
```

Let $\gamma=2$, $\omega^2=3$, $a=2$, and $b=3$. Assume zero initial conditions. Define:

```{math}
\hat{x}(s) = \mathcal{L}\{x(t)\},\quad \hat{u}(s)=\mathcal{L}\{u(t)\}.
```


1. Find the transfer function $G(s)=\frac{\hat{x}(s)}{\hat{u}(s)}$ of the system. What are the poles and zeros of $G(s)$?
2. Find the impulse response of the system.
3. Find the step response of the system.
4. Is the transfer function BIBO stable?

### Solution

**1. Transfer function derivation**

Applying the Laplace transform under zero initial conditions,

```{math}
s^2\hat{x}(s) + 2\gamma s\hat{x}(s) + \omega^2 \hat{x}(s) = as\hat{u}(s) - b\hat{u}(s).
```

Factoring:

```{math}
\hat{x}(s)(s^2 + 2\gamma s + \omega^2) = \hat{u}(s)(as - b).
```

Thus, the **transfer function** is:

```{math}
\boxed{G(s) = \frac{\hat{x}(s)}{\hat{u}(s)} = \frac{as-b}{s^2 + 2\gamma s + \omega^2}}
```
The numerator is determined by the input terms in the differential equation, whereas the denominator is its homogeneous characteristic polynomial.

There is a zero at $s=b/a$ (for $a\neq0$, provided no cancellation occurs). For the given parameter values, the poles are the roots of the denominator:

```{math}
:label: eq:poles_ex1
s^2 + 2\gamma s + \omega^2 = 0 \rightarrow s_{1,2} = -\gamma \pm \sqrt{\gamma^2 - \omega^2}.
```


Substituting the values, we have:

```{math}
G(s)=\frac{\hat{x}(s)}{\hat{u}(s)}=\frac{2s-3}{s^2+4s+3}=\frac{2(s-1.5)}{(s+1)(s+3)}.
```

The zero is at $s = 1.5$, and the poles are at $s = -1, -3$.

````{prf:remark}
The homogeneous solution of {eq}`eq:spring_damper` (i.e., the solution with $u(t)=0$) for the given distinct roots is

```{math}
x(t)=c_1e^{\lambda_1t}+c_2e^{\lambda_2t},
```

where

```{math}
\lambda_{1,2} = -\gamma \pm \sqrt{\gamma^2 - \omega^2}.
```
Comparing with {eq}`eq:poles_ex1`, we see that the poles determine the exponential modes of the homogeneous response in this example. In general, pole-zero cancellations can hide modes from a transfer function, and the zeros and initial conditions also affect the response.
````

**2. Impulse input**


In this case, $u(t) = \delta(t)$, so $\hat{u}(s) = 1$. We have:

```{math}
\frac{\hat{x}(s)}{\hat{u}(s)} = G(s) \rightarrow \hat{x}(s) = G(s) \hat{u}(s) \underbrace{=}_{\hat{u}(s)=1} G(s) = \frac{2(s - 1.5)}{(s + 1)(s + 3)}.
```

The impulse response is:

```{math}
h(t) := \mathcal{L}^{-1} \{ G(s) \}.
```

Partial fraction decomposition gives:

```{math}
G(s) = \frac{2(s - 1.5)}{(s + 1)(s + 3)} = -\frac{2.5}{s + 1} + \frac{4.5}{s + 3}.
```

:::{admonition} Click here for the derivation of the partial fraction decomposition.
:class: seealso, dropdown

We decompose the function:

```{math}
\frac{2(s - 1.5)}{(s + 1)(s + 3)} = \frac{A}{s + 1} + \frac{B}{s + 3}.
```

Multiplying both sides by $(s + 1)(s + 3)$:

```{math}
2s - 3 = s(A + B) + 3A + B.
```

Comparing coefficients:

```{math}
2 = A + B, \quad -3 = 3A + B.
```

Solving for $A$ and $B$:

```{math}
B = 2 - A, \quad -3 = 3A + (2 - A).
```

Rearranging:

```{math}
-3 = 3A + 2 - A \Rightarrow A = -2.5, \quad B = 4.5.
```
:::

Thus, the inverse Laplace transform is:

```{math}
\begin{aligned}
h(t) &= \mathcal{L}^{-1} \{ G(s) \} \\
&=-2.5\mathcal{L}^{-1}\Big\{\frac{1}{s+1}\Big\}+4.5\mathcal{L}^{-1}\Big\{\frac{1}{s+3}\Big\}\\
&= -2.5 e^{-t} + 4.5 e^{-3t}, \quad t \geq 0.
\end{aligned}
```

**3. Step input**


In this case, $u(t) = 1(t)$, thus $\hat{u}(s) = \frac{1}{s}$. Then:

```{math}
\hat{x}(s) = G(s) \hat{u}(s) = \frac{2(s - 1.5)}{(s + 1)(s + 3)} \cdot \frac{1}{s}.
```

Partial fraction decomposition gives:

```{math}
\hat{x}(s) = \frac{2.5}{s + 1} - \frac{1.5}{s + 3} - \frac{1}{s}.
```

:::{admonition} Click here for the derivation of the partial fraction decomposition.
:class: seealso, dropdown

We further decompose:

```{math}
\frac{2(s - 1.5)}{(s + 1)(s + 3)} \cdot \frac{1}{s} = \frac{A}{s + 1} + \frac{B}{s + 3} + \frac{C}{s}.
```

Multiplying both sides by $(s + 1)(s + 3)s$:

```{math}
2s - 3 = A(s^2 + 3s) + B(s^2 + s) + C(s^2 + 4s + 3).
```

Comparing coefficients:

```{math}
0 = A + B + C, \quad 2 = 3A + B + 4C, \quad -3 = 3C.
```

Solving for $C$:

```{math}
C = -1.
```

Substituting into the other equations:

```{math}
0 = A + B - 1, \quad 2 = 3A + B - 4.
```

Solving for $A$ and $B$:

```{math}
A = 2.5, \quad B = -1.5, \quad C = -1.
```
:::

The inverse Laplace transform gives:

```{math}
\begin{aligned}
x(t)&=2.5\mathcal{L}^{-1}\Big\{\frac{1}{s+1}\Big\}-1.5\mathcal{L}^{-1}\Big\{\frac{1}{s+3}\Big\}-\mathcal{L}^{-1}\Big\{\frac{1}{s}\Big\}\\
    &=2.5e^{-t}-1.5e^{-3t}-1,\;t\geq0.
\end{aligned}
```

**4. Stability**

Both poles have negative real parts, so the transfer function is BIBO stable. The time-domain criterion gives the same conclusion. Indeed, since

```{math}
|h(t)|=|-2.5e^{-t}+4.5e^{-3t}|\leq 2.5e^{-t}+4.5e^{-3t},
```

we obtain

```{math}
\int_0^\infty |h(t)|\,\mathrm{d}t
\leq\int_0^\infty(2.5e^{-t}+4.5e^{-3t})\,\mathrm{d}t=4<\infty.
```

### Conclusion

- The poles of $G(s)$ determine its exponential response modes.
- Since all poles have **negative real parts**, the transfer function is **BIBO stable**.
- The impulse response is a linear combination of decaying exponentials, so it is absolutely integrable. It need not itself be monotone or nonnegative.

## Routh Stability Test

We saw in class that a continuous-time linear system is asymptotically stable if and only if its system matrix is **Hurwitz**, i.e., every eigenvalue has a strictly negative real part. Equivalently, its characteristic polynomial is Hurwitz. The **Routh stability test** determines the number of roots of a real polynomial in the open right half-plane without explicitly calculating its roots. Consider the polynomial

```{math}
p(s) = a_n s^n + a_{n-1} s^{n-1} + \dots + a_1 s + a_0.
```

Assume $a_n\ne0$ and take $a_n>0$ (multiplying the entire polynomial by $-1$ if necessary). We build the following Routh table:

```{math}
\begin{array}{c|cccc}
    s^n     & a_n     & a_{n-2} & a_{n-4} & \dots \\
    s^{n-1} & a_{n-1} & a_{n-3} & a_{n-5} & \dots \\
    s^{n-2} & c_1 & c_2 & c_3 & \cdots \\
    s^{n-3} & d_1 & d_2 & \cdots & \cdots \\
    \vdots  & \vdots  & \vdots  & \vdots  & \vdots \\
    s^1 & j_1 \\
    s^0 & k_1
\end{array}
```

If $n$ is even (odd), the first row consists of the coefficients of the even (odd) powers in descending order, and the second row consists of the coefficients of the odd (even) powers. Missing coefficients are set to zero. All other entries are calculated recursively.

```{math}
\begin{aligned}
c_1 & = \frac{a_{n-1} a_{n-2} - a_n a_{n-3}}{a_{n-1}},\\
c_2 & = \frac{a_{n-1} a_{n-4} - a_n a_{n-5}}{a_{n-1}},\\
c_3 & = \frac{a_{n-1} a_{n-6} - a_n a_{n-7}}{a_{n-1}}.
\end{aligned}
```

```{math}
\begin{aligned}
d_1 & = \frac{c_1 a_{n-3} - a_{n-1} c_2}{c_1},\\
d_2 & = \frac{c_1 a_{n-5} - a_{n-1} c_3}{c_1},\\
d_3 & = \frac{c_1 a_{n-7} - a_{n-1} c_4}{c_1}.
\end{aligned}
```
We continue in this way, computing successive rows. The table has $n+1$ rows, with trailing zeros omitted where convenient. The final row has only one potentially nonzero entry.

```{admonition} Key Insight
:class: tip
After treating the special cases described below, the **number of sign changes in the first column** equals the number of roots of $p(s)$ in the **open right half-plane**, counted with multiplicity. To conclude that $p(s)$ is Hurwitz, we must also rule out roots on the imaginary axis (including the origin).
```

### Properties

- We may multiply all the entries of a row by a **positive constant**.
- If the first entry of a row is **zero**, but at least one other entry in that row is nonzero, replace the first entry with $\varepsilon>0$, complete the table, and determine the signs in the limit $\varepsilon\to0^+$. This is the standard small-$\varepsilon$ procedure.
- If $p(s)$ has a root at the origin, factor out the corresponding power of $s$ first. Its exponent gives the multiplicity of the root at the origin.
- If there is a **row in which all entries are zero**, we:
  - Build the auxiliary polynomial from the preceding row, using the powers associated with that row.
  - Differentiate the auxiliary polynomial.
  - Replace the row of zeros with the coefficients of that derivative, then continue filling in the table.
- The auxiliary polynomial **divides the original polynomial** (up to a nonzero scaling factor), and its roots are also roots of the original polynomial. These roots are symmetric about the origin; they may include imaginary-axis roots.

### Exercise 1 — Zero element in the first column

Consider the polynomial:

```{math}
p(s) = s^5 + s^4+ 2s^3+ 2s^2 + 3s + 15.
```
Find the number of right-half-plane roots of $p(s)$ using the Routh table.
The first rows of the Routh table are

```{math}
\begin{array}{c|cccc}
    s^5 & 1 & 2 & 3 \\
    s^4 & 1 & 2 & 15 \\
    s^3 & 0 & -12
\end{array}
```

We replace the leading zero with $\varepsilon>0$ and continue, taking $\varepsilon\to0^+$ when determining signs:

```{math}
\begin{array}{c|cccc}
    s^5 & 1 & 2 & 3 \\
    s^4 & 1 & 2 & 15 \\
    s^3 & \varepsilon & -12 \\
    s^2 & d_1 & d_2 \\
    s^1 & e_1 \\
    s^0 & f_1
\end{array}
```

:::{admonition} Click here for the derivation of the table elements
:class: seealso, dropdown


In this case:

```{math}
d_1 = \frac{2\varepsilon+12}{\varepsilon}>0, \quad
d_2 = \frac{15\varepsilon}{\varepsilon}=15.
```

Moreover,

```{math}
e_1 = \frac{\frac{-24\varepsilon-144}{\varepsilon}-15\varepsilon}{\frac{2\varepsilon+12}{\varepsilon}} = -\frac{15\varepsilon^2+24\varepsilon+144}{2\varepsilon+12}<0.
```

Finally, we have:

```{math}
f_1 = \frac{e_1 d_2 - d_1 \cdot 0}{e_1} = \frac{e_1 d_2}{e_1} = d_2 = 15.
```

To conclude:

```{math}
\begin{array}{c|cccc}
    s^5 & 1 & 2 & 3 \\
    s^4 & 1 & 2 & 15 \\
    s^3 & \varepsilon>0 & -12 \\
    s^2 & d_1>0 & 15 \\
    s^1 & e_1<0 \\
    s^0 & f_1>0
\end{array}
```
:::

There are **two sign changes** in the first column, so $p(s)$ has **two right-half-plane roots**. Therefore, $p(s)$ is not Hurwitz, and a proper transfer function having $p(s)$ as its denominator after any pole-zero cancellations is not BIBO stable.

### Exercise 2 — Row of zeros

Consider the polynomial:

```{math}
p(s) = s^6 + s^5 - 2s^4 - 3s^3 - 7s^2 - 4s - 4.
```

Find the number of right-half-plane roots of $p(s)$.

The first rows of the Routh table are

```{math}
\begin{array}{c|cccc}
    s^6 & 1 & -2 & -7 & -4 \\
    s^5 & 1 & -3 & -4 & 0 \\
    s^4 & c_1 & c_2 & c_3 \\
    s^3 & d_1 & d_2
\end{array}
```

:::{admonition} Click here for the derivation of the table elements
:class: seealso, dropdown

Here, we denote the coefficients of $p(s)$ by $a_6,\ldots,a_0$.

```{math}
\begin{aligned}
c_1 &= \frac{a_5a_4-a_6a_3}{a_5}
     =\frac{1(-2)-1(-3)}{1}=1,\\
c_2 &= \frac{a_5a_2-a_6a_1}{a_5}
     =\frac{1(-7)-1(-4)}{1}=-3,\\
c_3 &= \frac{a_5a_0-a_6\cdot0}{a_5}
     =\frac{1(-4)-1(0)}{1}=-4,\\
d_1 &= \frac{c_1a_3-a_5c_2}{c_1}
     =\frac{1(-3)-1(-3)}{1}=0,\\
d_2 &= \frac{c_1a_1-a_5c_3}{c_1}
     =\frac{1(-4)-1(-4)}{1}=0.
\end{aligned}
```
:::
We have:

```{math}
\begin{array}{c|cccc}
    s^6 & 1 & -2 & -7 & -4 \\
    s^5 & 1 & -3 & -4 & 0 \\
    s^4 & 1 & -3 & -4 & 0 \\
    s^3 & 0 & 0
\end{array}
```

Since we obtained a row of zeros, we use the coefficients of the preceding row, $s^4$, to construct the auxiliary polynomial:

```{math}
q(s)=s^4-3s^2-4.
```

Differentiating with respect to $s$:

```{math}
q'(s) = 4s^3 - 6s.
```

We replace the zero row of the Routh table with the coefficients of $q'(s)$:

```{math}
\begin{array}{c|cccc}
    s^6 & 1 & -2 & -7 & -4 \\
    s^5 & 1 & -3 & -4 & 0 \\
    s^4 & 1 & -3 & -4 & 0 \\
    s^3 & 4 & -6 \\
    s^2 & e_1 & e_2 \\
    s^1 & f_1 \\
    s^0 & g_1
\end{array}
```
:::{admonition} Click here for the derivation of the table elements
:class: seealso, dropdown
Here,

```{math}
\begin{aligned}
e_1 &= \frac{d_1c_2-c_1d_2}{d_1}
     =\frac{4(-3)-1(-6)}4=-\frac32,\\
e_2 &= \frac{d_1c_3-c_1d_3}{d_1}
     =\frac{4(-4)-1(0)}4=-4,\\
f_1 &= \frac{e_1d_2-d_1e_2}{e_1}
     =\frac{(-3/2)(-6)-4(-4)}{-3/2}=-\frac{50}{3},\\
g_1 &= \frac{f_1e_2-e_1f_2}{f_1}
     =\frac{(-50/3)(-4)-(-3/2)(0)}{-50/3}=-4.
\end{aligned}
```

Thus, the final Routh table is:

```{math}
\begin{array}{c|cccc}
    s^6 & 1 & -2 & -7 & -4 \\
    s^5 & 1 & -3 & -4 & 0 \\
    s^4 & 1 & -3 & -4 & 0 \\
    s^3 & 4 & -6 \\
    s^2 & -3/2 & -4 \\
    s^1 & -50/3 & 0 \\
    s^0 & -4
\end{array}
```
:::

There is **one sign change** in the first column, so $p(s)$ has **one right-half-plane root**. The polynomial is not Hurwitz, and a proper transfer function having $p(s)$ as its denominator after any pole-zero cancellations is not BIBO stable.

Because the table contains a row of zeros, we can also examine the auxiliary polynomial to identify its symmetric roots:

```{math}
q(s)=s^4-3s^2-4=(s^2-4)(s^2+1).
```

Thus $p(s)$ has the roots $s=\pm2$ and $s=\pm i$, including two roots on the imaginary axis. The root $s=2$ agrees with the count of one right-half-plane root obtained from the Routh table.
