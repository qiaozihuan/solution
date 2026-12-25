本题解为 ChatGPT-5.5 根据官方标程代码生成，管理组已经核验代码正确无误。

# 题意简述

从 $0$ 号点出发做 BFS，设点 $u$ 的 BFS 层数为 $d_u$。点 $u$ 上的 Nuko 亚种就是 $d_u$。

现在要从 $A$ 到 $B$ 走一条路径，使路径上出现过的不同 BFS 层数数量最少。

# 思路分析

## 基本性质

因为 $d_u$ 是从 $0$ 出发的最短路距离，所以对于任意一条边 $(u,v)$，一定有：

$$
|d_u-d_v|\le 1。
$$

因此任意一条路径上的层数变化每次最多为 $1$。如果这条路径经过的最小层数为 $L$，最大层数为 $R$，那么它一定经过了所有层数：

$$
L,L+1,\ldots,R。
$$

所以这条路径遇到的不同亚种数量为：

$$
R-L+1。
$$

问题等价于：找到一个层数区间 $[L,R]$，使得只保留层数在 $[L,R]$ 中的点时，$A$ 和 $B$ 连通，并最小化 $R-L+1$。

不妨设 $d_A\ge d_B$，否则交换 $A,B$。那么任何可行区间的右端点 $R$ 都至少为 $d_A$。

我们枚举右端点 $R$，维护在只使用层数不超过 $R$ 的前提下，$A$ 和 $B$ 能够连通的最大左端点 $L$。答案就是所有 $R-L+1$ 的最小值。

## 层级并查集结构

对于固定的右端点 $R$，考虑每一层 $i$ 上的连通关系：

如果两个第 $i$ 层点能够只经过层数在 $[i,R]$ 内的点互相到达，那么它们在左端点为 $i$ 时属于同一个连通块。

我们用并查集维护这些连通块。

从高层往低层处理时：

1. 先合并同一层之间有边相连的点；
2. 再考虑从当前层通向下一低层的边。

如果当前层某个连通块连接到了多个低一层点，那么这些低一层点通过这个当前层连通块互相可达，所以它们也应当合并。

同时，用 `kp[root]` 记录一个连通块向低一层连接到的代表点。这样，每个点沿着 `kp` 不断往下走，就得到了一条类似“父亲链”的结构。

## 初始右端点

设交换后 $d_A\ge d_B$。先处理所有层数不超过 $d_A$ 的点，也就是初始右端点 $R=d_A$。

从 $d_A$ 层往第 $1$ 层处理：

- 同层边直接合并；
- 对于当前层连通块连接到的所有低一层点，把这些低一层点合并；
- 记录该连通块的 `kp`。

处理完后，分别从 $A$ 和 $B$ 沿着 `kp` 往低层走，得到两条链 `pa` 和 `pb`。

这两条链从最低层开始的公共部分越长，说明 $A$ 和 $B$ 能够在越高的左端点处连通。

记当前公共部分对应的最大左端点为 `lca`，则当前答案为：

$$
d_A-\text{lca}+1。
$$

## 继续加入更高层

之后依次加入第 $d_A+1,d_A+2,\ldots$ 层。

当加入一个新层 $i$ 时：

1. 合并第 $i$ 层内部的同层边；
2. 对于第 $i$ 层的每个连通块，若它连接到多个第 $i-1$ 层连通块，那么这些第 $i-1$ 层连通块会通过新加入的第 $i$ 层连通块变得连通。

关键在第二点：如果第 $i-1$ 层的两个连通块合并了，那么它们的低层父亲也可能因此合并；父亲的父亲也可能合并。于是需要沿着 `kp` 链同步向下合并，直到两条链已经属于同一个并查集连通块为止。

这就是官方代码中的这段逻辑：

```cpp
while (root_x != root_y) {
    int nx = kp[root_x];
    int ny = kp[root_y];

    merge(root_x, root_y);

    x = nx;
    y = ny;

    if (x == -1 || y == -1) break;

    root_x = find(x);
    root_y = find(y);
}
```

每执行一次循环，都会让两个原本不同的并查集连通块合并。并查集合并总次数是 $O(N)$ 的，所以这部分总复杂度仍然是线性的。

每加入一层后，继续检查 `pa` 和 `pb` 的最低端是否已经属于同一个并查集连通块。如果是，就弹出并增加 `lca`。于是当前右端点 $R=i$ 时的答案为：

$$
i-\text{lca}+1。
$$

# 正确性证明

## 引理 1

任意路径遇到的不同亚种数量等于路径经过的最大 BFS 层数减最小 BFS 层数再加一。

### 证明

任意边 $(u,v)$ 都满足 $|d_u-d_v|\le 1$。因此路径上的层数每一步最多变化 $1$。

若路径经过的最小层数为 $L$，最大层数为 $R$，那么从 $L$ 到 $R$ 的过程中必然经过所有中间层数，所以出现过的层数集合正好是一个连续区间，其大小为 $R-L+1$。

