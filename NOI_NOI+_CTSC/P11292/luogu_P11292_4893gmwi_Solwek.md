:::info[AI Gen]
此文章由 AI 辅助生成。
:::
下面的做法时间复杂度为 $O(n^3l+n^2l^2+nl^3)$，空间复杂度为 $O(n^2l+nl^2)$。

:::info[题意简述]{open}

给定一张有 $n$ 个顶点的有向无环图，每个顶点可以染成 $k$ 种颜色之一。图中允许有平行边，输入中的 $(u,v,c)$ 表示从 $u$ 到 $v$ 的 $c$ 条边。

下文把恰好包含 $l$ 个顶点的有向路径称为一条链，经过不同的平行边视为不同的链。对于一次染色，记 $cnt_i$ 为所有顶点都染成颜色 $i$ 的链数，定义这次染色的美丽度为 $\sum_{i=1}^k cnt_i^2$。

求全部染色方案的美丽度之和，对 $P=998244353$ 取模。以下用到 $1\le k<P$、$l\le 20$。

:::

### 将染色转化为公共点计数

直接枚举染色很困难，但将 $cnt_i^2$ 展开后，它统计的就是两条颜色均为 $i$ 的**有序链对**。因此可以交换计数顺序：先固定两条链，再统计有多少种染色会让它们同时被计入答案。两条链允许相同，交换两条不同链的顺序也要分别计数。

设固定的两条链为 $C_1,C_2$，它们有 $s$ 个公共顶点，并集便有 $2l-s$ 个顶点。要让这对链贡献答案，并集中的顶点必须全部染成同一种颜色：先选择这种颜色，再任意染其余顶点，共有 $k\cdot k^{n-(2l-s)}$ 种方案。于是答案为
$$
\mathrm{ans}
=k^{n-2l+1}\sum_{(C_1,C_2)}k^{|V(C_1)\cap V(C_2)|},
$$
其中 $V(C)$ 表示链 $C$ 的顶点集合。后面只需计算这个链对权值和。提取公因子后可能出现负指数，其处理方式会在求答案时说明。

困难在于，两条链是否相交会影响权值，而直接限制两条链的交集不方便。令 $q=k-1$，将每个公共顶点的贡献 $k$ 写成 $1+q$，便有
$$
k^s=(1+q)^s
=\sum_{S\subseteq V(C_1)\cap V(C_2)}q^{|S|}.
$$
这个展开式给出了一种新的计数方式：**从两条链的公共顶点中任选一个子集，每选一个点就乘上 $q$**。称选中的点为钦定公共点。例如，两条链恰有两个公共顶点时，可以都不选、只选其中一个或全部选上，总权值为 $1+q+q+q^2=k^2$。因此，枚举钦定公共点的子集，恰好能得到原来需要的权值。

这里仅要求选中的点是公共点，**并不要求它们是全部公共点**。先对图拓扑排序，并将顶点重新编号为 $0,1,\ldots,n-1$，使每条边都从较小编号指向较大编号。两条链上的公共顶点必然按相同的编号顺序出现，因而可以沿钦定公共点将两条链分别切成若干段。固定这些点之后，各段可以独立选择；即使两条链在某一段内还有其他公共点，也不影响计数。

### 按钦定公共点进行 DP

链恰有 $l$ 个顶点，也就恰有 $d=l-1$ 条边。接下来用多项式的次数记录边数，最后取出两条链都恰有 $d$ 条边的部分。

先预处理任意两点之间的定长路径数。记 $A_{u,v}$ 为从 $u$ 到 $v$ 的边数，$W_r(u,v)$ 为从 $u$ 到 $v$、恰好经过 $r$ 条边的路径数。

:::info[定长路径数的预处理]

初始时 $W_0(u,u)=1$，其余 $W_0(u,v)=0$。枚举最后一条边的起点，可以得到
$$
W_r(u,v)=\sum_{u\le z<v}W_{r-1}(u,z)A_{z,v},
\qquad 1\le r\le d.
$$
这一步耗时 $O(n^3l)$。边数 $A_{z,v}$ 已经包含了平行边的选择，因此不必将它们逐条展开。

:::

