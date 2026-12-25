析合树解法，缺点是代码确实有点长，优点是基于析合树看这个问题就变得非常显然了。

析合树是一种方便处理**连续段**$^1$相关问题的数据结构，我们简单介绍一下流程：

对于给定的序列，连续段的数量是 $O(n^2)$ 的，显然不可能用 $O(n^2)$ 的连续段来构造析合树，于是引入**本原连续段**$^2$，容易发现，如果两个连续段之间没有包含关系，那么他们一定各自独立，且**任意一个连续段都可以被一个或多个本原连续段组成**，由于原序列是 $1 \sim n$ 的一个排列，故原序列也是一个本原连续段，而且是所有本原连续段中最大的那个。

于是以原序列为根节点，其他本原连续段为其他结点，包含关系作为边，建得一棵析合树，注意现在的结点不再是一个数而是一个区间，单个数 $x$ 可以看成形如 $[x,x]$ 的区间。

- 合点：将一个结点的儿子结点按值域离散化后组成的排列有序，则这个结点为合点。

- 析点：不满足合点性质的点。

使用增量法建树，时间复杂度 $O(n \log n)$。

考虑用一个栈维护前 $i-1$ 个结点（注意栈中的结点数目不一定为 $i-1$），对于第 $i$ 个结点：

1. 尝试与栈顶结点连边，如果可以连边则结束，将栈顶结点当作第 $i$ 个结点考量。
2. 尝试与栈顶结点合并，如果可以合并则结束，将合并后的结点当作第 $i$ 个结点考量。

连边很简单，考虑合并操作：

首先考虑另一个问题：我如何知道一个子段是连续段？

通过连续段的定义，我们很容易推出判定条件：区间极差与区间长度的差为 $-1$。

不难想到使用 ST表 维护这个区间极差，时间复杂度 $O(n\log n)-O(1)$。

显然这样维护静态区间是很好处理的，但是增量的过程中，区间是在不断变化的，这样单纯寻找这样一个条件就不现实了。

对它进行一个移项，令 $q_k$ 为区间 $[k,i]$ 中极差与区间长度的差再减一，这样我们的条件就变成了 $q_k=0$。

令 $pos$ 为满足这个条件且包含当前结点所表示区间的左端点最大值，发现这个形式很像单调栈，于是增量的过程使用单调栈来维护。要获取这个 $pos$，只需要知道 $q$ 中满足 $q_i=0$ 的 $i$ 的最大值即可。查询 $q_i=0$ 可以变为查找 $q_i$ 的最小值，$pos$ 即为这个最小值所在的位置。

当下次增量操作开始，所有存储的区间长度均会增加一，所以我们对 $q$ 全体减一来维护，既要查询最小值，又要区间减，于是考虑使用线段树来维护 $q$。

最后具体到这个题目来说，我们找到给定 $l_i,r_i$ 所对应结点的 $\rm LCA$。如果此结点为合点，答案为 $l_i,r_i$ 对应形成的儿子区间；如果此节点为析点，答案即为它所对应的区间。

