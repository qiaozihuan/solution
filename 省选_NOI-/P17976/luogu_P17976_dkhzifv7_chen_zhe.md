该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给 $n$ 块多米诺骨牌的两端编号。同一个号码最多出现两次，而每一端都必须与另一块骨牌上同号的一端相邻。求任意合法编号方案，或判断无解。

# 思路

考虑其中一端写下的号码。为了让这一端有同号邻居，这个号码必须恰好出现两次，两次出现的位置还须相邻并分属不同骨牌。于是可以先把所有端点配成对，最后给每对写上一个不同的号码。这样得到的每个号码正好出现两次，两端也互为同号邻居，因此配对和题目要求等价。

每个已占据的方格对应一个点，能配对的两个点之间连边。网格中相邻方格的坐标和奇偶性相反，所以按 $x+y$ 的奇偶性把点分为两部，就得到了二分图。每块骨牌覆盖一奇一偶两个方格，故两部各有 $n$ 个点。建图时用有序映射从坐标查找端点，枚举偶数方格的四个邻居，遇到同一块骨牌的另一端便跳过。

接下来用 Hopcroft–Karp 算法找完美匹配。增广路连接一对尚未匹配的左右端点，并在未匹配边和匹配边之间交替。交换路上两类边的状态后，两端都得到配对，中间点仍各有一个配对对象，因此匹配数增加 $1$。

每一轮 BFS 从所有未匹配的左部点出发。沿一条边走到右部点时，如果它已经匹配，就沿匹配边回到左部，把这两步合并成一次层次转移。遇到未匹配的右部点则到达同一个虚拟终点。DFS 沿着恰好增加一层的转移寻找最短增广路，用当前弧在本轮跳过已经排除的边。BFS 无法到达虚拟终点时，根据增广路定理，已有匹配达到最大。

如果匹配数为 $n$，图中的所有端点均已配对。按左部点的顺序给每条匹配边分配从 $0$ 到 $n-1$ 的号码，再按原骨牌及其两端在输入中的顺序输出。匹配数不足 $n$ 时无解。

# 复杂度分析

每个点的四邻中已有一个位置属于同一块骨牌，所以度数至多为 $3$，图中共 $O(n)$ 条边。用有序映射查找坐标耗时 $O(n\log n)$，Hopcroft–Karp 算法耗时 $O(n\sqrt n)$。总时间复杂度为 $O(n\sqrt n)$，空间复杂度为 $O(n)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Matching {
    int nil;
    vector<vector<int>> adj;
    vector<int> left, mate, dis, ptr;

    Matching(int n) : nil(n), adj(n), mate(n + 1, n), dis(n + 1), ptr(n) {}

    // 给增广路上的左部点分层，nil 表示到达一个未匹配的右部点。
    bool bfs() {
        const int inf = nil + 1;
        fill(dis.begin(), dis.end(), inf);
        queue<int> q;
        for (int u : left) {
            if (mate[u] == nil) {
                dis[u] = 0;
                q.push(u);
            }
        }
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            if (dis[u] >= dis[nil]) continue;
            for (int v : adj[u]) {
                int w = mate[v];
                if (dis[w] != inf) continue;
                dis[w] = dis[u] + 1;
                if (w != nil) q.push(w);
            }
        }
        return dis[nil] != inf;
    }

    // 沿当前的层次图增广，回溯时更新匹配关系。
    bool dfs(int u) {
        if (u == nil) return true;
        for (int &i = ptr[u]; i < int(adj[u].size()); ++i) {
            int v = adj[u][i], w = mate[v];
            if (dis[w] == dis[u] + 1 && dfs(w)) {
                mate[u] = v;
                mate[v] = u;
                return true;
            }
        }
        return false;
    }

    int solve() {
        int count = 0;
        while (bfs()) {
            fill(ptr.begin(), ptr.end(), 0);
            for (int u : left) {
                if (mate[u] == nil && dfs(u)) ++count;
            }
        }
        return count;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<pair<int, int>> cell(2 * n);
    map<pair<int, int>, int> id;
    for (int u = 0; u < 2 * n; ++u) {
        auto &[x, y] = cell[u];
        cin >> x >> y;
        id[cell[u]] = u;
    }
    const int dx[] = {1, -1, 0, 0}, dy[] = {0, 0, 1, -1};
    Matching match(2 * n);
    for (int u = 0; u < 2 * n; ++u) {
        auto [x, y] = cell[u];
        if ((x + y) % 2 != 0) continue;
        match.left.push_back(u);
        for (int d = 0; d < 4; ++d) {
            auto it = id.find({x + dx[d], y + dy[d]});
            if (it != id.end() && it->second / 2 != u / 2)
                match.adj[u].push_back(it->second);
        }
    }

    if (match.solve() != n) {
        cout << "impossible\n";
        return 0;
    }
    vector<int> label(2 * n);
    int next = 0;
    for (int u : match.left) {
        label[u] = next;
        label[match.mate[u]] = next;
        ++next;
    }
    for (int i = 0; i < n; ++i)
        cout << label[2 * i] << ' ' << label[2 * i + 1] << '\n';
}
```
