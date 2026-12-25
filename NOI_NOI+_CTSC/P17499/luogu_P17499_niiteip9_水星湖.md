# 题意简述

给定一张有向无环图，每个点有一种颜色。支持单点修改颜色，以及询问从某个点出发能够到达多少种不同的颜色。一个点能够到达它自己。

$n,q\le 1.5\times 10^5$，$m\le 3\times 10^5$，颜色编号在 $[1,n]$ 内。

# 思路

单次修改可能影响很多点的答案，直接维护每个点能够到达的颜色集合并不方便。我们将操作序列按长度 $B$ 分块。设当前块内会被修改的点组成集合 $D$，则 $|D|\le B$。**不属于 $D$ 的点，其颜色在整个块内都不会改变。** 因此，可以先统一处理这些点，再在每次询问时枚举 $D$，补上这些点当前的颜色。这里仅暂时忽略 $D$ 中各点的颜色，图上的点和边都保留，路径仍然可以经过它们。

这样还需要解决两个问题：如何快速判断询问点能到达哪些点，以及如何统计颜色并去重。如果对每个点保存长度为 $n$ 的可达性 bitset，空间会达到 $n^2$ 位。实际上，处理当前块时，我们只关心当前块的询问。设本块有 $k\le B$ 次询问，将它们编号为 $0,1,\ldots,k-1$，第 $j$ 次询问的起点为 $x_j$。我们给每个点 $v$ 保存一个长度为 $k$ 的 bitset $R_v$，其中 $R_v[j]=[x_j\leadsto v]$。也就是让每个点记录“本块的哪些询问能够到达我”，这样只需要 $nk$ 位。即使两次询问的起点相同，也分配不同的编号，因为它们发生时的颜色可能不同。

先将每个 $R_{x_j}[j]$ 置为 $1$，再按正拓扑序枚举点。对于每条边 $u\to v$，执行 $R_v\mathrel{|}=R_u$。一个询问能够到达 $u$，就一定能够沿这条边到达 $v$；反过来，除起点自身外，所有可达关系都可以沿路径上的最后一条边转移得到。由于拓扑序保证转移到 $v$ 之前，它的所有前驱都已经处理完，这一遍 DP 就求出了全部 $R_v$。

接下来给每种颜色 $c$ 保存一个长度为 $k$ 的 bitset $C_c$，记录哪些询问能够看到这种颜色。先只考虑本块不修改的点：对于每个 $v\notin D$，执行 $C_{a_v}\mathrel{|}=R_v$。多个点颜色相同时，它们的信息合并到同一个 bitset 中，因此同一种颜色在某次询问中只会记一次。然后按时间顺序执行本块操作：遇到修改就更新 $a_x$；遇到第 $j$ 次询问，就枚举 $v\in D$，若 $R_v[j]=1$，便将 $C_{a_v}[j]$ 置为 $1$。这一步只修改当前询问对应的那一位，不会影响此前或此后的询问。

所有点已经按是否属于 $D$ 分成两部分。第一部分颜色不变，由批量合并处理；第二部分采用询问发生时的颜色，由枚举处理。所以完成本块操作后，$C_c[j]$ 恰好表示第 $j$ 次询问能否看到颜色 $c$，答案就是 $\operatorname{ans}_j=\sum_{c=1}^n C_c[j]$。本块的答案计算完成后，丢掉所有 $R_v,C_c$，只保留修改后的颜色数组，再处理下一块。下面说明如何快速完成最后这一步求和。

**按位并行求和。** 现在每个 $C_c$ 存的是一种颜色对所有询问的贡献，而我们要求每个询问收到多少种颜色。直接枚举所有 $(c,j)$ 需要 $O(nk)$，对 $C_c$ 使用 `popcount` 得到的又是“能看到颜色 $c$ 的询问数”，不是所求答案。因此，需要让 bitset 的每一位分别进行整数加法。

先考虑三个普通的二进制位 $x,y,z$。它们的和介于 $0$ 和 $3$ 之间，可以写成 $x+y+z=s+2t$，其中

$$
s=x\oplus y\oplus z,\qquad
 t=(x\mathbin{\&}y)\mathbin{|}(y\mathbin{\&}z)\mathbin{|}(z\mathbin{\&}x).
$$

$s$ 表示三个数之和的奇偶性，$t$ 表示是否至少有两个数为 $1$。例如 $1+1+1=1+2\times1$，$1+1+0=0+2\times1$。将 $x,y,z$ 换成三个 bitset，同样的按位运算就能同时处理所有询问：得到的 $S$ 留在当前二进制位，$T$ 作为进位进入下一位。这里的“进位”是放进另一个 bitset，**不是把机器字左移一位**；机器字的不同位置属于不同询问，不能互相传递进位。

具体地，初始将所有 $C_c$ 放在第 $0$ 层。第 $h$ 层的每个 bitset 都带有权值 $2^h$，反复从这一层取出三个 bitset，将它们替换成当前层的 $S$ 和下一层的 $T$。直到当前层只剩一个或两个 bitset：若剩一个，它就是所有答案的第 $h$ 位；若剩两个 $X,Y$，则当前位为 $X\oplus Y$，再将进位 $X\mathbin{\&}Y$ 放到下一层。然后继续处理下一层。每次替换都保持各个询问的加权总和不变，因此最终得到的二进制数就是各询问的颜色数。

这一步没有隐藏的 $n\log n$ 次 bitset 运算。将三个 bitset 换成两个时，所有层的 bitset 总数减少 $1$；将最后两个拆成答案位和进位后，未处理的 bitset 数量也减少 $1$。最初只有 $n$ 个，因此压缩操作总共只有 $O(n)$ 次。答案不超过 $n$，最多有 $O(\log(n+1))$ 个二进制位，最后逐位还原 $k$ 个答案即可。实现时每次只取各个 $C_c$ 的一个机器字，相当于同时计算至多 $64$ 个询问，使用两个临时数组保存当前层和下一层。

