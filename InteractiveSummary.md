---
title: Introduction to Control — Course Half Point Summary
---

# Introduction to Control — Course Half Point Summary

*Omri Dalin*

```{raw} html

<p><a href="_static/control_summary/standalone.html" target="_blank" rel="noopener">Open the original standalone interactive lesson</a></p>
```

(ics-closed-loop)=
## The Closed-Loop System

In this course we consider a closed-loop system of the following form:

```{figure} images/control_summary/closed_loop_system.png
:name: ics-closed-loop-figure
:alt: Unity negative feedback with plant-input disturbance, controller output u and total plant input v
:width: 100%
:align: center

A closed-loop system with a controller, a plant, and a disturbance added at the plant input.
```

**Inputs and output**

$r$ — the reference signal.

$d$ — the disturbance signal.

$y$ — the output signal.

**Other signals**

$e:=r-y$ — the error signal.

$u$ — controller output; $v=u+d$ — total plant input. When $d=0$, $v=u$.

The closed-loop system is defined by two transfer functions:

**Controller**

$$
C(s)=\frac{\hat u(s)}{\hat e(s)}
$$

**Plant**

$$
P(s)=\frac{\hat y(s)}{\hat v(s)}
$$

::::{admonition} Remark · loop gain
:class: note

We refer to $PC$ as the **loop gain** or **open-loop transfer function**. Setting the disturbance to zero, $PC=\hat y/\hat e$. Here $PC$ is a rational function of the form

$$
G(s)=P(s)C(s)=\frac{n(s)}{d(s)}=\frac{a_ws^w+a_{w-1}s^{w-1}+\cdots+a_1s+a_0}{s^m+b_{m-1}s^{m-1}+\cdots+b_1s+b_0}.
$$

Here $\deg(n)=w,\quad\deg(d)=m$. The polynomial $d(s)$ is distinct from the disturbance signal $d(t)$.
::::

In our course we deal with the following three transfer functions (ratios with the other external input set to zero):

**Open-loop transfer function**

$$
G=\frac{\hat y}{\hat e}=\frac{n}{d}
$$

**Closed-loop transfer function**

$$
T=\frac{\hat y}{\hat r}=\frac{G}{1+G}=\frac{n}{d+n}
$$

**Sensitivity transfer function**

$$
S=\frac{\hat e}{\hat r}=\frac{1}{1+G}=\frac{d}{d+n}
$$

The transfer function matrix from $(d,r)$ to the total plant input and error $(v,e)$ is

```{math}
:label: ics-feedback-matrix

\begin{bmatrix}\hat v\\\hat e\end{bmatrix}=\begin{bmatrix}S&CS\\-PS&S\end{bmatrix}\begin{bmatrix}\hat d\\\hat r\end{bmatrix}.
```

Equivalently, because $u=v-d$, the transfer function matrix to the controller output and error is

$$
\begin{bmatrix}\hat u\\\hat e\end{bmatrix}=\begin{bmatrix}-T&CS\\-PS&S\end{bmatrix}\begin{bmatrix}\hat d\\\hat r\end{bmatrix}.
$$

::::{admonition} Derivation of the closed-loop transfer functions
:class: dropdown

$$
\begin{aligned}\hat v&=C\hat e+\hat d,\\ \hat e&=\hat r-P\hat v\\ &=\hat r-PC\hat e-P\hat d.\end{aligned}
$$

$$
(1+PC)\hat e=\hat r-P\hat d\quad\Rightarrow\quad\hat e=S\hat r-PS\hat d.
$$

$$
\hat v=C(S\hat r-PS\hat d)+\hat d=CS\hat r+S\hat d.
$$

$$
\hat y=P\hat v=T\hat r+PS\hat d,\qquad T=1-S.
$$
::::

(ics-internal-stability)=
### Closed-Loop System Stability

::::{admonition} Definition · Internal stability
:class: note

