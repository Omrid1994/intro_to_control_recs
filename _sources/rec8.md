---
title: Introduction to Control -- Recitation 8
---

# Introduction to Control -- Recitation 8

## LTI Systems

### Introduction to the State-Space Representation

Consider the following series LC circuit, with input voltage $u(t)$ and measured output $y(t)=i_L(t)$.

```{figure} images/Rec8/lc_state_space.png
---
width: 85%
name: fig:r8_lc_circuit
---
Series LC circuit, viewed as a dynamical system with voltage input and current output.
```

Here, $C_{\mathrm{cap}}>0$ denotes the capacitance, $L>0$ the inductance, $v_C(t)$ the voltage across the capacitor, and $i_L(t)$ the current through the inductor.

Suppose that we know the input $u(t)$ for $t\geq t_0$. What additional information do we need in order to determine the future behavior of the circuit? We need to know the capacitor voltage and the inductor current at time $t_0$. These two quantities describe the energy stored in the circuit and determine its internal state.

By Kirchhoff's voltage law,

$$
    u(t)=v_C(t)+L\frac{\mathrm{d}i_L(t)}{\mathrm{d}t}.
$$

Moreover, from the capacitor equation,

$$
    i_L(t)=C_{\mathrm{cap}}\frac{\mathrm{d}v_C(t)}{\mathrm{d}t}.
$$

Rearranging these two equations, we obtain

$$
\begin{aligned}
    \frac{\mathrm{d}v_C(t)}{\mathrm{d}t}
        &=\frac{1}{C_{\mathrm{cap}}}i_L(t),\\
    \frac{\mathrm{d}i_L(t)}{\mathrm{d}t}
        &=-\frac{1}{L}v_C(t)+\frac{1}{L}u(t).
\end{aligned}
$$

We define the state vector

$$
    x(t)=
    \begin{bmatrix}x_1(t)\\x_2(t)\end{bmatrix}
    =\begin{bmatrix}v_C(t)\\i_L(t)\end{bmatrix}.
$$

With these state variables, the differential equations become

$$
\begin{aligned}
    \dot{x}_1(t)&=\frac{1}{C_{\mathrm{cap}}}x_2(t),\\
    \dot{x}_2(t)&=-\frac{1}{L}x_1(t)+\frac{1}{L}u(t).
\end{aligned}
$$

Writing the equations in matrix form,

$$
    \begin{bmatrix}\dot{x}_1(t)\\\dot{x}_2(t)\end{bmatrix}
    =
    \underbrace{\begin{bmatrix}
      0&1/C_{\mathrm{cap}}\\-1/L&0
    \end{bmatrix}}_{A}
    \begin{bmatrix}x_1(t)\\x_2(t)\end{bmatrix}
    +
    \underbrace{\begin{bmatrix}0\\1/L\end{bmatrix}}_{B}u(t).
$$

We still need an equation for the output. Since our measured quantity is the inductor current,

$$
    y(t)=i_L(t)=x_2(t)
        =\underbrace{\begin{bmatrix}0&1\end{bmatrix}}_{C}x(t)
        +\underbrace{0}_{D}u(t).
$$

This is the state-space representation of the LC circuit.

### General State-Space Representation

In general, a continuous-time linear time-invariant (LTI) system is represented by

```{math}
:label: eq:state_space
\begin{aligned}
    \dot{x}(t)&=Ax(t)+Bu(t),\\
    y(t)&=Cx(t)+Du(t).
\end{aligned}
```

Here,

- $x(t)\in\mathbb{R}^n$ is the state vector, describing the internal state of the system.
- $u(t)\in\mathbb{R}^m$ is the input vector.
- $y(t)\in\mathbb{R}^p$ is the output vector.

The state at a given time, together with the subsequent input, determines the future evolution of the system.

| Matrix | Dimensions | Role |
|---|---|---|
| $A$ | $n\times n$ | Specifies the influence of the state on its own rate of change. |
| $B$ | $n\times m$ | Specifies how the input affects the rate of change of the state. |
| $C$ | $p\times n$ | Specifies which linear combinations of the states are measured. |
| $D$ | $p\times m$ | Specifies the direct influence of the input on the output. |

```{figure} images/Rec8/state_space_block_diagram.png
---
width: 90%
name: fig:r8_state_space_block
---
General LTI state-space representation. The integrator generates the state $x(t)$ from its derivative $\dot{x}(t)$, starting at $x(0)$.
```

For the LC circuit, we have two state variables, one input, and one output. Thus, $n=2$, $m=p=1$.

### From State Space to the Transfer Function

Recall that, under zero initial conditions, the transfer function associated with {eq}`eq:state_space` is

$$
    \boxed{G(s)=C(sI_n-A)^{-1}B+D}.
$$

For a SISO system, $G(s)=\hat{y}(s)/\hat{u}(s)$.

:::{admonition} Remark — Inverse of a $2\times 2$ Matrix

For a nonsingular $2\times 2$ matrix (i.e., $ad-bc\neq 0$), recall that

$$
    \boxed{
    \begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}
    =\frac{1}{ad-bc}
    \begin{bmatrix}d&-b\\-c&a\end{bmatrix}.
    }
$$
:::

#### Exercise — The Transfer Function of the LC Circuit

For the circuit in {numref}`fig:r8_lc_circuit`:

1. Compute the transfer function $G(s)$ using the state-space matrices.
2. Find the poles of $G(s)$.
3. Compute the eigenvalues of $A$ and compare them with the poles of $G(s)$.

#### Solution

**1. Computing the transfer function**

From the state-space representation of the circuit,

$$
    A=\begin{bmatrix}0&1/C_{\mathrm{cap}}\\-1/L&0\end{bmatrix},
    \quad B=\begin{bmatrix}0\\1/L\end{bmatrix},
    \quad C=\begin{bmatrix}0&1\end{bmatrix},
    \quad D=0.
$$

First,

$$
    sI_2-A=\begin{bmatrix}s&-1/C_{\mathrm{cap}}\\1/L&s\end{bmatrix}.
$$

Taking the inverse,

$$
    (sI_2-A)^{-1}
    =\frac{1}{s^2+\dfrac{1}{LC_{\mathrm{cap}}}}
    \begin{bmatrix}s&1/C_{\mathrm{cap}}\\-1/L&s\end{bmatrix}.
$$

Substituting into the formula for $G(s)$,

$$
\begin{aligned}
    G(s)
    &=C(sI_2-A)^{-1}B\\
    &=\frac{1}{s^2+\dfrac{1}{LC_{\mathrm{cap}}}}
      \begin{bmatrix}0&1\end{bmatrix}
      \begin{bmatrix}s&1/C_{\mathrm{cap}}\\-1/L&s\end{bmatrix}
      \begin{bmatrix}0\\1/L\end{bmatrix}\\
    &=\frac{1}{s^2+\dfrac{1}{LC_{\mathrm{cap}}}}
      \begin{bmatrix}-1/L&s\end{bmatrix}
      \begin{bmatrix}0\\1/L\end{bmatrix}.
\end{aligned}
$$

Thus,

$$
    \boxed{G(s)=\frac{s/L}{s^2+\dfrac{1}{LC_{\mathrm{cap}}}}}.
