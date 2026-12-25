> 有人没发现 $f_i$ 有单调性以为必须要吉司机才能做，我不说是谁（

完了被骂了。但是能直接套板子为什么还要继续分析呢。

# 题目分析

我们令 $t_i$ 代表以 $i$ 为起点，最近的可以成为终点的车站。

- 开始时 $t_i=i+1$ ，因为所有列车均存在。
- 操作 `1 x y` 转化为 $\forall i\ge x,t_i\larr\max\{t_i,y+1\}$ 也就是取消掉所有起点在 $x$ 之后终点在 $y$ 之前的列车。
- 操作 `2 x y` 可以自然地拆成两部分：
  - 选取的列车终点刚好在 $y$，这时要求起点 $i$ 可以到达 $y$，也就是 $t_i\le y$。此时票价为 $p_y−p_i$，为了最小化票价，相当于在“满足 $t_i\le y\land i\le x$”的 $i$ 里尽量让 $p_i$ 最大。
    - 那这个部分的答案为 $p_y-\max\{p_i|i\le x\land t_i\le y\}$。
  - 选取的列车终点在 $y$ 之后。若我们固定起点 $i$，那只要终点 $j\ge t_i$ 就可以从 $i$ 到 $y$，显然取 $j=t_i$ 最优。
    - 那这个部分的答案为 $\min\{p_{t_i}-p_i|i\le x\land t_i>y\}$。

那么现在，你需要支持下列操作：

- 区间 $\operatorname{cmax} y$。
- 求区间满足 $t_i\le y$ 的最大 $p_i$。
- 求区间满足 $t_i>y$ 的最小 $p_{t_i}-p_i$。记这个值为 $v_i$。

