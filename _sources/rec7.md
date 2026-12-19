---
title: Introduction to Control -- Recitation 7
---

# Introduction to Control -- Recitation 7

## Gain and Phase Margins

The gain margin and the phase margin are measures of **relative stability**. For a nominally stable unity negative-feedback system, they indicate how much the gain or phase of the open-loop transfer function $G(s)=C(s)P(s)$ can change before the closed-loop system reaches a stability boundary.

Recall that the closed-loop transfer function is

$$
    T(s)=\frac{G(s)}{1+G(s)}.
$$

By the Nyquist criterion, the critical point in the $G$-plane is $-1$. If the Nyquist plot passes through this point at a frequency $\omega$, then

$$
    G(j\omega)=-1
    \quad\Longleftrightarrow\quad
    \begin{cases}
        |G(j\omega)|=1,\\
        \angle G(j\omega)=-180^\circ\pmod{360^\circ}.
    \end{cases}
$$

In this case, $1+G(j\omega)=0$, so $T(s)$ has a pole on the imaginary axis and is not asymptotically stable. The gain and phase margins measure how far the frequency response is from satisfying these two conditions simultaneously.

A Nyquist plot need not pass through $-1$ for the closed-loop system to be unstable. The complete stability test is the Nyquist criterion; the margins describe the proximity to a stability boundary under changes in gain or phase and are not, in general, a substitute for that criterion.

```{prf:remark}
The magnitude plot of the Bode diagram expresses the gain in decibels (dB):

$$
    \text{gain in dB}=20\log_{10}(\text{linear gain}).
$$

In particular, a unit gain corresponds to $0\,\mathrm{dB}$:

$$
    20\log_{10}(1)=0.
$$

Thus, crossing the horizontal line at $0\,\mathrm{dB}$ in the magnitude plot corresponds to crossing the unit circle in the Nyquist plot.
```

## Definitions

````{prf:definition}
The **gain crossover frequency** is a frequency $\omega_g>0$ such that

```{math}
:label: eq:gain_crossover
    |G(j\omega_g)|=1.
```

Equivalently,

$$
    20\log_{10}|G(j\omega_g)|=0\,\mathrm{dB}.
$$
````

````{prf:definition}
If $\omega_g$ is unique, then the **phase margin** (for the continuous phase branch measured relative to $-180^\circ$) is

```{math}
:label: eq:phase_margin
    \varphi_m=180^\circ+\angle G(j\omega_g).
```
````

```{prf:remark}
The phase margin is the signed difference between the phase at $\omega_g$ and $-180^\circ$. A positive phase margin is the amount of additional phase lag required to bring that point to $-1$ without changing its magnitude. A negative value means that the phase is already below $-180^\circ$ on the chosen phase branch.
```

````{prf:definition}
A **phase crossover frequency** is a frequency $\omega_c>0$ such that

```{math}
:label: eq:phase_crossover
    \angle G(j\omega_c)=-180^\circ\pmod{360^\circ}.
```

In the following margin exercises, we consider the phase crossing at $-180^\circ$.
````

````{prf:definition}
If $\omega_c$ is unique, then the **gain margin** is the factor by which the open-loop gain must be multiplied to move $G(j\omega_c)$ to $-1$:

$$
    \mathrm{GM}=\frac{1}{|G(j\omega_c)|}.
$$

The gain margin in dB is

```{math}
:label: eq:gain_margin
    \mathrm{GM}_{\mathrm{dB}}=-20\log_{10}|G(j\omega_c)|.
```
````

```{prf:remark}
The gain margin in dB is the signed difference between $0\,\mathrm{dB}$ and the magnitude in dB at $\omega_c$. A positive value corresponds to a gain increase, and a negative value corresponds to a gain decrease to reach the critical point. If there is no phase crossover, there is no finite gain margin associated with such a crossing; in the usual stable case with no other gain-induced stability boundary, we say that the gain margin is infinite.
```

In the Nyquist plot, $G(j\omega_g)$ lies on the unit circle, whereas $G(j\omega_c)$ lies on the negative real axis. A pure gain change scales the Nyquist curve radially, and a phase change rotates the affected frequency-response points. The margins quantify the corresponding changes needed to reach $-1$. With multiple crossover frequencies, the relevant margins must be examined at all crossings, and the Nyquist criterion must be used to determine stability.