$$

**2. Poles of the transfer function**

The poles are the roots of the denominator:

$$
    s^2+\frac{1}{LC_{\mathrm{cap}}}=0
    \quad\Longrightarrow\quad
    \boxed{s_{1,2}=\pm j\frac{1}{\sqrt{LC_{\mathrm{cap}}}}}.
$$

**3. Eigenvalues of the state matrix**

The eigenvalues of $A$ are the roots of its characteristic polynomial:

$$
\begin{aligned}
    \det(\lambda I_2-A)
    &=\det\begin{bmatrix}\lambda&-1/C_{\mathrm{cap}}\\1/L&\lambda\end{bmatrix}\\
    &=\lambda^2+\frac{1}{LC_{\mathrm{cap}}}.
\end{aligned}
$$

Therefore,

$$
    \boxed{\lambda_{1,2}=\pm j\frac{1}{\sqrt{LC_{\mathrm{cap}}}}}.
$$

In this example, the poles of $G(s)$ coincide with the eigenvalues of $A$.

:::{admonition} Remark — Are the poles always the eigenvalues?

Recall that

$$
    (sI_n-A)^{-1}=\frac{\operatorname{adj}(sI_n-A)}{\det(sI_n-A)}.
$$

Thus, the possible poles of $G(s)=C(sI_n-A)^{-1}B+D$ are the roots of $\det(sI_n-A)$, i.e., the eigenvalues of $A$. However, some of these factors may cancel in the transfer function. In general,

$$
    \boxed{\{\text{poles of }G(s)\}\subseteq\sigma(A)}.
$$

Here, $\sigma(A)$ denotes the set of eigenvalues of $A$. We will encounter an example in which the inclusion is strict.
:::

### State-Space Representation of a Feedback System

Recall the negative feedback connection of a controller $C(s)$ and a plant $P(s)$.

```{figure} images/Rec8/feedback_state_space.png
---
width: 100%
name: fig:r8_feedback_realization
---
A negative-feedback connection: transfer-function representation (top) and state-space representation of the individual blocks (bottom).
```

The controller and plant may each be represented as an individual state-space system:

$$
\begin{aligned}
    \dot{x}_c&=A_c x_c+B_c e, &
    u&=C_c x_c+D_c e,\\
    \dot{x}_p&=A_p x_p+B_p u, &
    y&=C_p x_p+D_p u.
\end{aligned}
$$

Together with $e=r-y$, these equations describe the feedback connection (assuming it is well-posed). For a dynamic controller, the combined state consists of both the plant and controller states. A static controller does not introduce an additional state.

#### Exercise — Proportional and Integral Controllers

Find a state-space representation for each of the following SISO controllers:

1. A proportional controller $C(s)=k$.
2. An integral controller $C(s)=1/s$.

#### Solution

**1. Proportional controller**

The relation between the input and output of the controller is

$$
    u(t)=ke(t).
$$

There is no internal state: the output depends directly on the current value of the input. Hence, the proportional controller is described solely by

$$
    \boxed{D_c=k}.
$$

**2. Integral controller**

From $C(s)=1/s$, assuming zero initial conditions,

$$
    u(t)=\int_0^t e(\tau)\,\mathrm{d}\tau.
$$

We choose the controller state $x_c(t)=u(t)$. Differentiating,

$$
\begin{aligned}
    \dot{x}_c(t)&=e(t),\\
    u(t)&=x_c(t).
\end{aligned}
$$

Therefore,

$$
    \boxed{A_c=0,\quad B_c=1,\quad C_c=1,\quad D_c=0}.
$$

Unlike the proportional controller, the integral controller has an internal state.

#### Exercise — Closed-Loop State-Space Representation of the LC Circuit

Consider the LC circuit from {numref}`fig:r8_lc_circuit` as the plant in a unity negative-feedback connection.

```{figure} images/Rec8/lc_feedback_controllers.png
---
width: 95%
name: fig:r8_lc_feedback
---
The same LC plant connected to a proportional controller (top) and an integral controller (bottom).
```

Find the closed-loop state-space representation, with reference input $r(t)$ and output $y(t)=i_L(t)$, for each of the two controllers:

1. $C(s)=k$.
2. $C(s)=1/s$ (unity integral gain, in consistent units).

#### Solution

The state-space equations of the plant are

$$
\begin{aligned}
    \dot{x}_1(t)&=\frac{1}{C_{\mathrm{cap}}}x_2(t),\\
    \dot{x}_2(t)&=-\frac{1}{L}x_1(t)+\frac{1}{L}u(t),\\
    y(t)&=x_2(t).
\end{aligned}
$$

**1. Proportional controller**

From the previous exercise and the feedback connection,

$$
    u(t)=ke(t)=k[r(t)-y(t)]=k[r(t)-x_2(t)].
$$

Substituting into the state equations of the plant,

$$
\begin{aligned}
    \dot{x}_1(t)&=\frac{1}{C_{\mathrm{cap}}}x_2(t),\\
    \dot{x}_2(t)
    &=-\frac{1}{L}x_1(t)+\frac{k}{L}[r(t)-x_2(t)]\\
    &=-\frac{1}{L}x_1(t)-\frac{k}{L}x_2(t)+\frac{k}{L}r(t).
\end{aligned}
$$

There is no additional controller state, so the closed-loop state is still $x(t)=[x_1(t)\;x_2(t)]^\top$.

The closed-loop representation is

$$
\boxed{\begin{aligned}
    \dot{x}(t)&=
      \begin{bmatrix}0&1/C_{\mathrm{cap}}\\-1/L&-k/L\end{bmatrix}x(t)
      +\begin{bmatrix}0\\k/L\end{bmatrix}r(t),\\
    y(t)&=\begin{bmatrix}0&1\end{bmatrix}x(t).
\end{aligned}}
$$

Equivalently,

$$
\begin{aligned}
    A_{\mathrm{cl}}&=\begin{bmatrix}0&1/C_{\mathrm{cap}}\\-1/L&-k/L\end{bmatrix},
    & B_{\mathrm{cl}}&=\begin{bmatrix}0\\k/L\end{bmatrix},\\
    C_{\mathrm{cl}}&=\begin{bmatrix}0&1\end{bmatrix},
    & D_{\mathrm{cl}}&=0.
\end{aligned}
$$

**2. Integral controller**

The controller is dynamic, with

$$
\begin{aligned}
    \dot{x}_c(t)&=e(t)=r(t)-x_2(t),\\
    u(t)&=x_c(t).
\end{aligned}
$$

Substituting into the plant equations,

$$
\begin{aligned}
    \dot{x}_1(t)&=\frac{1}{C_{\mathrm{cap}}}x_2(t),\\
    \dot{x}_2(t)&=-\frac{1}{L}x_1(t)+\frac{1}{L}x_c(t),\\
    \dot{x}_c(t)&=-x_2(t)+r(t).
\end{aligned}
$$

We use the augmented state vector

$$
    z(t)=\begin{bmatrix}x_1(t)\\x_2(t)\\x_c(t)\end{bmatrix}.
$$

Writing the equations in matrix form gives

