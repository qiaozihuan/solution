先固定直线的方向，再考虑它应该放在哪里。取该方向的单位法向量 $u$，直线就能写成 $u\cdot p=c$。第 $i$ 个人在时间 $T$ 内能到达这条线，当且仅当 $|u\cdot p_i-c|\le Tv_i$，也就是 $c$ 位于区间 $[u\cdot p_i-Tv_i,u\cdot p_i+Tv_i]$ 中。所有人都能到达，等价于这些区间存在公共交集。

一组实数区间存在公共交集，当且仅当任意一个左端点不超过任意一个右端点。因此固定方向时，时间必须满足 $T\ge u\cdot(p_i-p_j)/(v_i+v_j)$，其中 $i,j$ 可以任取。将所有 $q_{ij}=(p_i-p_j)/(v_i+v_j)$ 看成新的平面点，就得到了一个纯几何问题：选择单位向量 $u$，使这些点沿 $u$ 的最大投影尽量小。

接下来取新点集的凸包。凸组合不会让投影超过原点集的最大值，所以取凸包不改变答案。由于每个 $q_{ij}$ 都有对应的 $-q_{ij}$，这个凸包关于原点中心对称。某个方向上的最大投影，就是该方向支撑线到原点的距离；在所有方向中取最小值，则是以原点为圆心、能放进凸包的最大圆的半径。

现在不必枚举方向了。凸包是各条边内侧半平面的交集，一个以原点为圆心的圆能放进去，恰好要求半径不超过原点到每条边所在直线的距离。因此枚举凸包边 $a,b$，取 $|a\times b|/|a-b|$ 的最小值就是答案。若凸包只有一个点或退化成线段，选择与该线段垂直的投影方向即可让所有投影为零，答案也就是零。

实现时，对每个无序点对生成正负两个新点，排序、去重，再用 Andrew 算法建凸包。坐标计算、叉积和距离统一使用 `long double`，避免在速度归一化和接近共线的情况下过早丢失精度。

### 复杂度分析

新点数量为 $O(N^2)$，排序耗时 $O(N^2\log N)$，其后的建凸包和边扫描均为线性。总时间复杂度为 $O(N^2\log N)$，空间复杂度为 $O(N^2)$。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ld = long double;

struct Point {
    ld x, y;
    Point operator-(Point b) const { return {x - b.x, y - b.y}; }
    bool operator<(Point b) const { return x != b.x ? x < b.x : y < b.y; }
};
ld cross(Point a, Point b) { return a.x * b.y - a.y * b.x; }

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n;
    cin >> n;
    vector<ld> x(n), y(n), v(n);
    for (int i = 0; i < n; ++i) cin >> x[i] >> y[i] >> v[i];
    vector<Point> p;
    for (int i = 0; i < n; ++i) for (int j = 0; j < i; ++j) {
        Point a{(x[i] - x[j]) / (v[i] + v[j]), (y[i] - y[j]) / (v[i] + v[j])};
        p.push_back(a);
        p.push_back({-a.x, -a.y});
    }
    sort(p.begin(), p.end());
    p.erase(unique(p.begin(), p.end(), [](Point a, Point b) {
        return a.x == b.x && a.y == b.y;
    }), p.end());
    vector<Point> h;
    for (Point a : p) {
        while (h.size() >= 2 && cross(h.back() - h[h.size() - 2], a - h.back()) <= 0) h.pop_back();
        h.push_back(a);
    }
    int lower = h.size();
    for (int i = (int)p.size() - 2; i >= 0; --i) {
        while ((int)h.size() > lower && cross(h.back() - h[h.size() - 2], p[i] - h.back()) <= 0) h.pop_back();
        h.push_back(p[i]);
    }
    if (h.size() > 1) h.pop_back();
    ld ans = 0;
    if (h.size() >= 3) {
        ans = numeric_limits<ld>::infinity();
        for (int i = 0; i < (int)h.size(); ++i) {
            Point a = h[i], b = h[(i + 1) % h.size()];
            ans = min(ans, fabsl(cross(a, b)) / hypotl(a.x - b.x, a.y - b.y));
        }
    }
    cout << fixed << setprecision(15) << ans << '\n';
}
```
