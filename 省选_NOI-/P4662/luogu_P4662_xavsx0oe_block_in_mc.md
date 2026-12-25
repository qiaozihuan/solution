## 题目大意

给出一个无向图，每个点拥有一个点权，找到一个点集满足所有从 $a$ 到 $b$ 的路径都经过点集中的至少一个点（点集中可以含有 $a$ 和 $b$ ），并使得点集中的点点权和最小。你需要输出任意一种方案下点集中的所有点。

## 解题思路

目的是让 $a$ 与 $b$ 不连通，很容易看出是最小割问题，只不过边权变为了点权。考虑拆点：对于每一个点 $p$，将点 $p$ 拆为 $p_1,p_2$ 两点，所有终点是 $p$ 的边连到 $p_1$ 上，所有起点是 $p$ 的边连到 $p_2$ 上，容量均为 $\inf$；并在 $p_1$ 与 $p_2$ 间连边，容量为 $c$。这样割掉 $p_1,p_2$ 间的边就相当于删去了点 $p$。建图后跑最小割即可。

值得注意的是，这样建图的终点应为 $b_2$，而不是 $b_1$。否则你就会获得 $98$ 分的好成绩。

输出方案时，从源点出发 DFS 遍历残余流量不为 $0$ 的边（即没有被割去的边），标记所能到达的点，即为 $a$ 所在的那部分图。对于每一个点 $p$，若 $p_1$ 被标记且 $p_2$ 没有被标记，则点 $p$ 被删去。

AC 代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 10000, M = 100000;
struct edge { int st, ed, v; } e[M];
vector<int> g[N];
int n, m, s, t, u, v, w, cnt = -1, pre[N], minf[N], vis[N];
long long ans;
void add(int st, int ed, int v) {
    e[++cnt] = {st, ed, v};
    g[st].push_back(cnt);
    e[++cnt] = {ed, st, 0};
    g[ed].push_back(cnt);
}
bool bfs() {
    memset(minf, 0, sizeof minf);
    queue<int> q; q.push(s);
    minf[s] = 0x3f3f3f3f;
    while (!q.empty()) {
        int p = q.front(); q.pop();
        for (int id : g[p]) {
            edge ed = e[id];
            if (minf[ed.ed] || ed.v == 0) continue;
            pre[ed.ed] = id;
            minf[ed.ed] = min(minf[ed.st], ed.v);
            q.push(ed.ed);
        }
        if (minf[t]) break;
    }
    return minf[t];
}
void EK() {
    while (bfs()) {
        for (int p = t; p != s; p = e[pre[p]].st) {
            e[pre[p]].v -= minf[t];
            e[pre[p] ^ 1].v += minf[t];
        }
        ans += minf[t];
    }
}
void dfs(int p) {
    vis[p] = 1;
    for (int id : g[p])
        if (!vis[e[id].ed] && e[id].v)
            dfs(e[id].ed);
}
int main() {
    scanf("%d%d%d%d", &n, &m, &s, &t);
    t = t + n;
    for (int i = 1; i <= n; i++) {
        scanf("%d", &w);
        add(i, i + n, w);
        add(i + n, i, w);
    }
    for (int i = 1; i <= m; i++) {
        scanf("%d%d", &u, &v);
        add(u + n, v, 0x3f3f3f3f);
        add(v + n, u, 0x3f3f3f3f);
    }
    EK();
    dfs(s);
    for (int i = 1; i <= n; i++)
        if (vis[i] != vis[i + n])
            printf("%d ", i);
    return 0;
}
```