The closed-loop system depicted in {numref}`ics-closed-loop-figure`, composed of controller $C$ and plant $P$, is called **stable** if the transfer function from $(d,r)$ to $(v,e)$ (equivalently, to $(u,e)$) is stable. That is, if all transfer functions in Equation {eq}`ics-feedback-matrix` are stable. We assume a well-posed interconnection of proper rational transfer functions.
::::

::::{admonition} Definition · Transfer function stability
:class: note

A proper rational transfer function is stable if **all** its poles lie strictly in the left-half plane (LHP): $\operatorname{Re}(s_i)<0$.
::::

```{figure} images/control_summary/left_half_plane.png
:name: ics-left-half-plane
:alt: Complex plane, strictly negative real half shaded, imaginary axis excluded
:width: 65%
:align: center

Only poles strictly to the left of the imaginary axis are stable.
```

::::{admonition} Example 1 · Why poles determine stability
:class: tip

Choose $C(s)=1$ and construct a plant with three adjustable closed-loop poles:

$$
q(s)=(s+a)\big((s+b)^2+\omega^2\big),\quad P(s)=\frac{1}{q(s)-1},\quad \omega>0.
$$

$$
T(s)=\frac{P(s)C(s)}{1+P(s)C(s)}=\frac{1}{q(s)}=\frac{1}{(s+a)((s+b)^2+\omega^2)}.
$$

The poles are

$$
\begin{aligned}s_1&=-a,\\s_{2,3}&=-b\pm j\omega.\end{aligned}
$$

The input-output differential equation for the reference (with $d=0$) is

$$
y^{(3)}+(a+2b)\ddot y+(b^2+\omega^2+2ab)\dot y+a(b^2+\omega^2)y=r.
$$

For zero input, the general solution to the homogeneous equation is

$$
y_h(t)=A e^{-at}+e^{-bt}\big(B\cos(\omega t)+D\sin(\omega t)\big).
$$

The real parts of the poles determine exponential growth or decay. Their imaginary parts determine oscillation frequency. The constants $A,B,D$ are determined by the initial conditions.
::::

```{raw} html

<p><a href="_static/control_summary/pole_stability.html" target="_blank" rel="noopener">Open this interactive demonstration in a full browser tab</a></p>
<iframe src="_static/control_summary/pole_stability.html" title="Explore poles and the homogeneous response" width="100%" height="1100" style="width:100%;border:0;display:block;" loading="lazy" onload="try{const el=this;const d=el.contentDocument;const lab=d.querySelector('.lab');const resize=()=>{el.style.height=Math.ceil(lab.getBoundingClientRect().height+4)+'px';};resize();new ResizeObserver(resize).observe(lab);}catch(e){}"></iframe>
```

::::{admonition} Theorem · Closed-loop stability
:class: important

The closed-loop system composed of $P$ and $C$ is stable if and only if the following conditions hold:

1. The sensitivity transfer function $S$ is stable.
2. There are no unstable pole-zero cancellations in $PC$ (including cancellations on the imaginary axis).

Under the proper, well-posed assumptions above. In particular, checking the poles of $T$ alone may conceal an unstable cancellation between plant and controller.
::::

::::{admonition} Definition · BIBO stability
:class: note

A system is bounded-input bounded-output (BIBO) stable if every bounded input produces a bounded output from zero initial conditions. For a proper rational transfer function, BIBO stability is equivalent to all its transfer-function poles being in the open LHP.
::::

(ics-w-stability)=
### w-Stability

::::{admonition} Definition
:class: note

The closed-loop system is called **$w$-stable** if

$$
|P(\infty)C(\infty)|<1.
$$
::::

**Why do we care about the gain at infinity?** In practice, our plant and controller models are least reliable at very high frequencies: neglected fast dynamics or small delays may have little effect at ordinary frequencies but a substantial effect at arbitrarily high frequencies.

For a proper rational loop gain, $G(j\omega)\to G(\infty)$ as $|\omega|\to\infty$. Thus $|G(\infty)|<1$ guarantees that there is a frequency beyond which the entire frequency response stays strictly inside the unit circle. More precisely, there exist $\Omega>0$ and $\varepsilon>0$ such that

