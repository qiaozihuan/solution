本题解为 ChatGPT-5.5 自动生成，管理组已经核验代码正确无误。

# 题意简述

设树根为 $0$。Sasaki 每次可以在一对祖先、后代之间传送，代价为这条祖先链上的边权异或和。给定两个点 $U,V$，要求从 $U$ 到 $V$ 的若干次传送中，单次传送代价最大值的最小可能值。

注意这里的能量不会被消耗，所以一次询问的答案就是一条传送序列的最小瓶颈值。

# 思路分析

## 根路径异或

令

$$
d_u
$$

表示从根 $0$ 到点 $u$ 的路径边权异或和。

若 $x$ 是 $y$ 的祖先，则从 $x$ 到 $y$ 的路径异或和为

$$
d_x \operatorname{xor} d_y。
$$

因此，一次合法传送的代价只与两个点的 $d$ 值有关。

由于 $W_i < 2^{20}$，所有 $d_u$ 也都小于 $2^{20}$。下面只需要考虑 $0$ 到 $19$ 这些二进制位。

## 小于 $2^k$ 的传送

若一次传送代价小于 $2^k$，则传送两端的 $d$ 值在第 $k$ 位及更高位完全相同，即

$$
d_x \gg k = d_y \gg k。
$$

定义 $\operatorname{up}_{u,k}$ 为 $u$ 的最高祖先 $x$，满足

$$
d_x \gg k = d_u \gg k。
$$

那么只使用代价小于 $2^k$ 的传送时，从 $u$ 能到达的点恰好是：

$$
\{x \mid x \text{ 在 } \operatorname{up}_{u,k} \text{ 的子树内，且 } d_x \gg k = d_u \gg k\}。
$$

原因如下：

- 每次代价小于 $2^k$ 的传送都不会改变 $d \gg k$。
- 若向祖先方向传送，也不可能越过 $\operatorname{up}_{u,k}$。
- 反过来，集合中的任意点 $x$ 都可以通过 $\operatorname{up}_{u,k}$ 与 $u$ 连通，因为它们与 $\operatorname{up}_{u,k}$ 的 $d \gg k$ 都相同。

所以，对于一次询问 $U,V$，找到最小的 $k$，满足

$$
\operatorname{up}_{U,k} = \operatorname{up}_{V,k}。
$$

若 $k=0$，说明答案为 $0$。否则答案满足：

$$
2^{k-1} \le \text{ans} < 2^k。
$$

下面需要在已经知道最高不同位是 $k-1$ 的前提下，求出具体答案。

## 定义跨层代价

定义 $f(x,b)$ 表示从点 $x$ 向它的某个祖先传送，且两端 $d$ 值最高不同位恰好是 $b$ 时，可能得到的最小代价。

也就是说，

$$
f(x,b)=\min(d_x \operatorname{xor} d_y)，
$$

其中 $y$ 是 $x$ 的祖先，且 $d_x$ 与 $d_y$ 的最高不同位为 $b$。

再定义

$$
g(x,k)=\min f(y,k-1)，
$$

其中 $y$ 满足：

- $y$ 在 $x$ 的子树中；
- $d_y \gg k = d_x \gg k$。

直观理解：$g(x,k)$ 表示从 $x$ 代表的第 $k-1$ 层连通块中，跳到同一个第 $k$ 层连通块内另一个第 $k-1$ 层连通块的最小代价。

于是对于询问 $U,V$，设 $k$ 为最小的满足

$$
\operatorname{up}_{U,k} = \operatorname{up}_{V,k}
$$

的值。如果 $k>0$，令

$$
a=\operatorname{up}_{U,k-1},\quad b=\operatorname{up}_{V,k-1}。
$$

答案为

$$
\max(g(a,k),g(b,k))。
$$

这是因为从 $U$ 所在的第 $k-1$ 层连通块出发，至少要付出 $g(a,k)$ 的代价才能离开；到达 $V$ 所在的第 $k-1$ 层连通块，也至少要付出 $g(b,k)$ 的代价才能进入。反过来，用这两个最优跨层跳跃即可在同一个第 $k$ 层连通块内完成连接，因此瓶颈值就是二者最大值。

## 如何预处理 $\operatorname{up}$ 和 $f$

DFS 整棵树，并维护根到当前点路径上的所有祖先的 $d$ 值。

用一棵二进制 Trie 表示当前祖先集合。由于题目保证父节点编号小于子节点编号，所以在当前 DFS 路径上，编号最小的点就是最高祖先。Trie 的每个节点存储当前子树中最小的点编号。

