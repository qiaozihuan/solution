~~我上次看到这题还是在上次~~

$60$ 分做法：

过于经典的容斥，$f_i$ 表示从起点走到点 $i$ 路上不经过其他点的方案数，容易推出

$\displaystyle f_i = C_{x_i+y_i}^{x_i} - \sum_{j=1}^{i-1}f_j C_{x_i-x_j+y_i-y_j}^{x_i-x_j}$

可以获得 $P=10^6+3$ 的部分分。

正解：

通过~~百度搜索~~发现题面的大模数可以分解为 $3\times5\times6793\times10007$。

由于每个质数都很小，可以先通过 lucas 定理求出方案数取模后分别是多少，然后就可以列出四条形如 $ans \equiv b_i(\bmod\ p_i)$ 的式子，用 CRT 合并即可。

时间复杂度 $O(T^2\log n+p)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 205;
const int M = 2e5 + 5;
int n, mod;
ll f[N], g[4][N];
struct node
{
    int x, y;
    inline bool operator<(const node &t) const
    {
        return x == t.x ? y < t.y : x < t.x;
    }
} a[N];
struct comb
{
    int mod;
    ll fac[M], inv[M];
    inline ll qpow(ll x, ll y)
    {
        ll res = 1;
        while (y)
        {
            if (y & 1)
                res = res * x % mod;
            x = x * x % mod;
            y >>= 1;
        }
        return res;
    }
    inline void build(int n)
    {
        fac[0] = 1;
        for (int i = 1; i <= n; i++)
            fac[i] = fac[i - 1] * i % mod;
        inv[n] = qpow(fac[n], mod - 2);
        for (int i = n; i; i--)
            inv[i - 1] = inv[i] * i % mod;
    }
    inline ll C(int x, int y)
    {
        return fac[x] * inv[y] % mod * inv[x - y] % mod;
    }
    inline ll lucas(int x, int y)
    {
        if (x < mod && y < mod)
            return C(x, y);
        return lucas(x % mod, y % mod) * lucas(x / mod, y / mod) % mod;
    }
};
inline void solve1()
{
    comb C;
    C.mod = mod, C.build(2e5);
    for (int i = 1; i <= n; i++)
    {
        f[i] = C.C(a[i].x + a[i].y, a[i].x);
        for (int j = 1; j < i; j++)
            if (a[i].x >= a[j].x && a[i].y >= a[j].y)
                (f[i] += mod - f[j] * C.C(a[i].x - a[j].x + a[i].y - a[j].y, a[i].x - a[j].x) % mod) %= mod;
    }
}
inline void exgcd(ll a, ll b, ll &x, ll &y)
{
    if (!b)
    {
        x = 1, y = 0;
        return;
    }
    exgcd(b, a % b, x, y);
    ll k = x;
    x = y, y = k - a / b * y;
}
inline void solve2()
{
    comb C[4];
    int p[4] = {3, 5, 6793, 10007};
    for (int t = 0; t < 4; t++)
        C[t].mod = p[t], C[t].build(p[t] - 1);
    for (int t = 0; t < 4; t++)
        for (int i = 1; i <= n; i++)
        {
            g[t][i] = C[t].lucas(a[i].x + a[i].y, a[i].x);
            for (int j = 1; j < i; j++)
                if (a[i].x >= a[j].x && a[i].y >= a[j].y)
                    (g[t][i] += p[t] - g[t][j] * C[t].lucas(a[i].x - a[j].x + a[i].y - a[j].y, a[i].x - a[j].x) % p[t]) %= p[t];
        }
    for (int i = 1; i <= n; i++)
        for (int t = 0; t < 4; t++)
        {
            ll x, y, cur = mod / p[t];
            exgcd(cur, p[t], x, y);
            (f[i] += g[t][i] * cur % mod * x % mod + mod) %= mod;
        }
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> a[0].x >> a[0].y >> n >> mod;
    a[n + 1] = a[0];
    for (int i = 1; i <= n; i++)
        cin >> a[i].x >> a[i].y;
    sort(a + 1, a + 1 + n), n++;
    if (mod == 1e6 + 3)
        solve1();
    else
        solve2();
    cout << f[n] << '\n';
    return 0;
}
```
