很优秀的一道题目。

## 思路

首先可以发现每个点只会被其祖先照亮且起点一定在 $1$，考虑依此设计 DP。

设 $f_{i,j}$ 表示点 $i$ 有 $j$ 次漂流经过，覆盖子树的最小代价。

但是这是转移不了的，因为能产生贡献的不只有一级祖先，那就在加一维 $f_{i,j,k}$ 表示点 $i$ 有 $j$ 次漂流经过，祖先传下来的亮度为 $k$，设往儿子漂流了 $l$ 次，其亮度为 $\max(l, k-1)$。

然后你会发现每次决策往儿子走多少次漂流就很树上背包，直接上，总共跑 $n$ 次 $O(n^2)$ 的树上背包。

但是这是假的，考虑树上背包的分析中要求背包大小上界是 $siz$，但是我们对于一个 $siz_u$ 可能会有 $>siz_u$ 次漂流，这就爆了，实际是 $O(n^4)$ 的。

考虑优化，我们先钦定背包上界 $h=\max(j,k)$，发现前面的过程中 $h$ 较小时合并时间少，$h$ 较大时有很多子树会被全部覆盖，此时就不必考虑约束，直接选择子树内的最小值结束即可。

具体的，称深度（这里的深度定义为到达最远叶子的路径上的点数）$\ge h$ 的为高儿子，第一个高儿子直接传递，那么我们只需要处理高儿子的合并，易证次数是 $O(\frac{n}{h})$ 的，总时间 $O(n(\frac{n}{h}\times h^2)) = O(n^3)$。

对于矮儿子的贡献直接前缀和优化一下更新即可。

空间 $O(n^3)$ 过不了但是可以发现 $h - 1 \le \max(l,h-1) \le h$，滚动即可。

## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 710, INF = 1e18;
int n, h, fa[N], a[N], dep[N], mn[N];
int ans = INF, f[2][N][N], dp[2][N][N];
vector<int> dr[N];
void chkmin(int &a, int b) {a = (a > b ? b : a);}
void dfs(int u) {
    dep[u] = 1, mn[u] = a[u];
    for (int v : dr[u]) {
        dfs(v);
        dep[u] = max(dep[u], dep[v] + 1);
        mn[u] = min(mn[u], mn[v]);
    }
}
void DP(int u) {
    int nw = h % 2, lst = nw ^ 1, Mn = a[u], o = 0;
    dp[nw][u][0] = f[nw][u][0] = 0;
    for (int i = 1; i <= h; i ++)
        f[nw][u][i] = dp[nw][u][i] = INF;
    for (int v : dr[u]) {
        DP(v);
        if (dep[v] >= h) {
            if (!o) {
                for (int i = 0; i < h; i ++)
                    dp[nw][u][i] = f[lst][v][i];
                dp[nw][u][h] = f[nw][v][h];
                o = 1;
            }
            else {
                for (int i = h; i >= 1; i --) {
                    dp[nw][u][i] = INF;
                    for (int j = 1; j <= i; j ++)
                        chkmin(dp[nw][u][i], dp[nw][u][i - j] + (j == h ? f[nw][v][j] : f[lst][v][j]));
                }
            }
        }
        else
            Mn = min(Mn, mn[v]);
    }
    int qzmn = INF;
    for (int i = 0; i <= h; i ++) {
        qzmn = min(qzmn, dp[nw][u][i] - Mn * i);
        f[nw][u][i] = qzmn + Mn * i;
    }
}
signed main() {
    cin >> n;
    for (int i = 2; i <= n; i ++)
        cin >> fa[i], dr[fa[i]].push_back(i);
    for (int i = 1; i <= n; i ++)
        cin >> a[i];
    dfs(1);
    for (int i = 0; i <= n; i ++)
        for (int j = 0; j <= n; j ++)
            f[0][i][j] = dp[0][i][j] = INF;
    for (h = 1; h <= n; h ++) {
        for (int i = 0; i <= n; i ++)
            for (int j = 0; j <= n; j ++)
                f[h % 2][i][j] = dp[h % 2][i][j] = INF;
        DP(1), ans = min(ans, f[h % 2][1][h]);
    }
    cout << ans;
    return 0;
}
```
