本题有两个关键点：**向左、向右的可达关系可以分别计算**；固定新增水路的位置后，**新增的可达对数等于两个区间长度的乘积**。

先考虑一个编号较小的水塔 $i$，如何到达右侧的居民点 $j$。如果某条路径途中向左走，之后又回到原来的纵线，那么这一段可以替换为沿该纵线向上走。因此，只要 $i$ 能到达 $j$，就一定存在一条只使用向右水路和纵向水路的路径。

向左的情况同理。所以，新增一条向右水路只会改变“水塔编号小于居民点编号”的可达关系，向左的可达关系保持不变。下面先只考虑已有的向右水路。

将这些水路按高度 $Y$ 从小到大排序，同一高度按起点编号 $X$ 从小到大排序。这样，同一高度上连续向右流动的过程，就对应依次经过排序后的水路。

我们枚举在这个序列的哪个分界处插入新水路，并允许新水路连接任意相邻两条纵线。这个枚举不会漏解，也不会高估最优答案：

- 对于实际修建的一条水路，将它按照相同规则插入序列，就保留了所有向右的可达路径，因此实际最优方案一定会被考虑到。
- 对于序列中的任意插入方案，可以把新水路放在前后水路的高度之间；如果分界处前后的水路等高，就放在这个共同高度。序列中能够经过的路径，在实际布局中仍然合法，因此计算出的收益一定可以实现。

这里尤其需要注意：**同一高度的水路必须逐条处理，并在中间检查答案，不能整组处理完后才检查。**

例如，同一高度已有 $1\to2$ 和 $3\to4$ 两条水路，新增 $2\to3$ 就能把它们连成一整条水路。序列中对应的插入位置，正好在两条已有水路之间。

---

扫描过程中，把已经处理的水路称为前缀，尚未处理的水路称为后缀。为了计算在当前分界处添加 $x\to x+1$ 的收益，维护两个数组：

- $L_i$：只使用前缀水路，能够到达第 $i$ 条纵线的最小水塔编号。
- $R_i$：从第 $i$ 条纵线出发，只使用后缀水路，能够到达的最大居民点编号。

因为现在只考虑向右水路，能到达第 $i$ 条纵线的水塔恰好构成区间 $[L_i,i]$。这是因为，最左侧水塔到达第 $i$ 条纵线的路径会依次经过中间各条纵线，中间的水塔也可以向上等待，再接入这条路径。

类似地，从第 $i$ 条纵线出发，能够到达的居民点恰好构成区间 $[i,R_i]$。

这两个数组都单调不降，即 $L_i\le L_{i+1}$、$R_i\le R_{i+1}$。例如，能够到达第 $i+1$ 条纵线的较左侧水塔，一定先经过第 $i$ 条纵线，所以 $L_i\le L_{i+1}$。

现在添加 $x\to x+1$。能够到达第 $x$ 条纵线，但尚不能到达第 $x+1$ 条纵线的水塔，恰好是区间 $[L_x,L_{x+1}-1]$ 中的水塔。只有这些水塔可能获得新的可达关系：已经能到达第 $x+1$ 条纵线的水塔不需要新水路，不能到达第 $x$ 条纵线的水塔则无法使用新水路。

对于这些水塔，原来在分界处最远只能到达第 $x$ 条纵线，所以最终最远能够到达的居民点恰好是 $R_x$。添加新水路后，它们可以到达第 $x+1$ 条纵线，最终最远能够到达 $R_{x+1}$。因此，每个这样的水塔都恰好增加 $R_{x+1}-R_x$ 个可达居民点。

于是，添加 $x\to x+1$ 的增量为

$$
\operatorname{gain}(x)
=(L_{x+1}-L_x)(R_{x+1}-R_x).
$$

我们需要在所有扫描位置、所有 $1\le x<N$ 中，找到这个乘积的最大值。

---

接下来考虑如何快速维护 $L$ 和 $R$。

扫描开始时，前缀为空，所以 $L_i=i$。当一条水路 $x\to x+1$ 加入前缀时，能到达第 $x$ 条纵线的水塔，现在都可以到达第 $x+1$ 条纵线。由于 $L_x\le L_{x+1}$，只需要执行 $L_{x+1}\leftarrow L_x$。

对于后缀信息，可以先倒序遍历全部向右水路。初始化 $R_i=i$，倒序遇到水路 $x\to x+1$ 时，执行 $R_x\leftarrow R_{x+1}$。同时，把修改前的 $R_x$ 记录下来。

随后正序扫描时，把当前水路从后缀中移除，只需将 $R_x$ 恢复为之前记录的值。

所以，每处理一条水路 $x\to x+1$：

1. 前缀中只有 $L_{x+1}$ 改变。
2. 后缀中只有 $R_x$ 改变。
3. 只有 $\operatorname{gain}(x-1)$、$\operatorname{gain}(x)$、$\operatorname{gain}(x+1)$ 可能改变。

用线段树维护所有 $\operatorname{gain}(x)$ 的最大值，每次至多进行三次单点修改即可。扫描开始前，以及每处理完一条水路后，都记录一次全局最大值。

