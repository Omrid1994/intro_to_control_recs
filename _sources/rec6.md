---
title: Introduction to Control -- Recitation 6
---

# Introduction to Control -- Recitation 6

## Nyquist Plot

For a unity negative-feedback system with open-loop transfer function $G(s)$, the closed-loop characteristic equation is

$$
    1+G(s)=0.
$$

The idea behind the Nyquist criterion is to study the frequency response of $G(s)$ to determine whether the closed-loop system is stable, without explicitly solving its characteristic equation.

## Reminder – Cauchy's Argument Principle

If we map a **clockwise-oriented** contour $\Gamma_s$ in the $s$-plane through $G(s)$, we obtain a contour $\Gamma_\omega=G(\Gamma_s)$. If this contour makes $N$ net counter-clockwise encirclements of the origin, then:

$$
N = P-Z.
$$

Here, $P$ is the number of poles of $G(s)$ enclosed by $\Gamma_s$ in the original plane, and $Z$ is the number of zeros of $G(s)$ enclosed by $\Gamma_s$. Both are counted with multiplicity, and we assume that there are no poles or zeros on the contour. Thus, $N$ is the number of poles minus the number of zeros.

### Example

Consider the transfer function

$$
G(s) = \frac{(s-1)(s-2)}{s-3}.
$$

There are two zeros in the right half-plane, $s=1,2$, and one pole in the right half-plane, $s=3$.

```{figure} images/Rec6/rec61.png
---
width: 70%
name: fig:ex4
---
Contour $\Gamma_s$ in the $s$-plane and its mapped contour $\Gamma_\omega=G(\Gamma_s)$ in the $G$-plane.
```

$$
N = P-Z = 1 - 2 = -1.
$$

This means there is one **clockwise** encirclement of the origin.

Recall that for a unity negative-feedback system, the closed-loop transfer function is

$$
    T(s)=\frac{G(s)}{1+G(s)}=1-\frac{1}{1+G(s)}.
$$

Thus, the zeros of $1+G(s)$ are exactly the poles of $T(s)$, with the same multiplicities. In particular, if $1+G(s_0)=0$, then $G(s_0)=-1$, so the numerator of $T(s)$ is nonzero and the denominator is zero.

Therefore, determining the number of right-half-plane zeros of $1+G(s)$ is equivalent to determining the number of right-half-plane poles of $T(s)$. Moreover, the poles of $1+G(s)$ are exactly the poles of $G(s)$. Applying Cauchy's argument principle to $1+G(s)$ will thus allow us to determine the number of unstable closed-loop poles from the number of unstable open-loop poles and the Nyquist plot.

### The Nyquist contour

To determine whether there are zeros of $1+G(s)$ in the right half-plane, we choose a contour $\Gamma_N$ that encloses the entire right half-plane in the clockwise direction. Assuming that $G(s)$ has no poles on the imaginary axis, the contour consists of an imaginary-axis segment and a semicircle of radius $R$, with $R\rightarrow\infty$:

$$
    \begin{aligned}
        \Gamma_N={}&\big\{s=j\omega\mid \omega\in(-\infty,0]\big\}\\
        &\cup\big\{s=j\omega\mid \omega\in[0,\infty)\big\}\\
        &\cup\big\{s=Re^{j\theta}\mid R\rightarrow\infty,\;\theta:\frac{\pi}{2}\rightarrow-\frac{\pi}{2}\big\}.
    \end{aligned}
$$

We first move upwards along the imaginary axis, from $-jR$ through the origin to $+jR$. We then return from $+jR$ to $-jR$ along the right semicircle, with $\theta$ decreasing from $90^\circ$ to $-90^\circ$.

The Nyquist plot is the image of this contour under $G(s)$, i.e., $\Gamma_\omega=G(\Gamma_N)$. Instead of plotting $1+G(s)$ and analyzing encirclements of the origin, we directly plot $G(s)$ and analyze encirclements of $-1$.

### Why is it sufficient to plot $G(j\omega)$ for $\omega\in[0,\infty)$?

Although $\Gamma_N$ consists of three parts, for a proper rational transfer function with real coefficients and no imaginary-axis poles, we only need to plot its positive-frequency response.

**1. Negative frequencies:** Since the coefficients of $G(s)$ are real, we have

$$
    G(\bar{s})=\overline{G(s)}.
$$

In particular, for $s=j\omega$, we obtain

$$
    \boxed{G(-j\omega)=\overline{G(j\omega)}}.
$$

Taking the complex conjugate of a complex number corresponds to reflecting it with respect to the real axis. Thus, the part of the Nyquist plot corresponding to $\omega\in(-\infty,0]$ is obtained by reflecting the plot for $\omega\in[0,\infty)$ with respect to the real axis. The negative-frequency branch is traversed from $\omega=-\infty$ to $\omega=0$.

**2. The infinite semicircle:** For $s=Re^{j\theta}$ with $R\rightarrow\infty$, the image of the entire semicircle under a proper rational transfer function collapses to the single point $G(\infty)=\lim_{\omega\rightarrow\infty}G(j\omega)$. The highest powers of $s$ in the numerator and denominator determine this limit, independently of the direction of approach to infinity. This point is the origin if $G(s)$ is strictly proper. We will demonstrate this using asymptotic analysis in Exercise 1.

