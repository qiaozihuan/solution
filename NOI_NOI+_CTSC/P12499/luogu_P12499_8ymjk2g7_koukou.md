紫在哪，哪有我能秒掉的紫题。

$f$ 函数有两个很显然的性质（不会的自己画图就看懂了）：

1.

$$
f(x,u,v)+f(x,v,u)=\operatorname{dis}(u,v)
$$

2.

$$
f(x,u,v)-f(x,v,u)=\operatorname{dis}(x,v)-\operatorname{dis}(x,u)
$$

然后直接推式子：

$$
g(u,v)\ge \frac{1}{2}\operatorname{dis}(u,v)+k
$$

由 $g(u,v)$ 定义：

$$
\frac{1}{n}\sum_{x=1}^nf(x,u,v)\ge \frac{1}{2}\operatorname{dis}(u,v)+2\times n\times k
$$

去分母：

$$
2\times \sum_{x=1}^nf(x,u,v)\ge n\times \operatorname{dis}(u,v)+2\times n\times k
$$

由性质 $1$：

$$
2\times \sum_{x=1}^nf(x,u,v)\ge n\times(f(x,u,v)+f(x,v,u))+2\times n\times k
$$

与左边求和统一一下（显然这样修改之后是等价的）：

$$
2\times \sum_{x=1}^nf(x,u,v)\ge \sum_{x=1}^n(f(x,u,v)+f(x,v,u))+2\times n\times k
$$

移向并合并：

$$
\sum_{x=1}^n(f(x,u,v)-f(x,v,u))\ge 2\times n\times k
$$

由性质 $2$：

$$
\sum_{x=1}^n(\operatorname{dis}(x,v)-\operatorname{dis}(x,u))\ge 2\times n\times k
$$

把求和符号里面的内容拆开：

$$
\sum_{x=1}^n\operatorname{dis}(x,v)-\sum_{x=1}^n\operatorname{dis}(x,u)\ge 2\times n\times k
$$

然后

$$
\sum_{x=1}^n\operatorname{dis}(x,u)
$$

可以用换根 dp 求出来，排序之后跑一遍双指针即可。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
int T;
ll n, k, sz[N], dp[N], sum[N];
struct edge
{
    ll v, w;
};
vector<edge> g[N];
void dfs1(int u, int fa)
{
    dp[u] = 0, sz[u] = 1;
    for(auto [v, w] : g[u])
    {
        if(v == fa) continue;
        dfs1(v, u);
        sz[u] += sz[v], dp[u] += dp[v] + sz[v] * w;
    }
    return;
}
void dfs2(int u, int fa)
{
    for(auto [v, w] : g[u])
    {
        if(v == fa) continue;
        sum[v] = sum[u] - sz[v] * w + (n - sz[v]) * w;
        dfs2(v, u);
    }
    return;
}
void solve()
{
    cin >> n >> k;
    for(int i = 1; i <= n; i++) g[i].clear();
    for(int i = 1; i < n; i++)
    {
        int u, v, w;
        cin >> u >> v >> w;
        g[u].push_back({v, w});
        g[v].push_back({u, w});
    }
    dfs1(1, 0);
    sum[1] = dp[1];
    dfs2(1, 0);
    sort(sum + 1, sum + n + 1);
    ll ans = 0;
    for(int l = 2, r = 1; l <= n; l++)
    {
        while(r <= l && sum[l] - sum[r] >= 2 * n * k) r++;
        ans += r - 1;
    }
    cout << ans << "\n";
    return;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
	cin >> T;
    while(T--) solve();
    return 0;
}
```
:::
