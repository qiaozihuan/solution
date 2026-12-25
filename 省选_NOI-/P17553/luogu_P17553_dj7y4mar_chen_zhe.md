### 思路

删去树 $A$ 的一条边 $(u,v)$ 后，图会分成两个连通块。因此，从 $B$ 换来的边必须连接这两个块，才能让 $A$ 恢复为树。另一方面，在 $B$ 中加入 $(u,v)$ 只会产生一个环，换出的边必须位于原来的 $u$ 到 $v$ 路径上，才能把这个环断开。把 $A$ 的两个连通块染成两种颜色，问题就变成：在 $B$ 的这条路径上，找到一条端点异色的边。

先把两棵树都以 $1$ 为根。在 $A$ 中，删去父子边后的一个连通块就是子节点的子树，它对应 DFS 序中的连续区间，所以可以在 $O(1)$ 时间内判断某点属于哪一块。在 $B$ 中，预处理倍增祖先和深度。令 $w=\operatorname{LCA}_B(u,v)$，由于 $u,v$ 颜色不同，它们中恰有一个与 $w$ 异色。选这个端点为 $cur$，只在它到祖先 $w$ 的链上找答案就够了。

普通地二分路径位置，需要每次再倍增找中点，容易多出一个对数。这里直接按倍增长度缩短范围。维护 $cur$ 以及一个正整数 $dist$，保证 $cur$ 与其向上 $dist$ 步的祖先颜色不同。按 $j$ 从大到小枚举，若 $2^j<dist$，就检查 $mid=fa[cur][j]$：如果它与 $cur$ 同色，将下端点改为 $mid$，并令 $dist\gets dist-2^j$；否则保留下端点，令 $dist\gets2^j$。两种情况都只保留两端异色的一段链，不要求中间颜色单调。

这个过程为什么只需一轮倍增？处理第 $j$ 位前，范围长度至多为 $2^{j+1}$。如果长度已经不超过 $2^j$，直接跳过；否则检查后，无论保留上段还是下段，长度都变成不超过 $2^j$。因此处理完第零位后，范围恰好只剩一条边，即 $cur$ 到父亲的边。它位于 $B$ 的 $u$ 到 $v$ 路径上，且两端属于 $A$ 的不同连通块，输出其输入编号就同时满足两棵树的要求。所有查询只读取原树预处理信息，没有真正修改树，符合操作独立的题意。

### 复杂度分析

两棵树的 DFS 与倍增预处理需要 $O(N\log N)$ 时间和空间。每条边先查询一次最近公共祖先，再执行一轮倍增，各需 $O(\log N)$ 时间。因此总时间复杂度为 $O(N\log N)$，空间复杂度为 $O(N\log N)$，包含递归栈。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, timer;
vector<vector<pair<int, int>>> a, b;
vector<int> tin, tout, dep, edge;
vector<array<int, 19>> fa;

void dfsA(int u, int p) {
    tin[u] = ++timer;
    for (auto [v, id] : a[u]) if (v != p) dfsA(v, u);
    tout[u] = timer;
}

void dfsB(int u, int p) {
    fa[u][0] = p;
    for (int j = 1; j < 19; ++j) fa[u][j] = fa[fa[u][j - 1]][j - 1];
    for (auto [v, id] : b[u]) if (v != p) {
        dep[v] = dep[u] + 1;
        edge[v] = id;
        dfsB(v, u);
    }
}

int jump(int u, int d) {
    for (int j = 0; j < 19; ++j) if (d >> j & 1) u = fa[u][j];
    return u;
}

int lca(int u, int v) {
    if (dep[u] < dep[v]) swap(u, v);
    u = jump(u, dep[u] - dep[v]);
    if (u == v) return u;
    for (int j = 18; j >= 0; --j) if (fa[u][j] != fa[v][j]) {
        u = fa[u][j];
        v = fa[v][j];
    }
    return fa[u][0];
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    a.resize(n + 1);
    b.resize(n + 1);
    tin.resize(n + 1);
    tout.resize(n + 1);
    dep.resize(n + 1);
    edge.resize(n + 1);
    fa.resize(n + 1);
    vector<pair<int, int>> es(n - 1);
    for (int i = 0; i < n - 1; ++i) {
        auto &[u, v] = es[i];
        cin >> u >> v;
        a[u].push_back({v, i + 1});
        a[v].push_back({u, i + 1});
    }
    for (int i = 1, u, v; i < n; ++i) {
        cin >> u >> v;
        b[u].push_back({v, i});
        b[v].push_back({u, i});
    }
    dfsA(1, 0);
    dfsB(1, 0);
    for (auto [u, v] : es) {
        int sub = tin[u] < tin[v] ? v : u;
        auto inside = [&](int x) { return tin[sub] <= tin[x] && tin[x] <= tout[sub]; };
        int w = lca(u, v);
        int cur = inside(u) != inside(w) ? u : v;
        int dist = dep[cur] - dep[w];
        bool color = inside(cur);
        // cur 与其 dist 级祖先异色；颜色无须单调。
        for (int j = 18; j >= 0; --j) if ((1 << j) < dist) {
            int mid = fa[cur][j];
            if (inside(mid) == color) {
                cur = mid;
                dist -= 1 << j;
            } else {
                dist = 1 << j;
            }
        }
        cout << edge[cur] << '\n';
    }
}
```
