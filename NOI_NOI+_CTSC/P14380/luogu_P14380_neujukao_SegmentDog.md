不错的一道题，思路十分自然。模拟赛的时候脑抽写了个 $\log^2n$ 的重链启发式合并被卡了。

首先对于任意一个区间 $[l,r]$，再反复删除掉「删除掉不会影响连通块形状」的左右断点后一定能得到一个区间 $[l',r']$，其与一个连通块形状相对应，我们称这样的区间为极小的。

于是一个询问 $[L,R]$ 的答案即为其所包含的极小区间数。证明较为显然。

考虑什么时候 $[l,r]$ 是极小的，即删除左端点或右端点都会改变连通块形状。

以 $l$ 为例，如果删除 $l$ 不会影响连通块形状，那么其一定可以被两个另外的点之间的路径生成出来，也就是存在两个点位于 $l$ 的两个不同子树（以 $l$ 为根）。

那么极小区间就要满足所有 $(l,r]$ 中的点都在 $l$ 的同一棵字数内。$r$ 同理。

不难发现 $r$ 的合法性是具有单调性的。因此我们可以求出 $R_l$ 表示最大的使 $[l,r]$ 区间是极大的的 $r$，同理求出 $L_r$ 表示最小的使 $[l,r]$ 区间是极大的的 $l$。

于是一个区间 $[l,r]$ 是极小的当且仅当 $L_r\le l\le r\le R_l$。

求 $L$ 和 $R$ 如果直接用上述定义的话，可以使用重链启发式合并和树状数组做到 $\mathcal O(n\log^2 n)$，在此题 $5\times 10^5$ 的数据范围下十分危险。或者线段树合并加线段树上二分做到 $\mathcal O(n\log n)$。不过其实有更简单的做法。

以求 $R_l$ 为例。我们求出以 $l$ 为根时每个子树 $>l$ 的最小点，那么 $R_l$ 即为这些最小点的此小值减去 $1$。因为从最小值 $l+1$ 到次小值减 $1$ 一定都在包含 $l+1$ 的子树里面。

求出 $L,R$ 后，考虑如何计算每个询问的答案。可以离线下来后，套路地使用扫描线扫描 $R$，用一个线段树维护对于当前 $r$，仍然合法的 $l$（指对于 $l$ 合法，即 $r\le R_l$），以及每个 $l$ 历史上有几个合法的 $r$。区间 $[L,R]$ 的答案即为扫描到 $R$ 时 $[L,R]$ 的历史 $r$ 个数之和。

代码：

