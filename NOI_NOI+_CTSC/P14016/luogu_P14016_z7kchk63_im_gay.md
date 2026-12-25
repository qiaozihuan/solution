从 [这道题](https://www.luogu.com.cn/problem/P10013) 的双倍经验来的。。。~~其实是弱化版~~

下文摘自上道题的做题笔记（有删改）。

---

经典题目，不难想到状态：

> 不考虑 $u$ 子树内部的顺序（即对其余 $n-\text{siz}_u+1$ 个点排序），有 $f_{u,i}$ 种合法拓扑序，使得 $u$ 排在第 $i$ 位。

那么答案如何计算？显然应当是 $f_{u,u}X$，其中 $X$ 需要表示加上 $u$ 子树后答案的变化。

考虑原来的拓扑序，$u$ 后面有 $(n-\text{siz}_u+1-j)$ 个点，需要把这些有序点和 $(\text{siz}_u-1)$ 个子树内的无序点归并一下：

$$\begin{aligned}&=\binom{(n-\text{siz}_u+1-j)+(\text{siz}_u-1)}{\text{siz}_u-1} \cdot \text{sort}(\text{siz}_u-1) \\&=\binom{n-j}{\text{siz}_u-1}\cdot \dfrac{\text{siz}_u!}{\prod_{k \in \text{subtree}(u)} \text{siz}_k}\end{aligned}$$

解释一下后面的系数，就是先任意排，对每个结点 $k$ 必须排在整棵子树相对位置最前面，少了 $\text{siz}_k$ 的自由度。

这样统计答案是容易的（后面的 $\text{siz}_k$ 连乘可以递推，不妨记作 $g_u$），考虑 $f$ 的计算。比较巧妙的是，这也是类似的。

具体地，你需要加入 $S=\text{subtree}(u) \setminus \text{subtree}(v) \setminus \{u\}$ 的部分，这对应上述的 $X$。而当其余部分确定后，$v$ 本身的加入并不会引起方案变化，那就是（经化简后）

$$\begin{aligned}f_{v,i} &= \sum_{j=1}^{i-1} f_{u,j} \binom{n-j-\text{siz}_v}{\text{siz}_u-\text{siz}_v-1} \dfrac{(\text{siz}_u-\text{siz}_v-1)!}{\prod_{x \in S} \text{siz}_x} \\&= \sum_{j=1}^{i-1} f_{u,j} \binom{\dots}{\dots} \dfrac{(\text{siz}_u-\text{siz}_v-1)!g(v)\text{siz}_u}{g(u)}\end{aligned}$$

由于和式与 $i$ 无关，前缀和可做到 $\mathcal O(n^2)$。
