## 题意简述

给一棵点权等于编号的树。需要统计无序简单路径 $(x,y)$ 的数量，满足路径上的最小编号和最大编号没有比两个端点“偏出去”太多：

$$
\min\{x,y\}-k_1\le \min P(x,y)\le \max P(x,y)\le \max\{x,y\}+k_2
$$

单点路径一定合法。

## 思路

一看到“统计树上路径”，而且没有修改，比较自然会想到点分治。关键是看一条经过当前分治中心的路径能不能被比较方便地判合法。

设当前点分治中心为 $rt$。对于当前分治连通块里的一个点 $u$，记：

- $id_u=u$；
- $L_u$ 为路径 $rt\to u$ 上的最小编号；
- $R_u$ 为路径 $rt\to u$ 上的最大编号。

如果一条路径 $(x,y)$ 经过 $rt$，并且先假设 $x<y$，那么整条路径的最小值和最大值就是两条到中心路径拼起来：

$$
\min P(x,y)=\min(L_x,L_y),\qquad
\max P(x,y)=\max(R_x,R_y)
$$

原条件就变成：

$$
x-k_1\le \min(L_x,L_y)
$$

以及

$$
\max(R_x,R_y)\le y+k_2
$$

拆开以后，其实就是下面这四个限制：

$$
L_x\ge x-k_1
$$

$$
L_y\ge x-k_1
$$

$$
R_x\le y+k_2
$$

$$
R_y\le y+k_2
$$

这里比较妙的一点是，左边的下界只和较小端点 $x$ 有关，右边的上界只和较大端点 $y$ 有关。于是可以把所有经过当前分治中心的点拿出来，按编号排序，然后扫描较大的端点 $y$，统计有多少较小端点 $x$ 可以和它配对。

对一个固定的 $y$，合法的 $x$ 要满足：

$$
x<y
$$

$$
L_x+k_1\ge x
$$

$$
x\le L_y+k_1
$$

$$
R_x\le y+k_2
$$

另外还需要 $R_y\le y+k_2$，这个直接判断即可。

所以统计时可以这样做：

- 先把所有满足 $L_x+k_1\ge x$ 的点作为候选点；
- 按 $R_x$ 从小到大加入树状数组；
- 扫描当前较大端点 $y$ 时，只加入满足 $R_x\le y+k_2$ 的候选点；
- 在树状数组里查询编号 $x\le \min(y-1,L_y+k_1)$ 的数量。

这样就能在 $O(m \log m)$ 的时间内，统计一个大小为 $m$ 的点集内部所有合法点对。

## 点分治去重

点分治的套路是：当前分治中心 $rt$ 只负责统计路径经过 $rt$ 的点对。

具体做法：

- 把当前连通块内所有点到 $rt$ 的 $L$、$R$ 收集起来，记为 `all`；
- `countPairs(all)` 统计所有经过或不经过 $rt$、但两个端点都在当前连通块内的合法点对；
- 对 $rt$ 的每个未删除儿子子树，单独收集一个 `part`，减去 `countPairs(part)`。

减掉 `part` 是因为两个端点在同一个儿子子树内时，它们的真实路径不经过 $rt$，不能在这一层统计。它们会在后面的递归中被统计到。

单点路径不用进点分治统计，开头直接令答案加上 $n$ 即可。

## 正确性简单说明

对于任意一条非单点路径，它在点分治过程中一定会在某一层第一次被分到不同的儿子子树，或者其中一个端点就是当前分治中心。也就是说，它会且只会在这一层作为“经过当前分治中心”的路径被保留下来。

在这一层中，路径 $(x,y)$ 的最小编号确实是 $\min(L_x,L_y)$，最大编号也确实是 $\max(R_x,R_y)$。上面的四个不等式只是把题目条件在 $x<y$ 的情况下拆开，没有改变含义。`countPairs` 扫描较大端点 $y$，树状数组里维护的正好是满足另外三个限制的较小端点 $x$，所以这一层统计到的点对恰好是所有合法且应在这一层计数的点对。

同一儿子子树内部的点对会被 `countPairs(part)` 减掉，因此不会在错误的分治层被计入。单点路径一开始已经全部加入答案。于是最终答案正确。

## 复杂度

每一层分治中，一个点会被收集和排序常数次。由于点分治深度是 $O(\log n)$，总时间复杂度为：

$$
O(n \log^2 n)
$$

空间复杂度为：

$$
O(n)
$$

答案最大可能达到 $\frac{n(n+1)}{2}$，需要使用 `long long`。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Edge {
    int to, nxt;
};

struct NodeInfo {
    int id, low, high;
};

struct Fenwick {
    int n;
    vector<int> bit;

    Fenwick(int n = 0) {
        init(n);
    }

    void init(int m) {
        n = m;
        bit.assign(n + 1, 0);
    }

    void add(int x, int v) {
        for (; x <= n; x += x & -x) {
            bit[x] += v;
        }
    }

