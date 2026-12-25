### 思路

结论：令 $F(i)$ 为所有 $1\sim i$ 的排列的逆序对数按排列字典序排序后的序列，那么 $F(i)$ 为 $\{F(i-1)_j\},\{F(i-1)_j+1\},\dots,\{F(i-1)+n-1\}$ 的顺次拼接。
	
证明：枚举排列的第一个数，将剩余数离散化形成 $1\sim i-1$ 的排列。

于是设 $f_{i,j,k,l}$ 表示 $F(i)$ 中以 $j$ 开头，以 $k$ 结尾、长度为 $l$ 的下降子序列的个数，容易背包转移，复杂度 $O(n^{10}m^2)$。

调换一些循环的顺序后可以前缀和优化，复杂度 $O(n^8m^2)$，再加上一些常见的 DP 常数优化即可。

### 代码

```cpp
const ll N = 115, M = 35;
ll MOD;
inline ll mod(ll x) {
    return x % MOD;
}
inline void ADD(ll &x, ll y) {
    x = x + y < MOD ? x + y : x + y - MOD;
}
ll n, m, g1[N], f[M][N][N], g[M][N][N], h[M][N][N];
int main() {
    cin >> n >> m >> MOD;
    f[1][0][0] = 1;
    cout << "1 ";
    for (ll i = 2; i <= m; i++)
        cout << "0 ";
    cout << '\n';
    for (ll i = 2; i <= n; i++) {
        ll lim1 = (i - 1) * (i - 2) / 2, lim = i * (i - 1) / 2;
        for (ll j = 0; j <= lim1; j++)
            for (ll k = 0; k <= j; k++)
                for (ll l = 1; l <= m; l++)
                    g[l][k][j] = f[l][k][j], f[l][k][j] = 0;
        for (ll p = 0; p < i; p++) {
            memcpy(h, f, sizeof f);
            for (ll l1 = 1; l1 < m; l1++) {
                for (ll k1 = 0; k1 <= lim - p - 1; k1++) {
                    for (ll j1 = 0; j1 <= lim; j1++)
                        g1[j1] = g[l1][k1][j1], ADD(g1[j1], !j1 ? 0 : g1[j1 - 1]);
                    for (ll k = k1 + p + 1; k <= lim; k++) if (g1[k - p - 1])
                        for (ll l = 1; l <= m - l1; l++) for (ll j = k; j <= lim; j++) if (h[l][k][j])
                            ADD(f[l + l1][k1 + p][j], mod(h[l][k][j] * (g1[k - p - 1] + MOD - g1[k1 - 1])));
                }
            }
            for (ll l = 1; l <= m; l++)
                for (ll j = 0; j <= lim1; j++)
                    for (ll k = 0; k <= j; k++)
                        ADD(f[l][k + p][j + p], g[l][k][j]);
        }
        for (ll j = 1; j <= m; j++) {
            ll ans = 0;
            for (ll k = 0; k <= lim; k++)
                for (ll l = 0; l <= k; l++)
                    ADD(ans, f[j][l][k]);
            cout << ans << ' ';
        }
        cout << '\n';
    }
    return 0;
}
```
