### 思路

设两个棋子分别位于 $(a,b)$ 和 $(c,d)$。由于这是一个无偏组合游戏，一步必胜走法恰好是所有能够走到必败态的合法走法。因此，问题的关键是判断哪些局面是必败态。

先考虑两个棋子同行或同列的情况。

如果两个棋子同行且相邻，例如位于 $(a,b)$ 和 $(a+1,b)$，那么这是一个必败态。对手无论怎样移动，我们都能重新得到一个相邻局面：

- 如果左边棋子继续向左移动到 $(a',b)$，就把右边棋子移动到 $(a'+1,b)$。
- 如果某个棋子减小纵坐标，就把另一个棋子的纵坐标减小到相同值。
- 右边棋子不能减小横坐标，因为中间已经没有空格。

每次应对后，两个棋子仍然同行且相邻。对同列相邻的情况也完全相同。

反过来，如果两个同行棋子的距离大于 $1$，可以直接把右边棋子移动到左边棋子的右侧一格，得到相邻必败态。因此，同行局面中恰好只有相邻局面是必败态；同列局面也一样。

接下来考虑两个棋子既不同行也不同列的情况。此时一个棋子沿横向或纵向移动，都不可能碰到另一个棋子，所以四个坐标中的任意一个都可以独立减小。棋子的阻挡只会影响移动后到达的同行或同列局面，而不会限制当前这一步。

固定前三个坐标 $a,b,c$，定义集合

$$
P(a,b,c)=\{d\mid ((a,b),(c,d))\text{ 是必败态}\}.
$$

当 $a=c$ 时，两枚棋子同列。根据前面的结论，有

$$
P(a,b,a)=\{b-1,b+1\}\cap\mathbb Z_{\ge 0}.
$$

当 $|a-c|=1$ 时，如果 $d=b$，两枚棋子同行且相邻，所以这是必败态。如果 $d\ne b$，可以把 $b,d$ 中较大的一个减小到较小的一个，得到同行相邻局面。因此

$$
P(a,b,c)=\{b\}.
$$

剩下 $|a-c|>1$ 的情况。收集所有通过减小前三个坐标之一能够到达的必败态的第四个坐标：

$$
\begin{aligned}
S(a,b,c)={}&
\bigcup_{0\le a'<a}P(a',b,c)\\
&{}\cup\bigcup_{0\le b'<b}P(a,b',c)\\
&{}\cup\bigcup_{0\le c'<c}P(a,b,c').
\end{aligned}
$$

此时有

$$
P(a,b,c)=\{\operatorname{mex}S(a,b,c)\},
$$

其中 $\operatorname{mex}S$ 表示不在集合 $S$ 中的最小非负整数。

设 $m=\operatorname{mex}S(a,b,c)$。按照 mex 的定义：

- 对每个 $d<m$，都有 $d\in S$，所以局面 $(a,b,c,d)$ 能通过减小前三个坐标之一到达必败态，是必胜态。
- 当 $d=m$ 时，减小前三个坐标无法到达必败态；减小 $d$ 只会到达某个 $d'<m$，而这些局面都是必胜态，所以当前局面是必败态。
- 当 $d>m$ 时，可以直接把 $d$ 减小为 $m$，到达必败态，所以当前局面是必胜态。

另外，$m$ 不会等于 $b$。因为 $|a-c|>1$ 时，可以减小较大的横坐标，使两个横坐标相差 $1$；对应的同行相邻必败态已经保证 $b\in S(a,b,c)$。

于是，每组固定的 $a,b,c$ 至多对应两个必败的 $d$；只有 $a=c$ 时可能有两个，其余情况恰好有一个。

直接枚举三个方向上的所有历史状态求 mex 会太慢。可以分别维护三个集合：

- `sa[b][c]`：所有 $a'<a$ 的 $P(a',b,c)$ 之并集；
- `sb[a][c]`：所有 $b'<b$ 的 $P(a,b',c)$ 之并集；
- `sc[a][b]`：所有 $c'<c$ 的 $P(a,b,c')$ 之并集。

按照 $a,b,c$ 的字典序枚举，计算当前状态时，这三个集合恰好已经包含所有需要的信息。用 `uint64_t` 数组表示集合，三个集合按位或以后即可求 mex。

虽然棋盘坐标最大只有 $299$，mex 可能暂时超过 $299$，所以不能只保存前 $300$ 位。集合 $S$ 至多包含 $a+b+c+1\le 898$ 个值，因此 mex 不超过 $898$。代码使用 $1024$ 位，足以覆盖所有情况。

最后统计答案时不需要枚举一条移动线上的所有位置。固定另外三个坐标后，必败的目标坐标至多有两个，可以直接查表。利用交换两个棋子、交换横纵坐标的对称性，四种移动对应的目标集合分别为：