为了描述切分后的各段，分别用 $B_v(X)$ 记录任意起点到第一个钦定点 $v$ 的路径，用 $C_{u,v}(X)$ 记录两个相邻钦定点 $u,v$ 之间的路径，用 $E_u(X)$ 记录最后一个钦定点 $u$ 到任意终点的路径。它们的定义为
$$
\begin{aligned}
B_v(X)&=\sum_{r=0}^{d}\left(\sum_s W_r(s,v)\right)X^r,\\
C_{u,v}(X)&=\sum_{r=1}^{d}W_r(u,v)X^r,\qquad u<v,\\
E_u(X)&=\sum_{r=0}^{d}\left(\sum_t W_r(u,t)\right)X^r.
\end{aligned}
$$
现在同时考虑两条链的前缀。定义 $F_v(X,Y)$：对于 $0\le a,b\le d$，$X^aY^b$ 的系数表示，两条前缀分别有 $a,b$ 条边，钦定公共点集合非空、最后一个钦定点为 $v$ 时的权值和。前缀均在 $v$ 结束，每个钦定点贡献一个因子 $q$。

若 $v$ 是第一个钦定点，两条前缀分别由 $B_v(X)$、$B_v(Y)$ 计数；否则枚举前一个钦定点 $u$，在 $F_u$ 的基础上分别接上一段从 $u$ 到 $v$ 的路径。两种情况都新选了 $v$，因此都要乘上 $q$，得到
$$
F_v(X,Y)=\operatorname{trunc}_d\left[
q\left(B_v(X)B_v(Y)
+\sum_{u<v}F_u(X,Y)C_{u,v}(X)C_{u,v}(Y)\right)
\right].
$$
这里 $\operatorname{trunc}_d$ 表示只保留 $X$、$Y$ 的次数**分别**不超过 $d$ 的项。例如 $X^dY^d$ 需要保留，不能按照总次数截断。

:::info[路径拼接与截断的正确性]

前缀和后缀允许没有边，这时链首或链尾就是对应的钦定点，所以 $B_v$、$E_u$ 的常数项都是 $1$。两个相邻钦定点互不相同，中间段则至少有一条边，所以 $C_{u,v}$ 没有常数项。这里只保留至多 $d$ 条边的路径，因为更长的路径段不可能属于需要统计的链。

由于后续只会乘上次数非负的路径多项式，某个变量的次数一旦超过 $d$，就再也不会对最终答案产生贡献，所以每次转移后都可以立即截断。

这个转移不会重复或遗漏：对于一对前缀及其钦定点集合，前一个钦定点以及在它前后的路径段都是唯一确定的。反过来，拓扑编号沿路径严格递增，各段内部顶点的编号落在不同区间，按端点拼接后仍是合法路径。因此按拓扑序计算 $F_v$，就能统计所有非空钦定点集合。

:::

:::info[直接卷积的复杂度]

还需要优化多项式乘法。每个 $F_u$ 有 $O(l^2)$ 个系数，若完全展开二维卷积，一次转移需要 $O(l^4)$。利用乘数可以拆成 $C_{u,v}(X)$ 和 $C_{u,v}(Y)$，先沿 $X$ 卷积，再沿 $Y$ 卷积，可以降至每次 $O(l^3)$，但所有点对仍需 $O(n^2l^3)$。下面进一步利用点值表示，将每次点对转移的代价降到 $O(l^2)$。

:::

### 用点值表示合并转移

多项式相乘时，在同一个点上的取值可以直接相乘。因此，我们不直接保存 $F_v$ 的系数，而是保存它在一组固定点上的取值。这样，转移中的乘法就变成了逐点乘法；剩下要解决的是如何在点值表示下截断高次项。

每个已经处理的 $F_u$ 在两个变量上的次数都不超过 $d$，每个 $C_{u,v}$ 的次数也不超过 $d$。因此，**每个顶点截断前的多项式，在两个变量上的次数都不超过 $2d$**。这给出了所需点值的数量：令 $N=2d+1$，取 $N$ 个不同的点 $x_i=i$，其中 $0\le i<N$。由于 $l\le20$，有 $N\le39<P$，这些点在模 $P$ 意义下互不相同。

记范德蒙德矩阵 $V_{i,j}=x_i^j$，其中 $0\le i,j<N$，令 $W=V^{-1}$，预处理截断矩阵
$$
R_{i,j}=\sum_{a=0}^{d}V_{i,a}W_{a,j}.
$$
若 $H$ 记录二元多项式在 $(x_i,x_j)$ 处的点值，则两个变量分别截断至 $d$ 次后的点值矩阵为 $RHR^{\mathsf T}$，其中上标 $\mathsf T$ 表示转置。

