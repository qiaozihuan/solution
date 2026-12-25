##  [LMXOI Round 2] Annihilation 题解

出题人题解

#### Part1.假设没有 $\gcd$ 

如果没有 $\gcd$ 的话就很典了。我们设 $f_{i,j}$ 为第 $i$ 个点，其最大值为 $j$ 的方案数。则有转移：

$$f_{x,y}\gets \sum \limits _{u\in son_x}(f_{x,y}+\sum\limits _{i=1}^{y}f_{u,i}+  f_{x,y}\times\sum\limits _{i=1}^{y}f_{u,i})$$

 很明显这个东西可以用前缀和优化。这样子我们就可以求出对于每个点每个最大值的方案数，因为是树上问题，所以需要用线段树合并来解决，还需要记住 $laz$ 标记合并的时候需要将方案数分类讨论一下。然后考虑维护 $k$ 的最大值的倍数，这个东西用线段树上也是好解决的，我们只需要只计算其为 $k$ 倍数的贡献，然后维护的前缀和也是相同的。

#### Part2.加入 $\gcd$ 的做法

我们可以发现，假设我们枚举 $\gcd$ 会有很多重复的部分。具体就体现在对于一个集合内的数字其 $\gcd > x$，而 $x$ 又是其 $\gcd$ 的因数，那么对于这个贡献我们就会计算多次，这样子我们是肯定不想得到的。那么我们尝试去暴力容斥，我们枚举因数，将拥有枚举因数的点拿出来，建立一颗虚树，可以证明虚树中点数总和最多为 $O(n \ln n)$ 级别的因为我们题目保证了所有数字为 $1\sim n$ 的集合，所以可以对每个数字的因数贡献记录下来，直接暴力容斥，对于虚点可以直接计算，虚边可以用树上前缀和计算。时间复杂度为 $n\ln n \log^2 n $ 无法通过，大概可以过 $5 \times 10^4$ 的点？

我们可以考虑更为优雅的容斥方法。我们设 $f(n),g(n)$ 为最大值相同的情况下 $\gcd$ 恰好为 $n$ 的方案数，以及 $\gcd$ 为 $n$ 因数的方案数。然后我们就可以得到式子。

$$g(n)=\sum\limits_{n \mid d}f(d)$$

这个式子的形式很熟悉，就像莫比乌斯函数的反演形式，所以我们可以引入。

$$g(n)=\sum\limits _{n \mid d}f(d)\iff f(n)=\sum\limits_{d \mid n}\mu(\frac{n}{d})g(d)$$

我们尝试通过逆推法来证明。

$$\begin{aligned}
\sum_{n\mid d}g(d)\mu\left(\dfrac{d}{n}\right)
&=\sum_{d=1}^{+\infty} \mu(d)g(dn) \\
&=\sum_{d=1}^{+\infty}\mu(d)\sum_{dn\mid k}f(k) \\
&=\sum_{n \mid k}f(k)\sum_{d \mid\frac{k}{n}}\mu(d)\\ &=\sum_{n\mid k}f(d)\left[\dfrac{k}{n}=1\right]\\
&=f(n) \end{aligned}$$

这样子我们就可以得到一个反向式子。

$$f(n)=\sum\limits_{d \mid n}\mu(\frac{n}{d})g(d)$$

我们可以发现，对于 $g(n)$ 来说是很好求的，我们只需要直接枚举因数对于虚树计算即可，我们计算出来的值就是为 $\gcd$ 因数的答案 。所以我们直接把 $b$ 数组按照上述式子容斥一下即可。

时间复杂度 $O(n\ln n\log n)$ 。带有巨大常数。

代码比较长 [link](https://www.luogu.com.cn/paste/yupc0dwa)
