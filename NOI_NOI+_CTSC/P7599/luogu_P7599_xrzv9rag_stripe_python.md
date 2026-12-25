> 给定长为 $n$ 的排列 $a_i$。设 $f(i)$ 为 $j<i \land a_j>a_i$ 的最大的 $j$，$g(i)$ 为 $j>i \land a_j>a_i$ 的最小的 $j$。连边 $i \to f(i)$ 和 $i \to g(i)$。
>
> 设节点 $u,v$ 的最短距离为 $\text{dis}(u,v)$，不可达则为 $+\infty$。进行 $q$ 次询问，给定 $l_1,r_1,l_2,r_2$，求出
> $$
> \min_{s \in [l_1,r_1]} \min_{t \in [l_2,r_2]} \text{dis}(s,t)
> $$
> **强制在线。**
>
> $n \le 2\times 10^5$，$q \le 10^5$，3 秒，1024 MB。

建立 $a_i$ 的大根笛卡尔树，设 $\text{fa}(i)$ 为 $i$ 的父节点。

**性质 1** $\text{fa}(i) \in \{f(i),g(i)\}$。

**证明** 不妨设 $p=\text{fa}(i)<i$，则 $i$ 为 $p$ 的右儿子。所有 $p<j<i$ 的 $j$ 位于 $i$ 的左子树，从而 $a_j<a_i$ 而 $a_p>a_i$，故 $f(i)=p$。对 $p>i$ 同理。

设 $i$ 的出边分别为 $i \to \text{fa}(i)$ 和 $i \to \text{to}(i)$。下面考察 $\text{to}$ 链的结构。

**性质 2** $\text{to}(i)$ 必为 $i$ 的祖先。

**证明** 反证，若 $j=\text{to}(i)$ 与 $i$ 分居不同子树，设 $p$ 为 LCA，则 $a_i<a_p$ 且 $a_j<a_p$。若 $i<p<j$ 则 $a_p>a_i$ 从而 $g(i) \le p<j$，与 $j=g(i)$ 矛盾。若 $i>p>j$ 同理。

**性质 3** 若 $u$ 是 $v$ 的祖先，且 $\text{to}(u),\text{to}(v)$ 存在，必有 $\text{dep}_{\text{to}(u)} \le \text{dep}_{\text{to}(v)}$。

**证明** 不难说明 $\text{to}(v)$ 是 $v$ 根链上第一个变向节点的父亲。

若变向点不高于 $u$，则 $\text{to}(v)$ 不超过 $u$ 的深度，而 $\text{to}(u)$ 位于 $u$ 上方。若直到 $u$ 不变向，则 $u$ 和 $v$ 找到同一个变向点，两个 $\text{to}$ 相同。 

下图以 $a=[4,5,8,1,10,9,2,3,6,7]$ 为例展示图结构，绿边为树边，红边为 $\text{to}$ 边。

![graph1792720303860.png](https://cdn.luogu.com.cn/upload/image_hosting/1oq1mri0.webp)

------

先考虑 $\text{dis}(s,t)$ 的求解。根据性质 2，有解当且仅当 $t$ 是 $s$ 祖先。若有解，则 $i \to \text{to}(i)$ 是 $i$ 祖先且跨越多条树边，在 $t$ 子树内尽量多走 $\text{to}$ 链是不劣的。只要从 $s$ 开始跳 $\text{to}$ 链，除非跳出 $t$ 子树，最后再用树边走到 $t$。

-----

再考虑 $l_2=r_2$ 的求解。由性质 2 可得 $s \in \text{subtree}(t)$，故取出交集 $S=\text{subtree}(t) \cap [l_1,r_1]$，若 $S=\varnothing$ 无解。

否则，令 $s=\underset{x \in S}{\text{lca }}{x}$ 不劣，考虑性质 3 易得。根据笛卡尔树 LCA 的意义，只要求出 $S$ 对应的区间 $\min$ 即可。

------

最后考虑 $l_2 \ne r_2$ 的求解。设 $q=\text{lca}(l_2,l_2+1,\cdots,r_2) \in [l_2,r_2]$，须满足 $s \in \text{subtree}(q)$。有解当且仅当 $\text{subtree}(q) \cap [l_1,r_1] \ne \varnothing$。若有解，取出交集 LCA 作为 $s$ 开始跳跃。

注意到最后一步必然是 $i \to g(i)$ 向右跳。我们在 $q$ 子树内尽量跳 $\text{to}$ 链，若当前点 $g$ 边落入 $[l_2,r_2]$ 则只要一步。否则，继续沿 $g$ 链跳过 $g(i)<l_2$ 的点，最后再跳一步也可以进入 $[l_2,r_2]$ 中。

递推出跳 $2^k$ 步 $\text{to}$ 链和 $g$ 链后的位置，以及这 $2^k$ 步中 $g$ 出边指向的标号 $\max$，查询时倍增即可。

复杂度 $O(n \log n+q \log n)$。
