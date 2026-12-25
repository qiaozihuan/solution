考虑到我们可以写出朴素的二维 dp，其中一维与深度有关，自然想到长剖优化 dp。

设 $f_{u,i},g_{u,i},h_{u,i}$ 分别表示 $u$ 子树内有多少个深度为 $i$ 的点，深度为 $i$ 的点到根的距离之和，以及 $u$ 子树内深度为 $i$ 的点两两距离之和。转移是容易的：

$$
h_{u,i}\gets h_{v,i}+f_{u,i}(g_{v,i}-dis_uf_{v,i})+f_{v,i}(g_{u,i}-dis_{u}f_{u,i})\\
g_{u,i}\gets g_{v,i}\\
f_{u,i}\gets f_{v,i}
$$

做完了。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1000005, mod = 1e9 + 7;
typedef pair <int, int> pii;

int n, m, k, u, v, w, d[N], md[N], ls[N], di[N], *f[N], *g[N], *h[N];
vector <pii> T[N], Q[N];
int ans[N];
#define eb emplace_back

namespace Pool {
    int O[N * 20], *cur = O;
    int* $(int n) { auto R = cur; cur += n; return R; }
    int* $(int l, int r) { return $(r - l + 1) - l; }
} using Pool::$;

inline void rd(int &a, int ch = 0) {
    while (!isdigit(ch = getchar()));
    for (a = 0; isdigit(ch); ch = getchar()) a = (a << 3) + (a << 1) + (ch ^ 48);
}
void wrt(int x) {
    if (x > 9) wrt(x / 10);
    putchar(x % 10 ^ 48);
}
void dfs1(int u, int fa) {
    md[u] = d[u] = d[fa] + 1;
    for (auto [v, w] : T[u]) {
        if (v == fa) continue;
        di[v] = (di[u] + w) % mod;
        dfs1(v, u);
        md[u] = max(md[u], md[v]);
        if (md[v] > md[ls[u]]) ls[u] = v;
    }
}
void dfs2(int u, int fa) {
    if (ls[u]) f[ls[u]] = f[u], g[ls[u]] = g[u], h[ls[u]] = h[u], dfs2(ls[u], u);
    f[u][d[u]] = 1, g[u][d[u]] = di[u];
    for (auto [v, w] : T[u]) {
        if (v == fa || v == ls[u]) continue;
        f[v] = $(d[v], md[v]);
        g[v] = $(d[v], md[v]);
        h[v] = $(d[v], md[v]);
        dfs2(v, u);
        for (int i = d[v]; i <= md[v]; i++) {
            h[u][i] = (h[u][i] + h[v][i]
                + 1ll * f[u][i] * (g[v][i] - 1ll * f[v][i] * di[u] % mod + mod)
                + 1ll * f[v][i] * (g[u][i] - 1ll * f[u][i] * di[u] % mod + mod)) % mod;
            g[u][i] = (g[u][i] + g[v][i]) % mod;
            f[u][i] += f[v][i];
        }
    }
    for (auto [dp, id] : Q[u]) {
        if (dp <= md[u]) ans[id] = h[u][dp];
    }
}
int main() {
    rd(n), rd(m);
    for (int i = 1; i < n; i++) {
        rd(u), rd(v), rd(w);
        T[u].eb(v, w), T[v].eb(u, w);
    }
    dfs1(1, 0);
    for (int i = 1; i <= m; i++) {
        rd(u), rd(k);
        Q[u].eb(d[u] + k, i);
    }
    f[1] = $(1, md[1]), g[1] = $(1, md[1]), h[1] = $(1, md[1]);
    dfs2(1, 0);
    for (int i = 1; i <= m; i++) wrt(ans[i]), putchar(10);
}
```
