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

as a shorthand way that compresses a complex set of points easily.

## Other Prerequisites
Fourier states that any function can be made from the sum of $\sin$ waves. Our goal is to find the frequencies of the $\sin$ waves that will build to our original function, $f(x)$. 

Review the structure of a $\sin$ wave:
$$
y = a \cdot \sin(fx + h) + k
$$
Where
$y$ is our result
$a$ is our amplitude
$f$ is our frequency
$h$ is our phase shift
and $k$ is our vertical shift.

### Back to the transform

The fundamental idea is to wrap our function around a circle and find what frequencies of wrapping leads to the highest distance between our center and center of mass. Over the whole function, our Fourier Transform will peak when it reaches valid frequencies used to build our function. We can use the strength with all the sum of $\sin$s and build an accurate recreation of our function.

We will wrap this by having the magnitude:

$$
f(t)
$$

Which we integrate from $-\infty$ to $\infty$.

$$
\int_{-\infty}^{\infty}f(t)dt
$$

This gets us the magnitude for each point, with the point being turned in the direction based on that time and the frequency $x$, our input. These points are:

$$
e^{-2 \pi i x}
$$

When we multiply (in the integral so its not really multiplication of the two), we get the Fourier Transform:

$$
F(x) = \int_{-\infty}^{\infty}f(t)e^{-2 \pi i x t}dt
$$

This is saying get the sum of all of them divided by the amount from $-\infty$ to $\infty$, which each of those values being points in the complex plane that are by the frequency of $xt$ and the magnitude of $t$, meaning that when $x$ lines up with a frequency in the function $f$, they sync up and end up having higher value in the Fourier Transform.

These can be reflected in patterns as shown in videos like those by 3b1b
