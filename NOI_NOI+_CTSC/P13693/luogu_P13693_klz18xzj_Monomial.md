我们令 $a_{i} \gets v_{i-1}-1(1 \leq i \leq n)$，那么最小缺失元素即为区间 $\operatorname{mex}$。首先观察一些性质。

- 性质 $1$：每个子区间的 $\operatorname{mex} =$ 询问区间的 $\operatorname{mex}$。

容易得到每个子区间的 $\operatorname{mex} \leq$ 询问区间的 $\operatorname{mex}$。然后我们需要保证每个子区间的 $\operatorname{mex}$ 相同，那么 $\leq$ 子区间 $\operatorname{mex}$ 的数，要么在子区间内全出现，要么全部出现，要么全不出现。然后有小于询问区间的 $\operatorname{mex}$ 的数，在区间内至少出现一次，那么对于 $<$ 询问区间的 $\operatorname{mex}$ 的数，我们排除掉了全不出现的情况，那么这些数在子区间内至少出现一次，也就得到了每个子区间的 $\operatorname{mex}$ 等于询问区间的 $\operatorname{mex}$。

- 性质 $2$：若 $k+1$ 可以取到，那么 $k$ 必定能取到。

考虑合并相邻两个子区间，显然 $[0,\operatorname{mex})$ 内的数依然可以继续取到，$\operatorname{mex}$ 依然不可以取到，那么 $\operatorname{mex}$ 不变。

现在，我们可以获得一个 $\mathcal{O}(nq \log V)$ 的做法，我们每次向右跳最短的 $\operatorname{mex}$ 区间即可。

- 性质 $3$：极短的 $\operatorname{mex}$ 区间只有 $\mathcal{O}(n)$ 个。

[P9970 [THUPC 2024 初赛] 套娃](https://www.luogu.com.cn/problem/P9970) 一题的套路，维护上我们考虑提取出 $a_{i}=0$ 的位置，然后不断扩展即可。

那么我们现在的问题转化为，我们的询问区间内包含了多少个极短的 $\operatorname{mex}$ 区间，由于极短没有包含关系，我们倍增维护即可。

那么复杂度即为 $\mathcal{O}((n+q)\log n)$。
