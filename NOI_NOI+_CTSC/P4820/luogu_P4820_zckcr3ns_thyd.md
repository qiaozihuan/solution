## 引言
我们发现有很多同学使用了这样一个公式：
当 $n$ 充分大的时候有：

$\sum_{k=1}^{n}\frac{1}{k} \sim \ln n$

但这些题解中并没有给出这个公式的推导过程。那么，我来给出一个严格的推导。

## 预备知识
- 单调有界数列的收敛原理（如果一个数列单调且有界（这说的是 $\exist M, \forall n > 0, |a_n| < M$），那么这个数列一定收敛于一个有穷极限。）
- 函数单调性的导数判据
- $\ln$ 函数的 Taylor 级数展开

## 证明
首先我们构造 $f(x) = (1+\frac{1}{x})^x, g(x)=(1+\frac{1}{x})^{1+x}$。

对这两个函数进行求导，我们有：

$f'(x)=(\ln (1+\frac{1}{x})-\frac{1}{x+1}) \cdot f(x)$

$g'(x)=(\ln (1+\frac{1}{x})-\frac{1}{x}) \cdot g(x)
$

我们对函数 $\ln x$ 在 $x=1$ 点进行 Taylor 展开，便得到了 $\ln (1+x)=\sum_{i=1}^{\infty}{\frac{x^i}{i}}$
于是我们可以得到（当 $x \geq 1$ 时）：

$$\frac{1}{x+1} = \frac{2x-1}{2x^2+x-1} < \frac{2x-1}{2x^2} = \frac{1}{x}-\frac{1}{2x^2} < \ln (1+\frac{1}{x}) < \frac{1}{x}$$

带入 $f'(x)$，$g'(x)$，我们便得到 $f'(x) > 0$，$g'(x) < 0$ 在 $[1,+\infty)$ 恒成立，即 $f(x)$ 在 $[1,+\infty)$ 上单调递增；$g(x)$ 在 $[1,+\infty)$ 上单调递减。

因此，我们有 $f(x), g(x) \leq 4 $ 在 $[1,+\infty)$ 上恒成立。这证明了 $f(x), g(x)$ 于 $ x->+\infty$ 时的有穷极限存在。

依据 $\rm{e}$ 的定义，我们有 $\lim_{x->\infty}f(x) = \rm{e}$ 和 $\lim_{x->\infty}g(x) = \lim_{x->\infty}f(x)\cdot(1+\frac{1}{x}) = \rm{e}\cdot{1}=\rm{1}$。

所以 $(1+\frac{1}{n})^n < \rm{e} < (1+\frac{1}{n})^{n+1}$，同时取对数得到 $n\ln(1+\frac{1}{n}) < 1 < (n+1)\ln(1+\frac{1}{n})$，也就是 $\frac{1}{n+1}<\ln(1+\frac{1}{n})<\frac{1}{n}$。

将 $\frac{1}{n+1}<\ln(1+\frac{1}{n})<\frac{1}{n}$ 从 $1$ 到 $n$ 求和得到 $\sum_{i=1}^{n}\frac{1}{i+1} < \ln(n+1) < \sum_{i=1}^{n}\frac{1}{i}$。

取序列 $S_n = 1 + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n-1} + \frac{1}{n} - \ln n$，

那么得到 $S_n > \ln (n + 1) - \ln n > 0$ 以及 $S_n - S_{n+1} = \ln (n + 1) - ln (n) - \frac{1}{n+1} = \ln(1+\frac{1}{n}) - \frac{1}{n+1} > 0$。

由单调有界数列的收敛原理，$S_n$ 有极限。这便是欧拉常数 $\gamma = 0.577\cdots$。