$$
\boxed{\begin{aligned}
    \dot{z}(t)&=
      \begin{bmatrix}
      0&1/C_{\mathrm{cap}}&0\\
      -1/L&0&1/L\\
      0&-1&0
      \end{bmatrix}z(t)
      +\begin{bmatrix}0\\0\\1\end{bmatrix}r(t),\\
    y(t)&=\begin{bmatrix}0&1&0\end{bmatrix}z(t).
\end{aligned}}
$$

Thus,

$$
\begin{aligned}
    A_{\mathrm{cl}}&=\begin{bmatrix}
      0&1/C_{\mathrm{cap}}&0\\
      -1/L&0&1/L\\
      0&-1&0
      \end{bmatrix},
    & B_{\mathrm{cl}}&=\begin{bmatrix}0\\0\\1\end{bmatrix},\\
    C_{\mathrm{cl}}&=\begin{bmatrix}0&1&0\end{bmatrix},
    & D_{\mathrm{cl}}&=0.
\end{aligned}
$$

Notice the difference: the proportional feedback system has two states, whereas the integral feedback system has three states.

### Solution of an LTI System

Recall the solution of {eq}`eq:state_space`:

$$
\boxed{x(t)=
    \underbrace{e^{At}x(0)}_{\text{Zero-input response}}+
    \underbrace{\int_0^t e^{A(t-\tau)}Bu(\tau)\,\mathrm{d}\tau}_{\text{Zero-state response}}}.
$$

The output is obtained by substituting $x(t)$ into $y(t)=Cx(t)+Du(t)$:

$$
    y(t)=Ce^{At}x(0)+C\int_0^t e^{A(t-\tau)}Bu(\tau)\,\mathrm{d}\tau+Du(t).
$$

The first term in the state solution describes the response to the initial condition with zero input. The second describes the response to the input with zero initial condition.

#### Computing the Matrix Exponential

The matrix exponential is defined by

$$
    e^{At}=I_n+At+\frac{A^2t^2}{2!}+\frac{A^3t^3}{3!}+\cdots.
$$

Suppose that $A$ is diagonalizable, with eigenvalues $\lambda_1,\ldots,\lambda_n$ and corresponding linearly independent eigenvectors $v_1,\ldots,v_n$.

Then

$$
    A=T\Lambda T^{-1},
$$

where

$$
    T=\begin{bmatrix}v_1&\cdots&v_n\end{bmatrix},
    \qquad
    \Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_n).
$$

Consequently,

$$
    \boxed{e^{At}=Te^{\Lambda t}T^{-1}},
    \qquad
    e^{\Lambda t}=
       \begin{bmatrix}
          e^{\lambda_1t}&&0\\
          &\ddots&\\
          0&&e^{\lambda_nt}
       \end{bmatrix}.
$$

To compute the matrix exponential of a diagonalizable matrix:

1. Find the eigenvalues of $A$ and construct $\Lambda$.
2. Find a corresponding basis of eigenvectors and construct $T$ in the same order.
3. Compute $Te^{\Lambda t}T^{-1}$.

For the homogeneous system $\dot{x}=Ax$, let $c=T^{-1}x(0)$, where $c_i$ is the $i$-th entry of $c$. Then

$$
\begin{aligned}
    x_h(t)&=e^{At}x(0)\\
          &=Te^{\Lambda t}T^{-1}x(0)\\
          &=Te^{\Lambda t}c\\
          &=\sum_{i=1}^n c_i e^{\lambda_i t}v_i.
\end{aligned}
$$

In other words, the homogeneous response is a combination of modes:

$$
    \boxed{x_h(t)=\sum_{i=1}^n c_i e^{\lambda_i t}v_i}.
$$

The eigenvalues determine the time dependence of the modes, the eigenvectors determine their directions (or complex spatial structure), and the initial condition determines the modal coefficients.

#### Exercise — Time Response of the LC Circuit

Consider the open-loop LC circuit with $L=1\,\mathrm{H}$, $C_{\mathrm{cap}}=1\,\mathrm{F}$, initial state $x(0)=[v_0\;i_0]^\top$, and constant input voltage $u(t)=u_0$ for $t\geq0$.

1. Compute $e^{At}$ using eigendecomposition.
2. Find the state and output for zero input.
3. Find the state and output for the constant input $u_0$.

#### Solution

For these component values,

$$
    A=\begin{bmatrix}0&1\\-1&0\end{bmatrix},\qquad
    B=\begin{bmatrix}0\\1\end{bmatrix}.
$$

**1. Matrix exponential**

The eigenvalues and corresponding eigenvectors are

$$
    \lambda_1=j,\quad v_1=\begin{bmatrix}1\\j\end{bmatrix},
    \qquad
    \lambda_2=-j,\quad v_2=\begin{bmatrix}1\\-j\end{bmatrix}.
$$

Therefore,

$$
    T=\begin{bmatrix}1&1\\j&-j\end{bmatrix},
    \quad
    T^{-1}=\frac{1}{2}\begin{bmatrix}1&-j\\1&j\end{bmatrix},
    \quad
    \Lambda=\begin{bmatrix}j&0\\0&-j\end{bmatrix}.
$$

Substitution yields

$$
\begin{aligned}
    e^{At}
    &=\frac{1}{2}\begin{bmatrix}1&1\\j&-j\end{bmatrix}
        \begin{bmatrix}e^{jt}&0\\0&e^{-jt}\end{bmatrix}
        \begin{bmatrix}1&-j\\1&j\end{bmatrix}\\
    &=\frac{1}{2}\begin{bmatrix}
        e^{jt}+e^{-jt}&-j(e^{jt}-e^{-jt})\\
        j(e^{jt}-e^{-jt})&e^{jt}+e^{-jt}
        \end{bmatrix}.
\end{aligned}
$$

Using Euler's formula,

$$
    \boxed{e^{At}=\begin{bmatrix}
      \cos t&\sin t\\-\sin t&\cos t
    \end{bmatrix}}.
$$

Although we used complex eigenvectors, the matrix exponential is real, as expected.

**2. Zero-input response**

For $u_0=0$,

$$
\begin{aligned}
    x_h(t)
        &=e^{At}x(0)\\
        &=\begin{bmatrix}\cos t&\sin t\\-\sin t&\cos t\end{bmatrix}
          \begin{bmatrix}v_0\\i_0\end{bmatrix}\\
        &=\begin{bmatrix}v_0\cos t+i_0\sin t\\-v_0\sin t+i_0\cos t\end{bmatrix}.
\end{aligned}
$$

The output is the second state,

$$
    y_h(t)=-v_0\sin t+i_0\cos t.
$$

The state and output oscillate indefinitely for any nonzero initial state.

**3. Constant input**

The zero-state component is

$$
\begin{aligned}
    x_{\mathrm{zs}}(t)
    &=\int_0^t e^{A(t-\tau)}Bu_0\,\mathrm{d}\tau\\
    &=u_0\int_0^t
      \begin{bmatrix}\sin(t-\tau)\\\cos(t-\tau)\end{bmatrix}\mathrm{d}\tau\\
    &=u_0\begin{bmatrix}1-\cos t\\\sin t\end{bmatrix}.
\end{aligned}
$$

Adding the zero-input and zero-state components, we obtain

