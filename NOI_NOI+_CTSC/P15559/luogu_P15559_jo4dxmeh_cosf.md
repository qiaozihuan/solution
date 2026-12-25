竞选搞笑死法：通过此题并且完全不会 I、K。

---

显然可以枚举一下最后全在哪一个集合，那这个时候就可以当成两个集合来做了。令 $m \gets 2m$，则原问题相当于有一个数 $i$，每次有 $p_{i, j}$ 的概率变成 $j$，问最后变成 $2m$ 的概率及期望步数。

这个概率是比较好算的。枚举其中有 $k$ 个跨过 $i$ 和 $m-i$ 的对子，方案数就是一些组合数和双阶乘。然后枚举 $j$，相当于这 $k$ 个对子需要有恰好一定数量的选择了正确的方向。总之可以 $O(m^3)$ 算出来。

然后考虑计算 $f_i$ 表示从 $i$ 开始，最终达到 $m$ 的概率。可以发现 $f$ 满足以下式子：

$$
f_i = \sum_{j = 1}^m p_{i, j} f_j, f_m = 1
$$

直接 $O(m^3)$ 高斯消元即可。

然后设 $g_i$ 表示从 $i$ 开始，【到达 $m$ 的概率】乘以【到达 $m$ 的前提下的期望步数】，则有：

$$
g_i = f_i + \sum_{j=1}^m p_{i, j} g_i
$$

再高斯消元以下就可以了。

最后答案即 $\sum g_{a_i}$。

:::success[Code]{open}

```cpp line-numbers

#include <iostream>
using namespace std;

#define MAXN 405
#define MOD 998244353ll
#define I2 499122177ll

using ll = long long;

int n, m;

int a[MAXN];

ll fac[MAXN], inf[MAXN], ffac[MAXN], inff[MAXN];
ll p2[MAXN];

ll qpow(ll b, ll p) {
    ll r = 1;
    while (p) {
        if (p & 1) r = r * b % MOD;
        b = b * b % MOD;
        p >>= 1;
    }
    return r;
}

ll C(int n, int m) {
    return fac[n] * inf[n - m] % MOD * inf[m] % MOD;
}

ll iC(int n, int m) {
    return inf[n] * fac[n - m] % MOD * fac[m] % MOD;
}

ll P[MAXN][MAXN];

void add(ll &x, ll y) {
    x = (x + y) % MOD;
}

void mul(ll &x, ll y) {
    x = x * y % MOD;
}

ll f[MAXN][MAXN], g[MAXN][MAXN];

template <typename T>
void gauss(T f) {
    for (int i = 1; i < m; i++) {
        int j = 0;
        for (int k = i; k < m; k++) {
            if (f[k][i]) {
                j = k;
                break;
            }
        }
        if (j == 0) { // 其实有一个小问题，就是看起来可能出现线性相关的情况，不过至少从数据看来没有。
            clog << "!!!\n";
            exit(123);
        }
        if (j != i) {
            for (int k = i; k <= m; k++) {
                swap(f[i][k], f[j][k]);
            }
        }
        ll inv = qpow(f[i][i], MOD - 2);
        for (j = i; j <= m; j++) {
            mul(f[i][j], inv);
        }
        for (j = 1; j < m; j++) {
            if (i == j) continue;
            for (int k = m; k >= i; k--) {
                add(f[j][k], MOD - f[j][i] * f[i][k] % MOD);
            }
        }
    }
}

void solve() {
    cin >> n >> m;
    m <<= 1;
    bool ok = false;
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        ok |= a[i] == m;
    }
    if (ok) {
        cout << "0\n";
        return;
    }
    fac[0] = inf[0] = 1;
    p2[0] = 1;
    for (int i = 1; i <= m; i++) {
        fac[i] = fac[i - 1] * i % MOD;
        inf[i] = qpow(fac[i], MOD - 2);
        p2[i] = p2[i - 1] * I2 % MOD;
    }
    ffac[0] = ffac[1] = 1;
    inff[0] = inff[1] = 1;
    for (int i = 2; i <= m; i++) {
        ffac[i] = ffac[i - 2] * (i - 1) % MOD;
        inff[i] = qpow(ffac[i], MOD - 2);
    }
    for (int i = 1; i < m; i++) {
        for (int j = 1; j <= m; j++) {
            P[i][j] = 0;
        }
        for (int j = i & 1; j <= min(i, m - i); j += 2) {
            ll cur = C(i, j) * C(m - i, j) % MOD * ffac[i - j] % MOD * ffac[m - i - j] % MOD * fac[j] % MOD * inff[m] % MOD * p2[j] % MOD;
            for (int k = 0; k <= j; k++) {
                add(P[i][i - j + 2 * k], cur * C(j, k));
            }
        }
    }
    for (int i = 1; i < m; i++) {
        for (int j = 1; j <= m; j++) {
            f[i][j] = P[i][j];
        }
        f[i][m] = MOD - f[i][m];
        add(f[i][i], MOD - 1);
    }
    gauss(f);
    for (int i = 1; i < m; i++) {
        for (int j = 1; j <= m; j++) {
            g[i][j] = P[i][j];
        }
        add(g[i][i], MOD - 1);
        g[i][m] = MOD - f[i][m];
    }
    gauss(g);
    ll res = 0;
    for (int i = 1; i <= n; i++) {
        add(res, g[a[i]][m]);
    }
    cout << res << '\n';
}

int main() {
    int t;
    cin >> t;
    while (t--) solve();
    return 0;
}

```

:::
