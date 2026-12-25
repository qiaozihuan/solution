介绍一个自然的思路。

首先注意到一个环上的边都不能确定方向，因为无论是顺时针定向 $\circlearrowright$ 还是逆时针定向 $\circlearrowleft$ 都不影响连通性。

无向图中若干环交织在一起构成的结构即为边双，因此把原图所有边双缩点后剩下那些树边才是可能填 `LR` 的边。

> Q：为何边双中每条边都不能确定方向？
>
> A：先把边双定向成强连通分量（任取一棵 dfs 树，将树边都从父到子定向，非树边都从后代到祖先定向，容易证明正确性），再把所有边反向后仍然强连通（强连通图的反图仍然强连通，证明考虑原来 $u\to v$ 的路径现在给 $v\to u$ 用）。

现在考虑树上怎么做。一条路径 $s\to t$ 需要被定向，拆分成 $s\to\operatorname{lca}(s,t)\to t$ 两端。$s$ 向上走到 LCA 的过程表示这条路径定向为子向父，LCA 走下去定向为父到子。用 0/1 分别表示两种方向，树剖搞一下就好了。

时间复杂度 $\mathcal O(n\log^2n)$。虽然不太优，但是稍加更改就可以过 [CF555E](/problem/CF555E)（多写一个查询区间和就好了），这是 [CF555E 的 AC 记录](https://codeforces.com/contest/555/submission/295332550)。

本题代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long
#define ul unsigned ll
#define LL __int128_t
#define db double
#define DB long db
#define pii pair<int, int>
#define fi first
#define se second
#define mkpr make_pair
#define vi vector<int>
#define vii vector<pii>
#define eb emplace_back
#define all(c) (c).begin(), (c).end()
#define bit(x) (1 << (x))
#define bin(s, x) ((s) >> (x) & 1)
#define mem(a, x) memset(a, x, sizeof(a))
#define req(i, l, r) for (int i(l), i##End(r); i < i##End; i = -~i)
#define qer(i, r, l) for (int i(r), i##End(l); i > i##End; i = ~-i)
#define rep(i, l, r) for (int i(l), i##End(r); i <= i##End; i = -~i)
#define per(i, r, l) for (int i(r), i##End(l); i >= i##End; i = ~-i)

#ifdef JYR
#define errs(x) fputs(x, stderr)
#define errm(x, ...) fprintf(stderr, x, ##__VA_ARGS__)
#else
#define errs(x) 0
#define errm(x, ...) 0
#endif

template<typename T, typename U> void chkmx(T &_a, U _b) { if (_a < _b) _a = _b; }
template<typename T, typename U> void chkmn(T &_a, U _b) { if (_a > _b) _a = _b; }

bool Mbe;

// #define MC

#define N 200005
#define mod 998244353
#define inf 0x3f3f3f3f
#define INF 0x3f3f3f3f3f3f3f3f

int n, m, q;
vii G[N], H[N];
pii e[N];
int dfn[N], low[N], tot;
int stk[N], top;
int bl[N], tt;
int fa[N], de[N], sz[N], sn[N];
int tp[N], df[N], nf[N], te[N];
int ans[N];

pii add(pii a, pii b) { return mkpr(a.fi + b.fi, a.se + b.se); }

struct SegTree {
    #define lc (i << 1)
    #define rc (lc | 1)

    pii su[N << 2]; // 0: v <- u dn | 1: v -> u up
    int tg[N << 2];

    void psu(int i) { su[i] = add(su[lc], su[rc]); }

    void chg(int i, int k, int l, int r) {
        if (!k) su[i] = mkpr(r - l + 1, 0);
        else su[i] = mkpr(0, r - l + 1);
        tg[i] = k;
    }

    void psd(int i, int l, int d, int r) {
        if (int &k = tg[i]; k != -1) {
            chg(lc, k, l, d);
            chg(rc, k, d + 1, r);
            k = -1;
        }
    }

    void bld(int i = 1, int l = 1, int r = tt) {
        su[i] = mkpr(0, 0), tg[i] = -1;
        if (l == r) return;
        int d = (l + r) >> 1;
        bld(lc, l, d), bld(rc, d + 1, r);
    }

    void mdf(int L, int R, int k, int i = 1, int l = 1, int r = tt) {
        if (L <= l && r <= R) return chg(i, k, l, r);
        int d = (l + r) >> 1; psd(i, l, d, r);
        if (L <= d) mdf(L, R, k, lc, l, d);
        if (d < R) mdf(L, R, k, rc, d + 1, r);
        return psu(i);
    }

    void slv(int i = 1, int l = 1, int r = tt) {
        if (l == r) {
            assert(!su[i].fi || !su[i].se);
            ans[te[nf[l]]] = (su[i].fi ? 0 : (su[i].se ? 1 : -1));
            return;
        }
        int d = (l + r) >> 1; psd(i, l, d, r);
        slv(lc, l, d), slv(rc, d + 1, r);
    }
} T;

void tarjan(int u, int fe) {
    dfn[u] = low[u] = ++tot, stk[++top] = u;
    for (auto [v, i] : G[u]) {
        if (!dfn[v]) tarjan(v, i), chkmn(low[u], low[v]);
        else if (i != fe) chkmn(low[u], dfn[v]);
    }
    if (dfn[u] == low[u]) {
        int v; tt++;
        do {
            v = stk[top--];
            bl[v] = tt;
        } while (v != u);
    }
}

void dfs1(int u, int ft) {
    de[u] = de[fa[u] = ft] + (sz[u] = 1);
    for (auto [v, i] : H[u]) if (v != ft) {
        dfs1(v, u), te[v] = i, sz[u] += sz[v];
        if (sz[sn[u]] < sz[v]) sn[u] = v;
    }
}

void dfs2(int u, int ft) {
    tp[u] = ft, nf[df[u] = ++tot] = u;
    if (!sn[u]) return;
    dfs2(sn[u], ft);
    for (auto [v, i] : H[u]) if (v != fa[u] && v != sn[u]) dfs2(v, v);
}

void mslv() {
    scanf("%d%d", &n, &m);
    rep(i, 1, m) {
        int u, v;
        scanf("%d%d", &u, &v);
        e[i] = mkpr(u, v);
        G[u].eb(v, i), G[v].eb(u, i);
    }
    rep(i, 1, n) if (!dfn[i]) tarjan(i, 0);
    rep(u, 1, n) for (auto [v, i] : G[u])
        if (bl[u] != bl[v]) H[bl[u]].eb(bl[v], i);
    tot = 0;
    rep(i, 1, tt) if (!sz[i]) dfs1(i, 0), dfs2(i, i);
    T.bld();
    scanf("%d", &q);
    while (q--) {
        int u, v, U, V, w;
        scanf("%d%d", &u, &v);
        U = u = bl[u], V = v = bl[v];
        while (tp[u] != tp[v]) {
            if (de[tp[u]] < de[tp[v]]) swap(u, v);
            u = fa[tp[u]];
        }
        w = (de[u] < de[v] ? u : v);
        u = U, v = V;
        while (tp[u] != tp[w]) T.mdf(df[tp[u]], df[u], 1), u = fa[tp[u]];
        if (u != w) T.mdf(df[w] + 1, df[u], 1);
        while (tp[v] != tp[w]) T.mdf(df[tp[v]], df[v], 0), v = fa[tp[v]];
        if (v != w) T.mdf(df[w] + 1, df[v], 0);
    }
    mem(ans, -1), T.slv();
    rep(i, 1, m) {
        if (ans[i] == -1) putchar('B');
        else putchar((de[bl[e[i].fi]] < de[bl[e[i].se]]) ^ ans[i] ? 'R' : 'L');
    }
    puts("");
}

void sprw() {}

void mprw() {}

bool Med;

int main() {
    #ifdef JYR
    freopen("Test.in", "r", stdin);
    freopen("Test.out", "w", stdout);
    #endif
    mprw();
    #ifdef MC
    int _; scanf("%d", &_);
    while (_--) sprw(), mslv();
    #else
    mslv();
    #endif
    errm("%.3lfMB %.0lfms\n", abs(&Med - &Mbe) / 1048576., clock() * 1000. / CLOCKS_PER_SEC);
    return 0;
}
```