$$
|G(j\omega)|\leq 1-\varepsilon,\qquad |\omega|\geq\Omega.
$$

Consequently, a perturbation that changes the phase significantly at high frequencies, or changes the magnitude by less than this margin, cannot move the high-frequency response to the critical point $-1$. The strict limit condition therefore rules out this mechanism of instability at arbitrarily high frequencies. A small delay, for example, becomes negligible at each fixed frequency as the delay tends to zero, but not uniformly over all frequencies.

This is a high-frequency robustness condition, not a substitute for internal stability or adequate finite-frequency robustness margins.

::::{admonition} Proposition
:class: important

If the open-loop transfer function $G=\frac{n}{d}$ is **strictly proper**, that is, $\deg(d)>\deg(n)$, then the closed-loop system is $w$-stable.

$$
\deg(d)>\deg(n)\quad\Rightarrow\quad G(\infty)=0\quad\Rightarrow\quad |G(\infty)|<1.
$$
::::

(ics-steady-state)=
### Steady-State Error

In control, our goal is that

$$
y(t)-r(t)\xrightarrow{t\to\infty}0.
$$

Since $e(t):=r(t)-y(t)$, this implies $e(t)\to 0$. Define the **steady-state error** by

$$
e_{ss}=\lim_{t\to\infty}e(t).
$$

Our goal is therefore $e_{ss}=0$.

::::{admonition} Remark · Final value theorem
:class: note

Consider a transfer function $Y=\hat v/\hat w$. The final value theorem gives

$$
\lim_{t\to\infty}v(t)=\lim_{s\to0}s\hat v(s)=\lim_{s\to0}sY(s)\hat w(s),
$$

provided all poles of $s\hat v(s)$ are in the open LHP.
::::

From Equation {eq}`ics-feedback-matrix`,

$$
\hat e(s)=-P(s)S(s)\hat d(s)+S(s)\hat r(s).
$$

When $d=0$ we have $S=\hat e/\hat r$. In general, when the reference and disturbance settle to constants $r_{ss}$ and $d_{ss}$, and the closed loop is internally stable, the final value theorem yields

$$
\begin{aligned}e_{ss}&=\lim_{t\to\infty}e(t)\\&=\lim_{s\to0}s\hat e(s)\\&=\lim_{s\to0}s\big(-P(s)S(s)\hat d(s)+S(s)\hat r(s)\big)\\&=-\lim_{s\to0}P(s)S(s)\lim_{s\to0}s\hat d(s)+\lim_{s\to0}S(s)\lim_{s\to0}s\hat r(s).\end{aligned}
$$

$$
e_{ss}=S(0)r_{ss}-(PS)(0)d_{ss}.
$$

When $P(0)$ is finite, $(PS)(0)=P(0)S(0)$, recovering the familiar expression

$$
e_{ss}=S(0)r_{ss}-P(0)S(0)d_{ss}.
$$

For zero steady-state error for every constant reference and disturbance independently, we need

$$
S(0)=0,\qquad (PS)(0)=0.
$$

Recall that $S(s)=\frac{1}{1+P(s)C(s)}=\frac{d(s)}{d(s)+n(s)}$. Since the closed loop is stable,

$$
S(0)=0\quad\Longrightarrow\quad d(0)=0.
$$

Equivalently, from $S=1/(1+G)$, the open-loop transfer function $G=\frac{n}{d}$ must have a **pole at the origin** for perfect tracking of constant references. If the plant has a finite DC gain, this also ensures rejection of a constant plant-input disturbance.

::::{admonition} Important distinction · Plant integrator vs controller integrator
:class: tip

If $P(s)=1/s$ and $C(s)=k>0$, then $S=s/(s+k)$ and $PS=1/(s+k)$. Thus $S(0)=0$ but $(PS)(0)=1/k$. A constant reference is tracked perfectly, but a constant disturbance gives $e_{ss}=-d_{ss}/k$.

