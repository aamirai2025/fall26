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

## Proof of Taylor's Inequality

If

$$
|f^{(n+1)}(x)| \leq M 
$$

for all $x$ satisfying

$$ |x-a|\leq d, $$

then the remainder $R_n(x)$ of the Taylor polynomial satisfies

$$ |R_n(x)|\leq \frac{M}{(n+1)!}|x-a|^{n+1} $$

for $|x-a|\leq d$.

### 1. Understanding what we need to prove

Recall that the Taylor polynomial of degree $n$, centered at $a$, is

$$ T_n(x)=\sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!}(x-a)^k $$

The remainder is the difference between the actual function and its Taylor polynomial:

$$ R_n(x)=f(x)-T_n(x). $$

We want to show that the absolute error satisfies

$$ |f(x)-T_n(x)| \leq \frac{M}{(n+1)!}|x-a|^{n+1}. $$

### 2. Prove the inequality for $n=1$

For $n=1$, the Taylor polynomial is

$$ T_1(x)=f(a)+f'(a)(x-a). $$

Therefore,

$$ R_1(x)=f(x)-f(a)-f'(a)(x-a). $$

Our assumption becomes

$$ |f''(x)|\leq M. $$

This implies

$$ -M\leq f''(x)\leq M. $$

### Step 1: Consider the upper bound

From our assumption,

$$ f''(x)\leq M. $$

Integrating both sides from $a$ to $x$, assuming $x\geq a$:

$$ \int_a^x f''(t)\\,dt \leq \int_a^x M\\,dt. $$

Using the Fundamental Theorem of Calculus,

$$ f'(x)-f'(a)\leq M(x-a). $$

Rearranging,

$$ f'(x)\leq f'(a)+M(x-a). $$

### Step 2: Integrate again

Integrating both sides from $a$ to $x$:

$$ \int_a^x f'(t)\\,dt \leq \int_a^x [f'(a)+M(t-a)]\\,dt. $$

Using the Fundamental Theorem of Calculus,

$$ f(x)-f(a) \leq f'(a)(x-a)+M\int_a^x(t-a)\\,dt. $$

Evaluating the integral,

$$ f(x)-f(a) \leq f'(a)(x-a)+ \frac{M}{2}(x-a)^2. $$

Rearranging,

$$ f(x)-f(a)-f'(a)(x-a) \leq \frac{M}{2}(x-a)^2. $$

Since

$$ R_1(x)=f(x)-f(a)-f'(a)(x-a), $$

we obtain

$$ R_1(x)\leq\frac{M}{2}(x-a)^2. $$

### 3. Generalize the proof for any $n$

We now prove the inequality for an arbitrary positive integer $n$ using pattern.

$$
\left| R_n(x) \right| \leq \frac{M}{(n+1)!} \left| x-a \right|^{n+1}
$$


## Example 4

Find the Taylor series for

$$ f(x)=e^x $$

centered at $a=2$.

## Solution

**Step 1: Recall the general Taylor series formula.**

The Taylor series of $f(x)$ centered at $a$ is

$$ f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n $$

For this example, $a=2$. Therefore,

$$ e^x=\sum_{n=0}^{\infty} \frac{f^{(n)}(2)}{n!}(x-2)^n $$

**Step 2: Calculate the derivatives**

Given

$$ f(x)=e^x $$

Differentiating repeatedly,

$$
\begin{aligned}
f(x)&=e^x \\
f'(x)&=e^x \\
f''(x)&=e^x \\
f'''(x)&=e^x \\
&\vdots \\
f^{(n)}(x)&=e^x
\end{aligned}
$$

**Step 3: Evaluate all derivatives at **$a=2$**

Since every derivative is $e^x$,

$$
\begin{aligned}
f(2)&=e^2 \\
f'(2)&=e^2 \\
f''(2)&=e^2 \\
f'''(2)&=e^2 \\
&\vdots \\
f^{(n)}(2)&=e^2
\end{aligned}
$$

**Step 4: Substitute into the Taylor series formula**

$$ e^x=\sum_{n=0}^{\infty} \frac{e^2}{n!}(x-2)^n $$

Taking $e^2$ outside the summation,

$$ e^x=e^2\sum_{n=0}^{\infty} \frac{(x-2)^n}{n!} $$

**Step 5: Expand the first few terms**

Using sigma notation,

$$ e^x=e^2\sum_{n=0}^{\infty} \frac{(x-2)^n}{n!} $$