$$
    \boxed{x(t)=
      \begin{bmatrix}
          v_0\cos t+i_0\sin t+u_0(1-\cos t)\\
          -v_0\sin t+i_0\cos t+u_0\sin t
      \end{bmatrix}}.
$$

The output is

$$
    \boxed{y(t)=(u_0-v_0)\sin t+i_0\cos t}.
$$

For a constant input voltage, the state oscillates around the equilibrium $x_{\mathrm{eq}}=[u_0\;0]^\top$ unless initialized exactly at that equilibrium.

### Asymptotic Stability

Consider the homogeneous LTI system

$$
    \dot{x}=Ax,\qquad x(t)=e^{At}x(0).
$$

```{prf:theorem}
:label: thm:r8_asymptotic_stability

The equilibrium $x=0$ of the system $\dot{x}=Ax$ is asymptotically stable if and only if $A$ is a Hurwitz matrix, i.e.,

$$
    \boxed{\operatorname{Re}(\lambda)<0\quad\text{for all }\lambda\in\sigma(A)}.
$$
```

For diagonalizable $A$, the result follows naturally from the modal representation derived above:

$$
    x(t)=\sum_{i=1}^n c_i e^{\lambda_i t}v_i.
$$

If $\operatorname{Re}(\lambda_i)<0$ for every $i$, then $e^{At}$ is uniformly bounded and every exponential mode tends to zero. The uniform bound ensures Lyapunov stability, and

$$
    x(t)\xrightarrow[t\to\infty]{}0
    \quad\text{for every }x(0).
$$

Conversely, if an eigenvalue has a nonnegative real part, a nondecaying or growing mode can be excited by a suitable initial condition (using a real combination of conjugate modes when necessary). Hence, convergence to zero for every initial condition is impossible.

:::{note}
Asymptotic stability concerns the homogeneous system ($u=0$). A Hurwitz state matrix does not imply that $x(t)$ converges to zero under an arbitrary nonzero input. For example, under a constant input $\bar{u}$, the steady state of a Hurwitz LTI system is $-A^{-1}B\bar{u}$, which need not be zero.
:::

#### Exercise — Stability of the Open- and Closed-Loop LC Systems

For the LC circuit and its two feedback connections, determine whether the homogeneous systems are asymptotically stable.

#### Solution

**1. Open-loop LC circuit**

As calculated previously,

$$
    \lambda_{1,2}=\pm j\frac{1}{\sqrt{LC_{\mathrm{cap}}}}.
$$

Both eigenvalues lie on the imaginary axis and are distinct, so the zero-input state oscillates without decay. The system is not asymptotically stable.

**2. Proportional feedback**

We use the closed-loop matrix derived earlier:

$$
    A_{\mathrm{cl}}=\begin{bmatrix}
      0&1/C_{\mathrm{cap}}\\-1/L&-k/L
    \end{bmatrix}.
$$

Its characteristic polynomial is

$$
\begin{aligned}
    \det(sI_2-A_{\mathrm{cl}})
    &=\det\begin{bmatrix}s&-1/C_{\mathrm{cap}}\\1/L&s+k/L\end{bmatrix}\\
    &=s^2+\frac{k}{L}s+\frac{1}{LC_{\mathrm{cap}}}.
\end{aligned}
$$

Since $L,C_{\mathrm{cap}}>0$, the second-order polynomial is Hurwitz if and only if $k>0$. Hence,

$$
    \boxed{k>0}.
$$

The proportional controller introduces damping: a positive gain causes the homogeneous state to converge to the origin.

**3. Integral feedback**

For the integral controller, the closed-loop characteristic polynomial is

$$
\begin{aligned}
    \det(sI_3-A_{\mathrm{cl}})
    &=\det\begin{bmatrix}
      s&-1/C_{\mathrm{cap}}&0\\
      1/L&s&-1/L\\
      0&1&s
    \end{bmatrix}\\
    &=s\left(s^2+\frac{1}{LC_{\mathrm{cap}}}+\frac{1}{L}\right).
\end{aligned}
$$

Thus,

$$
    \boxed{\lambda_1=0,\qquad
    \lambda_{2,3}=\pm j\sqrt{\frac{1}{LC_{\mathrm{cap}}}+\frac{1}{L}}}.
$$

The system is not asymptotically stable. There is a mode at the origin as well as an undamped oscillatory pair.

:::{admonition} Remark — Physical Interpretation of Proportional and Integral Feedback
:class: seealso, dropdown

**1. Proportional feedback**

A constant controller gain $C(s)=k$ does not mean a constant applied voltage. Recall that the measured output is the current $i_L(t)$. For the homogeneous system ($r(t)=0$),

$$
    u(t)=k[r(t)-i_L(t)]=-ki_L(t).
$$

Substituting into Kirchhoff's voltage law,

$$
\begin{aligned}
    L\dot{i}_L(t)+v_C(t)&=u(t)\\
    &=-ki_L(t),
\end{aligned}
$$

we obtain

$$
    \boxed{L\dot{i}_L(t)+ki_L(t)+v_C(t)=0.}
$$

This is exactly the equation of a series RLC circuit with resistance $R=k$. **The proportional controller behaves like a resistor in series with the LC circuit.**

Indeed, the energy stored in the LC circuit is

$$
    E(t)=\frac{1}{2}Li_L^2(t)+\frac{1}{2}C_{\mathrm{cap}}v_C^2(t).
$$

Using the circuit equations,

$$
\begin{aligned}
    \dot E(t)
    &=Li_L(t)\dot{i}_L(t)+C_{\mathrm{cap}}v_C(t)\dot v_C(t)\\
    &=i_L(t)[L\dot{i}_L(t)+v_C(t)]\\
    &=u(t)i_L(t).
\end{aligned}
$$

Under proportional feedback,

$$
    \boxed{\dot E(t)=-ki_L^2(t)\leq 0,\qquad k>0.}
$$

Thus, a positive proportional gain in the negative-feedback loop extracts energy from the circuit, just as a resistor does. The circuit may still oscillate, but any oscillations decay with time. This explains why the closed-loop system is asymptotically stable for every $k>0$.

**2. Integral feedback**

Write the integral controller as $C(s)=K_I/s$, where $K_I>0$ and $K_I=1$ in our exercise. For the homogeneous system,

$$
    u(t)=u(0)-K_I\int_0^t i_L(\tau)\,\mathrm{d}\tau.
$$

Recall that integrating current over time gives the transferred electric charge. Thus, whereas the proportional controller produces a voltage proportional to the instantaneous current, the integral controller produces a voltage change proportional to the transferred charge.

Differentiating,

$$
    \dot u(t)=-K_I i_L(t).
$$

Define an equivalent capacitor voltage $v_{\mathrm{eq}}(t)=-u(t)$. Then

$$
    i_L(t)=\frac{1}{K_I}\dot v_{\mathrm{eq}}(t).
$$

This is precisely the constitutive equation of a capacitor of capacitance

$$
    \boxed{C_{\mathrm{eq}}=\frac{1}{K_I}.}
$$

Moreover, Kirchhoff's voltage law becomes

$$
    L\dot i_L(t)+v_C(t)+v_{\mathrm{eq}}(t)=0.
$$

