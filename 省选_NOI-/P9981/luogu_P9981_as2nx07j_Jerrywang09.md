首先原图是一个 DAG，果断想到拓扑排序，先找到拓扑序。

然后倒序枚举拓扑序上的每个点 $u$。然后找到 $u$ 的走得最长且标签最小的出边，在从这些出边走出的路径中选字典序最小的一条。果断想到倍增哈希。

```cpp
// Title:  Minimum Longest Trip
// Source: USACO23DEC Gold
// Author: Jerrywang
#include <bits/stdc++.h>
#define F first
#define S second
#define pii pair<int, int>
#define ll unsigned long long
#define rep(i, s, t) for(int i=s; i<=t; ++i)
#define debug(x) cerr<<#x<<":"<<x<<endl;
const int N=200010, lg=18, inf=INT_MAX, B=13331;
using namespace std;

int n, m, q[N], hh=1, tt, deg[N];
vector<pii> g[N];
int d[N], to[N][lg+1]; ll pw[N], sum[N], h[N][lg+1];
int main()
{
    #ifdef Jerrywang
    freopen("in.txt", "r", stdin);
    #endif
    scanf("%d%d", &n, &m);
    pw[0]=1; rep(i, 1, n) pw[i]=pw[i-1]*B;
    rep(i, 1, m)
    {
        int u, v, l; scanf("%d%d%d", &u, &v, &l);
        g[u].push_back({v, l}), deg[v]++;
    }
    rep(i, 1, n) if(!deg[i]) q[++tt]=i;
    while(hh<=tt)
    {
        int u=q[hh++];
        for(auto [v,l]:g[u]) if(!--deg[v]) q[++tt]=v;
    }
    for(int i=n; i; i--)
    {
        int u=q[i], mn=inf, w=0;
        for(auto [v,l]:g[u]) d[u]=max(d[u], d[v]+1);
        for(auto [v,l]:g[u]) if(d[u]==d[v]+1) mn=min(mn, l);
        for(auto [v,l]:g[u]) if(d[u]==d[v]+1 && l==mn)
        {
            if(!w) {w=v; continue;}
            int vv=v, ww=w;
            for(int i=lg; i>=0; i--)
            {
                if(to[vv][i] && h[vv][i]==h[ww][i])
                    vv=to[vv][i], ww=to[ww][i];
            }
            if(h[vv][0]<h[ww][0])
                w=v;
        }
        if(g[u].size()) sum[u]=sum[w]+mn;
        to[u][0]=w, h[u][0]=mn;
        rep(i, 1, lg)
            to[u][i]=to[to[u][i-1]][i-1],
            h[u][i]=h[u][i-1]*pw[1<<i-1]+h[to[u][i-1]][i-1];
    }
    rep(i, 1, n) printf("%d %lld\n", d[i], sum[i]);
    
    return 0;
}
```
