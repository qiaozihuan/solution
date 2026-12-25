[题目传送门](https://www.luogu.com.cn/problem/P5748)

题解中只对显式表达式的推导进行证明，剩下的就是体力活了。

设 $[n]=\{1,2,\ldots ,n\}$ 对应的分拆方法数为 $B_n$，只需计算 $B$ 的生成函数 
$$f(x)=\sum\limits_{n=0}^{+\infty}B_nx^n.$$
最自然的想法就是考虑递推，这几乎是可以直接看出来的：对于 $[n+1]$，判断划分中元素 $n+1$ 所在集合元素个数，设为 $k+1$，其中 $0\le k\le n$。选取 $k$ 个元素的方法数为 $\binom{n}k$。剩下 $n-k$ 个元素划分数为 $B_{n-k}$，从而由加法、乘法原理 
$$B_{n+1}=\sum_{k=0}^n\binom nkB_{n-k}$$
为了凑成卷积形式，将关于 $k$ 的量从组合数中分离开，变形即得
$$(n+1)\cdot\frac{B_{n+1}}{(n+1)!}=\sum_{k=0}^n\frac{1}{k!}\cdot\frac{B_{n-k}}{(n-k)!}$$
记 $C_n=\frac {B_n}{n!}$，其生成函数 $g(x)=\sum_{n=0}^{+\infty}C_nx^n$。用上式进行累加可得
$$\begin{aligned}\sum_{n=1}^{+\infty}nC_nx^{n-1}&=\sum_{n=0}^{+\infty}\sum_{k=0}^n\frac{x^k}{k!}\cdot C_{n-k}x^{n-k}\\&=\sum_{n=0}^{+\infty}\frac {x^n}{n!}\sum_{n=0}^{+\infty}C_nx^n\end{aligned}$$
从而由级数 $\sum_{n=0}^{+\infty}\frac {x^n}{n!}=e^x$ 即得
$$g'(x)=e^xg(x)$$
转化为了微分方程问题。记 $h(x)=\ln g(x)$，两边取对数有
$$h(x)+\ln h'(x)=x+h(x)\Rightarrow h'(x)=e^x$$
这样就基本做完了。代初值有 $h(x)=e^x-1$，从而 $g(x)=e^{e^x-1}$。最后泰勒展开并代入 $B_n=n!C_n$，即可完成，好了。

**注：去 OEIS 查了一下，这个数列叫 [Bell number](https://oeis.org/A000110)，有兴趣的可以进行深层次的了解。对我而言，这种 $e^{e^x}$ 形式答案的确令人颇为惊讶。**
