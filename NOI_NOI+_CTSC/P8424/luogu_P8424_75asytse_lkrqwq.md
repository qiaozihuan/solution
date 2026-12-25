设整个序列的重心为 $P$，我们可以把箱子覆盖的区间记作 $[P - X, P + Y]$，问题就转化为求最小的 $X + Y$。

我们发现为了最小化，我们就只需要考虑离 $P$ 最靠左或最靠右的重心。这启发我们预处理 $lv_i$ 和 $rv_i$ 表示所有长度为 $i$ 的区间中最大的 $\le P$ 的平均数和最小的 $\ge P$ 的平均数。这个容易求出，因为 $lv_i$ 和 $rv_i$ 与 $lv_{i - 1}$ 和 $rv_{i - 1}$ 的对应区间分别只会扩展一个端点，因此是线性的。考虑我们在剩余砝码数量为 $i$ 的时候选择了一个删除后的重心，那么删除完后扩展出的重心区间要满足 $X \ge P - lv_i$ 或 $Y \ge rv_i - P$。否则这个重心肯定是取不到的。取等显然是最优的，那么我们从大到小枚举 $X = P - lv_i$，对于 $P - lv_j \le X$ 我们不用管，$P - lv_j > X$ 的我们可以记录满足 $P - lv_j > X$ 时 $Y = rv_j - P$ 的最大值，用 $X + Y$ 更新答案即可。

总时间复杂度 $O(n \log n)$。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2026-05-14 13:19:58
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
constexpr int N = 2e5 + 5;
int n, a[N], pre[N];
double lv[N], rv[N];
pii bestl[N], bestr[N];
std::pair<double, double> q[N];
pii tl(pii x) {
    return {x.first - 1, x.second};
}
pii tr(pii x) {
    return {x.first, x.second + 1};
}
double val(pii x) {
    if (x.first < 0 || x.first > x.second || x.second > n) return -1e9;
    return 1.0 * (pre[x.second] - pre[x.first - 1]) / (x.second - x.first + 1);
}
int32_t main() {
    // freopen("seesaw.in", "r", stdin);
    // freopen("seesaw.out", "w", stdout);
    std::cin >> n;
    for (int i = 1; i <= n; ++i)
        std::cin >> a[i], pre[i] = pre[i - 1] + a[i];
    double avg = 1.0 * pre[n] / n;
    for (int i = 1; i <= n; ++i)
        if (1.0 * a[i] <= avg) bestl[1] = {i, i}, lv[1] = a[i];
    for (int i = n; i >= 1; --i) 
        if (1.0 * a[i] >= avg) bestr[1] = {i, i}, rv[1] = a[i];
    // std::cout << lv[1] << " " << rv[1] << "\n";
    for (int i = 2; i <= n; ++i){
        pii x = tl(bestl[i - 1]), y = tr(bestl[i - 1]);
        // std::cout << val()
        if (val(x) < val(y)) std::swap(x, y);
        bestl[i] = (val(x) <= avg ? x : y);
        lv[i] = val(bestl[i]);
        // std::cout << lv[i] << " ";
    }
    // std::cout << "\n";
    for (int i = 2; i <= n; ++i){
        pii x = tl(bestr[i - 1]), y = tr(bestr[i - 1]);
        if (val(x) > val(y)) std::swap(x, y);
        bestr[i] = (val(x) >= avg ? x : y);
        rv[i] = val(bestr[i]);
        // std::cout << rv[i] << " ";
    }
    // std::cout << "\n";
    for (int i = 1; i <= n; ++i) q[i] = {avg - lv[i], rv[i] - avg};
    std::sort(q + 1, q + n + 1);
    double mn = 0, ans = 1e9;
    for (int i = n; i >= 1; --i) {
        chkmin(ans, mn + q[i].first);
        chkmax(mn, q[i].second);
    }
    std::cout << std::fixed << std::setprecision(9) << ans << "\n";
}
```
