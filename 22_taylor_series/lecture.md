# Taylor and Maclaurin Series

## Definitions of Taylor Series and Maclaurin Series

We start by supposing that (f) is a function that can be represented by a power series

$$
f(x)=c_0+c_1(x-a)+c_2(x-a)^2+c_3(x-a)^3+c_4(x-a)^4+ \cdots 
\qquad |x-a| < R \qquad (1)
$$

Let us try to determine what the coefficients $c_n$ must be in terms of $f$. To begin, notice that if we put $x=a$ in Equation $(1)$, then all terms after the first are $0$ and we get

$$
f(a)=c_0
$$

Differentiating $(1)$ we get

$$
f'(x)=c_1+2c_2(x-a)+3c_3(x-a)^2+4c_4(x-a)^3+ \cdots
\qquad |x-a|< R \qquad (2)
$$

Substitution of $x=a$ in Equation $(2)$ gives

$$
f'(a)=c_1
$$

Now we differentiate both sides of Equation $(2)$ and obtain

$$
f''(x)=2c_2+2 \cdot 3c_3(x-a)+3 \cdot 4c_4(x-a)^2+ \cdots
\qquad |x-a| < R \qquad (3)
$$

Again, putting $x=a$ in Equation $(3)$, the result is

$$
f''(a)=2c_2
$$

Let us apply the procedure one more time. Differentiation of the series in Equation $(3)$ gives

$$
f'''(x)=2 \cdot 3c_3+2 \cdot 3 \cdot 4c_4(x-a)+3 \cdot 4 \cdot 5c_5(x-a)^2+ \cdots
\qquad |x-a| < R \qquad (4)
$$

Substitution of $x=a$ in Equation $(4)$ gives

$$
f'''(a)=2 \cdot 3c_3 = 3! c_3
$$

By now, we can see the pattern. If we continue to differentiate and substitute $x=a$, we obtain

$$
f^{(n)}(a)=2 \cdot 3 \cdot 4 \cdots n c_n = n! c_n
$$

Solving this equation for the $(n)$-th coefficient $c_n$, we get

$$
c_n=\frac{f^{(n)}(a)}{n!}
$$

This formula remains valid for $n=0$ if we adopt the conventions that $0!=1$ and $f^{(0)}=f$.

## Theorem

If $f$ has a power series representation (expansion) at $a$, that is, if

$$
f(x)= \sum_{n=0}^{\infty} c_n(x-a)^n \qquad |x-a| < R
$$

then its coefficients are given by the formula

$$
c_n=\frac{f^{(n)}(a)}{n!}
$$

## Taylor Series

Substituting this formula for $c_n$ back into the series, we see that if $f$ has a power series expansion at $a$, then it must be of the following form

