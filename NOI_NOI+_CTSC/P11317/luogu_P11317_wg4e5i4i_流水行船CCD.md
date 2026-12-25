给一个瓶颈在于排序的单 $\log$ 做法。目前最优解啊。

首先钦定一个度数 $>1$ 的点作为初始根，显然当前根的答案就是选中以当前根长剖后前 $k$ 长的链，求出这些链，记作关键链。

考虑换根，从 $u \to v$，分讨情况：

- 如果 $v$ 的子树中一条关键链都没有，那么 $v$ 的最优解一定就是 $u$ 的最优解额外并上 $(u,v)$ 这条边。

- 考虑 $v$ 的子树中不包含全部的关键链的情况：

  - 考虑 $v$ 的子树中有 $>1$ 条关键链，如图，此时 $v$ 子树中一定存在橙色的关键链，由于选中的是前 $k$ 大的，也就意味着橙色链长度大于根为 $u$ 时未选中的所有候选链的长度，由于 $v$ 子树不包含全部的关键链，换根后所有候选链的长度均不会增加，橙色链长度也不会减少，所以 $v$ 子树最优解就是 $u$ 的最优解，无需调整。

  - ![](https://cdn.luogu.com.cn/upload/image_hosting/kjthm0lq.png)
 
  - 考虑 $v$ 的子树恰有 $1$ 条关键链的情况，此时由于 $v$ 子树中只有红色链，红色链长度可能减少，因此需要维护一下在 $v$ 子树外能选择的最长的候选链（在 $v$ 子树中选择新的链一定不优于选择老的方案），在代码中记作 `farland`，如果换根后去除红色链选择候选链更优就选择候选链，注意此时你不需要更新 `farland` 了，因为切换链以后 $v$ 子树不存在任何一条关键链，因此就是上述的第一种情况，不需要候选链。
 
- 考虑 $v$ 的子树包含全部的关键链的情况：

  - 此时的问题是换根后最长候选链的长度会增加，此时需要记录候选链，但是这次更换候选链以后子树可能还需要进一步使用新的候选链，这无法快速维护。但是你又注意到，由于更换候选链以后 $v$ 的子树就不可能包含全部关键链了（候选链一定是父亲方向的），而包含全部关键链的子树又在一条祖先链上，所以这样的替换全局只会出现一次，直接以 $v$ 为根重构一次，继续应用上述算法就行了。
 
由于考场的我比较唐，没有用长剖求解单根的答案而是用的重剖线段树每次贪心的选择能选的最长链，所以瓶颈在于重剖线段树，显然是可以优化成仅有排序的。

即便如此还是最优解，可能是十分跑不满的原因吧。

```cpp
#include<bits/stdc++.h>
using ll = long long; using ull = unsigned long long; using uint = unsigned int;
#define ld std::cin
#define jyt std::cout
#define cmd std::cerr
#define REQ(i, l, r) for (int i = l; i <  r; ++i)
#define REP(i, l, r) for (int i = l; i <= r; ++i)
#define PER(i, l, r) for (int i = l; i >= r; --i) 
const int MAXL = 1 << 20; char buf[MAXL], *buf1 = buf, *buf2 = buf;
#define gc() (buf1 == buf2 && (buf2 = (buf1 = buf) + fread(buf, 1, MAXL, stdin), buf1 == buf2) ? EOF : *buf1++)
inline ll ldr() {
    ll x = 0; bool f = 0; char ch = gc();
    while (ch < '0' || '9' < ch) f = (ch == '-'), ch = gc();
    while ('0' <= ch && ch <= '9') x = x * 10 + (ll)(ch - '0'), ch = gc();
    return (f ? -x : +x);
}
inline int ldc() { char ch = gc(); while (ch != '(' && ch != ')') ch = gc(); return ch == '(' ? +1 : -1; }
#define mset(a, v, n) memset((a), (v), sizeof((a)[0]) * (n))
#define mcpy(a, b, n) memcpy((a), (b), sizeof((a)[0]) * (n))
#define eb emplace_back
const int N = 2e5 + 3; const ll inf = 1e18 + 7;
int n, K, Rt; std::vector<std::pair<int, int> > G[N];
int fa[N], sz[N], son[N], dep[N]; ll dis[N], Ans[N];
inline void wk1(int x, int p) {
    fa[x] = p, sz[x] = 1, son[x] = 0, dep[x] = dep[p] + 1;
    for (auto [v, w] : G[x]) if (v ^ p)
        dis[v] = dis[x] + w, wk1(v, x), sz[x] += sz[v], son[x] = (sz[son[x]] < sz[v] ? v : son[x]);
}
int dfn[N], top[N], dc = 0, pk[N], lxl[N];
inline void wk2(int x, int b) {
    if (dfn[x] = ++dc, lxl[dc] = x, top[x] = b, son[x]) wk2(son[x], b);
    for (auto [v, w] : G[x]) if (v ^ fa[x] && v ^ son[x]) 
        pk[v] = x, wk2(v, v);
}
struct info { 
    ll v; int i;
    inline info apx(ll c) const { return (info) {v + c, i}; }
    inline bool operator < (const info &p) const { return v < p.v; }
} mx[N << 2]; ll tg[N << 2]; int W;
inline void up(int x) { mx[x] = std::max(mx[x << 1], mx[x << 1 | 1]).apx(tg[x]); }
inline void px(int x, ll c) { mx[x].v += c, tg[x] += c; }
inline void blt() { 
    for (W = 1; W <= n + 1; W <<= 1); 
    REP(x, 1, (W << 1)) mx[x] = (info) {0, 0}, tg[x] = 0;
    REQ(i, 0, W) mx[i | W] = (info) {dis[lxl[i]], lxl[i]}; 
    PER(x, W - 1, 1) up(x); 
}
inline void upd(int l, int r, ll c) { if (l > r) return;
    for (l = (l - 1) | W, r = (r + 1) | W; l ^ r ^ 1; up(l >>= 1), up(r >>= 1))
        { if (!(l & 1)) px(l ^ 1, c); if (r & 1) px(r ^ 1, c); }
    while (l >>= 1) up(l);
}
inline ll qry(int x) { ll v = mx[(x |= W)].v; while (x >>= 1) v += tg[x]; return v; }
int hav[N]; ll mn[N], f[N], ff[N], farland = 0; bool HAVNO = 0, FG = 0;
inline void pw(int x) {
    f[x] = ff[x] = 0;
    for (auto [v, w] : G[x]) if (v ^ fa[x]) {
        pw(v), hav[x] += hav[v], mn[x] = std::min(mn[x], mn[v]);
        f[x] = std::max(f[x], f[v] + w), ff[x] = std::max(ff[x], ff[v]);
        if (!hav[v]) ff[x] = std::max(ff[x], f[v] + w);
    }
}
inline void get(int x) {
    for (auto [v, w] : G[x]) if (v ^ fa[x]) 
        { if (!hav[v]) farland = std::max(farland, f[v] + w); else get(v); }
}
inline void wk(int x) {
    if (HAVNO) { for (auto [v, w] : G[x]) if (v ^ fa[x]) Ans[v] = Ans[x] + w, wk(v); return; }
    ll tfarland = farland, fmx = -inf, fi = 0, fc = -inf;
    for (auto [v, w] : G[x]) if (v ^ fa[x]) {
        if (!hav[v]) {
            if (fmx < f[v] + w) fc = fmx, fmx = f[v] + w, fi = v;
            else if (fc < f[v] + w) fc = f[v] + w;
            Ans[v] = Ans[x] + w, wk(v);
        } else {
            if (fmx < ff[v]) fc = fmx, fmx = ff[v], fi = v;
            else if (fc < ff[v]) fc = ff[v];
        }
    }
    for (auto [v, w] : G[x]) if (v ^ fa[x] && hav[v]) {
        if (FG) { break; } farland = std::max(tfarland, (fi == v ? fc : fmx));
        if (1 < hav[v] && hav[v] < hav[Rt]) { Ans[v] = Ans[x], wk(v); continue; }
        if (hav[Rt] == 1 && hav[v] == 1) { farland += w; if (f[v] <= farland) Ans[v] = farland, HAVNO = 1, wk(v), HAVNO = 0; else Ans[v] = f[v], wk(v); continue; }
        if (hav[v] == 1) { if (f[v] <= farland) Ans[v] = Ans[x] - f[v] + farland, HAVNO = 1, wk(v), HAVNO = 0; else Ans[v] = Ans[x], wk(v); continue; }
        // hav[v] == hav[Rt] 全局只有一次会换 Rt
        if (mn[v] >= farland + w) { farland += w, Ans[v] = Ans[x] - w, wk(v); continue; }
        Rt = v, dc = 0, Ans[Rt] = 0;
        REP(i, 1, n) hav[i] = 0, mn[i] = inf;
        dis[Rt] = 0, wk1(Rt, 0), pk[Rt] = 0, wk2(Rt, Rt), blt();
        for (int TK = K; TK-- && mx[1].v; ) {
            int S = mx[1].i; hav[S] = 1, mn[S] = mx[1].v, Ans[Rt] += mx[1].v;
            for (int x = S, p = top[x]; x; x = fa[p], p = top[x]) {
                if (dep[x] <= dep[pk[p]]) continue;
                upd(dfn[x] - (dep[x] - dep[pk[p]]) + 1, dfn[x] + sz[x] - 1, -(dis[x] - dis[pk[p]]));
                for (int y = fa[x]; y ^ pk[p]; y = fa[y]) 
                    upd(dfn[y] + sz[son[y]] + 1, dfn[y] + sz[y] - 1, -(dis[y] - dis[pk[p]]));
                pk[p] = x;
            }
        }
        pw(Rt), farland = 0, get(x), fa[Rt] = x, wk(Rt);
        FG = 1; break;
    }
    farland = tfarland;
}
inline signed Create() { int u, v, w;
    n = ldr(), K = ldr();
    REP(i, 2, n) u = ldr(), v = ldr(), w = ldr(), G[u].eb(v, w), G[v].eb(u, w);
    REP(x, 1, n) if ((int)G[x].size() > 1) { Rt = x; break; }
    REP(i, 1, n) hav[i] = 0, mn[i] = inf;
    dis[Rt] = 0, wk1(Rt, 0), pk[Rt] = 0, wk2(Rt, Rt), blt();
    for (int TK = K; TK-- && mx[1].v; ) {
        int S = mx[1].i; hav[S] = 1, mn[S] = mx[1].v, Ans[Rt] += mx[1].v;
        for (int x = S, p = top[x]; x; x = fa[p], p = top[x]) {
            if (dep[x] <= dep[pk[p]]) continue;
            upd(dfn[x] - (dep[x] - dep[pk[p]]) + 1, dfn[x] + sz[x] - 1, -(dis[x] - dis[pk[p]]));
            for (int y = fa[x]; y ^ pk[p]; y = fa[y]) 
                upd(dfn[y] + sz[son[y]] + 1, dfn[y] + sz[y] - 1, -(dis[y] - dis[pk[p]]));
            pk[p] = x;
        }
    }
    pw(Rt), wk(Rt);
    REP(x, 1, n) jyt << Ans[x] << '\n';
    return 0;
}
inline void FlyWheel() { }
signed main() {
    double ST = clock();
#ifndef WYY
   // freopen("build.in", "r", stdin), freopen("build.out", "w", stdout);
#endif
    std::ios::sync_with_stdio(false), ld.tie(0), jyt.tie(0);
    int TEST = 1;
    while (TEST--) Create(), FlyWheel();
    double ET = clock();
    cmd << ET - ST << "ms" << '\n';
    // while(true);
    return 0;
}
```