In contrast, a controller integrator can enforce plant-input disturbance rejection as well (provided the closed loop is stable). For instance, $P(s)=1/(s+1)$ and $C(s)=k/s$ give $S=s(s+1)/(s^2+s+k)$ and $PS=s/(s^2+s+k)$: both DC gains are zero.
::::

(ics-root-locus)=
## The Root-Locus Plot

Consider the open-loop transfer function of the following form:

$$
G(s)=k\frac{n(s)}{d(s)}.
$$

In this case

$$
T(s)=\frac{G}{1+G}=\frac{k n(s)}{d(s)+k n(s)}.
$$

Clearly, varying $k$ changes the characteristic polynomial, and thus the closed-loop poles. The **root-locus plot** is the locus of the roots of $d(s)+kn(s)=0$ as $k$ ranges from zero to infinity. At $k=0$, the starting points are the open-loop poles (the limiting characteristic roots).

::::{admonition} Example 2
:class: tip

Consider the closed-loop system with controller $C(s)=k$ and plant transfer function

$$
P(s)=\frac{1}{s(s^2+4s+8)}.
$$

$$
T(s)=\frac{k}{s^3+4s^2+8s+k}.
$$

The open-loop poles are $0,-2\pm2j$; there are no finite zeros. The locus has three branches and asymptote angles $60^\circ,180^\circ,300^\circ$, with centroid $-4/3$.
::::

```{raw} html

<p><a href="_static/control_summary/root_locus.html" target="_blank" rel="noopener">Open this interactive demonstration in a full browser tab</a></p>
<iframe src="_static/control_summary/root_locus.html" title="Follow the three closed-loop poles as k increases" width="100%" height="1100" style="width:100%;border:0;display:block;" loading="lazy" onload="try{const el=this;const d=el.contentDocument;const lab=d.querySelector('.lab');const resize=()=>{el.style.height=Math.ceil(lab.getBoundingClientRect().height+4)+'px';};resize();new ResizeObserver(resize).observe(lab);}catch(e){}"></iframe>
```

::::{admonition} Stability range
:class: important

The characteristic polynomial is $s^3+4s^2+8s+k$. Routh–Hurwitz yields

$$
k>0,\quad 4\cdot 8>k\qquad\Longrightarrow\qquad \boxed{0<k<32}.
$$

At $k=32$, $(s+4)(s^2+8)=0$, so the poles are $-4,\ \pm j\sqrt{8}$. Increasing the gain beyond 32 moves two poles into the RHP.
::::

### What can we do with the root locus?

| Question | What the plot tells us |
| --- | --- |
| Stability | Which gain values place every characteristic root in the LHP. |
| Relative stability | The distance of the rightmost pole from the imaginary axis; how much gain can change before crossing. |
| Transient response | Decay rates, oscillation frequencies, and dominant poles. For a dominant complex pair, damping ratio and settling behavior can be estimated from its location. |
| Controller design | Choose gain to meet pole-location specifications; adding poles and zeros reshapes the root locus. |

For this specific example, from a nominal $k_0\in(0,32)$ the gain can be increased by a factor approaching $32/k_0$ before the pair reaches the imaginary axis. Classical frequency-domain gain and phase margins will also be studied via Nyquist.

(ics-nyquist)=
## The Nyquist Curve

We learned that the Nyquist criterion connects the unstable poles of the open loop to the unstable poles of the closed loop, without explicitly solving the characteristic equation.

Let $\Gamma_N$ denote the clockwise Nyquist contour enclosing the right-half plane. It consists of the following three parts (the semicircle is understood as the limit of a contour of radius $R$ as $R\to\infty$):

$$
\begin{aligned}\Gamma_N={}&\{s=j\omega\mid\omega\in[0,\infty)\}\\&{}\cup\{s=j\omega\mid\omega\in(-\infty,0]\}\\&{}\cup\{s=Re^{j\theta}\mid R\to\infty,\ \theta:\pi/2\to-\pi/2\}.\end{aligned}
$$

