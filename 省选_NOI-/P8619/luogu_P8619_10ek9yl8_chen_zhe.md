这道题可以用 **最小割** 求解。关键是把“选哪些格子”的最大收益问题，转化为“放弃了多少收益、额外支付了多少费用”的最小损失问题。

对于一个确定的选取方案，围栏的位置也就确定了：相邻两个格子恰好有一个被选中时，它们之间必须建围栏；选中的格子如果紧贴整个网格的外边界，对应的外侧也必须建围栏。由于围栏费用为正，其他位置没有必要建围栏。

设所有正价值格子的价值之和为 $P$。先把 $P$ 看作可以获得的总收益，再考虑实际方案造成的损失：

- 一个正价值格子没有被选中，会损失它的价值。
- 一个负价值格子被选中，会损失它的价值的绝对值。
- 每条必须建立的围栏，还会产生相应费用。

因此，**实际收益等于 $P$ 减去这些损失之和**。下面用最小割统一计算这些损失。

给每个格子建立一个点，再建立源点 $s$ 和汇点 $t$。一个 $s$-$t$ 割会把所有点分成两侧，我们规定：**源点一侧的格子被选中，汇点一侧的格子不被选中**。有向割只统计从源点一侧指向汇点一侧的边，按下面的方式连边即可：

| 对象 | 连边方式 | 何时计入割的容量 |
| --- | --- | --- |
| 价值为 $a>0$ 的格子 $u$ | $s\to u$，容量为 $a$ | $u$ 不被选中，损失这部分正收益 |
| 价值为 $a<0$ 的格子 $u$ | $u\to t$，容量为 $-a$ | $u$ 被选中，承担这部分负收益 |
| 相邻格子 $u,v$ 之间费用为 $w$ 的围栏 | $u\to v$ 和 $v\to u$，容量均为 $w$ | 两个格子的选取状态不同 |
| 格子 $u$ 外侧费用为 $w$ 的边界围栏 | $u\to t$，容量为 $w$ | $u$ 被选中，需要围住外侧 |

内部围栏需要连两个方向的边，因为无法预先确定哪一个格子被选中。两个格子位于割的同侧时，两条边都不计入割；位于不同侧时，**只有从源点一侧指向汇点一侧的那一条边计入割**，因此费用恰好为 $w$，不会变成 $2w$。外边界则可以理解为与一个永远不被选中的区域相邻，所以直接向汇点连边。角落格子的两条外边界分别收费。

这样，对于任意选取方案，把选中的格子放在源点一侧，就能得到一个割；反过来，任意一个割也能确定一个选取方案。设选中的格子集合为 $X$，必须建立的围栏集合为 $F(X)$，则有

$$
\begin{aligned}
\operatorname{cut}(X)
&=\sum_{\substack{u\notin X\\A_u>0}} A_u
+\sum_{\substack{u\in X\\A_u<0}}(-A_u)
+\sum_{e\in F(X)}w_e\\
&=P-\left(\sum_{u\in X}A_u-\sum_{e\in F(X)}w_e\right).
\end{aligned}
$$

括号内就是实际收益。因此割的容量越小，收益越大，答案为 $P-\text{最小割}$。根据最大流最小割定理，用 Dinic 求出最大流后，输出 $P-\text{最大流}$ 即可。整个建模没有限制所选格子的连通性，多个连通块和内部的“洞”都会被自然处理。

读入围栏时，需要注意下标：

- 对于 $B_{i,j}$，当 $i=1$ 或 $i=M+1$ 时，它是上、下外边界；否则连接格子 $(i-1,j)$ 和 $(i,j)$。
- 对于 $C_{i,j}$，当 $j=1$ 或 $j=N+1$ 时，它是左、右外边界；否则连接格子 $(i,j-1)$ 和 $(i,j)$。

另外，负价值格子也有可能因为能节省围栏费用而被选中，不能提前删掉。题目允许不选任何格子，所以答案最小为 $0$；虽然输出格式写的是“正整数”，代码仍应正确输出 $0$。

图中点数为 $V=MN+2$，边数为 $E=O(MN)$。建图的时间、空间复杂度均为 $O(MN)$。Dinic 在一般图上的时间复杂度上界为 $O(V^2E)$，本题代入后为 $O((MN)^3)$；这是一般最坏情况上界，本题采用分层图和当前弧优化处理这个稀疏网络。总空间复杂度为 $O(V+E)=O(MN)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Dinic {
    struct Edge {
        int to, rev;
        long long cap;
    };
    vector<vector<Edge>> g;
    vector<int> level, cur;
    int s, t;

    Dinic(int n, int s, int t) : g(n), level(n), cur(n), s(s), t(t) {}

    void addEdge(int u, int v, long long cap) {
        int a = (int)g[u].size(), b = (int)g[v].size();
        g[u].push_back({v, b, cap});
        g[v].push_back({u, a, 0});
    }

    bool bfs() {
        fill(level.begin(), level.end(), -1);
        queue<int> q;
        level[s] = 0;
        q.push(s);
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            for (const auto &e : g[u]) {
                if (e.cap > 0 && level[e.to] == -1) {
                    level[e.to] = level[u] + 1;
                    q.push(e.to);
                }
            }
        }
        return level[t] != -1;
    }

    // 在分层图中推送流量，cur 避免反复检查已经无用的边。
    long long dfs(int u, long long limit) {
        if (u == t) return limit;
        long long used = 0;
        for (int &i = cur[u]; i < (int)g[u].size(); ++i) {
            Edge &e = g[u][i];
            if (e.cap == 0 || level[e.to] != level[u] + 1) continue;
            long long f = dfs(e.to, min(limit - used, e.cap));
            e.cap -= f;
            g[e.to][e.rev].cap += f;
            used += f;
            if (used == limit) return used;
        }
        return used;
    }

    long long maxflow() {
        long long flow = 0;
        const long long INF = numeric_limits<long long>::max() / 4;
        while (bfs()) {
            fill(cur.begin(), cur.end(), 0);
            flow += dfs(s, INF);
        }
        return flow;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int m, n;
    cin >> m >> n;
    int s = m * n, t = s + 1;
    Dinic dinic(t + 1, s, t);
    auto id = [n](int i, int j) {
        return (i - 1) * n + j - 1;
    };

    long long sum = 0;
    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= n; ++j) {
            int a;
            cin >> a;
            int u = id(i, j);
            if (a > 0) {
                sum += a;
                dinic.addEdge(s, u, a);
            } else if (a < 0) {
                dinic.addEdge(u, t, -a);
            }
        }
    }

    // 内部围栏：两条有向边分别处理两种选取方向。
    auto addFence = [&](int u, int v, int w) {
        dinic.addEdge(u, v, w);
        dinic.addEdge(v, u, w);
    };

    for (int i = 1; i <= m + 1; ++i) {
        for (int j = 1; j <= n; ++j) {
            int w;
            cin >> w;
            if (i == 1) {
                dinic.addEdge(id(1, j), t, w);
            } else if (i == m + 1) {
                dinic.addEdge(id(m, j), t, w);
            } else {
                addFence(id(i - 1, j), id(i, j), w);
            }
        }
    }

    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= n + 1; ++j) {
            int w;
            cin >> w;
            if (j == 1) {
                dinic.addEdge(id(i, 1), t, w);
            } else if (j == n + 1) {
                dinic.addEdge(id(i, n), t, w);
            } else {
                addFence(id(i, j - 1), id(i, j), w);
            }
        }
    }

    cout << sum - dinic.maxflow() << '\n';
    return 0;
}
```
