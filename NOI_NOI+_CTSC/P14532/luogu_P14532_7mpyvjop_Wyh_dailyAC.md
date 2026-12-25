## 前言

![](https://cdn.luogu.com.cn/upload/image_hosting/w6uzbfdg.webp)

鉴于线段树分治的板子蓝，而紫 $-$ 蓝 $=$ 橙，所以我们依据 wzy 精神，对这个题进行一个一句话题解。

## Sol

简单题。首先排除 $a_i<b_i$，此时考虑在数值上从大到小地对位 $k$（这样不会影响数值上更小的对位），然后考虑此时有解的条件显然是“由 $b_i\le k\le a_i$ 的点及其间连边构成的子图在 $k$ 原先点（多原先点则建源点）和 $k$ 目标点之间连通”，于是可以对每条边 $(u,v)$ 赋限定可用条件“$\max(b_u,b_v)\le k\le \min(a_u,a_v)$”，问题就成了询问某些 $k$ 下的某两点间的可达性，显然线段树分治。线性乘两个 $\log$。

---

:::success[Code]{open}

```cpp line-numbers
#include <bits/stdc++.h>
#define sfr return cerr << "safe\n", 0;
#define sf_void return cerr << "safe\n", void();
using namespace std;
using ll = long long;
using i128 = __int128;
using pr = pair<int, int>;
using prt = tuple<int, int>;
using tpt = tuple<int, int, int>;
const int N = 4e5 + 10;

int n, m, a[N], b[N], ans;
vector<int> q[N];

struct DSU {
    int fa[N], siz[N];
    stack<pr> que;
    auto init(int l, int r, int st) { iota(fa + l, fa + l + r, st), fill(siz + l, siz + l + r, 1); }
    auto fddroad(int u) -> int { return fa[u] == u ? u : fa[u] = fddroad(fa[u]); }
    auto fd(int u) -> int { return fa[u] == u ? u : fd(fa[u]); }
    auto mgdroad(int u, int v) -> int { u = fddroad(u), v = fddroad(v); if (u != v) { if (siz[u] > siz[v]) swap(u, v); fa[u] = v, siz[v] += siz[u]; que.emplace(u, v); return 1; } return 0; }
    auto mg(int u, int v) -> int { u = fd(u), v = fd(v); if (u != v) { if (siz[u] > siz[v]) swap(u, v); fa[u] = v, siz[v] += siz[u]; que.emplace(u, v); return 1; } return 0; }
    auto bk(int lim) { while (que.size() > lim) { auto [u, v] = que.top(); que.pop(); siz[v] -= siz[u], fa[u] = u; } }
} dsu;

struct SegTreeDC {
    vector<pr> c[N << 2];
    #define lc(u) u << 1
    #define rc(u) u << 1 | 1
    #define md(l, r) l + r >> 1
    auto build() { dsu.init(1, n << 1, 1); for (int i = 1; i <= n; i++) q[i].clear(); for (int i = 1; i <= (n << 2); i++) c[i].clear(); }
    auto pushtag(int u, int nl, int nr, int ku, int kv) { c[u].emplace_back(ku, kv); }
    auto add(int u, int nl, int nr, int tl, int tr, int ku, int kv) -> void {
        if (tl <= nl && nr <= tr) {
            pushtag(u, nl, nr, ku, kv);
            return;
        }
        int mid = md(nl, nr);
        if (tl <= mid) add(lc(u), nl, mid, tl, tr, ku, kv);
        if (tr > mid) add(rc(u), mid + 1, nr, tl, tr, ku, kv);
    }
    auto query(int u, int nl, int nr) -> void {
        int lim = dsu.que.size();
        for (auto &[ku, kv] : c[u]) dsu.mg(ku, kv);
        if (nl == nr) {
            int rt = dsu.fd(n + nl);
            for (int v : q[nl]) if (dsu.fd(v) != rt) ans = 0;
        } else {
            int mid = md(nl, nr);
            query(lc(u), nl, mid);
            query(rc(u), mid + 1, nr);
        }
        dsu.bk(lim);
    }
    #undef lc
    #undef rc
    #undef md
} Seg;

auto main() -> signed {
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
    int T; cin >> T;
    while (T--) {
        cin >> n >> m;
        ans = 1;
        Seg.build();
        for (int i = 1; i <= n; i++) cin >> a[i];
        for (int i = 1; i <= n; i++) {
            cin >> b[i];
            if (a[i] < b[i]) ans = 0;
            q[b[i]].emplace_back(i);
            Seg.add(1, 1, n, a[i], a[i], i, n + a[i]);
        }
        for (int u, v, i = 1; i <= m; i++) {
            cin >> u >> v;
            int l = max(b[u], b[v]), r = min(a[u], a[v]);
            if (l <= r) Seg.add(1, 1, n, l, r, u, v);
        }
        if (ans) Seg.query(1, 1, n);
        cout << ans << "\n";
    }
}
```

:::
