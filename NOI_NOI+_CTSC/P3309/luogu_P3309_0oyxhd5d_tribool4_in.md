首先可以猜到合法的向量构成凸壳，然后需要维护区间构成的上凸壳。

具体的，跟斜率优化类似，考虑询问 $(x_0,y_0)$，我们需要求 $\max_i(x_0x_i+y_0y_i)$，不妨假设 $y_0>0$（反之直接把所有取反同样算一遍），设 $k=-\frac{x_0}{y_0}$，则求 $y_0\max_i(y_i-kx_i)$。发现后半部分类似斜率优化形式，考虑将 $(x_i,y_i)$ 视作一个点，相当于求一个斜率为 $k$ 的直线经过某个点，最大化斜率。因此可能的最优点是个上凸壳，最优直线一定是切在凸壳上某个点，求答案直接二分切点即可。

考虑如何维护区间构成的凸壳。直接用线段树发现 `push_up` 的复杂度是 $O(len)$ 的，于是寄了。发现此题中修改操作是从左往右的，且只需要询问一段“满了”的区间。因此可以只在一个区间满了的时候构建凸包，复杂度就对了。

代码：

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 4e5 + 10;
int n;
struct Point {
    int x, y;
    Point() {}
    Point(int x, int y) : x(x), y(y) {}
};
Point operator-(const Point &a, const Point &b) { return Point(a.x - b.x, a.y - b.y); }
ll operator*(const Point &a, const Point &b) { return 1ll * a.x * b.y - 1ll * a.y * b.x; }
bool operator<(const Point &a, const Point &b) { return a.x < b.x || (a.x == b.x && a.y < b.y); }
vector<Point> t[N << 2][2];
bool full[N << 2];
void push_up(int p) {
    for (int o = 0; o < 2; o++) {
        vector<Point> v;
        for (auto itl = t[p << 1][o].begin(), itr = t[p << 1 | 1][o].begin(); itl != t[p << 1][o].end() || itr != t[p << 1 | 1][o].end();) {
            if (itr == t[p << 1 | 1][o].end() || (itl != t[p << 1][o].end() && (*itl) < (*itr))) v.push_back(*(itl++));
            else v.push_back(*(itr++));
        }
        int tot = 0;
        for (auto pt : v) {
            while (tot > 1 && (t[p][o][tot - 1] - t[p][o][tot - 2]) * (pt - t[p][o][tot - 2]) >= 0) t[p][o].pop_back(), --tot;
            t[p][o].push_back(pt), ++tot;
        }
        full[p] = 1;
    }
}
void update(int p, int l, int r, int x, Point pt) {
    if (l == r) return full[p] = 1, t[p][0].push_back(pt), t[p][1].push_back(Point(-pt.x, -pt.y));
    int mid = (l + r) >> 1;
    if (x <= mid) update(p << 1, l, mid, x, pt);
    else update(p << 1 | 1, mid + 1, r, x, pt);
    if (full[p << 1 | 1]) push_up(p);
}
ll calc(int p, int x0, int y0) {
    int o = y0 > 0 ? 0 : (x0 = -x0, y0 = -y0, 1);
    int l = 0, r = t[p][o].size() - 2, ans = t[p][o].size() - 1;
    while (l <= r) {
        int mid = (l + r) >> 1;
        if (1ll * (t[p][o][mid + 1].y - t[p][o][mid].y) * y0 <= -1ll * x0 * (t[p][o][mid + 1].x - t[p][o][mid].x)) ans = mid, r = mid - 1;
        else l = mid + 1;
    }
    return 1ll * x0 * t[p][o][ans].x + 1ll * y0 * t[p][o][ans].y;
}
ll query(int p, int l, int r, int x, int y, Point pt) {
    if (x <= l && r <= y) return calc(p, pt.x, pt.y);
    int mid = (l + r) >> 1;
    ll ans = -0x3f3f3f3f3f3f3f3f;
    if (x <= mid) ans = max(ans, query(p << 1, l, mid, x, y, pt));
    if (mid < y) ans = max(ans, query(p << 1 | 1, mid + 1, r, x, y, pt));
    return ans;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    auto decode = [](int &x, ll lastans) { x ^= (lastans & 0x7fffffff); };
    char ch, op;
    cin >> n >> ch;
    ll lstans = 0;
    for (int i = 1, x, y, l, r, tot = 0; i <= n; i++) {
        cin >> op >> x >> y;
        if (ch != 'E') decode(x, lstans), decode(y, lstans);
        if (op == 'A') {
            update(1, 1, n, ++tot, Point(x, y));
        } else if (op == 'Q') {
            cin >> l >> r;
            if (ch != 'E') decode(l, lstans), decode(r, lstans);
            cout << (lstans = query(1, 1, n, l, r, Point(x, y))) << '\n';
        }
    }
    return 0;
}
```