Thus, once we plot $G(j\omega)$ for $\omega\in[0,\infty)$, we can reconstruct the entire limiting Nyquist plot without separately plotting the other two parts of the contour. If $G(s)$ has poles on the imaginary axis, we must additionally account for the small semicircles around those poles, as discussed later in this recitation. If $G(\infty)=-1$, the limiting contour passes through the critical point, so the usual encirclement test requires additional care.

## Magnitude Function of a Transfer Function

Consider the transfer function:

$$
    H(j\omega)=\frac{j\omega(j\omega+a)(j\omega-d)}{(j\omega+b)(j\omega-c)j\omega},\quad a,b,c,d>0.
$$

For $\omega>0$, the magnitude function of $H(j\omega)$ is

$$
    \big|H(j\omega)\big|=\frac{\omega\sqrt{\omega^2+a^2}\sqrt{\omega^2+d^2}}{\omega\sqrt{\omega^2+b^2}\sqrt{\omega^2+c^2}}.
$$

```{prf:remark}
If we write

$$
     H(j\omega)=\frac{a+jb}{c+jd},\quad a,b,c,d\in\mathbb{R},\quad c+jd\ne0,
$$
	
then
	
$$
    \big|H(j\omega)\big|=\frac{\sqrt{a^2+b^2}}{\sqrt{c^2+d^2}}.
$$
	
```
## Phase Function of a Transfer Function

Consider the transfer function:

$$
    H(j\omega)=\frac{j\omega(j\omega+a)(j\omega-d)}{(j\omega+b)(j\omega-c)j\omega},\quad a,b,c,d>0.
$$

For $\omega>0$, the phase is the sum of the phases of the numerator factors minus the sum of the phases of the denominator factors. For a factor $a+j\omega$ with $a>0$, the phase is $\tan^{-1}(\omega/a)$. A zero at the origin contributes $90^\circ$, whereas a pole at the origin contributes $-90^\circ$.

```{prf:remark}
The principal value of $\tan^{-1}(x)$ lies between $-90^\circ$ and $90^\circ$. Therefore, for $\omega>0$, a factor $-a+j\omega$ with $a>0$ lies in the upper-left quadrant, and its phase is $180^\circ+\tan^{-1}(\omega/(-a))$. This correction is needed for factors associated with right-half-plane poles or zeros. Remember to subtract the entire phase of a denominator factor.
```

We obtain

$$
    \angle H(j\omega)=90^\circ+\tan^{-1}\big(\frac{\omega}{a}\big)+\tan^{-1}\big(\frac{\omega}{-d}\big)+180^\circ-\tan^{-1}\big(\frac{\omega}{b}\big)-\tan^{-1}\big(\frac{\omega}{-c}\big)-180^\circ-90^\circ.
$$

Recall that

$$
    \lim_{\theta\rightarrow\infty}\tan^{-1}(\theta)=90^\circ,\;\lim_{\theta\rightarrow-\infty}\tan^{-1}(\theta)=-90^\circ,\;\lim_{\theta\rightarrow0}\tan^{-1}(\theta)=0.
$$

When angles are expressed in radians, $\tan^{-1}(\theta)\approx\theta$ for $|\theta|\ll1$. Finally, we use the following identity:

```{math}
:label: eq:arctan_formula
    \tan^{-1}(\alpha)\pm\tan^{-1}(\beta)\equiv\tan^{-1}\Big(\frac{\alpha\pm\beta}{1\mp \alpha\beta}\Big)\pmod{180^\circ}.
```

This identity is valid modulo $180^\circ$ (when the denominator is nonzero), so we must keep track of the correct phase quadrant.

```{prf:remark}
Every nonzero complex number $z=x+jy$ can be written in terms of its magnitude and phase: $z=re^{j\theta}$, where $r=|z|$ is its distance from the origin and $\theta$ is its angle with respect to the positive real axis. Positive angles are measured in the counter-clockwise direction. The phase of $z=0$ is undefined. 

<div style="text-align:center;">
<a href="https://mybinder.org/v2/gh/Omrid1994/intro_to_control_recs/main?urlpath=voila/render/complex_number.ipynb" target="_blank" rel="noopener noreferrer" style="display:inline-block; font-size:18px; padding:10px 20px; background-color:#0078D4; color:white; border:none; border-radius:5px; text-decoration:none; cursor:pointer;">
    💡 Click to Open Interactive Complex Number Plot
</a>
</div>


```
## Nyquist Plot Drawing Rules


1. Substitute $s=j\omega$ in $G(s)$.
2. Compute $\big|G(j\omega)\big|$ and $\angle G(j\omega)$.
3. Evaluate $\big|G(j\omega)\big|$ and $\angle G(j\omega)$ at $\omega\rightarrow0$ and $\omega\rightarrow\infty$.
4. Evaluate the trend of the curve.
5. Find intersections with the real and imaginary axes. 
6. Draw the curve for $\omega\in[0,\infty)$. 
7. Reflect with respect to the real axis to obtain the negative-frequency branch, traversed from $\omega=-\infty$ to $\omega=0$. If needed, include the images of any indentations around imaginary-axis poles.


```{prf:remark}
For a proper rational transfer function with real coefficients and no imaginary-axis poles, the full Nyquist plot is obtained from the frequency response $G(j\omega)$ for all $\omega\in\mathbb{R}$, together with its limiting point at infinity. If there are poles on the imaginary axis, the images of the corresponding indentations must also be included.
```

