该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

路口和路段组成一张已经画在平面上的简单无向图，任意路口至少连接三条路段。求最短简单环的长度。

# 思路

每个连通块里都一定有长度至多为 $5$ 的环。任取一个连通块单独看，记它有 $N$ 个点、$M$ 条边、$F$ 个面。最小度数至少为 $3$，所以 $3N\le 2M$。由欧拉公式，计入无界面的总面数为 $F=2-N+M\ge 2+M/3$。每条边的两侧合计给面边界贡献 $2$，所以各面的边界长度之和为 $2M$。若每个面的边界长度都至少为 $6$，就需要 $F\le M/3$，与前面的下界矛盾。

取一个边界长度不超过 $5$ 的面。沿边界走一圈得到一条闭合走法，其中可能重复经过一些点。在一个路口要贴着面继续走，会转向环绕这个路口排列的下一条边。路口有至少三条边，因此不会沿刚走过的边原路返回。从这条闭合走法中截取最短的一段闭合走法，它的内部没有重复点。图中没有自环，这段走法也没有立即折返，所以它是长度至少为 $3$ 的简单环。由此，检测完三元环和四元环，若两个都不存在，答案就是 $5$。

直接枚举无向路径时，有些路口的度数可能很大。给边定向后，只沿箭头枚举，就可以控制每一步的选择数。任何简单平面图的子图仍是简单平面图，至少有三个点时，边数至多为点数的三倍减六，所以总有度不超过 $5$ 的点。点数更少时，度数自然也不超过 $5$。据此依次删除当前度不超过 $5$ 的点，让每条边指向较晚被删的端点。定向后的边都沿同一删点顺序前进，每个点最多有五条出边。维护一个待删除队列即可，每个点在初始度不超过 $5$ 或度数第一次降到 $5$ 时入队。

看一个三元环或四元环，只考虑环上的边。最先被删的点有两条朝外的环边，是这个环上的一个源点。如果只有一个源点，沿它的两条出边分别顺着箭头走，必定会在同一点汇合。否则两条路会停在不同的汇点，中间那段环边上就会出现另一个源点。这样，三元环由一条一步路径和一条两步路径拼成。四元环可以由一步与三步的路径拼成，也可以由两条两步路径拼成。

枚举起点，先标记一步能到达的点，再枚举两步和三步路径。两步路径到了一个已标记的点，就找到了三元环。三步路径到了已标记的点，或两条不同的两步路径到了同一个点，就找到了四元环。前一种四元环中，三步路径沿删点顺序前进，四个点互不相同。后一种四元环中，两条路径起点和终点相同，中间点必然不同。

环上的两个源点不能相邻。因此三元环至多有一个源点，四元环可以有两个相对的源点。四元环的另外两个点都必须是这两个源点各自的出邻点。枚举每个点的出邻点对，将其中编号较小的点作为桶编号，把另一个点放进这个桶。同一源点的出邻点对只枚举一次，因此某个桶里出现重复值，就找到了两个不同的源点共用一对出邻点。

# 复杂度分析

记图的点数为 $n$，边数为 $m$。定向过程中每条边只处理常数次。从每个点枚举长度至多为 $3$ 的有向路径所需时间为 $O(5^3)$，枚举出邻点对和分桶也只需常数次操作。时间复杂度为 $O(n+m)$，空间复杂度为 $O(n+m)$。

# 参考代码

```cpp
#include <algorithm>
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

// 按删点顺序给边定向，使所有点的出度至多为 5。
vector<vector<int>> orient(const vector<vector<int>>& g) {
    int n = static_cast<int>(g.size());
    vector<int> deg(n);
    vector<vector<int>> out(n);
    queue<int> q;
    for (int u = 0; u < n; ++u) {
        deg[u] = static_cast<int>(g[u].size());
        if (deg[u] <= 5) {
            q.push(u);
        }
    }
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        deg[u] = -1;
        for (int v : g[u]) {
            if (deg[v] >= 0) {
                out[u].push_back(v);
                if (--deg[v] == 5) {
                    q.push(v);
                }
            }
        }
    }
    return out;
}

int girth(const vector<vector<int>>& out) {
    int n = static_cast<int>(out.size());
    // 用源点编号作为时间戳，避免每次枚举源点时清空标记。
    vector<int> one(n, -1), two(n, -1);
    bool has4 = false;
    for (int u = 0; u < n; ++u) {
        for (int v : out[u]) {
            one[v] = u;
        }
        for (int v : out[u]) {
            for (int w : out[v]) {
                if (one[w] == u) {
                    return 3;
                }
                if (two[w] == u) {
                    has4 = true;
                }
                two[w] = u;
                for (int t : out[w]) {
                    if (one[t] == u) {
                        has4 = true;
                    }
                }
            }
        }
    }
    if (has4) {
        return 4;
    }

    // 每个源点对同一个无序点对最多插入一次。
    vector<vector<int>> pairs(n);
    for (const auto& adj : out) {
        int d = static_cast<int>(adj.size());
        for (int i = 0; i < d; ++i) {
            for (int j = i + 1; j < d; ++j) {
                int a = min(adj[i], adj[j]);
                int b = max(adj[i], adj[j]);
                pairs[a].push_back(b);
            }
        }
    }
    vector<int> seen(n, -1);
    for (int a = 0; a < n; ++a) {
        for (int b : pairs[a]) {
            if (seen[b] == a) {
                return 4;
            }
            seen[b] = a;
        }
    }
    return 5;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    for (int i = 0; i < n; ++i) {
        int x, y;
        cin >> x >> y;
    }
    vector<vector<int>> g(n);
    for (int i = 0; i < m; ++i) {
        int a, b;
        cin >> a >> b;
        --a;
        --b;
        g[a].push_back(b);
        g[b].push_back(a);
    }
    cout << girth(orient(g)) << '\n';
    return 0;
}
```
