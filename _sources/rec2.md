---
title: Introduction to Control -- Recitation 2
---

# Introduction to Control -- Recitation 2

## Block Diagrams

### Basic Block

A system with transfer function $G(s)$, input $\hat{u}(s)$, and output $\hat{y}(s)$ is represented as follows:

```{figure} images/Rec2/1.png
---
width: 70%
name: fig:rec2_basic_block
---
A basic block.
```

Assuming zero initial conditions, we have

$$
    \hat{y}(s)=G(s)\hat{u}(s),
$$

and hence

$$
    G(s)=\frac{\hat{y}(s)}{\hat{u}(s)}.
$$

### Series Connection

```{figure} images/Rec2/2.png
---
width: 70%
name: fig:rec2_series
---
Two blocks connected in series.
```

We want to relate the output $\hat{y}_2(s)$ to the input $\hat{u}_1(s)$. From the first block,

```{math}
    \hat{y}_1(s)=G_1(s)\hat{u}_1(s).
```

From the second block, whose input is the output of the first block,

$$
    \begin{aligned}
        \hat{y}_2(s)&=G_2(s)\hat{y}_1(s)\\
                    &=G_2(s)G_1(s)\hat{u}_1(s).
    \end{aligned}
$$

Thus, the equivalent transfer function is

$$
    \boxed{\frac{\hat{y}_2(s)}{\hat{u}_1(s)}=G_2(s)G_1(s)}.
$$

### Parallel Connection

```{figure} images/Rec2/3.png
---
width: 70%
name: fig:rec2_parallel
---
Two blocks connected in parallel.
```

In this case, the two blocks receive the same input and their outputs are added:

$$
    \begin{aligned}
        \hat{y}(s)&=\hat{y}_1(s)+\hat{y}_2(s)\\
                  &=G_1(s)\hat{u}(s)+G_2(s)\hat{u}(s)\\
                  &=[G_1(s)+G_2(s)]\hat{u}(s).
    \end{aligned}
$$

Thus, the equivalent transfer function is

$$
    \boxed{\frac{\hat{y}(s)}{\hat{u}(s)}=G_1(s)+G_2(s)}.
$$

### Feedback Connection

Consider the negative feedback connection:

```{figure} images/Rec2/4.png
---
width: 70%
name: fig:rec2_feedback
---
Two blocks in a negative feedback connection.
```

We have

$$
    \begin{aligned}
        \hat{y}(s)&=G_1(s)\hat{e}(s)\\
                  &=G_1(s)[\hat{u}(s)-G_2(s)\hat{y}(s)].
    \end{aligned}
$$

Rearranging,

$$
    [1+G_1(s)G_2(s)]\hat{y}(s)=G_1(s)\hat{u}(s).
$$

Finally, the closed-loop transfer function is

$$
    \boxed{T(s)=\frac{\hat{y}(s)}{\hat{u}(s)}
        =\frac{G_1(s)}{1+G_1(s)G_2(s)}}.
$$

## Stability Analysis of a Closed-Loop System Using Routh's Criterion

In the following exercises, we seek asymptotic stability of the closed-loop system by requiring its characteristic polynomial to be Hurwitz. As discussed in Recitation 1, for a proper rational transfer function BIBO stability is determined by its poles after any pole-zero cancellations; transfer-function stability alone does not rule out hidden unstable modes.

### Exercise 1

Consider the following unity negative-feedback system:

```{figure} images/Rec2/Picture5.png
---
width: 70%
name: fig:rec2_feedback_ex1
---
Unity negative-feedback system with open-loop transfer function $G(s)$.
```

where

$$
    G(s)=k\frac{s+2}{s(s+5)(s^2+2s+5)}.
$$

Find the values of the real gain $k$ for which the closed-loop system is asymptotically stable.

### Solution

We compute the closed-loop transfer function:

$$
    \begin{aligned}
        T(s)&=\frac{G(s)}{1+G(s)}\\
            &=\frac{\dfrac{k(s+2)}{s(s+5)(s^2+2s+5)}}
                    {1+\dfrac{k(s+2)}{s(s+5)(s^2+2s+5)}}\\
            &=\frac{k(s+2)}{s(s+5)(s^2+2s+5)+k(s+2)}.
    \end{aligned}
$$

:::{tip}
If $G(s)=\frac{n(s)}{d(s)}$, then

$$
    T(s)=\frac{\dfrac{n(s)}{d(s)}}{1+\dfrac{n(s)}{d(s)}}
         =\frac{n(s)}{d(s)+n(s)}.
$$

For the unity negative-feedback realization considered here, using its characteristic denominator $d(s)$ before cancellations, the characteristic polynomial is $d(s)+n(s)$.
:::

Expanding the denominator, we obtain

$$
    T(s)=\frac{k(s+2)}{s^4+7s^3+15s^2+(25+k)s+2k}.
