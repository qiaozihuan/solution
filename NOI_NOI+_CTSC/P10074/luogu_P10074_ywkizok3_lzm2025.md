## 题意简述

给定序列 $\{a_n\}$。有一个隐藏的排列 $\{p_n\}$。定义一次操作为选定一个 $x$ 使得 $a_{p_x} \gets a_{p_x} - 1$，你操作完后可以知道 $[a_{p_x} = 0]$。问在最优策略下，对于所有 $p$ 使得 $\sum_{i = 1}^n [a_i = 0] = m$ 的最大可能操作次数。$m \le n \le 2000$。

## 思路

考虑最优策略是什么。

如果你想使某个 $a_i \le x$ 的数减到 $0$，显然你至少要对某个数减 $x$ 次。如果这个数原来就不超过 $x$ 它肯定会被减到 $0$，否则它肯定大于 $x$，就需要换一个数。最坏情况下就是全部大于 $x$ 的数都减掉了 $x$，最后把某一个 $x$ 减到 $0$。

由于我们操作完这一轮之后就可以知道被操作过的原始值大于 $x$ 的位置，所以按 $x$ 从大到小一定是不劣的。因为操作 $x$ 时可以不再对之间已经判断过大于 $x' > x$ 的数去减掉 $x$。

当然还需要满足 $\exist i \models a_i = x$，否则将 $x$ 替换为 $\max_{a_i \le x} a_i$ 一定不劣。

借此考虑一个 DP。先将 $a_i$ 从大到小排序。设 $dp_{i, j}$ 表示已经操作了 $i$ 次，且最后一次操作选定的 $x = a_j$ 的最小代价。枚举上一次操作的位置 $k$，则最坏情况下我们要将 $k + 1 \sim j$ 的位置全部减掉 $a_j$，也就是：

$$
dp_{i, j} = \min_{k = 0}^{j - 1} dp_{i - 1, k} + (j - k) a_j
$$

初始状态为 $dp_{0, 0} = 0$。这是一个 $O(n m)$ 状态和 $O(n)$ 转移的 DP，直接做~~看起来~~过不了。但是发现这个式子可以斜率优化于是就做完了，时间复杂度 $O(nm)$，空间复杂度可以用滚动数组优化到 $O(n)$。

## 代码

注释掉的地方是暴力。注意计算斜率的部分要开 `__int128_t`。

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;
using i128 = __int128_t;
constexpr i64 INF = 0x3f3f3f3f3f3f3f3f;
int n, m;
int a[2007];
i64 dp[2][2007];
int now;
i64 slope_up(int i, int j) { return dp[now ^ 1][j] - dp[now ^ 1][i]; }
int slope_down(int i, int j) { return j - i; }
vector<int> stk;
signed main() {
    cin.tie(nullptr);
    cout.tie(nullptr);
    ios::sync_with_stdio(false);
#ifndef LOCAL
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
#endif
    cin >> n >> m;
    for (int i = 1; i <= n; i++) cin >> a[i];
    sort(a + 1, a + n + 1, greater<int>());
    now = 0;
    dp[now][0] = 0;
    fill(dp[now] + 1, dp[now] + n + 1, INF);
    for (int _ = 1; _ <= m; _++) {
        now ^= 1;
        fill(dp[now], dp[now] + _, INF);
        stk.clear();
        stk.emplace_back(_ - 1);
        for (int i = _; i <= n; i++) {
            // for (int j = 0; j < i; j++) dp[now][i] = min(dp[now][i], dp[now ^ 1][j] + (i64)(i - j) * a[i]);
            while (stk.size() >= 2 && slope_up(stk[stk.size() - 2], stk[stk.size() - 1]) >
                                          (i64)a[i] * slope_down(stk[stk.size() - 2], stk[stk.size() - 1]))
                stk.pop_back();
            dp[now][i] = dp[now ^ 1][stk.back()] + (i64)(i - stk.back()) * a[i];
            while (stk.size() >= 2 &&
                   (i128)slope_up(stk[stk.size() - 2], stk[stk.size() - 1]) * slope_down(stk[stk.size() - 1], i) >=
                       (i128)slope_up(stk[stk.size() - 1], i) *
                           slope_down(stk[stk.size() - 2], stk[stk.size() - 1]))
                stk.pop_back();
            stk.emplace_back(i);
        }
    }
    cout << *min_element(dp[now] + 1, dp[now] + n + 1) << '\n';
}
```