```{prf:remark}
The intersection with the real axis can be obtained by finding the values of $\omega\geq0$ such that

$$
    \operatorname{Im}\big(G(j\omega)\big)=0.
$$

After finding the relevant frequencies, we evaluate $G(j\omega)$ to locate the real-axis intersections. At points where $G(j\omega)\neq0$, we can alternatively find the frequencies using

$$
    \angle G(j\omega)=180^\circ\ell,\qquad \ell\in\mathbb{Z}.
$$

```

```{prf:remark}
The intersection with the imaginary axis can be obtained by finding the values of $\omega\geq0$ such that

$$
    \operatorname{Re}\big(G(j\omega)\big)=0.
$$

After finding the relevant frequencies, we evaluate $G(j\omega)$ to locate the imaginary-axis intersections. At points where $G(j\omega)\neq0$, we can alternatively find the frequencies using

$$
    \angle G(j\omega)=90^\circ+180^\circ\ell,\qquad \ell\in\mathbb{Z}.
$$

```

```{prf:remark}
One way to find the direction of the curve is to examine the phase as $\omega$ increases. An increasing phase corresponds to counter-clockwise angular motion around the origin, whereas a decreasing phase corresponds to clockwise angular motion. The Bode phase plot can help determine this direction. However, the phase need not be monotonic: the direction can change with frequency. Moreover, rotation around the origin is not the same as an encirclement of the critical point $-1$. Track the curve as $\omega$ increases and mark arrows to indicate its direction.
```

## Stability Condition


- $P$ is the number of right-half-plane poles of $G(s)$, counted with multiplicity.
- $N$ is the net number of **counter-clockwise** encirclements around $-1$.
- $Z$ is the number of right-half-plane poles of $T(s)$, counted with multiplicity.

By the Nyquist criterion,

$$
    N=P-Z.
$$

For internal stability of a well-posed feedback interconnection, we require $Z=0$, i.e., $N=P$, no poles of $T(s)$ on the imaginary axis, and no hidden unstable pole-zero cancellations.

```{prf:remark}
Note that a clockwise encirclement around $-1$ counts as a negative value for $N$. That is, if we have two clockwise encirclements around $-1$, then $N=-2$.
```

### Exercise 1

Consider the unity negative-feedback system with

$$
C(s)=1,\quad P(s)=\frac{150}{(s+2)(s+5)(s+10)}.
$$

Determine, using the Nyquist stability criterion, whether the closed-loop system is stable.

### Solution

In this case

$$
    G(s)=C(s)P(s)=\frac{150}{(s+2)(s+5)(s+10)}.
$$


1. **Substitute $s=j\omega$**:
   
Substituting $s=j\omega$, we have

$$
    G(j\omega)=\frac{150}{(j\omega+2)(j\omega+5)(j\omega+10)}.
$$

2. **Compute the Argument and Magnitude of $G(j\omega)$**:

In this case, we have

$$
    \big|G(j\omega)\big|=\frac{150}{\sqrt{\omega^2+4}\sqrt{\omega^2+25}\sqrt{\omega^2+100}}.
$$

Moreover,

$$
    \angle G(j\omega)=-\tan^{-1}\big(\frac{\omega}{2}\big)-\tan^{-1}\big(\frac{\omega}{5}\big)-\tan^{-1}\big(\frac{\omega}{10}\big).
$$

3. **Limits of Phase and Magnitude**:

By substitution:

$$
    \big|G(j\cdot0)\big|=\frac{150}{\sqrt{4}\sqrt{25}\sqrt{100}}=\frac{150}{2\cdot5\cdot10}=1.5.
$$

$$
    \angle G(j\cdot0)=-\tan^{-1}(0)-\tan^{-1}(0)-\tan^{-1}(0)=0^\circ.
$$

Thus, the curve starts at $G(0)=1.5$ on the positive real axis. At high frequencies,

$$
    \lim_{\omega\rightarrow\infty}\big|G(j\omega)\big|=0.
$$

$$
    \lim_{\omega\rightarrow\infty}\angle G(j\omega)=-90^\circ-90^\circ-90^\circ=-270^\circ.
$$

Thus, as $\omega\rightarrow\infty$, the curve approaches the origin from above.

**Analysis of the semicircle at infinity:**

Recall that the semicircle of the Nyquist contour is parametrized by

$$
    s=Re^{j\theta},\qquad
    R\to\infty,\qquad
    \theta:\frac{\pi}{2}\to-\frac{\pi}{2}.
$$

Substituting into the transfer function,

$$
    G(Re^{j\theta})=
    \frac{150}{
    (Re^{j\theta}+2)
    (Re^{j\theta}+5)
    (Re^{j\theta}+10)
    }.
$$

Extracting $R$ from each factor yields

$$
    G(Re^{j\theta})=
    \frac{\dfrac{150}{R^3}}{
    \left(e^{j\theta}+\frac{2}{R}\right)
    \left(e^{j\theta}+\frac{5}{R}\right)
    \left(e^{j\theta}+\frac{10}{R}\right)
    }.
$$

Taking the limit as $R\to\infty$, we obtain

