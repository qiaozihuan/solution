场上没过，不知道我在干什么。

一个点不用传送门的话，称其连接的边为普通边。显然普通边都指向 $y$，并且形成一个包含 $y$ 的连通块。

若这个连通块包含 $x$，答案为 $\operatorname{dis}(x,y)$，这是平凡的。下面假设 $x$ 不在连通块内。

若这个连通块有 $k$ 个点 $a_1,a_2,\cdots,a_k$，则耗时为 $\frac nk+\frac{\sum_i\operatorname{dis}(a_i,y)}k$。直接求最值是困难的，不妨二分其 $\le r$，即 $n+\sum_i({\operatorname{dis}(a_i,y)-r})\le 0$，选择所有和 $y$ 距离不超过 $r$ 的点是最优的，check 时只需要做一个静态邻域信息查询，即可做到 $O(n\log^2n)$。

容易发现 check 只关心 $\lceil r\rceil$，所以我们二分答案的上取整即可，记为 $r'$，最后选择与 $y$ 相距不超过 $r'-1$ 的点计算答案。

注意 $r'$ 只与 $y$ 相关，与 $x$ 无关。进一步思考发现相邻点的 $r'$ 不会相差太多。具体而言，最多相差 $1$。证明考虑相邻点 $u,v$，若 $u$ 的答案为 $r$，对于 $u$ 选择的点 $a_i$，有 $\operatorname{dis}(a_i,v)-(r+1)\le\operatorname{dis}(a_i,u)+1-(r+1)=\operatorname{dis}(a_i,u)-r$，可得 $v$ 的答案不超过 $r+1$，将 $u,v$ 互换有相同结论。

然后可以优化到 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#include "teleport.h"
using namespace std;

typedef long long ll;
typedef vector <int> vi;
typedef pair <int, int> pii;
#define pb push_back
#define fi first
#define se second
#define rep(i, a, b) for (int i = (a); i <= (b); ++i)
#define repr(i, a, b) for (int i = (a); i < (b); ++i)
#define per(i, a, b) for (int i = (a); i >= (b); --i)

const int N = 500005;

int n;
vi T[N];
int dep[N];
int df[N], ed[N], ind;
pii st[N][22];
int siz[N], vis[N], ft[N];
int dpu[N][22];
vi dat1[N], dat3[N];
vector <ll> dat2[N], dat4[N];
int f[N];
pair <ll, int> ans[N];

ll gcd(ll a, ll b) { return b ? gcd(b, a % b) : a; }

void dfs1(int u, int fa) {
    dep[u] = dep[fa] + 1;
    df[u] = ++ind, st[ind][0] = {df[fa], fa};
    for (auto v : T[u]) {
        if (v == fa) continue;
        dfs1(v, u);
    }
    ed[u] = ind;
}
inline pii stq(int l, int r) {
    int k = 31 - __builtin_clz(r - l + 1);
    return min(st[l][k], st[r - (1 << k) + 1][k]);
}
inline int lca(int u, int v) {
    if (u == v) return u;
    u = df[u], v = df[v];
    if (u > v) swap(u, v);
    return stq(u + 1, v).se;
}
inline int dis(int u, int v) { return dep[u] + dep[v] - 2 * dep[lca(u, v)]; }
void dfs3(int u, int fa) {
    siz[u] = 1;
    for (auto v : T[u]) {
        if (v == fa || vis[v]) continue;
        dfs3(v, u);
        siz[u] += siz[v];
    }
}
int dfs2(int u, int SZ) {
    dfs3(u, 0);
    while (1) {
        int chk = 1;
        for (auto v : T[u]) {
            if (vis[v] || siz[v] > siz[u]) continue;
            if (siz[v] * 2 > SZ) { u = v, chk = 0; break; }
        }
        if (chk) break;
    }
    dfs3(u, 0);
    vis[u] = 1;
    dat1[u].resize(SZ + 2, 0), dat2[u].resize(SZ + 2, 0);
    for (auto v : T[u]) if (!vis[v]) {
        int ss = siz[v], vv = dfs2(v, siz[v]);
        ft[vv] = u;
        dat3[vv].resize(ss + 2, 0), dat4[vv].resize(ss + 2, 0);
    }
    return u;
}
pair <int, ll> query(int u, int k) {
    int v = u, c = 0, lst = -1;
    int ans1 = 0; ll ans2 = 0;
    while (v) {
        int s = k - dpu[u][c];
        if (s >= 0) {
            int A = dat1[v][min(s, (int)dat1[v].size() - 1)];
            if (~lst) A -= dat3[lst][min(s, (int)dat3[lst].size() - 1)];
            ll B = dat2[v][min(s, (int)dat2[v].size() - 1)];
            if (~lst) B -= dat4[lst][min(s, (int)dat4[lst].size() - 1)];
            B += 1ll * A * dpu[u][c];
            ans1 += A, ans2 += B;
        }
        v = ft[lst = v], c++;
    }
    return {ans1, ans2};
}

