首先注意到选的数是 $l$ 的因数，$10^8$ 内约数个数最大值为 $768$，可以选的数不多。

注意到 $10^8$ 内不同质数个数为 $8$。我们将条件转换成对于每个质数 $p$，存在一个数 $x$ 使得 $v_p(x)=v_p(g)$，也存在一个数 $y$ 使得 $v_p(y)=v_p(l)$。

也就是说我们有 $16$ 个限制，每个限制要求我们在一些数中选择至少 $1$ 个。

设第 $i$ 个限制要求我们在 $A_i$ 中选择至少一个，$f_S$ 表示对于限制集合 $S$，在 $\cup_{t\in S}t$ 中选一些数满足 $S$ 所有限制的方案数。考虑容斥：
$$
\begin{aligned}
f_S&=\sum_{T\subseteq S}(-1)^T2^{|\cup_{t\in S} t|-|\cup_{t\in T}t|}
\\&=2^{|\cup_{t\in S} t|}\sum_{T\subseteq S}(-1)^T2^{-|\cup_{t\in T}t|}
\end{aligned}
$$
$\cup_{t\in T}t$ 可以状压 + bitset 求出，$f_S$ 可一次高维前缀和求出。

对于询问，我们考虑 $x$ 已经满足了哪些限制，然后对剩下的限制算一算即可。

复杂度 $O(\sqrt{l}+\frac{4^{\omega(l)}d(l)}{\omega}+\omega(l)4^{\omega(l)})$。

```cpp
#include <bits/stdc++.h>
using namespace std;

// const int N = ;
// const int V = ;
const int mod = 1e9 + 7;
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
#define prtyl __builtin_parityll
#define all(x) x.begin(), x.end()
#define All(x, n) x + 1, x + n + 1
#define rall(x) x.rbegin(), x.rend()
#define GSM accumulate
#define PSM partial_sum
#define DIF adjacent_difference
#define ilv inline void
#define ili inline int

namespace IO {
    // char buf[1 << 23], *p1 = buf, *p2 = buf;
    // #define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
    template <class T> void rd(T &a, unsigned c = 0) {
        while (c = getchar(), c < 48 || c > 57);
        for (a = 0; c >= 48 && c <= 57; c = getchar()) a = (a << 3) + (a << 1) + (c ^ 48);
    }
    template <class T> void wrt(T x) { if (x > 9) wrt(x / 10); putchar(x % 10 ^ 48); }
} using IO::rd; using IO::wrt;

int n, g, l, q, x;
vpi fc, fcc, cf;
map <int, vpi> mp;
bitset <768> c[1 << 16];
int f[1 << 16];
int ct;
// vi ddd;

int qpw(int a, int b) {
    int R = 1;
    for (; b; b >>= 1) {
        if (b & 1) R = 1ll * R * a % mod;
        a = 1ll * a * a % mod;
    }
    return R;
}
void dfs(int f, int d) {
    if (f == fc.size()) {
        if (d % g == 0 && d <= n) {
            // ddd.pb(d);
            mp[d] = cf;
            repr(i, 0, fc.size()) {
                if (fcc[i].se == cf[i].se) c[1 << 2 * i][ct] = 1;
                if (fc[i].se == cf[i].se) c[1 << 2 * i + 1][ct] = 1;
            }
            ct++;
        }
        return;
    }
    rep(i, 0, fc[f].se) {
        cf[f].se = i;
        dfs(f + 1, d);
        d *= fc[f].fi;
    }
}
void fwt(int *a, int n) {
    repr(j, 0, n) repr(i, 0, 1 << n) if (i >> j & 1) f[i] = (f[i] + f[i ^ (1 << j)]) % mod;
}
void solve() {
    rd(n), rd(g), rd(l), rd(q);
    int tmp = l, tmp2 = g;
    for (int i = 2; i * i <= tmp; i++) {
        if (tmp % i == 0) {
            // cout << i << endl;
            fc.pb({i, 0}), fcc.pb({i, 0}), cf.pb({i, 0});
            // puts("k");
            while (tmp % i == 0) fc.back().se++, tmp /= i;
            // puts("a");
            while (tmp2 % i == 0) fcc.back().se++, tmp2 /= i;
            // puts("b");
        }
    }
    if (tmp != 1) {
        fc.pb({tmp, 1}), cf.pb({tmp, 1});
        fcc.pb({tmp, tmp == tmp2});
    }
    // for (auto [x, y] : fc) cout << x << " " << y << endl;
    // for (auto [x, y] : fcc) cout << x << " " << y << endl;
    dfs(0, 1);
    int m = 2 * fc.size();
    repr(i, 0, 1 << m) {
        if (i != (i & -i)) {
            c[i] = c[i & -i] | c[i ^ (i & -i)];
        }
        // cout << i << endl;
        // repr(j, 0, ct) if (c[i][j]) cout << " " << ddd[j]; cout << endl;
        int k = qpw(2, mod - 1 - c[i].count());
        if (prty(i)) k = (mod - k) % mod;
        f[i] = k;
    }
    fwt(f, m);
    repr(i, 0, 1 << m) f[i] = 1ll * f[i] * qpw(2, c[i].count()) % mod;
    while (q--) {
        rd(x);
        if (x % g || l % x || x > n) { puts("0"); continue; }
        int sta = 0;
        repr(i, 0, fc.size()) {
            if (fcc[i].se != mp[x][i].se) sta |= 1 << 2 * i;
            if (fc[i].se != mp[x][i].se) sta |= 1 << 2 * i + 1;
        }
        wrt(1ll * f[sta] * qpw(2, ct - c[sta].count() - 1) % mod), putchar(10);
    }
}
int main() {
    int T = 1;
    if (0) rd(T);
    while (T--) solve();
}
```