# 复杂度分析

设机器字长为 $w$，代码中 $w=64$。一个含 $k$ 次询问的块使用 $L=\lceil k/w\rceil$ 个机器字表示一个 bitset。

- 可达性 DP、颜色合并及数组初始化共需 $O((n+m)L)$。
- 每次询问枚举至多 $B$ 个修改点，共需 $O(kB)$。
- 并行求和需 $O(nL)$，还原答案需 $O(k\log(n+1))$。

没有询问的块直接执行修改，不建立 bitset。计入读入和拓扑排序，总时间复杂度为

$$
O\left(n+m+q+\left\lceil\frac qB\right\rceil(n+m)\left\lceil\frac Bw\right\rceil+qB+q\log(n+1)\right).
$$

若 $B\le q$，其中所有块扫描图的部分可写成 $O((n+m)q/w+(n+m)q/B)$。这也解释了为什么块长不能无限减小：即使 bitset 只有一位，每个非空询问块仍然要扫描整张图。代码取 $B=1024$，不需要预处理全点对可达性，也没有额外的 $n^2$ 位矩阵。

空间复杂度为 $O(n+m+q+n\lceil B/w\rceil)$ 个机器字，其中包含保存全部操作的空间。两组主要 bitset 在 $n=1.5\times10^5$、$B=1024$ 时合计占用 $38.4$ MB，此外还有图、操作和临时数组。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ull = unsigned long long;
struct Op { int t, x, y; };

// 每个机器字同时计算至多 64 个询问的颜色数。
vector<int> count_colors(const vector<ull>& C, int n, int L, int k) {
    vector<int> ans(k);
    vector<ull> cur, nxt;
    cur.reserve(n);
    nxt.reserve(n);
    for (int p = 0; p < L; ++p) {
        cur.clear();
        for (int c = 0; c < n; ++c) cur.push_back(C[(size_t)c * L + p]);
        int h = 0;
        while (!cur.empty()) {
            nxt.clear();
            // 当前层每个数的权值都是 2^h，进位放到下一层。
            while (cur.size() >= 3) {
                ull x = cur.back(); cur.pop_back();
                ull y = cur.back(); cur.pop_back();
                ull z = cur.back(); cur.pop_back();
                cur.push_back(x ^ y ^ z);
                nxt.push_back((x & y) | ((x ^ y) & z));
            }
            ull s = cur[0];
            if (cur.size() == 2) {
                nxt.push_back(s & cur[1]);
                s ^= cur[1];
            }
            for (int b = 0; b < 64 && p * 64 + b < k; ++b)
                if ((s >> b) & 1ULL) ans[p * 64 + b] += 1 << h;
            cur.swap(nxt);
            ++h;
        }
    }
    return ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n, m;
    cin >> n >> m;
    vector<int> a(n), deg(n);
    for (int& x : a) { cin >> x; --x; }
    vector<vector<int>> g(n);
    for (int i = 0, u, v; i < m; ++i) {
        cin >> u >> v;
        --u; --v;
        g[u].push_back(v);
        ++deg[v];
    }
    vector<int> topo;
    for (int i = 0; i < n; ++i) if (!deg[i]) topo.push_back(i);
    for (int i = 0; i < n; ++i)
        for (int v : g[topo[i]]) if (!--deg[v]) topo.push_back(v);
    int q;
    cin >> q;
    vector<Op> op(q);
    for (auto& o : op) {
        cin >> o.t >> o.x;
        --o.x;
        o.y = 0;
        if (o.t == 1) { cin >> o.y; --o.y; }
    }
    const int B = 1024; // 操作块长；取 64 的倍数。
    vector<char> modified(n);
    for (int l = 0; l < q; l += B) {
        int r = min(q, l + B), k = 0;
        vector<int> D;
        for (int i = l; i < r; ++i) {
            if (op[i].t == 2) ++k;
            else if (!modified[op[i].x]) {
                modified[op[i].x] = true;
                D.push_back(op[i].x);
            }
        }
        if (!k) {
            for (int i = l; i < r; ++i) a[op[i].x] = op[i].y;
            for (int v : D) modified[v] = false;
            continue;
        }
        int L = (k + 63) / 64;
        vector<ull> R((size_t)n * L), C((size_t)n * L);
        int j = 0;
        for (int i = l; i < r; ++i) if (op[i].t == 2) {
            R[(size_t)op[i].x * L + j / 64] |= 1ULL << (j % 64);
            ++j;
        }
        for (int u : topo) {
            const ull* src = R.data() + (size_t)u * L;
            for (int v : g[u]) {
                ull* dst = R.data() + (size_t)v * L;
                for (int p = 0; p < L; ++p) dst[p] |= src[p];
            }
        }
        for (int v = 0; v < n; ++v) if (!modified[v]) {
            ull* dst = C.data() + (size_t)a[v] * L;
            const ull* src = R.data() + (size_t)v * L;
            for (int p = 0; p < L; ++p) dst[p] |= src[p];
        }
        j = 0;
        for (int i = l; i < r; ++i) {
            if (op[i].t == 1) a[op[i].x] = op[i].y;
            else {
                int p = j / 64;
                ull bit = 1ULL << (j % 64);
                for (int v : D)
                    if (R[(size_t)v * L + p] & bit)
                        C[(size_t)a[v] * L + p] |= bit;
                ++j;
            }
        }
        auto ans = count_colors(C, n, L, k);
        for (int x : ans) cout << x << '\n';
        for (int v : D) modified[v] = false;
    }
}
```
