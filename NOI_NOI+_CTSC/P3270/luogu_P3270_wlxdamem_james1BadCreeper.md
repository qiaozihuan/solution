
首先在 $n-1$ 名同学中钦定 $k$ 名同学被 B 神碾压。

需要钦定同学分数的具体情况，此时对于每一科可以分开考虑。

考虑 $G(u,a,b)$ 代表有 $u$ 种可选分数，$a$ 人比 B 神高，$b$ 人不比 B 神高，则：

$$
G(u,a,b)=\sum_{i=0}^u i^a (u-i)^b
$$

直接做会爆炸，考虑枚举有 $t$ 种得分，答案为 $d(t)$，根据容斥原理得：

$$
d(t)=\binom{u}{t}\left(G(t,a,b)-\sum_{i=1}^{t-1}d(i)\times \binom{t}{i}\right)
$$

然后需要分配这些分数给每一个人，这里考虑分配给不被 B 神碾压的比较方便，在 $n-1-k$ 个同学中，让 $r_i-1$ 个人第 $i$ 科分数比 B 君高，方案数为 $\dbinom{n-k-1}{r_i-1}$。但是不对！我们需要保证这些人都不能被 B 君碾压！设 $f_i$ 代表不超过 $i$ 个人被碾压的方案数，那么：

$$
f_i=\prod_{j=1}^{m} \binom{n-i-1}{r_j-1}
$$

容斥原理，得到答案：

$$
\sum_{i=0}^{n-k-1}(-1)^{n-k-1-i} f_i\binom{n-k-1}i
$$

将三个东西全部乘起来即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int P = 1000000007; 
const int N = 100; 

inline int poww(int a, int b) {
    int r = 1; 
    for (; b; b >>= 1, a = 1ll * a * a % P) if (b & 1) r = 1ll * r * a % P; 
    return r; 
}
inline void add(int &x, int t) { x += t; x -= x >= P ? P : 0; }
inline void del(int &x, int t) { x -= t; x += x < 0 ? P : 0; }

int n, m, k, u[105], r[105]; 
int fac[105], ifac[105], pw[105][105]; 
inline int C(int n, int m) { 
    if (n < m || n < 0 || m < 0) return 0; 
    return 1ll * fac[n] * ifac[m] % P * ifac[n - m] % P; 
}

inline int F(int i) {
    int res = 1; 
    for (int j = 1; j <= m; ++j) res = 1ll * res * C(i, r[j] - 1) % P; 
    return res; 
}
inline int calc1(void) {
    int ans = 0, t = n - k - 1; 
    for (int i = 0; i <= t; ++i) {
        int tmp = 1ll * F(i) * C(t, i) % P; 
        if (t - i & 1) add(ans, P - tmp); 
        else add(ans, tmp); 
    }
    return ans; 
}
inline int G(int u, int a, int b) { // a 比 B 神高，b 比 B 神低
    int res = 0; 
    for (int i = 0; i < u; ++i) add(res, 1ll * pw[i][a] * pw[u - i][b] % P); 
    return res; 
}
int d[105]; 
inline int g(int u, int a, int b) {
    int ans = 0, comb = 1; 
    // C(u, t) = u! / t! / (u-t)!
    for (int i = 1; i <= n; ++i) {
        d[i] = G(i, a, b); 
        for (int j = 1; j < i; ++j) del(d[i], 1ll * d[j] * C(i, j) % P); 
        comb = 1ll * comb * (u - i + 1) % P * poww(i, P - 2) % P; 
        add(ans, 1ll * comb * d[i] % P); 
    }
    return ans; 
}
inline int calc2(void) {
    int ans = 1; 
    for (int i = 1; i <= m; ++i) ans = 1ll * ans * g(u[i], r[i] - 1, n - r[i]) % P; 
    return ans; 
}

int main(void) {
    for (int i = fac[0] = 1; i <= N; ++i) fac[i] = 1ll * fac[i - 1] * i % P; 
    ifac[N] = poww(fac[N], P - 2); 
    for (int i = N - 1; i >= 0; --i) ifac[i] = 1ll * ifac[i + 1] * (i + 1) % P; 
    for (int i = 0; i <= N; ++i) for (int j = pw[i][0] = 1; j <= N; ++j) pw[i][j] = 1ll * pw[i][j - 1] * i % P;

    scanf("%d%d%d", &n, &m, &k); 
    for (int i = 1; i <= m; ++i) scanf("%d", u + i); 
    for (int i = 1; i <= m; ++i) scanf("%d", r + i); 
    return !printf("%d\n", 1ll * C(n - 1, k) * calc1() % P * calc2() % P); 
}
```