:::info[截断矩阵的推导]

先考虑一元多项式。设它的系数列向量为 $a$，在上述点的取值列向量为 $h$，则 $h=Va$，其中 $V_{i,j}=x_i^j$，$0\le i,j<N$。矩阵 $V$ 称为范德蒙德矩阵。次数不超过 $2d$ 的多项式由这 $N$ 个点值唯一确定，因此 $V$ 可逆。预处理 $W=V^{-1}$ 后，就能通过 $a=Wh$ 将点值还原为系数。

截断到 $d$ 次的操作也可以预处理成一个固定矩阵：先用 $W$ 还原系数，只保留前 $d+1$ 个系数，再用 $V$ 求点值。记这个变换为 $R$，则
$$
R_{i,j}=\sum_{a=0}^{d}V_{i,a}W_{a,j}.
$$
于是，原点值列向量为 $h$ 时，截断后的点值列向量就是 $Rh$。

对于二元多项式，用矩阵 $H$ 保存点值，其中 $H_{i,j}$ 是它在 $(x_i,x_j)$ 处的值。固定 $Y=x_j$ 时，第 $j$ 列记录了一个关于 $X$ 的一元多项式，所以左乘 $R$ 可以截断 $X$ 的高次项。再对每一行做同样的操作，就能截断 $Y$ 的高次项。因此，两个变量都截断到 $d$ 次后的点值矩阵为
$$
RHR^{\mathsf T},
$$
其中 $R^{\mathsf T}$ 表示 $R$ 的转置。

:::

将这个方法用于 DP。记 $f_v$ 为 $F_v$ 的点值矩阵，$b_{v,i}=B_v(x_i)$、$c_{u,v,i}=C_{u,v}(x_i)$。处理顶点 $v$ 时，先计算截断前的点值矩阵 $H_v$：
$$
(H_v)_{i,j}
=q\left(b_{v,i}b_{v,j}
+\sum_{u<v}(f_u)_{i,j}c_{u,v,i}c_{u,v,j}\right),
$$
然后令 $f_v=RH_vR^{\mathsf T}$。由于截断是线性操作，**可以先累加来自所有 $u$ 的转移，再统一截断一次**。求和不会提高多项式次数，所以汇总后的 $H_v$ 仍满足每个变量次数不超过 $2d$ 的要求，插值和截断都是精确的。

对于每个点对 $(u,v)$，只需处理 $N^2$ 个点值，耗时 $O(l^2)$；而两次矩阵乘法只需对每个顶点各执行一次，耗时 $O(l^3)$。因此，整个 DP 的复杂度降为 $O(n^2l^2+nl^3)$。

### 补全后缀并求出答案

DP 统计了钦定点集合非空的情况。对于空集，两条链可以独立选择。记长度为 $l$ 的链总数为 $T=\sum_{s,t}W_d(s,t)$，空集的贡献就是 $T^2$。注意，这部分包含所有链对，也包含有公共顶点的链对；它表示没有选择钦定点，并不限制两条链没有公共点。

若钦定点集合非空，枚举最后一个钦定点 $u$，接上由 $E_u$ 计数的两条后缀，并取出 $X^dY^d$ 的系数。令 $z_{u,i}=W_{d,i}E_u(x_i)$，这部分贡献就是 $\sum_{i,j}z_{u,i}(f_u)_{i,j}z_{u,j}$。

:::info[后缀系数的提取]

若钦定点集合非空，枚举最后一个钦定点 $u$，再给两条前缀分别接上由 $E_u$ 计数的后缀。所需贡献为
$$
[X^dY^d]\,F_u(X,Y)E_u(X)E_u(Y),
$$
其中 $[X^dY^d]$ 表示取出 $X^dY^d$ 的系数。每条完整链恰有 $d$ 条边，而最后一个钦定点唯一确定，因此这样收尾仍然不重不漏。

