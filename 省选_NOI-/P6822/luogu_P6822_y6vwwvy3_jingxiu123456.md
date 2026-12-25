给定一个 $n$ 个点 $m$ 条边的无向图，经过一个点的费用是进入和离开它的边的权值最大值。

因为权值在边上，所以考虑把所有的边变成一个点，按照题意将这些点相连并再加入两个虚点表示起点和终点。但如果直接将一个点连接的所有边代表的点两两相连，在遇到很多边连接同一点的情况会超时，所以考虑优化掉部分边。

假设分别表示 $i$, $j$, $k$ 的三条边连接在同一点，且边权分别为 $w_i$, $w_j$, $w_k$，且 $w_i<w_j<w_k$。如果从 $i$ 进从 $j$ 出换成从 $i$ 进从 $k$ 出，会多出 $w_k-w_j$ 的费用。如果从 $k$ 进从 $i$ 出换成从 $k$ 进从 $j$ 出，不会多出费用。

所以可以将每条边分为两个点，分在边的两端并连接，权值为原权值，将分在原来点中的新点按照权值排序，连接相邻的连边，大的向小的连边权为 $0$，小的向大的连边权为 $w_i-w_j$。

最后把所有分给 $1$ 的新点与起点连边，权值为原边的原权值。把所有分给 $n$ 的新点与终点连边，权值为 $0$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
struct node{int a , b ;};
bool operator < (node x,node y){return x.b>y.b;}
int n , m , x , y , z , dis[400005] ;
vector<node>g[400005],v[400005];
bool f[400005] ;
void dij()
{
    memset(dis,0x3f,sizeof(dis));
    priority_queue<node>pq;
    pq.push({0,0});
    dis[0]=0;
    while (!pq.empty())
    {
        int t = pq.top().a ;
        pq.pop();
        if (f[t])continue;
        f[t]=1;
        for ( auto i : g[t] )
        {
            if (dis[i.a]>dis[t]+i.b)
            {
                dis[i.a]=dis[t]+i.b;
                pq.push({i.a,dis[i.a]});
            }
        }
    }
}
signed main()
{
    cin >> n >> m ;
    for ( int i = 1 ; i <= m ; i ++ )
    {
        cin >> x >> y >> z ;
        v[x].push_back({i*2,z});
        v[y].push_back({i*2-1,z});
        g[i*2-1].push_back({i*2,z});
        g[i*2].push_back({i*2-1,z});
    }
    for ( int i = 1 ; i <= n ; i ++ )
    {
        sort(v[i].begin(),v[i].end());
        for ( int j = 1 ; j < v[i].size() ; j ++ )
        {
            node x = v[i][j-1] , y = v[i][j] ;
            g[x.a].push_back({y.a,0});
            g[y.a].push_back({x.a,x.b-y.b});
        }
    }
    for ( auto i : v[1] )g[0].push_back({i.a,i.b});
    for ( auto i : v[n] )g[i.a].push_back({2*m+1,0});
    dij();
    cout << dis[2*m+1] ;
    return 0;
}
```
