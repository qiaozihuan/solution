有点点恶心。

先把答案为 $0$ 判掉，当且仅当 $k > \min(n, m)$ 或者 $k \not \equiv m \pmod{2}$。

接下来我们考虑怎么计算一个 $a$ 由多少种生成方式而来，显然为 $\frac{m!}{\prod a_i!}$。所以我们对于 $a_i$ 构造生成函数 $f_0(x) = 1+\frac{x^2}{2!}+\frac{x^4}{4!}+\ldots=\cosh x, f_1(x)=x+\frac{x^3}{3!}+\frac{x^5}{5!}+\ldots=\sinh x$，答案就是：

$$
\begin{aligned}
\binom{n}{k}m![x^m][f_0(x)^{n-k}f_1(x)^k] &= \binom{n}{k}\frac{m!}{2^n}[x^m][(e^x+e^{-x})^{n-k}(e^x-e^{-x})^k] \\
&= \binom{n}{k}\frac{m!}{2^n}[x^m]\left[\left(\sum_{i = 0} ^ {n - k} \binom{n - k}{i}e^{x(n-k-i)}e^{-xi}\right)\left(\sum_{i = 0} ^ {k} \binom{k}{i}(-1)^ie^{x(k-i)}e^{-xi}\right)\right] \\
&= \binom{n}{k}\frac{m!}{2^n}[x^m]\left[\sum_{i = 0} ^ {n - k} \sum_{j = 0} ^ k \binom{n - k}{i}\binom{k}{j}(-1)^je^{x(n-2i-2j)}\right] \\
&= \binom{n}{k} \cdot \frac{1}{2^n}\left[\sum_{i = 0} ^ {n - k} \sum_{j = 0} ^ k \binom{n - k}{i}\binom{k}{j}(-1)^j(n-2i-2j)^m\right]
\end{aligned}
$$

令 $s = i + j, f_s = \sum_{j = 0}^s (-1)^j\binom{n-k}{s-j}\binom{k}{j}$，则答案为：

$$
\binom{n}{k} \cdot \frac{1}{2^n}\sum_{s = 0} ^ n f_s(n-2s)^m
$$

然后我们发现 $f_s$ 有一个很好的组合意义，因此可以转换为：

$$
f_s = \sum_{S \subseteq [n], |S| = s} (-1)^{|S \cap [k]|}
$$

将上述指数简记为 $j$，当 $s \gets s + 1$：

$$
\begin{aligned}
(s + 1)f_{s + 1} &= \sum_{S \subseteq [n], |S| = s} (-1)^j[(n-k)-(s-j)-(k-j)] \\
&= \sum_{S \subseteq [n], |S| = s} (-1)^j(n-s+2j-2k)
\end{aligned}
$$

当 $s \gets s - 1$：

$$
\begin{aligned}
(n - s + 1)f_{s - 1} &= \sum_{S \subseteq [n], |S| = s} (-1)^j[(s-j)-j] \\
&= \sum_{S \subseteq [n], |S| = s} (-1)^j(s-2j)
\end{aligned}
$$

上述两式相加可得 $(s+1)f_{s+1}=(n-2k)f_s-(n-s+1)f_{s-1}$，线性递推即可。

有一个小细节，$(n - 2s)^m$ 需要线性筛预处理。

时间复杂度约为 $O(n +\log p)$。

```cpp
/*
 * author: LostKeyToReach
 * created time: 2026-08-21 15:06:33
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
constexpr int N = 3e7 + 5, mod = 998244353;
int n, m, k, fac[N], ifac[N], cnt[N], p[N / 10], tot, pw[N];
int fpow(int x, int y) {
    int ans = 1; x %= mod;
    if (x < 0) x += mod;
    for (; y > 0; y >>= 1, x = 1ll * x * x % mod)
        if (y & 1) ans = 1ll * ans * x % mod;
    return ans;
}
int C(int n, int m) {
    return 1ll * fac[n] * ifac[m] % mod * ifac[n - m] % mod; 
}
int get(int x) {
    if (x >= 0) return pw[x];
    if (m & 1) return (mod - pw[-x]) % mod;
    return pw[-x];
}
int32_t main() {
    std::cin >> n >> m >> k;
    if (k > n || k > m || m % 2 != k % 2)
        std::cout << "0\n";
    else {
        pw[1] = 1;
        for (int i = 2; i <= n; ++i) {
            if (pw[i] == 0) p[++tot] = i, pw[i] = fpow(i, m);
            for (int j = 1; j <= tot && i * p[j] <= n; ++j) {
                pw[i * p[j]] = 1ll * pw[i] * pw[p[j]] % mod;
                if (i % p[j] == 0) break;
            }
        }
        fac[0] = 1;
        for (int i = 1; i <= n; ++i)
            fac[i] = 1ll * fac[i - 1] * i % mod;
        ifac[n] = fpow(fac[n], mod - 2);
        for (int i = n - 1; i >= 0; --i)
            ifac[i] = 1ll * ifac[i + 1] * (i + 1) % mod;
        int ans = 0;
        cnt[0] = 1, cnt[1] = (n - 2 * k % mod + mod) % mod;
        for (int s = 1; s < n; ++s)
            cnt[s + 1] = 1ll * (1ll * cnt[1] * cnt[s] % mod - 1ll * (n - s + 1) * cnt[s - 1] % mod + mod) % mod * fac[s] % mod * ifac[s + 1] % mod;
        for (int s = 0; s <= n; ++s)
            ans = (ans + 1ll * cnt[s] * get(n - 2 * s) % mod) % mod;
        std::cout << 1ll * ans * C(n, k) % mod * fpow(fpow(2, mod - 2), n) % mod << "\n";
    }
}
```
