## 算法介绍
我们递归来去求平方根。

如果 $n$（多项式的次数）等于 $1$，那么因为题目保证 $a_0=1$，所以不用处理，就是 $1$。

否则我们先求出来 $B^2 \equiv A\pmod {x^{\lceil\frac{n}{2}\rceil}}$，然后我们设 $(B+Cx^n)^2 \equiv A\pmod{x^n}$，展开得到 $B^2+2BCx^n+C^2x^{2n} \equiv A\pmod{x^n}$，化简得到 $B^2+2BCx^n \equiv A\pmod{x^n}$，所以 $C \equiv \frac{A-B^2}{2Bx^n}$，所以 $B+Cx^n \equiv B+\frac{A-B^2}{2B} \equiv \frac{1}{2}(B+\frac{A}{B}) \pmod{x^n}$。

升级版再加一个 $x^2=a\pmod{998244353}$ 就行了。

代码：
```
#include<bits/stdc++.h>
using namespace std;
using ll = long long;

const int MOD = 998244353, G = 3;
const int MAXN = 1 << 19;

int rev[MAXN];
int a[MAXN], b[MAXN];
int c[MAXN], d[MAXN], e[MAXN], f[MAXN], t[MAXN];

ll qpow(ll a, ll e){
    ll r = 1;
    while(e){
        if(e & 1) r = r * a % MOD;
        a = a * a % MOD;
        e >>= 1;
    }
    return r;
}

void memset_(int *a, int x, int y){
    for(int i = x;i <= y;i++) a[i] = 0;
}

void ntt(int *a, int n, int invert){
    int lg = 0;
    while((1 << lg) < n) lg++;
    for(int i = 0;i < n;i++){
        rev[i] = 0;
        for(int j = 0;j < lg;j++){
            if(i & (1 << j)) rev[i] |= 1 << (lg - 1 - j);
        }
        if(i < rev[i]) swap(a[i], a[rev[i]]);
    }

    for(int len = 2;len <= n;len <<= 1){
        ll wlen = qpow(invert ? qpow(G, MOD - 2) : G, (MOD - 1) / len);
        for(int i = 0;i < n;i += len){
            ll w = 1;
            for(int j = 0;j < (len >> 1);j++){
                int u = a[i + j];
                int v = (ll)w * a[i + j + (len >> 1)] % MOD;
                int x = u + v; if(x >= MOD) x -= MOD;
                int y = u - v; if(y < 0) y += MOD;
                a[i + j] = x;
                a[i + j + (len >> 1)] = y;
                w = w * wlen % MOD;
            }
        }
    }

    if(invert){
        ll inv_n = qpow(n, MOD - 2);
        for(int i = 0;i < n;i++) a[i] = (ll)a[i] * inv_n % MOD;
    }
}

int mod_inv(int n){
    return (int)qpow(n, MOD - 2);
}

// 多项式求逆：b = a^{-1} mod x^n （要求 a[0] != 0）
void inv(int n, int *a, int *b){
    if(n == 1){
        b[0] = mod_inv(a[0]);
        return;
    }
    int m = (n + 1) / 2;
    inv(m, a, b);

    int len = 1;
    while(len < n * 2) len <<= 1;

    for(int i = 0;i < n;i++) t[i] = a[i];
    memset_(t, n, len - 1);
    memset_(b, m, len - 1);

    ntt(t, len, 0);
    ntt(b, len, 0);

    for(int i = 0;i < len;i++){
        ll x = 1ll * t[i] * b[i] % MOD;
        x = (2 - x + MOD) % MOD;
        b[i] = (ll)b[i] * x % MOD;
    }
    ntt(b, len, 1);
    memset_(b, n, len - 1);
}

void mul_trunc(int *p, int *q, int m, int *out){
    int len = 1;
    while(len < m * 2) len <<= 1;

    for(int i = 0;i < m;i++) e[i] = p[i];
    for(int i = 0;i < m;i++) f[i] = q[i];
    memset_(e, m, len - 1);
    memset_(f, m, len - 1);

    ntt(e, len, 0);
    ntt(f, len, 0);
    for(int i = 0;i < len;i++) e[i] = (ll)e[i] * f[i] % MOD;
    ntt(e, len, 1);

    for(int i = 0;i < m;i++) out[i] = e[i];
}

void poly_sqrt(int n, int *a, int *b){
    const int inv2 = (MOD + 1) / 2;
    b[0] = 1;
    memset_(b, 1, n - 1);
    int m = 1;
    while(m < n){
        int k = min(m << 1, n);
        // c = inv(b) mod x^k
        for(int i = 0;i < k;i++) d[i] = b[i];
        inv(k, d, c);
        // e = a * c  (mod x^k)
        for(int i = 0;i < k;i++) d[i] = a[i];
        mul_trunc(d, c, k, e);
        // b = (b + e)/2
        for(int i = 0;i < k;i++){
            b[i] = (ll)(b[i] + e[i]) * inv2 % MOD;
        }
        memset_(b, k, n - 1);
        m = k;
    }
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n;
    cin >> n;
    for(int i = 0;i < n;i++){
        ll x;
        cin >> x;
        a[i] = (x % MOD + MOD) % MOD;
    }
    poly_sqrt(n, a, b);
    for(int i = 0;i < n;i++){
        cout << b[i] << (i + 1 == n ? "" : " ");
    }
    return 0;
}
```