Expanding,

$$ e^x=e^2\left[ 1+(x-2)+\frac{(x-2)^2}{2!} +\frac{(x-2)^3}{3!}+\cdots \right] $$

**Step 6: Determine the radius of convergence**

Let

$$ a_n=\frac{e^2(x-2)^n}{n!} $$

Using the Ratio Test,

$$
\begin{aligned}
\left|\frac{a_{n+1}}{a_n}\right|
&= \left| \frac{e^2(x-2)^{n+1}}{(n+1)!} \frac{n!}{e^2(x-2)^n} \right| \\
&=\frac{|x-2|}{n+1}
\end{aligned} 
$$

Taking the limit,

$$ \lim_{n\to\infty} \left|\frac{a_{n+1}}{a_n}\right| =0 $$

Since this limit is zero for every real $x$, the series converges for all real numbers.

Thus,

$$ R=\infty $$

## Example 5

Find the Maclaurin series for

$$ f(x)=\sin x $$

and prove that it represents $\sin x$ for all real $x$.

## Solution

**Step 1: Recall the Maclaurin series formula**

The Maclaurin series is a special case of the Taylor series in which the center is $a=0$.

Its general formula is

$$ f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!}x^n $$

For this example,

$$ f(x)=\sin x $$

**Step 2: Calculate the derivatives**

Differentiating repeatedly,

$$\begin{aligned}
f(x)&=\sin x \\
f'(x)&=\cos x \\
f''(x)&=-\sin x \\
f'''(x)&=-\cos x \\
f^{(4)}(x)&=\sin x 
\end{aligned}
$$

Notice that the fourth derivative is equal to the original function.

Therefore, the derivatives repeat in a cycle of four.

**Step 3: Evaluate the derivatives at $x=0$**

Substituting $x=0$,

$$ \begin{aligned} f(0)&=\sin 0=0\\\ f'(0)&=\cos 0=1\\\ f''(0)&=-\sin 0=0\\\ f'''(0)&=-\cos 0=-1\\\ f^{(4)}(0)&=\sin 0=0. \end{aligned} $$

We can organize the results in a table

| Derivative | Function      | Value at $x=0$ |
| :---------- | :------------- | :------------------ |
| Zeroth     | $\sin x$  | $0$            |
| First      | $\cos x$  | $1$            |
| Second     | $-\sin x$ | $0$            |
| Third      | $-\cos x$ | $-1$           |
| Fourth     | $\sin x$  | $0$            |

**Step 4: Substitute into the Maclaurin formula**

Recall,

$$ f(x)=f(0)+\frac{f'(0)}{1!}x +\frac{f''(0)}{2!}x^2 +\frac{f'''(0)}{3!}x^3+\cdots $$

Substituting the derivative values,

$$ \sin x =0+\frac{1}{1!}x +\frac{0}{2!}x^2 -\frac{1}{3!}x^3+\cdots $$

Simplifying,

$$ \sin x=x-\frac{x^3}{3!} +\frac{x^5}{5!} -\frac{x^7}{7!}+\cdots $$

**Step 5: Write the series in sigma notation.**

Observe the following pattern:

- Only odd powers of $x$ appear.
- The signs alternate between positive and negative.
- The denominators are factorials of odd integers.

Therefore,

$$ \sin x=\sum_{n=0}^{\infty} (-1)^n\frac{x^{2n+1}}{(2n+1)!} $$

**Step 6: Prove that the series represents $\sin x$ for all real $x$**

We use Taylor's Inequality.

It states that

$$ |R_n(x)| \leq \frac{M}{(n+1)!}|x|^{n+1} $$

We need to find $M$.

Recall the derivatives of $\sin x$:

$$ \sin x,\quad \cos x,\quad -\sin x,\quad-\cos x,\ldots $$

Every derivative is either $\sin x$, $\cos x$, or their negatives.

Since

$$ |\sin x|\leq 1 $$

and

$$ |\cos x|\leq 1 $$

we have

$$ |f^{(n+1)}(x)|\leq 1 $$

Therefore, we can choose

$$ M=1 $$

Applying Taylor's Inequality,

$$ |R_n(x)| \leq \frac{1}{(n+1)!}|x|^{n+1} $$

## Example 6

Find the Maclaurin series for

$$ f(x)=\cos x $$

## Solution

In this example, instead of calculating all derivatives of $\cos x$ separately, we use the Maclaurin series of $\sin x$ obtained in Example 5.