```{figure} images/Rec7/gain_phase_margin.svg
---
width: 80%
name: fig:rec7_gain_phase_margin
---
Gain and phase margins in the Bode diagram.
```

**Solution Steps**

1. Compute the magnitude $|G(j\omega)|$ and phase $\angle G(j\omega)$ of the open-loop transfer function.
2. Find the gain crossover frequency using {eq}`eq:gain_crossover`.
3. Find the phase margin using {eq}`eq:phase_margin`.
4. Find the phase crossover frequency using {eq}`eq:phase_crossover`.
5. Find the gain margin using {eq}`eq:gain_margin`.

### Exercise 1

Given the controller

$$
    C(s)=40,
$$

and the plant

$$
    P(s)=\frac{1}{s(s+3)(s+1)},
$$

find the gain and phase margins of the unity negative-feedback system.

### Solution

**1. Finding the magnitude and phase**

In our case,

$$
    G(j\omega)=C(j\omega)P(j\omega)=\frac{40}{j\omega(j\omega+3)(j\omega+1)}.
$$

We start by deriving the expressions for the magnitude and phase, for $\omega>0$:

$$
    |G(j\omega)|=\frac{40}{\omega\sqrt{(\omega^2+9)(\omega^2+1)}}.
$$

$$
    \angle G(j\omega)=-90^\circ-\tan^{-1}\left(\frac{\omega}{3}\right)-\tan^{-1}(\omega).
$$

**2. Finding the gain crossover frequency**

The gain crossover frequency satisfies

$$
    |G(j\omega_g)|=1
    \quad\Longrightarrow\quad
    \frac{40}{\omega_g\sqrt{(\omega_g^2+9)(\omega_g^2+1)}}=1.
$$

Squaring both sides,

$$
    40^2=\omega_g^2(\omega_g^2+9)(\omega_g^2+1).
$$

Defining $t=\omega_g^2$, we obtain

$$
    40^2=t(t+9)(t+1)
    \quad\Longrightarrow\quad
    t^3+10t^2+9t-1600=0.
$$

The roots are approximately

$$
    t_1=8.954,\qquad t_{2,3}=-9.477\pm j9.428.
$$

Since $t=\omega_g^2$ must be real and positive, only $t_1$ is relevant. Thus,

$$
    \boxed{\omega_g\approx\sqrt{8.954}\approx2.992\,\mathrm{rad/s}}.
$$

**3. Computing the phase margin**

Substituting $\omega_g$ into the phase expression,

$$
    \angle G(j\omega_g)
    =-90^\circ-\tan^{-1}\left(\frac{2.992}{3}\right)-\tan^{-1}(2.992)
    \approx-206.45^\circ.
$$

Using {eq}`eq:phase_margin`,

$$
    \boxed{\varphi_m\approx180^\circ-206.45^\circ=-26.45^\circ}.
$$

**4. Finding the phase crossover frequency**

We extract the real and imaginary parts of $G(j\omega)$:

$$
    \begin{aligned}
        G(j\omega)
        &=\frac{40}{j\omega(j\omega+3)(j\omega+1)}\\
        &=\frac{40}{-4\omega^2+j\omega(3-\omega^2)}\\
        &=\frac{40[-4\omega^2-j\omega(3-\omega^2)]}
        {16\omega^4+\omega^2(3-\omega^2)^2}\\
        &=\frac{-160\omega^2-j40\omega(3-\omega^2)}
        {16\omega^4+\omega^2(3-\omega^2)^2}.
    \end{aligned}
$$

Since the denominator is real and strictly positive for $\omega>0$, the imaginary part vanishes when

$$
    3-\omega^2=0
    \quad\Longrightarrow\quad
    \boxed{\omega_c=\sqrt{3}\,\mathrm{rad/s}}.
$$

We also need to check that the intersection is with the **negative** real axis. Indeed,

$$
    \angle G(j\sqrt{3})
    =-90^\circ-\tan^{-1}\left(\frac{\sqrt{3}}{3}\right)
     -\tan^{-1}(\sqrt{3})
    =-180^\circ.
$$

**5. Computing the gain margin**

At $\omega_c=\sqrt{3}$,

