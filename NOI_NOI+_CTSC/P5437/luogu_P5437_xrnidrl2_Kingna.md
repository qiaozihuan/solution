## [P5437 【XR-2】约定](https://www.luogu.com.cn/problem/P5437)

### 题目大意

一张 $n$ 个点的图。一开始，这是一张完全图，其中点的编号从 $1$ 到 $n$，连接点 $i,j$ 的边的权值为 $(i+j)^k$。图中的一些边被随机地删掉了。最终，图变成了一棵 $n$ 个点的树，这棵树边权和的期望值对 $998244353$ 取模的结果是多少。

### 题目思路

可以知道，每条边因为随机留下，那么一条边留下的概率为 $\dfrac{2(n-1)}{n\times (n-1)}=\dfrac{2}{n}$。那么答案显然为 $\dfrac{2}{n}\times \sum\limits_{i=1}^n \sum\limits_{j=i+1}^n (i+j)^k$​。

有一个很妙的想法是差分。定义 $a_n=\sum\limits_{i=1}^n \sum\limits_{j=i+1}^n (i+j)^k$，那么可以得到 $a_n-a_{n-1}=\sum\limits_{i=n+1}^{2n-1} i^k$。处理出 $f(x)=\sum\limits_{i=1}^{x} i^k$，则 $a_n-a_{n-1}=f(2n-1)-f(n)$。如果 $f(x)$ 可以快速求出，那么则可以递推求出 $a_n$，那么可以直接 $O(n)$ 求解答案，但显然是过不了的。

考虑直接对 $a_n$ 进行插值！显而易见 $a_n$ 是 $k+2$ 次多项式。那么我们只要求出 $a_{1}$ 到 $a_{k+3}$，而不需要求解到 $n$ 就可以进行差值了。插值复杂度必须做到 $O(k)$，那么根据 CF622F 的思路直接预处理前缀积和后缀积，再加一个线性求逆即可。

只剩一个问题：如何快速在 $O(k)$ 时间内求解 $f(x)$ 当 $x\leq 2(k+3)-1$。只需要在 $O(1)$ 时间求解 $i^k$！因为 $i^k$​ 是完全积性函数，直接线性筛预处理即可！

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
 
#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
//#define int long long
 
const int N = 4e6 + 5, M = 2e7 + 15, mod = 998244353;
 
int n, k, lim, prime[N], cnt;
long long res;
int s[M], f[M];
 
 
#define LL long long
int qpow(long long a, int k, int p) {
    if (a > mod) a -= mod;
//  cout << a << ' ' << k << ' ' << p << endl;
    long long res = 1;
    while (k) {
        if (k & 1) res = res * a % p;
        a = a * a % p;
        k >>= 1;
    }
    return res;
}
 
void init() {
    s[1] = 1;
    _for(i, 2, 2 * (k + 3) - 1) {
        if (!s[i]) {
            prime[++cnt] = i;
            s[i] = qpow(i, k, mod);
        }
        for (int j = 1; j <= cnt && i * prime[j] <= 2 * (k + 3) - 1; j++) {
            s[i * prime[j]] = (LL)1ll * s[i] * 1ll * s[prime[j]] % mod;
            if (i % prime[j] == 0) break; 
        }
    }
//  _for(i, 1, 2 * (k + 3) - 1) cout << s[i] << endl;
    _for(i, 2, 2 * (k + 3) - 1) s[i] = (s[i] + s[i - 1]) % mod;
    f[1] = 0; f[2] = qpow(3, k, mod);
    _for(i, 3, k + 3) f[i] = ((f[i - 1] + s[i * 2 - 1]) % mod - s[i] + mod) % mod;
//  _for(i, 1, k + 3) cout << f[i] << endl;
}
 
int fac[M], sfac[M], ffac[M], pfac[M], p[M];
int invfac[M];
 
void calc(int n) {
    fac[0] = pfac[0] = sfac[0] = 1;
    _for(i, 1, k + 3) sfac[i] = 1ll * sfac[i - 1] * 1ll * ((n - i + mod) % mod) % mod;
    ffac[k + 4] = 1;
    _pfor(i, k + 3, 1) ffac[i] = 1ll * ffac[i + 1] * 1ll * ((n - i + mod) % mod) % mod;
    _for(i, 1, k + 3) {
        fac[i] = 1ll * fac[i - 1] * 1ll * i % mod;
//      pfac[i] = pfac[i - 1] * (-i + mod) % mod;
    }
    invfac[k + 3] = qpow(fac[k + 3], mod - 2, mod);
    _pfor(i, k + 2, 0) invfac[i] = 1ll * invfac[i + 1] * 1ll * (i + 1) % mod;
    _for(i, 1, k + 3) {
        long long t1 = 1ll * sfac[i - 1] * 1ll * ffac[i + 1] % mod;
        long long t2 = 1ll * invfac[i - 1] * 1ll * invfac[k + 3 - i] % mod;
        if ((k + 3 - i) % 2 == 1) t2 = (-t2 + mod) % mod;
        p[i] = (LL)1ll * t1 * 1ll * t2 % mod;
    }
    res = 0;
    _for(i, 1, k + 3) {
        res = (res + 1ll * f[i] * 1ll * p[i] % mod) % mod;
    }
}
 
signed main() {
    cin >> n >> k;
    init();
    if (n <= k + 3) {
        cout << 1ll * f[n] * 2 % mod * qpow(n, mod - 2, mod) % mod  << endl;
        return 0;
    }
    calc(n);
    cout << 1ll * res * 2 % mod * qpow(n, mod - 2, mod) % mod << endl;
}

```