这里不必把整个多项式还原为系数。设 $w_i=W_{d,i}$，也就是逆矩阵 $W$ 的第 $d$ 行。对于任意次数不超过 $2d$ 的一元多项式 $G$，其 $d$ 次系数为 $\sum_i w_iG(x_i)$。分别对两个变量应用这一结论，便能直接从点值取出所需系数：
$$
\begin{aligned}
&[X^dY^d]\,F_u(X,Y)E_u(X)E_u(Y)\\
&\qquad=\sum_{i=0}^{N-1}\sum_{j=0}^{N-1}
w_iw_j(f_u)_{i,j}E_u(x_i)E_u(x_j).
\end{aligned}
$$
乘上后缀后，每个变量的次数仍不超过 $2d$，因此这个取系数方法适用。实现时令 $z_{u,i}=w_iE_u(x_i)$，上式便是 $\sum_{i,j}z_{u,i}(f_u)_{i,j}z_{u,j}$，每个顶点耗时 $O(l^2)$。

:::

将空集与非空集合的贡献相加，记为
$$
S=T^2+\sum_u\sum_{i=0}^{N-1}\sum_{j=0}^{N-1}
z_{u,i}(f_u)_{i,j}z_{u,j}.
$$
对于每对链，枚举钦定点子集的总权值恰为 $k^{|V(C_1)\cap V(C_2)|}$，所以 $S$ 就是最初需要计算的链对权值和。最终答案为 $k^{n-2l+1}S$。

:::info[负指数与实现细节]

虽然 $n-2l+1$ 可能为负，但 $1\le k<P$，所以 $k$ 在模 $P$ 意义下可逆。由费马小定理，将指数对 $P-1$ 取模并调整到非负范围后快速幂即可，这与原来的整数计数等价。当 $k=1$ 时，$q=0$，所有非空钦定点集合的贡献都为零，代码直接输出 $T^2$。

代码中的 `ways` 保存 $W_r(u,v)$，`pre_eval`、`seg_eval`、`suf_eval` 分别保存三类路径多项式的点值，`dp` 保存 $f_v$。交换两条链后权值不变，因此点值矩阵对称；代码在转移和第二次矩阵乘法中只计算上三角，再对称填充，收尾时也将非对角元素的贡献乘上 $2$。

:::

:::success[参考代码]

