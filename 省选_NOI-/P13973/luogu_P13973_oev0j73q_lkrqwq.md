我们先使用一个转换 $x = \sum_{y \ge 1} [x \ge y]$，那么 $\lfloor\frac{\max}{\min}\rfloor = \sum_{y \ge 1} [\max \ge y \cdot \min]$。

枚举 $t = y \cdot \min$，我们枚举所有值以 $t$ 为因数的位置 $i$，那么此时 $y = \frac{t}{a_i}$。那我们要求的就是所有以 $a_i$ 为最小值，最大值 $\ge t$ 的区间数量。这怎么维护呢？考虑将 $t$ 倒过来枚举，用树状数组维护 $a_i \ge t$ 的位置，我们在枚举 $i$ 的时候求出左边第一个和右边第一个被激活的位置 $l, r$，那么范围在 $[l + 1, r - 1]$ 中的区间最大值就 $< t$。但是我们还要保证 $a_i$ 能作为最小值，单调栈预处理并截断区间即可。最后用容斥原理减去非法部分再求和即可。

时间复杂度 $O(V \log n \log V)$。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2026-05-06 12:39:25
 */
#include <bits/stdc++.h>
#define int long long
#define vi std::vector<int>
#define eb emplace_back
using ll = long long;
using pii = std::pair<int, int>;
#define all(x) (x).begin(),(x).end()
#define sz(x) ((int)(x).size())
#define chkmax(x, y) x = std::max(x, y)
#define chkmin(x, y) x = std::min(x, y)
int fio = (std::cin.tie(0)->sync_with_stdio(0), 0);
constexpr int N = 5e5 + 5;
int n, a[N], l[N], r[N], pos[N], f[N];
std::vector<int> buc[N];
// x = sum_{y >= 1} [x >= y]
void add(int x, int y) {
    for (; x <= n; x += x & -x)
        f[x] += y;
}
int query(int x) {
    int ans = 0;
    for (; x > 0; x -= x & -x)
        ans += f[x];
    return ans;
}
int kth(int k) {
    if (!k) return 0;
    int x = 0;
    for (int i = 1 << 19; i > 0; i >>= 1) {
        if (x + i <= n && f[x + i] < k)
            k -= f[x += i];
    }
    return x + 1;
}
int32_t main() {
    std::cin >> n; int v = 0;
    for (int i = 1; i <= n; ++i) {
        std::cin >> a[i], chkmax(v, a[i]);
        pos[a[i]] = i, r[i] = n + 1;
    }
    for (int i = 1; i <= n; ++i) {
        for (int j = a[i]; j <= v; j += a[i])
            buc[j].eb(i);
    }
    std::stack<int> s;
    for (int i = 1; i <= n; ++i) {
        while (!s.empty() && a[s.top()] > a[i])
            s.pop();
        if (!s.empty()) l[i] = s.top();
        s.push(i);
    }
    while (!s.empty()) s.pop();
    for (int i = n; i >= 1; --i) {
        while (!s.empty() && a[s.top()] > a[i])
            s.pop();
        if (!s.empty()) r[i] = s.top();
        s.push(i);
    }
    int ans = 0;
    for (int t = v; t >= 1; --t) {
        if (pos[t]) add(pos[t], 1);
        for (auto& i : buc[t]) {
            int ac = query(i);
            ans += (i - l[i]) * (r[i] - i);
            ans -= (i - std::max(l[i], kth(ac))) * (std::min(r[i], kth(ac + 1)) - i); 
        }
    }
    std::cout << ans << "\n";
}

```
