# 题目分析

先对问题进行转化。

很难观察到的是，在将操作离线后，这题相当于**按照 DFS 序给出了一个物品森林**。

我们不妨添加一个空物品（体积和价值都为 $0$，显然这样的物品在完全背包中不起作用）作为超级根节点，使得这个森林变为一棵树。

那么你现在需要求的是：对于从每个节点到根节点的物品链，求它的完全背包。

## 乱搞做法 #1

如果你在树上跑朴素的树形动态规划一次性解决所有答案，空间复杂度是 $O(qV)$ 的。但是你发现序列上完全背包可以滚动数组，空间复杂度是 $O(q+V)$ 的。

这个时候我们掏出乱搞做法：对于每个叶子到根的链求一次完全背包，空间复杂度降低到 $O(q+V)$ 但是时间复杂度变为 $O(V\cdot s)$（其中 $s$ 为叶子深度之和），可以构造这样一棵树来卡掉：

- 一条长度为 $\frac q2$ 的链。
- 将此链的下端改为一个 $\frac q2$ 的菊花。

## 乱搞做法 #2

所谓 BFS 滚动数组。

注意到**树上完全背包是从上到下的**，那么：

- 若一个节点已经 DFS 了其全部儿子，那么这个节点将不再会被使用。

那么你可以直接扔掉这个节点的转移数组。时间复杂度 $O(qV)$，空间复杂度 $O(V\cdot w)$（其中 $w$ 是树的宽度，也就是深度相同的节点的数量的最大值）。可以构造这样一棵树来卡掉：

- 共三层，第二层和第三层的节点个数均为 $\frac q2$。

**然而实际上此解法的空间常数较小**，空间限制 64MB 是卡不掉的。

## 正确做法

注意到**树上完全背包是从上到下的**，那么：

- 若一个节点已经 DFS 了其全部儿子，那么这个节点将不再会被使用。

换句话说，若我们为每个节点指定一个“关键儿子”，那么：

- 若一个节点已经 DFS 了其全部非关键儿子，那么这个节点的转移数组可以直接给它的关键儿子使用。

我们定义一个节点的“关键边”为这个节点连向其关键儿子的边。我们再定义“关键链”为极长的连续的关键边连成的链。

根据我们的结论，一条关键链上只需要使用一个转移数组。于是你考虑让关键链数量尽可能少。

一种很好的方法是：令一个节点关键儿子为该节点全部儿子中，子树节点数量最多的儿子。这是所谓重链剖分。

接下来我们证明树上的任意一条路径 $(u,v)$ 可以被分成不超过 $O(\log n)$ 条关键链。首先我们知道，每当我们经过一条非关键边，所在的子树的节点个数会减半，反证法不难证明。

然后我们将这条路径拆成从最近公共祖先向左走和向右走两个部分，两个部分的长度至多是 $O(n)$ 的，那么经过非关键边数量就是 $O(\log n)$ 的。

因为一条非关键边一定连接了两条关键链，所以经过关键链数量也是 $O(\log n)$ 的。

**但是这并不保证整棵树的关键链条数是 $O(\log n)$ 的**。可以构造菊花卡满。

于是你应当先 DFS 一个节点的非关键儿子，转移结束后立刻回收其空间，此时空间复杂度为 $O(V\cdot c)$（其中 $c$ 是从一个叶子到根所经过的关键链数量的最大值）的。

根据我们前面的证明，$c$ 为 $O(\log q)$，于是总体时间复杂度 $O(qV)$，空间复杂度降到 $O(V\log q)$ 可以通过。

# 代码实现

```cpp
#include <bits/stdc++.h>

constexpr int Maxq = 2e4 + 5, Maxv = 2e4 + 5;

int q, v, x, y;
std::vector<std::pair<int, int>> items;
std::array<std::vector<int>, Maxq> tree;
std::stack<int, std::vector<int>> stack;
std::array<int, Maxq> id, size, answer, child;
std::array<std::array<int, Maxv>, 33 - __builtin_clz(Maxq)> F;

void firstDFS(int current) {
    size[current] = 1;
    for (int next : tree[current]) {
        firstDFS(next);
        size[current] += size[next];
        if (size[next] > size[child[current]])
            child[current] = next;
    }
}

void secondDFS(int current, int carray, int parray) {
    auto item = items[current - 1];
    for (int i = 0; i <= v; i++) {
        F[carray][i] = F[parray][i];
        if (i >= item.first)
            F[carray][i] = std::max(F[carray][i], F[carray][i - item.first] + item.second);
        answer[current] = std::max(answer[current], F[carray][i]);
    }
    for (int next : tree[current])
        if (next != child[current])
            secondDFS(next, carray + 1, carray);
    if (child[current])
        secondDFS(child[current], carray, carray);
}

int main() {
    std::cin.tie(nullptr)->sync_with_stdio(false);
    std::cin >> q >> v, items.emplace_back(0, 0), stack.push(1);
    for (int i = 0; i < q; i++) {
        std::string o;
        if (std::cin >> o, o == "erase") {
            stack.pop();
        } else if (o == "add") {
            std::cin >> x >> y;
            items.emplace_back(x, y);
            if (!stack.empty())
                tree[stack.top()].push_back(items.size());
            stack.push(items.size());
        }
        if (!stack.empty())
            id[i] = stack.top();
    }
    firstDFS(1), secondDFS(1, 1, 0);
    for (int i = 0; i < q; i++)
        std::cout << answer[id[i]] << '\n';
    return 0;
}
```