$$
    |G(j\omega_c)|
    =\frac{40}{\sqrt{3}\sqrt{(3+9)(3+1)}}
    =\frac{40}{12}.
$$

Consequently,

$$
    \mathrm{GM}=\frac{12}{40}=0.3.
$$

Using {eq}`eq:gain_margin`,

$$
    \boxed{\mathrm{GM}_{\mathrm{dB}}
        =20\log_{10}(0.3)\approx-10.46\,\mathrm{dB}}.
$$

The negative margins indicate that the gain and phase changes required to reach the critical point are in the opposite directions to the usual positive margins of a stable loop. Indeed, the closed-loop characteristic polynomial for a constant gain $K>0$ is $s^3+4s^2+3s+K$. By the Routh–Hurwitz criterion it is Hurwitz if and only if $0<K<12$. Thus, the system with $K=40$ is unstable, and reducing $K$ to $12$ places the closed-loop poles on the stability boundary.

```{figure} images/Rec7/r7_ex1_bodeplot.png
---
width: 85%
name: fig:rec7_ex1_bode
---
Bode plot of the open-loop transfer function in Exercise 1.
```

## Phase Lead Controller

The phase lead controller is a controller of the form

```{math}
:label: eq:lead_compensator
    C(s)=\frac{1+\tau s}{1+\alpha\tau s},
    \qquad 0<\alpha<1,\quad\tau>0.
```

```{figure} images/Rec7/lead_compensator.png
---
width: 85%
name: fig:rec7_lead_compensator
---
Bode plot of the phase lead controller in {eq}`eq:lead_compensator`.
```

The controller has unit gain at zero frequency. It contributes positive phase at positive frequencies, while also increasing the magnitude at those frequencies. In particular,

$$
    C(0)=1,\qquad
    \lim_{\omega\to\infty}|C(j\omega)|=\frac{1}{\alpha}.
$$

The maximum phase contribution of $C$ occurs at

```{math}
:label: eq:omega_m
    \boxed{\omega_m=\frac{1}{\sqrt{\alpha}\tau}}.
```

The maximum phase contribution, denoted by $\phi_m$, is given by

```{math}
:label: eq:phi_m
    \boxed{\sin(\phi_m)=\frac{1-\alpha}{1+\alpha}}.
```

Rearranging,

$$
    \alpha=\frac{1-\sin(\phi_m)}{1+\sin(\phi_m)}.
$$

The magnitude of $C$ at $\omega_m$ is

$$
    |C(j\omega_m)|=\frac{1}{\sqrt{\alpha}}
    \quad\Longleftrightarrow\quad
    20\log_{10}|C(j\omega_m)|=-10\log_{10}(\alpha).
$$

### Designing a lead controller

1. Draw the Bode plot of $P(j\omega)$.
2. Find the gain and phase margins of the uncompensated plant.
3. Calculate the desired phase contribution of the lead controller:

   $$
       \phi_m=PM_{\mathrm{req}}-PM_P.
   $$

4. Find $\alpha$ using {eq}`eq:phi_m`.
5. Find $\omega_m$ using

```{math}
:label: eq:find_omega_m
    20\log_{10}|P(j\omega_m)|
    =20\log_{10}(\sqrt{\alpha})
    \quad\Longleftrightarrow\quad
    |P(j\omega_m)|=\sqrt{\alpha}.
```

6. Obtain $\tau$ from {eq}`eq:omega_m`.

```{prf:remark}
This is the usual approximate design procedure. The controller changes both the magnitude and phase of the loop, so the actual phase margin of $CP$ may differ from the required value. In general, $\omega_m$ denotes the frequency of maximum phase contribution of $C$, not necessarily a gain crossover frequency of the compensated loop. Step 5 makes $\omega_m$ a unity-gain frequency of $CP$ in this particular design procedure; other gain crossover frequencies can exist.
```

### Exercise 2

Consider the plant

```{math}
:label: eq:rec7_plant_ex2
    P(s)=\frac{0.09}{s^2+0.15s+0.09}.
```

1. Find the phase and gain margins of the unity negative-feedback system with $G=P$.
2. Use the phase lead design procedure to design a controller for a target phase margin of $60^\circ$.

### Solution

The Bode plot of $P$ is:

