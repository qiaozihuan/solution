### [P17820 夜隠染 / color](https://www.luogu.com.cn/problem/P17820)

想了好久才想出来，看来我还是太菜了，不太擅长这方面的题吧。

### 解题思路

设 $X_t$ 为摸了 $t$ 个球之后，摸出球中的最小的出现次数。

那么 $(t+1)$ 次猜对的概率为 $\frac{n-X_t}{nk-t}$，根据期望的线性性，答案为 $\sum_{t=0}^{nk-1} \frac{n-  \mathbb{E}[X_t]}{nk - t}$。

根据公式 $\mathbb{E}[X] = \sum_{r=1} \Pr(X \ge r)$ 可以对上面式子拆贡献。

那么问题就变成了在摸了 $t$ 个球之后，每种球出现次数大于等于 $r$ 的概率。

我们可以依据这个设 $dp_{r,i,j}$ 为有 $i$ 种颜色，摸出 $j$ 个球后，每种球出现次数大于等于 $r$ 的方案数。

考虑从 $r+1$ 向 $r$ 转移，假设这 $i$ 种颜色中 $(i−p)$ 种恰好选了 $r$ 次，而剩下的 $p$ 种则选了至少 $r+1$ 次，则可以得到：

$$
dp_{r,i,j}= \sum_{p=0}^{i} {i \choose p}{n \choose r}^{i-p} dp_{r+1,p,j-r(i-p)}
$$

滚动数组优化掉 $r$ 维，时间复杂度 $\mathcal{O}(n^2k^3)$，卡一卡能过。


:::success[Code]

```cpp
# include <bits/stdc++.h>
using namespace std;
const int MOD = 998244353;
const int N = 8e3 + 10;
long long fac[N], inv[N];
long long dp[15][N], f[N], E[N];
long long qpow(long long x, long long b) {
    long long ret = 1;
    while (b) {
        if (b & 1) {
            ret = ret * x % MOD;
        }
        x = x * x % MOD;
        b >>= 1;
    }
    return ret;
}
void init() {
    fac[0] = 1;
    for (int i = 1; i < N; i++) {
        fac[i] = fac[i - 1] * i % MOD;
    }
    inv[N - 1] = qpow(fac[N - 1], MOD - 2);
    for (int i = N - 2; i >= 0; i--) {
        inv[i] = inv[i + 1] * (i + 1) % MOD;
    }
}
long long C(long long n, long long m) {
    if (n < 0 || m < 0 || n < m) {
        return 0;
    }
    return fac[n] * inv[m] % MOD * inv[n - m] % MOD;
}
int main() {
    int n, k;
    scanf("%d%d", &n, &k);
    init();
    long long ret = 0;
    dp[0][0] = 1;
    for (int r = n; r > 0; r--) {
        f[0] = 1;
        for (int i = 1; i <= n; i++) {
            f[i] = C(n, r) * f[i - 1] % MOD;
        }
        for (int i = k; i >= 0; i--) {
            for (int p = 0; p < i; p++) {
                for (int j = r * i; j <= r * (i - p) + n * p; j++) {
                    dp[i][j] = (dp[i][j] + C(i, p) * f[i - p] % MOD * dp[p][j - r * (i - p)] % MOD) % MOD;
                }
            }
        }
        for (int i = 0; i < n * k; i++) {
            E[i] = (E[i] + dp[k][i] * qpow(C(n * k, i), MOD - 2) % MOD) % MOD;
        }
    }
    for (int i = 0; i < n * k; i++) {
        ret = (ret + (n - E[i] + MOD) % MOD * qpow(n * k - i, MOD - 2) % MOD) % MOD;
    }
    printf("%lld", ret);
    return 0;
}
```

:::