**The integral controller behaves like an additional capacitor in series with the LC circuit.** Unlike a resistor, a capacitor does not dissipate energy; it stores and releases it.

The natural frequency of the equivalent circuit is therefore

$$
    \omega_I=\sqrt{\frac{1/C_{\mathrm{cap}}+1/C_{\mathrm{eq}}}{L}}
            =\sqrt{\frac{1}{LC_{\mathrm{cap}}}+\frac{K_I}{L}}.
$$

For $K_I=1$, this is exactly the frequency obtained from the eigenvalue analysis above. The oscillations do not decay.

The zero eigenvalue also has a physical interpretation: the two capacitor voltages may balance each other while the current is zero. Consequently, the closed-loop system may remain at a nonzero equilibrium.

These equivalences describe the homogeneous closed-loop dynamics; the resistor and the additional capacitor are emulated by the controllers, rather than physically added to the circuit.
:::

#### The transfer function of the integral feedback system

From the previous recitations, the closed-loop transfer function from reference to output is

$$
\begin{aligned}
    T(s)
    &=\frac{C(s)P(s)}{1+C(s)P(s)}\\
    &=\frac{\dfrac{1}{s}\dfrac{s/L}{s^2+1/(LC_{\mathrm{cap}})}}
            {1+\dfrac{1}{s}\dfrac{s/L}{s^2+1/(LC_{\mathrm{cap}})}}\\
    &=\frac{1/L}{s^2+\dfrac{1}{LC_{\mathrm{cap}}}+\dfrac{1}{L}}.
\end{aligned}
$$

The eigenvalue at zero does not appear as a pole of $T(s)$ because of the pole-zero cancellation at $s=0$ in the loop gain. The other two eigenvalues are poles of $T(s)$.

In particular, the state-space representation has three states, while the transfer function is second-order. This is a concrete example showing that not every eigenvalue of the state matrix necessarily appears as a pole of the transfer function.

### Interactive Demonstration — LC Circuit and Feedback

Compare the open-loop LC circuit, proportional feedback, and integral feedback. The demonstration uses $L=1\,\mathrm{H}$ and $C_{\mathrm{cap}}=1\,\mathrm{F}$ and shows the homogeneous response (zero applied input or reference). Change the initial states and the proportional gain to see how the eigenvalues determine the behavior of the system.

```{raw} html
<p><a href="_static/rec8/lc_feedback.html" target="_blank" rel="noopener">Open the interactive demonstration in a full browser tab</a></p>
<iframe src="_static/rec8/lc_feedback.html" title="LC circuit and feedback: eigenvalues, state trajectory, and time response" width="100%" height="1200" style="width:100%;border:0;display:block;" loading="lazy" onload="try{const el=this;const d=el.contentDocument;const lab=d.querySelector('.lab');const resize=()=>{el.style.height=Math.ceil(lab.getBoundingClientRect().height+4)+'px';};resize();new ResizeObserver(resize).observe(lab);}catch(e){}"></iframe>
```

### Relationship Between Asymptotic Stability and BIBO Stability

```{prf:proposition}
:label: prop:r8_asymptotic_bibo

If an LTI state-space system is asymptotically stable, its transfer function is BIBO stable.
```

Asymptotic stability implies that every eigenvalue of $A$ lies in the open left half-plane. Since all poles of $G(s)=C(sI-A)^{-1}B+D$ are eigenvalues of $A$, every pole of $G(s)$ also lies in the open left half-plane.

Therefore, the proper rational transfer function is BIBO stable.

:::{admonition} Alternative proof using the state-space solution
:class: seealso, dropdown

Since $A$ is Hurwitz, constants $M,\alpha>0$ exist such that, for a compatible matrix norm,

$$
    \|e^{At}\|\leq Me^{-\alpha t},\qquad t\geq0.
$$

For diagonalizable $A$, this bound follows directly from $e^{At}=Te^{\Lambda t}T^{-1}$ and the strictly negative real parts of the eigenvalues. The same exponential bound holds for Hurwitz matrices that are not diagonalizable.

Consider zero initial conditions and a bounded input, i.e., $\|u(t)\|\leq u_{\max}$ for all $t\geq0$. Using the state-space solution,

$$
\begin{aligned}
    \|x(t)\|
    &\leq\int_0^t\|e^{A(t-\tau)}\|\,\|B\|\,\|u(\tau)\|\,\mathrm{d}\tau\\
    &\leq M\|B\|u_{\max}\int_0^t e^{-\alpha(t-\tau)}\,\mathrm{d}\tau\\
    &=\frac{M\|B\|u_{\max}}{\alpha}(1-e^{-\alpha t})\\
    &\leq\frac{M\|B\|u_{\max}}{\alpha}.
\end{aligned}
$$

Since $y(t)=Cx(t)+Du(t)$, we have

$$
\begin{aligned}
    \|y(t)\|&\leq\|C\|\,\|x(t)\|+\|D\|\,\|u(t)\|\\
    &\leq\left(\frac{M\|C\|\|B\|}{\alpha}+\|D\|\right)u_{\max}.
\end{aligned}
$$

Hence every bounded input produces a bounded output from zero initial conditions, establishing BIBO stability.
:::

The converse, however, is not generally true. Consider the system

$$
\begin{aligned}
    \dot{x}&=\begin{bmatrix}-1&0\\0&1\end{bmatrix}x+
              \begin{bmatrix}1\\0\end{bmatrix}u,\\
    y&=\begin{bmatrix}1&0\end{bmatrix}x.
\end{aligned}
$$

The transfer function is $G(s)=1/(s+1)$, so it is BIBO stable. But the state matrix has an eigenvalue at $1$, and the state $x_2(t)=e^t x_2(0)$ can grow without bound. The input-output description does not reveal this unstable internal mode.

$$
    \boxed{\text{Asymptotic stability}\;\Longrightarrow\;\text{BIBO stability}}
$$

Can we determine the internal state of a dynamical system using only its known input and measured output? This question leads to observability.

## Observability

The system {eq}`eq:state_space` is called observable on the time interval $[0,T]$, where $T>0$, if the initial state $x(0)$ can be uniquely determined from the known input $u(t)$ and measured output $y(t)$ for $t\in[0,T]$.

Since the input is known, its contribution to the output can be computed and subtracted:

$$
    y(t)-C\int_0^t e^{A(t-\tau)}Bu(\tau)\,\mathrm{d}\tau-Du(t)
    =Ce^{At}x(0).
$$

Therefore, it is sufficient to consider the homogeneous system:

```{math}
:label: eq:system_obsvr
\begin{aligned}
    \dot{x}(t)&=Ax(t),\\
    y(t)&=Cx(t).
\end{aligned}
```

The corresponding output is

```{math}
:label: eq:yt_obser
    y(t)=Ce^{At}x(0).
```

```{prf:definition}
The system {eq}`eq:system_obsvr` is called observable on the time interval $[0,T]$, $T>0$, if it is possible to uniquely determine $x(0)$ from observing $y(t)$ for $t\in[0,T]$.
```

Since observability depends on the matrices $A$ and $C$, we will sometimes say that the pair $(A,C)$ is observable.

:::{admonition} Remark — Intuition Behind Observability

Although we may not measure all the state variables directly, the dynamics of the system may cause the unmeasured state variables to influence the measured output over time.

