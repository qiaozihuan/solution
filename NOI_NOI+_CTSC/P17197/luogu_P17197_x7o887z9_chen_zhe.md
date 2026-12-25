# 题意简述

一次变换会同时删除所有严格小于左右相邻元素的内部元素。需要回答子数组经过 $t$ 次变换后的长度。

关键在于求出每个元素被删除的轮次，并处理子数组两端永远不会被删除这一特殊情况。

# 思路

## 最大笛卡尔树

对序列建立大根笛卡尔树：

- 笛卡尔树的中序遍历顺序与原序列下标顺序相同。
- 每个节点的值都大于其子节点的值。

对于一个由不同元素组成的序列，某个内部元素是局部最小值，当且仅当它在大根笛卡尔树中是叶子。

如果一个节点有左孩子，那么它左侧相邻元素位于左子树中，值小于该节点，因此该节点不是局部最小值；右孩子同理。

反过来，如果一个内部节点没有孩子，那么它的中序前驱和后继都是它的祖先，值均大于它，所以它是局部最小值。

删除所有局部最小值，等价于同时删除笛卡尔树中除序列两端以外的所有叶子。删除叶子后，剩余树仍然是剩余序列的笛卡尔树，因此后续变换可以继续用相同方式理解。

## 子树高度就是删除轮次

定义节点 $u$ 的子树高度 $h_u$：叶子的高度为 $1$，其他节点的高度为 $1$ 加上左右孩子高度的最大值。

如果一个节点位于需要被逐层删除的子树中，那么叶子在第 $1$ 轮删除，其父节点在所有孩子删除后的下一轮删除。因此节点 $u$ 恰好在第 $h_u$ 轮删除。

由于序列 $A$ 是一个排列，笛卡尔树中孩子的值一定小于父亲。可以按照节点值从小到大的顺序计算所有高度。

## 子数组中永远保留的路径

考虑询问区间 $[l,r]$ 的笛卡尔树。区间两端 $l,r$ 不会被删除，所以它们之间的树上路径也不会被删除：路径上的内部节点始终至少连接着路径两侧的节点，不会成为可删除的叶子。

路径之外的每个部分都是一棵挂在路径上的完整子树，其中节点的删除轮次就是全局笛卡尔树中的高度。

因此，经过 $t$ 轮后：

- 所有满足 $h_i>t$ 的区间元素仍然存在。
- 路径上的节点无论高度多小都仍然存在。

所以答案等于“区间内满足 $h_i>t$ 的节点数”加上“端点路径上满足 $h_i\le t$ 的节点数”。

这样不会重复计数：路径上高度大于 $t$ 的节点已经包含在第一部分中，第二部分只补上高度不超过 $t$ 的路径节点。

## 如何描述端点路径

设 $p$ 是区间 $[l,r]$ 中最大值的位置，它是区间笛卡尔树的根。

从 $l$ 到 $p$ 的路径依次经过区间的前缀最大值。若令 $\operatorname{nxtR}_i$ 表示 $i$ 右侧第一个值大于 $A_i$ 的位置，那么这条路径就是从 $l$ 开始不断跳转 $\operatorname{nxtR}$，直到到达 $p$。

同理，从 $r$ 到 $p$ 的路径由区间的后缀最大值组成。令 $\operatorname{nxtL}_i$ 表示 $i$ 左侧第一个值大于 $A_i$ 的位置，这条路径可以通过不断跳转 $\operatorname{nxtL}$ 得到。

两条链都包含 $p$，合并答案时要减去一次对 $p$ 的重复计算。

$\operatorname{nxtR}$ 和 $\operatorname{nxtL}$ 都可以使用单调栈在线性时间内求出。

## 统计链上的高度

为每条 $\operatorname{nxtR}$ 链建立一棵权值线段树。

设 `rightVersion[i]` 记录从 $i$ 开始不断跳转 $\operatorname{nxtR}$ 所经过节点的高度。由于 $\operatorname{nxtR}_i>i$，可以按照下标从大到小建立：

`rightVersion[i] = rightVersion[nxtR[i]] + h[i]`。

设 $p$ 是区间最大值的位置。因为 $p$ 是区间最大值，$\operatorname{nxtR}_p$ 一定在区间右侧或不存在。因此，用 `rightVersion[l]` 减去 `rightVersion[nxtR[p]]`，即可得到从 $l$ 到 $p$ 的链。

$\operatorname{nxtL}$ 链同理，按照下标从小到大建立 `leftVersion`。

持久化权值线段树支持在 $O(\log N)$ 时间内统计一条链上高度不超过 $t$ 的节点数。

