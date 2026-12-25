## [P3530 FES-Festival](https://www.luogu.com.cn/problem/P3530)

### 前言

一道差分约束好题，是典型的差分约束思想题，与一般的差分约束实现方式不大相同，值得一做。

### 分析

注意到，如果有多种不同的情况当且仅当其约束关系形成一条环，换言之即在一个强连通分量中时。因为如果不在一个强连通分量之中，那么其赋值仅存在一个约束条件，赋值是由上一个决定的。

我们对于某一个强连通分量的可能的权即是其中互相的最短路的最大值 $+1$，因为我们不难发现其最短路即是其差值的可能数目，也就是未知量取值的值域的两端。那么同一个强连通分量的相互的最短路的最大值也就是可能的解的最大值。

考虑什么时候无解，比较显然的是，如果一个点取不了任意一值即无解，也就是其到自己的最短路小于 $0$。

实现就是用 Floyd 和 Tarjan 就行了。

### 代码

```c++
#include<bits/stdc++.h>
using namespace std;

const int N = 6e2 + 10;

struct node
{
    int v, w;
};

int n, m1, m2;

int answer;

int stamp;

int timestamp;

int dfn[N], low[N], vis[N];

int scc[N];

int ans[N];

stack<int> now;

int dis[N][N];

void tarjan(int u)
{
    dfn[u] = low[u] = ++timestamp;
    vis[u] = true;
    now.push(u);
    for (int v = 1; v <= n; v++)
    {
        if (dis[u][v] > 1) continue;
        if (!dfn[v]) 
        {
            tarjan(v);
            low[u] = min(low[u], low[v]);
        }
        if (vis[v]) low[u] = min(low[u], dfn[v]);
    }
    if (dfn[u] == low[u])
    {
        ++stamp;
        int cur;
        do
        {
            cur = now.top();
            now.pop();
            vis[cur] = 0;
            scc[cur] = stamp;
        }
        while(cur != u);
    }
}

int main()
{
    memset(dis, 0x3f, sizeof(dis));
    cin >> n >> m1 >> m2;
    for (int i = 1, u, v; i <= m1; i++)
    {
        cin >> u >> v;
        dis[u][v] = min(dis[u][v], 1);
        dis[v][u] = min(dis[v][u], -1);
    }
    for (int i = 1, u, v; i <= m2; i++)
    {
        cin >> u >> v;
        dis[v][u] = min(dis[v][u], 0);
    }
    for (int i = 1; i <= n; i++) dis[i][i] = 0;
    for (int i = 1; i <= n; i++)
        if (!dfn[i]) tarjan(i);
    for (int k = 1; k <= n; k++)
        for (int i = 1; i <= n; i++)
            if (scc[i] == scc[k] && dis[i][k] != 0x3f3f3f3f)
            for (int j = 1; j <= n; j++) if (scc[i] == scc[j])
                dis[i][j] = min(dis[i][j], dis[i][k] + dis[k][j]);
    for (int i = 1; i <= n; i++)
    {
        if (dis[i][i] < 0)
        {
            cout << "NIE";
            return 0;
        }
        for (int j = 1; j <= n; j++)
            if (scc[i] == scc[j]) ans[scc[i]] = max(ans[scc[i]], dis[i][j] + 1);
    }
    for (int i = 1; i <= n; i++) answer += ans[i];
    cout << answer;
    return 0;
}
```
