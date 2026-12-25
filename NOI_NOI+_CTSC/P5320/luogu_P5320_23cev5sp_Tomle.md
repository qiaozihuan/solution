太神秘了，给我做死了。

令 $f_{2/3}(n)$ 为 $2\times n$ 或 $3\times n$ 的方案数，首先将 $ans_2,ans_3$ 转换为 $\sum_{i=0}^n\binom{f_{2/3}(i)}k$  之形式。

注意到 $\binom xk$ 是一个 $k$ 次多项式，求出其系数，记为 $\sum_{i=0}^kA_ix^i$。

首先不难看出 $f_2$ 是斐波那契数列，接下来推导 $f_3$，注意到 $2\nmid n$ 时 $f_3(n)=0$。

![](https://cdn.luogu.com.cn/upload/image_hosting/kegelsyg.png)

我们把网格末尾的形状设为状态，注意到 $6,7$ 两种状态不存在。记 $F_{n,k}$ 为长度为 $n$ 状态为 $k$ 的方案数。容易发现只需要记录 $F_{n,1},F_{n,2}$。易得 $F_{n,1}=F_{n-2,1}+2F_{n-1,2},F_{n,2}=F_{n-1,1}+F_{n-2,2}$。

记 $F_1,F_2$ 分别为 $F_{n,1},F_{n,2}$ 的多项式，有 $F_1=1+x^2F_1+2xF_2,F_2=xF_1+x^2F_2$，易得 $F_1=\frac{1-x^2}{1-4x^2+x^4}$。

类似于斐波那契的通项公式，设 $F_1=\frac a{1-cx^2}+\frac b{1-dx^2}=\frac{(a+b)-(ad+bc)x^2}{1-(c+d)x^2+cdx^4}$。

于是有：
$$
\begin{cases}
a+b=1\\
ad+bc=1\\
c+d=4\\
cd=1
\end{cases}
$$
解得：
$$
\begin{cases}
a=\frac{\sqrt3+3}6\\
b=\frac{3-\sqrt3}6\\
c=\sqrt3+2\\
d=-\sqrt3+2
\end{cases}
$$

$$
F_1=\frac{\sqrt3+3}6\sum_{n\ge0}[(\sqrt3+2)x^2]^n+\frac{3-\sqrt3}6\sum_{n\ge0}[(-\sqrt3+2)x^2]^n
$$

$$
f_3(n)=\begin{cases}
0 & 2\nmid n\\
\frac{\sqrt3+3}6\times(\sqrt3+2)^{\frac n2}+\frac{3-\sqrt3}6\times(-\sqrt3+2)^{\frac n2} & 2\mid n
\end{cases}
$$

接下来推导 $ans_2$。

记 $\phi=\frac{1+\sqrt5}2,\psi=\frac{1-\sqrt5}2$，则 $f_{2,n}=\frac{\phi^n-\psi^n}{\sqrt5}$。
$$
\begin{aligned}
ans_2&=\sum_{i=0}^n\binom{f_{2,n}}k
\\&=\sum_{j=0}^kA_j\sum_{i=0}^nf_{2,n}^j
\\&=\sum_{j=0}^k\frac{A_j}{(\sqrt5)^j}\sum_{i=0}^n(\phi^i-\psi^i)^j
\\&=\sum_{j=0}^k\frac{A_j}{(\sqrt5)^j}\sum_{p=0}^j\binom jp\sum_{i=0}^n\phi^{ip}(-\psi^i)^{j-p}
\\&=\sum_{j=0}^k\frac{A_j}{(\sqrt5)^j}\sum_{p=0}^j\binom jp(-1)^{j-p}\sum_{i=0}^n\phi^{ip}\psi^{i(j-p)}
\\&=\sum_{j=0}^k\frac{A_j}{(\sqrt5)^j}\sum_{p=0}^j\binom jp(-1)^{j-p}\sum_{i=0}^n(\phi^p\psi^{j-p})^i
\end{aligned}
$$
后面一坨是等比数列，这部分可以 $O(k^2\log V)$ 求出。

对于 $ans_3$：

设 $g(n)=f_3(2n)=ac^n+bd^n$。
$$
\begin{aligned}
ans_3&=\sum_{i=0}^n[2\mid i]\binom{f_3(i)}k
\\&=\sum_{i=0}^{\lfloor\frac n2\rfloor}\binom{g(i)}k
\\&=\sum_{j=0}^kA_j\sum_{i=0}^{\lfloor\frac n2\rfloor}(ac^i+bd^i)^j
\\&=\sum_{j=0}^kA_j\sum_{p=0}^j\binom jp\sum_{i=0}^{\lfloor\frac n2\rfloor}(ac^i)^p(bd^i)^{j-p}
\\&=\sum_{j=0}^kA_j\sum_{p=0}^j\binom jpa^pb^{j-p}\sum_{i=0}^{\lfloor\frac n2\rfloor}(c^pd^{j-p})^i
\end{aligned}
$$
具体实现的时候，$\sqrt3,\sqrt5$ 都不存在，要扩域，即把数写成 $a+\sqrt3b$ 的形式。注意实际上 $f_2(n)=\operatorname{Fib}(n+1)$，所以 $m=2$ 时 $l\gets l+1,r\gets r+1$。

```cpp
#include <bits/stdc++.h>
using namespace std;

// const int N = ;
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

#define LB(k) ((k) & -(k))
#define ppc __builtin_popcount
#define ppcl __builtin_popcountll
#define clz __builtin_clz
#define clzl __builtin_clzll
#define ctz __builtin_ctz
#define ctzl __builtin_ctzll
#define ffs __builtin_ffs
#define ffsl __builtin_ffsll
#define prty __builtin_parity
#define prtyll __builtin_parityll

#define all(x) x.begin(), x.end()
#define All(x, n) x + 1, x + n + 1
#define rall(x) x.rbegin(), x.rend()

#define GSM accumulate
#define PSM partial_sum
#define DIF adjacent_difference

namespace IO {
    // char buf[1 << 23], *p1 = buf, *p2 = buf;
    // #define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
    template <class T> void rd(T &a, unsigned c = 0) {
        while (c = getchar(), c < 48 || c > 57);
        for (a = 0; c >= 48 && c <= 57; c = getchar()) a = (a << 3) + (a << 1) + (c ^ 48);
    }
    template <class T> void wrt(T x) { if (x > 9) wrt(x / 10); putchar(x % 10 ^ 48); }
} using IO::rd; using IO::wrt;

int qpw(ll a, ll b) {
    a = (a % mod + mod) % mod;
    int R = 1;
    for (; b; b >>= 1) {
        if (b & 1) R = R * a % mod;
        a = a * a % mod;
    }
    return R;
}

int I2;

struct Sq {
    int a, b;
    Sq() { a = b = 0; }
    template <class T> Sq(T x) { a = (x % mod + mod) % mod, b = 0; }
    template <class T1, class T2> Sq(T1 x, T2 y) {
        a = (x % mod + mod) % mod;
        b = (y % mod + mod) % mod;
    }
    Sq inv();
    Sq pow(ll b);
};
Sq operator+ (Sq a, Sq b) { return {(a.a + b.a) % mod, (a.b + b.b) % mod}; }
Sq operator- (Sq a, Sq b) { return {(a.a - b.a + mod) % mod, (a.b - b.b + mod) % mod}; }
Sq operator- (Sq a) { return {(mod - a.a) % mod, (mod - a.b) % mod}; }
Sq operator* (Sq a, Sq b) { return {(1ll * a.a * b.a + 1ll * I2 * a.b * b.b) % mod, (1ll * a.a * b.b + 1ll * a.b * b.a) % mod}; }
Sq operator/ (Sq a, Sq b) { return a * b.inv(); }
Sq Sq::inv() {
    int a = this -> a, b = this -> b;
    return {1ll * a * qpw(1ll * a * a - 1ll * b * b * I2, mod - 2), 1ll * b * qpw(1ll * b * b * I2 - 1ll * a * a, mod - 2)};
}
Sq Sq::pow(ll b) {
    Sq a = *this, R = 1;
    if (b < 0) a = a.inv(), b = - b;
    for (; b; b >>= 1) {
        if (b & 1) R = R * a;
        a = a * a;
    }
    return R;
}

int A[505], fac[505], fiv[505];

void init() {
    rep(i, fac[0] = 1, 503) fac[i] = 1ll * fac[i - 1] * i % mod;
    fiv[503] = qpw(fac[503], mod - 2);
    per(i, 502, 0) fiv[i] = fiv[i + 1] * (i + 1ll) % mod;
}
int C(int n, int m) {
    return 1ll * fac[n] * fiv[m] % mod * fiv[n - m] % mod;
}
int solve(ll n, int k, int m) {
    memset(A, 0, sizeof(A));
    // k = 4;
    A[0] = fiv[k];
    repr(i, 0, k) {
        per(j, k, 1) A[j] = (A[j - 1] - 1ll * i * A[j] % mod + mod) % mod;
        A[0] = (mod - 1ll * i * A[0] % mod + mod) % mod;
    }
    if (m == 2) {
        n++;
        I2 = 5;
        Sq phi = {499122177, 499122177}, psi = {499122177, 499122176};
        // rep(i, 0, 8) cout << ((phi.pow(i) - psi.pow(i)) / Sq{0, 1}).a << " ";cout << endl;
        Sq R = 0;
        rep(j, 0, k) {
            Sq RR = 0;
            rep(p, 0, j) {
                Sq k = C(j, p);
                if (j - p & 1) k = -k;
                Sq s = phi.pow(p) * psi.pow(j - p);
                if (s.a == 1 && s.b == 0) RR = RR + k * (n + 1);
                else RR = RR + k * ((s.pow(n + 1) - 1) / (s - 1));
            }
            R = R + RR * A[j] / Sq(0, 1).pow(j);
        }
        // cout << n << "      " << k << " " << R.a << endl;
        return R.a;
    } else {
        I2 = 3;
        Sq a = Sq(3, 1) / 6, b = Sq(3, -1) / 6, c = Sq(2, 1), d = Sq(2, -1);
        Sq R = 0;
        rep(j, 0, k) {
            Sq RR = 0;
            rep(p, 0, j) {
                Sq k = C(j, p) * a.pow(p) * b.pow(j - p);
                Sq s = c.pow(p) * d.pow(j - p);
                if (s.a == 1 && s.b == 0) RR = RR + k * (n / 2 + 1);
                else RR = RR + k * ((s.pow(n / 2 + 1) - 1) / (s - 1));
            }
            R = R + RR * A[j];
        }
        return R.a;
    }
}
int main() {
    init();
    int T = 1, m;
    if (1) rd(T); rd(m);
    while (T--) {
        ll l, r, k; rd(l), rd(r), rd(k);
        wrt(1ll * (solve(r, k, m) - solve(l - 1, k, m) + mod) * qpw(r - l + 1, mod - 2) % mod), putchar(10);
    }
}
```
