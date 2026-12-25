该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

多边形以最靠右的最低顶点为支点沿地面顺时针翻滚。求某个接地点首次严格越过 $x=m$ 时，转动圈数的向上取整。

# 思路

地面是多边形的支撑线，只有凸包上的点才可能接触地面。一条凸包边与地面重合时，题目选它的右端点为支点，即使边的中间还有多边形顶点也一样。每次更换支点，沿滚动方向下一条凸包边就铺到了地面上，接触点向右移动的距离等于这条边的长度。支点在两次更换之间固定，因此可以直接用整圈的终点位置判断越线。

用单调链求凸包及其周长 $P$。设初始支点的横坐标为 $x_0$，奶酪转完 $k$ 圈时，各条凸包边刚好各铺过 $k$ 次，支点位于 $x_0+kP$。由于接触点的横坐标不减，所求圈数就是第一个满足 $x_0+kP>m$ 的整数 $k$。写成公式是 $\lfloor(m-x_0)/P\rfloor+1$。这也涵盖了整圈之后刚好到终点线的情况，此时还需继续滚动。

算商时，关键是区分终点线恰好到达与严格越过。用整数包住周长。若一条凸包边的长度平方为 $d$，先二分求 $a=\lfloor\sqrt{d\cdot 2^{84}}\rfloor$。把各条边的 $a$ 加起来得到 $S$，把开方余数非零的边数记作 $u$，于是放大后的周长 $P\cdot 2^{42}$ 在 $S$ 和 $S+u$ 之间。将分子 $(m-x_0)\cdot 2^{42}$ 分别除以这两个界。如果整除所得的商一样，周长在界之间取什么值都给出同样的答案。每条边至少长 $1$，两个周长界的相对差至多为 $2^{-42}$。又因为 $m-x_0\le 10^6$，两个向下取整的商至多相差 $1$。

如果只差这一圈，取两个商中较大的 $k$，比较 $kP$ 与 $m-x_0$。已有的区间不够细时，可以每轮多求一位二进制小数。设当前缩放后的平方根为 $a$ 加一段小数，被开方数与 $a^2$ 的差为 $r$。增加一位精度时，原整数部分先翻倍，被开方数则放大为四倍。比较 $4r$ 与 $(2a+1)^2-(2a)^2=4a+1$ 就能判定新的整数部分是 $2a$ 还是 $2a+1$，同时更新余数。每条边新增的一位相加，便能更新周长的整数下界，比较目标也跟着乘 $2$。代码只在这个分支使用高精度整数，维护乘一个小整数、进位加法和减法就够了。

如果每条边都是整数长度，最初的区间就是一个点，整数边界直接判定。如果有非整数长度，将边长化成整数乘平方自由根式。不同平方自由整数的平方根连同 $1$ 在有理数域上线性无关，而且每条边贡献的系数都为正，所以周长是无理数。这样 $kP$ 与整数 $m-x_0$ 不可能相等，区间逐步收紧后必能判出大小。若 $kP$ 比目标大，最大可取的整商是 $k-1$，否则是 $k$。将这个整商加 $1$ 就得到答案。

# 复杂度分析

固定精度的部分用 $O(n\log n)$ 时间和 $O(n)$ 空间。设凸包有 $h$ 条边。如果最初的整数区间没有判出答案，细化 $B$ 个二进制位的时间复杂度为 $O(h(B+1)^2)$，额外空间复杂度为 $O(h(B+1))$。这是因为每细化一位，每条非整数边各做常数次随精度增大的高精度运算。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using u64 = uint64_t;
using u128 = __uint128_t;

struct Point {
    long long x, y;
    bool operator<(const Point &p) const {
        return tie(x, y) < tie(p.x, p.y);
    }
};

long long cross(const Point &o, const Point &a, const Point &b) {
    return (a.x - o.x) * (b.y - o.y) - (a.y - o.y) * (b.x - o.x);
}

// 只有固定精度无法确定整数商时才增加精度。
struct Big {
    vector<uint32_t> d;

    explicit Big(u128 x = 0) {
        while (x) {
            d.push_back(uint32_t(x));
            x >>= 32;
        }
    }

    void mul(uint32_t k) {
        u64 carry = 0;
        for (auto &word : d) {
            carry += u64(word) * k;
            word = uint32_t(carry);
            carry >>= 32;
        }
        if (carry) d.push_back(uint32_t(carry));
    }

    void add(u64 x) {
        size_t i = 0;
        while (x) {
            if (i == d.size()) d.push_back(0);
            x += d[i];
            d[i++] = uint32_t(x);
            x >>= 32;
        }
    }

    bool operator<(const Big &b) const {
        if (d.size() != b.d.size()) return d.size() < b.d.size();
        return lexicographical_compare(d.rbegin(), d.rend(), b.d.rbegin(), b.d.rend());
    }

    void sub(const Big &b) {
        u64 borrow = 0;
        for (size_t i = 0; i < d.size(); ++i) {
            const u64 x = d[i], y = (i < b.d.size() ? u64(b.d[i]) : 0) + borrow;
            d[i] = uint32_t(x - y);
            borrow = x < y;
        }
        while (!d.empty() && d.back() == 0) d.pop_back();
    }
};

struct Root {
    Big a, rem;

    // 目前 a 是缩放平方根的整数部分，rem 是被开方数减去 a 的平方。
    bool nextBit() {
        rem.mul(4);
        Big delta = a;
        delta.mul(4);
        delta.add(1);
        a.mul(2);
        if (rem < delta) return false;
        rem.sub(delta);
        a.add(1);
        return true;
    }
};

bool atMost(u128 sum, u128 target, unsigned k, vector<Root> &roots) {
    Big s(sum), t(target);
    while (true) {
        Big lower = s;
        lower.mul(k);
        if (!(lower < t)) return false;
        Big upper = lower;
        upper.add(u64(k) * roots.size());
        if (!(t < upper)) return true;

        unsigned ones = 0;
        for (auto &root : roots) ones += root.nextBit();
        s.mul(2);
        s.add(ones);
        t.mul(2);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<Point> p(n), hull;
    int x0 = 0;
    for (auto &a : p) {
        cin >> a.x >> a.y;
        if (a.y == 0) x0 = max(x0, int(a.x));
    }
    sort(p.begin(), p.end());
    for (const auto &a : p) {
        while (hull.size() >= 2 && cross(hull[hull.size() - 2], hull.back(), a) <= 0) hull.pop_back();
        hull.push_back(a);
    }
    size_t turn = hull.size();
    for (int i = n - 2; i >= 0; --i) {
        while (hull.size() > turn && cross(hull[hull.size() - 2], hull.back(), p[i]) <= 0) hull.pop_back();
        hull.push_back(p[i]);
    }

    constexpr int bits = 42;
    u128 sum = 0;
    vector<Root> roots;
    for (size_t i = 1; i < hull.size(); ++i) {
        long long dx = hull[i].x - hull[i - 1].x, dy = hull[i].y - hull[i - 1].y;
        u128 d = u128(dx * dx + dy * dy) << (2 * bits);
        u64 l = 0, r = u64(1) << (bits + 14);
        while (l + 1 < r) {
            u64 mid = (l + r) / 2;
            if (u128(mid) * mid <= d) l = mid;
            else r = mid;
        }
        sum += l;
        u128 rem = d - u128(l) * l;
        if (rem) roots.push_back({Big(l), Big(rem)});
    }

    u128 target = u128(m - x0) << bits;
    unsigned k = target / sum;
    unsigned low = target / (sum + roots.size());
    if (low < k && !atMost(sum, target, k, roots)) --k;
    cout << k + 1 << '\n';
}
```
