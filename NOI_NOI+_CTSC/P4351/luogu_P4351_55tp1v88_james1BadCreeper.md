
有点意思的计数题。

发现递推式实际上是算带权的走到当前点的方案数。

首先考虑 $a,b$ 的贡献，以 $(1,i)$ 为例，它相当于是 $(2,i)\rightarrow (n,n)$，因此贡献为 $\dbinom{n-2+n-i}{n-2}\times a^{n-i}\times b^{n-1}\times val(1,i)$。

然后再考虑 $c$ 的贡献。再 $(i,j)$ 处加入一个 $c$，会加上 $\dbinom{2n-i-j}{n-i}a^{n-j}b^{n-i}c$ 的贡献。

直接做是 $O(n^2)$ 的，不难想到考虑一条一条对角线去枚举，式子长这样：

$$
\sum_{k=0}^{n-2}\left(\sum_{i=0}^{k}\binom k i a^{k-i}b^i\right)+\\
\sum_{k=n-1}^{2n-4}\left(\sum_{i=k-n+2}^{n-2}\binom k i a^{k-i}b^i \right)
$$

前面的一坨可以使用二项式定理来化简，后面那一坨可以使用增量法计算：

$$
\begin{aligned}
f(k)&=\sum_{i=k-n+2}^{n-2}\binom k i a^{k-i}b^i\\
&=\sum_{i=k-n+2}^{n-2}\binom{k-1} i a^{k-i}b^i+\sum_{i=k-n+2}^{n-2}\binom{k-1}{i-1} a^{k-i}b^i\\
&=af_{k-1}-\binom{k-1}{k-n+1}b^{k-n+1}a^{n-1}+bf_{k-1}-\binom{k-1}{n-2}b^{n-1}a^{k-n+1}
\end{aligned}
$$

```cpp
#include <bits/stdc++.h>
using namespace std; 
const int P = 1000003; 
const int N = 400000; 

inline int poww(int a, int b) {
    int r = 1;
    for (; b; b >>= 1, a = 1ll * a * a % P) if (b & 1) r = 1ll * r * a % P;  
    return r; 
}

int n, a, b, c, pa[400005], pb[400005]; 
int l[200005], t[200005]; 
int fac[400005], ifac[400005]; 
int f[400005]; 

inline int C(int n, int m) {
    if (n < 0 || m < 0 || n < m) return 0; 
    return 1ll * fac[n] * ifac[m] * ifac[n - m] % P; 
}

int calf(int k) {
    int res = 0; 
    for (int i = k - n + 2; i <= n - 2; ++i)
        res = (res + 1ll * C(k, i) * pa[k - i] * pb[i]) % P; 
    return res; 
}

int main(void) {
    ios::sync_with_stdio(0); 
    cin >> n >> a >> b >> c; 

    for (int i = fac[0] = pa[0] = pb[0] = 1; i <= N; ++i) fac[i] = 1ll * fac[i - 1] * i % P, pa[i] = 1ll * pa[i - 1] * a % P, pb[i] = 1ll * pb[i - 1] * b % P; 
    ifac[N] = poww(fac[N], P - 2); 
    for (int i = N - 1; i >= 0; --i) ifac[i] = 1ll * ifac[i + 1] * (i + 1) % P; 

    int ans = 0; 
    for (int i = 1, x; i <= n; ++i) {
        cin >> x; 
        if (i == 1) continue; 
        ans = (ans + 1ll * C(n - 2 + n - i, n - 2) * pa[n - 1] * pb[n - i] % P * x) % P; 
    }
    for (int i = 1, x; i <= n; ++i) {
        cin >> x; 
        if (i == 1) continue; 
        ans = (ans + 1ll * C(n - 2 + n - i, n - 2) * pa[n - i] * pb[n - 1] % P * x) % P; 
    }
    for (int k = 0, B = 1; k <= n - 2; ++k) {
        ans = (ans + 1ll * c * B) % P; 
        B = 1ll * B * (a + b) % P; 
    }
    for (int k = n - 1; k <= n * 2 - 4; ++k) {
        if (k == n - 1) f[k] = calf(k); 
        else {
            f[k] = (1ll * a * f[k - 1] - 1ll * C(k - 1, k - n + 1) * pb[k - n + 1] * pa[n - 1] + 1ll * b * f[k - 1] - 1ll * C(k - 1, n - 2) * pb[n - 1] * pa[k - n + 1]) % P; 
        }
        ans = (ans + 1ll * c * f[k]) % P; 
    }
    cout << (ans + P) % P << "\n"; 
    return 0; 
}
```
