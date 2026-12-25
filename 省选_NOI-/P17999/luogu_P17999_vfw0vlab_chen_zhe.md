该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

从带正权的有向图的顶点 $1$ 走到顶点 $n$。每到一个顶点，应用指定一种出边带有的颜色，行人可以选择任意一条带这种颜色的出边。求最优指路能保证的最短到达时间，无法保证到达时输出 `impossible`。

# 思路

指定一种颜色，相当于一次选中了一整组的出边，而行人决定走组内的哪一条。在同一个起点为每种出现过的颜色建一组。一条多色边会出现在多个组中。设 $d(u)$ 为从 $u$ 出发能保证的最短时间，无法保证到达则记为无穷大。已经在终点时 $d(n)=0$。如果在 $u\ne n$ 时选了某个组 $G$，任一边 $e=(u,v)$ 都可能被选中，必须承担边的用时 $t_e$ 和后续从 $v$ 出发的用时。选这个组所需的最短保证时间就是 $\max_{e=(u,v)\in G}(t_e+d(v))$，因为到达 $v$ 后可以执行从 $v$ 出发的最优指路。应用可以挑颜色，因此 $d(u)$ 是这些组的保证时间的最小值。

要计算一个组的保证时间，必须知道组内每条边的终点答案。如果某个组能给 $u$ 带来有限的最优答案，其中所有终点 $v$ 都满足 $d(v)<d(u)$，因为 $t_e>0$。所以可以从终点沿反图处理，像 Dijkstra 一样优先确定用时小的点。每个组维护尚未处理的边数 `rem`，以及已处理的 $t_e+d(v)$ 的最大值 `mx`。确定一个顶点 $v$ 的答案后，沿反向邻接表找到所有终点为 $v$ 的边与颜色关联，更新相应组的 `mx`，再将 `rem` 减一。`rem` 变成 $0$ 时，这个颜色的保证时间才已知，此时用 `mx` 松弛出发顶点。

堆里每个候选都能达到，因为产生它的组只依赖已经确定的后续答案。组新产生的候选至少为最后处理的那条边的 $t_e+d(v)$，所以它大于当前出堆值 $d(v)$，不会再改小任何已经确定的答案。对同一个点更新候选后，旧的较大记录出堆时直接跳过。

考虑尚未确定且真实答案有限的点中，真实答案最小的一个 $x$。若 $x$ 是终点，堆中已有初值 $0$。否则 $x$ 的某个最优组中的全部终点都比它更早确定。处理完该组的最后一条边时，算法就已经得到 $d(x)$，因此堆顶的有效候选值至多是 $d(x)$。另一方面，该堆顶对应的点尚未确定，其候选值至少是该点的真实答案，而后者至少是 $d(x)$。两侧合起来说明堆顶正好是真实答案，可以确定该点。依次重复，堆耗尽时仍未确定的点便无法保证到达。

代码把每条边的每种颜色分别存成一条记录。先按起点和颜色排序，为连续的同组记录分配组号，再用记录的终点建立反向邻接表。同一组中指向同一终点的多条边也要分别参与最大值与计数。确定 $1$ 号点就能输出答案。由于选择任一有限最优组后，行人每走一步都会到达真实答案更小的点，只需为每个点固定这样一个组即可完成指路。最优路径至多走 $n-1$ 条边，用时与松弛候选值都可以用 `long long` 保存。

# 复杂度分析

设 $L=\sum\ell$ 为排序前拆出的记录数。排序用时 $O(L\log(L+1))$，反图中每条记录最多被处理一次，每个组最多引发一次松弛。堆中总共加入至多 $L+1$ 项，因此总时间复杂度为 $O(n+L\log(L+1))$，空间复杂度为 $O(n+L)$。

# 参考代码

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <limits>
#include <queue>
#include <tuple>
#include <utility>
#include <vector>
using namespace std;

struct Record {
    int u, color, v, t;
};

struct Group {
    int u, rem;
    long long mx;
};

struct Arc {
    int group, t, next;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m, k;
    cin >> n >> m >> k;
    vector<Record> records;
    for (int i = 0; i < m; ++i) {
        int u, v, t, len;
        cin >> u >> v >> t >> len;
        for (int j = 0; j < len; ++j) {
            int color;
            cin >> color;
            records.push_back({u, color, v, t});
        }
    }
    sort(records.begin(), records.end(), [](const Record& a, const Record& b) {
        return tie(a.u, a.color) < tie(b.u, b.color);
    });

    vector<int> head(n + 1, -1);
    vector<Arc> arcs;
    vector<Group> groups;
    arcs.reserve(records.size());
    for (size_t i = 0; i < records.size(); ++i) {
        const auto& [u, color, v, t] = records[i];
        if (i == 0 || u != records[i - 1].u || color != records[i - 1].color) {
            groups.push_back({u, 0, 0});
        }
        ++groups.back().rem;
        int id = static_cast<int>(groups.size()) - 1;
        arcs.push_back({id, t, head[v]});
        head[v] = static_cast<int>(arcs.size()) - 1;
    }

    const long long inf = numeric_limits<long long>::max();
    vector<long long> dis(n + 1, inf);
    using State = pair<long long, int>;
    priority_queue<State, vector<State>, greater<State>> pq;
    dis[n] = 0;
    pq.emplace(0, n);
    while (!pq.empty()) {
        auto [d, v] = pq.top();
        pq.pop();
        if (d != dis[v]) continue;
        if (v == 1) {
            cout << d << '\n';
            return 0;
        }
        for (int i = head[v]; i != -1; i = arcs[i].next) {
            const auto& e = arcs[i];
            auto& g = groups[e.group];
            g.mx = max(g.mx, d + e.t);
            --g.rem;
            // 组内每条边的终点都已确定，此时才得到这个颜色的最坏时间。
            if (g.rem == 0 && g.mx < dis[g.u]) {
                dis[g.u] = g.mx;
                pq.emplace(g.mx, g.u);
            }
        }
    }
    cout << "impossible\n";
}
```
