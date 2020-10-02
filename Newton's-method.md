Perhaps one of the most commonly used root-finding methods, **Newton's method**, also known as the **Newton-Raphson method**, named after Isaac Newton and Joseph Raphson, is a root-finding algorithm which produces successively better approximations to the roots (or zeroes) of a real-valued function. The most basic version starts with a single-variable function `f` defined for a real variable x, the function's derivative `f'`, and an initial guess `x0` for a root of f. If the function satisfies assumptions and the initial guess is close, then `x1 = x0 - f(x0)/f'(x0)` is a better approximation of the root than x0. Geometrically, (x1, 0) is the intersection of the x-axis and the tangent of the graph of f at (x0, f(x0)): that is, the improved guess is the unique root of the linear approximation at the initial point. The process is repeated as `xn+1 = xn - f(xn)/f'(xn)` until a sufficiently precise value is reached. This algorithm is first in the class of Householder's methods, succeeded by Halley's method. The method can also be extended to complex functions and to systems of equations.

# History
The name "Newton's method" is derived from Isaac Newton's description of a special case of the method in De analysi per aequationes numero terminorum infinitas (written in 1669, published in 1711 by William Jones) and in De metodis fluxionum et serierum infinitarum (written in 1671, translated and published as Method of Fluxions in 1736 by John Colson). However, his method differs substantially from the modern method given above. Newton applied the method only to polynomials, starting with an initial root estimate and extracting a sequence of error corrections. He used each correction to rewrite the polynomial in terms of the remaining error, and then solved for a new correction by neglecting higher-degree terms. He did not explicitly connect the method with derivatives or present a general formula. Newton applied this method to both numerical and algebraic problems, producing Taylor series in the latter case.

Newton may have derived his method from a similar but less precise method by Vieta. The essence of Vieta's method can be found in the work of the Persian mathematician Sharaf al-Din al-Tusi, while his successor Jamshīd al-Kāshī used a form of Newton's method to solve xP − N = 0 to find roots of N (Ypma 1995). A special case of Newton's method for calculating square roots was known since ancient times and is often called the Babylonian method.

Newton's method was used by 17th-century Japanese mathematician Seki Kōwa to solve single-variable equations, though the connection with calculus was missing.

Newton's method was first published in 1685 in A Treatise of Algebra both Historical and Practical by John Wallis. In 1690, Joseph Raphson published a simplified description in Analysis aequationum universalis. Raphson also applied the method only to polynomials, but he avoided Newton's tedious rewriting process by extracting each successive correction from the original polynomial. This allowed him to derive a reusable iterative expression for each problem. Finally, in 1740, Thomas Simpson described Newton's method as an iterative method for solving general nonlinear equations using calculus, essentially giving the description above. In the same publication, Simpson also gives the generalization to systems of two equations and notes that Newton's method can be used for solving optimization problems by setting the gradient to zero.

Arthur Cayley in 1879 in The Newton–Fourier imaginary problem was the first to notice the difficulties in generalizing Newton's method to complex roots of polynomials with degree greater than 2 and complex initial values. This opened the way to the study of the theory of iterations of rational functions.

# Description

![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/NewtonIteration_Ani.gif/300px-NewtonIteration_Ani.gif)

The function f is shown in blue and the tangent line is in red. We see that xn+1 is a better approximation than xn for the root x of the function f.

The idea is to start with an initial guess which is reasonably close to the true root, then to approximate the function by its tangent line using calculus, and finally to compute the x-intercept of this tangent line by elementary algebra. This x-intercept will typically be a better approximation to the original function's root than the first guess, and the method can be iterated.

More formally, suppose f: (a, b) → ℝ is a differentiable function defined on the interval (a, b) with values in the real numbers ℝ, and we have some current approximation xn. Then we can derive the formula for a better approximation, xn + 1 by referring to the diagram on the right. The equation of the tangent line to the curve y = f(x) at x = xn is `y = f'(xn)(x - xn) + f(xn)` where f' denotes the derivative. The x-intercept of this line (the value of x which makes y = 0) is taken as the next approximation, xn+1, to the root, so that the equation of the tangent line is satisfied when `(x, y) = (xn+1, 0): 0 = f'(xn)(xn+1 - xn) + f(xn)`. Solving for xn+1 gives `xn+1 = xn - f(xn)/f'(xn)`.

