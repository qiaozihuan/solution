前置知识：FFT，NTT，多项式求逆，多项式求对数，多项式求指数函数。

如果 $f_0=1$，直接求对数、系数乘 $k$、求指数即可，乘之后仍然对 $P$ 取模，因为与欧拉定理无关。

对于一般情况，把 $F$ 拆成 $x^st(F')$ 的形式使得 $f'_0=1$，此时有 $F^k=x^{sk}t^kF'^k$。

首先需要判断 $sk$ 与 $n$ 大小，如果 $sk$ 大于 $n$，则全为 $0$，否则将 $F'^k$ 的系数向后移动 $sk$。

并且求 $t^k$ 时，根据欧拉定理，指数对 $P-1$ 取模。

时间复杂度 $O(n\log n+\log k)$，需要 $33$ 次长度为 $2n$ 的 NTT。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;

const int N = 1 << 19 | 5, P = 998244353, G = 3;

int n, l;
char s[N];
LL a[N], inv[N];

inline void Read()
{
    scanf("%s", s);
    for(; s[l]; l ++ ) s[l] ^= 48;
}
inline LL Mod(LL P)
{
    LL res = 0;
    for(int i = 0; i < l; i ++ ) res = (res * 10 + s[i]) % P;
    return res;
}
inline LL Cmp(LL k)
{
    LL res = 0;
    for(int i = 0; i < l; i ++ )
    {
        res = res * 10 + s[i];
        if(res > k) return -1;
    }
    return res;
}

inline LL ksm(LL a, LL n)
{
    LL res = 1;
    while(n)
    {
        if(n & 1) res = res * a % P;
        a = a * a % P;
        n >>= 1;
    }
    return res;
}
inline void NTT(LL a[], int n, int ty)
{
    for(int i = 0, j = 0; i < n; i ++ )
    {
        if(i < j) a[i] ^= a[j] ^= a[i] ^= a[j];
        for(int k = (n >> 1); (j ^= k) < k; k >>= 1) ;
    }
    static LL w[N];
    w[0] = 1;
    for(int i = 1; i < n; i <<= 1)
    {
        LL wi = ksm(G, P - 1 + ty * (P - 1) / (i << 1));
        for(int j = i - 2; j >= 0; j -= 2)
        {
            w[j] = w[j >> 1];
            w[j | 1] = w[j] * wi % P;
        }
        for(int j = 0; j < n; j += (i << 1))
        {
            for(int k = j; k < j + i; k ++ )
            {
                LL t0 = a[k], t1 = a[k + i] * w[k - j] % P;
                (a[k] = t0 + t1) >= P && (a[k] -= P), (a[k + i] = t0 - t1 + P) >= P && (a[k + i] -= P);
            }
        }
    }
    if(ty == -1)
    {
        LL inv = ksm(n, P - 2);
        for(int i = 0; i < n; i ++ ) a[i] = a[i] * inv % P;
    }
}

inline void Inv(LL f[], LL g[], int m)
{
    static LL a[N], b[N];
    int k = 1;
    g[0] = ksm(f[0], P - 2), g[1] = 0;
    while(k < m)
    {
        k <<= 1;
        for(int i = 0; i < k; i ++ ) a[i] = f[i], b[i] = g[i];
        for(int i = k; i < k << 1; i ++ ) a[i] = b[i] = g[i] = 0;
        NTT(a, k << 1, 1), NTT(b, k << 1, 1);
        for(int i = 0; i < k << 1; i ++ ) g[i] = (2 - b[i] * a[i] % P + P) * b[i] % P;
        NTT(g, k << 1, -1);
        for(int i = k; i < k << 1; i ++ ) g[i] = 0;
    }
}
inline void Ln(LL f[], LL g[], int m)
{
    static LL a[N];
    Inv(f, a, m);
    for(int i = 0; i < m; i ++ ) g[i] = f[i + 1] * (i + 1) % P;
    int k = 1;
    while(k < (m << 1)) k <<= 1;
    NTT(g, k, 1), NTT(a, k, 1);
    for(int i = 0; i < k; i ++ ) g[i] = g[i] * a[i] % P;
    NTT(g, k, -1);
    for(int i = m - 1; i > 0; i -- ) g[i] = g[i - 1] * inv[i] % P;
    g[0] = 0;
}
inline void Exp(LL f[], LL g[], int m)
{
    static LL a[N];
    g[0] = 1;
    int k = 1;
    while(k < m)
    {
        k <<= 1;
        Ln(g, a, k);
        for(int i = 0; i < k; i ++ )(a[i] = f[i] - a[i] + P) >= P && (a[i] -= P);
        a[0] ++ ;
        for(int i = k; i < k << 1; i ++ ) a[i] = 0;
        NTT(a, k << 1, 1), NTT(g, k << 1, 1);
        for(int i = 0; i < k << 1; i ++ ) g[i] = g[i] * a[i] % P;
        NTT(g, k << 1, -1);
        for(int i = k; i < k << 1; i ++ ) g[i] = 0;
        // for(int i = 0; i < k; i ++ ) printf("%lld ", g[i]);
        // puts("");
    }
}
inline void Power1(LL f[], int m)
{
    static LL a[N];
    while(m != (m & -m)) m ++ ;
    Ln(f, a, m);
    LL t = Mod(P);
    for(int i = 0; i < m; i ++ ) a[i] = a[i] * t % P;
    for(int i = 0; i < m; i ++ ) f[i] = 0;
    Exp(a, f, m);
}
inline void Power(LL f[], int m)
{
    int s = 0;
    while(!f[s]) s ++ ;
    LL t = f[s], invt = ksm(t, P - 2);
    for(int i = s; i < m; i ++ ) f[i] = f[i] * invt % P;
    Power1(f + s, m - s);
    t = ksm(t, Mod(P - 1));
    for(int i = s; i < m; i ++ ) f[i] = f[i] * t % P;
    if(s)
    {
        LL d = Cmp(m / s);
        if(d == -1)
        {
            for(int i = 0; i < m; i ++ ) f[i] = 0;
        }
        else
        {
            d = (d - 1) * s;
            for(int i = m - 1; i >= d; i -- ) f[i] = f[i - d];
            for(int i = 0; i < d; i ++ ) f[i] = 0;
        }
    }
}

int main()
{
    scanf("%d", &n), Read();
    for(int i = 0; i < n; i ++ ) scanf("%lld", &a[i]);
    inv[1] = 1;
    for(int i = 2; i < n; i ++ ) inv[i] = inv[P % i] * (P - P / i) % P;
    Power(a, n);
    for(int i = 0; i < n; i ++ ) printf("%lld ", a[i]);
    puts("");
    return 0;
}
```
