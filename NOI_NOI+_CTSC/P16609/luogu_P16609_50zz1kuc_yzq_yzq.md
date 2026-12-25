发现求的就是求出重构树后的 $\sum_{l\le i < j \le r} a_{\text{lca}(i,j)}$，离线就是 rpdq 那个题，但这题强制在线。

考虑分块，对于整块先求出 $s_{i,j}$ 为第 $i$ 个块对 $j$ 的答案，然后做前缀和，求出后整块的贡献就直接算完了。求 $s$ 是简单的，把问题变成 $B$ 次路径加，$n$ 次路径求和，因为是先修改后查，树上差分即可，预处理复杂度是 $O(\frac {n^2} B)$ 的。

散块跟散块的贡献可以直接建出虚树，然后 $\text{lca}(i,j)$ 一定是虚树上的点，直接在虚树上简单统计即可。通过提前预处理 dfn 升序用栈建树，这个部分是 $O(B)$ 的。

最后 $B$ 取 $\sqrt n$ 即可，复杂度 $O((n+m)\sqrt n)$。

简单卡了一下，最大点 1.1s，完全不卡常。

```cpp
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = (x); i <= (y); ++i)
#define drep(i, x, y) for (int i = (x); i >= (y); --i)
#define pb push_back
#define pii pair<int, int>
#define fi first
#define se second
#define ALL(A) (A).begin(), (A).end()
#define fastio ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
using namespace std;
using i64 = long long; using i128 = __int128; using u64 = unsigned long long; using u32 = unsigned int;
using vii = vector<int>;
const int N = 1e5 + 5, M = 512;
// Road2
int n, m, a[N], idx, b[N];
vector<int> G[N];
namespace FST_LCA {
    #define lg(x) (__builtin_clz(x) ^ 31)
    int st[N << 1][19], dep[N], m, bg[N];
    inline void dfs(int u, int f) {
        st[++m][0] = u, bg[u] = m, b[u] = a[u] - a[f], dep[u] = dep[f] + 1;
        for(int v : G[u]) if(v ^ f) dfs(v, u), st[++m][0] = u;
    }
    inline int Min(int x, int y) { return dep[x] < dep[y] ? x : y; }
    inline void init() {
        dfs(idx, 0);
        for(int j = 1; (1 << j) <= m; ++j)
            rep(i, 1, m - (1 << j) + 1) st[i][j] = Min(st[i][j - 1], st[i + (1 << j - 1)][j - 1]);
    }
    inline int lca(int x, int y) {
        x = bg[x], y = bg[y];
        if(x > y) swap(x, y);
        int k = lg(y - x + 1);
        return Min(st[x][k], st[y - (1 << k) + 1][k]);
    }
    #undef lg
}
using FST_LCA::lca;
inline void prework() {
    int fa[N << 1]; rep(i, 1, n * 2) fa[i] = i; idx = n;
    function<int(int)> F = [&](int x) { return fa[x] == x ? x : (fa[x] = F(fa[x])); };
    vector<array<int, 3> > E(m);
    for(auto &e : E) drep(i, 2, 0) cin >> e[i];
    sort(ALL(E));
    for(auto &e : E) {
        int x = F(e[1]), y = F(e[2]);
        if(x == y) continue;
        fa[x] = fa[y] = ++idx;
        G[idx].pb(x), G[idx].pb(y), a[idx] = e[0];
    }
}
int sq, pos[N], bl[M], br[M];
int dep[N], dfn[N], fa[N], dcnt, arr[N], pf[N], w[N];
inline void dfs1(int u, int f) {
    fa[u] = f, pf[++dcnt] = f;
    dfn[u] = dcnt, arr[dcnt] = u, w[dcnt] = b[u];
    for(int v : G[u]) dfs1(v, u);
}
i64 s[M][50050], slf[M];
int tp, st[M << 1], p[N];
inline bool cmp(int x, int y) { return dfn[x] < dfn[y]; }
vector<int> g[N];
bool vis[N];
i64 res = 0;
inline int sol(int u, int f) {
    int x = vis[u];
    for(int v : g[u]) {
        if(v == f) continue;
        int y = sol(v, u);
        res += (i64)x * y * a[u], x += y;
    }
    g[u].clear();
    return x;
}
inline i64 calc(int n, int *a) {
    if(!n) return 0;
    static int st[M << 1], tp; 
    st[tp = 1] = idx;
    rep(i, 1, n) vis[a[i]] = 1;
    // cerr << "build : \n";
    // rep(i, 1, n) cerr << a[i] << ' '; cerr << '\n';
    const auto lk = [&](int x, int y) { g[x].pb(y), g[y].pb(x); };
    for(int i = 1, l; i <= n; ++i) {
        if(a[i] != idx) {
            l = lca(st[tp], a[i]);
            if(l ^ st[tp]) {
                while(dfn[l] < dfn[st[tp - 1]]) lk(st[tp - 1], st[tp]), --tp;
                if(dfn[l] > dfn[st[tp - 1]]) lk(l, st[tp]), st[tp] = l;
                else lk(l, st[tp--]);
            }
            st[++tp] = a[i];
        }
    }
    rep(i, 1, tp - 1) lk(st[i], st[i + 1]);
    // rep(i, 1, idx) for(int j : g[i]) if(i < j) cerr << "e : " << i << " -> " << j << '\n';
    res = 0, sol(idx, 0);
    rep(i, 1, n) vis[a[i]] = 0;
    return res;
}
i64 c[N];
inline void ps(int L, int R) {
    int b = pos[L], x;
    rep(i, bl[b], br[b]) {
        x = p[i];
        if(x >= L && x <= R) st[++tp] = x;
    }
}
inline i64 qry(int l, int r) {
    if(pos[l] == pos[r]) {
        tp = 0, ps(l, r);
        return calc(tp, st);
    }
    tp = 0;
    int x = br[pos[l]], y = bl[pos[r]], p;
    ps(l, x), p = tp, ps(y, r);
  //  sort(st + 1, st + tp + 1, cmp);
    inplace_merge(st + 1, st + p + 1, st + tp + 1, cmp);
    i64 res = calc(tp, st);
    if(pos[l] < pos[r] - 1) res -= slf[pos[r] - 1] - slf[pos[l]];
    rep(i, pos[l] + 1, pos[r] - 1) res += s[i][r] - s[i][y - 1] - s[i][l - 1];
    return res;
}
int main() {
    fastio; cin >> n >> m;
    prework();
    FST_LCA::init();
    dfs1(idx, 0);
    sq = 200; rep(i, 1, n) pos[i] = (i - 1) / sq + 1, p[i] = i;
    rep(i, 1, pos[n]) bl[i] = (i - 1) * sq + 1, br[i] = min(n, i * sq);
    rep(i, 1, pos[n]) {
        memset(c, 0, sizeof c);
        sort(p + bl[i], p + br[i] + 1, cmp);
        rep(j, bl[i], br[i]) c[j]++;
        drep(j, idx, 1) c[pf[j]] += c[arr[j]], c[arr[j]] *= w[j];
        rep(j, 2, idx) c[arr[j]] += c[pf[j]];
        rep(j, 1, n) s[i][j] = s[i][j - 1] + c[j];
        slf[i] = (s[i][br[i]] - s[i][bl[i] - 1]) / 2 + slf[i - 1] - s[i][br[i]];
    }
    i64 lst = 0, l, r;
    int q; cin >> q;
    while(q--) {
        cin >> l >> r;
        l ^= lst, r ^= lst;
        assert(l >= 1 && r <= n);
        cout << (lst = qry(l, r)) << '\n';
    }
    return 0;
}
```
