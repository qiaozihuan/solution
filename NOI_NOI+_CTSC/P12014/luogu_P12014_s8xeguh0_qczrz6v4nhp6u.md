前情提要：[P10175 「OICon-02」Subtree Value](https://www.luogu.com.cn/problem/P10175)。本文内容与该题第一篇题解有很大重合。

### Solution

首先将 $u^v$ 质因数分解，转化为 ${}\bmod p^k$ 的问题，最后再 CRT 合并；同时线段树分治 + 可撤销并查集维护连通性，然后考虑如何快速维护信息。

将一个连通块内的答案视为一个多项式 $F(x)$，则我们有结论 $F(x)\equiv F(x)\bmod x^{\underline{pk}}\pmod {p^k}$。这是因为 $F(x)\bmod x^{\underline{pk}}$ 相当于减去若干倍的 $x^{\underline{pk}}$，而 $p^k|x^{\underline{pk}}$，于是原命题得证。

这就是说 $F(x)$ 的次数至多为 $pk-1$，我们代入 $pk$ 个点值进去拉插一下就好了。

时间复杂度 $O(q\log^2 n\sum_{i=1}^kp_ia_i)$，其中 $u^v=\prod_{i=1}^kp_i^{a_i}$。

代码很丑不放了。拉插存在一些细节。