进入点 $x$ 时，将 $d_x$ 插入 Trie。设叶子编号为

$$
d_x+2^{20}。
$$

那么：

- $\operatorname{up}_{x,k}$ 就是 Trie 中对应前缀节点存储的最小编号；
- $f(x,b)$ 可以在 Trie 中走到第 $b$ 位相反的子树，然后贪心匹配低位，得到最小异或值。

退出点 $x$ 时，将 $d_x$ 从 Trie 中删除。

## 如何预处理 $g$

对于每个已经求出的 $f(x,b)$，生成一条记录：

- 键值为 $d_x \gg (b+1)$；
- 位置为 $\operatorname{dfn}_x$；
- 权值为 $f(x,b)$。

要求 $g(x,k)$，就是在所有键值等于 $d_x \gg k$ 的记录中，查询 DFS 序区间

$$
[\operatorname{dfn}_x,\operatorname{out}_x)
$$

内的最小权值。

将所有记录和所有询问按照键值排序，然后用线段树按 DFS 序做区间最小值查询即可。

# 正确性证明

## 引理 1

若一次传送的代价小于 $2^k$，则传送两端点的 $d \gg k$ 相同。

### 证明

一次传送的代价为 $d_x \operatorname{xor} d_y$。若它小于 $2^k$，则其第 $k$ 位及更高位都为 $0$。这等价于 $d_x$ 和 $d_y$ 在第 $k$ 位及更高位完全相同，即

$$
d_x \gg k = d_y \gg k。
$$

引理得证。

## 引理 2

只使用代价小于 $2^k$ 的传送时，从 $u$ 能到达的点恰好是 $\operatorname{up}_{u,k}$ 的子树中所有满足 $d_x \gg k=d_u \gg k$ 的点。

### 证明

先证必要性。

由引理 1，每次传送都不会改变 $d \gg k$。同时每次传送只能发生在祖先、后代之间。如果从当前点向祖先方向传送，并且传送后仍满足 $d \gg k=d_u \gg k$，那么不可能越过最高的满足条件的祖先 $\operatorname{up}_{u,k}$。因此所有可达点都在 $\operatorname{up}_{u,k}$ 的子树中，且 $d \gg k$ 与 $d_u \gg k$ 相同。

再证充分性。

设 $x$ 在 $\operatorname{up}_{u,k}$ 的子树中，且

$$
d_x \gg k=d_u \gg k。
$$

由于 $\operatorname{up}_{u,k}$ 是 $u$ 和 $x$ 的公共祖先方向上的点，并且它与 $u,x$ 的 $d \gg k$ 都相同，所以

$$
d_u \operatorname{xor} d_{\operatorname{up}_{u,k}} < 2^k,
$$

$$
d_x \operatorname{xor} d_{\operatorname{up}_{u,k}} < 2^k。
$$

于是 $u$ 可以传送到 $\operatorname{up}_{u,k}$，再传送到 $x$。

引理得证。

## 引理 3

设 $k$ 是最小的满足 $\operatorname{up}_{U,k}=\operatorname{up}_{V,k}$ 的值。若 $k=0$，答案为 $0$；否则答案满足

$$
2^{k-1} \le \text{ans} < 2^k。
$$

### 证明

当 $k=0$ 时，由引理 2，$U,V$ 可以只用代价小于 $1$ 的传送互相到达。由于代价是非负整数，所以答案为 $0$。

当 $k>0$ 时，因为 $\operatorname{up}_{U,k}=\operatorname{up}_{V,k}$，由引理 2，二者可以只用代价小于 $2^k$ 的传送到达，所以

$$
\text{ans}<2^k。
$$

又因为 $k$ 最小，所以

$$
\operatorname{up}_{U,k-1}\ne \operatorname{up}_{V,k-1}。
$$

只用代价小于 $2^{k-1}$ 的传送时，二者不连通，因此

$$
\text{ans}\ge 2^{k-1}。
$$

引理得证。

## 引理 4

$g(x,k)$ 等于从 $x$ 所在的第 $k-1$ 层连通块跳到同一个第 $k$ 层连通块内其它第 $k-1$ 层连通块的最小代价。

### 证明

根据引理 2，$x$ 所在的第 $k-1$ 层连通块由 $\operatorname{up}_{x,k-1}$ 的某个子树部分和固定的 $d \gg (k-1)$ 决定。

