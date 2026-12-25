[题目链接](https://www.luogu.com.cn/problem/P7278)

之前看 alpha 说有 $\Theta(n \log^2 n)$ 做法，不过我网上翻了一圈没找到有人写过。那我就来水一篇题解。

首先还是快进到答案的计算式：
$$n!-2\sum_{i=n-k}^kg_i\sum_{j=n-k}^{n-i}g_j(n-i-j)!-\sum_{i=4}^nf_iF_{n,i}$$

****
### Part 1

首先考虑快速地求出 $g_i$，这是很简单的。设其生成函数为 $\mathcal G(x)$，则 $\mathcal G(x)=1-(1+P(x))^{-1}$，其中

$$P(x)=\sum_{i\geq 1}i!x^i$$

可以 $\Theta(n \log n)$ 求出，对于答案算式中的这一段：
$$\sum_{i=n-k}^kg_i\sum_{j=n-k}^{n-i}g_j(n-i-j)!$$
我们发现若内层和式中的 $j$ 从 $0$ 开始，那就是标准的卷积式了。所以直接出将「$g_j$ 低于 $n-k$ 的项抹去得到的数列」与 $j!$ 卷积即可。


****
### Part 2

对于答案计算式的第二部分，我们先分析 $f$ 的结构：

$$f_i=i!-2\sum_{j=1}^{i-1}g_j(i-j)!-\sum_{j=4}^{i-1}f_jG_{i,j}$$
等式右边第二项可以直接用 $g_i$ 的递推式化简，而第三项需要用到
$$G_{i,j}=[x^i]P(x)^j$$
所以
$$[x^i]\sum_{j=4}^if_jP(x)^j=2g_i-i! \quad (i\geq 3)$$
我们发现等式左边很像一个多项式复合的形式，把多出来的项消掉，就可以写为
$$\begin{aligned}\mathcal F(P(x))-2P(x)^2+x &=2G(x) \\ \mathcal F(P(x))-2P(x)^2+x&=2\left( 1-\frac{1}{1+P(x)} \right) \\ \mathcal F(x)&=2\left( x^2+\frac{x}{1+x}\right)-P^{\langle -1 \rangle}(x)\end{aligned}$$

现在需要求出
$$\begin{aligned} \sum_{i=4}^nf_i F_{n,i} &= [x^n]\sum_{i=4}^nf_i \hat P(x)^i \\ &=[x^n]\left(\mathcal F\left( \hat P(x)\right)-\hat P(x)-2\hat P(x)^2 \right) \\ &= [x^n]\left(  \frac{\hat P(x)-\hat P(x)^2}{1+\hat P(x)}-P^{\langle -1 \rangle}\left(\hat P(x) \right)\right)\end{aligned}$$
前面一项很容易处理，重点在于后面那项：
$$[x^n]P^{\langle -1 \rangle}\left(\hat P(x) \right)=\frac 1n [x^{n-1}]\left(\frac{x}{\hat P^{\langle -1 \rangle}(P(x))}\right)^n$$
设 $\hat P(Q(x))=P(x)$，根据 $\hat P$ 的微分有限性，$Q(x)$ 可以快速求出：
$$\hat P(x)=x^2\hat P'(x)+x \hat P(x)+x-(k+1)!x^{k+1}$$
两边同时复合 $Q(x)$ 即得
$$\begin{aligned}P(x)&=Q(x)^2 \hat P'(Q(x))+Q(x)P(x)+Q(x)-(k+1)!Q(x)^{k+1}\\(1-Q(x))P(x)&=\frac{Q(x)}{Q'(x)}P'(x)+Q(x)-(k+1)!Q(x)^{k+1}\end{aligned}$$
~~使用 [一阶微分方程](https://www.luogu.com.cn/problem/P6613) 的牛顿迭代法求解即可，总时间复杂度 $\Theta(n \log n)$。~~

牛顿迭代的求解确实有一些问题，具体而言设 $Q'(x)=A(Q(x))$，在牛顿迭代中会用到求 $A'(Q(x))$，这会导致出现 **低于 -1 次** 的项。这本来也问题不大，但是还要求出 $\exp \left(\int A'(Q(x))\text dx\right)$，这样就出现了无限负次项，瞬间爆炸。

暂时还只能用分治 fft 或半在线卷积求解，若有新做法还会补充。

由于模数是 $10^9+7$，就不写代码了。