Traverse the imaginary axis upwards, from $-jR$ to $jR$, and the right semicircle clockwise, with $\theta$ decreasing from $\pi/2$ to $-\pi/2$. Assume there are no poles on the contour (imaginary-axis poles require suitable indentations). Define:

- **P** — number of RHP poles of $G$, counted with multiplicity.
- **Z** — number of RHP zeros of $1+G$, i.e. RHP closed-loop characteristic roots (assuming no hidden unstable cancellations).
- **N** — net **counterclockwise** encirclements of the critical point $-1$ by the mapped curve $G(\Gamma_N)$.

$$
N=P-Z
$$

Thus, for closed-loop stability we require $Z=0$, or $N=P$, with no zeros of $1+G$ on the imaginary axis and no unstable cancellations.

```{raw} html

<p><a href="_static/control_summary/nyquist.html" target="_blank" rel="noopener">Open this interactive demonstration in a full browser tab</a></p>
<iframe src="_static/control_summary/nyquist.html" title="From the s-plane to the G-plane" width="100%" height="1100" style="width:100%;border:0;display:block;" loading="lazy" onload="try{const el=this;const d=el.contentDocument;const lab=d.querySelector('.lab');const resize=()=>{el.style.height=Math.ceil(lab.getBoundingClientRect().height+4)+'px';};resize();new ResizeObserver(resize).observe(lab);}catch(e){}"></iframe>
```

::::{admonition} Why does the Nyquist criterion work?
:class: dropdown

The argument principle relates the change in argument of $1+G(s)$ around a clockwise contour to the number of its poles minus the number of its zeros inside. Translating the image by −1 changes the reference point from zero to −1. Consequently the net counterclockwise winding of $G(\Gamma_N)$ about −1 is $P-Z$.

For strictly proper rational $G$, the large semicircle maps toward zero as its radius increases. With real coefficients, the negative-frequency response is the complex conjugate of the positive-frequency response.
::::

(ics-gain-phase-margins)=
## Gain and Phase Margins

Gain and phase margins quantify **relative stability**: how much additional gain or phase lag can be introduced in the loop before its frequency response reaches the critical point $-1$. For the internally stable, single-crossover example below, this corresponds to the stability boundary.

::::{admonition} Gain Margin (GM)
:class: note

The **phase crossover frequency** $\omega_c$ satisfies

$$
\angle G(j\omega_c)=-180^\circ.
$$

At this frequency, the additional gain factor needed to reach $-1$ is

$$
\boxed{GM=\frac{1}{|G(j\omega_c)|}}
$$

$$
GM_{\mathrm{dB}}=-20\log_{10}|G(j\omega_c)|.
$$
::::

::::{admonition} Phase Margin (PM)
:class: note

The **gain crossover frequency** $\omega_g$ satisfies

$$
|G(j\omega_g)|=1.
$$

At this frequency, the additional phase lag needed to reach $-1$ is

$$
\boxed{PM=180^\circ+\angle G(j\omega_g)}
$$

The phase is taken continuously (unwrapped).
::::

On the Nyquist plot, the gain margin is a radial scaling from the negative real-axis crossing to $-1$; the phase margin is the angle between the gain-crossover point on the unit circle and $-1$. On the Bode plot, these are the distances to the 0 dB and −180° lines, respectively.

```{raw} html

<p><a href="_static/control_summary/gain_phase_margins.html" target="_blank" rel="noopener">Open this interactive demonstration in a full browser tab</a></p>
<iframe src="_static/control_summary/gain_phase_margins.html" title="Explore gain and phase margins" width="100%" height="1500" style="width:100%;border:0;display:block;" loading="lazy" onload="try{const el=this;const d=el.contentDocument;const lab=d.querySelector('.lab');const resize=()=>{el.style.height=Math.ceil(lab.getBoundingClientRect().height+4)+'px';};resize();new ResizeObserver(resize).observe(lab);}catch(e){}"></iframe>
```

In general, margins must be interpreted together with the Nyquist criterion, particularly when there are unstable open-loop poles or multiple crossover frequencies.
