### 思路

首先二分，转化为求最少用多少覆盖距离为 $lim$ 的点覆盖所有关键点。然后就有一个显然的贪心：从下往上考虑，若当前点未被覆盖那么添加一个点覆盖。

显然有一些无脑维护方法，这里不讨论。

考虑一个点 $x$ 有两种方式被覆盖：

1. 被子树内的点 $y$ 覆盖，只需考虑 $y$ 的深度。

    在向上统计的过程中记录所选点的最近距离 $mn$，消除这样的 $x$。

1. 被子树外的点 $y$ 覆盖，只需考虑 $y$ 到 $lca$ 的距离。

    考虑在 $lca$ 处消除 $x$。对于所有 $x$，只需考虑到 $lca$ 的最大距离 $mx$ 对应的 $x$（因为不可能消除较近的一部分 $x$，否则 $mx$ 就没被覆盖）。此时 $x,y$ 的距离一定为 $mx+mn$（祖先关系已被消除），若 $mx+mn\le lim$ 就可以消除 $x$。

消除完已覆盖点后，若 $mx=lim$ 则需新选一个点。

### 代码

```cpp
const ll N = 3e5 + 5, inf = 1e18;
inline void MIN(auto &x, auto y) {
    x = x < y ? x : y;
}
inline void MAX(auto &x, auto y) {
    x = x > y ? x : y;
}
ll n, m, cnt;
bool d[N];
vector<ll> e[N];
inline void add(ll x, ll y) {
    e[x].pb(y);
}
inline void operator+=(pll &x, pll y) {
    MAX(x.fs, y.fs), MIN(x.sc, y.sc);
}
inline pll dfs(ll x, ll F, ll lim) {
    pll w = {-inf, inf};
    for (auto y : e[x])
        if (y ^ F)
            w += dfs(y, x, lim);
    w.fs += w.fs != -inf;
    w.sc += w.sc != inf;
    if (d[x] && w.sc > lim)
        MAX(w.fs, 0ll);
    if (w.fs == lim)
        w = {-inf, 0}, cnt++;
    if (w.fs + w.sc <= lim)
        w.fs = -inf;
    return w;
}
inline bool check(ll lim) {
    cnt = 0;
    if (dfs(1, 0, lim).fs != -inf)
        cnt++;
    return cnt <= m;
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    for (ll i = 1; i <= n; i++)
        cin >> d[i];
    for (ll i = 1, x, y; i < n; i++)
        cin >> x >> y, add(x, y), add(y, x);
    ll l = 0, r = n - 1, mid, ans;
    while (l <= r) {
        mid = l + r >> 1;
        if (check(mid))
            ans = mid, r = mid - 1;
        else
            l = mid + 1;
    }
    cout << ans << '\n';
    return 0;
}
```
