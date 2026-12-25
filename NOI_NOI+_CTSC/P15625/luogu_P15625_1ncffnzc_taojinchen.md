$f_n$ 表示 $n$ 个人拿走恰好 $n$ 个面包（只有 $n$ 个面包机的情况下）的方案，$f_0=1$。

枚举第 $n$ 拿走第几块面包：

$$
\begin{aligned}
f_n 
&= \sum_{i=1}^{n} i \binom{n-1}{i-1} f_{i-1}f_{n-i} \\
&= \sum_{i=0}^{n-1} (i+1) \binom{n-1}{i} f_{i}f_{n-i-1}\\
\end{aligned}
$$

设 $g_n = \frac{f_n}{n!}$，可以得到。

$$
\begin{aligned}
ng_n &=  \sum_{i=0}^{n-1} (i+1) g_{i}g_{n-i-1}\\
     &= \sum_{i=0}^{n-1} i g_{i}g_{n-i-1} + \sum_{i=0}^{n-1} g_{i}g_{n-i-1}
\end{aligned}
$$

设 $G(x) = \sum_{i=0}^{\infin}g_i x^i$，解一下这个微分方程。

$$
\begin{aligned}
G'(x) &= xG'(x)G(x) + G(x)^2\\
\frac{dx}{dy} &= \frac{1}{y^2} - \frac{1}{y}x\\
\frac{1}{y}dy &= xdy+ydx\\
\ln{y}+ C &= xy\\
\end{aligned}
$$

令 $x=0$，可得 $C=0$。

$$
G(x)=\exp(xG(x))
$$

如果我们把切分成若干个“空人……人”的结构（直接人为去掉第一个的空，且空后面可以没人），那么一共可以切分成 $N-M+1$ 段，方案数就是如下（因为 $G(x)$ 是数列 $f$ 的指数生成函数）。

$$
\text{ans}=M![x^M]G(x)^{N-M+1}
$$

由于拉格朗日反演需要常数项为 $0$，设 $H(x)=xG(x), G(x) = \exp(xG(x))$。

那么 $x = \frac{H(x)}{\exp(H(x))}$。

设 $F(x) = \frac{x}{\exp(x)}$，可以得出 $F(H(x)) = H(F(x))=x$。

令 $m = N-M+1$，运用拉格朗日反演公式：
$$
\begin{aligned}
[x^M]G(x)^m &= [x^{M+m}]H(x)^m\\
&= \frac{m}{M+m}[x^{-1}] x^{m-1} (\frac{e^x}{x})^{(M+m)}\\
&= \frac{m}{M+m}[x^M] e^{(M+m)x}\\
&= \frac{m(M+m)^M}{(M+m)M!}\\
&= \frac{(N-M+1)(N+1)^{M-1}}{M!}\\
\text{ans} &= (N-M+1)(N+1)^{M-1}\\
\end{aligned}
$$