引理得证。

## 引理 2

固定右端点 $R$ 后，若 $A$ 和 $B$ 在只保留层数 $[L,R]$ 的点后连通，则答案候选值为 $R-L+1$。

### 证明

由引理 1，路径上不同亚种数量等于路径层数区间长度。

只保留层数 $[L,R]$ 的点后，如果 $A$ 和 $B$ 连通，就存在一条路径，其所有层数都在 $[L,R]$ 内。因此这条路径遇到的不同亚种数量不超过 $R-L+1$。

反过来，任何最大层数不超过 $R$、最小层数不小于 $L$ 的路径都完全位于这个诱导子图中。

所以固定 $R$ 时，应尽量最大化可行的 $L$。

引理得证。

## 引理 3

处理到右端点 $R$ 时，并查集正确维护了每一层 $i$ 上“只经过层数 $[i,R]$ 内的点是否连通”的关系。

### 证明

对层数从高到低归纳。

在同一层内，若两点之间有边相连，则它们显然可以在不离开当前层的情况下连通，所以同层边应当合并。

设当前处理第 $i$ 层。若第 $i$ 层某个连通块同时连接到多个第 $i-1$ 层点，那么这些第 $i-1$ 层点可以先走到这个第 $i$ 层连通块，再从该连通块走到另一个第 $i-1$ 层点。因此它们在只使用层数 $[i-1,R]$ 的点时连通，应当合并。

反过来，任何从第 $i-1$ 层点出发、只使用层数 $[i-1,R]$ 的连通路径，第一次离开第 $i-1$ 层后只能进入第 $i$ 层或仍在第 $i-1$ 层。上述同层合并和向低层合并已经覆盖了所有这种连通方式。

因此并查集维护的关系正确。

引理得证。

## 引理 4

`kp` 链上的最低公共部分长度 `lca` 等于当前右端点下的最大可行左端点。

### 证明

沿着 `kp` 从一个点向下走，表示不断把当前连通块扩展到低一层后所在的连通块。

因此，$A$ 和 $B$ 的 `kp` 链在第 $L$ 层属于同一个并查集连通块，当且仅当 $A$ 和 $B$ 可以只经过层数 $[L,R]$ 内的点互相到达。

从最低层开始检查两条链的公共部分，能弹出的最高层数就是最大的可行左端点。

所以 `lca` 正是当前右端点 $R$ 下的最大可行左端点。

引理得证。

## 引理 5

加入新的一层时，沿 `kp` 链向下同步合并可以正确维护所有受影响层的连通关系。

### 证明

加入第 $R$ 层后，如果该层某个连通块连接到了第 $R-1$ 层的两个不同连通块 $X,Y$，那么 $X,Y$ 会通过第 $R$ 层连通。

一旦 $X,Y$ 合并，它们在低一层的父亲连通块也可能因为这次合并而变得连通。于是需要继续合并它们的父亲。

这个过程不断沿 `kp` 向下进行，直到两条链已经处于同一个并查集连通块。此时更低层本来已经连通，不需要继续处理。

每一步合并都对应一个新产生的连通关系，因此不会漏掉需要合并的层，也不会产生错误合并。

引理得证。

## 定理

算法返回的值等于从 $A$ 到 $B$ 必须遇到的最少不同 Nuko 亚种数量。

### 证明

算法枚举所有可能的右端点 $R\ge d_A$。

由引理 3 和引理 5，并查集在每个右端点 $R$ 下都正确维护了层级连通关系。

由引理 4，算法维护的 `lca` 是当前右端点下最大的可行左端点 $L$。

由引理 2，当前右端点下的最优答案为：

$$
R-L+1。
$$

算法对所有右端点取最小值，因此得到全局最优答案。

定理得证。

# 复杂度分析

建图和 BFS 的复杂度为 $O(N+M)$。

之后每条边只会在其所在层被扫描常数次。并查集每次合并都会减少连通块数量，沿 `kp` 链的总合并次数也是 $O(N)$ 级别。

因此总时间复杂度为：

$$
O((N+M)\alpha(N))。
$$

其中 $\alpha$ 为反阿克曼函数，可以视为常数。

空间复杂度为：

$$
O(N+M)。
$$

该做法没有使用 Link-Cut Tree，常数很小，适合本题满数据。

# 参考代码

本题只要求实现函数，因此不包含主函数。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace NukoOfficialStyle {
    vector<int> parent_, size_;
    vector<int> head_, to_, nxt_;
    vector<int> layer_, que_, layer_l_, layer_r_, kp_;

    int find_root(int x) {
        int r = x;
        while (r != parent_[r]) {
            r = parent_[r];
        }

        while (x != r) {
            int y = parent_[x];
            parent_[x] = r;
            x = y;
        }

        return r;
    }

    void unite(int x, int y) {
        x = find_root(x);
        y = find_root(y);

        if (x == y) {
            return;
        }

        if (size_[x] > size_[y]) {
            swap(x, y);
        }

        parent_[x] = y;
        size_[y] += size_[x];
    }

    void add_edge(int id, int u, int v) {
        to_[id] = v;
        nxt_[id] = head_[u];
        head_[u] = id;
    }
}