若要离开这个第 $k-1$ 层连通块，但仍留在同一个第 $k$ 层连通块内，则传送两端的 $d$ 值必须满足：

- 第 $k$ 位及以上相同；
- 第 $k-1$ 位不同。

这正是最高不同位为 $k-1$ 的传送。

对所有可能作为较低端点的 $y$ 取最小值，就得到 $g(x,k)$。

引理得证。

## 引理 5

对于询问 $U,V$，若 $k>0$，设

$$
a=\operatorname{up}_{U,k-1},\quad b=\operatorname{up}_{V,k-1}。
$$

则答案为

$$
\max(g(a,k),g(b,k))。
$$

### 证明

由引理 3，答案一定在区间

$$
[2^{k-1},2^k)
$$

内。因此路径中真正起到跨越作用的传送，其最高不同位只能是 $k-1$。

从 $U$ 所在的第 $k-1$ 层连通块出发，任意到达 $V$ 的方案都必须离开该连通块。根据引理 4，这一步的代价至少为 $g(a,k)$。同理，进入 $V$ 所在的第 $k-1$ 层连通块的代价至少为 $g(b,k)$。所以答案至少为

$$
\max(g(a,k),g(b,k))。
$$

另一方面，分别取达到 $g(a,k)$ 和 $g(b,k)$ 的跨层传送。它们都位于同一个第 $k$ 层连通块内部，跨层传送之间的部分可以在第 $k$ 层连通块内通过若干次传送连接，而不会超过这两个跨层代价的最大值。因此答案不超过

$$
\max(g(a,k),g(b,k))。
$$

上下界相同，引理得证。

## 定理

算法返回的值等于每次询问的最小能量。

### 证明

预处理正确求出了 $\operatorname{up}$、$f$ 和 $g$。对于每次询问，算法先找到最小的 $k$，使得 $\operatorname{up}_{U,k}=\operatorname{up}_{V,k}$。当 $k=0$ 时，由引理 3 答案为 $0$；当 $k>0$ 时，由引理 5，答案为

$$
\max(g(\operatorname{up}_{U,k-1},k),g(\operatorname{up}_{V,k-1},k))。
$$

这正是算法的返回值。

定理得证。

# 复杂度分析

设 $B=20$。

DFS 时，每个点处理 $B$ 个二进制位，预处理 $\operatorname{up}$ 和 $f$ 的复杂度为

$$
O(NB^2)
$$

中的常数很小；由于 $B=20$，可以视为线性。

离线计算 $g$ 时，有 $O(NB)$ 条记录和 $O(NB)$ 次区间查询，排序和线段树总复杂度为

$$
O(NB\log (NB))。
$$

每次询问只需要枚举 $0$ 到 $20$ 的 $k$，复杂度为

$$
O(B)。
$$

总复杂度为

$$
O(NB\log (NB)+QB)。
$$

空间复杂度为

$$
O(NB+2^B)。
$$

# 参考代码

