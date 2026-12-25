[Blog](https://www.cnblogs.com/zhr0102/p/19575404)

MST 经典套路题。JSOI2010 重新搬一遍 JSOI2008 的题是何意味呢？

考虑 Kruskal 的过程，对于边权相等的边，显然我们可以以任意顺序尝试将其加入最小生成树。因此，我们可以假设当前的边权为 $w$，且边权 $< w$ 的边已经全部尝试过加入最小生成树：
- 若边权为 $w$ 的边 $(u,v)$ 两端已经连通，那么这条边必然不在最小生成树中。
- 否则 $(u,v)$ 两端不连通，可能出现在最小生成树里，因此把 $(u, v)$ 加入图 $G$ 中。

这个过程可以开一个桶和并查集实现。

最后对图 $G$ 做一个矩阵树定理即可。

时间复杂度 $O(n^3)$。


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
const int N = 105;
const ll mod = 31011;
int n, m;
map<int, vector<pi> > tot;
ll a[N][N], b[N][N];
struct DSU{
    int fa[N];
    void init()
    {
        for(int i = 1; i <= n; i++) fa[i] = i;
    }
    int findf(int x)
    {
        if(fa[x] != x) fa[x] = findf(fa[x]);
        return fa[x];
    }
    void combine(int x, int y)
    {
        int fx = findf(x), fy = findf(y);
        fa[fx] = fy;
    }
} dsu;
ll Det(ll n, ll a[N][N])
{
    bool flag = 0; ll res = 1;
    auto Swap = [&] (int x, int y) -> void {
        swap(a[x], a[y]); flag ^= 1;
    };
    for(int i = 1; i <= n; i++)
    {
        for(int j = i + 1; j <= n; j++)
        {
            while(a[j][i])
            {
                ll c = a[i][i] / a[j][i];
                for(int k = i; k <= n; k++)
                    a[i][k] = (a[i][k] - a[j][k] * c) % mod;
                Swap(i, j);
            }
        }
        res = (res * a[i][i]) % mod;
    }
    if(flag) res = -res;
    return (res % mod + mod) % mod;
}
int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    while(m--)
    {
        ll u, v, w;
        cin >> u >> v >> w;
        tot[w].push_back({u, v});
    }
    dsu.init();
    for(auto itm : tot)
    {
        for(auto eg : itm.se)
        {
            int u = dsu.findf(eg.fi), v = dsu.findf(eg.se);
            if(u == v) continue;
            a[u][u]++; a[v][v]++;
            a[u][v]--; a[v][u]--;
        }
        for(auto eg : itm.se)
        {
            int u = dsu.findf(eg.fi), v = dsu.findf(eg.se);
            if(u == v) continue;
            dsu.combine(u, v);
        }        
    }
    for(int i = 1; i < n; i++)
        for(int j = 1; j < n; j++)
            b[i][j] = a[i + 1][j + 1];
    cout << Det(n - 1, b);
    return 0;
}
```
