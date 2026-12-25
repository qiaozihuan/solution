考虑对每个 $u$ 求出 $f_u=\sum_{v=1}^{2^n-1}dis(u,v)$，并分析 $f_{fa_u}$ 到 $f_u$ 的增量。将 $v$ 按照是否在 $u$ 子树内分成两类。对于在子树外的，那么从 $u$ 到 $v$ 的第一步一定是 $u\to fa_u$，可以在 `dfs` 过程中维护出子树外的 $v$ 的距离和及其可达点数求出。对于在子树内的点 $v$，直接跑一遍 dijkstra，主定理得到复杂度为 $O(n^22^n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;
constexpr int maxn = 262200;
constexpr int mod = 998244353;
constexpr i64 inf = 0x3f3f3f3f3f3f3f3f;
i64 f[maxn], e[maxn];
int n, m, lim;
struct edge
{
    int v, w;
    edge(int _v=0, int _w=0) : v(_v), w(_w) {}
};
vector<edge> g[maxn];
i64 d[maxn];
void build(vector<int>& v, int k)
{
    for (int i=0;i<v.size();++i)
    {
        int x = v[i];
        d[x] += k;
        if ((x << 1) < lim) v.emplace_back(x << 1);
        if ((x << 1 | 1) < lim) v.emplace_back(x << 1 | 1);
    }
}
struct node
{
    int u; i64 d;
    bool operator<(const node& b) const
    {
        return d > b.d;
    }
    node(int _u=0, i64 _d=0) : u(_u), d(_d) {}
};
i64 d2[maxn];
void dfs(int u, i64 s, int c)
{
    (s += c * e[u]) %= mod;
    f[u] = s;
    if ((u << 1) >= lim) return;
    vector<int> v1 {u << 1}, v2 {u << 1 | 1};
    build(v1, e[u]); build(v2, e[u]);
    priority_queue<node> q;
    q.push(node(u, d[u] = 0));
    int fa = u >> 1;
    while (q.size())
    {
        auto x = q.top(); q.pop();
        int u = x.u;
        if (x.d != d[u]) continue;
        for (edge e : g[u])
            if (e.v != fa && d[e.v] > d[u] + e.w)
                q.push(node(e.v, d[e.v] = d[u] + e.w));
    }
    ++c;
    i64 ax = 0, ay = 0, bx = 0, by = 0;
    for (int i : v1) if (d[i] < inf) (ax += d[i]) %= mod, ++ay;
    for (int i : v2) if (d[i] < inf) (bx += d[i]) %= mod, ++by;
    (f[u] += ax + bx) %= mod;
    vector<int>().swap(v1);
    vector<int>().swap(v2);
    dfs(u << 1, (s + bx) % mod, c + by);
    dfs(u << 1 | 1, (s + ax) % mod, c + ay);
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    lim = 1 << n;
    for (int i=2;i<lim;++i)
    {
        int x;
        cin >> x;
        g[i].emplace_back(edge(i >> 1, e[i] = x));
    }
    while (m--)
    {
        int u, v, w;
        cin >> u >> v >> w;
        g[u].emplace_back(edge(v, w));
    }
    memset(d, 0x3f, sizeof(d));
    dfs(1, 0, 0);
    i64 ans = 0;
    for (int i=1;i<lim;++i) ans += f[i];
    cout << ans % mod << '\n';
    return 0;
}
```