```cpp
#include <cassert>
#include <cstdint>
#include <iostream>
#include <vector>

using namespace std;

#define il inline
#define cstex constexpr
#define tmpl template
#define typn typename
#define endl '\n'
#define frer(filename) assert(freopen(filename, "r", stdin))
#define frew(filename) assert(freopen(filename, "w", stdout))

using ll = int64_t;

tmpl<int N, int M> struct graph {
    static cstex int XN = N + 10, XM = M + 10; int h[XN], e[XM], ne[XM], idx;
    il void added(int u, int v) { ++idx, e[idx] = v, ne[idx] = h[u], h[u] = idx; }
    il void add2ed(int u, int v) { added(u, v), added(v, u); }
};

cstex int N = 5e5, N2 = N << 1, XN = N + 10, XN2 = N2 + 10;
struct query { int l, id; };
int ciallo, n, m; graph<N, N << 1> g;
int dfn[XN], cdfn, siz[XN], bl[XN], br[XN];
vector<int> op[XN]; vector<query> q[XN]; ll ans[XN];

il void dfs(int u, int fat) {
    dfn[u] = ++cdfn, siz[u] = 1;
    for (int i = g.h[u]; i; i = g.ne[i]) if (g.e[i] != fat)
        dfs(g.e[i], u), siz[u] += siz[g.e[i]];
}

struct {
#define mid ((l + r) >> 1)
    struct Node { int ls, rs, v; } e[XN2]; int idx, dft;
    il void psup(int u) { e[u].v = min(e[e[u].ls].v, e[e[u].rs].v); }
    il int bld(int l = 1, int r = n) {
        int u = ++idx; if (l < r) e[u].ls = bld(l, mid), e[u].rs = bld(mid + 1, r); return u;
    }
    il void clr(int v, int u = 1, int l = 1, int r = n) {
        e[u].v = v; if (l == r) return;
        clr(v, e[u].ls, l, mid), clr(v, e[u].rs, mid + 1, r);
    }
    il void upd(int p, int v, int u = 1, int l = 1, int r = n) {
        if (l == r) return e[u].v = v, void();
        if (p <= mid) upd(p, v, e[u].ls, l, mid);
        else upd(p, v, e[u].rs, mid + 1, r);
        psup(u);
    }
    il int qry(int ql, int qr, int u = 1, int l = 1, int r = n) {
        if (ql > qr) return dft; if (ql <= l && r <= qr) return e[u].v;
        if (qr <= mid) return qry(ql, qr, e[u].ls, l, mid);
        if (ql > mid) return qry(ql, qr, e[u].rs, mid + 1, r);
        return min(qry(ql, qr, e[u].ls, l, mid), qry(ql, qr, e[u].rs, mid + 1, r));
    }
#undef mid
} seg;

struct {
#define mid ((l + r) >> 1)
    struct Node { int ls, rs, c; ll s; int tg; } e[XN2]; int idx;
    il void psup(int u) { e[u].c = e[e[u].ls].c + e[e[u].rs].c, e[u].s = e[e[u].ls].s + e[e[u].rs].s; }
    il void adtg(int u, int x) { e[u].s += ll(e[u].c) * x, e[u].tg += x; }
    il void psdn(int u) { if (e[u].tg) adtg(e[u].ls, e[u].tg), adtg(e[u].rs, e[u].tg), e[u].tg = 0; }
    il int bld(int l = 1, int r = n) {
        int u = ++idx; if (l < r) e[u].ls = bld(l, mid), e[u].rs = bld(mid + 1, r); return u;
    }
    il void updc(int p, int x, int u = 1, int l = 1, int r = n) {
        if (l == r) return e[u].c += x, void(); psdn(u);
        if (p <= mid) updc(p, x, e[u].ls, l, mid);
        if (p > mid) updc(p, x, e[u].rs, mid + 1, r);
        psup(u);
    }
    il void updv(int ql, int qr, int u = 1, int l = 1, int r = n) {
        if (ql <= l && r <= qr) return adtg(u, 1); psdn(u);
        if (ql <= mid) updv(ql, qr, e[u].ls, l, mid);
        if (qr > mid) updv(ql, qr, e[u].rs, mid + 1, r);
        psup(u);
    }
    il ll qry(int ql, int qr, int u = 1, int l = 1, int r = n) {
        if (ql <= l && r <= qr) return e[u].s; psdn(u);
        if (qr <= mid) return qry(ql, qr, e[u].ls, l, mid);
        if (ql > mid) return qry(ql, qr, e[u].rs, mid + 1, r);
        return qry(ql, qr, e[u].ls, l, mid) + qry(ql, qr, e[u].rs, mid + 1, r);
    }
#undef mid
} sebk;

int main() {
    ios::sync_with_stdio(false), cin.tie(nullptr);
    cin >> n >> m;
    for (int i = 1, u, v; i < n; i++) cin >> u >> v, g.add2ed(u, v);
    dfs(1, 0), seg.bld(), seg.clr(0), seg.dft = 0;
    for (int i = 1; i <= n; i++) {
        int d1 = max(-seg.qry(1, dfn[i] - 1), -seg.qry(dfn[i] + siz[i], n)), d2 = 0;
        for (int j = g.h[i]; j; j = g.ne[j]) if (dfn[g.e[j]] > dfn[i]) {
            int t = -seg.qry(dfn[g.e[j]], dfn[g.e[j]] + siz[g.e[j]] - 1);
            if (t > d1) d2 = d1, d1 = t; else if (t > d2) d2 = t;
        } bl[i] = d2 + 1;
        seg.upd(dfn[i], -i);
    }
    seg.clr(n + 1), seg.dft = n + 1;
    for (int i = n; i >= 1; i--) {
        int d1 = min(seg.qry(1, dfn[i] - 1), seg.qry(dfn[i] + siz[i], n)), d2 = n + 1;
        for (int j = g.h[i]; j; j = g.ne[j]) if (dfn[g.e[j]] > dfn[i]) {
            int t = seg.qry(dfn[g.e[j]], dfn[g.e[j]] + siz[g.e[j]] - 1);
            if (t < d1) d2 = d1, d1 = t; else if (t < d2) d2 = t;
        } br[i] = d2 - 1;
        seg.upd(dfn[i], i);
    }
    for (int i = 1, l, r; i <= m; i++) cin >> l >> r, q[r].push_back(query { l, i });
    for (int i = 1; i <= n; i++) op[br[i]].push_back(i);
    sebk.bld();
    for (int i = 1; i <= n; i++) {
        sebk.updc(i, 1), sebk.updv(bl[i], i);
        for (query j : q[i]) ans[j.id] = sebk.qry(j.l, i);
        for (int l : op[i]) sebk.updc(l, -1);
    }
    for (int i = 1; i <= m; i++) cout << ans[i] << endl;
    return 0;
}
```
