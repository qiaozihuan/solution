挺困难的题，这里希望能讲清楚。

:::info[前置知识：多重集合的全排列数公式]
有 $n$ 种字符，数量分别为 $a_1,a_2,\dots,a_n$，对这些字符随机排列能得到的字符串总数为

$$
\frac{(\sum_{i=1}^n a_i)!}{\prod_{i=1}^n a_i!}
$$

:::

首先我们转化一下题意，把树拍到 prufer 序列上，则一个点的度数等于这个点在 prufer 序列中的出现次数加一。

那么度数为 $1$ 的点等价于在 prufer 序列中没有出现，度数最大的点在 prufer 序列中出现次数最大。

我们考虑枚举 $y$ 作为 prufer 序列中的众数，由于众数可能存在多个，我们枚举有 $x$ 个众数，这些众数中的权值最大者为 $a_i$，有 $p$ 个非众数点在 prufer 序列中出现。

叶子结点数为 $n - x - p$，由于条件 $a_i \le n - x - p$ 又由于 $x \times y + p \le n - 2$ 则有 $p \le \min \{ n - a_i - x,n - 2 - x \times y\}$。

将 $a_i$ 升序排序，尝试确定众数可以是哪些权值，非众数可以是哪些权值，对应的方案数。除了点 $i$ 以外的众数权值可以从 $a_1,a_2,\dots,a_{i-1}$ 中任选，这部分系数为 $\binom{i-1}{x-1}$。还剩 $n - x$ 个权值没有选，分配给非众数，设有 $d_j$ 个非众数出现了 $j$ 次，运用多重集合的全排列数公式，这部分系数为 $\binom{n-x}{p} \times \frac{p!}{\prod_j d_j!}$。

把结点按众数结点和非众数结点分类，设众数结点构成集合为 $S$，非众数结点构成集合为 $T$。对于每个结点在 prufer 序列中的出现位置计数，设第 $i$ 个结点在 prufer 序中出现了 $c_i$ 次，运用多重集合的全排列数公式，答案为：

$$
\binom{i-1}{x-1} \times \binom{n-x}{p} \times \frac{(n-2)!}{\prod_{i=1}^n c_i!} \times \frac{p!}{\prod_j d_j!}
$$

将答案拆开来：

$$
\binom{i-1}{x-1} \times \binom{n-x}{p} \times \frac{(n-2)!}{\prod_{i \in S} c_i! \times \prod_{i \in T} c_i!}\times \frac{p!}{\prod_j d_j!}
$$

即：
$$
\binom{i-1}{x-1} \times \binom{n-x}{p} \times \frac{(n-2)!}{(y!)^x }\times \frac{p!}{\prod_j d_j! \times \prod_{i \in T} c_i!}
$$

对于 $\frac{1}{\prod_j d_j! \times \prod_{i \in T} c_i!}$ 这一项可以直接 DP，设 $f_{i,j,k}$ 为非众数出现次数 $\le i$，种数为 $j$，总出现次数为 $k$，所有 $T$ 的划分下的权值和。转移时每次枚举某一个出现次数 $i$ 出现了 $d_i$ 个数即可。

由于调和级数，时间复杂度是 $O(n^3 \log n)$ 的。

:::success[CODE]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 255, N = 250, mod = 998244353;
int T, n;
int f[maxn][maxn][maxn];// 前 i 次，j 种，总大小 k
int C[maxn][maxn], fac[maxn], inv[maxn], a[maxn];
inline int qpow(int x, int y) {
    int res = 1;
    while (y) {
        if (y & 1) res = res * x % mod;
        x = x * x % mod;
        y >>= 1;
    }
    return res;
}
inline void GOGOGO() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];
    sort(a + 1, a + n + 1);
    memset(f, 0, sizeof(f));
    f[0][0][0] = 1;
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= n; j++) {
            for (int k = 0; k <= n; k++) {
                int bs = 1;
                for (int p = 0; k + i * p <= n && j + p <= n; p++) {
                    f[i][j + p][k + i * p] = (f[i][j + p][k + i * p] + f[i - 1][j][k] * bs % mod * inv[p] % mod) % mod;
                    bs = bs * inv[i] % mod;
                }
            }
        }
    }
    int ans = 0;
    int m = n - 2;
    for (int x = 1; x <= m; x++) {
        for (int y = 1; x * y <= m; y++) {
            for (int i = 1; i <= n; i++) {
                int bs = fac[m] * qpow(inv[y], x) % mod * C[i - 1][x - 1] % mod, sum = 0;
                for (int p = 0; p <= min(m - x * y, n - a[i] - x); p++) sum = (sum + C[n - x][p] * f[y - 1][p][m - x * y] % mod * fac[p] % mod) % mod;
                ans = (ans + bs * sum % mod) % mod;
            }
        }
    }
    cout << ans << '\n';
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    fac[0] = 1;
    for (int i = 1; i <= N; i++) fac[i] = fac[i - 1] * i % mod;
    inv[N] = qpow(fac[N], mod - 2);
    for (int i = N; i; i--) inv[i - 1] = inv[i] * i % mod;
    C[0][0] = 1;
    for (int i = 1; i <= N; i++) {
        C[i][0] = 1;
        for (int j = 1; j <= i; j++) C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % mod;
    }
    cin >> T;
    while (T--) GOGOGO();
    return 0;
}

```

:::

欢迎找错，欢迎 hack。
