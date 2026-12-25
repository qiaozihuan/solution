[P4366 [Code+#4] 最短路](https://www.luogu.com.cn/problem/P4366)

## 题意简述

有一张 $N$ 个点的完全图，第 $i$ 个点和第 $j$ 个点之间边的边权为 $(i \oplus j) \times C$，其中 $C$ 是一个给定的常数，此外给定 $M$ 条有向边。给定两点 $A, B$，求两点间的最短路。

## 分析

### 引入

$N \le 10 ^ 5$，显然无法将完全图中的每条边全部存下。我们希望找到一些多余的边。具体地，在最短路模型中，这些边可以被其他的路径替代。

例如，第 $2$ 个点与第 $7$ 个点之间有一条边权为 $(2 \oplus 7) \times C = 5 \times C$ 的边。同时我们发现，从第 $2$ 个点到第 $3$ 个点，再从第 $3$ 个点到第 $7$ 个点，所需代价为 $(2 \oplus 3) \times C + (3 \oplus 7) \times C = 5 \times C$。因此第 $2$ 个点与第 $7$ 个点之间这条边是多余的，因为它可以被 $2 \to 3 \to 7$ 这条路径替代。

### 结论

一般地，我们希望找出所有多余的边。具体地，对于 $i, j$，如果存在序列 $\{ t_s \} \ (i, j \notin \{ t_s \})$ 满足

$$
i \oplus j = (i \oplus t _ 1) + (t _ 1 \oplus t _ 2) + \cdots + (t _ {s - 1} \oplus t _ s) + (t _ s \oplus j)
$$

那么第 $i$ 个点和第 $j$ 个点之间的边就是多余的，因为它可以被 $i \to t _ 1 \to \cdots \to t _ s \to j$ 这条路径替代。

**结论是：当且仅当 $i$ 和 $j$ 在二进制下有且仅有 $1$ 位不同时，第 $i$ 个点和第 $j$ 个点之间的边不是多余的。**例如 $(10100) _ 2$ 与 $(10110) _ 2$ 满足要求，而 $(10100) _ 2$ 与 $(10111) _ 2$ 不满足要求。以下给出证明。

### 证明

为表述方便，下文中对于任意二进制数，我们称其最低位为第 $0$ 位，其他从右往左依次为第 $1$ 位、第 $2$ 位等。

#### 必要性

首先我们证明这些边是必需的，它们无法被其他边替代。

首先证明 $s = 1$，即只有一个 $t$ 时命题成立。

对于满足有且仅有 $1$ 位不同的 $i, j \ (i < j)$，假设存在 $t$ 满足 $t \ne i, j$ 且 $i \oplus j = (i \oplus t) + (t \oplus j)$。

设 $i, j$ 第 $k$ 位不同，则显然有 $i$ 的第 $k$ 位为 $0$，$j$ 的第 $k$ 位为 $1$，$i \oplus j = 2 ^ k$。设 $t$ 的第 $k$ 位为 $x \ (x \in \{ 0, 1 \})$。注意到 $(i \oplus t) + (t \oplus j)$ 的第 $k$ 位 $(x \oplus 0) + (x \oplus 1) = 1$，所以 $(i \oplus t) + (t \oplus j) \ge 2 ^ k$。而根据假设 $(i \oplus t) + (t \oplus j) = i \oplus j = 2 ^ k$，所以 $(i \oplus t) + (t \oplus j)$ 除了第 $k$ 位都为 $0$，$t$ 除了第 $k$ 位都和 $i, j$ 一样。那么 $x = 0$ 时 $t = i$，$x = 1$ 时 $t = j$，无论哪种都和 $t \ne i, j$ 矛盾。因此假设不成立，这样的 $t$ 不存在。

这可以推广到 $s \ne 1$ 的情形，考察 $t _ 1, t _ s$ 同理得证。

#### 充分性

首先我们证明：**若 $i, j$ 满足 $j = i + 2 ^ k$，则 $i, j$ 之间的边可以被结论中的边构成的路径替代**。

第一种情况：$j = i + 2 ^ k$ 中 $i + 2 ^ k$ 没有导致进位，例如 $(10110) _ 2 = (10100) _ 2 + (10) _ 2$。这种情况就是我们结论中保留的边。

第二种情况：$j = i + 2 ^ k$ 中 $i + 2 ^ k$ 导致了进位，例如 $(10110) _ 2 = (10101) _ 2 + (1) _ 2$。这种情况应该是这样的：

$$
\begin{aligned}
    i = (\cdots 0 &\underbrace{11 \cdots 11} _ {\text{若干个 }1} \cdots) _ 2 \\
    j = (\cdots 1 &\underbrace{00 \cdots 00} _ {\text{若干个 }0} \cdots) _ 2 \\
    i \oplus j = (0001&11\cdots11000) _ 2
\end{aligned}
$$

$i$ 和 $j$ 在其他位（也就是省略号的部分）都是一样的，加上 $2 ^ k$ 后导致了一连串的进位。我们希望能找到 $t$ 满足 $t \ne i, j$ 且 $i \oplus j = (i \oplus t) + (t \oplus j)$。$t$ 的构造方法是 $t = (\cdots 000 \cdots 00 \cdots ) _ 2$，即 $t$ 在 $i, j$ 不同的位上都取 $0$，其他位与 $i, j$ 相同。

$$
\begin{aligned}
    t = (\cdots 000 &\cdots 00 \cdots ) _ 2 \\
    i \oplus t = (000 011 &\cdots 11 000) _ 2 \\
    t \oplus j = (000 100 &\cdots 00 000) _ 2
\end{aligned}
$$

显然可以验证 $i \oplus j = (i \oplus t) + (t \oplus j)$ 成立。

存在特殊情况 $i = (\cdots 011 \cdots 11) _ 2, j = (\cdots 100 \cdots 00) _ 2$，即 $k = 0$。此时我们构造的 $t$ 为 $0$，而题目要求的是 $1 \sim n$ 间的最短路。为此我们人为地引入第 $0$ 个点。对于第 $0$ 个点使用相同的方法连边，这样就解决了特殊情况。

综上，对于满足 $j = i + 2 ^ k$ 的 $i, j$，若 $i + 2 ^ k$ 不进位则 $i, j$ 之间有一条边，若 $i + 2 ^ k$ 进位则可以找到等价的一条路径。所以我们解决了 $i, j$ 满足 $j = i + 2 ^ k$ 的情况。显然，对于任意 $i, j \ (i < j)$，$i$ 加上若干个 $2 ^ k$ 总能得到 $j$，因此等价的路径总是存在，证毕。

### 复杂度分析

边的数量为 $m = \operatorname{O}(N \log N + M)$，使用堆优化的 Dijkstra 求最短路的时间复杂度为 $\operatorname{O}(m \log m)$。极限情况下 $m$ 在 $2 \times 10 ^ 6$​ 左右，较为勉强但可以通过。

## 实现

提供一种优雅的连边方法：

```cpp
for (int i = 0; i <= n; i++)
    for (int j = 1; j <= n; j <<= 1)
        if ((i ^ j) <= n)
            e[i].push_back({i ^ j, c * j});
```

`j` 即为 $2 ^ k$，`i ^ j` 会把 `i` 的第 $k$ 位自动取反。具体地，若 `i` 的第 $k$ 位为 $0$，则会连接 `i` 和 `i + j`；若 `i` 的第 $k$ 位为 $1$，则会连接 `i` 和 `i - j`。这样跑完之后就会连完所有的双向边。

完整代码：

```cpp
#include <cstring>
#include <iostream>
#include <bitset>
#include <vector>
#include <queue>

using namespace std;

struct E
{
    int v, w;
    friend bool operator>(E _a, E _b) { return _a.w > _b.w; }
};

const int N = 1e5, INF = 1e9;
int n, c, a, b;
int dis[N + 5];
bitset<N + 5> vis;
vector<E> e[N + 5];
priority_queue<E, vector<E>, greater<E>> pq;

void dijkstra()
{
    fill(dis, dis + n + 1, INF); // 注意 dis[0] = INF
    dis[a] = 0;
    pq.push({a, 0});

    while (!pq.empty())
    {
        int u = pq.top().v;
        pq.pop();
        if (vis[u])
            continue;
        if (u == b) // 卡常小技巧
            return;
        vis[u] = true;
        for (auto x : e[u])
        {
            int v = x.v, w = x.w;
            if (dis[v] > dis[u] + w)
            {
                dis[v] = dis[u] + w;
                pq.push({v, dis[v]});
            }
        }
    }
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    int m;

    cin >> n >> m >> c;
    for (int i = 1; i <= m; i++)
    {
        int f, t, v;
        cin >> f >> t >> v;
        e[f].push_back({t, v});
    }
    cin >> a >> b;

    for (int i = 0; i <= n; i++) // 建边
        for (int j = 1; j <= n; j <<= 1)
            if ((i ^ j) <= n)
                e[i].push_back({i ^ j, c * j});

    dijkstra();

    cout << dis[b] << "\n";

    return 0;
}
```