We start the process with some arbitrary initial value x0. (The closer to the zero, the better. But, in the absence of any intuition about where the zero might lie, a "guess and check" method might narrow the possibilities to a reasonably small interval by appealing to the intermediate value theorem.) The method will usually converge, provided this initial guess is close enough to the unknown zero, and that f′(x0) ≠ 0. Furthermore, for a zero of multiplicity 1, the convergence is at least quadratic (see rate of convergence) in a neighbourhood of the zero, which intuitively means that the number of correct digits roughly doubles in every step. More details can be found in the analysis section below.

Householder's methods are similar but have higher order for even faster convergence. However, the extra computations required for each step can slow down the overall performance relative to Newton's method, particularly if f or its derivatives are computationally expensive to evaluate. For a fractal, this means that the higher order it is, there are going to be less interesting patterns.

# How fractals are generated

To represent fractals, we have to rely on the complex plane. Hence, x is not the only number we will need - x is only the real number, but what about the imaginary number? It shall be denoted as y. An imaginary number is a complex number that can be written as a real number multiplied by the imaginary unit i, which is equal to the square root of -1. The most commonly used complex number is `z = x + yi`. When applying that to Newton's method, it yields: `zn+1 = zn - p(zn)/p'(zn)`. When plotting points to the function, it forms an image, a boundary set in the complex plane. It forms what is called a Julia set. When there are no attractive cycles (of order greater than 1), it divides the complex plane into regions  `G_k`, each of which is associated with a root `zeta_k` of the polynomial, `k = 1,...,deg(p)`. In this way the Newton fractal is similar to the Mandelbrot set, and like other fractals it exhibits an intricate appearance arising from a simple description. It is relevant to numerical analysis because it shows that (outside the region of quadratic convergence) the Newton method can be very sensitive to its choice of start point.

![](https://github.com/avachon100501/ultrafractalcollection/blob/main/photos/newton/Newton3.png?raw=true)

Newton fractal for three third-degree roots (p(z) = z^3 - 1).

# Generalization of Newton fractals

A generalization of Newton's iteration is `zn+1 = zn - a * (p(zn)/p'(zn))` where a is any complex number. The special choice `a = 1` corresponds to the Newton fractal. The fixed points of this map are stable when a lies inside the disk of radius 1 centered at 1. When a is outside this disk, the fixed points are locally unstable, however the map still exhibits a fractal structure in the sense of Julia set. If p is a polynomial of degree d, then the sequence zn is bounded provided that a is inside a disk of radius d centered at d.

More generally, Newton's fractal is a special case of a Julia set.

![](https://github.com/avachon100501/ultrafractalcollection/blob/main/photos/newton/Newtonz8_15z4-16.png?raw=true)

Newton fractal for the function p(z) = z^8 + 15z^4 - 16

![](https://github.com/avachon100501/ultrafractalcollection/blob/main/photos/newton/NewtonAtan.png?raw=true)

Newton fractal for the arctangent function (p(z) = atan(z))

![](https://github.com/avachon100501/ultrafractalcollection/blob/main/photos/newton/MandelbrotNewton1.png?raw=true)

This fractal is a variant of Newton's method, for the function p(z) = z^3 + (c - 1) * z - c, yielding some miniature Mandelbrot sets (minibrots).

![](https://github.com/avachon100501/ultrafractalcollection/blob/main/photos/newton/MandelbrotNewton2.png?raw=true)

The same fractal, zoomed in, with the minibrot more clear in detail.

Sources: Wikipedia

Fractals rendered with Ultra Fractal 6.