$$
\begin{aligned}
f(x)
&=\sum_{n=0}^{\infty}\frac{f^{(n)}(a)}{n!}(x-a)^n\\[6pt]
&=f(a)+\frac{f'(a)}{1!}(x-a)
+\frac{f''(a)}{2!}(x-a)^2
+\frac{f'''(a)}{3!}(x-a)^3+\cdots
\end{aligned}
$$

The series in this equation is called the **Taylor series of the function $\mathbf f$ at $\mathbf a$** (or about $a$ or centered at $a$).

## Maclaurin Series

For the special case $a=0$, the Taylor series becomes

$$
f(x)=\sum_{n=0}^{\infty}\frac{f^{(n)}(0)}{n!}x^n
=f(0)+\frac{f'(0)}{1!}x+\frac{f''(0)}{2!}x^2+\cdots
$$

This is called Maclaurin series.

### Example 1

**Step 1. Given function and its power series representation**

We are given

$$
f(x)=\frac{1}{1-x}
$$

From the geometric series formula, we already know that

$$
\frac{1}{1-x}=\sum_{n=0}^{\infty}x^n =1+x+x^2+x^3+\cdots,\quad |x|<1
$$

The objective is to verify that this power series is the **Maclaurin series** of the given function.

**Step 2. Recall the Maclaurin series formula**

The general Taylor series centered at $a$ is

$$
f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n
$$

For a Maclaurin series, $a=0$. Therefore,

$$
f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!}x^n
$$

Expanding the summation,

$$
f(x)=f(0)+\frac{f'(0)}{1!}x +\frac{f''(0)}{2!}x^2 +\frac{f'''(0)}{3!}x^3+\cdots
$$

To determine this series, we need to calculate the derivatives of $f(x)$ and evaluate them at $x=0$.

**Step 3. Calculate the derivatives**

**First derivative**

Given

$$
f(x)=\frac{1}{1-x}=(1-x)^{-1}
$$

Using the chain rule,

$$
\begin{aligned}
f'(x) &=-1(1-x)^{-2}(-1) \\
&=\frac{1}{(1-x)^2}
\end{aligned}
$$

Evaluating at $x=0$,

$$
f'(0)=\frac{1}{(1-0)^2}=1
$$

**Second derivative**

Differentiating again,

$$
\begin{aligned}
f''(x) &=-2(1-x)^{-3}(-1) \\
&=\frac{2}{(1-x)^3}
\end{aligned}
$$

Evaluating at $x=0$,

$$
f''(0)=\frac{2}{(1-0)^3}=2
$$

**Third derivative**

Differentiating once more,

$$
\begin{aligned}
f'''(x) &=-2(3)(1-x)^{-4}(-1) \\
&=\frac{2\cdot3}{(1-x)^4}
\end{aligned}
$$

Evaluating at $x=0$,

$$
f'''(0)=\frac{2\cdot3}{(1-0)^4}=6
$$

Notice the pattern:

| Derivative       | General expression                   | Value at $x=0$ |
| :---------------- | :------------------------------------ | :------------------ |
| $f(x)$       | $\dfrac{1}{1-x}$                 | $1$            |
| $f'(x)$      | $\dfrac{1}{(1-x)^2}$             | $1$            |
| $f''(x)$     | $\dfrac{2}{(1-x)^3}$             | $2$            |
| $f'''(x)$    | $\dfrac{2\cdot3}{(1-x)^4}$       | $6$            |
| $f^{(4)}(x)$ | $\dfrac{2\cdot3\cdot4}{(1-x)^5}$ | $24$           |

**Step 4. Determine the general $\mathbf n$-th derivative**

From the pattern of successive derivatives, we obtain

$$
f^{(n)}(x)=\frac{n!}{(1-x)^{n+1}}
$$

Now evaluate this expression at $x=0$

$$
\begin{aligned}
f^{(n)}(0) &=\frac{n!}{(1-0)^{n+1}} \\[4pt]
&=n!
\end{aligned}
$$

Thus, the general $\mathbf n$-th derivative evaluated at zero is

$$
f^{(n)}(0)=n!
$$

**Step 5. Calculate the Maclaurin coefficients**

Recall that the coefficients of a Taylor series are given by

$$
c_n=\frac{f^{(n)}(a)}{n!}
$$

For a Maclaurin series, $a=0$. Therefore,

$$
c_n=\frac{f^{(n)}(0)}{n!}
$$

Substituting the result from Step 4,

$$
\begin{aligned}
c_n&=\frac{n!}{n!} \\
&=1
\end{aligned}
$$

Hence, **every coefficient of the Maclaurin series is equal to 1.**

**Step 6. Construct the Maclaurin series**

Using the Maclaurin series formula,

$$
f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!}x^n
$$

Substituting $f^{(n)}(0)=n!$,

$$
\begin{aligned}
f(x) &=\sum_{n=0}^{\infty}\frac{n!}{n!}x^n \\
&=\sum_{n=0}^{\infty}x^n
\end{aligned}
$$

Therefore,

Final result

$$
\frac{1}{1-x}=1+x+x^2+x^3+\cdots
$$

$$
|x|<1
$$

This is the Maclaurin series of $f(x)=\dfrac{1}{1-x}$.

**Step 7. Verify the result**

We started with the geometric series representation

$$
\frac{1}{1-x}=1+x+x^2+x^3+\cdots
$$

And independently obtained the same result using the Maclaurin series formula

$$
\frac{1}{1-x}=\sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!}x^n =\sum_{n=0}^{\infty}x^n
$$

Both approaches give the same result.

## Example 2

For the function

$$
f(x)=e^x
$$

find its Maclaurin series and its radius of convergence.

## Solution

We will solve this example in two parts:

1. Find the Maclaurin series using successive derivatives.
2. Find the radius of convergence using the Ratio Test.

**Part 1. Finding the Maclaurin Series**

**Step 1. Recall the Maclaurin series formula**

The general Taylor series centered at $a$ is

$$
f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n
$$

For the Maclaurin series, $a=0$. Therefore,

$$
f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!}x^n
$$

Expanding the summation,

$$
f(x)=f(0)+\frac{f'(0)}{1!}x +\frac{f''(0)}{2!}x^2 +\frac{f'''(0)}{3!}x^3+\cdots
$$