**What we actually require**

Suppose two initial conditions produce exactly the same measured output:

$$
    Ce^{At}x_0=Ce^{At}\tilde x_0,
    \qquad \forall t\in[0,T].
$$

Then,

$$
    Ce^{At}(x_0-\tilde x_0)=0,
    \qquad \forall t\in[0,T].
$$

For the system to be observable, we require that this necessarily implies

$$
    x_0=\tilde x_0.
$$

Equivalently, denoting the difference between the two initial conditions by $z=x_0-\tilde x_0$, we require

$$
    \boxed{Ce^{At}z\equiv 0\quad\Longrightarrow\quad z=0}
$$

for every $z\in\mathbb{R}^n$, where the identity holds over $[0,T]$.

That is, **no nonzero initial condition can produce an identically zero output over the entire observation interval.**

The output need not be nonzero at every instant. What matters is that every nonzero initial condition produces some nonzero output during the observation interval. Thus, observing the output over time allows us to uniquely reconstruct the initial state.
:::

Define the Euclidean norm of the vector $y(t)\in\mathbb{R}^p$ by

$$
    \|y(t)\|_2:=\big(|y_1(t)|^2+\cdots+|y_p(t)|^2\big)^{1/2}.
$$

```{prf:proposition}
:label: prop:obser_y2

The system {eq}`eq:system_obsvr` is observable on $[0,T]$, where $T>0$, if and only if for every nonzero initial state $x(0)\in\mathbb{R}^n$, the corresponding output satisfies

$$
    \int_0^T \|y(t)\|_2^2\,\mathrm{d}t>0.
$$
```

:::{admonition} Remark

The integrand $\|y(t)\|_2^2$ is continuous and nonnegative. Thus, the integral is zero if and only if the output is identically zero on $[0,T]$.

The proposition therefore says that every nonzero initial state must produce some nonzero output during the observation interval.
:::

### Kalman Rank Condition for Observability

We define the observability matrix of {eq}`eq:system_obsvr` as

$$
    \mathcal{O}(A,C):=
    \begin{bmatrix}
        C\\
        CA\\
        CA^2\\
        \vdots\\
        CA^{n-1}
    \end{bmatrix}.
$$

Note that $\mathcal{O}(A,C)$ has dimensions $(np)\times n$.

```{prf:theorem}
The system {eq}`eq:system_obsvr` is observable (on any interval $[0,T]$ with $T>0$) if and only if

$$
    \boxed{\operatorname{rank}\big(\mathcal{O}(A,C)\big)=n}.
$$
```

:::{admonition} Remark — Intuition Behind the Kalman Rank Condition

For the homogeneous system, $y(t)=Cx(t)$. Differentiating the output successively and using $\dot{x}(t)=Ax(t)$, we obtain

$$
\begin{aligned}
    y(t)&=Cx(t),\\
    \dot{y}(t)&=C\dot{x}(t)=CAx(t),\\
    \ddot{y}(t)&=CA\dot{x}(t)=CA^2x(t),\\
    &\;\vdots\\
    y^{(n-1)}(t)&=CA^{n-1}x(t).
\end{aligned}
$$

Evaluating at $t=0$ and stacking these equations,

$$
    \begin{bmatrix}
        y(0)\\
        \dot{y}(0)\\
        \ddot{y}(0)\\
        \vdots\\
        y^{(n-1)}(0)
    \end{bmatrix}
    =
    \underbrace{\begin{bmatrix}
        C\\
        CA\\
        CA^2\\
        \vdots\\
        CA^{n-1}
    \end{bmatrix}}_{\mathcal{O}(A,C)}
    x(0).
$$

The output and its derivatives provide linear equations in the unknown entries of the initial state $x(0)$. If $\mathcal{O}(A,C)$ has full column rank, these equations uniquely determine $x(0)$.

If it does not have full column rank, there is a nonzero vector in its kernel. The Cayley–Hamilton theorem ensures that higher derivatives provide no additional independent equations, so that initial state cannot be distinguished from the zero initial state.
:::

### Popov-Belevitch-Hautus Test for Observability

Another important way to verify observability is the Popov-Belevitch-Hautus (PBH) test.

````{prf:theorem}
(PBH Test for Observability) Consider the system {eq}`eq:system_obsvr`. Let $\sigma(A)$ denote the set of eigenvalues of $A$.

Then $(A,C)$ is observable if and only if

```{math}
:label: eq:pbh_test
    \boxed{
    \operatorname{rank}\begin{bmatrix}
        \lambda I_n-A\\
        C
    \end{bmatrix}=n
    \quad\forall\lambda\in\sigma(A).
    }
```
````

:::{admonition} Remark — Intuition Behind the PBH Test

Recall that, for a diagonalizable matrix $A$, the initial state can be expressed in terms of its eigenvectors:

$$
    x_0=\sum_{i=1}^n c_i v_i.
$$

As we have already shown, the homogeneous state trajectory is

$$
    x(t)=e^{At}x_0=\sum_{i=1}^n c_i e^{\lambda_i t}v_i.
$$

Multiplying by $C$, we obtain the measured output:

$$
\begin{aligned}
    y(t)&=Ce^{At}x_0\\
        &=C\sum_{i=1}^n c_i e^{\lambda_i t}v_i\\
        &=\sum_{i=1}^n c_i e^{\lambda_i t}Cv_i.
\end{aligned}
$$

Suppose that for some eigenvector $v_j$ we have $Cv_j=0$. Choosing an eigenvector basis that includes $v_j$, the output becomes

$$
\begin{aligned}
    y(t)
    &=\sum_{\substack{i=1\\i\neq j}}^n c_i e^{\lambda_i t}Cv_i
      +\underbrace{c_j e^{\lambda_j t}Cv_j}_{=0}\\
    &=\sum_{\substack{i=1\\i\neq j}}^n c_i e^{\lambda_i t}Cv_i.
\end{aligned}
$$

**The mode associated with the eigenvector $v_j$ has disappeared from the measured output.** Regardless of the value of $c_j$, the output contains no information about this component of the initial state. Consequently, the direction $v_j$ in the state space is invisible to the measurement, and we cannot uniquely reconstruct $x_0$.

This is precisely what the PBH test checks. Since $Av_j=\lambda_j v_j$ and $Cv_j=0$, we obtain

$$
    \begin{bmatrix}
        \lambda_j I_n-A\\
        C
    \end{bmatrix}v_j
    =\begin{bmatrix}0\\0\end{bmatrix},
    \qquad v_j\neq0.
$$

Thus, the matrix in the PBH test does not have full column rank.

Equivalently, $(A,C)$ is observable if and only if $Cv\neq0$ for every nonzero eigenvector $v$ of $A$, including complex eigenvectors. For a complex invisible eigenvector, a nonzero real or imaginary part is a real initial state that produces identically zero output. In particular, for a repeated eigenvalue we must check every nonzero direction in its eigenspace, not merely the individual vectors of one chosen eigenvector basis.
:::

:::{admonition} Remark

Both tests depend only on the matrices $A$ and $C$. Therefore, observability is a property of the pair $(A,C)$, independent of the input matrices $B$ and $D$ when the input is known. For a continuous-time LTI system, observability holds on every observation interval of positive length if it holds on any such interval.
:::

