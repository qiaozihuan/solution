## 题意
给定一张 $n$ 个点 $m$ 条边的图，以及 $k$ 个关键点，求使这 $k$ 个关键点连通的子图的最小边权和。

$n\leq 100, m\leq 500, k\leq 10$。
## 最小斯坦纳树算法
首先答案的子图必然构成一棵树，因为若不是的话可以一直通过删边直到成为一棵树，并且依然连通。

那么我们设 $f_{i,S}$ 表示以 $i$ 为根，使 $S$ 集合内的关键点连通的最小代价。

转移有两个：
* 从节点 $j$ 继承连通性，花费 $w(j,i)$，即 $f_{i,S}\leftarrow f_{j,S}+w(j,i)$。
* 从已经连通的子集转移，即 $f_{i,S}\leftarrow f_{i,T}+f_{i,S-T},T\subset S$。

对于第一种转移，发现其转移式类似最短路松弛操作，可以用 Dijkstra 最短路转移，时间复杂度 $\mathcal O(2^k m\log m)$。

对于第二种转移，枚举子集 $\mathcal O(3^k)$，时间复杂度 $\mathcal O(n3^k)$。

总时间复杂度 $\mathcal O(2^k m\log m+n3^k)$。

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 105, M = (1 << 10) + 5;
struct Node { int v, w; bool operator < (const Node &r) const { return w > r.w; } }; vector <Node> e[N];
int n, m, k, f[N][M]; priority_queue <Node> q;
void dijkstra(int mask) {
    while(!q.empty()) {
        int u = q.top().v; q.pop();
        for(auto x : e[u]) {
            int v = x.v, w = x.w;
            if(f[v][mask] > f[u][mask] + w) {
                f[v][mask] = f[u][mask] + w;
                q.push({v, f[v][mask]});
            }
        }
    }
}
int main() {
    scanf("%d%d%d", &n, &m, &k);
    while(m--) {
        int u, v, w; scanf("%d%d%d", &u, &v, &w);
        e[u].push_back({v, w}); e[v].push_back({u, w});
    }
    memset(f, 0x3f, sizeof(f));
    for(int i = 0; i < k; i++) { int x; scanf("%d", &x); f[x][1<<i] = 0; }
    for(int mask = 0; mask < (1 << k); mask++) {
        for(int i = 1; i <= n; i++) {
            for(int mask2 = mask; mask2; mask2 = (mask2 - 1) & mask)
                f[i][mask] = min(f[i][mask], f[i][mask2] + f[i][mask^mask2]);
            if(f[i][mask] < 0x3f3f3f3f) q.push({i, f[i][mask]});
        }
        dijkstra(mask);
    }
    int ans = INT_MAX;
    for(int i = 1; i <= n; i++) ans = min(ans, f[i][(1<<k)-1]);
    printf("%d\n", ans);
    return 0;
}
```