```{figure} images/Rec7/Bode_exercise_2.png
---
width: 85%
name: fig:rec7_ex2_plant
---
Bode plot of the uncompensated plant.
```

**1. Finding the phase and gain margins**

Substituting $s=j\omega$,

$$
    P(j\omega)=\frac{0.09}{0.09-\omega^2+j0.15\omega},
$$

so that

$$
    |P(j\omega)|=\frac{0.09}{\sqrt{(0.09-\omega^2)^2+(0.15\omega)^2}}.
$$

We find the positive gain crossover frequency $\omega_g^{(0)}$ of the uncompensated plant:

$$
    |P(j\omega_g^{(0)})|=1
    \quad\Longrightarrow\quad
    0.09^2=(0.09-(\omega_g^{(0)})^2)^2+0.15^2(\omega_g^{(0)})^2.
$$

Expanding and simplifying,

$$
    (\omega_g^{(0)})^2\big((\omega_g^{(0)})^2-0.1575\big)=0.
$$

We require a positive frequency (the zero-frequency magnitude is also unity). Thus,

$$
    \boxed{\omega_g^{(0)}=\sqrt{0.1575}\approx0.3969\,\mathrm{rad/s}}.
$$

To compute the phase, we can separate the real and imaginary parts:

$$
    P(j\omega)=
    \frac{0.09(0.09-\omega^2)}{(0.09-\omega^2)^2+(0.15\omega)^2}
    -j\frac{0.0135\omega}{(0.09-\omega^2)^2+(0.15\omega)^2}.
$$

```{prf:remark}
For any nonzero complex number $a+jb$, its magnitude is $\sqrt{a^2+b^2}$, and its phase can be computed from $\tan^{-1}(b/a)$ when $a\ne0$, provided that we choose the correct quadrant. If $a=0$, the phase is $90^\circ$ or $-90^\circ$.
```

At the positive gain crossover,

$$
    P(j\omega_g^{(0)})=-0.75-j\frac{\sqrt{7}}{4}
    \approx-0.75-j0.6614.
$$

Since this point lies in the third quadrant, the continuous phase of $P$ is

$$
    \angle P(j\omega_g^{(0)})
    =-180^\circ+\tan^{-1}\left(\frac{\sqrt{7}/4}{0.75}\right)
    \approx-138.59^\circ.
$$

The phase margin is therefore

$$
    \boxed{\varphi_m^{(0)}=180^\circ-138.59^\circ=41.41^\circ}.
$$

For every finite $\omega>0$, the denominator of $P(j\omega)$ has a strictly positive imaginary part. Hence the phase never reaches $-180^\circ$ at a finite frequency, although it approaches this value as $\omega\to\infty$ while the magnitude tends to zero. There is no finite positive phase crossover frequency. Here the gain margin is infinite:

$$
    \boxed{\mathrm{GM}=\infty,\qquad \mathrm{GM}_{\mathrm{dB}}=\infty}.
$$

**2. Designing the phase lead controller**

We design a controller of the form

$$
    C(s)=\frac{1+\tau s}{1+\alpha\tau s},
    \qquad 0<\alpha<1,\quad\tau>0,
$$

for a target phase margin of $60^\circ$.

The desired additional phase is

$$
    \begin{aligned}
        \phi_m&=PM_{\mathrm{req}}-PM_P\\
              &=60^\circ-41.41^\circ\\
              &=18.59^\circ.
    \end{aligned}
$$

```{prf:remark}
Sometimes we add a safety allowance of $10$–$15\%$ to the desired phase increase to account approximately for the shift in gain crossover frequency. For instance, we could take $\phi_m=1.1\cdot18.59^\circ$. Such an allowance is a heuristic, so the resulting phase margin should still be checked. In this exercise we follow the basic design procedure, without a safety allowance.
```

From {eq}`eq:phi_m`,

$$
    \sin(\phi_m)=\sin(18.59^\circ)\approx0.3188
    =\frac{1-\alpha}{1+\alpha}.
$$

Rearranging,

$$
    \boxed{\alpha=\frac{1-\sin(18.59^\circ)}{1+\sin(18.59^\circ)}
    \approx0.5165}.
$$

Note that $0<\alpha<1$, as required.