### Exercise — Two Water Tanks

Consider the following system:

```{figure} images/Rec8/ex1fig.png
---
width: 85%
name: fig:r8_ex1_fig
---
Water level control system.
```

{numref}`fig:r8_ex1_fig` shows a water level control system consisting of two tanks. The water levels are $h_1$ and $h_2$. The inlet flow rates are $q_1$ and $q_2$. The cross-sectional areas of the tanks are

$$
  A_1=1,\quad A_2=0.5.
$$

The valve resistance coefficients are

$$
  R_1=R_2=1.
$$

Moreover, we know that:

$$
q_{12}=\frac{h_1}{R_1}, \quad q_{out} = \frac{h_2}{R_2}.
$$

We treat the variables as deviations from an operating point, so negative values of $h_i$ and $q_i$ are possible.

1. Find a state-space representation of the system with state vector $\vec{x}=\begin{bmatrix}h_1\\h_2\end{bmatrix}$  and inputs  $\vec{u}=\begin{bmatrix}q_1\\q_2\end{bmatrix}$.
2. Determine observability if the inlet flow rates are known and only $q_{12}$ is measured.
3. Determine observability if the inlet flow rates are known and only $q_{out}$ is measured.
4. Determine observability if the inlet flow rates are known and both $q_{12}$ and $q_{out}$ are measured.

### Solution

**1. State-space representation**

The difference between the inflow rate and the outflow rate equals the rate of change of the water volume in the tank. Therefore, the system equations are:

$$
q_1-q_{12}=\dot{V}_1=A_1\dot{h}_1.
$$

$$
q_{12}+q_2-q_{out}=\dot{V}_2=A_2\dot{h}_2.
$$

We know that:

$$
q_{12}=\frac{h_1}{R_1}, \quad q_{out} = \frac{h_2}{R_2}.
$$

Substituting the expressions for the outflow rates into the system equations and inserting numerical values, we obtain:

$$
\dot{h}_1=-\frac{1}{R_1A_1}h_1+\frac{1}{A_1}q_1=-h_1+q_1.
$$

$$
\dot{h}_2=\frac{1}{R_1A_2}h_1-\frac{1}{R_2A_2}h_2+\frac{1}{A_2}q_2=2h_1-2h_2+2q_2.
$$

The state vector consists of the water levels:

$$
\vec{x} = \begin{bmatrix} h_1 \\ h_2 \end{bmatrix}.
$$

The input vector consists of the flow rates:

$$
\vec{u} = \begin{bmatrix} q_{1} \\ q_{2} \end{bmatrix}.
$$

Thus, the state equation is:

$$
    \dot{\vec{x}}=A\vec{x}+B\vec{u}=\begin{bmatrix}
        -1&0\\2&-2
    \end{bmatrix}\vec{x}+\begin{bmatrix}
        1&0\\0&2
    \end{bmatrix}\vec{u}.
$$

In this case

$$
    A=\begin{bmatrix}
        -1&0\\2&-2
    \end{bmatrix},\quad B=\begin{bmatrix}
        1&0\\0&2
    \end{bmatrix}.
$$

**Eigenvalues and Characteristic Polynomial**:

The characteristic polynomial of the system is given by:

$$
p_A(\lambda)=\det(\lambda I - A) .
$$

The eigenvalues of the system are the eigenvalues of $A$, which are the roots of $p_A(\lambda)$.

We have

$$
    \lambda I-A=\begin{bmatrix}
        \lambda+1&0\\-2&\lambda+2
    \end{bmatrix}.
$$

Then

$$
    p_A(\lambda)=(\lambda+1)(\lambda+2).
$$

The roots are $\lambda_1=-1$ and $\lambda_2=-2$. Thus,

$$
    \sigma(A)=\{-1,\;-2\}.
$$

**2. Measuring only the first outflow**

We check observability with respect to the first outflow measurement, $q_{12}$.
In this case

$$
y(t) = q_{12}=h_1=\begin{bmatrix}
    1&0
\end{bmatrix}\vec{x}(t).
$$

Thus, the output matrix is:

$$
C=\begin{bmatrix}
    1&0
\end{bmatrix}.
$$

Note that

$$
    CA=\begin{bmatrix}
        1&0
    \end{bmatrix}\begin{bmatrix}
        -1&0\\2&-2
    \end{bmatrix}=\begin{bmatrix}
        -1&0
    \end{bmatrix}.
$$

The observability matrix is

$$
\mathcal{O} = \begin{bmatrix} C \\ C A \end{bmatrix}=\begin{bmatrix}
    1&0\\-1&0
\end{bmatrix}.
$$

Clearly the rank is $1$.

Since this rank is less than the state dimension, the system is not observable. This result aligns with intuition: measuring only the first outflow provides no information about the lower tank, meaning we cannot reconstruct the full state.

Checking the PBH test:

$$
\begin{bmatrix}
    \lambda_1 I-A\\C
\end{bmatrix}=\begin{bmatrix}
    0&0\\-2&1\\1&0
\end{bmatrix}.
$$

The rank is $2$.

$$
    \begin{bmatrix}
        \lambda_2 I-A\\C
    \end{bmatrix}=\begin{bmatrix}
        -1&0\\-2&0\\1&0
    \end{bmatrix}.
$$

The rank is $1$, so the PBH test fails (the rank should be $2$ for all eigenvalues of $A$). The system is not observable.

**3. Measuring only the second outflow**

We check observability with respect to the outflow measurement $q_{out}$.

In this case:

$$
y(t) = q_{out}(t)=h_2(t)=\begin{bmatrix}
    0&1
\end{bmatrix}\begin{bmatrix}
    h_1(t)\\h_2(t)
\end{bmatrix}.
$$

Thus, the output equation is:

$$
y(t) = \underbrace{\begin{bmatrix}
    0&1
\end{bmatrix}}_{C} \vec{x}(t).
$$

To check observability using Kalman’s test, we compute the observability matrix:

$$
\mathcal{O} = \begin{bmatrix} C \\ C A \end{bmatrix}.
$$

That is

$$
	CA=\begin{bmatrix}
        0&1
    \end{bmatrix}\begin{bmatrix}
        -1&0\\2&-2
    \end{bmatrix}=\begin{bmatrix}
        2&-2
    \end{bmatrix}.
$$

So

$$
    \mathcal{O}=\begin{bmatrix}
        0&1\\2&-2
    \end{bmatrix}.
$$

Evaluating the determinant, we obtain

$$
\det(\mathcal{O})=-2\neq0.
$$

Since the rank of $\mathcal{O}$ is equal to the state dimension, the system is observable. This result makes sense, as the second outflow contains information about both tank levels. Given the known inlet flows, we can fully reconstruct the tank states.

:::{admonition} Remark

To understand this result intuitively, recall that $y=h_2$ and

$$
    \dot{y}=\dot{h}_2=2h_1-2h_2+2q_2.
$$

Rearranging, we obtain

$$
    \boxed{h_1=\frac{1}{2}\dot{y}+y-q_2},
    \qquad h_2=y.
$$

Thus, knowledge of the second outflow trajectory and the known input $q_2$ allows us to determine both water levels.
:::