$$
    \boxed{
        \lim_{R\to\infty}G(Re^{j\theta})
        =\frac{0}{e^{3j\theta}}=0
    }
$$

independently of $\theta$.

4. **Trend of the Nyquist Curve**:

It is evident that the phase decreases as $\omega$ increases. Thus, we start at $|G(j0)|$ with zero phase and approach the origin with limiting phase $-270^\circ$. Since the phase decreases, the trend will be clockwise.

5. **Intersection with the Real Axis**:

We compare the argument of $G(j\omega)$ to $-180^\circ$ to find the values of $\omega$ for which we cross the real axis:

```{math}
:label: eq:phase_real
    -\Big(\tan^{-1}\big(\frac{\omega}{2}\big)+\tan^{-1}\big(\frac{\omega}{5}\big)+\tan^{-1}\big(\frac{\omega}{10}\big)\Big)=-180^\circ.
```

We use {eq}`eq:arctan_formula` twice, keeping track of the phase modulo $180^\circ$:

:::{admonition} Click here for the derivation
:class: seealso, dropdown

For the sum of the first two terms, we have

$$
    \tan\left(\tan^{-1}\big(\frac{\omega}{2}\big)+\tan^{-1}\big(\frac{\omega}{5}\big)\right)
    =\frac{\frac{\omega}{2}+\frac{\omega}{5}}{1-\frac{\omega}{2}\frac{\omega}{5}}
    =\frac{7\omega}{10-\omega^2}.
$$

Applying the tangent addition formula a second time, we obtain

$$
    \begin{aligned}
        &\tan\left(\tan^{-1}\big(\frac{\omega}{2}\big)+\tan^{-1}\big(\frac{\omega}{5}\big)+\tan^{-1}\big(\frac{\omega}{10}\big)\right)\\
        &\qquad=\frac{\frac{7\omega}{10-\omega^2}+\frac{\omega}{10}}{1-\frac{7\omega}{10-\omega^2}\frac{\omega}{10}}\\
        &\qquad=\frac{70\omega+\omega(10-\omega^2)}{10(10-\omega^2)-7\omega^2}\\
        &\qquad=\frac{\omega(80-\omega^2)}{100-17\omega^2}.
    \end{aligned}
$$

:::

Taking $\tan(\cdot)$ on both sides of {eq}`eq:phase_real` gives (where the tangent is defined)

$$
    \frac{\omega(80-\omega^2)}{100-17\omega^2}=\tan(180^\circ)=0.
$$

Since the tangent is periodic, we must check that the solution also has the desired phase of $-180^\circ$.

The solutions for the numerator are

$$
    \omega=0,\sqrt{80}.
$$

We already know that $\omega=0$ gives the starting point on the positive real axis. The other solution, $\omega=\sqrt{80}$, gives the intersection with the negative real axis:

$$
    \big|G(j\sqrt{80})\big|=\frac{150}{1260}=\frac{5}{42}\approx0.12,\quad \angle G(j\sqrt{80})=-180^\circ.
$$

Thus, the intersection is at $-5/42$ on the negative real axis. We leave the intersection with the imaginary axis as a homework exercise. 

We can now plot the Nyquist curve:

```{figure} images/Rec6/r6_ex1_nyquist.png
---
width: 70%
name: fig:R6_EX1
---
Nyquist plot of $G(s)=\frac{150}{(s+2)(s+5)(s+10)}$.
```

We move on to stability. $G(s)$ has no right-half-plane poles, so $P=0$. We have no encirclements of $-1$ in {numref}`fig:R6_EX1`, so $N=0$. We thus have

$$
    N=P-Z\rightarrow 0=0-Z\rightarrow Z=0.
$$

The Nyquist plot does not pass through $-1$, so there are no closed-loop characteristic roots on the imaginary axis. The closed-loop system is stable. 

## Effect of Gain on the Nyquist Plot

One of the factors determining stability is the intersection of the Nyquist curve with the negative real axis. The location of this intersection can be found by substituting the relevant frequency into the magnitude expression. Multiplying a transfer function by a constant gain scales the magnitude by the absolute value of that gain, thereby scaling the Nyquist curve radially about the origin. 

More precisely, for a given transfer function $G(s)$ and a real constant $k$, we have:

$$
\big|kG(s)\big|=|k|\cdot\big|G(s)\big|.
$$


1. If $k > 1$, the Nyquist curve expands.
2. If $0 < k < 1$, the Nyquist curve contracts.
3. If $k<0$, the Nyquist curve rotates by $180^\circ$ around the origin and expands if $|k|>1$, or contracts if $0<|k|<1$. The direction of traversal is unchanged.
4. If $k=0$, the entire curve collapses to the origin.


### Example

The following figure shows the Nyquist plots of the transfer function

$$
G(s) = \frac{k}{s+2},\quad k=-1,0.5,1,2.
$$

```{figure} images/Rec6/r6_nyquist_different_k.png
---
width: 70%
name: fig:r6_different_k
---
Nyquist plot of $G(s)=\frac{k}{s+2}$ for $k=-1,0.5,1,2$.
```

```{prf:remark}
Note that if $a_1,...,a_n$ are the intersection points of the Nyquist plot of $G(s)$ with the real axis, then $ka_1,...,ka_n$ are the intersection points of the Nyquist plot of $kG(s)$ with the real axis. 
```