Next, we find $\omega_m$ using {eq}`eq:find_omega_m`:

$$
    |P(j\omega_m)|=
    \frac{0.09}{\sqrt{(0.09-\omega_m^2)^2+(0.15\omega_m)^2}}
    =\sqrt{\alpha}\approx0.7187.
$$

Solving for $\omega_m$, we obtain

$$
    \boxed{\omega_m\approx0.4429\,\mathrm{rad/s}}.
$$

:::{admonition} Click here for the derivation
:class: seealso, dropdown

Squaring both sides and rearranging,

$$
    \frac{0.09^2}{(0.09-\omega_m^2)^2+(0.15\omega_m)^2}=\alpha.
$$

Denote $t=\omega_m^2$. Then

$$
    \begin{aligned}
        0.09^2&=\alpha\big((0.09-t)^2+0.15^2t\big),\\
        0&=t^2-0.1575t+0.0081\left(1-\frac{1}{\alpha}\right).
    \end{aligned}
$$

Substituting $\alpha\approx0.5165$ gives

$$
    t^2-0.1575t-0.00758\approx0.
$$

The roots are approximately

$$
    t_1=0.19615,\qquad t_2=-0.03865.
$$

We only consider the positive root, so

$$
    \omega_m=\sqrt{t_1}\approx0.4429\,\mathrm{rad/s}.
$$

:::

Finally, from {eq}`eq:omega_m`,

$$
    \tau=\frac{1}{\sqrt{\alpha}\,\omega_m}\approx3.1416.
$$

We obtain

$$
    \boxed{C(s)\approx\frac{1+3.1416s}{1+1.6228s}}.
$$

The Bode plot of $C$ is:

```{figure} images/Rec7/lead_compensator_q2.png
---
width: 85%
name: fig:rec7_ex2_controller
---
Bode plot of the lead controller.
```

The Bode plots of $P$ and $CP$ are:

```{figure} images/Rec7/P_with_PC.png
---
width: 85%
name: fig:rec7_ex2_compensated
---
Bode plots of the uncompensated and compensated loops.
```

```{prf:remark}
The resulting compensated loop has a phase margin of approximately $50.63^\circ$: its positive gain crossover is at approximately $0.4429\,\mathrm{rad/s}$, where the phase of the plant is approximately $-147.96^\circ$ and the controller contributes $18.59^\circ$. The actual phase margin is therefore $180^\circ-147.96^\circ+18.59^\circ=50.63^\circ$, rather than the target of $60^\circ$. This illustrates the approximate nature of the design procedure; if $60^\circ$ is a strict requirement, the design must be adjusted and checked again.
```

## Drawing Nyquist from a Bode Plot

For every $\omega>0$ at which $G(j\omega)$ is defined, $G(j\omega)$ is a complex number. We can write

$$
    G(j\omega)=a_\omega+jb_\omega=r_\omega e^{j\theta_\omega},
$$

where $r_\omega=|G(j\omega)|$ and $\theta_\omega=\angle G(j\omega)$.

The Bode plot depicts the magnitude and phase of these complex numbers as functions of frequency (using a logarithmic frequency axis). The Nyquist plot depicts the same complex numbers directly in the complex plane. For a proper rational transfer function with real coefficients and no imaginary-axis poles, the limiting Nyquist curve can be reconstructed from the positive-frequency response and its complex conjugate, as discussed in Recitation 6. If there are imaginary-axis poles, the images of the corresponding indentations must also be included.

First, note that

$$
    20\log_{10}|G(j\omega)|=M_{\mathrm{dB}}(\omega)
    \quad\Longrightarrow\quad
    |G(j\omega)|=10^{M_{\mathrm{dB}}(\omega)/20}.
$$

From the Bode plot, we can reconstruct the Nyquist plot as follows:

1. Determine the magnitude and phase limits as $\omega\to0^+$ and $\omega\to\infty$.
2. Find intersections with the real axis, where the phase is an integer multiple of $180^\circ$.
3. Find intersections with the imaginary axis, where the phase is an odd multiple of $90^\circ$.
4. At these frequencies, convert the gain from dB to linear units and plot the corresponding points.
5. Connect the points while keeping track of both the magnitude and phase as the frequency increases. An increasing phase corresponds to counter-clockwise angular motion about the origin, and a decreasing phase corresponds to clockwise angular motion about the origin. The direction may change along the curve.
6. Reflect the positive-frequency branch with respect to the real axis. For the clockwise Nyquist contour of Recitation 6, the reflected branch is traversed from $\omega=-\infty$ to $\omega=0$.

