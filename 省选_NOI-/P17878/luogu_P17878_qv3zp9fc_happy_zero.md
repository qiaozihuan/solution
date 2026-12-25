套路题，比 T1 简单多了。

经典地，二分中位数 $x$，一个联通块权值 $\ge x$ 则贡献为 $1$，否则为 $-1$，要求总和 $>0$。

容易想到 dp：设 $f_{i,j}$ 表示 $i$ 子树内还没有计算的联通块权值为 $j$ 的最大贡献。

贡献 $>0$ 则合法。不需要管奇偶性，因为偶数合法贡献至少为 $2$，若能找到 $-1$ 的块就随便把它和另一个合并一下，最劣（$+1,-1\to -1$）也只会使贡献减少 $1$；否则全是正的，有和 $\ge 4(n>2)$，随便取两个合并也仍然是合法的。

$j$ 一维很大但是 $f_{i,j}\in[-n,n]$，在相同的贡献下留下的联通块权值越大越好，所以考虑换维。

设 $f_{i,j}$ 表示 $i$ 子树贡献为 $j$ 能留下的联通块权值最大值，这样就可以做到 $O(n^2)$。设合法的最大 $j$ 为 $g_i$，注意到若 $j=k<g_i-1$ 则一定没用，极限情况下 $f_{i,k}$ 搞出来一个 $\ge x$ 的，$f_{i,g_i}$ 搞出来一个 $<x$ 的，前者也顶多为 $g_i-2+1=g_i-1$，而后者则为 $g_i-1$，后者不劣。

所以每个点只需要保留两个 dp 值，转移可以视作 $O(1)$。要二分，所以复杂度为 $O(n\log V)$。

> 赛时被真正了 median 迫害了以为中位数是上取整，导致 `> 0` 写错 `>= 0` 调了一会儿，不过好处是似乎直接跳过了偶数可以调整为奇数的证明。


```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5 + 5; 
const int INF = 2e18; 
int n, a[N], f[N], g[N][2], mid;
vector <int> p[N];
void dfs(int k, int fa) {
    f[k] = 0, g[k][0] = a[k];
    for (auto i : p[k]) {
        if (i == fa) continue; dfs(i, k);
        int h[4]; memset(h, -0x3f, sizeof(h));
        for (int x = 0; x < 2; x++)
            for (int y = 0; y < 2; y++) {
                if (g[k][x] <= -INF || g[i][y] <= -INF) continue; 
                h[x + y + 1] = max(h[x + y + 1], g[k][x] + g[i][y]);
                int z = y + (g[i][y] < mid ? 1 : -1);
                if (z < 2) h[x + z + 1] = max(h[x + z + 1], g[k][x]);
            }
        for (int j = 0; j < 4; j++)
            if (h[j] > -INF) { 
                f[k] = f[k] + f[i] + 1 - j, g[k][0] = h[j], g[k][1] = h[j + 1];
                break; 
            }
    }
}
inline bool chk() {
    for (int i = 1; i <= n; i++) g[i][0] = g[i][1] = -INF; 
    dfs(1, 0);
    int w = max({f[1] + (g[1][0] < mid ? -1 : 1), f[1] - 1 + (g[1][1] < mid ? -1 : 1)});
    return w > 0;
}
inline void solve() {
    cin >> n;
    for (int i = 1; i <= n; i++) p[i].clear();
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1; i < n; i++) {
        int u, v; cin >> u >> v;
        p[u].push_back(v), p[v].push_back(u);
    }
    int l = -1e18, r = 1e18, ans = 0;
    while (l <= r) {
        mid = l + r >> 1;
        if (chk()) ans = mid, l = mid + 1;
        else r = mid - 1;
    }
    cout << ans << '\n';
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    int c, T; cin >> c >> T;
    while (T--) solve();
    return 0; 
}
```

test