- 减小 $a$：查询 $P(d,c,b)$；
- 减小 $b$：查询 $P(c,d,a)$；
- 减小 $c$：查询 $P(b,a,d)$；
- 减小 $d$：查询 $P(a,b,c)$。

查询得到的坐标还必须小于原坐标，并且不能越过另一个棋子。逐一检查这些条件即可。

### 复杂度分析

设棋盘边长为 $B=300$，位集长度为 $L=1024$。

预处理共有 $B^3$ 个状态，每次最多扫描 $L/64=16$ 个机器字，时间复杂度为

$$
O\left(B^3\cdot\frac{L}{64}\right).
$$

每组询问只进行常数次查表，时间复杂度为 $O(1)$，全部询问的时间复杂度为 $O(n)$。

`f` 数组占用 $O(B^3)$ 空间，三个方向的位集占用 $O(B^2L/64)$ 个 `uint64_t`，总空间复杂度为

$$
O\left(B^3+B^2\cdot\frac{L}{64}\right).
$$

实际内存占用约为 $90\text{ MB}$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int B = 300;
constexpr int W = 16;  // 16 * 64 = 1024

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    const int lines = B * B;

    // sa[b][c]：所有更小 a 对应的必败 d 之并集。
    // sb[a][c]：所有更小 b 对应的必败 d 之并集。
    // sc[a][b]：所有更小 c 对应的必败 d 之并集。
    vector<unsigned long long> sa((size_t)lines * W);
    vector<unsigned long long> sb((size_t)lines * W);
    vector<unsigned long long> sc((size_t)lines * W);

    // a != c 时，f[a][b][c] 是唯一使局面必败的 d。
    vector<unsigned short> f((size_t)B * B * B);

    auto add = [](unsigned long long *s, int x) {
        s[x >> 6] |= 1ULL << (x & 63);
    };

    for (int a = 0; a < B; ++a) {
        for (int b = 0; b < B; ++b) {
            auto *pc = &sc[(size_t)(a * B + b) * W];

            for (int c = 0; c < B; ++c) {
                auto *pa = &sa[(size_t)(b * B + c) * W];
                auto *pb = &sb[(size_t)(a * B + c) * W];
                size_t id = ((size_t)a * B + b) * B + c;

                if (a == c) {
                    // 同列时，纵坐标相邻的两个局面是必败态。
                    if (b > 0) {
                        add(pa, b - 1);
                        add(pb, b - 1);
                        add(pc, b - 1);
                    }

                    add(pa, b + 1);
                    add(pb, b + 1);
                    add(pc, b + 1);
                } else {
                    int d = 0;

                    if (abs(a - c) == 1) {
                        // 同行且横坐标相邻。
                        d = b;
                    } else {
                        // 求 sa[b][c]、sb[a][c]、sc[a][b] 之并集的 mex。
                        for (int k = 0; k < W; ++k) {
                            unsigned long long mask =
                                pa[k] | pb[k] | pc[k];

                            if (~mask) {
                                d = k * 64 + __builtin_ctzll(~mask);
                                break;
                            }
                        }
                    }

                    f[id] = (unsigned short)d;

                    add(pa, d);
                    add(pb, d);
                    add(pc, d);
                }
            }
        }
    }

    // 固定前三个坐标后，统计第四个坐标在 [low, old) 中
    // 有多少个取值会得到必败态。
    auto count_target = [&](int a, int b, int c,
                            int low, int old) {
        int res = 0;

        if (a == c) {
            if (b > 0 && low <= b - 1 && b - 1 < old) {
                ++res;
            }
            if (low <= b + 1 && b + 1 < old) {
                ++res;
            }
        } else {
            int d = f[((size_t)a * B + b) * B + c];
            if (low <= d && d < old) {
                ++res;
            }
        }

        return res;
    };

    int n;
    cin >> n;

    while (n--) {
        int a, b, c, d;
        cin >> a >> b >> c >> d;

        --a;
        --b;
        --c;
        --d;

        int ans = 0;
        int low;

        // 减小 a。若两棋子同行且第一个棋子在右边，
        // 新横坐标必须严格大于 c。
        low = (b == d && a > c ? c + 1 : 0);
        ans += count_target(d, c, b, low, a);

        // 减小 b。
        low = (a == c && b > d ? d + 1 : 0);
        ans += count_target(c, d, a, low, b);

        // 减小 c。
        low = (b == d && c > a ? a + 1 : 0);
        ans += count_target(b, a, d, low, c);

        // 减小 d。
        low = (a == c && d > b ? b + 1 : 0);
        ans += count_target(a, b, c, low, d);

        cout << ans << '\n';
    }

    return 0;
}
```