### Exercise 3

Consider

$$
    G(s)=\frac{(s+1)(s+5)}{(s^2-2)(s^2+s+1)}.
$$

The magnitude Bode plot of $G$ is:

```{figure} images/Rec7/Bode_For_Recitation_2.png
---
width: 85%
name: fig:rec7_ex3_magnitude
---
Magnitude plot of $G$; the phase crossover frequency is marked.
```

The phase Bode plot of $G$ is:

```{figure} images/Rec7/Bode_For_Recitation.png
---
width: 85%
name: fig:rec7_ex3_phase
---
Continuous phase of $G$, initialized at $-180^\circ$ as $\omega\to0^+$.
```

Draw the Nyquist plot of $G$ using the Bode plots.

### Solution

**1. Low- and high-frequency limits**

As $\omega\to0^+$,

$$
    G(j0)=-\frac{5}{2}=-2.5.
$$

This corresponds to the point in the magnitude plot approaching

$$
    20\log_{10}(2.5)\approx7.96\,\mathrm{dB}
$$

and the continuous phase approaching $-180^\circ$.

As $\omega\to\infty$, the transfer function has relative degree two, so $G(j\omega)\to0$ and the continuous phase tends to $-180^\circ$. In the magnitude plot,

$$
    20\log_{10}|G(j\omega)|\to-\infty.
$$

Thus the high-frequency endpoint is the origin, approached from the side indicated by the phase plot.

**2. Intersection with the negative real axis**

Besides its low-frequency endpoint, the phase plot crosses $-180^\circ$ at $\omega_c\approx0.4472\,\mathrm{rad/s}$. The magnitude at that frequency is approximately $8.71\,\mathrm{dB}$. Converting to linear units,

$$
    |G(j\omega_c)|\approx10^{8.71/20}\approx2.73.
$$

Therefore, the negative real-axis intersection is approximately $-2.73$.

For verification, the exact real and imaginary parts are

$$
    G(j\omega)=
    \frac{-(\omega^4+5)+j\omega(5\omega^2-1)}
    {(\omega^2+2)(\omega^4-\omega^2+1)}.
$$

For $\omega>0$, the imaginary part vanishes exactly at $\omega_c=1/\sqrt{5}$. Substitution gives $G(j\omega_c)=-30/11\approx-2.7273$, in agreement with the Bode plots.

**3. Intersections with the imaginary axis**

The phase plot does not cross any odd multiple of $90^\circ$. Hence the Nyquist curve does not intersect the imaginary axis at any finite frequency. Indeed, the real part of $G(j\omega)$ is strictly negative for every finite real $\omega$.

**4. Direction of the positive-frequency branch**

To summarize, the real-axis points of the positive-frequency response and its limiting endpoint are

$$
    \begin{aligned}
        G(j0)&=-2.5,\\
        G(j\omega_c)&=-\frac{30}{11}\approx-2.7273,\\
        \lim_{\omega\to\infty}G(j\omega)&=0.
    \end{aligned}
$$

For small positive $\omega$, the phase initially increases from $-180^\circ$, so the Nyquist curve starts by moving into the lower half-plane. After the phase crosses $-180^\circ$ at $\omega_c$, the curve enters the upper half-plane and eventually approaches the origin from above. The phase is not monotonic, so the initial direction alone does not determine the direction of the entire curve.

Finally, we reflect this branch in the real axis to obtain the negative-frequency branch. Mark the arrows according to increasing $\omega$ on both branches.

```{figure} images/Rec7/Nyquist_For_Rec.png
---
width: 85%
name: fig:rec7_ex3_nyquist
---
Nyquist plot of $G$, including both frequency branches and their directions of traversal.
```

We zoom in on the origin:

```{figure} images/Rec7/Nyquist_For_Rec_2.png
---
width: 85%
name: fig:rec7_ex3_nyquist_zoom
---
Zoom near the origin, showing the high-frequency branches.
```
