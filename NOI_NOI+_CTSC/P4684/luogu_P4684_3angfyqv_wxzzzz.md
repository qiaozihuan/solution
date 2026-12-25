### 思路

首先，对于任意一种可能的集合，一定有一条鱼长度大于任何其他鱼的两倍，不妨直接钦定它依次吃了剩下的所有鱼。然后同种颜色中只有最大长度有用，因为它的可选集合包含了这种颜色所有鱼的可选集合。

考虑从小到大枚举每种颜色的最长鱼，钦定它是最终消费者，统计答案。套路地，只在一种方案在之后不可能被统计时累计它。对于鱼 $i$，其颜色为 $c$（为方便实现，将颜色按最长鱼长度排序重标号），长度为 $l$，只有两种情况：

1. 考虑只选 $c'\le c$ 的鱼。

1. 考虑能否选 $c'>c$ 的鱼。注意到不同颜色的鱼 $x,y(len_x<len_y)$ 不一定有 $y$ 的可选集合包含 $x$，因为 $x$ 自己有贡献，不一定能被 $y$ 吃，所以这种情况中颜色 $c$ 必须选满。然后可选的 $y$ 是一段区间，可以二分求出。

注意到情况 $2$ 包含了情况 $1$ 中 $c$ 选满的方案，所以统计情况 $1$ 时颜色 $c$ 不能选满。

### 代码

```cpp
const ll N = 5e5 + 5;
ll n, m, c[N], mx[N], id[N], mx1[N], ord[N];
pll a[N];
vector<ll> w[N];
struct node {
    ll mul;
} t[N << 2];
inline void pushup(ll p) {
    t[p].mul = mod(t[p << 1].mul * t[p << 1 | 1].mul);
}
inline void add(ll p, ll l, ll r, ll x, ll k) {
    if (l == r)
        return ADD(t[p].mul, 1);
    ll mid = l + r >> 1;
    if (x <= mid)
        add(p << 1, l, mid, x, k);
    else
        add(p << 1 | 1, mid + 1, r, x, k);
    pushup(p);
}
inline ll query(ll p, ll l, ll r, ll ql, ll qr) {
    if (ql > qr)
        return 1;
    if (l >= ql && r <= qr)
        return t[p].mul;
    ll mid = l + r >> 1, ret = 1;
    if (ql <= mid)
        MUL(ret, query(p << 1, l, mid, ql, qr));
    if (mid < qr)
        MUL(ret, query(p << 1 | 1, mid + 1, r, ql, qr));
    return ret;
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m >> MOD;
    for (ll i = 1; i <= n; i++)
        cin >> a[i].fs >> a[i].sc, MAX(mx[a[i].sc], a[i].fs);
    for (ll i = 1; i <= m; i++)
        ord[i] = i;
    sort(ord + 1, ord + m + 1, [&](ll x, ll y) {
        return mx[x] < mx[y];
    });
    for (ll i = 1; i <= m; i++)
        id[ord[i]] = i;
    for (ll i = 1; i <= n; i++)
        a[i].sc = id[a[i].sc];
    sort(a + 1, a + n + 1);
    for (ll i = 1; i <= n; i++)
        w[a[i].sc].pb(a[i].fs);
    ll ans = 0;
    for (ll i = 1; i <= m; i++)
        add(1, 1, m, i, 1), mx1[i] = max(mx1[i - 1], mx[ord[i]]);
    for (ll i = 1, j = 0; i <= n; i++) {
        while (j < n && a[j + 1].fs * 2 <= a[i].fs)
            j++, c[a[j].sc]++, add(1, 1, m, a[j].sc, 1);
        if (a[i].fs ^ mx[ord[a[i].sc]])
            continue;
        mx[ord[a[i].sc]] = 0;
        ll mul = 1, tmp = upper_bound(all(w[a[i].sc]), a[i].fs / 2) - w[a[i].sc].begin() + 1;
        ll pos = !tmp ? 0 : lower_bound(mx1 + 1, mx1 + m + 1, w[a[i].sc][tmp - 1] * 2) - mx1 - 1;
        ADD(ans, query(1, 1, m, 1, a[i].sc - 1)*query(1, 1, m, a[i].sc + 1, pos));
        ADD(ans, mod(c[a[i].sc])*query(1, 1, m, 1, a[i].sc - 1));
    }
    cout << mod(ans + MOD) << '\n';
    return 0;
}
```