$$

The closed-loop characteristic polynomial is

$$
    p(s)=s^4+7s^3+15s^2+(25+k)s+2k.
$$

We use the Routh stability test to determine the values of $k$ for which all roots of $p(s)$ have strictly negative real parts.

$$
\begin{array}{c|ccc}
    s^4&1&15&2k\\
    s^3&7&25+k&0\\
    s^2&\dfrac{80-k}{7}&2k&0\\
    s^1&\dfrac{-k^2-43k+2000}{80-k}&0&0\\
    s^0&2k&0&0
\end{array}
$$

:::{admonition} Click here for the derivation of the table elements
:class: seealso, dropdown

The general table is

$$
\begin{array}{c|ccc}
    s^4&1&15&2k\\
    s^3&7&25+k&0\\
    s^2&b_1&b_2&0\\
    s^1&c_1&0&0\\
    s^0&d_1&0&0
\end{array}
$$

In this case,

```{math}
    b_1=\frac{7\cdot15-1\cdot(25+k)}{7}=\frac{80-k}{7},
    \qquad
    b_2=\frac{7\cdot2k-1\cdot0}{7}=2k.
```

Moreover,

$$
    \begin{aligned}
        c_1
        &=\frac{b_1(25+k)-7b_2}{b_1}\\
        &=\frac{\dfrac{80-k}{7}(25+k)-14k}{\dfrac{80-k}{7}}\\
        &=\frac{(80-k)(25+k)-98k}{80-k}\\
        &=\frac{-k^2-43k+2000}{80-k}.
    \end{aligned}
$$

Finally, assuming the preceding pivots are nonzero,

```{math}
    d_1=\frac{c_1b_2-b_1\cdot0}{c_1}=b_2=2k.
```
:::

For $p(s)$ to be Hurwitz, every entry in the first column must be strictly positive. Since the first two entries are positive, the conditions obtained from the remaining entries are as follows.

First,

$$
    \frac{80-k}{7}>0
    \quad\Longrightarrow\quad
    \boxed{k<80}.
$$

Assuming $k<80$, the denominator of the $s^1$ entry is positive. Therefore, we only need to consider its numerator:

```{math}
:label: eq:inequality
    -k^2-43k+2000>0.
```

```{figure} images/Rec2/output_(13).png
---
width: 70%
name: fig:rec2_ex1_quadratic
---
The quadratic $f(k)=-k^2-43k+2000$.
```

The values of $k$ satisfying {eq}`eq:inequality` lie strictly between the roots of the quadratic equation

$$
    -k^2-43k+2000=0.
$$

Solving,

$$
    \begin{aligned}
        k_{\pm}
        &=\frac{-43\pm\sqrt{43^2+4\cdot2000}}{2}\\
        &=\frac{-43\pm7\sqrt{201}}{2}.
    \end{aligned}
$$

Numerically, $k_-\approx-71.1211$ and $k_+\approx28.1211$. Since the parabola opens downward,

$$
    \boxed{\frac{-43-7\sqrt{201}}{2}
        <k<\frac{-43+7\sqrt{201}}{2}}.
$$

The inequalities are strict because the numerator must be strictly positive.

Finally, from the $s^0$ row,

$$
    2k>0\quad\Longrightarrow\quad\boxed{k>0}.
$$

To summarize, the three conditions are

$$
    k>0,\qquad k<80,\qquad
    \frac{-43-7\sqrt{201}}{2}<k<\frac{-43+7\sqrt{201}}{2}.
$$

We take the intersection of these intervals.

```{figure} images/Rec2/inequalities1.png
---
width: 70%
name: fig:rec2_ex1_intervals
---
Intersection of the stability inequalities. The endpoints of the resulting stability interval are excluded.
```

Therefore, the closed-loop system is asymptotically stable for

$$
    \boxed{0<k<\frac{-43+7\sqrt{201}}{2}}.
$$

The upper bound is approximately $28.1211$.

At $k=0$ the characteristic polynomial has a root at the origin, and at $k=k_+$ the Routh table has a row of zeros and the characteristic polynomial has a pair of roots on the imaginary axis. Neither endpoint is asymptotically stable.

:::{note}
At $k=0$, the transfer function from reference to output reduces to $T(s)=0$. Although this particular transfer function is BIBO stable, the characteristic polynomial still has a root at the origin. Hence this does not establish asymptotic stability of the feedback system.
:::

### Exercise 2

Consider the following unity negative-feedback system:

```{figure} images/Rec2/Picture6.png
---
width: 70%
name: fig:rec2_feedback_ex2
---
Unity negative-feedback system with open-loop transfer function $G(s)$.
```

The open-loop transfer function is

$$
    G(s)=\frac{k}{s(s^2+s+1)(s+2)}.
$$

For which values of the real gain $k$ is the closed-loop system asymptotically stable?

