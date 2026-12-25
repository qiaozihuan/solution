## 思路
考虑记 $G_i$ 表示仅保留编号为 $1$ 到 $i$ 的点以及它们之间的边所得的子图。容易发现若 $i<j$，则 $G_i$ 是 $G_j$ 的子图。

对于一次询问，我们在 $G_s$ 中行走时显然不会改变路径的权值，而一旦走出去，就肯定会使权值增加 $1$。既然反正都要增加，那肯定是走到与 $G_s$ 中 $s$ 所在连通块相邻的点中，编号最大的那一个点啦。

也就是说，我们可以花费 $1$ 点代价扩充这张图，直到 $s$ 与 $t$ 联通。不妨记上一段所提的“编号最大点”为 $ex_s$。

再考虑扩充到何时 $s$ 与 $t$ 才联通？这再经典不过了，取 $\max(u,v)$ 为边 $(u,v)$ 的边权，记 $d$ 为 $s$ 与 $t$ 之间所有路径中，路径权值最大值最小的那个（即最小瓶颈路）的权值。那么只要扩充到最大点比 $d$ 大即可。

最小瓶颈路十分简单，Kruskal 重构树即可解决。

如果将每个点 $x$ 与 $ex_x$ 连边，即可得到一个森林，对图的一次扩充，即为向上跳一下。直接在该树上进行倍增即可找到最少扩充次数。

时间复杂度 $O(n\log n)$。

## 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

const int maxn = 2e5 + 5;

vector<int> V[maxn];
int fa[maxn], sz[maxn], mx[maxn], nd[maxn];
int lc[maxn << 1], rc[maxn << 1], up[maxn << 1], val[maxn << 1], tot = 0;
int jp1[maxn << 1][25], jp2[maxn << 1][25], lg[maxn << 1], dep[maxn << 1];

int find(int x){
    if(fa[x] == x) return x;
    return fa[x] = find(fa[x]);
}
void merge(int x, int y){
    int w = max(x, y);
    x = find(x), y = find(y);
    if(x == y) return;
    if(sz[x] < sz[y]) swap(x, y);
    tot ++, lc[tot] = nd[x], rc[tot] = nd[y], up[nd[x]] = up[nd[y]] = tot, val[tot] = w;
    sz[x] += sz[y], fa[y] = x, mx[x] = max(mx[x], mx[y]);
    nd[x] = tot;
}
void dfs(int x, int f){
    dep[x] = dep[f] + 1;
    if(lc[x]) dfs(lc[x], x);
    if(rc[x]) dfs(rc[x], x);
}
int LCA(int u, int v){
    if(dep[u] < dep[v]) swap(u, v);
    int d = dep[u] - dep[v];
    for(int i = lg[d]; i >= 0; i --) if((d >> i) & 1) u = jp1[u][i];
    if(u == v) return u;
    for(int i = lg[dep[u]]; i >= 0; i --) if(jp1[u][i] != jp1[v][i]) u = jp1[u][i], v = jp1[v][i];
    return up[u];
}

int main(){
    int n, m, q;
    scanf("%d %d %d", &n, &m, &q);
    for(int i = 1; i <= n; i ++) fa[i] = i, nd[i] = i, sz[i] = 1;
    for(int i = 1; i <= m; i ++){
        int u, v;
        scanf("%d %d", &u, &v);
        V[u].push_back(v), V[v].push_back(u);
        mx[u] = max(mx[u], v), mx[v] = max(mx[v], u);
    }
    tot = n;
    for(int x = 1; x <= n; x ++){
        for(int i = 0; i < V[x].size(); i ++){
            int j = V[x][i];
            if(j < x) merge(j, x);
        }
        if(mx[find(x)] > x) jp2[x][0] = mx[find(x)];
    }
    for(int i = 1; i <= tot; i ++) jp1[i][0] = up[i], lg[i] = i > 1 ? lg[i >> 1] + 1 : 0;
    for(int j = 1; j <= lg[tot]; j ++) for(int i = 1; i <= tot; i ++) jp1[i][j] = jp1[jp1[i][j - 1]][j - 1];
    for(int j = 1; j <= lg[n]; j ++) for(int i = 1; i <= n; i ++) jp2[i][j] = jp2[jp2[i][j - 1]][j - 1];
    for(int i = 1; i <= n; i ++) if(find(i) == i) dfs(nd[find(i)], 0);
    while(q --){
        int u, v;
        scanf("%d %d", &u, &v);
        int l = LCA(u, v), w = val[l], ans = 1;
        if(u >= w){
            printf("1\n");
            continue;
        }
        for(int i = lg[n]; i >= 0; i --) if(jp2[u][i] && jp2[u][i] < w) u = jp2[u][i], ans += 1 << i;
        printf("%d\n", ans + 1);
    }
    return 0;
}
```
