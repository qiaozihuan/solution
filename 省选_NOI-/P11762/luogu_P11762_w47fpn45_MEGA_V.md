## 题目描述
有一个 $n$ 个点 $m$ 条边的无向图，你可以从起点 $s$ 走不超过 $k$ 步，经过的边可以删除也可以不删除。最终使得这张图变成一棵 $n$ 个点的树。求方案。

**数据范围（对于 $100\%$ 的数据）**：$n \le 10^3$， $m \le \frac{n(n-1)}{2}$，$k \ge n + m$。

## 思路
如果图是欧拉图，那么很显然可以搜出一棵生成树，然后跑欧拉回路删掉非树边即可，这样走的步数 $\le m$ 一定可以过。

考虑将原图变成欧拉图，每条边可以经过多次，假设第 $i$ 条边经过 $x$ 次，那么我们可以将这条边拆成 $x$ 条相同的边。只要所有的 $x$ 都是偶数，那么我们构造的图一定是一个 $\le n + m - 1$ 条边的欧拉图。我们就可以在走 $\le n + m - 1$ 步完成要求。

我们考虑使用递推的方式（从孩子到父亲）将图建成欧拉图，如果这个孩子的度数为奇数，那么我们直接连一条孩子到父亲的边。这样递推后一定可以变成一个欧拉图。

最后我们找出欧拉回路，方案的路径即为欧拉回路的路径。方案的路径上的边是否保留，如果树边就保留，否则删除即可。

## Code 
::::success[$AC~Code$]
[$AC$ 记录](https://www.luogu.com.cn/record/234066142)

**解释:**
- $ecnt$ 表示建边后的总边数。
- $\{u, oeid, eid\}$ 分别表示连向的节点编号，这条边一开始是哪条边分裂而来的，这条边的编号。
- $tedge_e$ 表示第 $e$ 条边是否是树边（这个树是我们搜索出来的树）。
- $blocked_e$ 表示第 $e$ 条边最终是否删除。
- $x_u$ 为**当前弧优化**的数组。

**优化：**
- 在使用 `Hierholzer` 算法时可以使用**当前弧优化**，因为边经过一次就不会经过第二次，避免重复访问。
- `push_back()` 可以换成 `emplace_back()`。

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using pii = pair<int, int>;
const int N = (int)1e3 + 5, M = (int)1e6 + 5;

struct Edge {
    int u, oeid, eid;
};
int n, m, k, s, ecnt = 0;
int deg[N], vis[N], tedge[M], flag[M], blocked[M], x[N];
vector<Edge> G[N];
vector<pii> ans;

void dfs(int u) {
    vector<Edge> tmp;
    vis[u] = 1;
    for (auto [v, oeid, eid] : G[u]) {
        if (vis[v] || eid > m) continue;

        dfs(v);
        tedge[oeid] = 1; // 是树边

        if (deg[v] & 1) { // 度为奇数，变为偶数
            deg[u]++;
            deg[v]++;
            tmp.emplace_back((Edge){v, oeid, ++ecnt});
            G[v].emplace_back((Edge){u, oeid, ecnt});
        }
    }

    for (auto edge : tmp) G[u].emplace_back(edge);
}
void hier(int u) {
    for (int i = x[u]; i < G[u].size(); i = ++x[u]) {
        int v = G[u][i].u, oeid = G[u][i].oeid, eid = G[u][i].eid;
        if (flag[eid]) continue;
        flag[eid] = true;

        hier(v);
        ans.emplace_back((pii){oeid, 1});
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m >> k >> s;
    ecnt = m;
    for (int i = 1; i <= m; i++) {
        int u, v;
        cin >> u >> v;
        G[u].emplace_back((Edge){v, i, i});
        G[v].emplace_back((Edge){u, i, i});
        deg[u]++;
        deg[v]++;
    }
    dfs(s); // 递推
    hier(s); // 跑欧拉回路

    reverse(ans.begin(), ans.end());
    for (int i = ans.size() - 1; i >= 0; i--) {
        int id = ans[i].first;
        if (tedge[id]) continue; // 不删树边
        if (blocked[id]) continue; // 删过的边不再删
        ans[i].second = 0;
        blocked[id] = 1;
    }

    cout << ans.size() << "\n";
    for (auto [u, op] : ans) {
        cout << u << " " << op << "\n";
    }

    return 0;
}
```
::::