**Step 1: Recall the Maclaurin series of $\sin x$**

From Example 5,

$$ \sin x=x-\frac{x^3}{3!} +\frac{x^5}{5!}-\frac{x^7}{7!}+\cdots $$

We have already proved that this series represents $\sin x$ for all real $x$.

**Step 2: Differentiate both sides.**

Since the radius of convergence of the series is infinite, we can differentiate it term by term.

Therefore,

$$ \frac{d}{dx}(\sin x) = \frac{d}{dx} \left( x-\frac{x^3}{3!} +\frac{x^5}{5!} -\frac{x^7}{7!}+\cdots \right). $$

**Step 3: Differentiate each term individually.**

Using the power rule,

$$ \frac{d}{dx}(x)=1 $$

$$ \frac{d}{dx}\left(\frac{x^3}{3!}\right) =\frac{3x^2}{3!} =\frac{x^2}{2!} $$

$$ \frac{d}{dx}\left(\frac{x^5}{5!}\right) =\frac{5x^4}{5!} =\frac{x^4}{4!} $$

$$ \frac{d}{dx}\left(\frac{x^7}{7!}\right) =\frac{7x^6}{7!} =\frac{x^6}{6!}. $$

Hence,

$$ \cos x = 1-\frac{x^2}{2!} +\frac{x^4}{4!} -\frac{x^6}{6!}+\cdots $$

**Step 4: Write the series in sigma notation.**

Observe the pattern:

- Only even powers of $x$ appear.
- The signs alternate.
- The denominators are factorials of even integers.

Therefore,

$$ \cos x=\sum_{n=0}^{\infty} (-1)^n\frac{x^{2n}}{(2n)!} $$

## Example 7

Represent the function

$$ f(x)=\sin x $$

as the sum of its Taylor series centered at

$$ a=\frac{\pi}{3}. $$

## Solution

**Step 1: Recall the general Taylor series formula.**

$$ f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n $$

Substituting $a=\pi/3$,

$$ \sin x= \sum_{n=0}^{\infty} \frac{f^{(n)}(\pi/3)}{n!} \left(x-\frac{\pi}{3}\right)^n $$

**Step 2: Calculate the derivatives**

Given

$$ f(x)=\sin x $$

we have

$$
\begin{aligned}
f(x)&=\sin x \\
f'(x)&=\cos x \\
f''(x)&=-\sin x \\
f'''(x)&=-\cos x \\
f^{(4)}(x)&=\sin x
\end{aligned} 
$$

The derivatives repeat in a cycle of four.

**Step 3: Evaluate the derivatives at $a=\pi/3$**

Using the standard trigonometric values,

$$ \sin\frac{\pi}{3}=\frac{\sqrt{3}}{2} $$

and

$$ \cos\frac{\pi}{3}=\frac{1}{2}, $$

we obtain

$$
\begin{aligned}
f\left(\frac{\pi}{3}\right) &=\frac{\sqrt{3}}{2} \\[6pt]
f'\left(\frac{\pi}{3}\right) &=\frac{1}{2} \\[6pt]
f''\left(\frac{\pi}{3}\right) &=-\frac{\sqrt{3}}{2} \\[6pt]
f'''\left(\frac{\pi}{3}\right) &=-\frac{1}{2} \\[6pt]
f^{(4)}\left(\frac{\pi}{3}\right) &=\frac{\sqrt{3}}{2}
\end{aligned}
$$

We can organize our calculations in a table:

| Derivative | Function      | Value at $\pi/3$ |
| :---------- | :------------- | :-------------------- |
| Zeroth     | $\sin x$  | $\sqrt{3}/2$     |
| First      | $\cos x$  | $1/2$            |
| Second     | $-\sin x$ | $-\sqrt{3}/2$    |
| Third      | $-\cos x$ | $-1/2$           |
| Fourth     | $\sin x$  | $\sqrt{3}/2$     |

**Step 4: Substitute into the Taylor series formula.**

The Taylor series is

$$ \begin{aligned} \sin x={}& f\left(\frac{\pi}{3}\right) +\frac{f'(\pi/3)}{1!} \left(x-\frac{\pi}{3}\right)\\\ &+\frac{f''(\pi/3)}{2!} \left(x-\frac{\pi}{3}\right)^2\\\ &+\frac{f'''(\pi/3)}{3!} \left(x-\frac{\pi}{3}\right)^3+\cdots \end{aligned} $$

Substituting the calculated values,

