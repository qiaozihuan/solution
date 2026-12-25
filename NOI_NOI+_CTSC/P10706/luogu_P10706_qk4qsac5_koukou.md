LCA 不好做，要讨论子树间的限制，考虑设 $f_u$ 表示在 $u$ 的子树内所有满足 $\gcd(a_u,a_v)>1$ 的无序点对的 $a_ua_v$  之和。

则 $b_u=f_u-\sum_{v\in son(u)}f_v$，问题转化为对于每个 $u$，求 $f_u$ 的值。

这个 $\gcd(a_u,a_v)>1$ 我们不会做啊，但是会做 $\gcd(a_u,a_v)=1$，容斥一下，变成求所有 $a_u,a_v$ 互质的对的贡献。

往集合里插入权值 $x$ 时，新增的互质贡献为

$$
x\sum_{v\in S,\gcd(x,a_v)=1}a_v
$$

观察后面那个求和，由莫比乌斯反演可得：

$$
\sum_{d|x}\mu(d)\sum_{v\in S,d|a_v}a_v
$$

在值域内一个数最多 $6$ 个不同的质因子，预处理出来，后面那一个东西也可以预处理。

于是插入直接枚举一下即可，删除类似，反过来操作。

此时只需要在树上动态维护这个集合，DSU on Tree 即可，复杂度 $O(n\log n\cdot2
^{\omega(a_i)})$，剪一下枝可过。

代码比较好写。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5 + 5;
const int V = 5e5 + 5;
const int mod = 998244353;
int n, a[N], mu[V];
bool notp[V], vis[V];
ll tot, all, cop, sum[V], f[N];
vector<int> primes, g[N], fac[V];
int cnt, fa[N], sz[N], hson[N], dfn[N], rdfn[N];
void init()
{
    mu[1] = 1;
    for(int i = 2; i < V; i++)
    {
        if(!notp[i]) primes.push_back(i), mu[i] = -1;
        for(auto x : primes)
        {
            if(1ll * i * x >= V) break;
            notp[i * x] = 1;
            if(i % x == 0)
            {
                mu[i * x] = 0;
                break;
            }
            mu[i * x] = -mu[i];
        }
    }
    for(int d = 1; d < V; d++)
    {
        if(mu[d] == 0) continue;
        for(int x = d; x < V; x += d) 
        {
            if(vis[x]) fac[x].push_back(d);
        }
    }
    return;
}
void dfs1(int u, int _fa)
{
    fa[u] = _fa, sz[u] = 1, dfn[u] = ++cnt, rdfn[cnt] = u;
    for(auto v : g[u])
    {
        if(v == _fa) continue;
        dfs1(v, u);
        sz[u] += sz[v];
        if(sz[v] > sz[hson[u]]) hson[u] = v;
    }
    return;
}
void add(int x)
{
    x = a[x];
    ll _sum = 0;
    for(int d : fac[x]) _sum = (_sum + mu[d] * sum[d] % mod + mod) % mod;
    cop = (cop + x * _sum) % mod, all = (all + x * tot) % mod, tot = (tot + x) % mod;
    for(int d : fac[x]) sum[d] = (sum[d] + x) % mod;
    return;
}
void del(int x)
{
    x = a[x];
    for(int d : fac[x]) sum[d] = (sum[d] - x + mod) % mod;
    ll _sum = 0;
    for(int d : fac[x]) _sum = (_sum + mu[d] * sum[d] % mod + mod) % mod;
    cop = (cop - x * _sum % mod + mod) % mod, tot = (tot - x + mod) % mod, all = (all - x * tot % mod + mod) % mod;
    return;
}
void dfs2(int u, bool keep)
{
    for(int v : g[u])
    {
        if(v != fa[u] && v != hson[u]) dfs2(v, 0);
    }
    if(hson[u]) dfs2(hson[u], 1);
    for(auto v : g[u])
    {
        if(v != fa[u] && v != hson[u])
        {
            for(int i = 1; i <= sz[v]; i++) add(rdfn[dfn[v] + i - 1]);
        }
    }
    add(u);
    f[u] = (all - cop + mod) % mod;
    if(!keep)
    {
        for(int i = 1; i <= sz[u]; i++) del(rdfn[dfn[u] + i - 1]);
    }
    return;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
	cin >> n;
    for(int i = 1; i <= n; i++) cin >> a[i], vis[a[i]] = 1;
    for(int i = 1, u, v; i < n; i++)
    {
        cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    init();
    dfs1(1, 0);
    dfs2(1, 0);
    for(int u = 1; u <= n; u++)
    {
        ll ans = f[u];
        for(auto v : g[u])
        {
            if(v != fa[u]) ans = (ans - f[v] + mod) % mod;
        }
        cout << ans << "\n";
    }
    return 0;
}
```
:::