```cpp
#include <bits/stdc++.h>
using namespace std;

using u32 = uint32_t;
using u64 = uint64_t;
using u128 = __uint128_t;

static constexpr u32 MOD = 998244353;

u32 mod_pow(u32 a, long long e) {
    long long phi = MOD - 1;
    e %= phi;
    if (e < 0) e += phi;
    u32 r = 1;
    while (e) {
        if (e & 1) r = (u64)r * a % MOD;
        a = (u64)a * a % MOD;
        e >>= 1;
    }
    return r;
}

vector<u32> inverse_matrix(vector<u32> a, int n) {
    const int m = 2 * n;
    vector<u32> z((size_t)n * m);
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < n; ++j) z[(size_t)i * m + j] = a[(size_t)i * n + j];
        z[(size_t)i * m + n + i] = 1;
    }

    for (int col = 0; col < n; ++col) {
        int pivot = col;
        while (z[(size_t)pivot * m + col] == 0) ++pivot;
        if (pivot != col) {
            for (int j = 0; j < m; ++j)
                swap(z[(size_t)pivot * m + j], z[(size_t)col * m + j]);
        }

        u32 iv = mod_pow(z[(size_t)col * m + col], MOD - 2);
        for (int j = col; j < m; ++j)
            z[(size_t)col * m + j] = (u64)z[(size_t)col * m + j] * iv % MOD;

        for (int i = 0; i < n; ++i) if (i != col) {
            u32 factor = z[(size_t)i * m + col];
            if (!factor) continue;
            for (int j = col; j < m; ++j) {
                u32 sub = (u64)factor * z[(size_t)col * m + j] % MOD;
                u32 &cur = z[(size_t)i * m + j];
                cur = (cur >= sub ? cur - sub : cur + MOD - sub);
            }
        }
    }

    vector<u32> res((size_t)n * n);
    for (int i = 0; i < n; ++i)
        for (int j = 0; j < n; ++j)
            res[(size_t)i * n + j] = z[(size_t)i * m + n + j];
    return res;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int id, n, l, M;
    u32 k;
    cin >> id >> n >> k >> l >> M;

    struct Edge { int u, v; u32 c; };
    vector<Edge> edges;
    vector<vector<int>> graph(n);
    vector<int> indeg(n, 0);

    for (int i = 0; i < M; ++i) {
        int u, v;
        u32 c;
        cin >> u >> v >> c;
        --u; --v;
        edges.push_back({u, v, c});
        graph[u].push_back(v);
        ++indeg[v];
    }

    queue<int> que;
    for (int i = 0; i < n; ++i) if (!indeg[i]) que.push(i);
    vector<int> order;
    while (!que.empty()) {
        int u = que.front();
        que.pop();
        order.push_back(u);
        for (int v : graph[u]) if (--indeg[v] == 0) que.push(v);
    }

    vector<int> pos(n);
    for (int i = 0; i < n; ++i) pos[order[i]] = i;
    vector<u32> adj((size_t)n * n, 0);
    for (auto [u, v, c] : edges) adj[(size_t)pos[u] * n + pos[v]] = c;

    const int D = l - 1;
    const int N = 2 * D + 1;

    auto wid = [n](int r, int u, int v) -> size_t {
        return ((size_t)r * n + u) * n + v;
    };

    vector<u32> ways((size_t)(D + 1) * n * n, 0);
    for (int i = 0; i < n; ++i) ways[wid(0, i, i)] = 1;

    // Exact-length path counts.  One u128 reduction per (r,u,v).
    for (int r = 1; r <= D; ++r) {
        for (int u = 0; u < n; ++u) {
            for (int v = u + 1; v < n; ++v) {
                u128 sum = 0;
                for (int z = u; z < v; ++z)
                    sum += (u64)ways[wid(r - 1, u, z)] * adj[(size_t)z * n + v];
                ways[wid(r, u, v)] = (u32)(sum % MOD);
            }
        }
    }

    u64 total_sum = 0;
    for (int u = 0; u < n; ++u)
        for (int v = 0; v < n; ++v)
            total_sum += ways[wid(D, u, v)];
    u32 total = total_sum % MOD;

    // k=1 makes q=0, so only the empty marked set remains.
    if (k == 1) {
        cout << (u64)total * total % MOD << '\n';
        return 0;
    }

    // Vandermonde matrix V[p,a] = p^a, 0 <= p,a < N.
    vector<u32> V((size_t)N * N);
    for (int p = 0; p < N; ++p) {
        u32 cur = 1;
        for (int a = 0; a < N; ++a) {
            V[(size_t)p * N + a] = cur;
            cur = (u64)cur * p % MOD;
        }
    }
    vector<u32> W = inverse_matrix(V, N);

    // R = V[:,0..D] * W[0..D,:].
    vector<u32> R((size_t)N * N);
    for (int p = 0; p < N; ++p) {
        for (int q = 0; q < N; ++q) {
            u128 sum = 0;
            for (int a = 0; a <= D; ++a)
                sum += (u64)V[(size_t)p * N + a] * W[(size_t)a * N + q];
            R[(size_t)p * N + q] = (u32)(sum % MOD);
        }
    }

    // Prefix/suffix polynomial coefficients.
    vector<u32> pre_coef((size_t)n * (D + 1));
    vector<u32> suf_coef((size_t)n * (D + 1));
    for (int r = 0; r <= D; ++r) {
        for (int v = 0; v < n; ++v) {
            u64 sum = 0;
            for (int u = 0; u < n; ++u) sum += ways[wid(r, u, v)];
            pre_coef[(size_t)v * (D + 1) + r] = sum % MOD;
        }
        for (int u = 0; u < n; ++u) {
            u64 sum = 0;
            for (int v = 0; v < n; ++v) sum += ways[wid(r, u, v)];
            suf_coef[(size_t)u * (D + 1) + r] = sum % MOD;
        }
    }

    vector<u32> pre_eval((size_t)n * N), suf_eval((size_t)n * N);
    for (int v = 0; v < n; ++v) {
        for (int p = 0; p < N; ++p) {
            u128 s1 = 0, s2 = 0;
            for (int r = 0; r <= D; ++r) {
                s1 += (u64)pre_coef[(size_t)v * (D + 1) + r] * V[(size_t)p * N + r];
                s2 += (u64)suf_coef[(size_t)v * (D + 1) + r] * V[(size_t)p * N + r];
            }
            pre_eval[(size_t)v * N + p] = (u32)(s1 % MOD);
            suf_eval[(size_t)v * N + p] = (u32)(s2 % MOD);
        }
    }

    // Evaluations of C_{u,v}; memory order is (u,v,p).
    vector<u32> seg_eval((size_t)n * n * N, 0);
    vector<unsigned char> useful((size_t)n * n, 0);
    auto sid = [n, N](int u, int v, int p) -> size_t {
        return ((size_t)u * n + v) * N + p;
    };
    for (int u = 0; u < n; ++u) {
        for (int v = u + 1; v < n; ++v) {
            bool any = false;
            for (int r = 1; r <= D; ++r) any |= (ways[wid(r, u, v)] != 0);
            if (!any) continue;
            useful[(size_t)u * n + v] = 1;
            for (int p = 0; p < N; ++p) {
                u128 sum = 0;
                for (int r = 1; r <= D; ++r)
                    sum += (u64)ways[wid(r, u, v)] * V[(size_t)p * N + r];
                seg_eval[sid(u, v, p)] = (u32)(sum % MOD);
            }
        }
    }

    auto did = [N](int v, int p, int q) -> size_t {
        return ((size_t)v * N + p) * N + q;
    };
    vector<u32> dp((size_t)n * N * N, 0);
    vector<u32> raw((size_t)N * N), tmp((size_t)N * N);
    const u32 marked_weight = k - 1;

    for (int v = 0; v < n; ++v) {
        // Start with B_v(X) B_v(Y).
        for (int p = 0; p < N; ++p) {
            for (int q = p; q < N; ++q) {
                u32 val = (u64)pre_eval[(size_t)v * N + p]
                              * pre_eval[(size_t)v * N + q] % MOD;
                raw[(size_t)p * N + q] = val;
            }
        }

        // Add all choices of the preceding marked common vertex u.
        for (int u = 0; u < v; ++u) {
            if (!useful[(size_t)u * n + v]) continue;
            for (int p = 0; p < N; ++p) {
                u32 cp = seg_eval[sid(u, v, p)];
                if (!cp) continue;
                for (int q = p; q < N; ++q) {
                    u32 term = (u64)dp[did(u, p, q)] * cp % MOD;
                    term = (u64)term * seg_eval[sid(u, v, q)] % MOD;
                    u32 &cur = raw[(size_t)p * N + q];
                    cur += term;
                    if (cur >= MOD) cur -= MOD;
                }
            }
        }

        for (int p = 0; p < N; ++p) {
            for (int q = p; q < N; ++q) {
                u32 val = (u64)raw[(size_t)p * N + q] * marked_weight % MOD;
                raw[(size_t)p * N + q] = raw[(size_t)q * N + p] = val;
            }
        }

        // tmp = R * raw.
        for (int i = 0; i < N; ++i) {
            for (int j = 0; j < N; ++j) {
                u128 sum = 0;
                for (int z = 0; z < N; ++z)
                    sum += (u64)R[(size_t)i * N + z] * raw[(size_t)z * N + j];
                tmp[(size_t)i * N + j] = (u32)(sum % MOD);
            }
        }

        // dp[v] = tmp * R^T; symmetry halves this multiplication.
        for (int i = 0; i < N; ++i) {
            for (int j = i; j < N; ++j) {
                u128 sum = 0;
                for (int z = 0; z < N; ++z)
                    sum += (u64)tmp[(size_t)i * N + z] * R[(size_t)j * N + z];
                u32 val = (u32)(sum % MOD);
                dp[did(v, i, j)] = dp[did(v, j, i)] = val;
            }
        }
    }

    u32 pair_sum = (u64)total * total % MOD;
    vector<u32> z(N);
    for (int u = 0; u < n; ++u) {
        for (int p = 0; p < N; ++p)
            z[p] = (u64)W[(size_t)D * N + p] * suf_eval[(size_t)u * N + p] % MOD;

        u32 add = 0;
        for (int p = 0; p < N; ++p) {
            u32 term = (u64)z[p] * dp[did(u, p, p)] % MOD;
            term = (u64)term * z[p] % MOD;
            add += term;
            if (add >= MOD) add -= MOD;

            for (int q = p + 1; q < N; ++q) {
                term = (u64)z[p] * dp[did(u, p, q)] % MOD;
                term = (u64)term * z[q] % MOD;
                term = (term + term >= MOD ? term + term - MOD : term + term);
                add += term;
                if (add >= MOD) add -= MOD;
            }
        }
        pair_sum += add;
        if (pair_sum >= MOD) pair_sum -= MOD;
    }

    u32 color_factor = mod_pow(k, (long long)n - 2LL * l + 1);
    cout << (u64)pair_sum * color_factor % MOD << '\n';
    return 0;
}
```

:::