int check(int u, int k) {
    auto [A, B] = query(u, k);
    // cerr << u << " " << k << " " << A << " " << B << endl;
    return n + B - 1ll * A * k <= 0;
}
void dfs4(int u, int fa) {
    while (check(u, f[u] - 1)) f[u]--;
    auto [A, B] = query(u, f[u] - 1);
    ll fm = n + B, fz = A;
    ll gc = gcd(fm, fz);
    ans[u] = {fm / gc, fz / gc};
    // cerr << u << "  " << f[u] << "  " << ans[u].fi << "  " << ans[u].se << endl;
    for (auto v : T[u]) {
        if (v == fa) continue;
        f[v] = f[u] + 1;
        dfs4(v, u);
    }
}

vector <pair <ll, int> > teleport(int, int nn, int m, vi uu, vi vv, vi xx, vi yy) {
    int _ = clock();
    n = nn;
    repr(i, 0, n - 1) {
        uu[i]++, vv[i]++;
        T[uu[i]].pb(vv[i]), T[vv[i]].pb(uu[i]);
    }
    dfs1(1, 0);
    rep(j, 1, 19) rep(i, 1, n - (1 << j) + 1) st[i][j] = min(st[i][j - 1], st[i + (1 << j - 1)][j - 1]);
    dfs2(1, n);
    rep(i, 1, n) {
        int u = i, c = 0, lst = -1;
        while (u) {
            dpu[i][c] = dis(i, u);
            // cerr << i << "  " << c << "  " << u << "  " << dpu[i][c] << endl;
            // if (~lst) cerr << lst << "  " << dat3[lst].size() << " " << dat4[lst].size() << endl;
            dat1[u][dpu[i][c]]++, dat2[u][dpu[i][c]] += dpu[i][c];
            if (~lst) dat3[lst][dpu[i][c]]++, dat4[lst][dpu[i][c]] += dpu[i][c];
            u = ft[lst = u], c++;
            // cerr << "!!\n";
        }
    }
    // cerr << "??\n";
    rep(i, 1, n) {
        repr(j, 1, dat1[i].size()) dat1[i][j] += dat1[i][j - 1], dat2[i][j] += dat2[i][j - 1];
        repr(j, 1, dat3[i].size()) dat3[i][j] += dat3[i][j - 1], dat4[i][j] += dat4[i][j - 1];
    }
    f[1] = n;
    dfs4(1, 0);
    vector <pair <ll, int> > R;
    repr(I, 0, m) {
        int x = xx[I] + 1, y = yy[I] + 1;
        auto [A, B] = ans[y];
        int ds = dis(x, y);
        // cerr << ds << endl;
        if (A > 1ll * B * ds) A = ds, B = 1;
        R.pb({A, B});
    }
    // cerr << clock() - _ << endl;
    return R;
}
/*
0 4 4
0 1
1 2
2 3
0 3
0 1
0 2
1 2
*/
```
