将 $u$ 转化为坐标 $(n,m),n\ge m$。

先考虑没有三角的限制的情况，从 $(0,0)$ 到 $(i,j)$ 的方案数为 $dp_{i,j}$，则有 $dp_{0,0}=1,dp_{i,j}=dp_{i-1,j}+dp_{i,j-1}+dp_{i-1,j-1}$。

直接做是平方的，我们记

$$P_n=\sum_{i=0}^{\infty}dp_{n,i}x^i$$

则有：$P_0=\frac{1}{1-x},P_i=\frac{1}{1-x}(P_{i-1}+xP_{i-1})$，即

$$P_n=\frac{(1+x)^n}{(1-x)^{n+1}}$$

故

$$
dp_{n,m}=[x^m]\frac{(1+x)^n}{(1-x)^{n+1}}
\\
=\sum_{i=0}^{m}([x^i]\frac{1}{(1-x)^{n+1}})([x^{m-i}](1+x)^n)
\\
=\sum_{i=0}^{m}\binom{n+i}{i}\binom{n}{m-i}
$$

但是我们有三角的限制。类似于卡特兰数，对于不合法的方案，我们将第一条离开三角形的边以后的边翻折，到达点 $(m-1,n+1)$。

于是答案为 $dp_{n,m}-dp_{m-1,n+1}=dp_{n,m}-dp_{n+1,m-1}$。

时间复杂度为 $\mathcal{O}(\sum\sqrt{u})$。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod = 998244353;
inline int qpow(int a, int b) {
    int s = 1;
    while (b) {
        if (b & 1) s = (long long) s * a % mod;
        a = (long long) a * a % mod;
        (b >>= 1);
    }
    return s;
}
const int _ = 2e6 + 10;
int f[_], g[_];
inline void init(int n) {
    f[0] = 1;
    for (int i = 1; i <= n; i++) {
        f[i] = (long long) f[i-1] * i % mod;
    }
    g[n] = qpow(f[n], mod - 2);
    for (int i = n-1; i >= 0; i--) {
        g[i] = (long long) g[i+1] * (i+1) % mod;
    }
}
inline int binom(int n, int m) {
    return (long long) f[n] * g[m] % mod * g[n-m] % mod;
}
inline int F(int n, int m) {
    int ans = 0;
    for (int i = 0; i <= m; i++) {
        ans = (ans + (long long) binom(n + i, i) * binom(n, m - i)) % mod;
    }
    return ans;
}
int main() {
    init(2000000);
    int T;
    cin >> T;
    while (T--) {
        long long N;
        cin >> N;
        int L = 0, R = 1000000;
        while (L < R) {
            int M = ((L + R) >> 1);
            if ((long long) M * (M + 1) < (N << 1LL)) {
                L = M + 1;
            } else {
                R = M;
            }
        }
        int n = L;
        int m = N - (((long long) L * (L - 1)) >> 1LL);
        n--;
        m--;
        int ans = F(n, m);
        if (m) ans = (ans + mod - F(n+1, m-1)) % mod;
        cout << ans << endl;
    }
    return 0;
}
```