$$ \begin{aligned} \sin x={}& \frac{\sqrt{3}}{2} +\frac{1}{2\cdot1!} \left(x-\frac{\pi}{3}\right)\\\ &-\frac{\sqrt{3}}{2\cdot2!} \left(x-\frac{\pi}{3}\right)^2\\\ &-\frac{1}{2\cdot3!} \left(x-\frac{\pi}{3}\right)^3\\\ &+\frac{\sqrt{3}}{2\cdot4!} \left(x-\frac{\pi}{3}\right)^4+\cdots \end{aligned} $$

This is the Taylor series expanded in its first few terms.

**Step 5: Write the series in sigma notation.**

We observe two different patterns.

*Even-powered terms:*

$$ \frac{\sqrt{3}}{2} -\frac{\sqrt{3}}{2\cdot2!} \left(x-\frac{\pi}{3}\right)^2 +\frac{\sqrt{3}}{2\cdot4!} \left(x-\frac{\pi}{3}\right)^4-\cdots $$

Their general term is

$$ \sum\_{n=0}^{\infty} \frac{(-1)^n\sqrt{3}}{2(2n)!} \left(x-\frac{\pi}{3}\right)^{2n}. $$

*Odd-powered terms:*

$$ \frac{1}{2} \left(x-\frac{\pi}{3}\right) -\frac{1}{2\cdot3!} \left(x-\frac{\pi}{3}\right)^3 +\frac{1}{2\cdot5!} \left(x-\frac{\pi}{3}\right)^5-\cdots $$

Their general term is

$$ \sum_{n=0}^{\infty} \frac{(-1)^n}{2(2n+1)!} \left(x-\frac{\pi}{3}\right)^{2n+1} $$

Combining both series,

$$  \begin{aligned} \sin x={}& \sum_{n=0}^{\infty} \frac{(-1)^n\sqrt{3}}{2(2n)!} \left(x-\frac{\pi}{3}\right)^{2n} \\ &+ \sum_{n=0}^{\infty} \frac{(-1)^n}{2(2n+1)!} \left(x-\frac{\pi}{3}\right)^{2n+1} \end{aligned} $$

**Step 6: Prove that the series represents&#x20;**$\sin x$**&#x20;for all real&#x20;**$x$**.**

We use Taylor's Inequality.

Recall,

$$ |R_n(x)|\leq \frac{M}{(n+1)!}|x-a|^{n+1}. $$

For $f(x)=\sin x$, every derivative is either $\sin x$, $\cos x$, or their negatives.

Therefore,

$$ |f^{(n+1)}(x)|\leq1. $$

We can choose

$$ M=1. $$

Since $a=\pi/3$, Taylor's Inequality becomes

$$ |R_n(x)| \leq \frac{1}{(n+1)!} \left|x-\frac{\pi}{3}\right|^{n+1} $$

For any fixed real $x$,

$$ \lim_{n\to\infty} \frac{|x-\pi/3|^{n+1}}{(n+1)!}=0 $$

Consequently,

$$ \lim_{n\to\infty}R_n(x)=0 $$

Hence, the Taylor series represents $\sin x$ for all real $x$.

Final Answer

$$ \begin{aligned} \sin x={}& \sum_{n=0}^{\infty} \frac{(-1)^n\sqrt{3}}{2(2n)!} \left(x-\frac{\pi}{3}\right)^{2n} \\ &+ \sum_{n=0}^{\infty} \frac{(-1)^n}{2(2n+1)!} \left(x-\frac{\pi}{3}\right)^{2n+1} \end{aligned} $$

## Example 8

Find the Maclaurin series for

$$ f(x)=(1+x)^k, $$

where $k$ is any real number.

Also, determine the interval of convergence using the Ratio Test.

## Solution

**Step 1: Recall the Maclaurin series formula.**

$$ f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!}x^n. $$

For this example,

$$ f(x)=(1+x)^k. $$

**Step 2: Calculate the derivatives.**

Using the power rule and chain rule,

$$ f'(x)=k(1+x)^{k-1}. $$

Differentiating again,

$$ f''(x)=k(k-1)(1+x)^{k-2}. $$

The third derivative is

