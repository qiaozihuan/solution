蒟蒻的第一篇题解。思路来源：leiaxiwo。

一道图论题，给了一张图，我们要在大图中维护一个小图，大图只保留这些边后任意两点间的最短路长度不变同时费用和最小。

这是一道有重边的题，我们先想办法处理重边，显然我们可以仿照 tarjan 的办法，对边上进行异或运算，若值为 1 则说明需要特殊处理。我们可以令 $x→y$ 之间有最优的集为 $p$，对于边集中的单个边 $p _ {i}$ 令其端点为 $u→v$ 我们删掉这条边。

 $u→v$ 的最短路，若最短路值不变或更小则说明这么改变可取。

我们可以把价值排序，我们取价值最大的删去就是最优解。若两个点不联通我们直接加入边，两个点有多个联通的边，我们需要删去价值最大的那个边，然后按上述方法处理。



```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m;
struct node {
    int u, v, l, p;
    bool operator<(node p2) {
        if(l != p2.l) return l < p2.l;
        return p < p2.p;
    }
} a[2004];
vector<pair<int, int> > g[3242];
int dis[3252];
int vis[3252];
priority_queue<pair<int, int> > pq;
int length(int x, int y) {
    for(int i = 1; i <= n; i++) dis[i] = 1e9+3, vis[i] = 0;
    dis[x] = 0;
    pq.push((pair<int, int>){0, x});
    while(!pq.empty()) {
        int u = pq.top().second;
        pq.pop();
        if(vis[u]) continue;
        int v;
        for(int i = 0; i < g[u].size(); i++) {
            v = g[u][i].first;
            int w = g[u][i].second;
            if(dis[u] + w < dis[v]) {
                dis[v] = dis[u] + w;
                pq.push((pair<int, int>){-dis[v], v});
            }
        }
    }
    return dis[y];
}
int main() {
    cin >> n >> m;
    for(int i = 1; i <= m; i++) {
        cin >> a[i].u >> a[i].v >> a[i].l >> a[i].p;
    }
    sort(a + 1, a + m + 1);
    int u, v, l, p;
    long long ans = 0;
    for(int i = 1; i <= m; i++) {
        u = a[i].u, v = a[i].v, l = a[i].l, p = a[i].p;
        if(length(u, v) > l) ans += p, g[u].push_back((pair<int, int>){v, l}),
            g[v].push_back((pair<int, int>){u, l});
    }
    cout << ans << endl;
    return 0;
}

```
点个赞吧。