最后还需要计算原有的可达对数。初始的 $R_i$ 使用了全部向右水路，因此原来严格向右的可达对数为 $\sum_{i=1}^N(R_i-i)$。

对于向左水路，将它们按高度递增、同一高度起点编号递减的顺序处理。维护 $H_i$，表示能够到达第 $i$ 条纵线的最大水塔编号，初始 $H_i=i$。遇到水路 $x\to x-1$ 时，执行 $H_{x-1}\leftarrow H_x$。最终严格向左的可达对数为 $\sum_{i=1}^N(H_i-i)$。

再加上每个水塔都能到达对应居民点的 $N$ 对关系，答案就是

$$
\text{答案}
=N+\sum_{i=1}^{N}(R_i-i)
+\sum_{i=1}^{N}(H_i-i)
+\max\operatorname{gain}.
$$

这里用于统计原有可达对数的 $R$，必须是扫描开始前、包含全部向右水路时的数组。

例如样例一，在高度 $1$ 添加 $2\to3$，就形成了 $1\to2\to3\to4$。包含自身在内的向右可达关系共有 $4+3+2+1=10$ 对，再加上原有的 $3\to2$，得到答案 $11$。

排序需要 $O(M\log M)$ 时间，预处理和建树需要 $O(N+M)$ 时间，扫描中每条向右水路至多修改三个位置，需要 $O(M\log N)$ 时间。因此总时间复杂度为 $O(M\log M+M\log N+N)$，空间复杂度为 $O(N+M)$。算法只比较水路高度，不需要枚举 $K$ 个高度。

答案最多为 $N^2=2\,500\,000\,000$，超过 32 位有符号整数范围，乘积和答案都需要使用 `long long`。

下面是完整的 C++17 代码，其中 `left`、`right`、`high` 分别对应上文的 $L$、$R$、$H$。

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Edge {
    int x, y;
};

struct SegTree {
    int size;
    vector<long long> tree;

    SegTree(const vector<long long> &a) {
        size = 1;
        while (size < (int)a.size()) size <<= 1;
        tree.assign(size * 2, 0);

        for (int i = 0; i < (int)a.size(); ++i) {
            tree[size + i] = a[i];
        }
        for (int i = size - 1; i > 0; --i) {
            tree[i] = max(tree[i << 1], tree[i << 1 | 1]);
        }
    }

    void update(int p, long long value) {
        p += size;
        tree[p] = value;
        for (p >>= 1; p > 0; p >>= 1) {
            tree[p] = max(tree[p << 1], tree[p << 1 | 1]);
        }
    }

    long long query() const {
        return tree[1];
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m, k;
    cin >> n >> m >> k;

    vector<Edge> rightEdges, leftEdges;
    for (int i = 0; i < m; ++i) {
        int x, y, d;
        cin >> x >> y >> d;
        if (d == 1) rightEdges.push_back({x, y});
        else leftEdges.push_back({x, y});
    }

    // 同一高度的向右水路按从左到右的顺序处理。
    sort(rightEdges.begin(), rightEdges.end(),
         [](const Edge &a, const Edge &b) {
             if (a.y != b.y) return a.y < b.y;
             return a.x < b.x;
         });

    // 同一高度的向左水路按从右到左的顺序处理。
    sort(leftEdges.begin(), leftEdges.end(),
         [](const Edge &a, const Edge &b) {
             if (a.y != b.y) return a.y < b.y;
             return a.x > b.x;
         });

    vector<int> left(n + 1), right(n + 1), high(n + 1);
    iota(left.begin(), left.end(), 0);
    iota(right.begin(), right.end(), 0);
    iota(high.begin(), high.end(), 0);

    // high[i]：仅用向左水路，能到达当前第 i 条纵线的最大水塔编号。
    for (const auto &e : leftEdges) {
        high[e.x - 1] = high[e.x];
    }

    // 倒序计算后缀信息，记录撤销每条水路时需要恢复的值。
    int r = (int)rightEdges.size();
    vector<int> restore(r);

    for (int i = r - 1; i >= 0; --i) {
        int x = rightEdges[i].x;
        restore[i] = right[x];
        right[x] = right[x + 1];
    }

    // 此时 right 使用了全部向右水路。
    long long base = n;
    for (int i = 1; i <= n; ++i) {
        base += high[i] - i;
        base += right[i] - i;
    }

    auto gain = [&](int x) -> long long {
        return 1LL * (left[x + 1] - left[x])
                   * (right[x + 1] - right[x]);
    };

    vector<long long> value(max(0, n - 1));
    for (int x = 1; x < n; ++x) {
        value[x - 1] = gain(x);
    }

    SegTree seg(value);
    long long best = seg.query();

    for (int i = 0; i < r; ++i) {
        int x = rightEdges[i].x;

        // 把当前水路从后缀移入前缀。
        left[x + 1] = left[x];
        right[x] = restore[i];

        // 仅这三个位置的收益可能改变。
        for (int p = max(1, x - 1); p <= min(n - 1, x + 1); ++p) {
            seg.update(p - 1, gain(p));
        }

        best = max(best, seg.query());
    }

    cout << base + best << '\n';
    return 0;
}
```
