首先由于白点始终是一个连通块，容易说明固定蓝点时，无论选哪个白点，染白的路径都是固定的。于是只要考虑蓝点的贡献。

不妨先令 $1$ 为根，考虑 $s=1$ 的情况，根据期望的线性性，将总操作次数转化为所有蓝点被操作的概率。一个蓝点 $u$ 被操作，当且仅当 $u$ 是 $u$ 子树内第一个被选中的，概率为 $\frac{p_u}{s_u}$，其中 $s_u$ 为 $u$ 子树内的权值和。然后就很容易维护了。

考虑一般情况，我们设 $s,t$ 的 lca 是 $d$，那么只有 $d$ 到 $1$ 路径上的蓝点贡献会被修改，其余点不变。而对于 $d$ 到 $1$ 路径上的蓝点 $u$，贡献会变为 $\frac{p_u}{s_1-s_v}$。其中 $v$ 为 $u$ 在 $d$ 方向上的儿子，即 $d$ 在 $v$ 子树中。但是现在修改时，可能会修改一个点的所有儿子，复杂度不可接受。我们考虑把 $u$ 的贡献放在 $v$ 上，变成 $\frac{p_{fa_u}}{s_1-s_u}$。我们观察到修改时会修改一个点的所有儿子的答案，但是查询只会查一条祖先链上的点，这让我们想到用重链剖分来优化这个过程：对于 $d$ 到 $1$ 上的点，最多 $\mathcal{O}(\log n)$ 个轻儿子，所以我们可以在查询时现场统计轻儿子的贡献，而修改时只要修改重儿子即可。比较麻烦的一点是如果不离线预处理所有数的逆元会多带个 $\log$，所以这里使用了在线 $\mathcal{O}(P^{2/3})\sim\mathcal{O}(1)$ 的逆元算法。如果你不会，参见[myblog](https://www.cnblogs.com/Loop1st/p/22582412)。

时间复杂度 $\mathcal{O}(n\log n+P^{2/3})$，其中 $P=10^9+7$。

```cpp
namespace Loop1st {
namespace O1Inv {
    const int B = 1 << 10;
    const int V = 1 << 21 | 1;
    int k, pool[V << 1], *iv = pool + V;
    struct Info {
        int u, v;
    } mp[V];
    void init() {
        int lim = mod >> 10, _lim = mod - lim;
        for (int u = 1; u <= B; u++) {
            int cur = 0, d = u * B;
            for (int a = 0; a <= lim; ) {
                if (cur <= lim) mp[a] = {u, cur};
                else if (cur > _lim) mp[a] = {-u, mod - cur};
                else {
                    int tmp = (_lim - cur) / d;
                    cur += tmp * d; a += tmp;
                }
                cur += d; a++;
                if (cur >= mod) cur -= mod;
            }
        }
        iv[1] = 1;
        for (int i = 2; i < V; i++) iv[i] = (ll)iv[mod % i] * (mod - mod / i) % mod;
        for (int i = 1; i < V; i++) iv[-i] = mod - iv[i];
    }
    int inv(int x) {
        auto [u, v] = mp[x >> 10];
        int z = u * (x & 1023) + v;
        return (ll)(u + mod) * iv[z] % mod;
    }
}
using namespace O1Inv;
int n, m, idx, fa[N], L[N], R[N], sz[N], son[N], top[N], p[N], sum[N], rk1[N], rk2[N], st[20][N];
vector<int>e[N];
pii edge[N];
ll prod[N << 1], A[N], B[N];
ll qpow(ll a, ll b) {
    ll res = 1;
    for (; b; b >>= 1, a = a * a % mod) if (b & 1) res = res * a % mod;
    return res;
}
int get(int x, int y) { return L[x] < L[y] ? x : y; }
void dfs1(int u) {
    sum[u] = p[u]; sz[u] = 1;
    for (int v : e[u]) if (v != fa[u]) {
        fa[v] = u;
        dfs1(v);
        sz[u] += sz[v]; sum[u] += sum[v];
        if (sz[v] > sz[son[u]]) son[u] = v;
    }
}
void dfs2(int u, int tp) {
    st[0][L[u] = ++idx] = fa[u]; top[u] = tp;
    if (son[u]) dfs2(son[u], tp);
    for (int v : e[u]) if (v != fa[u] && v != son[u]) dfs2(v, v);
    R[u] = idx;
}
int lca(int u, int v) {
    if (u == v) return u;
    u = L[u]; v = L[v];
    if (u > v) swap(u, v);
    int d = __lg(v - u++);
    return get(st[d][u], st[d][v - (1 << d) + 1]);
}
ll calc(int u) {
    if (!u) return 0;
    return (ll)p[fa[u]] * inv(sum[1] - sum[u]) % mod;
}
struct Fenwick {
    ll tr[N];
    void add(int x, ll v) {
        if (!x || !v) return ;
        while (x <= n) tr[x] = (tr[x] + v + mod) % mod, x += x & -x;
    }
    void add(int l, int r, ll v) { add(l, v); add(r + 1, -v); }
    ll ask(int x) {
        ll res = 0;
        while (x) res += tr[x], x -= x & -x;
        return res % mod;
    }
} t1, t2;
void Main(int tc) {
    init();
    cin >> n >> m;
    for (int i = 1; i <= n; i++) cin >> p[i];
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        edge[i] = {u, v};
        e[u].push_back(v);
        e[v].push_back(u);
    }
    dfs1(1); dfs2(1, 1);
    for (int d = 1; d < 20; d++) for (int u = 1; u <= n - (1 << d) + 1; u++) st[d][u] = get(st[d - 1][u], st[d - 1][u + (1 << d - 1)]);
    ll all = 0;
    for (int i = 1; i <= n; i++) {
        A[i] = (ll)p[i] * inv(sum[i]) % mod;
        t1.add(L[i], R[i], A[i]); all += A[i];
        t2.add(L[son[i]], R[son[i]], calc(son[i]));
    }
    while (m--) {
        int op, k, s, t; cin >> op;
        if (op == 1) {
            cin >> k; auto [u, v] = edge[k];
            if (v == fa[u]) swap(u, v);
            all -= A[u] + A[v];
            t1.add(L[u], R[u], -A[u]); t1.add(L[v], R[v], -A[v]);
            t2.add(L[son[u]], R[son[u]], -calc(son[u])); t2.add(L[son[v]], R[son[v]], -calc(son[v]));
            sum[v] += p[u] - p[v]; swap(p[u], p[v]);
            A[u] = (ll)p[u] * inv(sum[u]) % mod, A[v] = (ll)p[v] * inv(sum[v]) % mod;
            all += A[u] + A[v];
            t1.add(L[u], R[u], A[u]); t1.add(L[v], R[v], A[v]);
            t2.add(L[son[u]], R[son[u]], calc(son[u])); t2.add(L[son[v]], R[son[v]], calc(son[v]));
        } else {
            cin >> s >> t;
            int u = lca(s, t);
            ll ans = all + mod + mod - t1.ask(L[s]) - t1.ask(L[t]) + t1.ask(L[u]) + t2.ask(L[u]);
            while (top[u] != 1) {
                ans += calc(top[u]);
                u = fa[top[u]];
            }
            cout << ans % mod << '\n';
        }
    }
}

}
```
