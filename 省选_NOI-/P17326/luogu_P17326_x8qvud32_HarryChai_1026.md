## 题解：P17326 [ICPC 2018 Nanjing R] Magic Potion

### 题目简述

有 $n$ 名英雄和 $m$ 只怪物，第 $i$ 名英雄只能消灭集合 $M_i$ 中的**恰好一只**怪物。此外，有 $k$ 瓶魔法药水，每瓶药水可以使**一位**英雄额外多消灭一只怪物，但每位英雄最多只能喝一瓶药水。求最多能消灭的怪物总数。

---

### 解题思路

这是一个典型的二分图匹配问题，但加入了“药水”这一额外资源。我们可以用最大流来建模，并利用一个中间节点来控制药水的分配。

- 每位英雄原本最多匹配 1 只怪物（基础能力）。
- 药水可以让英雄额外匹配 1 只怪物，但英雄的总匹配数不超过 2。
- 每瓶药水只能给一位英雄，且每位英雄最多使用一瓶。

因此，我们需要在普通二分图匹配的基础上，再给每个英雄增加一个“潜在的第二条匹配边”，而这些额外的边必须从总共 $k$ 瓶药水中分配。

---

### 建图方式

1. **节点编号**
   - 源点 $S = 0$
   - 药水节点 $P = 1$
   - 英雄节点：$2 \sim n+1$（即 $2 + i$，$0 \le i < n$）
   - 怪物节点：$n+2 \sim n+m+1$（即 $2 + n + j$，$0 \le j < m$）
   - 汇点 $T = n + m + 2$
   - 总节点数 $T + 1$

2. **连边**
   - 源点 → 英雄：容量为 $1$，表示每个英雄初始可杀一只怪物。
   - 源点 → 药水节点：容量为 $k$，表示总共 $k$ 瓶药水。
   - 药水节点 → 每个英雄：容量为 $1$，表示每位英雄至多使用一瓶药水（即多杀一只怪物）。
   - 英雄 → 对应怪物：容量为 $1$，表示该英雄可以杀死该怪物。
   - 怪物 → 汇点：容量为 $1$，表示每只怪物最多被杀死一次。

3. **求最大流**：从 $S$ 到 $T$ 的最大流就是最多能杀死的怪物数量。

---

### 正确性证明

- 每个英雄的流量来源有两个：
  - 直接从 $S$ 流入，代表基础匹配（至多 $1$）。
  - 经过 $P$ 流入，代表药水强化的额外匹配（至多 $1$）。
- 因为 $P \to$ 英雄 的容量为 $1$，所以每个英雄最多获得一瓶药水。
- 英雄 → 怪物 的容量为 $1$，保证每个英雄对同一只怪物最多匹配一次。
- 怪物 → $T$ 容量为 $1$，保证每只怪物最多被匹配一次。
- 所有流量必然从 $S$ 出发，最终流向 $T$，因此最大流的值就是满足所有限制的最大匹配数。

---

### 复杂度分析

- 节点数 $V = n + m + 3 \le 1003$。
- 边数：
  - $S \to$ 英雄：$n$ 条
  - $S \to P$：$1$ 条
  - $P \to$ 英雄：$n$ 条
  - 英雄 → 怪物：总数为 $\sum t_i \le n \cdot m \le 250000$
  - 怪物 → $T$：$m$ 条
  - 再加上反向边，总边数约为 $2 \times (2n + m + \sum t_i + 1) \le 2 \times (1000 + 500 + 250000) \approx 503000$。
- 使用 Dinic 算法，时间复杂度 $O(E \sqrt{V})$ 在实际数据中表现很好，足以通过。

---

::::success[代码]

```cpp
#include <bits/stdc++.h>
using namespace std;
struct Edge
{
    int to , rev , cap;
};
class Dinic
{
public:
    int n;
    vector<vector<Edge>> g;
    vector<int> level , it;
    Dinic(int n) : n(n) , g(n) , level(n) , it(n) {}
    void addEdge(int v , int to , int cap) {
        Edge a{to , (int)g[to].size() , cap};
        Edge b{v , (int)g[v].size() , 0};
        g[v].push_back(a);
        g[to].push_back(b);
    }
    bool bfs(int s , int t)
    {
        fill(level.begin() , level.end() , -1);
        queue<int> q;
        level[s] = 0;
        q.push(s);
        while (!q.empty())
        {
            int v = q.front();
            q.pop();
            for (const auto &e : g[v])
            {
                if (e.cap > 0 && level[e.to] == -1)
                {
                    level[e.to] = level[v] + 1;
                    q.push(e.to);
                }
            }
        }
        return level[t] != -1;
    }
    int dfs(int v , int t , int f)
    {
        if (v == t) return f;
        for (int &i = it[v] ; i < (int)g[v].size() ; i++)
        {
            Edge &e = g[v][i];
            if (e.cap > 0 && level[e.to] == level[v] + 1)
            {
                int ret = dfs(e.to , t , min(f , e.cap));
                if (ret > 0)
                {
                    e.cap -= ret;
                    g[e.to][e.rev].cap += ret;
                    return ret;
                }
            }
        }
        return 0;
    }
    int maxFlow(int s , int t)
    {
        int flow = 0;
        const int INF = 1e9;
        while (bfs(s , t))
        {
            fill(it.begin() , it.end() , 0);
            while (1)
            {
                int f = dfs(s , t , INF);
                if (!f) break;
                flow += f;
            }
        }
        return flow;
    }
};
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int n , m , k;
    cin >> n >> m >> k;
    int S = 0;
    int P = 1;
    int T = n + m + 2;
    Dinic din(T + 1);
    din.addEdge(S , P , k);
    for (int i = 0 ; i < n ; i++)
    {
        int hero = 2 + i;
        din.addEdge(S , hero , 1);
        din.addEdge(P , hero , 1);
        int t;
        cin >> t;
        while (t--)
        {
            int monster;
            cin >> monster;
            monster--;
            int monsterNode = 2 + n + monster;
            din.addEdge(hero , monsterNode , 1);
        }
    }
    for (int i = 0; i < m; i++)
    {
        int monsterNode = 2 + n + i;
        din.addEdge(monsterNode , T , 1);
    }
    cout << din.maxFlow(S , T) << endl;
    return 0;
}
```


::::

---

### 注意事项

- $k$ 最大为 $500$，但源点到药水节点的容量可以设 $k$，即使 $k > n$ 也没关系，因为药水节点到每个英雄的容量只有 $1$，总流量最多 $n$。
- 节点编号从 $0$ 开始，记得分配足够的空间（$T+1$）。

本题的核心就是将“药水”也作为流量的一部分进行分配，通过中间节点控制资源的上限，从而转化为标准的最大流问题。