using namespace NukoOfficialStyle;

int min_distinct(int N, int M, int A, int B, vector<int> U, vector<int> V) {
    parent_.resize(N);
    size_.assign(N, 1);
    head_.assign(N, -1);
    to_.resize(2 * M);
    nxt_.resize(2 * M);

    layer_.assign(N, 0);
    que_.resize(N);
    layer_l_.assign(N + 2, -1);
    layer_r_.assign(N + 2, -1);
    kp_.assign(N, -1);

    iota(parent_.begin(), parent_.end(), 0);

    for (int i = 0; i < M; ++i) {
        add_edge(2 * i, U[i], V[i]);
        add_edge(2 * i + 1, V[i], U[i]);
    }

    int ql = 0;
    int qr = 0;
    int max_layer = 1;

    que_[qr++] = 0;
    layer_[0] = 1;

    while (ql < qr) {
        int u = que_[ql++];

        int d = layer_[u];
        max_layer = max(max_layer, d);

        if (layer_l_[d] == -1) {
            layer_l_[d] = ql - 1;
        }
        layer_r_[d] = ql;

        for (int e = head_[u]; e != -1; e = nxt_[e]) {
            int v = to_[e];

            if (layer_[v] == 0) {
                layer_[v] = d + 1;
                que_[qr++] = v;
            }
        }
    }

    if (layer_[A] < layer_[B]) {
        swap(A, B);
    }

    auto process_initial_layer = [&](int d) {
        if (layer_l_[d] == -1) {
            return;
        }

        for (int idx = layer_l_[d]; idx < layer_r_[d]; ++idx) {
            int u = que_[idx];

            for (int e = head_[u]; e != -1; e = nxt_[e]) {
                int v = to_[e];

                if (layer_[v] == layer_[u]) {
                    unite(u, v);
                }
            }
        }

        for (int idx = layer_l_[d]; idx < layer_r_[d]; ++idx) {
            int u = que_[idx];

            for (int e = head_[u]; e != -1; e = nxt_[e]) {
                int v = to_[e];

                if (layer_[v] < layer_[u]) {
                    int ru = find_root(u);

                    if (kp_[ru] == -1) {
                        kp_[ru] = v;
                    } else {
                        unite(kp_[ru], v);
                    }
                }
            }
        }
    };

    auto process_new_layer = [&](int d) {
        if (layer_l_[d] == -1) {
            return;
        }

        for (int idx = layer_l_[d]; idx < layer_r_[d]; ++idx) {
            int u = que_[idx];

            for (int e = head_[u]; e != -1; e = nxt_[e]) {
                int v = to_[e];

                if (layer_[v] == layer_[u]) {
                    unite(u, v);
                }
            }
        }

        for (int idx = layer_l_[d]; idx < layer_r_[d]; ++idx) {
            int u = que_[idx];

            for (int e = head_[u]; e != -1; e = nxt_[e]) {
                int v = to_[e];

                if (layer_[v] < layer_[u]) {
                    int ru = find_root(u);

                    if (kp_[ru] == -1) {
                        kp_[ru] = v;
                    } else {
                        int x = kp_[ru];
                        int y = v;

                        int rx = find_root(x);
                        int ry = find_root(y);

                        while (rx != ry) {
                            int nx = kp_[rx];
                            int ny = kp_[ry];

                            unite(rx, ry);

                            x = nx;
                            y = ny;

                            if (x == -1 || y == -1) {
                                break;
                            }

                            rx = find_root(x);
                            ry = find_root(y);
                        }
                    }
                }
            }
        }
    };

    int start_layer = layer_[A];

    for (int d = start_layer; d >= 1; --d) {
        process_initial_layer(d);
    }

    vector<int> path_a;
    vector<int> path_b;

    for (int cur = A; cur != -1; cur = kp_[find_root(cur)]) {
        path_a.push_back(cur);
    }

    for (int cur = B; cur != -1; cur = kp_[find_root(cur)]) {
        path_b.push_back(cur);
    }

    int lca = 0;

    while (!path_a.empty() && !path_b.empty()
           && find_root(path_a.back()) == find_root(path_b.back())) {
        ++lca;
        path_a.pop_back();
        path_b.pop_back();
    }

    int ans = start_layer - lca + 1;

    if (ans == 1) {
        return 1;
    }

    for (int d = start_layer + 1; d <= max_layer; ++d) {
        process_new_layer(d);

        while (!path_a.empty() && !path_b.empty()
               && find_root(path_a.back()) == find_root(path_b.back())) {
            ++lca;
            path_a.pop_back();
            path_b.pop_back();
        }

        ans = min(ans, d - lca + 1);

        if (ans == 1) {
            return 1;
        }
    }

    return ans;
}
```