下面是我的赛时做法。我们拒绝继续观察性质，直接上[吉司机线段树](https://oi-wiki.org/ds/seg-beats/)大力维护！

我们线段树一个节点维护下面这些信息：

- $\text{min1t}$：区间 $t_i$ 最小值；
- $\text{min2t}$：区间 $t_i$ 严格次小值；
- $\text{minc}$：区间等于 $\text{min1t}$ 的元素个数；
- $\text{maxt}$：区间 $t_i$ 最大值；
- $\text{maxp}$：区间 $p_i$ 最大值；
- $\text{maxpm}$：区间满足 $t_i=\text{min1t}$ 的 $p_i$ 最大值；
- $\text{minv}$：区间 $v_i$ 最小值；
- $\text{minvm}$：区间满足 $t_i\ne\text{min1t}$ 的 $v_i$ 最小值。

前面三个是用来维护 $\operatorname{cmax}$ 的，后面是维护答案用的。复杂度证明见[集训队论文](https://github.com/OI-wiki/libs/blob/master/%E9%9B%86%E8%AE%AD%E9%98%9F%E5%8E%86%E5%B9%B4%E8%AE%BA%E6%96%87/%E5%9B%BD%E5%AE%B6%E9%9B%86%E8%AE%AD%E9%98%9F2016%E8%AE%BA%E6%96%87%E9%9B%86.pdf)这里只讲做法不讲复杂度分析。

- 区间 $\operatorname{cmax}y$：
  - 若 $y\le\text{min1t}$，无影响。
  - 若 $y\in(\text{min1t},\text{min2t})$，打标记并更新区间 $\text{min1t},\text{maxt},\text{minv}$。
  - 否则根据势能分析，我们可以左右递归然后重新更新节点。
- 求区间满足 $t_i\le y$ 的最大 $p_i$：
  - 若 $\text{maxt}\le y$，整段可用，直接取 $\text{maxp}$ 即可；
  - 若 $\text{min1t}>y$ 整段不可用，返回无效值；
  - 否则根据势能分析，我们可以左右递归然后合并答案。
- 求区间满足 $t_i>y$ 的最小 $v_i$：
  - 若某段 $\text{min1t}>y$，整段都可用，直接取 $\text{minv}$ 即可；
  - 若某段 $\text{maxt}\le y$，整段都不可用，返回无效值；
  - 否则根据势能分析，我们可以左右递归然后合并答案。

然后我们有势能分析法保障时间复杂度，于是我们做完了。

# 具体实现

注意特判哨兵值。还有**不要贸然混用 `int64_t` 和 `long long`**！赛时我因为这个 CE 了，直接从满分挂成了零。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>

namespace R = std::ranges;
namespace V = std::views;
namespace P = __gnu_pbds;
namespace C = std::chrono;

namespace {
    using i32 = std::int32_t;
    using i64 = std::int64_t;

    i64 t, n, m, o, x, y;
    std::vector<i64> A;

    struct Node {
        i64 min1t, min2t, minc, maxt, maxp, maxpm, minv, minvm;
        Node() : min1t(0), min2t(0), minc(0), maxt(0), maxp(0), maxpm(0), minv(0), minvm(0) {}
        friend auto operator+(Node x, Node y) -> Node {
            Node result;
            x.min1t < y.min1t ? (result.min1t = x.min1t, result.minc = x.minc, result.min2t = std::min(x.min2t, y.min1t), result.maxpm = x.maxpm) : (x.min1t > y.min1t ? (result.min1t = y.min1t, result.minc = y.minc, result.min2t = std::min(y.min2t, x.min1t), result.maxpm = y.maxpm) : (result.min1t = x.min1t, result.minc = x.minc + y.minc, result.min2t = std::min(x.min2t, y.min2t), result.maxpm = std::max(x.maxpm, y.maxpm)));
            result.maxt = std::max(x.maxt, y.maxt), result.maxp = std::max(x.maxp, y.maxp);
            result.minvm = i64(1) << 62, result.minvm = std::min(result.minvm, x.min1t == result.min1t ? x.minvm : x.minv), result.minvm = std::min(result.minvm, y.min1t == result.min1t ? y.minvm : y.minv);
            result.minv = std::min(result.minvm, (result.min1t <= n ? (A[result.min1t] - result.maxpm) : i64(1) << 62));
            return result;
        }
    };

    std::vector<Node> T;

    auto apply(i64 p, i64 v) -> void {
        v > T[p].min1t && (T[p].min1t = v, T[p].maxt = std::max(T[p].maxt, v), T[p].minv = std::min(T[p].minvm, v <= n ? A[v] - T[p].maxpm : i64(1) << 62), 1);
    }

    auto pushdown(i64 p) -> void {
        T[p << 1].min1t < T[p].min1t && (apply(p << 1, T[p].min1t), 1), T[p << 1 | 1].min1t < T[p].min1t && (apply(p << 1 | 1, T[p].min1t), 1);
    }

    auto build(i64 p, i64 l, i64 r) -> void {
        if (l == r)
            return void((T[p].min1t = T[p].maxt = std::min(l, n) + 1, T[p].min2t = n + 1, T[p].minc = 1, T[p].maxp = A[l], T[p].maxpm = A[l], T[p].minvm = i64(1) << 62, T[p].minv = (l < n ? (A[std::min(l, n) + 1] - A[l]) : i64(1) << 62)));
        build(p << 1, l, (l + r) >> 1), build(p << 1 | 1, ((l + r) >> 1) + 1, r), T[p] = T[p << 1] + T[p << 1 | 1];
    }

    auto modify(i64 p, i64 l, i64 r, i64 ql, i64 qr, i64 v) -> void {
        if (qr < l || r < ql || v <= T[p].min1t)
            return;
        if ((ql <= l && r <= qr && v < T[p].min2t) || l == r)
            return apply(p, v);
        pushdown(p), modify(p << 1, l, (l + r) >> 1, ql, qr, v), modify(p << 1 | 1, ((l + r) >> 1) + 1, r, ql, qr, v), T[p] = T[p << 1] + T[p << 1 | 1];
    }

    auto queryLessEqual(i64 p, i64 l, i64 r, i64 ql, i64 qr, i64 v) -> i64 {
        if (qr < l || r < ql)
            return -i64(1) << 62;
        if ((ql <= l && r <= qr && (T[p].maxt <= v || T[p].min1t > v)) || l == r)
            return T[p].maxt <= v ? T[p].maxp : -i64(1) << 62;
        return pushdown(p), std::max(queryLessEqual(p << 1, l, (l + r) >> 1, ql, qr, v), queryLessEqual(p << 1 | 1, ((l + r) >> 1) + 1, r, ql, qr, v));
    }

    auto queryGreater(i64 p, i64 l, i64 r, i64 ql, i64 qr, i64 v) -> i64 {
        if (qr < l || r < ql)
            return i64(1) << 62;
        if ((ql <= l && r <= qr && (T[p].maxt <= v || T[p].min1t > v)) || l == r)
            return T[p].maxt <= v ? i64(1) << 62 : T[p].minv;
        return pushdown(p), std::min(queryGreater(p << 1, l, (l + r) >> 1, ql, qr, v), queryGreater(p << 1 | 1, ((l + r) >> 1) + 1, r, ql, qr, v));
    }
}

auto main() -> int {
    std::cin.tie(nullptr)->sync_with_stdio(false);
    for (std::cin >> t; t--; ) {
        std::cin >> n >> m;
        A.resize(n + 1), std::copy_n(std::istream_iterator<i64>(std::cin), n, A.begin() + 1);
        T.resize(n << 2), build(1, 1, n);
        while (m--) {
            if (std::cin >> o >> x >> y, o == 1) {
                modify(1, 1, n, x, n, y + 1);
            } else {
                i64 lessEqual = queryLessEqual(1, 1, n, 1, x, y), greater = queryGreater(1, 1, n, 1, x, y);
                i64 answer = lessEqual != -i64(1) << 62 ? std::min(greater, A[y] - lessEqual) : greater;
                std::cout << (answer >= (i64(1) << 61) ? -1 : answer) << '\n';
            }
        }
    }
    {
        constexpr auto Anon = 0x0908, Soyo = 0x0527, Tomori = 0x1122, Taki = 0x0809, Rana = 0x0222;
        std::cerr << "Duration = " << std::clock() << "ms.\n";
        return Anon & Soyo & Tomori & Taki & Rana;
    }
}
```
:::
