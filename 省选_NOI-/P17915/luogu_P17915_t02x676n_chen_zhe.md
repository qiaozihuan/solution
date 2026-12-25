该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

给定一个简单多边形，顶点按顺时针顺序给出。求所有能看见整个多边形的点所围成的面积。两点间的线段完全落在多边形内或边界上，才算互相可见。

# 思路

先看一面墙对摄像头位置有什么限制。把多边形的每条边反向，室内靠近边中点的一小块区域便位于这条有向边的左侧。如果摄像头在右侧，它到边中点的连线会在接近中点时穿过室外。因此，摄像头必须同时位于所有边的左闭半平面内。

这个条件也足够。设摄像头位于 $P$，向室内一点 $Q$ 连线，先选取使线段除起点外不经过顶点的 $Q$。如果线段经过室外，那么走向 $Q$ 时，必有一次从外向内穿过某条边的内部。相对于这条有向边，线段上的有符号侧值由负变正，且沿线段线性变化。这意味着起点 $P$ 的侧值为负，与 $P$ 在该边的左闭半平面内矛盾。其余目标点可以用这样选出的 $Q$ 逼近，多边形包含边界，也就包含所得线段的极限。这说明可见区域恰好是所有半平面的交。

接下来按竖直方向截取这个区域。若边经过 $(x_0,y_0)$，方向为 $(d_x,d_y)$，半平面的限制就是 $d_x y-d_y x\ge k$，其中 $k=d_xy_0-d_yx_0$。竖直边的 $d_x=0$，只限制横坐标，把这些限制都合并到 $[0,10^7]$ 中。对于其余边，$d_x>0$ 的给出 $y$ 的下界，$d_x<0$ 的给出 $y$ 的上界。固定 $x$ 后，从所有下界中取最大值得到下端点 $L(x)$，从所有上界中取最小值得到上端点 $U(x)$。将每条上界取反，$-U(x)$ 也能用求最大值的同一段代码计算。把水平边界 $y=0$ 和 $y=10^7$ 也加进去，就保证两侧都有约束。

要求一组直线的逐点最大值，先按斜率从小到大排序。同斜率时保留截距最大的直线。随后用栈维护折线的各段，记录每一段的直线与起点。新线比栈顶直线陡，因此在交点的右侧始终更高。若交点不在栈顶这一段起点的右侧，那么栈顶整段都可以被新线替换，弹掉它再比较前一段。若交点严格在起点右侧，新线在这个交点左侧还比不上栈顶直线，也就比不上原来的逐点最大值。在交点右侧，新线始终处在原来最后一段的上方，因此直接接在折线末尾。若横坐标已经到达允许区间的右端或更远，就不产生新的一段。

两条折线都求出来后，归并它们的转折点。在相邻转折点之间，$U(x)-L(x)$ 是一个一次函数。若左右端点的差都非负，竖直截长就是这个函数，面积为梯形面积。若只有一端为正，只有靠这一端的三角形有面积。设正的端点高度为 $h$，另一端高度为 $l<0$，整段宽度为 $w$，根据相似三角形，有效宽度是 $wh/(h-l)$。若两端都非正，这段没有可见区域的面积。

直线交点的横坐标保留为分数，比较时交叉相乘。段宽和两条直线的高度差也先用整数算出分子，再转成长双精度浮点数。这避免了两个非常接近的坐标或高度在转换后相减时损失精度。两条折线同时在同一个横坐标处换段时，两个指针一起前进。

# 复杂度分析

排序花费 $O(n\log n)$ 时间。每条线最多入栈、出栈各一次，归并转折点并求和也只需 $O(n)$ 时间。空间复杂度为 $O(n)$。分数交叉乘积与高度差分子的绝对值小于 $10^{37}$，用 `__int128` 保存。面积用 `long double` 保存。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using i128 = __int128_t;

struct Frac {
    i128 num, den; // 分母为正。
};

bool operator<(Frac a, Frac b) {
    return a.num * b.den < b.num * a.den;
}

struct Line {
    ll a, b, c; // (a*x+b)/c，其中 c > 0。
};

struct Piece {
    Line line;
    Frac left;
};

vector<Piece> envelope(vector<Line> &ls, Frac xl, Frac xr) {
    sort(ls.begin(), ls.end(), [](Line a, Line b) {
        ll lhs = a.a * b.c, rhs = b.a * a.c;
        if (lhs != rhs) return lhs < rhs;
        return i128(a.b) * b.c > i128(b.b) * a.c;
    });

    vector<Piece> st;
    for (size_t i = 0; i < ls.size(); ++i) {
        Line g = ls[i];
        if (i > 0 && ls[i - 1].a * g.c == g.a * ls[i - 1].c) continue;
        Frac x = xl;
        while (!st.empty()) {
            Line f = st.back().line;
            // 新线的斜率严格更大，因此交点的分母为正。
            x = {i128(f.b) * g.c - i128(g.b) * f.c, g.a * f.c - f.a * g.c};
            if (st.back().left < x) break;
            st.pop_back();
        }
        if (st.empty()) x = xl;
        if (x < xr) st.push_back({g, x});
    }
    return st;
}

long double height(Line lo, Line negHi, Frac x) {
    i128 l = lo.a * x.num + lo.b * x.den;
    i128 h = negHi.a * x.num + negHi.b * x.den;
    i128 num = -l * negHi.c - h * lo.c;
    return (long double)num / ((long double)lo.c * negHi.c * x.den);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<pair<ll, ll>> p(n);
    for (auto &[x, y] : p) cin >> x >> y;

    constexpr ll limit = 10000000;
    ll left = 0, right = limit;
    vector<Line> lo{{0, 0, 1}}, negHi{{0, -limit, 1}};
    for (int i = 0; i < n; ++i) {
        auto [x, y] = p[i];
        auto [px, py] = p[(i + n - 1) % n];
        ll dx = px - x, dy = py - y, k = dx * y - dy * x;
        if (dx > 0) lo.push_back({dy, k, dx});
        else if (dx < 0) negHi.push_back({dy, k, -dx});
        else if (dy > 0) right = min(right, x);
        else left = max(left, x);
    }
    if (left >= right) {
        cout << "0\n";
        return 0;
    }

    Frac xl{left, 1}, xr{right, 1};
    auto lower = envelope(lo, xl, xr);
    auto upper = envelope(negHi, xl, xr);
    size_t i = 0, j = 0;
    Frac a = xl;
    long double area = 0;
    while (a < xr) {
        Frac u = i + 1 < lower.size() ? lower[i + 1].left : xr;
        Frac v = j + 1 < upper.size() ? upper[j + 1].left : xr;
        Frac b = min(u, v);
        long double h1 = height(lower[i].line, upper[j].line, a);
        long double h2 = height(lower[i].line, upper[j].line, b);
        long double low = min(h1, h2), high = max(h1, h2);
        if (high > 0) {
            i128 num = b.num * a.den - a.num * b.den;
            long double width = (long double)num / ((long double)a.den * b.den);
            if (low >= 0) area += (low + high) * width / 2;
            else area += high * width / 2 * (high / (high - low));
        }
        a = b;
        if (!(a < u)) ++i;
        if (!(a < v)) ++j;
    }
    cout << fixed << setprecision(12) << area << '\n';
}
```
