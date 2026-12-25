设 $L_i$ 为最大的 $j<i$，使 $x_j>x_i$ 且 $y_j>y_i$；设 $R_i$ 为最小的 $j>i$，使 $x_j>x_i$ 且 $y_j>y_i$。

先假装我们已经得出了所有的 $L_i$ 和 $R_i$。

对于一个询问 $[l, r]$ 和一个 $i$, $i$ 产生贡献仅当 $L_i<l\leq i \leq r < R_i$，也就是 $l\in[L_i + 1, i + 1)$ 且 $r\in[i, R_i)$。这两个要同时满足，该怎么实现呢？

我们再假装把 $l$ 这个维度去掉，只考虑 $r$，也就是说一堆线段 $[i, R_i)$，看 $r$ 这个点被几条线段覆盖。这是一个很简单的差分。

那我们现在想要什么呢？想要覆盖 $r$ 的这些线段，恰好都满足另一维度的条件：$l\in[L_i + 1, i + 1)$。仅需把 $l$ 这个维度当成时间维度就行了，将询问以 $l$ 开桶存储，然后让线段 $i$ 在 $L_i+1$ 出现，在 $i+1$ 消失。此时当我们走到 $l$ 这个时间，出现的所有线段都能满足 $l\in[L_i + 1, i + 1)$，再如上面一维的情况统计 $r$ 即可。

将一个维度变成时间，然后在线维护另一个维度，这也是二维偏序的一个经典统计方法。

最后来看看 $L_i$ 和 $R_i$ 怎么求，这是比较好懂的。以 $L_i$ 为例，先将所有点以 $(x_i, y_i, -i)$ 为关键字**降序**。我们维护一棵线段树，线段树下标为原序列下标，值为区间已插入下标 $y$ 的最大值。对于每个 $i$，由于前面已插入线段树的下标的 $x_j$ 都大于等于自己的 $x_i$，所以仅需要找到左边最大的 $j$，使 $y_j>y_i$。线段树二分即可。

求 $R_i$ 需要以 $(x_i, y_i, i)$ 降序，后面的步骤一模一样，就不再赘述了。

总的复杂度是 $O(n\log n)$。核心代码如下，线段树和树状数组都是哥哥的板子，就省略了，可以在[这个仓库里](https://github.com/hh2048/XCPC/tree/main/03%20-%20jiangly%E6%A8%A1%E6%9D%BF%E6%94%B6%E9%9B%86)看。

```cpp
#include <bits/stdc++.h>
using namespace std;

using i64 = long long;
using u64 = unsigned long long;
using u32 = unsigned;
using u128 = unsigned __int128;

template <class Info>
struct SegmentTree {
    // ...
};

constexpr int inf = 1e9;

struct Info {
    int max = -inf;
};

Info operator+(const Info &a, const Info &b) {
    return {std::max(a.max, b.max)};
}

template <typename T>
struct Fenwick {
    // ...
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, q;
    cin >> n >> q;
    
    vector<int> x(n), y(n);
    for (int i = 0; i < n; i++) {
        cin >> x[i];
    }
    for (int i = 0; i < n; i++) {
        cin >> y[i];
    }

    vector<int> ord(n);
    iota(ord.begin(), ord.end(), 0);

    vector<int> L(n);
    {
        SegmentTree<Info> seg(n);
        ranges::sort(ord, [&](int i, int j) {
            return make_tuple(x[i], y[i], -i) > make_tuple(x[j], y[j], -j);
        });
        for (auto i : ord) {
            int p = seg.findLast(0, i, [&](auto v) {
                return v.max >= y[i];
            });
            L[i] = p;

            seg.modify(i, {y[i]});   
        }
    }
    vector<int> R(n);
    {
        SegmentTree<Info> seg(n);
        ranges::sort(ord, [&](int i, int j) {
            return make_tuple(x[i], y[i], i) > make_tuple(x[j], y[j], j);
        });
        for (auto i : ord) {
            int q = seg.findFirst(i + 1, n, [&](auto v) {
                return v.max >= y[i];
            });
            R[i] = (q == -1 ? n + 1 : q);
        
            seg.modify(i, {y[i]});   
        }
    }
    // { [i, R[i]), add / del }
    vector<vector<tuple<int, int, int>>> e(n + 1);
    for (int i = 0; i < n; i++) {
        // [L[i] + 1, i)
        e[L[i] + 1].emplace_back(i, R[i], 1);
        e[i + 1].emplace_back(i, R[i], -1);
    }
    // {r, i}
    vector<vector<pair<int, int>>> que(n);
    for (int i = 0; i < q; i++) {
        int l, r;
        cin >> l >> r;
        l--;
        que[l].emplace_back(r, i);
    }
    
    vector<int> ans(q);
    Fenwick<int> fen(n + 2);
    for (int l = 0; l < n; l++) {
        for (auto [x, y, i] : e[l]) {
            fen.add(x, i);
            fen.add(y, -i);
        }
        for (auto [r, i] : que[l]) {
            ans[i] = fen.sum(r);
        }
    }

    for (int i = 0; i < q; i++) {
        cout << ans[i] << "\n";
    }

    return 0;
}
```
