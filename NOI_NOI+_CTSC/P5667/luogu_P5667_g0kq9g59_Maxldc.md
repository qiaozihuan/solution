考虑拉格朗日插值求解即：

$$
\begin{align*}
    L(m+x)=&\sum_{i=0}^{n-1}a_i\frac{\prod_{j\ne i}(m+x-j)}{\prod_{j\ne i}(i-j)}\\
    =&\sum_{i=0}^{n-1}a_i\frac{\prod_j (m+x-j)}{(m+x-i)i!(n-i-1)!(-1)^{n-i-1}}\\
    =&\prod_{j=0}^{n-1}(m+x-j)\sum_{i=0}^{n-1}\frac{a_i}{(m+x-i)i!(n-i-1)!(-1)^{n-i-1}}
\end{align*}
$$

设 $f_i=\displaystyle\frac{(-1)^{n-i-1}a_i}{i!(n-i-1)!}$，$g_i=\displaystyle\frac{1}{m-n+i+1}$，那么式子就变成了：

$$
\begin{align*}
    (f\times g)_x=&\sum_{i=0}^{x}f_ig_{x-i}\\
    (f\times g)_{x}=&\sum_{i=0}^{x}\frac{(-1)^{n-i-1}a_i}{i!(n-i-1)!(m-n+x-i+1)}\\
    (f\times g)_{n+x-1}=&\sum_{i=0}^{n-1}\frac{(-1)^{n-i-1}a_i}{i!(n-i-1)!(m+x-i)}
\end{align*}
$$

所以 $L(x+m)=(f\times g)_{n+x-1}\displaystyle\prod_{j=0}^{n-1}(m+x-j)$，做完。（代码里面有题目里没有的情况，感兴趣的朋友可以看看，即 $m\le n$ 和 $m+n\ge 9982244353$）

```cpp
#include <cstdio>
#include <algorithm>
using namespace std;
typedef long long ll;
const int N = 2e6 + 5;
const int Q = 998244353;
const int P = 3;
ll qpow (ll a, ll b) {
    ll res = 1;
    for ( ; b; a = a * a % Q, b >>= 1)
        if (b & 1) res = res * a % Q;
    return res;
}
namespace Poly {
    int n, rev[N];
    ll f[N], g[N], w[N];
    void init (int l) {
        n = 1 << (__lg(l) + 1), w[0] = 1;
        for (int i = 0; i < n; i++) {
            rev[i] = rev[i >> 1] >> 1 | ((i & 1) ? (n >> 1) : 0);
            f[i] = g[i] = 0;
        }
    }
    void ntt (ll *a, int m1, ll *b, int m2, ll *c, int m3) {
        init(m1 + m2 - 1);
        for (int i = 0; i < m1; i++) f[i] = a[i];
        for (int i = 0; i < m2; i++) g[i] = b[i];
        for (int i = 0; i < m3; i++) c[i] = 0;
        for (int i = 0; i < n; i++)
            if (rev[i] < i) {
                swap(f[i], f[rev[i]]);
                swap(g[i], g[rev[i]]);
            }
        for (int k = 2, d = 1, lg = 1; k <= n; k <<= 1, d <<= 1, ++lg) {
            ll wn = qpow(P, (Q - 1) >> lg);
            for (int i = 1; i < d; i++) w[i] = w[i - 1] * wn % Q;
            for (int l = 0; l < n; l += k) {
                for (int i = l; i < l + d; i++) {
                    ll a = f[i], b = f[i + d] * w[i - l] % Q;
                    f[i] = a + b, f[i] -= f[i] >= Q ? Q : 0;
                    f[i + d] = a - b + Q, f[i + d] -= f[i + d] >= Q ? Q : 0;
                    a = g[i], b = g[i + d] * w[i - l] % Q;
                    g[i] = a + b, g[i] -= g[i] >= Q ? Q : 0;
                    g[i + d] = a - b + Q, g[i + d] -= g[i + d] >= Q ? Q : 0;
                }
            }
        }
        for (int i = 0; i < n; i++) {
            f[i] = f[i] * g[i] % Q;
            if (rev[i] < i) swap(f[i], f[rev[i]]);
        }
        for (int k = 2, d = 1, lg = 1; k <= n; k <<= 1, d <<= 1, ++lg) {
            ll wn = qpow(P, Q - 1 - ((Q - 1) >> lg));
            for (int i = 1; i < d; i++) w[i] = w[i - 1] * wn % Q;
            for (int l = 0; l < n; l += k) {
                for (int i = l; i < l + d; i++) {
                    ll a = f[i], b = f[i + d] * w[i - l] % Q;
                    f[i] = a + b, f[i] -= f[i] >= Q ? Q : 0;
                    f[i + d] = a - b + Q, f[i + d] -= f[i + d] >= Q ? Q : 0;
                }
            }
        }
        ll invN = qpow(n, Q - 2);
        for (int i = 0; i < min(n, m3); i++) c[i] = f[i] * invN % Q; 
    }
}
int n, m, a[N];
ll fac[N], ifac[N];
ll p[N], q[N];
int main () {
    scanf("%d%d", &n, &m);
    for (int i = 0; i < n; i++) scanf("%d", &a[i]);
    int k = n + n - 1;
    fac[0] = 1;
    for (int i = 1; i < k; i++) fac[i] = fac[i - 1] * i % Q;
    ifac[k - 1] = qpow(fac[k - 1], Q - 2);
    for (int i = k - 1; i >= 1; i--) ifac[i - 1] = ifac[i] * i % Q;
    for (int i = 0; i < n; i++) {
        p[i] = a[i] * ifac[i] % Q * ifac[n - i - 1] % Q;
        if ((n - i - 1) & 1) p[i] = p[i] * (Q - 1) % Q;
    }
    for (int i = 0; i < k; i++)
        q[i] = qpow((m - n + i + 1) % Q, Q - 2);
    Poly::ntt(p, k, q, k, p, k);
    ll res = 1;
    ll x = max(0, n - m);
    for (int i = 0; i < n; i++) res = res * ((m + x - i) % Q) % Q;
    for (int i = 0; i < n; i++) {
        if (i < x || (m + i) % Q < n) printf("%d%c", a[(m + i) % Q], " \n"[i == n - 1]);
        else {
            printf("%lld%c", p[n + i - 1] * res % Q, " \n"[i == n - 1]);
            res = res * q[i] % Q;
            res = res * ((m + i + 1) % Q) % Q;
        }
    }
    return 0;
}
```