$$ f'''(x)=k(k-1)(k-2)(1+x)^{k-3}. $$

The fourth derivative is

$$ f^{(4)}(x) =k(k-1)(k-2)(k-3)(1+x)^{k-4}. $$

Continuing this process, the general derivative is

$$ f^{(n)}(x)= k(k-1)\cdots(k-n+1)(1+x)^{k-n} $$

**Step 3: Evaluate the derivatives at&#x20;**$x=0$**.**

Substituting $x=0$,

$$ f(0)=(1+0)^k=1. $$

Similarly,

$$ f'(0)=k, $$

$$ f''(0)=k(k-1), $$

$$ f'''(0)=k(k-1)(k-2). $$

In general,

$$  f^{(n)}(0)=k(k-1)\cdots(k-n+1) $$

**Step 4: Substitute into the Maclaurin series formula.**

Recall,

$$ f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(0)}{n!}x^n $$

Substituting the derivative values,

$$ \begin{aligned} (1+x)^k={}&1+\frac{k}{1!}x \\ &+\frac{k(k-1)}{2!}x^2 \\ &+\frac{k(k-1)(k-2)}{3!}x^3 \\ &+\cdots \end{aligned} $$

**Step 5: Write the series in sigma notation.**

The general term is

$$ \frac{k(k-1)\cdots(k-n+1)}{n!}x^n. $$

Therefore,

$$ (1+x)^k= \sum_{n=0}^{\infty} \frac{k(k-1)\cdots(k-n+1)}{n!}x^n $$

This series is called the **Binomial Series**.

**Step 6: Understand the case when $k$ is a nonnegative integer**

Suppose $k=3$.

Then

$$ (1+x)^3 = 1+3x+\frac{3(2)}{2!}x^2 +\frac{3(2)(1)}{3!}x^3+\cdots $$

Simplifying,

$$ (1+x)^3=1+3x+3x^2+x^3. $$

Notice that the next coefficient contains

$$ 3(2)(1)(0)=0. $$

Consequently, all subsequent terms are zero.

Therefore, when $k$ is a nonnegative integer, the binomial series terminates and becomes a finite polynomial.

**Step 7: Determine the convergence for other values of&#x20;**$k$**.**

For nonnegative integer $k$, the series is finite and converges for all $x$.

For other real values of $k$, we use the Ratio Test.

Let the general term be

$$ a_n= \frac{k(k-1)\cdots(k-n+1)}{n!}x^n $$

According to the Ratio Test, we calculate

$$ \lim_{n\to\infty} \left|\frac{a_{n+1}}{a_n}\right| $$

First, write the next term:

$$ a_{n+1}= \frac{k(k-1)\cdots(k-n+1)(k-n)} {(n+1)!}x^{n+1} $$

Now calculate the ratio:

$$ \left|\frac{a_{n+1}}{a_n}\right| = \left| \frac{ k(k-1)\cdots(k-n+1)(k-n)x^{n+1} }{ (n+1)! } \cdot \frac{ n! }{ k(k-1)\cdots(k-n+1)x^n } \right| $$

Canceling the common factors,

$$ \left|\frac{a_{n+1}}{a_n}\right| = \left|\frac{k-n}{n+1}\right||x| $$

**Step 8: Take the limit as&#x20;**$n\to\infty$**.**

$$ \begin{aligned} L&= \lim_{n\to\infty} \left|\frac{k-n}{n+1}\right||x| \\ &= \lim_{n\to\infty} \left|\frac{k/n-1}{1+1/n}\right||x| \\ &=|x| \end{aligned} $$

Therefore,

$$ L=|x| $$

**Step 9: Apply the Ratio Test.**

Recall the conditions of the Ratio Test:

| Condition | Conclusion                  |
| :--------- | :--------------------------- |
| $L<1$ | Series converges absolutely |
| $L>1$ | Series diverges             |
| $L=1$ | Test is inconclusive        |

Since

$$ L=|x|, $$

we have the following:

**Case 1: When&#x20;**$|x|<1$

$$ L<1. $$

Therefore, the binomial series converges absolutely.

**Case 2: When&#x20;**$|x|>1$

$$ L>1. $$

Therefore, the binomial series diverges.

**Case 3: When&#x20;**$|x|=1$

$$ L=1. $$

$$ (1+x)^k= \sum_{n=0}^{\infty} \frac{k(k-1)\cdots(k-n+1)}{n!}x^n  $$

For nonnegative integer $k$, the series is finite and converges for all real $x$.

For other real values of $k$:

$$  \begin{cases} |x|<1 & \text{Absolutely convergent}\\\ |x|>1 & \text{Divergent}\\\ |x|=1 & \text{Requires endpoint testing} \end{cases} $$