Using the PBH Test for Observability:

$$
    \lambda_1 I-A=\begin{bmatrix}
        0&0\\-2&1
    \end{bmatrix},\;\lambda_2I-A=\begin{bmatrix}
        -1&0\\-2&0
    \end{bmatrix}.
$$

Then we have

$$
    \begin{bmatrix}
        \lambda_1 I-A\\C
    \end{bmatrix}=\begin{bmatrix}
        0&0\\-2&1\\0&1
    \end{bmatrix}.
$$

Clearly, the rank is $2$, which equals the state dimension. Moreover, we have

$$
    \begin{bmatrix}
        \lambda_2 I-A\\C
    \end{bmatrix}=\begin{bmatrix}
        -1&0\\-2&0\\0&1
    \end{bmatrix}.
$$

In this case as well, the rank is $2$. Therefore, the system is observable by the PBH test.

**4. Measuring both outflows**

We check observability with respect to both outflow measurements, $q_{12}$ and $q_{out}$. In this case

$$
y(t) = \begin{bmatrix} q_{12} \\ q_{out} \end{bmatrix}=\begin{bmatrix}
    h_1(t)\\h_2(t)
\end{bmatrix}=\begin{bmatrix}
    1&0\\0&1
\end{bmatrix}\begin{bmatrix}
    h_1(t)\\h_2(t)
\end{bmatrix}.
$$

The output matrix is:

$$
C = I_2.
$$

The observability matrix becomes:

$$
\mathcal{O} = \begin{bmatrix} C\\CA\end{bmatrix}=\begin{bmatrix}
    1&0\\0&1\\-1&0\\2&-2
\end{bmatrix}.
$$

Clearly, the rank is $2$. Since the rank matches the state dimension, the system is observable when measuring both outflows. In fact, in this case both states are measured directly.

### Exercise — Diagonal State Matrix

Consider the system

$$
    \dot{\vec{x}}(t)=A\vec{x}(t),\quad y(t)=C\vec{x}(t).
$$

With

$$
    A=\begin{bmatrix}
        -1&0\\0&-2
    \end{bmatrix},\quad C=\begin{bmatrix}
        c_1&c_2
    \end{bmatrix},
$$

where $c_1,\;c_2\in\mathbb{R}$. Let the initial condition be arbitrary:

$$
\vec{x}(0) = \begin{bmatrix}
    x_1^0\\x_2^0
\end{bmatrix},
$$

Find the values of $c_1,c_2$ for which the system is observable, using the definition of observability.

### Solution

To check observability, we compute $ y(t) $ explicitly. First, we find $ e^{At} $. Since $A$ is diagonal,

$$
e^{At} = \begin{bmatrix}
    e^{-t}&0\\0&e^{-2t}
\end{bmatrix},
$$

where $-1,-2$ are the eigenvalues of $A$. The homogeneous solution is:

$$
\begin{aligned}
\vec{x}(t) &= e^{At} \vec{x}(0)\\
           &= \begin{bmatrix}
    e^{-t}&0\\0&e^{-2t}
\end{bmatrix}\begin{bmatrix}
    x_1^0\\x_2^0
\end{bmatrix}\\
&=\begin{bmatrix}
    x_1^0e^{-t}\\ x_2^0e^{-2t}
\end{bmatrix}.
\end{aligned}
$$

The output equation gives:

$$
\begin{aligned}
y(t) &= C e^{At} \vec{x}(0)\\
     &=\begin{bmatrix}
         c_1&c_2
     \end{bmatrix}\begin{bmatrix}
    x_1^0e^{-t}\\ x_2^0e^{-2t}
\end{bmatrix}\\
     &=c_1x_1^0e^{-t}+c_2x_2^0e^{-2t}.
\end{aligned}
$$

To check observability, we compute:

```{math}
:label: eq:ex2_observability
\int_0^T y^\top(t)y(t)\,\mathrm{d}t,\qquad T>0.
```

The system is observable if this expression is strictly positive for every nonzero initial condition.
By direct computation

$$
    y^\top(t)y(t)=c_1^2(x_1^0)^2e^{-2t}+2c_1c_2x_1^0x_2^0e^{-3t}+c_2^2(x_2^0)^2e^{-4t}.
$$

Since the integrand is continuous and nonnegative, {eq}`eq:ex2_observability` equals zero if and only if the integrand is zero for all $t\in[0,T]$.

We analyze when this condition holds. For $c_1=0$,

$$
    y^\top(t)y(t)=c_2^2(x_2^0)^2e^{-4t}.
$$

We emphasize that {eq}`eq:ex2_observability` must be positive for any non-zero initial condition. Take $\vec{x}(0)=\begin{bmatrix}
    1\\0
\end{bmatrix},$

then $\vec{x}(0)\neq\vec{0}$, but $y^\top(t)y(t)=0$ for all $t\in[0,T]$.
If $c_2=0$, then

$$
    y^\top(t)y(t)=c_1^2(x_1^0)^2e^{-2t}.
$$

Again, {eq}`eq:ex2_observability` must be positive for any non-zero initial condition. Take $\vec{x}(0)=\begin{bmatrix}
    0\\1
\end{bmatrix},$

then $\vec{x}(0)\neq\vec{0}$, but $y^\top(t)y(t)=0$ for all $t\in[0,T]$. So if $c_1=0$ or $c_2=0$ the system is not observable. Conversely, if both coefficients are nonzero, the linear independence of $e^{-t}$ and $e^{-2t}$ implies that $y(t)\equiv0$ only when $c_1x_1^0=c_2x_2^0=0$, i.e., only when $\vec{x}(0)=0$. Thus, the necessary and sufficient condition for observability is

$$
    c_1\neq0,\quad c_2\neq0.
$$

We confirm this result using the Kalman rank condition.

Here

$$
    CA=\begin{bmatrix}
        -c_1&-2c_2
    \end{bmatrix}.
$$

The observability matrix is

$$
    \mathcal{O}=\begin{bmatrix}
        C\\CA
    \end{bmatrix}=\begin{bmatrix}
        c_1&c_2\\-c_1&-2c_2
    \end{bmatrix}.
$$

We know that $\text{rank}(\mathcal{O})=2$ if and only if $\det(\mathcal{O})\neq0$.

$$
    \det(\mathcal{O})=-2c_1c_2+c_1c_2=-c_1c_2.
$$

Therefore, $\operatorname{rank}(\mathcal{O})=2$ if and only if $c_1c_2\neq0$, confirming the result:

$$
    \boxed{c_1\neq0,\qquad c_2\neq0}.
$$

:::{admonition} Remark

If $A=\operatorname{diag}(\lambda_1,\ldots,\lambda_n)$ has distinct diagonal entries and $C=[c_1\;\cdots\;c_n]$ is a row vector, then $(A,C)$ is observable if and only if

$$
    c_i\neq0\quad\text{for every }i=1,\ldots,n.
$$

Indeed, the eigenvectors of $A$ are scalar multiples of the coordinate vectors, and the PBH test therefore requires that each corresponding entry of $C$ be nonzero. Invertibility of $A$ is not required. If diagonal entries repeat, the condition on the entries of $C$ alone is not sufficient for observability.
:::