```{prf:remark}
For negative $k$, multiplying the curve by $k$ preserves the order in which its points are traversed. The resulting rotation by $180^\circ$ is about the origin, not a reflection across either axis.
```


### Exercise 2

Draw the Nyquist plot of 

$$
    G(s)=\frac{k}{(s+1)(s-1)},\quad k>0.
$$

### Solution

1. **Substitute $s=j\omega$**:

In this case

$$
    G(j\omega)=\frac{k}{(j\omega+1)(j\omega-1)}=-\frac{k}{\omega^2+1}.
$$
	
For every finite $\omega\geq0$ and $k>0$, $G(j\omega)$ is a negative real number. Therefore, the phase is $-180^\circ$ (equivalently, $180^\circ$), and its magnitude is

$$
    |G(j\omega)|=\frac{k}{\omega^2+1}.
$$

2. **Value at $\omega\rightarrow0$ and $\omega\rightarrow\infty$**:

Evaluating the limits, we obtain

$$
\lim_{\omega \to 0} G(j\omega) = -k, \quad \lim_{\omega \to \infty} G(j\omega) = 0.
$$

As $\omega$ increases from zero to infinity, the magnitude decreases and the curve moves along the real axis from $-k$ towards the origin. The negative-frequency branch traverses the same segment in the opposite direction. The limiting semicircle maps to the origin, so the full Nyquist plot traces the same real-axis segment twice, without enclosing any area.

```{figure} images/Rec6/download(2).png
---
width: 70%
name: fig:R6_EX2
---
Nyquist plot of $G(s)=\frac{2}{(s+1)(s-1)}$.
```

$G(s)$ has one right-half-plane pole, meaning:

$$
P = 1.
$$

By applying the Nyquist criterion:

$$
N=P-Z\rightarrow N=1-Z\rightarrow Z=1-N.
$$

For stability, we need one counter-clockwise encirclement of $-1$, and the curve must not pass through $-1$.

- If $0<k<1$, the segment lies strictly to the right of $-1$. Hence $N=0$ and $Z=1$: the closed-loop system is unstable.
- If $k=1$, the plot passes through $-1$ at $\omega=0$, so the closed-loop system has a pole at the origin.
- If $k>1$, the plot passes through $-1$ at $\omega=\pm\sqrt{k-1}$. The closed-loop system has purely imaginary poles.

For the latter two cases, the usual encirclement count about $-1$ is not defined because the curve passes through that point. The system is therefore not asymptotically stable for any $k>0$.

<div style="text-align:center;">
<a href="https://mybinder.org/v2/gh/Omrid1994/intro_to_control_recs/main?urlpath=voila/render/Nyquist_ex2.ipynb" target="_blank" rel="noopener noreferrer" style="display:inline-block; font-size:18px; padding:10px 20px; background-color:#0078D4; color:white; border:none; border-radius:5px; text-decoration:none; cursor:pointer;">
    📊 Click to Open Interactive Nyquist of Exercise 2
</a>
</div>

```{prf:remark}
If the Nyquist plot of $G(s)$ passes through $-1$ at a finite frequency $\omega$, then $1+G(j\omega)=0$. Consequently, the closed-loop system has a characteristic root on the imaginary axis (including possibly the origin) and is not asymptotically stable. This can correspond to a stability boundary; other unstable roots may also be present.
```

## Nyquist Plot of a Transfer Function with Imaginary-Axis Poles

The argument principle requires that no pole lie on the contour. If $G(s)$ has a pole on the imaginary axis, we make a small semicircular indentation to the right of the imaginary axis, excluding the pole from the enclosed region. We then take the radius of the indentation to zero. 

```{figure} images/Rec6/r6_pole_at_Zero.png
---
width: 70%
name: fig:r6_pole_at_origin
---
Nyquist contour with a small right-half-plane indentation around the pole at the origin.
```

We draw the imaginary-axis branches as usual, and parametrize the indentation around the origin by

$$
    s=\varepsilon e^{j\theta},\qquad \varepsilon\rightarrow0,\qquad\theta:-90^\circ\rightarrow90^\circ.
$$

Because the imaginary axis is traversed upwards, the indentation is traversed counter-clockwise in the $s$-plane, from $-j\varepsilon$ to $+j\varepsilon$. Evaluating the magnitude and phase of $G(\varepsilon e^{j\theta})$ as $\varepsilon\rightarrow0$ determines the direction and location of its image in the $G$-plane. 


### Exercise 3

Draw the Nyquist plot of

$$
    G(s)=\frac{s+1}{s(s+3)(s+10)}.
$$

For what values of the real gain $k$ is the unity negative-feedback system with open-loop transfer function $kG(s)$ internally stable?

### Solution


1. **Substituting $s = j\omega$**:

$$
G(j\omega) = \frac{j\omega+1}{j\omega (j\omega + 3)(j\omega+10)}.
$$

2.  **Magnitude and Phase Expressions**: 

The magnitude is given by:

$$
|G(j\omega)| = \sqrt{\frac{\omega^2+1}{\omega^2(\omega^2+9)(\omega^2+100)}}.
$$

The expression for the phase is:

$$
    \angle G(j\omega)=-90^\circ+\tan^{-1}(\omega)-\tan^{-1}\big(\frac{\omega}{3}\big)-\tan^{-1}\big(\frac{\omega}{10}\big).
