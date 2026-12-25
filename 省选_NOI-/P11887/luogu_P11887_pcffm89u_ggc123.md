[更好的体验？](https://www.cnblogs.com/C0nfidence/p/23645316)

## 题意

[Link](https://www.luogu.com.cn/problem/P11887)

给定一棵有 $n$ 个节点的树，每一个点有一个权值 $w_i$。你可以修改一个节点的权值为任意整数。求修改前与修改后的树的最大独立集中最少有多少个点不一样，求该值的最大值。

## 思路

先考虑固定树根，设 $f_{i,0/1}$ 表示在 $x$ 的子树中，**选/不选** $x$ 的最大独立集。容易写出转移方程：

$$
f_{x,0} = \sum_{i \in \operatorname{son}(x)} \max(f_{i,0}, f_{i,1})
$$

$$
f_{x,1} = w_x + \sum_{i \in \operatorname{son}(x)} f_{i,0}
$$

设 $g_x$ 表示在 $x$ 的子树中，**选/不选** $x$ 的最大独立集中最少有多少个点不一样。

- 显然，$x$ 本身会对 $g_x$ 产生 $1$ 的贡献。

- 若 $f_{i,0} > f_{i,1}$，说明无论如何都不会选择到 $i$，因此贡献为 $0$。

- 若 $f_{i,0} = f_{i,1}$，说明选或不选 $i$ 得到的最大独立集是一样的，那么可以都不选 $i$，因此贡献为 $0$。

- 若 $f_{i,0} < f_{i,1}$，说明选择 $x$ 时一定不选 $i$，不选 $x$ 时一定选 $i$，因此贡献为 $g_i$。

整理式子得到：

$$
g_x = 1 + \sum_{i \in \operatorname{son}(x)} g_i[f_{i,0} < f_{i,1}]
$$

枚举树根的复杂度为 $O(n^2)$，换根 DP 复杂度为 $O(n)$。

## 代码

```cpp
// Time: 2026-11-12 19:06:49

#include <bits/stdc++.h>
#define int long long
using namespace std;

const int MAXN = 1e6 + 5;
int T, n, ans;
int w[MAXN], f[MAXN][2], g[MAXN], ff[MAXN][2], gg[MAXN];
vector<int> G[MAXN];

void dfs1(int x, int fa) {
    f[x][0] = 0, f[x][1] = w[x], g[x] = 1;
    for (int nxt : G[x]) {
        if (nxt == fa) continue;
        dfs1(nxt, x);
        f[x][0] += max(f[nxt][0], f[nxt][1]), f[x][1] += f[nxt][0];
        g[x] += g[nxt] * (f[nxt][0] < f[nxt][1]);
    }
}

void dfs2(int x, int fa) {
    int sum0 = f[x][0] + max(ff[x][0], ff[x][1]);
    int sum1 = f[x][1] + ff[x][0];
    int sumg = g[x] + gg[x] * (ff[x][0] < ff[x][1]);

    if (sum0 != sum1) ans = max(ans, sumg);

    for (int nxt : G[x]) {
        if (nxt == fa) continue;
        ff[nxt][0] = sum0 - max(f[nxt][0], f[nxt][1]);
        ff[nxt][1] = sum1 - f[nxt][0];
        gg[nxt] = sumg - g[nxt] * (f[nxt][0] < f[nxt][1]);
        dfs2(nxt, x);
    }
}

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    // freopen("night.in", "r", stdin);
    // freopen("night.out", "w", stdout);

    cin >> T;
    while (T--) {
        cin >> n;

        for (int i = 1; i <= n; i++) G[i].clear();
        ans = 0;

        for (int i = 1; i <= n; i++) cin >> w[i];

        for (int i = 1; i < n; i++) {
            int u, v;
            cin >> u >> v;
            G[u].push_back(v);
            G[v].push_back(u);
        }
        dfs1(1, 0), dfs2(1, 0);

        cout << ans << "\n";
    }

    return 0;
}
```