区间最大值位置 $p$ 使用 ST 表查询。

## 统计区间内高度大于 \(t\) 的节点

将所有位置按照高度从大到小排序，所有询问也按照 $t$ 从大到小排序。

依次处理询问时，把所有满足 $h_i>t$ 的位置加入树状数组。此时树状数组在区间 $[l,r]$ 上的和就是该区间中高度大于 $t$ 的节点数。

最后将这部分与端点路径上高度不超过 $t$ 的节点数相加。

# 正确性说明

在最大笛卡尔树中，一次变换恰好删除所有非端点叶子，因此路径外节点的删除过程就是从叶子向根逐层删除。节点的删除轮次等于其子树高度。

区间端点之间的路径不会被删除。所有不在这条路径上的节点都位于一棵完整的挂接子树中，其删除轮次不受区间外元素影响。

于是，经过 $t$ 轮后，路径外恰好保留高度大于 $t$ 的节点，路径上的所有节点都保留。算法统计了区间内全部高度大于 $t$ 的节点，并补上路径中高度不超过 $t$ 的节点，因此得到的节点数恰好是询问答案。

# 复杂度分析

建立笛卡尔树、计算高度以及求左右第一个更大元素需要 $O(N)$ 时间。

ST 表、持久化线段树和离线树状数组处理的总时间复杂度为 $O((N+Q)\log N)$，空间复杂度为 $O(N\log N+Q)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

struct PersistentSegmentTree {
    struct Node {
        int left = 0;
        int right = 0;
        int count = 0;
    };

    int size;
    vector<Node> nodes;

    PersistentSegmentTree(int size, int reserveNodes) : size(size) {
        nodes.reserve(reserveNodes);
        nodes.push_back(Node{});
    }

    int add(int previous, int left, int right, int position) {
        int current = static_cast<int>(nodes.size());
        nodes.push_back(nodes[previous]);
        ++nodes[current].count;

        if (left == right) {
            return current;
        }

        int middle = (left + right) / 2;

        if (position <= middle) {
            nodes[current].left =
                add(nodes[previous].left, left, middle, position);
        } else {
            nodes[current].right =
                add(nodes[previous].right, middle + 1, right, position);
        }

        return current;
    }

    int add(int previous, int position) {
        return add(previous, 1, size, position);
    }

    int countAtMost(int root, int left, int right, int limit) const {
        if (root == 0 || limit < left) {
            return 0;
        }

        if (right <= limit) {
            return nodes[root].count;
        }

        int middle = (left + right) / 2;

        return countAtMost(nodes[root].left, left, middle, limit) +
               countAtMost(nodes[root].right, middle + 1, right, limit);
    }

    int countAtMost(int root, int limit) const {
        if (limit <= 0) {
            return 0;
        }

        if (limit >= size) {
            return nodes[root].count;
        }

        return countAtMost(root, 1, size, limit);
    }
};

struct FenwickTree {
    int size;
    vector<int> tree;

    explicit FenwickTree(int size)
        : size(size), tree(size + 1, 0) {}

    void add(int position) {
        for (int i = position; i <= size; i += i & -i) {
            ++tree[i];
        }
    }

    int prefixSum(int position) const {
        int result = 0;

        for (int i = position; i > 0; i -= i & -i) {
            result += tree[i];
        }

        return result;
    }

    int rangeSum(int left, int right) const {
        return prefixSum(right) - prefixSum(left - 1);
    }
};

struct Query {
    int left;
    int right;
    int rounds;
    int pathLow;
    int rangeHigh;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;

    vector<int> value(n + 1);
    vector<int> positionOfValue(n + 1);

    for (int i = 1; i <= n; ++i) {
        cin >> value[i];
        positionOfValue[value[i]] = i;
    }

    vector<int> leftChild(n + 1, 0);
    vector<int> rightChild(n + 1, 0);
    vector<int> monotoneStack;
    monotoneStack.reserve(n);

    // 建立大根笛卡尔树。
    for (int i = 1; i <= n; ++i) {
        int lastPopped = 0;

        while (!monotoneStack.empty() &&
               value[monotoneStack.back()] < value[i]) {
            lastPopped = monotoneStack.back();
            monotoneStack.pop_back();
        }

        if (!monotoneStack.empty()) {
            rightChild[monotoneStack.back()] = i;
        }

        if (lastPopped != 0) {
            leftChild[i] = lastPopped;
        }

        monotoneStack.push_back(i);
    }

    // 叶子高度为 1。孩子的值一定小于父亲。
    vector<int> height(n + 1, 0);

