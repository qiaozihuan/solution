## [洛谷 P8688](https://www.luogu.com.cn/problem/P8688)

### 题意

给定 $n, m, k$，求有多少对 $(i, j)$ 满足 $1 \le i \le n, 0 \le j \le \min(i, m)$ 且 $\tbinom{i}{j} \equiv 0 \pmod{k}$。

### 思路

根据 Lucas 定理，可以发现，只有当 $i$ 的 $p$ 进制下某一位上的数小于 $j$ 的这一位时，$\tbinom{i}{j}$ 才会为 $0$。

所以，可以考虑按位枚举，做数位 dp。

但是由于正向的条件为存在某一位 $i < j$，并不是很好写，所以考虑反向的条件，也就是所有位都满足 $i \ge j$。

特别注意一下 $i, j$ 的范围即可。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;

const int N = 65, mod = 1e9 + 7, inv = 500000004;

int T, p, pos = 63;
ll n, m, dp[N][2][2], P[N] = {1};

ll F(ll n, ll m) {
    return (n <= m ? (n + 1) % mod * ((n + 2) % mod) % mod * inv % mod : (m + 1) % mod * ((m + 2) % mod) % mod * inv % mod + (n - m) % mod * ((m + 1) % mod) % mod) % mod;
}

void Solve() {
    cin >> n >> m, dp[pos + 1][0][0] = 1;
    for (int i = pos; i >= 0; i--) {
        int lim1 = (n / P[i]) % p, lim2 = (m / P[i]) % p;
        // dp[i + 1][0][0]
        dp[i][0][0] += dp[i + 1][0][0] * (lim1 >= lim2);
        dp[i][0][1] += dp[i + 1][0][0] * min(lim1 + 1, lim2) % mod;
        dp[i][1][0] += dp[i + 1][0][0] * max(0, lim1 - lim2) % mod;
        dp[i][1][1] += dp[i + 1][0][0] * F(lim1 - 1, lim2 - 1) % mod;

        // dp[i + 1][0][1]
        dp[i][0][1] += dp[i + 1][0][1] * min(lim1 + 1, p) % mod;
        dp[i][1][1] += dp[i + 1][0][1] * F(lim1 - 1, p - 1) % mod;

        // dp[i + 1][1][0]
        dp[i][1][0] += dp[i + 1][1][0] * max(0, p - lim2) % mod;
        dp[i][1][1] += dp[i + 1][1][0] * F(p - 1, lim2 - 1) % mod;

        // dp[i + 1][1][1]
        dp[i][1][1] += dp[i + 1][1][1] * F(p - 1, p - 1) % mod;

        dp[i][0][0] %= mod, dp[i][0][1] %= mod, dp[i][1][0] %= mod, dp[i][1][1] %= mod;
    }
    ll s = (dp[0][0][0] + dp[0][0][1] + dp[0][1][0] + dp[0][1][1]) % mod;
    cout << (F(n, m) + mod - s) % mod << '\n';
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < 2; j++) {
            for (int k = 0; k < 2; k++) dp[i][j][k] = 0;
        }
    }
}

int main() {
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> T >> p;
    __int128 tmp = 1;
    for (int i = 1; i < N && pos == 63; i++) {
        P[i] = P[i - 1] * p, tmp *= p;
        if (tmp >= 1e18) pos = i - 1;
    }
    while (T--) Solve();
    return 0;
}
```