$$

Note that $-90^\circ$ is due to the pole at the origin.

3. **Boundary Analysis**:

Checking the limits:

$$
    \lim_{\omega\to0^+}|G(j\omega)|=\infty.
$$

$$
    \lim_{\omega\to0^+}\angle G(j\omega)=-90^\circ.
$$

The positive-frequency branch starts at infinity in the direction of the negative imaginary axis. 

$$
    \lim_{\omega\to\infty}|G(j\omega)|=0,
$$

since the denominator is dominant.

$$
    \lim_{\omega\to\infty}\angle G(j\omega)=-90^\circ+90^\circ-90^\circ-90^\circ=-180^\circ.
$$

The curve approaches the origin in the direction of the negative real axis.

Since the positive-frequency branch starts at infinity, we examine its real part as $\omega\to0^+$ to determine whether there is a vertical asymptote. We also examine the real and imaginary parts to determine how the curve approaches the origin.

We explicitly write the real and imaginary parts of the transfer function:

$$
    \begin{aligned}
    G(j\omega) &= \frac{j\omega+1}{j\omega (j\omega + 3)(j\omega+10)}\\
     &=\frac{j\omega+1}{-13\omega^2+j\omega(30-\omega^2)}\\
     &=\frac{j\omega+1}{-13\omega^2+j\omega(30-\omega^2)}\cdot\frac{-13\omega^2-j\omega(30-\omega^2)}{-13\omega^2-j\omega(30-\omega^2)}.
    \end{aligned}
$$

After simplifying the expression and separating the real and imaginary parts, we obtain

```{math}
:label: eq:G_real_img
    G(j\omega)=\frac{17-\omega^2}{(30-\omega^2)^2+169\omega^2}-j\frac{12\omega^2+30}{\omega\big((30-\omega^2)^2+169\omega^2\big)}.
```

We are interested in the real part as $\omega\to0^+$:

$$
    \lim_{\omega\to0^+}\operatorname{Re}G(j\omega)=\frac{17}{30^2}\approx0.02.
$$

The curve begins at negative imaginary infinity and initially moves upwards along the vertical asymptote $x=17/900\approx0.02$, to the right of the imaginary axis.

4. **Intersection with the Imaginary Axis**:

To find intersections with the imaginary axis, we set the real part to zero:

$$
\operatorname{Re}\big(G(j\omega)\big)=\frac{17-\omega^2}{(30-\omega^2)^2+169\omega^2}=0.
$$

The origin is already obtained in the limit $\omega\to\infty$. To find a finite-frequency intersection with the imaginary axis, we set the numerator to zero:

$$
    17-\omega^2=0\rightarrow \omega=\sqrt{17}.
$$

Substituting this value in the imaginary part, we determine the intersection point:

$$
\operatorname{Im}(G(j\sqrt{17})) = -\frac{12\cdot17+30}{\sqrt{17}\big((30-17)^2+169\cdot17\big)}\approx-0.02.
$$

For every finite $\omega>0$, the imaginary part is strictly negative, so there are no finite-frequency intersections with the real axis. As $\omega\to\infty$, both the real and imaginary parts are negative and approach zero; the curve approaches the origin from the lower-left quadrant. We obtain the following positive-frequency branch:

```{figure} images/Rec6/r6_ex3_half.png
---
width: 70%
name: fig:r6_ex3_positive_frequency
---
Positive-frequency branch of the Nyquist plot of $G(s)=\frac{s+1}{s(s+3)(s+10)}$.
```

5. **Handling the Pole at the Origin**:

We substitute $s=\varepsilon e^{j\theta}$ in $G(s)$:

$$
G(s=\varepsilon e^{j\theta}) = \frac{\varepsilon e^{j\theta}+1}{\varepsilon e^{j\theta}(\varepsilon e^{j\theta}+3)(\varepsilon e^{j\theta}+10)}.
$$

We evaluate each expression in brackets separately for $\varepsilon\rightarrow0$:

$$
    \begin{aligned}
    \varepsilon e^{j\theta}+1&\approx1,\\
    \varepsilon e^{j\theta}+3&\approx3,\\
    \varepsilon e^{j\theta}+10&\approx10.
    \end{aligned}
$$

We thus have

$$
    G(s=\varepsilon e^{j\theta})\underbrace{\approx}_{\varepsilon\rightarrow0}\frac{1}{30\varepsilon}e^{-j\theta}.
$$

As $\varepsilon\rightarrow0$, 

$$
    \Big|\frac{1}{30\varepsilon}e^{-j\theta}\Big|\rightarrow\infty.
$$

Clearly,

$$
    \angle \frac{1}{30\varepsilon}e^{-j\theta}=-\theta.
$$

As $\theta$ increases from $-90^\circ$ to $90^\circ$, the phase $-\theta$ decreases from $90^\circ$ to $-90^\circ$. Thus, in the $G$-plane, the indentation maps asymptotically to a clockwise semicircle of radius $1/(30\varepsilon)\to\infty$ in the right half-plane, starting at positive imaginary infinity and ending at negative imaginary infinity.

Altogether, the Nyquist plot is:

```{figure} images/Rec6/r6_ex3.png
---
width: 70%
name: fig:r6_ex3
---
Nyquist plot of $G(s)=\frac{s+1}{s(s+3)(s+10)}$.
```

