场上没来得及看，赛后花了一个晚自习做出来，写篇题解梳理一下思路。

### 思路

先考虑 $x=0$ 的部分分。

记从一个点断开重连到的点是固定的，于是记 $ft_i$ 表示从 $i$ 开始重连的断开位置并连边 $(ft_i,i)$，得到一棵以 $n+1$ 为根的树。

容易 DP 求出每个点向后走的距离之和：$f_i=f_{ft_i}+n-ft_i+1$。

现在考虑在 $i$ 加上一个覆盖范围为 $[l,r](l=\max(i-x,1),r=\min(i+x,n))$ 的天线会造成什么影响：所有满足 $j\ge l,ft_j\le r$ 的点 $j$ 的父亲改连向 $r+1$。

考虑刻画这个东西，记 $op_i$ 表示 $i$ 当前是否可以作为 $j$，$sz_i$ 表示 $i$ 的子树大小，那么点 $i$ 的贡献为：$\displaystyle((f_{r+1}+n-r)-f_i)\left(\sum_{j\in son(i),op_j=0}sz_j+1\right)$。

注意到 $x$ 固定，想到双指针，对上式拆项，用两个 BIT 维护。

### 代码

```cpp
const ll N = 1e6 + 5;
ll n, m, a[N], f[N], ft[N], sz[N];
vector<ll> e[N], tq1[N], tq2[N];
inline void add(ll x, ll y) {
    e[x].pb(y);
}
struct exheap {
    priority_queue<ll> p, q;
    inline void insert(ll x) {
        q.push(x);
    }
    inline void erase(ll x) {
        p.push(x);
    }
    inline ll top() {
        while (q.size() && p.size() && p.top() == q.top())
            p.pop(), q.pop();
        return q.top();
    }
};
struct BIT {
    ll t[N];
    inline void upd(ll x, ll k) {
        for (; x <= n; x += (x & -x))
            t[x] += k;
    }
    inline ll sum(ll x) {
        ll ret = 0;
        for (; x; x -= (x & -x))
            ret += t[x];
        return ret;
    }
} cc, ss;
inline void del(ll x) {
    cc.upd(ft[x], -sz[x]);
    ss.upd(ft[x], -sz[x]*f[ft[x]]);
}
inline void add(ll x) {
    cc.upd(ft[x], sz[x]);
    ss.upd(ft[x], sz[x]*f[ft[x]]);
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> n >> m;
    for (ll i = 1; i <= n; i++)
        cin >> a[i];
    for (ll i = 1, l, r; i <= n; i++)
        l = max(i - a[i], 1ll), r = min(i + a[i], n), tq1[l].pb(r), tq2[r].pb(r);
    exheap s;
    for (ll i = 1; i <= n; i++) {
        for (auto j : tq1[i])
            s.insert(j);
        add(ft[i] = s.top() + 1, i);
        for (auto j : tq2[i])
            s.erase(j);
    }
    for (ll i = n; i >= 1; i--)
        f[i] = f[ft[i]] + n - ft[i] + 1;
    for (ll i = 1; i <= n; i++)
        sz[i]++, sz[ft[i]] += sz[i];
    for (ll i = 1; i <= n; i++) {
        cc.upd(i, 1), ss.upd(i, f[i]);
        for (auto j : e[i])
            cc.upd(i, sz[j]), ss.upd(i, sz[j]*f[i]);
    }
    ll sum = 0;
    for (ll i = 1; i <= n; i++)
        sum += f[i];
    ll ans = sum;
    for (ll i = 1, j = 0; i <= n; i++) {
        ll l = max(i - m, 1ll), r = min(i + m, n);
        if (l > 1)
            add(l - 1);
        while (ft[j + 1] <= r)
            del(++j);
        if (l - 1 <= j)
            ans = min(ans, sum - (ss.sum(j) - ss.sum(l - 1)) + (cc.sum(j) - cc.sum(l - 1)) * (f[r + 1] + n - r));
    }
    cout << ans << '\n';
    return 0;
}
```
