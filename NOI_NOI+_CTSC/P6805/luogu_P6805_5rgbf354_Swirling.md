这是简单题噢。

第一步是和出题人对脑电波，如果你想到了拆贡献这题就简单了；具体的，考虑令所有点 $u$ 的权重 $V_u$ 代表 $F_u \leftrightarrow u$ 的父亲边在整棵树中会被计算几次。容易进行分类讨论：

- 若 $u$ 子树中的叶子个数为奇数，经过子树内两两配对后至少剩下 $1$ 个叶子需要跨越 $F_u \leftrightarrow u$ 的边，故 $V_u = 1$。
- 若 $u$ 子树中的叶子个数为偶数，虽然两两匹配不会剩余，但是这样 $F_u \leftrightarrow u$ 的边无法被覆盖，故 $V_u = 2$。

这个结构容易在 $\mathcal{O}(nq)$ 的时间复杂度内完成。

考虑给结点 $x$ 加上一个叶子意味着什么，即 $x$ 及 $x$ 的所有祖先的子树叶子个数 $+1$，奇偶性反转。也就是说我们需要一个支持祖先链取反，查询全局和的数据结构，容易使用重链剖分 + 线段树维护。时间复杂度 $\mathcal{O}(n \log^2 n)$。

:::success[code]

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii std::pair< int, int >
const int N = 1e6 + 5;
int n, q, R, c, F[N], cl, dp[N], tp[N], so[N], sz[N], dx[N], xd[N], V[N]; std::vector< int > g[N]; bool vi[N];
// segment tree
int S[2][N], T[N];
#define mi ((L + R) >> 1)
void up(int u) { for (int k = 0; k < 2; ++k) S[k][u] = S[k][u << 1] + S[k][u << 1 | 1]; }
void modi(int u) { T[u] ^= 1, std::swap(S[0][u], S[1][u]); }
void down(int u) { if (T[u]) modi(u << 1), modi(u << 1 | 1), T[u] = 0; }
void B(int u, int L, int R) {
    if (L == R) return S[V[xd[L]]][u] = 1, void();
    B(u << 1, L, mi), B(u << 1 | 1, mi + 1, R), up(u);
} void C(int u, int L, int R, int l, int r) {
    if (L > r || R < l) return;
    if (l <= L && R <= r) return modi(u);
    down(u), C(u << 1, L, mi, l, r), C(u << 1 | 1, mi + 1, R, l, r), up(u);
} void trC(int u) {
    while (tp[u] != R) C(1, 1, n, dx[tp[u]], dx[u]), u = F[tp[u]];
    C(1, 1, n, dx[R], dx[u]);
} signed main() {
    std::ios::sync_with_stdio(0), std::cin.tie(0), std::cout.tie(0);
    std::cin >> n >> q;
    for (int i = 1, u, v; i < n; ++i) std::cin >> u >> v, g[u].push_back(v), g[v].push_back(u);
    while (g[++R].size() == 1);
    auto D1 = [&](auto &f, int u, int p) -> void {
        F[u] = p, dp[u] = dp[p] + 1, sz[u] = 1;
        for (auto v : g[u]) if (v != p) {
            f(f, v, u), sz[u] += sz[v], V[u] ^= V[v];
            if (sz[v] > sz[so[u]]) so[u] = v;
        } if (g[u].size() == 1) V[u] = vi[u] = 1, ++cl;
    }; D1(D1, R, 0);
    auto D2 = [&](auto &f, int u, int t) -> void {
        tp[u] = t, xd[dx[u] = ++c] = u; 
        if (so[u]) f(f, so[u], t);
        for (auto v : g[u]) if (v != F[u] && v != so[u]) f(f, v, v);
    }; D2(D2, R, R), B(1, 1, n);
    for (int i = 1, d; i <= q; ++i) {
        std::cin >> d; std::vector< int > a(d), stk;
        for (int j = 0; j < d; ++j) std::cin >> a[j];
        std::sort(a.begin(), a.end()); int C = d + cl;
        for (int j = 0; j < d; ++j) {
            if (stk.size() && stk.back() == a[j]) stk.pop_back();
            else stk.push_back(a[j]);
            if (vi[a[j]] && (!j || a[j] != a[j - 1])) {
                if (!stk.empty() && a[j] == stk.back()) stk.pop_back();
                else stk.push_back(a[j]); --C;
            }
        } for (auto x : stk) trC(x);
        std::cout << ((C & 1) ? -1 : n + d - 1 + S[0][1] - 1) << "\n";
        for (auto x : stk) trC(x);
    }
    return 0;
}
```

:::

《安和桥》好听啊，都去听。