The image of the indentation extends arbitrarily far into the right half of the $G$-plane as $\varepsilon\to0$. Any finite semicircle shown in the figure is therefore schematic. 

Regarding stability, $G(s)$ has no right-half-plane poles, so $P=0$. We have

$$
    N=P-Z\rightarrow Z=P-N\rightarrow Z=-N.
$$

For $k>0$, the finite-frequency branches do not cross the real axis and the image of the indentation closes through the right half of the $G$-plane. Hence the curve does not encircle $-1$, and $N=0$. There are no closed-loop roots on the imaginary axis, so the system is internally stable for every $k>0$.

For $k=-1$, the curve is rotated by $180^\circ$ about the origin:

```{figure} images/Rec6/r6_ex3_negative.png
---
width: 70%
name: fig:r6_ex3_negative
---
Nyquist plot of $-G(s)=-\frac{s+1}{s(s+3)(s+10)}$.
```

For every $k<0$, this rotated curve is scaled radially by $|k|$. Its infinite semicircle closes through the left half of the $G$-plane, and it makes one clockwise encirclement of $-1$. Thus, $N=-1$ and

$$
    Z=-N=1.
$$

The closed-loop system is therefore unstable for every $k<0$.

For $k=0$, there is no feedback action and the plant's pole at the origin remains an internal characteristic root. Although the loop transfer function collapses to zero, this does not imply internal stability.

To summarize, the closed-loop system is internally stable if and only if $k>0$.

### Exercise 4

Draw the Nyquist plot of

$$
    G(s)=\frac{8(s-25)}{s^2+4s+70}.
$$

For which values of the real gain $k$ is the unity negative-feedback system with open-loop transfer function $kG(s)$ internally stable?

### Solution


1. **Substitute $s=j\omega$**:

We have

$$
    G(j\omega)=\frac{8(j\omega-25)}{(j\omega)^2+4j\omega+70}=\frac{8(j\omega-25)}{70-\omega^2+4j\omega}.
$$

2. **Magnitude and Phase Analysis**:

We compute the magnitude function for $G(j\omega)$:

$$
    \big|G(j\omega)\big|=\frac{\sqrt{64\omega^2+(200)^2}}{\sqrt{\big(70-\omega^2\big)^2+16\omega^2}}.
$$

Evaluating the limits at $\omega=0$ and $\omega\to\infty$, we obtain

$$
    \big|G(0)\big|=\frac{200}{70}=\frac{20}{7}\approx2.86,\qquad \lim_{\omega\to\infty}|G(j\omega)|=0.
$$

The last result follows because the degree of the denominator exceeds that of the numerator.

The denominator has complex-conjugate roots, so it cannot be factored over $\mathbb{R}$ into the form

$$
(s + a)(s + b)
$$

with real $a$ and $b$. We can instead compute the phase of the quadratic factor directly, taking its quadrant into account. 

Rather than deriving a complete phase expression at this stage, we evaluate $G(j\omega)$ at $\omega=0$ and as $\omega\to\infty$ to determine its limiting directions. 

$$
    G(0)=-\frac{8\cdot25}{70}.
$$

This is a negative real number, so we choose the initial phase $-180^\circ$. As $s\to\infty$, we carry out an asymptotic analysis by keeping only the dominant terms in the numerator and denominator:

$$
    G(s)\underbrace{\approx}_{s\rightarrow\infty}\frac{8s}{s^2}=\frac{8}{s}.
$$

Clearly,

$$
    \angle\frac{8}{j\omega}=-90^\circ,\qquad \omega>0,
$$

so,

$$
    \lim_{\omega\to\infty}\angle G(j\omega)\equiv-90^\circ\pmod{360^\circ}.
$$

With a continuous (unwrapped) phase starting at $-180^\circ$, the limiting phase is $-450^\circ$, equivalently $-90^\circ$. To summarize,

$$
    \begin{aligned}
        |G(0)|&=\frac{20}{7}, & \angle G(0)&=-180^\circ,\\
        \lim_{\omega\to\infty}|G(j\omega)|&=0, & \lim_{\omega\to\infty}\angle G(j\omega)&=-450^\circ.
    \end{aligned}
$$

3. **Curve Trend**:

For positive frequencies, the numerator $8(-25+j\omega)$ has continuous phase $-180^\circ-\tan^{-1}(\omega/25)$, which decreases from $-180^\circ$ to $-270^\circ$. The denominator $70-\omega^2+4j\omega$ has a phase that increases continuously from $0^\circ$ to $180^\circ$. Since the denominator phase is subtracted, the total phase decreases continuously from $-180^\circ$ to $-450^\circ$. Thus, the positive-frequency branch moves clockwise around the origin.

4. **Intersections with the Real Axis**:

To find the intersections with the real axis, we decompose $G(j\omega)$ into its real and imaginary parts. The intersection with the real axis occurs where the imaginary part is zero:

$$
    \begin{aligned}
    G(j\omega)&=\frac{8(j\omega-25)}{70-\omega^2+4j\omega}\cdot\frac{70-\omega^2-4j\omega}{70-\omega^2-4j\omega}\\
    &=\frac{32\omega^2-200(70-\omega^2)}{(70-\omega^2)^2+16\omega^2}+j\frac{8\omega(70-\omega^2)+800\omega}{(70-\omega^2)^2+16\omega^2}.
    \end{aligned}
