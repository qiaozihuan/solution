该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

给相识关系构成的无向图染至多三种颜色，同一条边的两端必须异色。保证存在一名度数至多为 $15$ 的 CEO，以及至多 $8$ 名与 CEO 相识的人力资源经理。除这些人外，每个顶点至少和其中一人相邻。求任一合法染色或报告无解。

# 思路

如果预先给 CEO 和所有人力资源经理染色，每个还没染色的人就至少能排除一种颜色。只剩两种选择的点可以用 2-SAT 处理。因此，第一步是在图里找出这样一小组需要预染色的人。只要这组人满足覆盖条件，就可以用它做枚举，不需要恢复真实的人事安排。

枚举度数 $d\le 15$ 的中心 $c$。$c$ 本人及其邻居已经被 $c$ 覆盖，先标记这些点。给 $c$ 的邻居编号 $0,\ldots,d-1$，遍历他们的邻接表，用掩码 $a_v$ 记录每个尚未覆盖的点 $v$ 认识其中哪些人。现在要从这 $d$ 人里留至多 $8$ 人，使每个这样的 $v$ 至少认识一位留下的人。

用掩码 $t$ 表示被排除的人。若 $a_v$ 是 $t$ 的子集，则 $v$ 认识的人全被排除，$t$ 就不可用。先把每个这样的 $a_v$ 标为非法，再依次处理每一位，把该位为 $0$ 的掩码上的非法标记传给只在这一位上改成 $1$ 的掩码。这样恰好标记所有包含某个 $a_v$ 的掩码。剩下的掩码都满足覆盖条件，只需再检查留下的人数。若某个 $a_v=0$，本次中心直接跳过。题目的保证使我们一定能找到一组。

固定 $c$ 的颜色为 $1$。它选中的邻居只能染 $2$ 或 $3$，所以至多枚举 $2^8$ 种。把已经确定颜色的点放进队列。每取出一个点，就删除其邻居的同色选项，删到零种说明这一枚举无解，删到一种则把新确定的点入队。每次删色都由一条实际的边推出，且覆盖条件保证传播完成后没有顶点还保留三种颜色。

对仍有两种选择的点，令两个选项对应同一布尔变量的正反文字。若一条边的两端都能选某种颜色，找到代表各自选这一色的文字 $x,y$，加入约束 $\lnot x\lor\lnot y$，即 $x\to\lnot y$ 和 $y\to\lnot x$。与已确定顶点相连的边已经通过传播处理。于是蕴含图的解和这一枚举下的合法染色一一对应，可用强连通分量求出任意一组解。任意合法染色交换颜色编号后都能让 $c$ 染 $1$，所以至少会被一次枚举覆盖，所有枚举失败才能输出 `Impossible`。

# 复杂度分析

设中心的最大度数为 $D=15$，选出的邻居数上限为 $B=8$。每个中心至多扫描 $D$ 份邻接表，并在 $2^D$ 个掩码上做 $D$ 轮传播。每种预染色的删色和 2-SAT 都是线性的。总时间复杂度为 $O(nD(n+2^D)+2^B(n+m))$，空间复杂度为 $O(n+m+2^D)$。

# 参考代码

