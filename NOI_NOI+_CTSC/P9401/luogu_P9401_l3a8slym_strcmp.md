提供一个纯不动脑子的做法。

先特判掉全部选 $b_i$ 的情况，特判完后答案 $\le 5 \times 10^5$。

考虑枚举 $\text{gcd} = k$。

然后找出 $a$ 中所有 $k$ 的倍数，根据调和级数的结论枚举所有 $k$，那么 $a$ 中 $k$ 的倍数的个数至多是 $\Theta(n \ln n)$ 级别的。它们之间的那些东西显然只能选 $b$。

于是你用 ST 表在 $b$ 上跑一个区间 GCD 即可。

时间复杂度 $\Theta(n \ln n \log V)$。

好了如果你直接写肯定收获一个 TLE 42pts。

两个关键常数优化：

1. 把 gcd 的实现改为基于位运算的快速 gcd。

2. 对于相同的 $a_i$，可以将它们合并为一个，然后令新的 $b$ 为这坨 $a_i$ 的 gcd。

为啥能合并？考虑你要么不取这坨 $a_i$，要么全取这坨 $a_i$。因为如果取了一部分 $a_i$，那这坨的 gcd 上界就定死了是 $a_i$，要么一定是 $a_i$ 的因数。而我们全取就取到这个上界了。因此要么全取要么不取。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define per(i, a, b) for (int i = a; i >= b; i--)
#define pb push_back
#define mp make_pair
using namespace std;
typedef long long int ll;
using ull = unsigned long long int;
using pii = pair<int, int>;
using pil = pair<int, ll>;
using pq = priority_queue<int>;
using ld = double;
constexpr int maxn = 1e6 + 10, mod = 1e9 + 7; 
int n, a[maxn], lg[maxn], vis[maxn]; ll b[maxn], s[21][maxn];
inline ll gcd(ll a, ll b) {
	if (!a || !b) return a | b;
    ll az = __builtin_ctzll(a);
    ll bz = __builtin_ctzll(b);
    ll z = min(az, bz);
    b >>= bz;
    while (a) {
        a >>= az;
        ll diff = a - b;
        az = __builtin_ctzll(diff);
        b = min(a, b), a = abs(diff);
    }
    return b << z;
}
inline ll rmq(int l, int r) {
    int g = lg[r - l + 1];
    return gcd(s[g][l], s[g][r - (1 << g) + 1]);
}
int t[maxn], c[maxn], p = 0;
inline int solve(int k) {
    int lst = 0; c[++p] = n + 1;
    rep(i, 1, p) {
        int x = c[i];
        if (lst + 1 <= x - 1) {
            ll w = rmq(lst + 1, x - 1);
            if (w % k) return 0; 
        }
        lst = x;
    }
    return 1;
}
pil d[maxn];
int main() {
    scanf("%d", &n); lg[0] = -1; int mx = 0;
    rep(i, 1, n) scanf("%d%lld", &d[i].X, &d[i].Y);
    sort(d + 1, d + n + 1); int N = 0; ll now = 0;
    rep(i, 1, n) {
    	if (d[i].X != d[i - 1].X) now = d[i].Y, a[++N] = d[i].X, b[N] = d[i].Y;
    	else b[N] = gcd(b[N], d[i].Y);
    }
    n = N;
    rep(i, 1, n) mx = max(mx, a[i]), t[a[i]] = i, lg[i] = lg[i >> 1] + 1;
    rep(i, 1, n) s[0][i] = b[i]; int ans = 0;
    rep(i, 1, lg[n]) rep(j, 1, n - (1 << i - 1)) s[i][j] = gcd(s[i - 1][j], s[i - 1][j + (1 << i - 1)]);
    ll MX = rmq(1, n);
    if (MX > mx) printf("%lld\n", MX), exit(0);
    rep(i, 2, mx) {
        for (int j = i; j <= mx; j += i) if (t[j]) if (!vis[t[j]]) c[++p] = t[j], vis[t[j]] = 1;
        rep(j, 1, p) vis[c[j]] = 0;
        if (p) {
            sort(c + 1, c + p + 1);
            if (solve(i)) ans = i; p = 0;
        }
    }
    printf("%lld\n", max((ll)ans, MX));
    return 0;
}
```
