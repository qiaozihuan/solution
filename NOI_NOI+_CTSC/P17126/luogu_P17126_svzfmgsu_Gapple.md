前言：VP 时 $y_i = 0$ 的特殊情况硬控我们直到结束。

---

简单题啊。

先特判掉 $x_i = 0$ 或 $y_i = 0$ 的情况。这两种情况都特别好处理，因为线段一端为原点。

考虑线段 $(a_j, 0) - (b_j, c_j)$ 与 $(x_i, 0) - (0, y_i)$ 相交的充要条件。因为所有坐标都是非负的，所以线段 $(x_i, 0) - (0, y_i)$ 可以换成直线 $l_i : y = -\dfrac{y_i}{x_i} x + y_i$，则只需 $(a_j, 0)$ 和 $(b_j, c_j)$ 分别在 $l_i$ 两侧即可。

如果 $(a_j, 0)$ 在 $l_i$ 以下，那么有限制

$$
\begin{cases}
  -\dfrac{y_i}{x_i} a_j + y_i \ge 0, \\
  -\dfrac{y_i}{x_i} b_j + y_i \le c_j
\end{cases}
\iff
\begin{cases}
  a_j \le x_i, \\
  -\dfrac{y_i}{x_i} b_j + y_i \le c_j
\end{cases}
$$

对于这组限制，我们把给定线段按 $x_i$ 排序，查询按 $a_j$ 排序后扫描线，每扫到线段 $(x_i, y_i)$ 就把直线 $y = -\dfrac{y_i}{x_i} x + y_i$ 插到李超树里，然后查询在 $b_j$ 处的最小值即可。

$(a_j, 0)$ 在 $l_i$ 以上的情况就是把两个不等号反过来，做法是类似的。

$O((n + q) \log n + q \log V)$。

:::info[代码]
```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <iterator>
#include <ranges>
#include <tuple>
#include <utility>
#include <vector>

using namespace std;
using i64 = long long;
using i128 = __int128;

constexpr int INF = 0x3f3f3f3f, V = 1e9;

struct Fraction {
    i64 num, den;

    Fraction(i64 x = 0, i64 y = 1)
        : num(x)
        , den(y)
    {
        if (den < 0) {
            den = -den;
            num = -num;
        }
    }

    friend auto operator<=>(const Fraction& lhs, const Fraction& rhs) { return i128(lhs.num) * rhs.den <=> i128(lhs.den) * rhs.num; }

    Fraction operator+(int x) const { return { num + den * x, den }; }
    Fraction operator*(int x) const { return { num * x, den }; }
};

struct Line {
    Fraction k;
    int b;

    Fraction operator()(int x) const { return k * x + b; }
};

template <class Cmp>
struct SegTree {
    Cmp cmp;
    int left, right;
    vector<Line> lines;
    vector<int> lson, rson;

    SegTree(int l, int r)
        : left(l)
        , right(r)
        , lines { { 0, min(-INF, INF, cmp) }, { 0, min(-INF, INF, cmp) } }
        , lson(2)
        , rson(2)
    {
    }

    void insert(const Line& line) { insert(line, left, right, 1); }
    Fraction get_max(int pos) const { return get_max(pos, left, right, 1); }

private:
    int make_node()
    {
        lines.emplace_back(0, min(-INF, INF, cmp));
        lson.emplace_back();
        rson.emplace_back();
        return lines.size() - 1;
    }

    int insert(Line line, int l, int r, int pos)
    {
        if (pos == 0)
            pos = make_node();

        int mid = (l + r) >> 1;
        if (cmp(lines[pos](mid), line(mid)))
            swap(lines[pos], line);

        if (l == r)
            return pos;

        if (cmp(lines[pos](l), line(l)))
            lson[pos] = insert(line, l, mid, lson[pos]);
        if (cmp(lines[pos](r), line(r)))
            rson[pos] = insert(line, mid + 1, r, rson[pos]);

        return pos;
    }

    Fraction get_max(int x, int l, int r, int pos) const
    {
        if (pos == 0)
            return min(-INF, INF, cmp);

        Fraction cur = lines[pos](x);
        if (l == r)
            return cur;

        int mid = (l + r) >> 1;
        return max(cur, x <= mid ? get_max(x, l, mid, lson[pos]) : get_max(x, mid + 1, r, rson[pos]), cmp);
    }
};

struct Solution {
    void main()
    {
        int n, q;
        cin >> n >> q;

        int mx_x = -1, mx_y = -1;
        vector<pair<int, int>> segs;
        for (int i = 0; i < n; ++i) {
            int x, y;
            cin >> x >> y;
            if (x == 0)
                mx_y = max(mx_y, y);
            else if (y == 0)
                mx_x = max(mx_x, x);
            else
                segs.emplace_back(x, y);
        }
        ranges::sort(segs);

        vector<bool> ans(q);
        vector<tuple<int, int, int, int>> queries(q);
        for (int i = 0; auto& [a, b, c, idx] : queries) {
            cin >> a >> b >> c;
            idx = i++;
            ans[idx] = a <= mx_x || (a == 0 && mx_y >= 0) || (b == 0 && mx_y >= c) || (c == 0 && mx_x >= b);
        }
        ranges::sort(queries);

        int cur = 0;
        SegTree<greater<>> mn(0, V);
        for (auto [a, b, c, i] : queries) {
            while (cur < ssize(segs) && segs[cur].first <= a) {
                auto [x, y] = segs[cur++];
                mn.insert({ { y, x }, -y });
            }
            ans[i] = ans[i] || mn.get_max(b) <= -c;
        }

        cur = ssize(segs) - 1;
        SegTree<less<>> mx(0, V);
        for (auto [a, b, c, i] : queries | views::reverse) {
            while (cur >= 0 && segs[cur].first >= a) {
                auto [x, y] = segs[cur--];
                mx.insert({ { y, x }, -y });
            }
            ans[i] = ans[i] || mx.get_max(b) >= -c;
        }

        for (bool x : ans)
            cout << (x ? "YES\n" : "NO\n");
    }
};

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    int T;
    cin >> T;

    while (T-- > 0)
        Solution().main();

    return 0;
}
```
:::
