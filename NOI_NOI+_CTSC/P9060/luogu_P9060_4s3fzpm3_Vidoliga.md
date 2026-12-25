提供模拟赛想到的另类做法，比较可惜的是赛时没调出来。

考虑硬推式子是什么样子的。

$$\begin{aligned} 
&\prod\limits_{p=1}^{V} p^{\sum\limits_{T \subseteq [l_i,r_i],T \not=\varnothing}[\gcd\limits_{u \in T} a_u=p]}\\
&=\prod\limits_{p=1}^{V} p^{\sum\limits_{i=1}^{\frac{V}{p}} \mu(i) \left(2^{\sum\limits_{u\in [l_i,r_i]}[ip|a_u]}-1 \right)}\\
&=\prod\limits_{T=1}^{V} \left(\prod\limits_{p|T}p^{\mu(\frac{T}{p})}\right)^{  \left(2^{\sum\limits_{u\in [l_i,r_i]}[ip|a_u]}-1 \right)} \end{aligned}
$$

这时候已经有较为优秀的 $O(nq)$ 做法了。

感觉直接干瞪这个式子出结果显然不现实。

那玩玩性质呗，注意一下这部分底数，类似莫比乌斯反演基础式子。

$f(T)=\prod\limits_{p|T}p^{\mu(\frac{T}{p})}$

通过打表/朴素推导，不难发现这个式子不为 $1$ 当且仅当：

$T=p^q$，其中 $p$ 为质数。

并且可以发现 $f(p^q)=p$。

具体推导较为简单，不在这里阐述。

那么可能直接想到上个莫队就可以了？

但是有复杂度上两个瓶颈，一个是质因数个数为 $\log$ 级别的，另一个问题是逆元和幂次需要一个 $\log$ ，那么如果直接上的话就要 $O(n \sqrt q \log ^2 V)$，这显然是过不了的。

先考虑解决前面质因数的 $\log $ 的问题，考虑根号分治。

对于 $\leq \sqrt{V}$ 的贡献，枚举当前 $T$ 然后暴力算贡献。

对于 $> \sqrt{V}$ 的贡献，由于一个数 $\geq\sqrt{V}$ 的质因子之多 $1$ 个，考虑朴素的莫队解决即可。

分析一下复杂度：前者复杂度为 $O((n+q) \sqrt{V} \log V)$，后者莫队复杂度为 $O(n \sqrt{q} \log V)$。

考虑另一个 $\log$ 怎么解决，逆元和幂次的话，如果不用 $\log $ 的话，只能通过预处理解决。

我们需要形如求模意义下 $p^{2^{k}-1}$，可以考虑分别预处理 处理 $p^{2^{k}}$ 和 $p^{-1}$ 的逆元。

对于固定 $p\leq \sqrt{V}$ 前者通过递推式可预处理，后者正常线性求逆元即可。

这部分复杂度为 $O(n \sqrt{V})$。

而对于 $p>\sqrt{V}$ 。由于 $\sum k=O(n)$ ，所以通过计算每个 $p$ 对应的最大的 $k$，然后同样预处理即可。

复杂度 $O(n)$。

所以总的复杂度为 $O(n \sqrt{q} +n\sqrt{V})$。