预染色后转为 2-SAT 的做法参考赛方讲解。[官方题解幻灯片](https://github.com/icpc/ncpc-web/releases/download/ncpc2023-data/ncpc23slides.pdf)

```cpp
#include <bits/stdc++.h>
using namespace std;

struct TwoSat {
    vector<vector<int>> g, rg;
    vector<int> order, scc;
    vector<bool> vis;

    explicit TwoSat(int n) : g(2 * n), rg(2 * n), scc(2 * n, -1), vis(2 * n) {}

    void imply(int u, int v) {
        g[u].push_back(v);
        rg[v].push_back(u);
    }

    // 这两个文字不能同时为真。
    void forbid(int u, int v) {
        imply(u, v ^ 1);
        imply(v, u ^ 1);
    }

    void dfs(int u) {
        vis[u] = true;
        for (int v : g[u]) {
            if (!vis[v]) dfs(v);
        }
        order.push_back(u);
    }

    void dfs_rev(int u, int id) {
        scc[u] = id;
        for (int v : rg[u]) {
            if (scc[v] == -1) dfs_rev(v, id);
        }
    }

    bool solve() {
        for (int u = 0; u < (int)g.size(); ++u) {
            if (!vis[u]) dfs(u);
        }
        int id = 0;
        for (auto i = order.rbegin(); i != order.rend(); ++i) {
            if (scc[*i] == -1) dfs_rev(*i, id++);
        }
        for (int u = 0; u < (int)g.size(); u += 2) {
            if (scc[u] == scc[u + 1]) return false;
        }
        return true;
    }
};

// 检查中心 c 能否与至多八个邻居一起覆盖全图。
bool find_cover(int c, const vector<vector<int>>& g, vector<int>& chosen) {
    int d = g[c].size();
    if (d > 15 || d == 0) return false;
    vector<int> mask(g.size());
    vector<bool> covered(g.size());
    covered[c] = true;
    for (int j = 0; j < d; ++j) {
        int u = g[c][j];
        covered[u] = true;
        for (int v : g[u]) mask[v] |= 1 << j;
    }

    vector<unsigned char> bad(1 << d);
    for (int v = 0; v < (int)g.size(); ++v) {
        if (covered[v]) continue;
        if (mask[v] == 0) return false;
        bad[mask[v]] = 1;
    }
    for (int b = 1; b < (1 << d); b <<= 1) {
        for (int l = 0; l < (1 << d); l += 2 * b) {
            for (int i = l; i < l + b; ++i) bad[i + b] |= bad[i];
        }
    }
    // t 表示未进入覆盖集合的邻居。
    for (int t = 0; t < (1 << d); ++t) {
        if (bad[t] || d - __builtin_popcount(t) > 8) continue;
        for (int j = 0; j < d; ++j) {
            if (!(t >> j & 1)) chosen.push_back(g[c][j]);
        }
        return true;
    }
    return false;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<vector<int>> g(n);
    vector<pair<int, int>> edges;
    for (int i = 0; i < m; ++i) {
        int u, v;
        cin >> u >> v;
        --u;
        --v;
        g[u].push_back(v);
        g[v].push_back(u);
        edges.emplace_back(u, v);
    }

    int c = 0;
    vector<int> chosen;
    while (c < n && !find_cover(c, g, chosen)) ++c;
    if (c == n) {
        cout << "Impossible\n";
        return 0;
    }

    for (int pick = 0; pick < (1 << chosen.size()); ++pick) {
        vector<int> col(n, 7), que = {c};
        col[c] = 1;
        for (int j = 0; j < (int)chosen.size(); ++j) {
            int u = chosen[j];
            col[u] = (pick >> j & 1) ? 4 : 2;
            que.push_back(u);
        }

        bool ok = true;
        for (size_t i = 0; i < que.size() && ok; ++i) {
            int u = que[i];
            for (int v : g[u]) {
                if (!(col[v] & col[u])) continue;
                col[v] ^= col[u];
                if (col[v] == 0) {
                    ok = false;
                    break;
                }
                if ((col[v] & (col[v] - 1)) == 0) que.push_back(v);
            }
        }
        if (!ok) continue;

        vector<int> var(n, -1), low(n);
        int vars = 0;
        for (int u = 0; u < n; ++u) {
            if ((col[u] & (col[u] - 1)) == 0) continue;
            var[u] = vars++;
            low[u] = col[u] & -col[u];
        }
        TwoSat sat(vars);
        for (auto [u, v] : edges) {
            if (var[u] == -1 || var[v] == -1) continue;
            int common = col[u] & col[v];
            for (int b = 1; b <= 4; b <<= 1) {
                if (common & b) {
                    sat.forbid(2 * var[u] + (b != low[u]),
                               2 * var[v] + (b != low[v]));
                }
            }
        }
        if (!sat.solve()) continue;
        for (int u = 0; u < n; ++u) {
            int b = col[u];
            if (var[u] != -1) {
                int lit = 2 * var[u];
                b = sat.scc[lit] > sat.scc[lit + 1] ? low[u] : (col[u] ^ low[u]);
            }
            cout << __builtin_ctz(b) + 1 << (u + 1 == n ? '\n' : ' ');
        }
        return 0;
    }
    cout << "Impossible\n";
    return 0;
}
```
