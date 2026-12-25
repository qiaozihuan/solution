兜了一圈发现连个正确的时间复杂度都没有，过来踢两脚的。

---

题目直接把递推式子都糊你脸上了你还不会做就不厚道了蛤：

$$f(x)=\begin{cases}
1,&x=1\\
\displaystyle\sum_{k=2}^xf\Big(\Big\lfloor\frac xk\Big\rfloor\Big),&x>1
\end{cases}$$

式子都不带推的那种独脚筛，时间复杂度 $O(n^\frac34)$ 妥妥够。

---

下面是对时间复杂度的分析。

>首先要知道数论分块的两个性质。
>
>- $\textbf{Lemma 1.}$（取值的基数）
>
>    我们定义 $n$ 的数论分块的取值分布 $R(n)$：
>    $$
>    R(n)=\bigg\{\Big\lfloor\frac nk\Big\rfloor\ \bigg|\ 2\le k\le n\bigg\}
>    $$
>    则有 $|R(n)|=O(\sqrt n)$。
>
>    $\textbf{Proof: }$ 我们对 $k$ 进行分讨。
>
>    一部分，当 $k\le\sqrt n$ 时，$k$ 至多有 $\sqrt n$ 种取值，故 $\displaystyle\Big\lfloor\frac nk\Big\rfloor$ 至多有 $\sqrt n$ 种取值；
>
>    另一部分，当 $k>\sqrt n$ 时，$\displaystyle\Big\lfloor\frac nk\Big\rfloor<\sqrt n$ 且其为单调不增函数，故至多有 $\sqrt n$ 种取值。
>
>    两部分相加，则与 $|R(n)|\le2\sqrt n=O(\sqrt n)\ \ \blacksquare$
>
>- $\textbf{Lemma 2.}$（取值的包含性）
>
>    对于 $m\in R(n)$，则有 $R(m)\subset R(n)$。
>
>    $\textbf{Proof: }$ 记 $m=\displaystyle\Big\lfloor\frac na\Big\rfloor$，则：
>    $$
>    R(m)=\bigg\{\Big\lfloor\frac n{ab}\Big\rfloor\ \bigg|\ 2\le b\le m\bigg\}
>    $$
>    注意到 $2\le ab\le n$ 故 $\displaystyle\Big\lfloor\frac n{ab}\Big\rfloor\in R(n)\ \ \blacksquare$
>
>综上，可以发现，对于求解 $S(n)$，由 $\textbf{Lemma 1\&2.}$ 可得我们的状态数确实是 $O(\sqrt n)$ 的，但这并不意味着时间复杂度就是 $O(1)$ 的，我们需要更加深入的分析。
>
>由 $\textbf{Lemma 2.}$ 可知，每个状态只要转移一次；既然各状态独立，那我们仿照 $\textbf{Lemma 1.}$，也对 $k$ 进行分讨：
>
>- $k\le\sqrt n$，这部分的时间复杂度即为：
>
>  $$
>  \sum_{k=1}^{\lfloor\sqrt n\rfloor}O\Bigg(\Bigg|R\bigg(\Big\lfloor\frac nk\Big\rfloor\bigg)\Bigg|\Bigg)=\sum_{k=1}^{\lfloor\sqrt n\rfloor}O\Bigg(\sqrt\frac nk\Bigg)
>  $$
>
>- $k>\sqrt n$，即 $m<\sqrt n$，这部分的时间复杂度即为：
>  
>  $$
>  \sum_{m=1}^{\lfloor\sqrt n\rfloor}O\Big(\Big|R(m)\Big|\Big)=\sum_{m=1}^{\lfloor\sqrt n\rfloor}O\big(\sqrt m\big)
>  $$
>
>离散求和不好求，我们用连续积分积一下，反正 $\Delta x=1$ 不会差多少（
>
> $$
> O\Bigg(\int_0^{\sqrt n}\sqrt{\frac nk}\ \text{d}k\Bigg)+O\Bigg(\int_0^{\sqrt n}\sqrt m\ \text{d}m\Bigg)=O(n^\frac 34)
> $$
>
>我们可以利用相同的方式，计算预处理了 $m\in[1,K]$ 后的杜教筛的时间复杂度（要求 $K\ge O(\sqrt n)$）：
>
>只有状态 $K<m\le n$ 才需要转移，对应的，可得 $\displaystyle K<\frac nk\le n$，变换可得 $1\le k<\displaystyle\frac nK$。
>
>所以，预处理（设其时间复杂度为 $O(T)$）和杜教筛主体的时间复杂度之和为：
>$$
>T(K)+\sum_{k=1}^{\lfloor\frac nK\rfloor}O\Bigg(\Bigg|R\bigg(\Big\lfloor\frac nk\Big\rfloor\bigg)\Bigg|\Bigg)=T(K)+\sum_{k=1}^{\lfloor\frac nK\rfloor}O\Bigg(\sqrt\frac nk\Bigg)
>$$
>依旧是使用积分代替和式：
>$$
>T(K)+O\Bigg(\int_0^\frac nK\sqrt\frac nk\ \text{d}k\Bigg)=T(K)+O\bigg(\frac n{\sqrt K}\bigg)
>$$
>
>如果经计算后得到比 $O(n^\frac 34)$ 更劣的时间复杂度，那么你的 $K$ 一定没到 $O(\sqrt n)$。
>
>至于为什么，~~留作习题读者自证~~，其实你看推导的式子就知道了。

---

但！是！这题没有线性的预处理，只能 $O(K^\frac 32)$ 暴算。

> **时间复杂度推导**
>
> 根据我们的算法，有 $O(T)=O(K^\frac 32)$，带入上式即得：
>
> $$
> O(K^\frac 32)+O\bigg(\frac n{\sqrt K}\bigg)
> $$
>
> 两部分，左边是单调增，右边是单调减，明显两部分持平时时间复杂度最优：
>
> $$
> O(K^\frac 32)=O\bigg(\frac n{\sqrt K}\bigg)
> $$
>
> 两边同时取对数，即得：
>
> $$
> \frac 32\ln K=\ln n-\frac 12\ln K
> $$
>
> 解得 $\displaystyle\ln K=\frac 12\ln n$，即 $K=\Theta(\sqrt n)$ 时时间复杂度最优。
>
> 回代可得时间复杂度仍未 $O(n^\frac 34)$。

但是确实需要这个常数优化，因为 `unordered_map` 的常数太大了 qwq。（建议是放在 $5\times10^4$ 的样子

以及，不要全用 `unordered_map` 存，预处理的部分直接用 `int[]` 存就好，会快很多。（我的实现是 $500\text{ ms}$ 的

（后来听说这东西是可以上 Dirichlet 前缀和的 Polylog？不知道，没了解过。
