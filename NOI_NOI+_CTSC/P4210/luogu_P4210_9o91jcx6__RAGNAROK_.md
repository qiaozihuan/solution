## [题目传送门](https://www.luogu.com.cn/problem/P4210)

这是一篇 ISAP 题解。

### 题意简述

将一个国家分成两个国家，求分割城市和公路连接最大价值。

### 分析

求“归属”“划分”这一类题目属于经典的**最小割**问题，根据**最大流最小割定理**，实际上是求解**最大流**，难点在于建图。

### 建图

首先建立源汇点 $S, T$ 并建一条 $S$ 与点 $1$ 的边和一条点 $n$ 与 $T$ 的边作为两方阵营，这两条边容量都为 $\infty$，因为这两条边是不能割的。然后城市与阵营之间建立流量为 $va, vb$ 的**双向边**，接下来是重点：我们需要通过**虚点**来建立关于道路的价值边，为了保证**流量守恒**，其容量为 $\frac{ea}{2}+\frac{eb}{2}+ec$。为了防止做除法时向下取整，我们将所有的 $va, vb, ea, eb, ec$ 都翻倍，因此总和为：

$$
\begin{aligned}
\frac{\sum_{i = 2}^{n - 1} 2 \times va_i + \sum_{i = 2}^{n - 1} 2 \times vb_i + \sum_{i = 1}^{m} 2 \times ea_i + \sum_{i = 1}^{m} 2 \times eb_i}{2}
\end{aligned}
$$

最后减去最小割即可。

即所有价值和（$ec$ 为代价）减去最小割（最大流）。

ISAP 实现时不要忘记将新创建的汇点加入总点数 $n$，源点为 $0$ 不用加。同样，虚点也不加，因为它其实是在城市点上的。

AC 代码：

```cpp
#include <bits/stdc++.h>

#define int long long


using namespace std;

const int V = 1e5 + 10, E = 1e6 + 10, INF = 1e18;
int n, m, s, t, head[V], dep[V], cur[V], gap[V], cnt, sum, tot;
struct Edge {
    int to, nxt, flw;
};
vector<Edge> node(E);
void add(int st, int ed, int fw) {
    node[cnt].to = ed;
    node[cnt].nxt = head[st];
    node[cnt].flw = fw;
    head[st] = cnt++;
}
void init() {
    memset(dep, -1, (n + 1) * sizeof(int));
    memcpy(cur, head, (n + 1) * sizeof(int));
}
queue<int> q;
void bfs() {
    int top, pnt;
    q.push(t), dep[t] = 0, gap[0]++;
    while (!q.empty()) {
        top = q.front();
        q.pop();
        for (int i = head[top]; i != -1; i = node[i].nxt) {
            pnt = node[i].to;
            if (dep[pnt] == -1) {
                dep[pnt] = dep[top] + 1;
                gap[dep[pnt]]++;
                q.push(pnt);
            }
        }
    }
}
int dfs(int u, int flow) {
    if (u == t || !flow)
        return flow;
    int used = 0, wei = 0;
    for (int i = cur[u]; i != -1; i = node[i].nxt) {
        cur[u] = i;
        if (dep[node[i].to] + 1 == dep[u] && node[i].flw > 0) {
            wei = dfs(node[i].to, min(flow - used, node[i].flw));
            if (wei) {
                node[i].flw -= wei;
                node[i ^ 1].flw += wei;
                used += wei;
            }
        }
        if (flow == used)
            return used;
    }
    if (flow > used) {
        gap[dep[u]]--;
        if (!gap[dep[u]])
            dep[s] = n + 1;
        gap[++dep[u]]++;
    }
    return used;
}
int ISAP() {
    init(), bfs();
    while (dep[s] <= n) {
        sum += dfs(s, INF);
        memcpy(cur, head, (n + 1) * sizeof(int));
    }
    return sum;
}
signed main() {
	
    ios :: sync_with_stdio(false);
    cin >> n >> m;
    s = 0, t = n + 1; //建立超源汇
    memset(head, -1, (n + 1) * sizeof(int));
    add (s, 1, INF), add (n, t, INF);
	for (int i = 2, va; i < n; i++) {
		cin >> va;
		va <<= 1; //价值翻倍
		tot += va;
		add (s, i, va), add (i, s, 0);//记得建反边
	}   
	for (int i = 2, vb; i < n; i++) {
		cin >> vb;
		vb <<= 1;
		tot += vb;
		add (i, t, vb), add (t, i, 0);
	} 
	for (int i = 1, x, y, ea, eb, ec; i <= m; i++) {
		cin >> x >> y >> ea >> eb >> ec;
		ea <<= 1, eb <<= 1, ec <<= 1;
		tot = tot + ea + eb;
		add (x, y, (ea / 2 + eb / 2 + ec)), add (y, x, (ea / 2 + eb / 2 + ec));
		add (s, x, ea / 2), add (x, s, 0);
		add (s, y, ea / 2), add (y, s, 0);
		add (x, t, eb / 2), add (t, x, 0);
		add (y, t, eb / 2), add (t, y, 0);
	}
	cout << (tot - ISAP()) / 2; //答案为总值减最小割
    return 0;
}
```
求过。
