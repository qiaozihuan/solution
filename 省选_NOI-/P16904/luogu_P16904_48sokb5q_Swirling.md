好题喵。应该升紫。

博弈论题目通常采用对称的 trick，我们尝试在本题中套用这个技巧。即 A 选择第 $j$ 列，B 就选择第 $m - j + 1$ 列，这个为什么是对的？~~我也不知道~~。

:::info[证明]

游戏由 $\frac{m}{2}$ 对独立的对称列组成。在任何一对列中，后操作的人拥有绝对优势：
- 如果 B 后手，他可以选同一行改成 $0$ 或 $K$，把差值拉到最大。
- 如果 A 后手，她可以选同一行改成一样的值，把差值变成 $0$。

假设 A 操作了第 $j$ 列，而 B 没有操作第 $m-j+1$ 列，而是操作了一个全新的第 $x$ 列。那么 A 下一步一定会立刻操作第 $m-x+1$ 列。

1. 在 $x$ 这对列中，B 变成了先手，A 拿到了后手。让这对列的收益变为 $0$。B 血亏（。
2. 相反，如果 B 刚才直接操作 $m-j+1$ 列，他拿到的就是后手优势，可以使这对列的收益最大化。

得证。

:::

那么这道题就可以被拆成 $\frac{m}{2}$ 个 $m = 2$ 的情况，我们单独考虑 $m = 2$。令 $b_{i} = |a_{i, 1} - a_{i, 2}|, C(x) = \max(x, K - x)$（$C(a_{i, 1})$ 的定义为当 B 修改 $a_{i, 2}$ 时的最大 $b_{i}$，因为他肯定将 $a_{i, 2}$ 修改为 $0$ 或 $K$ 时是最优秀的）。

对于一个位置 $i$，我们考虑如果 A 将 $a_{i, 1}$ 修改为 $x$ 会发生什么。首先 $b_{i}$ 变为 $|x - a_{i, 2}|$；其次 B 会在 $a_{j, 2}$ 中选择一个**收益最大**的位置修改，即取到 $\max \{ C(a_{j, 1}) - b_{j} \}$ 的 $j$，我们就能整理出一个修改 $i$ 的收益式子（令 $T$ 为修改前的 $a_{i, 1}$）：

$$
b_i - |T - a_{i, 2}| + \max \{ C(a_{j, 1}) - b_j \},
$$

不难看出是一个单谷的结构，直接三分即可，时间复杂度 $\mathcal{O}(nm\log_{3/2}k)$。可以通过，不过我们尝试继续优化。

将后面的 $\max$ 式子拆成 $j = i$ 与 $j \ne i$ 两部分：

$$
\begin{align*}
&=  \max(b_i + C(x) - b_i, \max \{ C(a_{j, 1}) - b_j \}) - |T - a_{i, 2}|\\
&= \max(C(x), M + b_i) - |T - a_{i, 2}|\\
&= \max(x, K - x, M + b_i) - |T - a_{i, 2}|
\end{align*}
$$

（其中 $M$ 是 $i\ne j$ 的 $C(a_{j, 1}) - b_j$ 的最大值，这个可以通过预处理最大与次大完成。）

你会发现，我们要最小化的函数变成了一个分段线性函数 $g(x) = \max(\{x, K - x, M + |x - T|\})$。这个函数可以进一步拆解为两条直线的最大值：

$$g(x) = \max(x + \max(0, M - T), -x + \max(K, M + T))$$

令 $A = \max(0, M - T)$，$B = \max(K, M + T)$。两条直线的交点横坐标在 $x = \frac{B - A}{2}$，因为在这个交点处函数取得绝对的极小值，所以最优的整数 $x$ 一定在 $\frac{B - A}{2}$ 的相邻整数中产生。这就把 $O(\log_{3/2} k)$ 的三分直接化为了 $O(1)$。

时间复杂度 $\mathcal{O}(nm)$。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long
const int N = 2005, inf = 0x3f3f3f3f3f3f3f3f;
int n, m, k, a[N][N], b[N][N], r;
signed main() {
    std::ios::sync_with_stdio(0), std::cin.tie(0), std::cout.tie(0);
    std::cin >> n >> m >> k;
    for (int i = 1; i <= n; ++i) for (int j = 1; j <= m; ++j) std::cin >> a[i][j];
    for (int i = 1; i <= n; ++i) for (int j = 1; j <= m / 2; ++j)
        r += (b[i][j] = std::abs(a[i][j] - a[i][m - j + 1]));
    for (int j = 1; j <= m / 2; ++j) {
        int L = m - j + 1;
        int x1 = -inf, y1 = -inf, p1 = -1;
        int x2 = -inf, y2 = -inf, p2 = -1;
        for (int i = 1; i <= n; ++i) {
            int g1 = std::max(a[i][L], k - a[i][L]) - b[i][j];
            if (g1 > x1) { y1 = x1; x1 = g1; p1 = i; }
            else if (g1 > y1) y1 = g1;
            int g2 = std::max(a[i][j], k - a[i][j]) - b[i][j];
            if (g2 > x2) { y2 = x2; x2 = g2; p2 = i; }
            else if (g2 > y2) y2 = g2;
        } int mn = inf;
        for (int i = 1; i <= n; ++i) {
            int M1 = (i == p2) ? y2 : x2;
            int t1 = a[i][L];
            int A1 = std::max(0ll, M1 - t1), B1 = std::max(k, M1 + t1);
            int v1 = (B1 - A1) / 2;
            for (int v = std::max(0ll, v1 - 1); v <= std::min(k, v1 + 1); ++v)
                mn = std::min(mn, std::max({v, k - v, M1 + std::abs(v - t1)}) - b[i][j]);
            int M2 = (i == p1) ? y1 : x1;
            int t2 = a[i][j];
            int A2 = std::max(0ll, M2 - t2), B2 = std::max(k, M2 + t2);
            int v2 = (B2 - A2) / 2;
            for (int v = std::max(0ll, v2 - 1); v <= std::min(k, v2 + 1); ++v)
                mn = std::min(mn, std::max({v, k - v, M2 + std::abs(v - t2)}) - b[i][j]);
        } r += mn;
    }
    std::cout << r << '\n';
    return 0;
}
```
:::
