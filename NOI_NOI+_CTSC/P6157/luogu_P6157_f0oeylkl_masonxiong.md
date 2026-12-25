# 题目分析

我们可以把小 A，小 B 的问题都用这个问题概括：

- 给定集合 $S$，求 $x, y \in S$ 使得 $x \bmod y$ 最大。

我们可以按照 $x$ 和 $y$ 的大小关系分类讨论进行探究。

首先，对于 $x > y$ 的情况，此时有 $x \bmod y < y$。显然不如我们选择 $y \bmod x = y$ 优。

那么，满足 $x \bmod y$ 最大的 $x, y$ 一定满足 $x < y$，此时有 $x \bmod y = x$，那么我们应当使 $x$ 尽可能大，同时还需要保证 $y > x$。

显然 $x$ 取集合次大值，$y$ 取集合最大值时最优。

接下来解决小 A 的问题：

- 单点加。
- 求区间最大值和区间**严格**次大值。

先考虑序列上怎么做。使用线段树，节点维护区间最大值、区间次大值，节点合并不难实现（实在不会可以看代码）。上树的话直接套树链剖分即可。

然后我们解决小 B 的问题：

- 单点加。
- 删除两个数，然后求全局**严格**次大值。

显然可以用平衡树，别的不知道了。

# 代码实现

平衡树使用 `std::multiset` 实现。你需要注意以下的实现细节：

- 不能直接用 `std::set<int>`，因为点权可重。
- 不能直接 `S.erase(value)`，因为这回删除**所有**值为 `value` 的元素，而你应该只会想删除一个，你应该写 `S.erase(S.find(value))`。
- 查询次大值不能直接 `*std::prev(S.end(), 2)`，因为我们需要查询**严格次大值**，你需要使用 `*std::prev(S.lower_bound(*S.rbegin()))`。

```cpp
#include <bits/stdc++.h>

constexpr int Maxn = 1e5 + 5, Infinity = std::numeric_limits<int>::max();

int n, q, t, o, u, v;
std::multiset<int, std::greater<int>> valueSet;
std::array<std::pair<int, int>, Maxn << 2> segmentTree;
std::array<int, Maxn> value, depth, parent, size, child, dfn, rank, top;
std::array<std::vector<int>, Maxn> tree;

std::pair<int, int> merge(std::pair<int, int> lhs, std::pair<int, int> rhs) {
    return std::make_pair(
        std::max(lhs.first, rhs.first),
        std::max(
            lhs.first >= rhs.first ? lhs.second : lhs.first,
            rhs.first >= lhs.first ? rhs.second : rhs.first
        )
    );
}

void build(int current, int left, int right) {
    if (left == right)
        return void(segmentTree[current] = std::make_pair(value[rank[left]], -Infinity));
    build(current << 1, left, (left + right) >> 1), build(current << 1 | 1, ((left + right) >> 1) + 1, right);
    segmentTree[current] = merge(segmentTree[current << 1], segmentTree[current << 1 | 1]);
}

void modify(int position, int newValue, int current, int left, int right) {
    if (position < left || right < position)
        return;
    if (position <= left && right <= position)
        return void(segmentTree[current] = std::make_pair(newValue, -Infinity));
    modify(position, newValue, current << 1, left, (left + right) >> 1), modify(position, newValue, current << 1 | 1, ((left + right) >> 1) + 1, right);
    segmentTree[current] = merge(segmentTree[current << 1], segmentTree[current << 1 | 1]);
}

std::pair<int, int> query(int queryLeft, int queryRight, int current, int left, int right) {
    if (queryRight < left || right < queryLeft)
        return std::make_pair(-Infinity, -Infinity);
    if (queryLeft <= left && right <= queryRight)
        return segmentTree[current];
    return merge(query(queryLeft, queryRight, current << 1, left, (left + right) >> 1), query(queryLeft, queryRight, current << 1 | 1, ((left + right) >> 1) + 1, right));
}

void firstDFS(int current, int previous) {
    parent[current] = previous, depth[current] = depth[previous] + 1, size[current] = 1;
    for (int next : tree[current])
        if (next != previous && (firstDFS(next, current), size[current] += size[next], size[next] > size[child[current]]))
            child[current] = next;
}

void secondDFS(int current, int chainTop) {
    dfn[current] = ++t, rank[t] = current, top[current] = chainTop;
    if (child[current] && (secondDFS(child[current], chainTop), true))
        for (int next : tree[current])
            if (next != parent[current] && next != child[current])
                secondDFS(next, next);
}

std::pair<int, int> pathQuery(int x, int y) {
    std::pair<int, int> answer(-Infinity, -Infinity);
    for (; top[x] != top[y]; x = parent[top[x]]) {
        depth[top[x]] < depth[top[y]] && (std::swap(x, y), true);
        answer = merge(answer, query(dfn[top[x]], dfn[x], 1, 1, n));
    }
    depth[x] > depth[y] && (std::swap(x, y), true);
    return merge(answer, query(dfn[x], dfn[y], 1, 1, n));
}

int main() {
    std::cin.tie(nullptr)->sync_with_stdio(false);
    std::cin >> n;
    for (int i = n; --i; ) {
        std::cin >> u >> v;
        tree[u].push_back(v), tree[v].push_back(u);
    }
    std::for_each(value.begin() + 1, value.begin() + n + 1, [](int& i) -> void { std::cin >> i, valueSet.insert(i); });
    firstDFS(1, 1), secondDFS(1, 1), build(1, 1, n);
    for (std::cin >> q; q--; ) {
        if (std::cin >> o >> u >> v, o == 0) {
            valueSet.erase(valueSet.find(value[u])), valueSet.insert(value[u] += v), modify(dfn[u], value[u], 1, 1, n);
        } else if (o == 1) {
            std::pair<int, int> Aanswer = pathQuery(u, v);
            if (Aanswer.first == -Infinity || Aanswer.second == -Infinity) {
                std::cout << "-1\n";
            } else {
                valueSet.erase(valueSet.find(Aanswer.first)), valueSet.erase(valueSet.find(Aanswer.second));
                std::cout << Aanswer.second << ' ' << *valueSet.upper_bound(*valueSet.begin()) << '\n';
                valueSet.insert(Aanswer.first), valueSet.insert(Aanswer.second);
            }
        }
    }
    return 0;
}
```
