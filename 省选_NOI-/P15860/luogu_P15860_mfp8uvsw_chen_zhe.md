先考虑如何计算一条直线的危险值。$A=B$ 时答案为 $0$，以下讨论两个中心不重合的情况。若 $A,B$ 在直线同侧，反三角不等式给出 $|AX-BX|\le AB$；直线 $AB$ 与边界相交时，交点在线段 $AB$ 的延长线上，可以取等，平行时则可以沿边界无限远离，使距离差趋近 $AB$。若 $A,B$ 在直线两侧，将 $B$ 关于边界反射为 $B'$，则边界上每个点 $X$ 都满足 $BX=B'X$，问题便转化为同侧情形，危险值等于 $AB'$。军事中心落在边界上时，危险值也是 $AB$。因此，一条直线的危险值可以在 $O(1)$ 时间内算出，但枚举所有建筑对仍需要 $O(n^2)$ 时间。

为了缩小候选范围，先平移、旋转坐标系，使 $A=(-c,0)$、$B=(c,0)$，其中 $2c=AB$。非水平的边界可以写成 $x=ky+b$，根据反射公式，它的危险值为

$$
F(k,b)=\min\left(2c,\;2\sqrt{\frac{c^2k^2+b^2}{1+k^2}}\right).
$$

当 $|b|\le c$ 时，直线分开两个军事中心，根式就是反射后的距离；当 $|b|>c$ 时，根式大于 $2c$，危险值应取 $2c$。对于 $0\le r<c$，不等式 $F(k,b)\le 2r$ 等价于

$$
(c^2-r^2)k^2+b^2\le r^2.
$$

也就是说，在以 $k,b$ 为坐标的平面中，危险值不超过某个给定值的区域是一个椭圆内部及其边界；$r=0$ 时退化为一个点。我们接下来要利用的是这个区域的凸性。

原平面中的建筑 $(x_i,y_i)$ 对应参数平面中的直线 $b=x_i-y_i k$。两条这样的直线相交于 $(k,b)$，恰好表示对应的两个建筑确定了边界 $x=ky+b$。于是，只需要在这些对偶直线的交点中寻找最大的 $F(k,b)$。如果能找到少量交点，使它们的凸包包含全部交点，那么只检查这些交点就够了：设它们的最大危险值为 $M$，若 $M=2c$，已经达到全局上界；否则，它们都位于 $r=M/2$ 对应的凸区域内，整个凸包也在其中，其他交点的危险值便不可能超过 $M$。

这里需要一个几何结论：**若若干条直线两两不平行，将它们的方向按一个半周的范围排序，那么只保留方向循环相邻的两条直线的交点，就能得到全部交点的凸包。** 为了证明它，任选一个方向作为横轴，并避开直线恰好竖直的情形。设最靠右的交点为 $Q$，经过它的两条直线斜率为 $m_1<m_2$。若另一条直线的斜率介于两者之间，而且在 $Q$ 上方，那么它会在 $Q$ 右侧与斜率为 $m_2$ 的直线相交；若它在 $Q$ 下方，则会在 $Q$ 右侧与斜率为 $m_1$ 的直线相交。这都与 $Q$ 最靠右矛盾。因此，中间斜率的直线只能也经过 $Q$，从而总能选出方向相邻的两条直线产生 $Q$。对任意方向都可以如此论证，说明所有方向上的最远位置都能由保留的交点达到，它们的凸包便与全部交点的凸包相同。转动坐标系只会改变方向排序的起点，不会改变循环相邻关系，所以必须把首尾两条也作为一对候选。

对偶直线的斜率是 $-y_i$，因此换回原平面后，算法就是：**将建筑按旋转后的纵坐标排序，检查所有相邻建筑的连线，再检查首尾两个建筑的连线。** 如果两个位置不同的建筑具有相同的纵坐标，它们确定的边界平行于 $AB$，危险值直接达到 $AB$；这样的建筑在排序后会集中在一起，相邻检查同样能够覆盖。去掉重复坐标后，其余情形的对偶直线两两不平行，前面的凸包结论便可以直接使用。

实现时无需真的旋转坐标。令 $\boldsymbol d=B-A=(d_x,d_y)$，建筑 $(x_i,y_i)$ 的排序关键字可以取 $d_xy_i-d_yx_i$，它与旋转后的纵坐标成正比，并且省去了浮点数排序。对于候选建筑 $P,Q$，令 $\boldsymbol v=Q-P$，并记 $s_A=\boldsymbol v\times(A-P)$、$s_B=\boldsymbol v\times(B-P)$。若 $s_A,s_B$ 严格同号，危险值为 $AB$；否则，两个中心沿边界方向的投影差为 $|\boldsymbol v\cdot(B-A)|/|\boldsymbol v|$，反射后在垂直方向的坐标差的绝对值为 $|s_A+s_B|/|\boldsymbol v|$，所以危险值为

$$
\frac{\sqrt{\bigl(\boldsymbol v\cdot(B-A)\bigr)^2+(s_A+s_B)^2}}{|\boldsymbol v|}.
$$

代码使用 `__int128` 计算整数点积、叉积和排序关键字，再交给 `hypotl` 计算长度。这样既不需要对大整数直接平方，也避免了使用两个接近的大浮点数相减来求危险值。只在最终长度运算中使用 `long double`。

排序和去重需要 $O(n\log n)$ 时间，之后至多检查 $n$ 条候选直线，每条用 $O(1)$ 时间计算。总时间复杂度为 $O(n\log n)$，空间复杂度为 $O(n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

using i128 = __int128_t;
using ld = long double;

struct Point {
    long long x, y;
    i128 key;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    long long ax, ay, bx, by;
    cin >> n >> ax >> ay >> bx >> by;
    long long dx = bx - ax, dy = by - ay;
    vector<Point> p(n);
    for (auto& q : p) {
        cin >> q.x >> q.y;
        q.key = (i128)dx * q.y - (i128)dy * q.x;
    }
    sort(p.begin(), p.end(), [](const Point& u, const Point& v) {
        if (u.key != v.key) return u.key < v.key;
        if (u.x != v.x) return u.x < v.x;
        return u.y < v.y;
    });
    p.erase(unique(p.begin(), p.end(), [](const Point& u, const Point& v) {
        return u.x == v.x && u.y == v.y;
    }), p.end());
    n = (int)p.size();
    // 题目保证至少存在两个位置不同的建筑。
    if (n < 2) return 0;

    ld len = hypotl((ld)dx, (ld)dy);
    if (len == 0) {
        cout << fixed << setprecision(15) << 0.0L << '\n';
        return 0;
    }
    // 计算两个不同位置确定的无限直线的危险值。
    auto calc = [&](const Point& u, const Point& v) -> ld {
        i128 vx = v.x - u.x, vy = v.y - u.y;
        i128 ca = vx * (ay - u.y) - vy * (ax - u.x);
        i128 cb = vx * (by - u.y) - vy * (bx - u.x);
        if ((ca > 0 && cb > 0) || (ca < 0 && cb < 0)) return len;
        i128 dot = vx * dx + vy * dy;
        return min(len, hypotl((ld)dot, (ld)(ca + cb))
                        / hypotl((ld)vx, (ld)vy));
    };

    ld ans = 0;
    // 最后一轮检查排序后的首尾两个位置，不能省略。
    for (int i = 0; i < n; ++i) {
        ans = max(ans, calc(p[i], p[(i + 1) % n]));
    }
    cout << fixed << setprecision(15) << ans << '\n';
    return 0;
}
```
