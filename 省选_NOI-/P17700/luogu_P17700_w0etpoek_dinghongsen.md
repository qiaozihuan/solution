### [题目传送门](https://www.luogu.com.cn/problem/P17700)

### 解题思路

考虑将当前 $c \times r$ 的棋盘扩大为 $(c+1) \times r$ 或 $(c+1) \times (r-1)$，可得：

$$
f(n,m)=f(n-1,m)+f(n,m-1)\quad (n,m\ge 3)
$$

注意当 $n=1$ 或 $m=1$ 时值为 $2$。为统一递推，将 $f(1,m)$、$f(n,1)$ 视为 $4$，于是对所有 $n,m\ge 2$：

$$
f(n,m)=f(n-1,m)+f(n,m-1)
$$

即杨辉三角，因此

$$
f(n,m)=4\binom{n+m-2}{n-1}
$$

注意，当 $n=m=1$ 时 $f(n,m)=1$；

当 $n=1$ 或 $m=1$ 时 $f(n,m)=2$。

:::success[Code]
```cpp
# include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 10;
const int MOD = 1e9 + 7;
long long fac[N], inv[N];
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
    fac[1] = fac[0] = 1;
    for (int i = 2; i < N; i++) {
        fac[i] = fac[i - 1] * i % MOD;
    }
    inv[N - 1] = qpow(fac[N - 1], MOD - 2);
    for (int i = N - 2; i >= 0; i--) {
        inv[i] = inv[i + 1] * (i + 1) % MOD;
    }
}
long long C(int n, int m) {
    return fac[n] * inv[n - m] % MOD * inv[m] % MOD;
}
int main() {
    init();
    int T;
    scanf("%d", &T);
    while (T--) {
        int n, m;
        scanf("%d%d", &n, &m);
        if (n + m == 2) {
            puts("1");
        } else if (n == 1 || m == 1) {
            puts("2");
        } else {
            printf("%lld\n", 4 * C(n + m - 2, n - 1) % MOD);
        }
    }
    return 0;
}
```
:::