    int query(int x) const {
        int res = 0;
        for (; x > 0; x -= x & -x) {
            res += bit[x];
        }
        return res;
    }
};

int n, k1, k2;
vector<int> head, parentNode, subtreeSize;
vector<Edge> edges;
vector<char> removedCentroid;
long long answer;

void addEdge(int u, int v) {
    edges.push_back({v, head[u]});
    head[u] = (int)edges.size() - 1;
}

int findCentroid(int start) {
    vector<int> order;
    order.reserve(1024);

    vector<int> stk;
    stk.push_back(start);
    parentNode[start] = 0;

    while (!stk.empty()) {
        int u = stk.back();
        stk.pop_back();
        order.push_back(u);

        for (int i = head[u]; i != -1; i = edges[i].nxt) {
            int v = edges[i].to;
            if (removedCentroid[v] || v == parentNode[u]) {
                continue;
            }
            parentNode[v] = u;
            stk.push_back(v);
        }
    }

    int total = (int)order.size();
    int centroid = start;
    int best = total + 1;

    for (int i = total - 1; i >= 0; --i) {
        int u = order[i];
        subtreeSize[u] = 1;
        int maxPart = 0;

        for (int j = head[u]; j != -1; j = edges[j].nxt) {
            int v = edges[j].to;
            if (removedCentroid[v]) {
                continue;
            }
            if (parentNode[v] == u) {
                subtreeSize[u] += subtreeSize[v];
                maxPart = max(maxPart, subtreeSize[v]);
            }
        }

        maxPart = max(maxPart, total - subtreeSize[u]);
        if (maxPart < best) {
            best = maxPart;
            centroid = u;
        }
    }

    return centroid;
}

vector<NodeInfo> collectNodes(int start, int father, int root) {
    struct State {
        int u, fa, low, high;
    };

    vector<NodeInfo> res;
    vector<State> stk;
    stk.push_back({start, father, min(start, root), max(start, root)});

    while (!stk.empty()) {
        State cur = stk.back();
        stk.pop_back();

        res.push_back({cur.u, cur.low, cur.high});

        for (int i = head[cur.u]; i != -1; i = edges[i].nxt) {
            int v = edges[i].to;
            if (v == cur.fa || removedCentroid[v]) {
                continue;
            }
            stk.push_back({v, cur.u, min(cur.low, v), max(cur.high, v)});
        }
    }

    return res;
}

long long countPairs(vector<NodeInfo> &a) {
    int m = (int)a.size();
    if (m <= 1) {
        return 0;
    }

    sort(a.begin(), a.end(), [](const NodeInfo &x, const NodeInfo &y) {
        return x.id < y.id;
    });

    vector<int> ids(m), candidates;
    candidates.reserve(m);

    for (int i = 0; i < m; ++i) {
        ids[i] = a[i].id;
        if (a[i].id <= a[i].low + k1) {
            candidates.push_back(i);
        }
    }

    sort(candidates.begin(), candidates.end(), [&](int x, int y) {
        return a[x].high < a[y].high;
    });

    Fenwick tree(m);
    long long res = 0;
    int ptr = 0;

    for (int i = 0; i < m; ++i) {
        int limitHigh = a[i].id + k2;
        while (ptr < (int)candidates.size() && a[candidates[ptr]].high <= limitHigh) {
            tree.add(candidates[ptr] + 1, 1);
            ++ptr;
        }

        if (a[i].high > limitHigh) {
            continue;
        }

        int limitId = min(a[i].id - 1, a[i].low + k1);
        int pos = upper_bound(ids.begin(), ids.end(), limitId) - ids.begin();
        res += tree.query(pos);
    }

    return res;
}

void solveComponent(int start) {
    int root = findCentroid(start);
    removedCentroid[root] = 1;

    vector<NodeInfo> all;
    all.push_back({root, root, root});

    for (int i = head[root]; i != -1; i = edges[i].nxt) {
        int v = edges[i].to;
        if (removedCentroid[v]) {
            continue;
        }

        vector<NodeInfo> part = collectNodes(v, root, root);
        answer -= countPairs(part);

        all.insert(all.end(), part.begin(), part.end());
    }

    answer += countPairs(all);

    for (int i = head[root]; i != -1; i = edges[i].nxt) {
        int v = edges[i].to;
        if (!removedCentroid[v]) {
            solveComponent(v);
        }
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> k1 >> k2;

    head.assign(n + 1, -1);
    parentNode.assign(n + 1, 0);
    subtreeSize.assign(n + 1, 0);
    removedCentroid.assign(n + 1, 0);
    edges.reserve(2 * max(1, n - 1));

    for (int i = 1; i < n; ++i) {
        int u, v;
        cin >> u >> v;
        addEdge(u, v);
        addEdge(v, u);
    }

    answer = n;
    solveComponent(1);

    cout << answer << '\n';
    return 0;
}
```
:::info[AI 使用说明]
写作完成后，使用 ChatGPT 润色了部分段落表述并优化了代码可读性
:::
