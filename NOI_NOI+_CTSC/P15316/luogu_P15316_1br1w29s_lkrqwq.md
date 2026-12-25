挺好的题。

先转化问题，令 $S_j = \{i \mid a_i \ge j\}, F(S) = \sum_{[l, r] \subseteq S} w_{l, r}$，那么本题等价于：选出若干个 $S_1 \supseteq S_2 \supseteq \ldots \supseteq S_m$，使得 $\sum |S_i| = x$，最大化 $\sum F(S_i)$。

考虑分析 $F$ 的性质。对于两个集合 $S, T$，显然有 $F(S) + F(T) \le F(S \cup T) + F(S \cap T)$。证明也简单，令 $I(S)$ 为所有被 $S$ 包含的区间集合，有 $I(S) \cup I(T) \subseteq I(S \cup T), I(S) \cap I(T) = I(S \cap T)$，因此 $F(S \cup T) \ge \sum_{[l, r] \in I(S) \cup I(T)} w_{l, r} = F(S) + F(T) - F(S \cap T)$，不等式成立。

可以发现 $(S \cup T) \supseteq (S \cap T)$，也就是说我们并不在意 $S$ 之间的关系，那么考虑对于每个 $|S| = k$ 求出 $F(S)$ 的最大值。令 $f_{i, j}$ 表示前 $i$ 个位置中选出了 $j$ 个位置的 $F(S)$ 最大值，考虑将 $S$ 分解成若干极长区间，有转移：

$$
f_{i, j} = \max\left(f_{i - 1, j}, \max_{1 \le l \le i, i - l + 1 \le j} f_{l - 2, j - (i - l + 1)} + \sum_{l \le l', r' \le i} w_{l', r'}\right)
$$

令 $d_k = f_{n, k}$ 即为所求。然后就变成了对 $n$ 个大小为 $k$，价值为 $d_k$ 的物品做完全背包。但是 $x$ 很大，因此考虑一个贪心策略：找出 $\frac{d_k}{k}$ 最大的点，记作 $k_0$，然后令 $p_k = d_{k_0}k - d_kk_0$。这样一来，我们把最大化 $d_k$ 之和转换成了最小化 $p_k$ 之和。这样转化这意味着 $p_{k_0} = 0$，所以对于所有 $y \equiv x \pmod{k_0}$，我们总是能使用多个 $p_{k_0}$ 让 $y$ 凑到 $x$，前提是 $y \le x$。

再考虑一个结论：我们选的 $p_k$ 的数量肯定不会超过 $k_0 - 1$。因为 $y$ 至多产生 $k_0$ 个余数，如果在选择 $p_k$ 的过程中出现了重复余数，把它们构成的环删去是不劣的。所以 $y \le \min(x, n(k_0 - 1)) \le \min(x, n(n - 1))$。

有了这些结论，我们可以设计 dp 了。令 $b = \min(x, n(n-1))$，$g_{i, j}$ 表示在 $p_{1 \sim i}$ 中选择，下标之和为 $j$ 的最小 $p$ 和，只需要 $j \le b$ 的状态。然后令 $P = \min_{j \le b, j \equiv x \pmod{k_0}} g_{n, j}$，答案就是 $\frac{d_{k_0}x - P}{k_0}$。时间复杂度 $O(n^3)$。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2026-10-10 07:53:53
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
constexpr int N = 55;
int n, x, w[N][N], dp[N][N], d[N], f[N * N];
int W(int l, int r) {
    return w[r][r] - w[l - 1][r] - w[r][l - 1] + w[l - 1][l - 1]; 
}
int32_t main() {
    int t; std::cin >> t;
    while (t--) {
        std::cin >> n >> x;
        memset(w, 0, sizeof w);
        for (int i = 1; i <= n; ++i)
            for (int j = i; j <= n; ++j)
                std::cin >> w[i][j];
        for (int i = 1; i <= n; ++i)
            for (int j = 1; j <= n; ++j)
                w[i][j] += w[i - 1][j];
        for (int i = 1; i <= n; ++i)
            for (int j = 1; j <= n; ++j)
                w[i][j] += w[i][j - 1];
        memset(dp, 0xcf, sizeof dp);
        dp[0][0] = 0;
        for (int i = 1; i <= n; ++i) {
            for (int j = 0; j <= i; ++j) {
                dp[i][j] = dp[i - 1][j];
                for (int l = std::max(1ll, i - j + 1); l <= i; ++l)
                    chkmax(dp[i][j], W(l, i) + (l > 1 ? dp[l - 2][j - (i - l + 1)] : 0));
            }
        }
        int k0 = -1;
        for (int k = 1; k <= n; ++k)
            if (k0 == -1 || dp[n][k] * k0 > dp[n][k0] * k)
                k0 = k;
        // dp[n][k0] * k - dp[n][k] * k0
        for (int k = 1; k <= n; ++k)
            d[k] = dp[n][k0] * k - dp[n][k] * k0;
        int b = std::min(x, n * (n - 1));
        memset(f, 0x3f, sizeof f);
        f[0] = 0;
        for (int i = 1; i <= n; ++i) {
            for (int j = i; j <= b; ++j)
                chkmin(f[j], f[j - i] + d[i]);
        }
        int mn = 1e12;
        for (int i = x % k0; i <= b; i += k0)
            chkmin(mn, f[i]);
        std::cout << (dp[n][k0] * x - mn) / k0 << "\n";
    }
}
```
