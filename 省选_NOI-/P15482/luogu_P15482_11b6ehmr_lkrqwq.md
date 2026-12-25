设我们的构成的矩形为 $[L, R] \times (-\infty, H]$。钦定我们保留所有 $y \le H$ 的点，且不选一个颜色 $c$。那么先将颜色为 $c$ 的点按照 $x$ 排序，我们的 $[L, R]$ 有这几种选法：

- 让 $[L, R]$ 被相邻两个颜色为 $c$ 的点夹住。

- 将 $[L, R]$ 放在第一个颜色为 $c$ 的点的左边或者最后一个的右边。

这显然可以使用扫描线维护，我们对于每个颜色开 `set` 记录它们的横坐标，扫描到一个点的时候找出它对应颜色横坐标的前驱后继，使用树状数组查询即可。

这里有一个小细节，我们需要把 $y = H$ 的所有点计算完答案以后才能批量加入，否则提前将相邻点产生的间隙一分为二会影响答案的计算。

时间复杂度 $O(n \log n)$。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2026-08-05 09:36:07
 */
#include <bits/stdc++.h>
#define vi std::vector<int>
#define eb emplace_back
using ll = long long;
using pii = std::pair<int, int>;
#define all(x) (x).begin(),(x).end()
#define sz(x) ((int)(x).size())
#define chkmax(x, y) x = std::max(x, y)
#define chkmin(x, y) x = std::min(x, y)
int fio = (std::cin.tie(0)->sync_with_stdio(0), 0);
constexpr int N = 2e5 + 5;
int n, k, a[N], f[N], m;
std::set<int> pos[N];
struct Node {
    int x, y, c;
} p[N];
void add(int x, int y) {
    for (; x <= m; x += x & -x)
        f[x] += y;
}
int query(int x) {
    int ans = 0;
    for (; x > 0; x -= x & -x)
        ans += f[x];
    return ans;
}
int ask(int l, int r) {
    return query(r - 1) - query(l);
}
int32_t main() {
    int t; std::cin >> t;
    while (t--) {
        std::cin >> n >> k;
        for (int i = 1; i <= n; ++i)
            std::cin >> p[i].x >> p[i].y >> p[i].c, a[i] = p[i].x;
        std::sort(a + 1, a + n + 1);
        m = std::unique(a + 1, a + n + 1) - a - 1;
        std::fill(f, f + m + 1, 0);
        for (int i = 1; i <= n; ++i)
            p[i].x = std::lower_bound(a + 1, a + m + 1, p[i].x) - a;
        std::sort(p + 1, p + n + 1, [&](Node x, Node y) {
            return x.y < y.y;
        });
        for (int i = 1; i <= k; ++i) pos[i].clear();
        int ans = 0;
        for (int i = 1, j; i <= n; i = j) {
            for (j = i; p[j].y == p[i].y; ++j);
            for (int k = i; k < j; ++k) {
                auto& s = pos[p[k].c];
                auto it = s.lower_bound(p[k].x);
                if (it != s.end() && *it == p[k].x) continue;
                int l = it == s.begin() ? 0 : *std::prev(it);
                int r = it == s.end() ? m + 1 : *it;
                chkmax(ans, ask(l, r));
            }
            for (int k = i; k < j; ++k)
                pos[p[k].c].insert(p[k].x), add(p[k].x, 1);
        }
        for (int i = 1; i <= k; ++i) {
            int lst = 0;
            for (auto& p : pos[i])
                chkmax(ans, ask(lst, p)), lst = p;
            chkmax(ans, ask(lst, m + 1));
        }
        std::cout << ans << "\n";
    }
}
```
