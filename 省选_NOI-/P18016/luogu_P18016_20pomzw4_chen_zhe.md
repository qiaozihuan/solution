该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给每支商队分配一个无限的 $01$ 序列，$1$ 表示往海侧避让。第 $(u,v,t)$ 条预言要求商队 $u$ 和 $v$ 的序列前 $t$ 位相同，第 $t+1$ 位不同。判定能否满足所有预言。如果能，求所有序列的 $1$ 的总数的最小值。

# 思路

先看某一轮避让。这一轮的方向只能是山崖侧或海侧，一条预言在这一轮也只有三种可能的作用。两支商队还没错开，就必须同向避让。它们恰好在本轮错开，就必须异向避让。它们已经错开，预言便不再约束这一轮。每种约束都只涉及本轮的两个取值，于是可以逐轮求最少有多少支商队选海侧，最后把结果加起来。

只要一轮没有要求异向的预言，就能让所有商队都选山崖侧。因此只需要处理某条预言恰好在这一轮错开的轮次，也就是每个不同的 $t$ 对应的第 $t+1$ 轮。对这些轮次从后往前做。处理第 $t+1$ 轮时，所有 $t'>t$ 的预言都要求两端取值相等。这部分预言可以用并查集合并，随着轮次往前移，只会再增加相等约束。

并查集中的一整块商队必须选同一侧。把块缩成一个点，权值设为这一块的商队数。用当前组的预言在缩点间连边，要求每条边的两端颜色相反。自环和奇环都会在二染色时引发冲突，对应原题无解。若一个有边的连通块可以染色，选定任意一个点的颜色就确定了其余点的颜色。两种合法染法只是互换颜色，因此把两种颜色各自的点权求和，让权值较小的一边选海侧，就能使这部分商队的风险最小。没有接到任何边的缩点可以整块选山崖侧。

代码将预言按 $t$ 降序排序，逐组建图、染色，再清空本组用到的点。组内商队对直到染色结束才合并，因为更早的轮次要求它们同向，但当前轮要求它们异向。若每组都能染色，把所有轮次各自最优的取值拼起来就是一组合法策略，其总风险等于各轮最小风险之和。

# 复杂度分析

设 $n$ 为商队数，$m$ 为预言数。排序耗时 $O(m\log(m+1))$，并查集操作耗时 $O(m\alpha(n))$，其中 $\alpha$ 为反阿克曼函数。临时图只初始化和清空本组边的端点，所有组的建图和染色共耗时 $O(m)$。总时间复杂度为 $O(n+m\log(m+1)+m\alpha(n))$，空间复杂度为 $O(n+m)$。

# 参考代码

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <vector>
using namespace std;

struct Dsu {
    vector<int> fa, siz;

    explicit Dsu(int n) : fa(n), siz(n, 1) {
        iota(fa.begin(), fa.end(), 0);
    }

    int find(int u) {
        if (fa[u] != u) fa[u] = find(fa[u]);
        return fa[u];
    }

    void merge(int u, int v) {
        u = find(u);
        v = find(v);
        if (u == v) return;
        if (siz[u] < siz[v]) swap(u, v);
        fa[v] = u;
        siz[u] += siz[v];
    }
};

struct Edge {
    int u, v, t;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<Edge> edges(m);
    for (auto &[u, v, t] : edges) {
        cin >> u >> v >> t;
        --u;
        --v;
    }
    sort(edges.begin(), edges.end(), [](const Edge &a, const Edge &b) {
        return a.t > b.t;
    });

    Dsu dsu(n);
    vector<vector<int>> g(n);
    vector<int> color(n, -1), touched, que;
    long long ans = 0;
    for (int l = 0, r; l < m; l = r) {
        r = l + 1;
        while (r < m && edges[r].t == edges[l].t) ++r;

        // 本组要求第 t+1 位不同。只有更大的 t 已纳入并查集。
        touched.clear();
        for (int i = l; i < r; ++i) {
            int u = dsu.find(edges[i].u), v = dsu.find(edges[i].v);
            if (g[u].empty()) touched.push_back(u);
            g[u].push_back(v);
            if (g[v].empty()) touched.push_back(v);
            g[v].push_back(u);
        }
        for (int s : touched) {
            if (color[s] != -1) continue;
            int sum[2] = {};
            que.clear();
            que.push_back(s);
            color[s] = 0;
            for (size_t i = 0; i < que.size(); ++i) {
                int u = que[i];
                sum[color[u]] += dsu.siz[u];
                for (int v : g[u]) {
                    if (color[v] == color[u]) {
                        cout << "impossible\n";
                        return 0;
                    }
                    if (color[v] == -1) {
                        color[v] = color[u] ^ 1;
                        que.push_back(v);
                    }
                }
            }
            ans += min(sum[0], sum[1]);
        }
        for (int u : touched) {
            g[u].clear();
            color[u] = -1;
        }
        for (int i = l; i < r; ++i) dsu.merge(edges[i].u, edges[i].v);
    }
    cout << "possible\n" << ans << '\n';
}
```