    for (int currentValue = 1; currentValue <= n; ++currentValue) {
        int vertex = positionOfValue[currentValue];

        height[vertex] =
            1 + max(height[leftChild[vertex]],
                    height[rightChild[vertex]]);
    }

    int log = 1;
    while ((1 << log) <= n) {
        ++log;
    }

    // 求右侧、左侧第一个更大元素。
    vector<int> nextGreaterRight(n + 1, 0);
    vector<int> nextGreaterLeft(n + 1, 0);

    monotoneStack.clear();

    for (int i = n; i >= 1; --i) {
        while (!monotoneStack.empty() &&
               value[monotoneStack.back()] < value[i]) {
            monotoneStack.pop_back();
        }

        if (!monotoneStack.empty()) {
            nextGreaterRight[i] = monotoneStack.back();
        }

        monotoneStack.push_back(i);
    }

    monotoneStack.clear();

    for (int i = 1; i <= n; ++i) {
        while (!monotoneStack.empty() &&
               value[monotoneStack.back()] < value[i]) {
            monotoneStack.pop_back();
        }

        if (!monotoneStack.empty()) {
            nextGreaterLeft[i] = monotoneStack.back();
        }

        monotoneStack.push_back(i);
    }

    PersistentSegmentTree persistentTree(
        n, 2 * n * (log + 2) + 1
    );

    vector<int> rightVersion(n + 1, 0);
    vector<int> leftVersion(n + 1, 0);

    for (int i = n; i >= 1; --i) {
        rightVersion[i] = persistentTree.add(
            rightVersion[nextGreaterRight[i]], height[i]
        );
    }

    for (int i = 1; i <= n; ++i) {
        leftVersion[i] = persistentTree.add(
            leftVersion[nextGreaterLeft[i]], height[i]
        );
    }

    // ST 表：查询区间最大值的位置。
    vector<int> logarithm(n + 1, 0);

    for (int i = 2; i <= n; ++i) {
        logarithm[i] = logarithm[i / 2] + 1;
    }

    int sparseLevels = logarithm[n] + 1;

    vector<vector<int>> rangeMaximum(
        sparseLevels, vector<int>(n + 1, 0)
    );

    for (int i = 1; i <= n; ++i) {
        rangeMaximum[0][i] = i;
    }

    for (int level = 1; level < sparseLevels; ++level) {
        int half = 1 << (level - 1);
        int length = 1 << level;

        for (int i = 1; i + length - 1 <= n; ++i) {
            int first = rangeMaximum[level - 1][i];
            int second = rangeMaximum[level - 1][i + half];

            rangeMaximum[level][i] =
                value[first] > value[second] ? first : second;
        }
    }

    auto maximumPosition = [&](int left, int right) {
        int level = logarithm[right - left + 1];

        int first = rangeMaximum[level][left];
        int second =
            rangeMaximum[level][right - (1 << level) + 1];

        return value[first] > value[second] ? first : second;
    };

    vector<Query> queries(q);

    for (Query &query : queries) {
        cin >> query.left >> query.right >> query.rounds;

        int maximum =
            maximumPosition(query.left, query.right);

        int fromLeft =
            persistentTree.countAtMost(
                rightVersion[query.left], query.rounds
            ) -
            persistentTree.countAtMost(
                rightVersion[nextGreaterRight[maximum]],
                query.rounds
            );

        int fromRight =
            persistentTree.countAtMost(
                leftVersion[query.right], query.rounds
            ) -
            persistentTree.countAtMost(
                leftVersion[nextGreaterLeft[maximum]],
                query.rounds
            );

        query.pathLow =
            fromLeft + fromRight -
            (height[maximum] <= query.rounds);
    }

    // 离线统计区间内 height > t 的位置数。
    vector<int> vertices(n);
    iota(vertices.begin(), vertices.end(), 1);

    sort(vertices.begin(), vertices.end(),
         [&](int first, int second) {
             return height[first] > height[second];
         });

    vector<int> queryOrder(q);
    iota(queryOrder.begin(), queryOrder.end(), 0);

    sort(queryOrder.begin(), queryOrder.end(),
         [&](int first, int second) {
             return queries[first].rounds >
                    queries[second].rounds;
         });

    FenwickTree fenwick(n);
    int added = 0;

    for (int index : queryOrder) {
        while (added < n &&
               height[vertices[added]] >
                   queries[index].rounds) {
            fenwick.add(vertices[added]);
            ++added;
        }

        queries[index].rangeHigh =
            fenwick.rangeSum(
                queries[index].left,
                queries[index].right
            );
    }

    for (const Query &query : queries) {
        cout << query.rangeHigh + query.pathLow << '\n';
    }

    return 0;
}
```
