思维难度较低，关键在于如何计算多项式。

发现一个元素造成的贡献只和比它小且位置在其后的元素个数有关。不妨考虑已经有一个 $n-1$ 的排列，现在要把元素 $n$ 插入其中。若插入在当前排列最后一个元素后则新增了 $0$ 个逆序对、造成了 $\times1$ 的贡献；若插入在当前排列最后一个元素前则新增了 $1$ 个逆序对、造成了 $\times n$ 的贡献；若插入在当前排列倒数第二个元素前则新增了 $2$ 个逆序对、造成了 $\times n^2$ 的贡献；以此类推。

显然答案的生成函数是：

$\begin{aligned}
&(1)(1+2x)(1+3x+9x^2)\cdots\\
=&\prod\limits_{i=1}^n\sum\limits_{j=0}^{i-1}(ix)^j\\
=&\prod\limits_{i=1}^n\frac{1-i^ix^i}{1-ix}
\end{aligned}$

分子可以用经典套路转积为和：

$\begin{aligned}
&\prod\limits_{i=1}^n(1-i^ix^i)=\exp\sum\limits_{i=1}^n\ln(1-i^ix^i)\\
\because&\ln'(1-k^kx^k)\\
=&\frac{(1-k^kx^k)'}{1-k^kx^k}\\
=&\frac{-k^{k+1}x^{k-1}}{1-k^kx^k}\\
=&\sum\limits_{i=0}^\infty(k^kx^k)^i(-k^{k+1}x^{k-1})\\
=&-\sum\limits_{i=0}^\infty k^{k(i+1)+1}x^{k(i+1)-1}\\
\therefore&\ln(1-k^kx^k)\\
=&\int\ln'(1-k^kx^k)\text dx+C\\
=&\int(-\sum\limits_{i=0}^\infty k^{k(i+1)+1}x^{k(i+1)-1})\text dx+C\\
=&-\sum\limits_{i=0}^\infty\frac{k^{k(i+1)+1}}{k(i+1)}x^{k(i+1)}+C\\
=&-\sum\limits_{i=1}^\infty\frac{k^{ki}}{i}x^{ki}+C\\
\because&[x^0]\ln(1-k^kx^k)=\ln(1-k^k0^k)=\ln1=0\\
\therefore&C=0\\
\therefore&\ln(1-k^kx^k)=-\sum\limits_{i=1}^\infty\frac{k^{ki}}{i}x^{ki}\\
&\prod\limits_{i=1}^n(1-i^ix^i)=\exp-\sum\limits_{i=1}^n\sum\limits_{j=1}^\infty\frac{i^{ij}}jx^{ij}
\end{aligned}$

这个和式可以直接 $O(n\ln n)$ 暴力处理出来。

分母再次套用转积为和：

$\begin{aligned}
&\prod\limits_{i=1}^n\frac1{1-ix}=\exp\sum\limits_{i=1}^n\ln\frac1{1-ix}\\
\because&\ln'\frac1{1-kx}\\
=&(1-kx)(\frac1{1-kx})'\\
=&(1-kx)(-\frac{(1-kx)'}{(1-kx)^2})\\
=&\frac k{1-kx}\\
=&\sum\limits_{i=0}^\infty k^{i+1}x^i\\
\therefore&\ln\frac1{1-kx}\\
=&\int\sum\limits_{i=0}^\infty k^{i+1}x^i\text dx+C\\
=&\sum\limits_{i=1}^\infty\frac{k^i}ix^i+C\\
\because&[x^0]\ln\frac1{1-kx}=\ln\frac1{1-k\cdot0}=\ln1=0\\
\therefore&C=0\\
\therefore&\ln\frac1{1-kx}=\sum\limits_{i=1}^\infty\frac{k^i}ix^i\\
&\prod\limits_{i=1}^n\frac1{1-ix}=\exp\sum\limits_{i=1}^n\sum\limits_{j=1}^\infty\frac{i^j}jx^j
\end{aligned}$

化简到这里似乎就僵住了，因为这个和式暴力处理是 $O(n^2)$ 的。那么我们试着转化一下形式，看看能否让求和变简单：

$\begin{aligned}
\because&e^{kx}=\sum\limits_{i=0}^\infty\frac{k^i}{i!}x^i\\
\therefore&\frac{e^{kx}-1}x=\sum\limits_{i=0}^\infty\frac{\frac{k^{i+1}}{i+1}}{i!}x^i\\
\therefore&\int\frac{e^{kx}-1}x\text dx=\sum\limits_{i=1}^\infty\frac{\frac{k^i}i}{i!}x^i\\
\therefore&\sum\limits_{i=1}^n\sum\limits_{j=1}^\infty\frac{i^j}jx^j=\sum\limits_{i=1}^n\sum\limits_{j=1}^\infty([\frac{x^j}{j!}]\int\frac{e^{ix}-1}x\text dx)x^j\\
\therefore&[x^n]\sum\limits_{i=1}^n\sum\limits_{j=1}^\infty\frac{i^j}jx^j\\
=&[\frac{x^n}{n!}]\sum\limits_{i=1}^n\int\frac{e^{ix}-1}x\text dx\\
=&[\frac{x^n}{n!}]\int\frac1x\sum\limits_{i=1}^n(e^{ix}-1)\text dx\\
=&[\frac{x^n}{n!}]\int\frac1x(\frac{e^x-e^{(n+1)x}}{1-e^x}-n)\text dx
\end{aligned}$

我们成功地将原和式经过一系列变形，变为了一个等比数列求和！求出这个 $\text{EGF}$ 再转回 $\text{OGF}$，就得出了答案生成函数的分母。

（然而被卡常了，现在还过不去T_T）