$Code:$
```cpp
#include <bits/stdc++.h>
int n, m, tx, ty, a[100001];
int min[400001], lazy[400001];
struct SegmentTree {
    inline int ls(int &x) {return x << 1;}
    inline int rs(int &x) {return x << 1 | 1;}
    void maintain(int x, int val) {min[x] += val, lazy[x] += val;}
    void pushup(int x) {min[x] = std::min(min[ls(x)], min[rs(x)]);}
    void pushdown(int x) {maintain(ls(x), lazy[x]), maintain(rs(x), lazy[x]), lazy[x] = 0;}
    void modify(int x, int l, int r, int ql, int qr, int val) {
        if (l > ql || r < qr)return;
        if (l >= ql && r <= qr) {return maintain(x, val);}
        pushdown(x); int mid = l + r >> 1;
        if (qr <= mid)modify(ls(x), l, mid, ql, qr, val);
        else if (ql > mid)modify(rs(x), mid + 1, r, ql, qr, val);
        else modify(ls(x), l, mid, ql, mid, val), modify(rs(x), mid + 1, r, mid + 1, qr, val);
        pushup(x);
    }
    void modify(int x, int y, int val) {modify(1, 1, n, x, y, val);}
    int query_pos(int x, int l, int r) {
        if (l == r)return l;
        pushdown(x); int mid = l + r >> 1;
        if (!min[ls(x)])return query_pos(ls(x), l, mid);
        else return query_pos(rs(x), mid + 1, r);
    }
} seg;
struct STRMQ {
    int max[100001][21], min[100001][21];
    void init() {
        for (int i = 1; i <= n; i++)max[i][0] = min[i][0] = a[i];
        for (int j = 1; j <= 20; j++)for (int i = 1; i <= n - (1 << j) + 1; i++)max[i][j] = std::max(max[i][j - 1], max[i + (1 << (j - 1))][j - 1]), min[i][j] = std::min(min[i][j - 1], min[i + (1 << (j - 1))][j - 1]);
    }
    int query_range(int l, int r) {
        int k = std::__lg(r - l + 1);
        return std::max(max[l][k], max[r - (1 << k) + 1][k]) - std::min(min[l][k], min[r - (1 << k) + 1][k]);
    }
} ST;
struct LCA {
    std::vector<int> g[200001];
    int dep[200001], fa[200001][21];
    void dfs(int u) {
        for (int i = 1; (1 << i) <= dep[u]; i++)fa[u][i] = fa[fa[u][i - 1]][i - 1];
        for (auto v : g[u])dep[v] = dep[u] + 1, fa[v][0] = u, dfs(v);
    }
    int calc(int u, int d) {
        for (int i = 0; i <= 20 && d; i++)if ((1 << i)&d)d ^= (1 << i), u = fa[u][i];
        return u;
    }
    int lca(int u, int v) {
        if (dep[u] < dep[v])std::swap(u, v);
        u = calc(u, dep[u] - dep[v]);
        if (u == v)return u;
        for (int i = 20; ~i; i--)if (fa[u][i] != fa[v][i])u = fa[u][i], v = fa[v][i];
        return fa[u][0];
    }
} lca;
int l[200001], r[200001], q[200001], id[200001], st[100001], st1[100001], st2[100001], tp, tp1, tp2, c, pos, cur, root;
std::bitset<200001> type;
struct DividingAndConquer {
    inline bool valid(int l, int r) {return (ST.query_range(l, r) == (r - l));}
    void build() {
        for (int i = 1; i <= n; i++) {
            for (; tp1 && a[i] <= a[st1[tp1]]; tp1--)seg.modify(st1[tp1 - 1] + 1, st1[tp1], a[st1[tp1]]);
            for (; tp2 && a[i] >= a[st2[tp2]]; tp2--)seg.modify(st2[tp2 - 1] + 1, st2[tp2], -a[st2[tp2]]);
            seg.modify(st1[tp1] + 1, i, -a[i]), seg.modify(st2[tp2] + 1, i, a[i]), st1[++tp1] = st2[++tp2] = i;
            id[i] = ++c, l[c] = r[c] = i, pos = seg.query_pos(1, 1, n), cur = c;
            while (tp && l[st[tp]] >= pos) {
                if (type[st[tp]] && valid(q[st[tp]], i))r[st[tp]] = i, q[st[tp]] = l[cur], lca.g[st[tp]].push_back(cur), cur = st[tp--];
                else if (valid(l[st[tp]], i))type[++c] = true, l[c] = l[st[tp]], r[c] = i, q[c] = l[cur], lca.g[c].push_back(st[tp--]), lca.g[c].push_back(cur), cur = c;
                else {
                    lca.g[++c].push_back(cur);
                    do lca.g[c].push_back(st[tp--]); while (tp && !valid(l[st[tp]], i));
                    l[c] = l[st[tp]], r[c] = i, lca.g[c].push_back(st[tp--]), cur = c;
                }
            }
            st[++tp] = cur, seg.modify(1, i, -1);
        }
        root = st[1];
    }
    std::pair<int, int> query(int ql, int qr) {
        int x = id[ql], y = id[qr], L = lca.lca(x, y);
        if (type[L])ql = l[lca.calc(x, lca.dep[x] - lca.dep[L] - 1)], qr = r[lca.calc(y, lca.dep[y] - lca.dep[L] - 1)];
        else ql = l[L], qr = r[L];
        return std::make_pair(ql, qr);
    }
} dividing;
signed main() {
    std::ios::sync_with_stdio(false), std::cin.tie(nullptr), std::cout.tie(nullptr);
    std::cin >> n;
    for (int i = 1; i <= n; i++)std::cin >> a[i];
    ST.init(), dividing.build(), lca.dfs(root);
    for (std::cin >> m; m; m--) {
        std::cin >> tx >> ty;
        auto [ansl, ansr] = dividing.query(tx, ty);
        std::cout << ansl << " " << ansr << "\n";
    }
    return 0;
}
```
连续段$^1$：值域连续的区间，即 $[l,r]$ 满足 $\nexists x,y \in [l,r],k \notin [l,r],a_x<a_k<a_y$。

本原连续段$^2$：对于一个连续段，如果在原序列中所有的连续段中，不存在其他的连续段和它相交且并不属于它，那么认为这个连续段是本原连续段。
