### 思路

首先去掉没被覆盖的点，那么第二问求的就是覆盖所有点的最小代价。

最小集合覆盖是经典 NP-hard，所以这里需要一些观察。

结论：若所有圆都在同侧，存在一种最优策略使得把点按 $x$ 排序后每个圆覆盖的点是一段区间。

证明：反证法：假设在一种比上述策略更优的策略中，圆 $C$ 覆盖了点 $E,F$ 但未覆盖点 $G(x_E<x_G<x_F)$，那么由于 $G$ 至少被一个圆 $H(r_H=r_C)$ 覆盖，所以 $H$ 必须覆盖 $E,F$ 中的一个，否则会出现下图的情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/b17plwy1.png)

显然 $r_C\ne r_H$，矛盾。

于是可以 DP，设 $f_{i,j,k}$ 表示当前覆盖了点 $1\sim i$，用过的 $x$ 坐标最大的上侧圆为 $j$，用过的 $x$ 坐标最大的下侧圆为 $k$ 的最小代价，转移是简单的。

### 代码

```cpp
const ll N = 105;
inline void MIN(ll &x, ll y) {
    x = x < y ? x : y;
}
ll n, m1, m2, lim, f[N][N][N];
pll a[N];
struct point {
    ll x, y, w;
    inline bool operator<(const point o)const {
        return x < o.x;
    }
} b1[N], b2[N];
inline bool check(point x, pll y) {
    return (x.x - y.fs) * (x.x - y.fs) + (x.y - y.sc) * (x.y - y.sc) <= lim * lim;
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    ll m;
    cin >> n >> m >> lim;
    for (ll i = 1; i <= n; i++)
        cin >> a[i].fs >> a[i].sc;
    while (m--) {
        ll x, y, w;
        cin >> x >> y >> w;
        (y > 0 ? b1[++m1] : b2[++m2]) = {x, y, w};
    }
    for (ll i = 1; i <= n; i++) {
        bool ck = 0;
        for (ll j = 1; j <= m1; j++)
            ck |= check(b1[j], a[i]);
        for (ll j = 1; j <= m2; j++)
            ck |= check(b2[j], a[i]);
        if (!ck)
            a[i] = {(ll)1e18, (ll)1e18};
    }
    sort(a + 1, a + n + 1);
    n = unique(a + 1, a + n + 1) - a - 1;
    if (a[n].fs == 1e18)
        n--;
    cout << n << '\n';
    sort(b1 + 1, b1 + m1 + 1);
    sort(b2 + 1, b2 + m2 + 1);
    memset(f, 0x3f, sizeof f);
    f[0][0][0] = 0;
    for (ll i = 1; i <= n; i++) {
        for (ll j = 0; j <= m1; j++) {
            for (ll k = 0; k <= m2; k++) {
                if ((j && check(b1[j], a[i])) || (k && check(b2[k], a[i])))
                    MIN(f[i][j][k], f[i - 1][j][k]);
                for (ll l = j + 1; l <= m1; l++)
                    if (check(b1[l], a[i]))
                        MIN(f[i][l][k], f[i - 1][j][k] + b1[l].w);
                for (ll l = k + 1; l <= m2; l++)
                    if (check(b2[l], a[i]))
                        MIN(f[i][j][l], f[i - 1][j][k] + b2[l].w);
            }
        }
    }
    ll ans = 1e18;
    for (ll i = 0; i <= m1; i++)
        for (ll j = 0; j <= m2; j++)
            MIN(ans, f[n][i][j]);
    cout << ans;
    return 0;
}
```