### Solution

The closed-loop transfer function is

$$
    \begin{aligned}
        T(s)&=\frac{G(s)}{1+G(s)}\\
            &=\frac{k}{s(s^2+s+1)(s+2)+k}.
    \end{aligned}
$$

The characteristic polynomial is

$$
    p(s)=s^4+3s^3+3s^2+2s+k.
$$

We use the Routh stability test:

$$
\begin{array}{c|ccc}
    s^4&1&3&k\\
    s^3&3&2&0\\
    s^2&\dfrac{7}{3}&k&0\\
    s^1&\dfrac{14-9k}{7}&0&0\\
    s^0&k&0&0
\end{array}
$$

:::{admonition} Click here for the derivation of the table elements
:class: seealso, dropdown

The general table is

$$
\begin{array}{c|ccc}
    s^4&1&3&k\\
    s^3&3&2&0\\
    s^2&b_1&b_2&0\\
    s^1&c_1&0&0\\
    s^0&d_1&0&0
\end{array}
$$

In this case,

```{math}
    b_1=\frac{3\cdot3-1\cdot2}{3}=\frac{7}{3},
    \qquad b_2=\frac{3k-1\cdot0}{3}=k.
```

Moreover,

$$
    \begin{aligned}
        c_1&=\frac{b_1\cdot2-3b_2}{b_1}\\
            &=\frac{\dfrac73\cdot2-3k}{\dfrac73}\\
            &=\frac{14-9k}{7}.
    \end{aligned}
$$

Finally, assuming the preceding pivots are nonzero,

```{math}
    d_1=\frac{c_1b_2-b_1\cdot0}{c_1}=b_2=k.
```
:::

Since the first three entries of the first column are positive, the remaining entries must be strictly positive as well.

From the $s^1$ row,

$$
    \frac{14-9k}{7}>0
    \quad\Longleftrightarrow\quad
    2-\frac97k>0
    \quad\Longrightarrow\quad
    k<\frac{14}{9}.
$$

From the $s^0$ row,

$$
    k>0.
$$

Combining these inequalities, the closed-loop system is asymptotically stable for

$$
    \boxed{0<k<\frac{14}{9}}.
$$

As in Exercise 1, neither endpoint is included: at $k=0$, $p(s)$ has a root at the origin, and at $k=14/9$ it has a pair of imaginary-axis roots.

## Exercise — Block Diagrams

Find the transfer function from input $u$ to output $y$ of the following block diagram:

```{figure} images/Rec2/Picture7.png
---
width: 70%
name: fig:rec2_ex3_original
---
The original block diagram.
```

## Solution

We recognize three familiar structures in the diagram: two negative feedback loops and a parallel connection.

```{figure} images/Rec2/Picture8.png
---
width: 70%
name: fig:rec2_ex3_structures
---
Identifying the feedback loops and the parallel connection.
```

We replace each connection with its equivalent transfer function, starting with the inner negative feedback loop containing $G_1$ and $H_1$:

$$
    \frac{G_1(s)}{1+G_1(s)H_1(s)}.
$$

```{figure} images/Rec2/Picture9.png
---
width: 70%
name: fig:rec2_ex3_inner
---
Reduction of the inner negative feedback loop.
```

Continuing with the parallel connection, we obtain the equivalent transfer function

$$
    G_2(s)+G_3(s).
$$

```{figure} images/Rec2/Picture10.png
---
width: 70%
name: fig:rec2_ex3_parallel
---
Reduction of the parallel connection.
```

The equivalent inner feedback block and the equivalent parallel block are now connected in series, so

$$
    G(s)=\frac{G_1(s)}{1+G_1(s)H_1(s)}[G_2(s)+G_3(s)].
$$

```{figure} images/Rec2/Picture11.png
---
width: 70%
name: fig:rec2_ex3_series
---
Reduction to a single negative feedback loop.
```

The remaining outer negative feedback loop consists of the forward transfer function $G(s)$ and the feedback transfer function $H_2(s)$. For compactness, we omit the argument $s$ in the following algebra.

$$
    \begin{aligned}
        T(s)&=\frac{G}{1+GH_2}\\
            &=\frac{\dfrac{G_1(G_2+G_3)}{1+G_1H_1}}
                    {1+\dfrac{H_2G_1(G_2+G_3)}{1+G_1H_1}}\\
            &=\frac{G_1(G_2+G_3)}
                    {1+G_1H_1+G_1H_2(G_2+G_3)}.
    \end{aligned}
$$

Hence the required transfer function from the input to the output is

$$
    \boxed{
        \frac{\hat{y}(s)}{\hat{u}(s)}
        =\frac{G_1(s)[G_2(s)+G_3(s)]}
        {1+G_1(s)\big(H_1(s)+H_2(s)[G_2(s)+G_3(s)]\big)}
    }.
$$
