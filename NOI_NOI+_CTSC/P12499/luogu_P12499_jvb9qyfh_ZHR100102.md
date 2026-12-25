[Blog](https://www.cnblogs.com/zhr0102/p/19499887)

吓哭了，喜欢我们神秘 Ad-hoc 吗。

死因：把 $\sum \text{dis}$ 转化成了 $\sum \text{size}$，后面想了一车性质全都用不到正解上。

第一步，也是最关键的一步，是将 $f(x, u, v)$ 与 $f(x, v, u)$ 两两配对，发现 $f(x, u, v) + f(x, v, u) = \text{dis}(u, v)$。

然后转化计数条件：

$$\begin{aligned}g(u, v)&\ge \dfrac{1}{2}\text{dis}(u, v) + k\\\dfrac{\sum_{x = 1}^n f(x, u, v)}{n}&\ge \dfrac{1}{2}\text{dis}(u, v) + k \\2\sum_{x = 1}^n f(x, u, v)&\ge n\times \text{dis}(u, v) + 2nk\\2\sum_{x = 1}^n f(x, u, v) - n\times \text{dis}(u, v)&\ge 2nk\\\sum_{x = 1}^n 2f(x, u, v) - \text{dis}(u, v)&\ge 2nk\\\sum_{x = 1}^n 2f(x, u, v) - (f(x, u, v) + f(x, v, u))&\ge 2nk\\\sum_{x = 1}^n f(x, u, v) - f(x, v, u)&\ge 2nk\\\end{aligned}$$

根据 $x$ 的位置分类讨论后发现，$f(x, u, v) - f(x, v, u) = \text{dis}(u, x) - \text{dis}(v, x)$。

继续往下推：

$$\begin{aligned}\sum_{x = 1}^n f(x, u, v) - f(x, v, u)&\ge 2nk\\\sum_{x = 1}^n \text{dis}(u, x) - \text{dis}(v, x)&\ge 2nk\\\sum_{x = 1}^n \text{dis}(u, x) - \sum_{x = 1}^n\text{dis}(v, x)&\ge 2nk\\\end{aligned}$$

使用换根 DP 可以得到 $\sum_{x = 1}^n \text{dis}(u, x)$，最后我们只需要排序后使用双指针即可完成 $(u, v)$ 的计数。

时间复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 1000005;
ll n, k, dp1[N], dp2[N], dep[N], sz[N];
vector<pi> g[N];
void dfs1(int u, int fa)
{
    sz[u] = 1;
    for(auto eg : g[u])
    {
        int v = eg.fi; ll w = eg.se;
        if(v == fa) continue;
        dep[v] = dep[u] + w;
        dfs1(v, u);
        dp1[u] += dp1[v];
        sz[u] += sz[v];
    }
    dp1[u] += dep[u];
}
void dfs2(int u, int fa)
{
    for(auto eg : g[u])
    {
        int v = eg.fi; ll w = eg.se;
        if(v == fa) continue;
        dp2[v] = dp2[u] + w * (sz[1] - 2 * sz[v]);
        dfs2(v, u);
    }    
}
void solve()
{
    cin >> n >> k;
    for(int i = 1; i <= n; i++)
    {
        g[i].clear();
        dp1[i] = dp2[i] = dep[i] = 0;
    }
    for(int i = 1; i < n; i++)
    {
        ll u, v, w;
        cin >> u >> v >> w;
        g[u].push_back({v, w});
        g[v].push_back({u, w});
    }
    dfs1(1, 0);
    dp2[1] = dp1[1];
    dfs2(1, 0);
    sort(dp2 + 1, dp2 + n + 1);
    int p = 1;
    ll ans = 0, lmt = 2 * n * k;
    for(int i = 1; i <= n; i++)
    {
        while(p + 1 <= i && dp2[i] - dp2[p + 1] >= lmt) p++;
        if(dp2[i] - dp2[p] >= lmt) ans += p;
    }
    cout << ans << "\n";
}
int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int t;
    cin >> t;
    while(t--) solve();
    return 0;
}
```