本题要求只实现函数，因此下面代码不包含主函数。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace TeleportSolution {
    const int MAXB = 20;
    const int BASE = 1 << MAXB;
    const int TRIE_SIZE = 1 << (MAXB + 1);
    const int INF_NODE = 1000000000;
    const int INF_VAL = 1000000000;

    int n;
    int dfs_timer;

    vector<vector<int>> child;
    vector<int> xr;
    vector<int> tin;
    vector<int> tout;
    vector<int> iter_id;

    vector<array<int, MAXB + 1>> up;
    vector<array<int, MAXB + 1>> best;

    vector<int> trie_min;

    struct Record {
        int key;
        int pos;
        int val;

        bool operator < (const Record &other) const {
            if (key != other.key) {
                return key < other.key;
            }
            return pos < other.pos;
        }
    };

    struct Query {
        int key;
        int l;
        int r;
        int node;
        int level;

        bool operator < (const Query &other) const {
            return key < other.key;
        }
    };

    vector<Record> records;

    struct SegmentTree {
        int size;
        vector<int> tree;

        SegmentTree() {
            size = 0;
        }

        SegmentTree(int n) {
            init(n);
        }

        void init(int n) {
            size = 1;
            while (size < n) {
                size <<= 1;
            }
            tree.assign(size << 1, INF_VAL);
        }

        void update(int pos, int val) {
            pos += size;
            tree[pos] = min(tree[pos], val);

            for (pos >>= 1; pos; pos >>= 1) {
                tree[pos] = min(tree[pos << 1], tree[pos << 1 | 1]);
            }
        }

        void reset(int pos) {
            pos += size;
            tree[pos] = INF_VAL;

            for (pos >>= 1; pos; pos >>= 1) {
                tree[pos] = min(tree[pos << 1], tree[pos << 1 | 1]);
            }
        }

        int query(int l, int r) {
            int ans = INF_VAL;

            for (l += size, r += size; l < r; l >>= 1, r >>= 1) {
                if (l & 1) {
                    ans = min(ans, tree[l++]);
                }
                if (r & 1) {
                    ans = min(ans, tree[--r]);
                }
            }

            return ans;
        }
    };

    void insert_trie(int leaf, int vertex) {
        for (int p = leaf; p; p >>= 1) {
            trie_min[p] = min(trie_min[p], vertex);
        }
    }

    void erase_trie(int leaf, int vertex) {
        for (int p = leaf; p; p >>= 1) {
            if (trie_min[p] == vertex) {
                trie_min[p] = INF_NODE;
            }
        }
    }

    void enter_vertex(int x) {
        tin[x] = dfs_timer++;

        int leaf = xr[x] + BASE;
        insert_trie(leaf, x);

        for (int k = 0; k <= MAXB; ++k) {
            up[x][k] = trie_min[leaf >> k];
        }

        for (int bit = 0; bit < MAXB; ++bit) {
            int cur = (leaf >> bit) ^ 1;

            if (trie_min[cur] == INF_NODE) {
                continue;
            }

            int rest = bit;

            while (cur < BASE) {
                --rest;

                int prefer = (cur << 1) | ((leaf >> rest) & 1);

                if (trie_min[prefer] != INF_NODE) {
                    cur = prefer;
                } else {
                    cur = prefer ^ 1;
                }
            }

            int val = cur ^ leaf;
            int key = leaf >> (bit + 1);

            records.push_back({key, tin[x], val});
        }
    }

    void exit_vertex(int x) {
        int leaf = xr[x] + BASE;
        erase_trie(leaf, x);
        tout[x] = dfs_timer;
    }
}

using namespace TeleportSolution;

void init(int N, vector<int> P, vector<int> W) {
    n = N;

    child.assign(n, vector<int>());
    for (int i = 1; i < n; ++i) {
        child[P[i]].push_back(i);
    }

    xr.assign(n, 0);
    tin.assign(n, 0);
    tout.assign(n, 0);
    iter_id.assign(n, 0);

    up.assign(n, {});
    best.assign(n, {});

    records.clear();
    records.reserve(1LL * n * MAXB);

    trie_min.assign(TRIE_SIZE, INF_NODE);
    dfs_timer = 0;

    vector<int> st;
    st.reserve(n);

    enter_vertex(0);
    st.push_back(0);

    while (!st.empty()) {
        int x = st.back();

        if (iter_id[x] < (int)child[x].size()) {
            int y = child[x][iter_id[x]++];

            xr[y] = xr[x] ^ W[y];
            enter_vertex(y);
            st.push_back(y);
        } else {
            exit_vertex(x);
            st.pop_back();
        }
    }

    vector<Query> queries;
    queries.reserve(1LL * n * MAXB);

    for (int x = 0; x < n; ++x) {
        int leaf = xr[x] + BASE;

        best[x].fill(INF_VAL);

        for (int k = 1; k <= MAXB; ++k) {
            queries.push_back({leaf >> k, tin[x], tout[x], x, k});
        }
    }

    sort(records.begin(), records.end());
    sort(queries.begin(), queries.end());

    SegmentTree seg(n);
    vector<int> touched;

    size_t i = 0;
    size_t j = 0;

    while (j < queries.size()) {
        int key = queries[j].key;

        touched.clear();

        while (i < records.size() && records[i].key < key) {
            ++i;
        }

        size_t p = i;

        while (p < records.size() && records[p].key == key) {
            seg.update(records[p].pos, records[p].val);
            touched.push_back(records[p].pos);
            ++p;
        }

        while (j < queries.size() && queries[j].key == key) {
            best[queries[j].node][queries[j].level] =
                seg.query(queries[j].l, queries[j].r);
            ++j;
        }

        for (int pos : touched) {
            seg.reset(pos);
        }
    }
}

int minimum_energy(int U, int V) {
    int layer = 0;

    while (layer <= MAXB && up[U][layer] != up[V][layer]) {
        ++layer;
    }

    if (layer == 0) {
        return 0;
    }

    int a = up[U][layer - 1];
    int b = up[V][layer - 1];

    return max(best[a][layer], best[b][layer]);
}
```
