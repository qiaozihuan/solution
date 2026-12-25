### 思路

在树上遍历全部顶点时，起点到终点的路径可以只走一遍，其他边都必须往返，而且这种走法可以构造出来。因此树上的答案是 $2(N-1)$ 减去直径。加一条边以后会出现唯一的环，我们按“是否用到环上的所有边”分类，看看能比树上多省下多少路程。

如果有一条环边没用到，实际行走的图仍是一棵树。设删去的原树边为 $e$，它把原树分成两块，两块直径分别为 $d_1,d_2$。新增边可以连接这两条直径的端点，使新树拥有长度 $d_1+d_2+1$ 的路径；反过来，任何跨越新增边的路径，在两块内的长度分别不超过这两个直径。因此这一类最优值为 $2N-3-\max_e(d_1+d_2)$。完全不使用新增边也已被覆盖：在原树的一条直径上切开一条边，两侧直径之和至少为原直径减一，所以这一类的结果不会比原树遍历更差。

接下来考虑环边全部使用。删除所有环边，把起终点分别归到相应的环顶点。如果对应的是两个不同的环顶点，连接它们的两段环弧中，一段走一遍，另一段至少走两遍；在后一段里删去一条边，仍能遍历所有顶点，还能少走两步。所以最优解若真的需要走完整个环，起终点一定属于同一棵附属树。这时环走一圈，起终点间路径走一遍，其余边走两遍，长度为 $2N-1-E$，其中 $E$ 是“原树中用于闭合成环的路径”和“起终点路径”的长度之和。

这两条原树路径不能共用边。如果它们连顶点都不共用，直接用新增边连接两条路径的端点，再删去它们之间的一条原树边，就能得到第一类方案，并且再节省两步。因此只需额外考虑两条路径在一个点相交的情况。它们的边分布在这个点的至多四个邻接方向上，每个方向都应尽量走远。于是对每个顶点，取四个方向的最长距离之和，缺少的方向补零；设所有顶点的最大和为 $H$，这一类给出的候选值就是 $2N-1-H$。四条分支可以两两配成两条路径，其中一条闭合成环，另一条作为起终点路径，所以下界可以达到；只有一两个有效方向的退化值则会被第一类答案覆盖。

两类数据都能用换根 DP 在线性时间内算出。第一次 DFS 记录向下最长距离和子树直径；第二次 DFS 补出经过父亲方向的最长距离，以及子树外部分的直径。向某个孩子传递信息时，父侧直径要么完整位于某个其他方向，要么经过当前点并使用两条最长的其他分支。保留前四大分支长度、前两大方向内部直径，就能在常数时间内排除当前孩子并完成转移。每条父子边用“孩子子树直径加父侧直径”更新第一类，每个点用四条最长分支更新第二类，最后输出两者的较小值。

### 复杂度分析

每条边在两次 DFS 中各处理常数次；每个点只需取常数个最大值，代码中的 `partial_sort` 也只排序前四项或前两项。因此每组测试时间复杂度为 $O(N)$，空间复杂度为 $O(N)$，包含递归栈。多组测试总时间为 $O(\sum N)$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<vector<int>> g;
vector<int> h, diam, uph, updiam;
int bestSplit, bestArms;

void dfs1(int u, int fa) {
    int first = 0, second = 0;
    for (int v : g[u]) if (v != fa) {
        dfs1(v, u);
        diam[u] = max(diam[u], diam[v]);
        int x = h[v] + 1;
        if (x > first) { second = first; first = x; }
        else second = max(second, x);
    }
    h[u] = first;
    diam[u] = max(diam[u], first + second);
}

void dfs2(int u, int fa) {
    vector<pair<int, int>> arms, ds;
    arms.push_back({0, -1});
    arms.push_back({0, -2});
    if (fa) arms.push_back({uph[u], fa});
    ds.push_back({updiam[u], fa});
    ds.push_back({0, -1});
    for (int v : g[u]) if (v != fa) {
        arms.push_back({h[v] + 1, v});
        ds.push_back({diam[v], v});
    }
    // 只保留前四条最长分支、前两个子树直径，避免高次数点排序。
    int take = min(4, (int)arms.size());
    partial_sort(arms.begin(), arms.begin() + take, arms.end(), greater<pair<int, int>>());
    partial_sort(ds.begin(), ds.begin() + min(2, (int)ds.size()), ds.end(), greater<pair<int, int>>());
    int total = 0;
    for (int i = 0; i < take; ++i) total += arms[i].first;
    bestArms = max(bestArms, total);
    for (int v : g[u]) if (v != fa) {
        int first = 0, second = 0, got = 0;
        for (int i = 0; i < take; ++i) if (arms[i].second != v) {
            if (got == 0) first = arms[i].first;
            else if (got == 1) second = arms[i].first;
            ++got;
        }
        uph[v] = first + 1;
        int otherDiam = ds[0].second == v ? ds[1].first : ds[0].first;
        updiam[v] = max(otherDiam, first + second);
        bestSplit = max(bestSplit, diam[v] + updiam[v]);
        dfs2(v, u);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t;
    cin >> t;
    while (t--) {
        int n;
        cin >> n;
        g.assign(n + 1, {});
        h.assign(n + 1, 0);
        diam.assign(n + 1, 0);
        uph.assign(n + 1, 0);
        updiam.assign(n + 1, 0);
        for (int i = 1, u, v; i < n; ++i) {
            cin >> u >> v;
            g[u].push_back(v);
            g[v].push_back(u);
        }
        bestSplit = bestArms = 0;
        dfs1(1, 0);
        dfs2(1, 0);
        cout << min(2 * n - 3 - bestSplit, 2 * n - 1 - bestArms) << '\n';
    }
}
```
