> 讲题人：这道题的解法用到了 Min_25 筛……
>  
> 台下选手：Min_25 筛是什么？
> 
> 讲题人：本来以为很多人都会 Min_25 筛的，这让我感到十分意外。
>
> 台下选手：【数据删除】

这是一篇 Min_25 筛题解。本文里默认 $x \in \N^+$。不会的可以看[这里](https://www.luogu.me/paste/a3rklzpf)。

先考虑什么情况下 $f(u, v) = 1$。

**推论一** 所有 $\displaystyle \le \left\lfloor\frac{n}{2}\right\rfloor$ 的数都在同一连通块内。

**证明** 考虑构造，对于每个满足条件的 $x$ 构造 $x \to 2x \to 2$ 的路径，这样所有的 $x$ 都能走到 $2$，故成立。

**推论二** 所有处于 $\displaystyle\left(\left\lfloor\frac{n}{2}\right\rfloor, n\right]$ 的质数都是孤立点。

**证明** 此时满足条件的 $x$ 只有 $1$ 和 $x$ 两个因数，均不满足条件，且 $2x$ 必然 $> n$，所以找不到其他满足条件的点与它相连，故成立。

**推论三** 图上只有一个连通块，且点集为 $\displaystyle\left\{x \mid 2 \le x \le \left\lfloor\frac{n}{2}\right\rfloor\text{ or } x \notin \mathbb{P} \right\}$。

**证明** 点集里的条件 $1$ 即为推论一。对于条件 $2$，我们需要考虑的是 $\displaystyle> \left\lfloor\frac{n}{2}\right\rfloor$ 的合数 $x$。由于 $x$ 的最小因子必然 $\displaystyle \le \left\lfloor\frac{n}{2}\right\rfloor$，所以可以对 $x$ 和它的最小因子连边，由传递性得它们是联通的，故成立。

由推论三去掉 $f(u, v)$ 的限制，先设 $S = \displaystyle\left\{x \mid 2 \le x \le \left\lfloor\frac{n}{2}\right\rfloor\text{ or } x \notin \mathbb{P} \right\}, T = \left\{x \mid x \in \left(\left\lfloor\frac{n}{2}\right\rfloor, n\right] \text{ and } x \in \mathbb{P} \right\}, F = \left\{x \mid 2 \le x \le n \right\}$，那么我们要求的就是：

$$
\sum_{u, v \in S, u < v} uv = \frac12\left[\left(\sum_{x \in S} x\right) ^ 2 - \sum_{x \in S} x^2\right].
$$

其中：

$$
\begin{aligned}
\sum_{x \in S} x &= \sum_{x \in F \setminus T} x = \sum_{x \in F} x - \sum_{x \in T} x \\
&= \frac{(n + 2)(n - 1)}{2} - \sum_{x \in \left(\lfloor\frac n2 \rfloor, n\right], x \in \mathbb{P}} x \\
&= \frac{(n + 2)(n - 1)}{2} - \left(A(n) -  A\left(\left\lfloor\frac{n}{2}\right\rfloor\right)\right).
\end{aligned}
$$

$$
\begin{aligned}
\sum_{x \in S} x^2 &= \sum_{x \in F \setminus T} x^2 
= \sum_{x \in F} x^2 - \sum_{x \in T} x^2 \\
&= \frac{n(n + 1)(2n + 1)}{6} - 1 - \sum_{x \in \left(\lfloor\frac n2 \rfloor, n\right], x \in \mathbb{P}} x^2 \\
&= \frac{n(n + 1)(2n + 1)}{6} - 1 - \left(B(n) -  B\left(\left\lfloor\frac{n}{2}\right\rfloor\right)\right).
\end{aligned}
$$

上面的 $\displaystyle A(n) = \sum_{1 \le x \le n, x \in \mathbb{P}} x, B(n) = \sum_{1 \le x \le n, x \in \mathbb{P}} x^2$。

$A(n)$ 和 $B(n)$ 都可以 Min_25 筛求一下，因为我们求的都是质数下标的点值，那就只需要处理 Min_25  筛中的辅助 $g$ 函数就行了。

时间复杂度 $\displaystyle O\left(\frac{n^{\frac{3}{4}}}{\log n}\right)$。

```cpp
#include <bits/stdc++.h>
#define int long long
constexpr int N = 7e5 + 5, mod = 998244353;

int n, sn, cnt = 0, siz = 0;
int g1[N], g2[N], id1[N], id2[N];
int p[N], v[N], inv2 = (mod + 1) / 2, inv3 = (mod + 1) / 3;

inline int get(int x) { 
    return x <= sn ? id1[x] : id2[n / x]; 
}

inline int f1(int x) {
    return x % mod;
}

inline int f2(int x) {
    return (x % mod) * (x % mod) % mod; 
}

inline int s1(int x) { 
    x %= mod;
    return x * (x + 1) % mod * inv2 % mod; 
}

inline int s2(int x) { 
    x %= mod;
    return x * (x + 1) % mod * (x * 2 + 1) % mod * inv2 % mod * inv3 % mod;
}

int32_t main() {
    std::cin >> n, sn = sqrt(n);

    for (int i = 2; i <= sn; ++i) {
        if (!v[i]) p[++siz] = i;
        for (int j = 1; j <= siz; ++j) {
            if (i * p[j] > sn) break;
            v[i * p[j]] = 1;
            if (i % p[j] == 0) break;
        }
    } 

    for (int l = 1, r; l <= n; l = r + 1) {
        r = n / (n / l), v[++cnt] = n / l;
        if (n / l <= sn) id1[n / l] = cnt;
        else id2[n / (n / l)] = cnt;
        g1[cnt] = (s1(n / l) - 1 + mod) % mod;
        g2[cnt] = (s2(n / l) - 1 + mod) % mod;
    }

    for (int i = 1; i <= siz; ++i) {
        for (int j = 1; j <= cnt; ++j) {
            if (p[i] * p[i] > v[j]) break;
            g1[j] = (g1[j] - f1(p[i]) * g1[get(v[j] / p[i])] % mod + mod) % mod;
            g1[j] = (g1[j] + f1(p[i]) * g1[get(p[i - 1])] % mod) % mod;

            g2[j] = (g2[j] - f2(p[i]) * g2[get(v[j] / p[i])] % mod + mod) % mod;
            g2[j] = (g2[j] + f2(p[i]) * g2[get(p[i - 1])] % mod) % mod;
        }
    }

    // std::cout << s1(n) << " " << s2(n) << "\n";

    int ans = (s1(n) - 1 + mod) % mod;
    ans = (ans - (g1[get(n)] - g1[get(n / 2)]) + mod) % mod;
    ans = ans * ans % mod;
    ans = (ans - (s2(n) - 1 + mod) % mod) % mod;
    ans = (ans + (g2[get(n)] - g2[get(n / 2)] + mod) % mod) % mod;
    ans = ans * inv2 % mod;

    std::cout << (ans + mod) % mod << "\n";

    return 0;
}
```
