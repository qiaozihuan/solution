膜拜 [大手子](https://www.luogu.com.cn/user/771171)。

先把每个 $a_i$ 变成后缀 $\min$，现在 $a_i$ 递增了。

按照 $\lfloor\log_2 a_i\rfloor$ 把序列划分成 $\lfloor\log_2V\rfloor$ 个块。假设第 $i$ 个块的末尾是 $ed_i$。

设 $f_{i,j}$ 表示考虑了前 $i$ 个块，$b_{ed_i}=j$ 的方案数。转移的时候枚举 $b_{ed_{i-1}}$ 的值，以及第 $i$ 个块内有多少种本质不同的数，转移的系数可以插板算。

复杂度是 $O(V\log^2 V)$ 的。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 400005, mod = 998244353;
int n;
int a[maxn];
int f[20][maxn], g[maxn][20];
int fac[maxn], ifac[maxn];
vector<int> d[maxn];
int ans;
int power(int a, int b) {
    int res = 1;
    while (b) {
        if (b & 1) res = res * a % mod;
        a = a * a % mod; b >>= 1;
    }
    return res;
}
void init(int n) {
    fac[0] = ifac[0] = 1;
    for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % mod, ifac[i] = ifac[i - 1] * power(i, mod - 2) % mod;
    for (int i = 1; i <= n; i++)
        for (int j = i; j <= n; j += i)
            d[j].push_back(i);
    for (int i = 1; i <= n; i++) {
        g[i][1] = 1;
        for (int j = 1; j <= 19; j++)
            for (auto k : d[i])
                if (k != i) g[i][j] = (g[i][j] + g[k][j - 1]) % mod;
    }
}
int C(int n, int m) {
    if (m < 0 || m > n) return 0;
    return fac[n] * ifac[m] % mod * ifac[n - m] % mod;
}
signed main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> n; init(2e5);
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = n - 1; i >= 1; i--) a[i] = min(a[i], a[i + 1]);
    f[0][1] = 1;
    int p = 0, pw = 1;
    for (int i = 1; i <= 19; i++) {
        int pp = p + 1, lst = p;
        while (p < n && a[p + 1] <= pw) p++;
        for (int j = 1; j <= pw; j++) {
            if (p == lst) {f[i][j] = f[i - 1][j]; continue;}
            while (pp <= p && a[pp] < j) pp++;
            for (auto k : d[j])
                for (int x = 1; x <= 19; x++)
                    f[i][j] = (f[i][j] + f[i - 1][k] * g[j / k][x] % mod * (C(p - lst - 1, x - 1) - C(pp - 1 - lst - 1, x - 1))) % mod;
        }
        pw <<= 1;
    }
    for (int i = 1; i <= (1 << 18); i++) ans = (ans + f[19][i]) % mod;
    cout << (ans + mod) % mod << '\n';
    return 0;
}
```
