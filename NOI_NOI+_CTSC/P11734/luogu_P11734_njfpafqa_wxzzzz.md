令 $f_S$ 表示点集 $S$ 内部的连通生成子图个数，$g_S$ 表示点集 $S$ 内部的生成子图个数，$h_S$ 表示点集 $S$ 内部所有生成子图的连通块个数的阶乘。其中 $g$ 是好求的，$h$ 是答案。

显然有 $G(x)=\exp F(x),H(x)=\sum\limits_{i=0}^{\infty}F^i(x)$，因此 $H(x)=\sum\limits_{i=0}^{\infty}(\ln G(x))^i$。

```cpp
ll n, U, inv[N], ppc[M];
namespace SPS {
void OR(ll *f, ll t) {
    for (ll d = 1; d < U; d <<= 1)
        for (ll i = 0; i < U; i += d << 1)
            for (ll j = 0; j < d; j++)
                f[i + j + d] += f[i + j] * t;
    for (ll i = 0; i < U; i++)
        f[i] = mod(f[i]);
}
void ln(ll *f, ll *g) {
    g[0] = 0;
    for (ll i = 1; i <= n; i++) {
        g[i] = 0;
        for (ll j = 1; j < i; j++)
            ADD(g[i], j * mod(f[i - j]*g[j]));
        g[i] = mod(f[i] - inv[i] * g[i]);
    }
}
void sump(ll *f, ll *g) {
    g[0] = 1;
    for (ll i = 1; i <= n; i++) {
        g[i] = 0;
        for (ll j = 1; j <= i; j++)
            ADD(g[i], f[j]*g[i - j]);
    }
}
ll b[N], c[N], a[N][M];
void Trans(ll *f) {
    for (ll i = 0; i <= n; i++)
        for (ll j = 0; j < U; j++)
            a[i][j] = 0;
    for (ll i = 0; i < U; i++)
        a[ppc[i]][i] = f[i];
    for (ll i = 0; i <= n; i++)
        OR(a[i], 1);
    for (ll i = 0; i < U; i++) {
        for (ll j = 0; j <= n; j++)
            b[j] = a[j][i];
        ln(b, c), sump(c, b);
        for (ll j = 0; j <= n; j++)
            a[j][i] = b[j];
    }
    for (ll i = 0; i <= n; i++)
        OR(a[i], -1);
    for (ll i = 0; i < U; i++)
        f[i] = a[ppc[i]][i];
}
}
ll f[M];
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    ll m;
    cin >> n >> m, U = 1ll << n, inv[0] = 1;
    for (ll i = 1; i <= n; i++)
        inv[i] = qpow(i, MOD - 2);
    for (ll i = 0; i < U; i++)
        f[i] = 1, ppc[i] = __builtin_popcount(i);
    vector<pll> e;
    while (m--) {
        ll x, y;
        cin >> x >> y, x--, y--;
        e.pb({x, y});
        ll T = (1ll << x) | (1ll << y);
        for (ll S = T;; S = (S + 1) | T) {
            MUL(f[S], 2);
            if (S == U - 1)
                break;
        }
    }
    SPS::Trans(f);
    cout << mod(f[U - 1] + MOD) << '\n';
    return 0;
}
```
