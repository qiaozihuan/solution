令 $n \gets n-2$，则答案为：

$$
[x^ny^n]\frac{{\color{red}{b\sum_{i=0}^{n}t_{i+2}x^i}}+{\color{green}{a\sum_{i=0}^{n}l_{i+2}y^i}}+{\color{blue}{\frac{c}{(1-x)(1-y)}}}}{1-ax-by}
$$

其中红色部分为：

$$
\begin{aligned}
&[x^ny^n]{\color{red}{\frac{b\sum_{i=0}^{n}t_{i+2}x^i}{1-ax-by}}}
\\
&=\sum_{i=0}^{n}t_{i+2}[x^{n-i}y^n]\frac{b}{1-ax-by}
\\
&=\sum_{i=0}^{n}t_{i+2}a^{n-i}b^{n+1}\binom{2n-i}{n}
\end{aligned}
$$

绿色部分为：

$$
\begin{aligned}
&[x^ny^n]{\color{green}{\frac{a\sum_{i=0}^{n}l_{i+2}y^i}{1-ax-by}}}
\\
&=\sum_{i=0}^{n}l_{i+2}[x^ny^{n-i}]\frac{a}{1-ax-by}
\\
&=\sum_{i=0}^{n}l_{i+2}a^{n+1}b^{n-i}\binom{2n-i}{n}
\end{aligned}
$$

蓝色部分为：

$$
[x^ny^n]{\color{blue}{\frac{c}{(1-x)(1-y)(1-ax-by)}}}
$$

当 $a+b\ne1$ 时，我们有：

$$
\begin{aligned}
&[x^ny^n]\frac{c}{(1-x)(1-y)(1-ax-by)}
\\
&=\frac{c}{a+b-1}[x^ny^n]\left(\frac{b}{(1-x)(1-ax-by)}+\frac{a}{(1-y)(1-ax-by)}-\frac{1}{(1-x)(1-y)}\right)
\\
&=\frac{c}{a+b-1}\left(\sum_{i=0}^{n}[x^{n-i}y^n]\frac{b}{1-ax-by}+\sum_{i=0}^{n}[x^ny^{n-i}]\frac{a}{1-ax-by}-1\right)
\\
&=\frac{c}{a+b-1}\left(\sum_{i=0}^{n}a^{n-i}b^{n+1}\binom{2n-i}{n}+\sum_{i=0}^{n}a^{n+1}b^{n-i}\binom{2n-i}{n}-1\right)
\end{aligned}
$$

当 $a+b=1$ 时，我们有：

$$
\begin{aligned}
&[x^ny^n]\frac{c}{(1-x)(1-y)(1-ax-by)}
\\
&=c[x^ny^n]\left(\frac{b}{(1-x)(1-ax-by)^2}+\frac{a}{(1-y)(1-ax-by)^2}\right)
\\
&=c\left(\sum_{i=0}^{n}[x^{n-i}y^{n}]\frac{b}{(1-ax-by)^2}+\sum_{i=0}^{n}[x^ny^{n-i}]\frac{a}{(1-ax-by)^2}\right)
\\
&=c\left(\sum_{i=0}^{n}(2n-i+1)a^{n-i}b^{n+1}\binom{2n-i}{n}+\sum_{i=0}^{n}(2n-i+1)a^{n+1}b^{n-i}\binom{2n-i}{n}\right)
\end{aligned}
$$

综上所述，答案为：

$$
\sum_{i=0}^{n}t_{i+2}a^{n-i}b^{n+1}\binom{2n-i}{n}+\sum_{i=0}^{n}l_{i+2}a^{n+1}b^{n-i}\binom{2n-i}{n}
\\
+[a+b=1]c\!\!\left(\sum_{i=0}^{n}(2n-i+1)a^{n-i}b^{n+1}\binom{2n-i}{n}+\sum_{i=0}^{n}(2n-i+1)a^{n+1}b^{n-i}\binom{2n-i}{n}\right)
\\
+[a+b\ne1]\frac{c}{a+b-1}\left(\sum_{i=0}^{n}a^{n-i}b^{n+1}\binom{2n-i}{n}+\sum_{i=0}^{n}a^{n+1}b^{n-i}\binom{2n-i}{n}-1\right)
$$

时间复杂度为 $\mathcal{O}(n)$。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int _ = 2e5 + 10;
const int __ = 4e5 + 10;
const int mod = 1e6 + 3;
inline int qpow(int a, int b) {
    int s = 1;
    while (b) {
        if (b & 1) {
            s = (long long) s * a % mod;
        }
        a = (long long) a * a % mod;
        (b >>= 1);
    }
    return s;
}
int n, a, b, c, ans, tmp, l[_], t[_], f[__], g[__];
inline void init(int n) {
    f[0] = 1;
    for (int i = 1; i <= n; i++) {
        f[i] = (long long) f[i-1] * i % mod;
    }
    g[n] = qpow(f[n], mod - 2);
    for (int i = n - 1; i >= 0; i--) {
        g[i] = (long long) g[i+1] * (i + 1) % mod;
    }
}
inline int binom(int n, int m) {
    return (long long) f[n] * g[m] % mod * g[n-m] % mod;
}
int main() {
    init(400000);
    cin >> n >> a >> b >> c;
    for (int i = 1; i <= n; i++) {
        cin >> l[i];
    }
    for (int i = 1; i <= n; i++) {
        cin >> t[i];
    }
    n -= 2;
    tmp = qpow(b, n + 1);
    for (int i = n; i >= 0; i--) {
        ans = (ans + (long long) t[i+2] * tmp % mod * binom(2 * n - i, n)) % mod;
        if (i) {
            tmp = (long long) tmp * a % mod;
        }
    }
    tmp = qpow(a, n + 1);
    for (int i = n; i >= 0; i--) {
        ans = (ans + (long long) l[i+2] * tmp % mod * binom(2 * n - i, n)) % mod;
        if (i) {
            tmp = (long long) tmp * b % mod;
        }
    }
    if ((a + b) % mod == 1) {
        tmp = (long long) c * qpow(b, n + 1) % mod;
        for (int i = n; i >= 0; i--) {
            ans = (ans + (long long) (2 * n - i + 1) * tmp % mod * binom(2 * n - i, n)) % mod;
            if (i) {
                tmp = (long long) tmp * a % mod;
            }
        }
        tmp = (long long) c * qpow(a, n + 1) % mod;
        for (int i = n; i >= 0; i--) {
            ans = (ans + (long long) (2 * n - i + 1) * tmp % mod * binom(2 * n - i, n)) % mod;
            if (i) {
                tmp = (long long) tmp * b % mod;
            }
        }
    } else {
        tmp = (long long) c * qpow(((a + b - 1) % mod + mod) % mod, mod - 2) % mod * qpow(b, n + 1) % mod;
        for (int i = n; i >= 0; i--) {
            ans = (ans + (long long) tmp * binom(2 * n - i, n)) % mod;
            if (i) {
                tmp = (long long) tmp * a % mod;
            }
        }
        tmp = (long long) c * qpow(((a + b - 1) % mod + mod) % mod, mod - 2) % mod * qpow(a, n + 1) % mod;
        for (int i = n; i >= 0; i--) {
            ans = (ans + (long long) tmp * binom(2 * n - i, n)) % mod;
            if (i) {
                tmp = (long long) tmp * b % mod;
            }
        }
        ans = (ans + mod - (long long) c * qpow(((a + b - 1) % mod + mod) % mod, mod - 2) % mod) % mod;
    }
    cout << ans << endl;
    return 0;
}
```
