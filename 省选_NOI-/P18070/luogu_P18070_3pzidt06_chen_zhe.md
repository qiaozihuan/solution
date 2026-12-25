该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

无向图的每个点都有一个海拔。一条路径的代价是路径上最高点和最低点的海拔之差，求从点 $1$ 到点 $2$ 的最小路径代价。

# 思路

给定允许的海拔差 $w$，一条符合要求的路径可以完全放在某个海拔区间 $[l,l+w]$ 内，其中 $l$ 取这条路径的最低海拔。因此只要检查实际出现过的海拔作为 $l$，看看至少一个区间内能否连通点 $1$ 和点 $2$。两个端点也必须落在区间内，所以只检查 $\max(h_1,h_2)-w\le l\le\min(h_1,h_2)$ 的下界。

若为每个 $l$ 单独建图，相邻区间中的公共边会反复处理。换个角度，对每一条边 $uv$，先算它会出现在哪些窗口中。它的两个端点都落在海拔区间内，当且仅当 $\max(h_u,h_v)-w\le l\le\min(h_u,h_v)$。把候选 $l$ 排序后，满足条件的位置构成一段连续下标，可以用二分确定两端。

在线段树上维护这些下标区间。一次区间加入可以拆成若干个完整的线段树结点，边 $uv$ 就记录在这些结点里。递归进入一个结点时，用并查集合并结点记录的边。对于任意叶子，根到该叶子的结点记录了恰好适用于其窗口的全部边，因此并查集能正确判断这个窗口的连通性。在内部结点就已经连通时也可以提早结束，因为当前合并的边在该结点下的所有叶子里都可用。

搜索完一个区间后，要撤销其中加过的边，才可以用原来的并查集处理另一侧。并查集按大小合并，查询根时保留父指针。合并成功时只记录被挂上去的根，这个根仍保存着自己原来的大小。逆序撤销合并时，从其父亲的大小里减去原来的大小，再断开这条父子边，即可恢复合并前的状态。每次进入线段树结点时记下历史记录长度，返回前撤销到这个位置即可。

最后二分答案。一个窗口能容纳路径时，保持下界不变、增大宽度仍能容纳它，判定结果具有单调性。二分的下界为两个端点的海拔差，上界为全图最高和最低海拔之差。

# 复杂度分析

设 $H$ 为全图最高和最低海拔之差。一次判定对每条边做二分并将它加入 $O(\log(n+1))$ 个结点。线段树有 $O(n)$ 个结点，并查集的一次查询或合并花费 $O(\log(n+1))$。计入排序，总时间复杂度为 $O((n+m)\log^2(n+1)\log(H+2))$，空间复杂度为 $O(n+m\log(n+1))$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

class DSU {
    vector<int> fa, siz, history;

public:
    explicit DSU(int n) : fa(n), siz(n, 1) {
        iota(fa.begin(), fa.end(), 0);
    }

    int find(int u) const {
        while (fa[u] != u) {
            u = fa[u];
        }
        return u;
    }

    int save() const {
        return static_cast<int>(history.size());
    }

    void merge(int u, int v) {
        u = find(u);
        v = find(v);
        if (u == v) {
            return;
        }
        if (siz[u] < siz[v]) {
            swap(u, v);
        }
        history.push_back(v);
        fa[v] = u;
        siz[u] += siz[v];
    }

    // 不做路径压缩，因此撤销一次成功合并只需恢复两个根。
    void undo(int version) {
        while (save() > version) {
            int v = history.back();
            history.pop_back();
            siz[fa[v]] -= siz[v];
            fa[v] = v;
        }
    }
};

struct Edge {
    int u, v, high, end;
};

class WindowCheck {
    vector<vector<int>> tree;
    const vector<Edge>& edges;
    DSU dsu;

    void add(int p, int l, int r, int ql, int qr, int id) {
        if (ql <= l && r <= qr) {
            tree[p].push_back(id);
            return;
        }
        int mid = (l + r) / 2;
        if (ql < mid) {
            add(p * 2, l, mid, ql, qr, id);
        }
        if (mid < qr) {
            add(p * 2 + 1, mid, r, ql, qr, id);
        }
    }

    bool dfs(int p, int l, int r) {
        int version = dsu.save();
        for (int id : tree[p]) {
            dsu.merge(edges[id].u, edges[id].v);
        }
        bool ok = dsu.find(0) == dsu.find(1);
        if (!ok && r - l > 1) {
            int mid = (l + r) / 2;
            ok = dfs(p * 2, l, mid) || dfs(p * 2 + 1, mid, r);
        }
        dsu.undo(version);
        return ok;
    }

public:
    WindowCheck(int n, int k, const vector<Edge>& edges)
        : tree(4 * k), edges(edges), dsu(n) {}

    bool check(const vector<int>& low, int start, int width) {
        int k = static_cast<int>(low.size());
        for (int id = 0; id < static_cast<int>(edges.size()); ++id) {
            auto [u, v, high, end] = edges[id];
            int first = static_cast<int>(
                lower_bound(low.begin() + start, low.end(), high - width) - low.begin()
            );
            if (first < end) {
                add(1, start, k, first, end, id);
            }
        }
        return dfs(1, start, k);
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<int> h(n);
    for (int& x : h) {
        cin >> x;
    }
    int lowEnd = min(h[0], h[1]), highEnd = max(h[0], h[1]);
    vector<int> low;
    for (int x : h) {
        if (x <= lowEnd) {
            low.push_back(x);
        }
    }
    sort(low.begin(), low.end());
    low.erase(unique(low.begin(), low.end()), low.end());

    vector<Edge> edges(m);
    for (auto& [u, v, high, end] : edges) {
        cin >> u >> v;
        --u;
        --v;
        high = max(h[u], h[v]);
        end = static_cast<int>(
            upper_bound(low.begin(), low.end(), min(h[u], h[v])) - low.begin()
        );
    }

    int l = highEnd - lowEnd;
    int r = *max_element(h.begin(), h.end()) - low.front();
    while (l < r) {
        int mid = (l + r) / 2;
        int start = static_cast<int>(
            lower_bound(low.begin(), low.end(), highEnd - mid) - low.begin()
        );
        WindowCheck judge(n, static_cast<int>(low.size()), edges);
        if (judge.check(low, start, mid)) {
            r = mid;
        } else {
            l = mid + 1;
        }
    }
    cout << l << '\n';
    return 0;
}
```