Our task is to determine the derivatives of $f(x)=e^x$ and evaluate them at zero.

**Step 2. Calculate successive derivatives**

Given

$$ f(x)=e^x $$

We know that the derivative of $e^x$ is $e^x$.

**First derivative:**

$$ f'(x)=e^x $$

Evaluating at $x=0$,

$$ f'(0)=e^0=1 $$

**Second derivative:**

$$ f''(x)=e^x $$

Evaluating at $x=0$,

$$ f''(0)=e^0=1 $$

**Third derivative:**

$$ f'''(x)=e^x $$

Evaluating at $x=0$,

$$ f'''(0)=e^0=1 $$

We can observe the following pattern:

| Derivative       | Expression | Value at $x=0$ |
| :---------------- | :---------- | :------------------ |
| $f(x)$       | $e^x$  | $1$            |
| $f'(x)$      | $e^x$  | $1$            |
| $f''(x)$     | $e^x$  | $1$            |
| $f'''(x)$    | $e^x$  | $1$            |
| $f^{(4)}(x)$ | $e^x$  | $1$            |
| $f^{(n)}(x)$ | $e^x$  | $1$            |

Thus, the general $n$-th derivative is

$$ f^{(n)}(x)=e^x $$

Evaluating at $x=0$,

$$ f^{(n)}(0)=e^0=1 $$

for every nonnegative integer $n$.

**Step 3. Substitute into the Maclaurin formula**

Recall that

$$ f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!}x^n $$

Since $f^{(n)}(0)=1$, substituting gives

$$
\begin{aligned}
f(x) &=\sum_{n=0}^{\infty}\frac{1}{n!}x^n \\[4pt]
&=\sum_{n=0}^{\infty}\frac{x^n}{n!}
\end{aligned}
$$

Expanding the summation,

$$ e^x=1+\frac{x}{1!}+\frac{x^2}{2!} +\frac{x^3}{3!}+\cdots$$

This is the **Maclaurin series of&#x20;**$e^x$.

**Part 2. Finding the Radius of Convergence**

**Step 4. Recall the Ratio Test**

We have obtained the infinite series

$$ e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!} $$

To determine its radius of convergence, we apply the **Ratio Test**.

According to the Ratio Test, for an infinite series $ \sum_{n=0}^{\infty}a_n$, we calculate

$$ L=\lim_{n\to\infty} \left|\frac{a_{n+1}}{a_n}\right| $$

The convergence criteria are

- If $L<1$, the series converges absolutely.
- If $L>1$, the series diverges.
- If $L=1$, the test is inconclusive.

**Step 5. Identify the general term**

Our Maclaurin series is

$$ e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!} $$

Comparing it with $\sum a_n$, we identify

$$ a_n=\frac{x^n}{n!} $$

Replacing $n$ with $n+1$, we obtain

$$ a_{n+1}=\frac{x^{n+1}}{(n+1)!} $$

**Step 6. Apply the Ratio Test**

According to the Ratio Test,

$$ L=\lim_{n\to\infty} \left|\frac{a_{n+1}}{a_n}\right| $$

Substituting the expressions for $a_n$ and $a_{n+1}$,

$$ L=\lim_{n\to\infty} \left| \frac{\dfrac{x^{n+1}}{(n+1)!}} {\dfrac{x^n}{n!}} \right| $$

Simplifying the complex fraction,

$$ L=\lim_{n\to\infty} \left| \frac{x^{n+1}}{(n+1)!} \times\frac{n!}{x^n} \right| $$

Using the factorial property

$$ (n+1)!=(n+1)n! $$

we get

$$
\begin{aligned}
L &=\lim_{n\to\infty} \left|\frac{x^{n+1}n!}{(n+1)n!x^n}\right| \\[6pt]
&=\lim_{n\to\infty}\frac{|x|}{n+1} \\[6pt]
&=|x|\lim_{n\to\infty}\frac{1}{n+1} \\[6pt]
&=|x|(0)
\end{aligned}
$$

Therefore,

$$ L=0 $$

For $x=0$, the series is simply $1+0+0+\cdots$, so it also converges.

**Step 7. Determine the interval and radius of convergence**

We obtained

$$ L=0 $$

Since

$$ 0<1 $$

the Ratio Test tells us that the series converges absolutely for every real value of $x$.

Thus, the interval of convergence is $ (-\infty,\infty) $.

The radius of convergence is therefore $ R=\infty $

# When Is a Function Represented by Its Taylor Series?

We know that $e^x$ has a power series representation at $0$, then this power series must be its Maclaurin series

$$
e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!}
$$

So how can we determine whether $e^x$ does have a power series representation?

Let's investigate the more general question: under what circumstances is a function equal to the sum of its Taylor series? In other words, if $f$ has derivatives of all orders, when is it true that

$$
f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n
$$

As with any convergent series, this means that $f(x)$ is the limit of the sequence of partial sums. In the case of the Taylor series, the partial sums are

$$
\begin{aligned}
T_n(x)
&=\sum_{i=0}^{n}\frac{f^{(i)}(a)}{i!}(x-a)^i \\[4pt]
&=f(a)+\frac{f'(a)}{1!}(x-a)
+\frac{f''(a)}{2!}(x-a)^2+\cdots
+\frac{f^{(n)}(a)}{n!}(x-a)^n
\end{aligned}
$$

Notice that $T_n$ is a polynomial of degree $n$ called the **$\mathbf n$-th degree Taylor polynomial of $\mathbf f$ at $a$**.

For instance, for the exponential function $f(x)=e^x$, the result of Example 2 shows that the Taylor polynomials at $0$ (or Maclaurin polynomials) with $n=1,2$, and (3) are

$$
\begin{aligned}
T_1(x)&=1+x\\
T_2(x)&=1+x+\frac{x^2}{2!}\\
T_3(x)&=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}
\end{aligned}
$$

The graphs of the exponential function and these three Taylor polynomials are shown in the figure below.

![figure_1](figure_1.png){width=500px}

In general, $f(x)$ is the sum of its Taylor series if

$$
f(x)=\lim_{n\to\infty}T_n(x)
$$

If we let

$$
R_n(x)=f(x)-T_n(x)
$$

so that

$$
f(x)=T_n(x)+R_n(x)
$$

then $R_n(x)$ is called the **remainder of the Taylor series**. If we can somehow show that

$$
\lim_{n\to\infty}R_n(x)=0
$$

then it follows that

$$
\begin{aligned}
\lim_{n\to\infty}T_n(x)
&=\lim_{n\to\infty}[f(x)-R_n(x)] \\
&=f(x)-\lim_{n\to\infty}R_n(x) \\
&=f(x)
\end{aligned}
$$