$$

Setting the imaginary part to zero:

$$
8\omega(70-\omega^2)+800\omega=0.
$$

Solving for $\omega$:

$$
\omega=0,\quad\omega=\pm\sqrt{170}.
$$

For $\omega=0$, we already found the starting point on the negative real axis. Since we are constructing the positive-frequency branch, we now use $\omega=\sqrt{170}$. The negative-frequency point follows from conjugate symmetry. Substitution yields an intersection on the positive real axis:

$$
G(j\sqrt{170})=\frac{32\cdot(\sqrt{170})^2-200\big(70-(\sqrt{170})^2\big)}{\big(70-(\sqrt{170})^2\big)^2+16\cdot(\sqrt{170})^2}=2.
$$

That is, $|G(j\sqrt{170})|=2$, with unwrapped phase $-360^\circ$ (equivalently, $0^\circ$).

We can now draw the Nyquist plot:

```{figure} images/Rec6/r6_ex4_nyquist1.png
---
width: 70%
name: fig:r6_ex4_nominal
---
Nyquist plot of $G(s)=\frac{8(s-25)}{s^2+4s+70}$.
```

We now move on to stability. The poles of $G(s)$ are 

$$
    s^2+4s+70=0\rightarrow s=-2\pm j\sqrt{66}.
$$

There are no poles in the right half-plane, so $P=0$. We have

$$
    N=P-Z\rightarrow Z=P-N=-N.
$$

The curve has one clockwise encirclement of $-1$, so $N=-1$. Therefore,

$$
    Z=1,
$$

and the system is unstable for $k=1$. Now suppose we multiply the open-loop transfer function by a positive gain $k$:

```{figure} images/Rec6/r6_ex4_nyquistk.png
---
width: 70%
name: fig:r6_ex4_positive_gain
---
Nyquist plot of $kG(s)=k\frac{8(s-25)}{s^2+4s+70}$.
```

The negative real-axis intersection of $kG(s)$ is $-20k/7$. If $k>1$, the curve expands away from the origin; if $0<k<1$, it contracts towards the origin. We want no encirclements of $-1$. The exact positive-gain stability boundary is determined by

$$
    -\frac{20k}{7}=-1\quad\Longrightarrow\quad k=\frac{7}{20}.
$$

The following figure illustrates the curve near this boundary:

```{figure} images/Rec6/r6_ex4_nyquist_verge.png
---
width: 70%
name: fig:r6_ex4_positive_boundary
---
Nyquist plot near the positive-gain stability boundary $k=7/20$ (the original figure uses the rounded approximation $k=1/2.85$).
```

At the exact boundary $k=7/20$, the Nyquist plot passes through $-1$ at $\omega=0$, so the closed-loop system has a pole at the origin and is not asymptotically stable. For smaller positive gains, the curve contracts towards the origin and there are no encirclements of $-1$. For larger positive gains, there is one clockwise encirclement. Thus, among positive gains, the system is stable for

$$
    0<k<\frac{7}{20}.
$$

For negative gains, the Nyquist curve is rotated by $180^\circ$ around the origin and scaled by $|k|$. The negative-gain case is illustrated below:

```{figure} images/Rec6/r6_ex4_nyquist_negative_k.png
---
width: 70%
name: fig:r6_ex4_negative_gain
---
Nyquist plot of $kG(s)$ for a negative gain $k$.
```

The direction of traversal is unchanged. Since the positive real-axis intersection of $G(s)$ is $2$, the negative real-axis intersection of $kG(s)$ for $k<0$ is $2k$. The negative-gain stability boundary is given by

$$
    2k=-1\quad\Longrightarrow\quad k=-\frac12.
$$

The following figure illustrates this boundary:

```{figure} images/Rec6/r6_ex4_nyquist_negative_k_half.png
---
width: 70%
name: fig:r6_ex4_negative_boundary
---
Nyquist plot of $-\frac{1}{2}\cdot G(s)=-\frac{1}{2}\cdot\frac{8(s-25)}{s^2+4s+70}$.
```

<div style="text-align:center;">
<a href="https://mybinder.org/v2/gh/Omrid1994/intro_to_control_recs/main?urlpath=voila/render/nyquist_slider.ipynb" target="_blank" rel="noopener noreferrer" style="display:inline-block; font-size:18px; padding:10px 20px; background-color:#0078D4; color:white; border:none; border-radius:5px; text-decoration:none; cursor:pointer;">
    🚀 Click to Open Interactive Nyquist Plot
</a>
</div>

At $k=-1/2$, the curve passes through $-1$ at $\omega=\pm\sqrt{170}$, so the system has purely imaginary characteristic roots. For $-1/2<k<0$, the absolute gain is smaller, the curve contracts towards the origin, and there are no encirclements of $-1$. For $k<-1/2$, the curve makes two clockwise encirclements of $-1$, so the closed-loop system is unstable. Hence the stable negative gains satisfy

$$
    -\frac12<k<0.
$$

When $k=0$, the plant has only left-half-plane poles and the feedback interconnection remains internally stable. Combining all cases, the exact stability range is

$$
    \boxed{-\frac12<k<\frac7{20}.}
$$