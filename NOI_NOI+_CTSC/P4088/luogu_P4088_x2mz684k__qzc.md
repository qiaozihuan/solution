首先列出式子：$ans_i = \min_{j=1}^n \{|a_i-x_j|+|b_i-y_j|+t_j\}$，式中有绝对值，有些麻烦。如果说只考虑在 $(a_i, b_i)$ 左下角的弹弓，则贡献为 $(a_i + b_i) + (-x_j - y_j + t_j)$，那么先将所有的弹弓按 $x$ 排序，就可以得到 $x_j \le a_i$ 的弹弓，对于 $y$ 的限制可以维护一个 $y \rightarrow w$ 的映射，求一个前缀最小值即可，其中 $w = -x -y+t$，用树状数组维护即可。

旋转四次坐标系即可得到所有的答案，注意可以不走弹弓，且需要离散化 $y$。

::::success[代码]{open}
```cpp
#include <bits/stdc++.h>
int lowbit(int x) { return x & -x; }
using namespace std;

const int N = 1e5 + 10;
int n, m, b[N * 2]; long long ans[N];
struct node { long long x, y, yy, z, w; } a[N], q[N];
struct BIT {
    long long c[N * 2];
    void init() { for (int i = 1;i <= n + m;i++) c[i] = 1e18; }
    void update(int x, long long y) { for (;x <= n + m;x += lowbit(x)) c[x] = min(c[x], y); }
    long long query(int x) { long long r = 1e18; for (;x;x -= lowbit(x)) r = min(c[x], r); return r; }
} tr;
void solve() {
    // (x, y) -> (-y, x)
    for (int i = 1;i <= m;i++) {
        int t = q[i].x;
        q[i].x = -q[i].y, q[i].y = b[i] = t;
    }
    for (int i = 1;i <= n;i++) {
        int t = a[i].x;
        a[i].x = -a[i].y, a[i].y = b[i + m] = t;
        a[i].w = -a[i].x - a[i].y + a[i].z;
    }
    sort(q + 1, q + 1 + m, [](const node & a, const node & b) { return a.x < b.x; });
    sort(a + 1, a + 1 + n, [](const node & a, const node & b) { return a.x < b.x; });
    sort(b + 1, b + 1 + n + m);
    for (int i = 1;i <= m;i++)
        q[i].yy = lower_bound(b + 1, b + 1 + n + m, q[i].y) - b;
    for (int i = 1;i <= n;i++)
        a[i].yy = lower_bound(b + 1, b + 1 + n + m, a[i].y) - b;
    // |a - x| + |b - y| + t = a + b - x - y + t
    tr.init();
    for (int i = 1, j = 1;i <= m;i++) {
        while (j <= n && a[j].x <= q[i].x) tr.update(a[j].yy, a[j].w), j++;
        ans[q[i].z] = min(ans[q[i].z], q[i].x + q[i].y + tr.query(q[i].yy));
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr);

    cin >> n >> m;
    for (int i = 1;i <= n;i++)
        cin >> a[i].x >> a[i].y >> a[i].z;
    for (int i = 1;i <= m;i++)
        cin >> q[i].x >> q[i].y, ans[q[i].z = i] = abs(q[i].x - q[i].y);
    solve(); solve(); solve(); solve();
    for (int i = 1;i <= m;i++)
        cout << ans[i] << "\n";

    return 0;
}
```
::::
