# The Fourier Transform

## Contents:
1. Fourier Transform
2. Complex Exponentials and how they work review


## The Fourier Transform
It is:

$$
F(\omega) = \int_{-\infty}^{\infty}x(t)e^{-j \omega t}dt
$$

We'll be using.

$$
F(x) = \int_{-\infty}^{\infty}f(t)e^{-2 \pi ixt}dt
$$

$F(x)$ represents the Fourier Transform for the frequency $x$. $f(t)$ is our sample function for the time $t$, which is integrated over $\mathbb{R}$. The $e^{-2 \pi ixt}$ term is what actually gives us the transform.

## Complex Exponentials
Euler's formula states:

$$
e^{i \theta} = \cos(\theta) + i \sin(\theta)
$$

Draw the circle to show that when you write $e^{i \theta}$ it represents the equivalent of $(\cos(\theta), \sin(\theta))$ but for the complex plane.

We use

$$e^{i \theta}$$

as a shorthand way that compresses a complex set of points.


