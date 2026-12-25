感觉挺套路的，但是不知道为什么觉得有点难想到。

以最小生成树为例，如果 $(u,v,L)$ 可能在最小生成树上出现，根据 Kruskal 的算法流程，需要满足：当加入所有边权 $\lt L$ 的边之后，$u,v$ 属于不同的连通块。\
显然此时可以通过 $(u,v,L)$ 将 $u,v$ 连通块合并，最大生成树同理。

回到题目，要求删掉若干条边，使得 $(u,v,L)$ 可能在最小生成树上。\
即在边权全都 $\lt L$ 的图中删除最少的边，使得 $u,v$ 不连通，这可以联想到**最小割**。

于是把 $\lt L$ 的图建出来跑最小割即可。\
对于最大生成树同理，把 $\gt L$ 的图建出来。\
由于 $\lt L$ 和 $\gt L$ 的边集的交集大小为 $0$，所以可以直接根据加法原理，将最小生成树和最大生成树跑出来的最小割相加，即为答案。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e4 + 15, M = 1e6 + 15;
const int INF = 0x3f3f3f;
int n, m;

struct Network_Flow {
    int n, S, T;
    int h[N], e[M], w[M], ne[M], idx = 0;
    void add(int a, int b, int c) { e[idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx++; }
    void addedge(int a, int b, int c) { add(a, b, c), add(b, a, 0); }
    
    int ans;
    
    int d[N], cur[N];
    
    void init(int qwq, int st, int ed) {
        memset(h, -1, sizeof h), idx = 0;
        n = qwq, S = st, T = ed;
        ans = 0;
    }
    
    bool bfs() {
        queue<int> q; while (q.size()) q.pop();
        for (int i = 1; i <= n; i++) d[i] = 0;
        cur[S] = h[S], d[S] = 1, q.push(S);
        while (q.size()) {
            int u = q.front(); q.pop();
            for (int i = h[u]; ~i; i = ne[i]) {
                int v = e[i];
                if (!w[i] || d[v]) continue;
                d[v] = d[u] + 1, cur[v] = h[v];
                q.push(v);
                if (v == T) return 1;
            }
        }
        return 0;
    }
    int dfs(int u, int rest) {
        if (u == T) return rest;
        if (rest == 0) return 0;
        int flow = 0;
        for (int i = cur[u]; ~i; cur[u] = i = ne[i]) {
            int v = e[i];
            if (d[v] != d[u] + 1 || w[i] == 0) continue;
            int now = dfs(v, min(w[i], rest - flow));
            if (now == 0) d[v] = -1;
            else w[i] -= now, w[i ^ 1] += now, flow += now;
            if (flow == rest) break;
        }
        return flow;
    }
    int dinic() { while (bfs()) ans += dfs(S, INF); return ans; }
} G;

struct Edges {
    int u, v, w;
} edge[M];
bool cmp(Edges a, Edges b) { return a.w < b.w; }

int st, ed, L;
int ans1 = 0, ans2 = 0;

int main() {
    scanf("%d%d", &n, &m);
    for (int i = 1; i <= m; i++) scanf("%d%d%d", &edge[i].u, &edge[i].v, &edge[i].w);
    scanf("%d%d%d", &st, &ed, &L);
    sort(edge + 1, edge + 1 + m, cmp);
    
    G.init(n, st, ed);
    for (int i = 1; i <= m; i++) {
        if (edge[i].w >= L) break;
        G.addedge(edge[i].u, edge[i].v, 1);
        G.addedge(edge[i].v, edge[i].u, 1);
    }
    ans1 = G.dinic();
    
    G.init(n, st, ed);
    for (int i = m; i >= 1; i--) {
        if (edge[i].w <= L) break;
        G.addedge(edge[i].u, edge[i].v, 1);
        G.addedge(edge[i].v, edge[i].u, 1);
    }
    ans2 = G.dinic();
    
    printf("%d\n", ans1 + ans2);
    return 0;
}
```
