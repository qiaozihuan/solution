题意：所有括号序列配对的左右括号权值乘积之和。

容易想到枚举每对 $l,r$，计算有多少种括号序列使得 $l,r$ 配对。

因为 $l,r$ 配对，所以子序列 $(l,r)$ 是一个括号序列，要求 $2\mid r-l-1$，即 $2\nmid r-l$，方案数为 $C_{\frac{r-l-1}2}$（$C$ 为卡特兰数，$C_n=\binom{2n}n-\binom{2n}{n-1}$）。

并且，$l,r$ 配对，所以整个序列抠掉 $[l,r]$ 也是一个括号序列，方案数为 $C_{n-\frac{r-l+1}2}$。

故为：

$$
\sum_{l<r,2\nmid r-l}a_la_rC_{\frac{r-l-1}2}C_{n-\frac{r-l+1}2}
$$

考虑到 $r-l$ 出现多次，所以枚举 $d=r-l$。

$$
\sum_{d=1,2\nmid d}^{2n}C_{\frac{d-1}2}C_{n-\frac{d+1}2}\sum_{r-l=d}a_la_r
$$

后面的求和是一个差卷积形式。卷积即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2200005;
// const int V = ;
const int mod = 998244353;
typedef unsigned us;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ld;
typedef pair <int, int> pii;
typedef vector <int> vi;
typedef vector <pii> vpi;
typedef vector <ll> vl;
template <class T> using pq = priority_queue <T>;
template <class T> using pqg = priority_queue <T, vector <T>, greater <T> >;

#define rep(i, a, b) for (int i = (a); i <= (b); ++i)
#define repr(i, a, b) for (int i = (a); i < (b); ++i)
#define per(i, a, b) for (int i = (a); i >= (b); --i)
#define perr(i, a, b) for (int i = (a); i > (b); --i)

#define fi first
#define se second
#define lb lower_bound
#define ub upper_bound
#define pb push_back

template <class T1, class T2> inline void ckmn(T1 &a, T2 b) { (a > b) && (a = b, 0); }
template <class T1, class T2> inline void ckmx(T1 &a, T2 b) { (a < b) && (a = b, 0); }

namespace IO {
    // char buf[1 << 23], *p1 = buf, *p2 = buf;
    // #define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
    template <class T> void rd(T &a, unsigned c = 0) {
        while (c = getchar(), c < 48 || c > 57);
        for (a = 0; c >= 48 && c <= 57; c = getchar()) a = (a << 3) + (a << 1) + (c ^ 48);
    }
    template <class T> void wrt(T x) { if (x > 9) wrt(x / 10); putchar(x % 10 ^ 48); }
} using IO::rd; using IO::wrt;

int n, a[N], b[N], tot, rev[N];
int fac[N], inv[N];

int qpw(int a, int b) {
    int R = 1;
    for (; b; b >>= 1) {
        if (b & 1) R = 1ll * R * a % mod;
        a = 1ll * a * a % mod;
    }
    return R;
}
void ntt(int *a, int inv) {
    repr(i, 0, tot) if (i < rev[i]) swap(a[i], a[rev[i]]);
    for (int mid = 1; mid < tot; mid <<= 1) {
        int G = qpw(3, (mod - 1) / (mid << 1));
        for (int i = 0; i < tot; i += mid << 1) {
            int g = 1;
            for (int j = 0; j < mid; j++, g = 1ll * g * G % mod) {
                int x = a[i + j], y = 1ll * a[i + j + mid] * g % mod;
                a[i + j] = (x + y) % mod, a[i + j + mid] = (x - y + mod) % mod;
            }
        }
    }
    if (inv) {
        reverse(a + 1, a + tot);
        int k = qpw(tot, mod - 2);
        repr(i, 0, tot) a[i] = 1ll * a[i] * k % mod;
    }
}
int C(int n, int m) { return 1ll * fac[n] * inv[m] % mod * inv[n - m] % mod; }
int cat(int n) { return (C(2 * n, n) - C(2 * n, n - 1) + mod) % mod; }
void solve() {
    rd(n), n <<= 1;
    rep(i, 1, n) rd(a[i]), b[n - i] = a[i];
    for (tot = 1; tot <= (n << 1); tot <<= 1);
    repr(i, 0, tot) rev[i] = rev[i >> 1] >> 1 | ((i & 1) ? tot >> 1 : 0);
    ntt(a, 0), ntt(b, 0);
    repr(i, 0, tot) a[i] = 1ll * a[i] * b[i] % mod;
    ntt(a, 1);
    rep(i, fac[0] = 1, 2e6) fac[i] = 1ll * fac[i - 1] * i % mod;
    inv[2000000] = qpw(fac[2000000], mod - 2);
    per(i, 2e6 - 1, 0) inv[i] = inv[i + 1] * (i + 1ll) % mod;
    int ans = 0;
    repr(i, 1, n) {
        if (i & 1) {
            ans = (ans + 1ll * cat(i - 1 >> 1) * cat(n - i - 1 >> 1) % mod * a[i + n]) % mod;
        }
    }
    wrt(ans);
}
int main() {
    int T = 1;
    if (0) rd(T);
    while (T--) solve();
}
```
