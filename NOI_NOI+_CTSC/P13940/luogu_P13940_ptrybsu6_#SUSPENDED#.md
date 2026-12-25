# [P13940](https://www.luogu.com.cn/problem/P13940) 题解
## 思路
狄利克雷卷积下求 $f^k=g$，取狄利克雷生成函数的对数：$f=\exp(\frac{1}{k}\log g)$ 。

## 推理
设 $H=\log g$，$H(1)=0$，对$m>1$：

$H(m)=g(m)−\frac{1}{m}\sum_{d\mid m,d<m}dH(d)g(m/d)$ 。

再令 $L=H \cdot k^{-1}$，得到 $L= \frac{1}{k}\log g$。

设 $f=\exp L$，$f(1)=1$，对 $m>1$：

$f(m)=\frac{1}{m}\sum_{d\mid m}dL(d)f(m/d)$。

答案即 $f$。复杂度 $O(n\log n)$。
## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MOD = 998244353;
ll modpow(ll a, ll e, ll m) {
    ll r = 1;
    while (e) { if (e & 1) r = r * a % m; a = a * a % m; e >>= 1; }
    return r;
}
int main() {
    int n, k;
    scanf("%d %d", &n, &k);
    vector<int> g(n + 1);
    for (int i = 1; i <= n; i++) scanf("%d", &g[i]);
    vector<int> Omega(n + 1, 0), primes;
    vector<char> comp(n + 1, 0);
    for (int i = 2; i <= n; i++) {
        if (!comp[i]) { primes.push_back(i); Omega[i] = 1; }
        for (int p : primes) {
            if ((ll)i * p > n) break;
            comp[i * p] = 1;
            Omega[i * p] = Omega[i] + 1;
            if (i % p == 0) break;
        }
    }
    int maxOmega = 0;
    for (int i = 1; i <= n; i++) maxOmega = max(maxOmega, Omega[i]);
    vector<vector<int>> groups(maxOmega + 1);
    for (int i = 1; i <= n; i++) groups[Omega[i]].push_back(i);
    vector<vector<int>> divs(n + 1);
    for (int d = 2; d <= n; d++)
        for (int m = d * 2; m <= n; m += d)
            divs[m].push_back(d);
    int maxj = min(k, maxOmega);
    vector<int> binom(maxj + 1, 0);
    if (maxj >= 1) {
        binom[1] = k % MOD;
        ll C = k % MOD;
        for (int j = 2; j <= maxj; j++) {
            C = C * ((k - j + 1LL) % MOD + MOD) % MOD;
            C = C * modpow(j, MOD - 2, MOD) % MOD;
            binom[j] = (int)C;
        }
    }
    int invk = (int)modpow(k % MOD, MOD - 2, MOD);
    vector<vector<int>> P(maxOmega + 1, vector<int>(n + 1, 0));
    vector<int> f(n + 1, 0);
    f[1] = 1;
    for (int w = 1; w <= maxOmega; w++) {
        for (int x : groups[w]) {
            int m = w;
            for (int j = 2; j <= m; j++) {
                ll total = 0;
                int lim = m - j + 1;
                for (int d : divs[x]) {
                    if (Omega[d] <= lim) {
                        int nd = x / d;
                        total = (total + (ll)f[d] * P[j - 1][nd]) % MOD;
                    }
                }
                P[j][x] = (int)total;
            }
            ll S = 0;
            int up = min(k, m);
            for (int j = 2; j <= up; j++)
                S = (S + (ll)binom[j] * P[j][x]) % MOD;
            f[x] = (int)(((g[x] - S) % MOD + MOD) % MOD * invk % MOD);
            P[1][x] = f[x];
        }
    }

    for (int i = 1; i <= n; i++) {
        printf("%d", f[i]);
        putchar(i == n ? '\n' : ' ');
    }
    return 0;
}
```
