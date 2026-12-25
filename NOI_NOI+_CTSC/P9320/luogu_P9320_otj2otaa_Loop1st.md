看到区间推平先考虑 ODT，`e` 操作可以对每个颜色打一个 $tag$，这样操作 $1$ 的时候就可以直接用 BIT 维护满意度了。时间复杂度 $\mathcal{O}(n \log n)$，请注意 map 和 BIT 的 $\log$ 是不放在一起的。
```cpp
namespace Loop1st {
int n, m, Q, dep[N], dfn[N], idx, a[N], st[18][N];
ll tag[N];
basic_string<int>e[N];
int get(int x, int y) { return dfn[x] < dfn[y] ? x : y; }
void dfs(int u, int fa) {
    dfn[u] = ++idx; st[0][idx] = fa;
    for (int v : e[u]) if (v != fa) {
        dep[v] = dep[u] + 1;
        dfs(v, u);
    }
}
int lca(int u, int v) {
    if (u == v) return u;
    u = dfn[u], v = dfn[v];
    if (u > v) swap(u, v);
    int x = __lg(v - u++);
    return get(st[x][u], st[x][v - (1 << x) + 1]);
}
int dis(int u, int v) { return dep[u] + dep[v] - (dep[lca(u, v)] << 1); }
struct Fenwick {
    ll tr[N];
    void add(int x, ll v) { while (x <= m) tr[x] += v, x += x & -x; }
    void add(int l, int r, ll v) { add(l, v); add(r + 1, -v); }
    ll ask(int x) { ll res = 0; while (x) res += tr[x], x -= x & -x; return res; }
} BIT;
map<int, int>mp;
void split(int x) {
    auto it = prev(mp.upper_bound(x));
    mp[x] = it -> second;
}
void assign(int l, int r, int v) {
    r++; split(l); split(r);
    auto it = mp.find(l);
    while (it -> first != r) {
        int u = it -> second;
        BIT.add(it -> first, next(it) -> first - 1, tag[u] - dis(u, v) - tag[v]);
        it = mp.erase(it);
    }
    mp[l] = v;
}
int query(int x) {
    auto it = prev(mp.upper_bound(x));
    return it -> second;
}
void Main(int tc) {
    cin >> n >> m >> Q;
    mp[1] = mp[m + 1] = -1;
    for (int i = 1; i <= m; i++) cin >> a[i], mp[i] = a[i];
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        e[u] += v; e[v] += u;
    }
    dfs(1, 0);
    for (int d = 1; d < 18; d++) for (int i = 1; i <= n - (1 << d) + 1; i++) st[d][i] = get(st[d - 1][i], st[d - 1][i + (1 << d - 1)]);
    while (Q--) {
        char op; int x, y, t; cin >> op >> x;
        if (op == 'q') cout << BIT.ask(x) + tag[query(x)] << '\n';
        else if (op == 'e') {
            cin >> y;
            tag[x] += y;
        } else {
            cin >> y >> t;
            assign(x, y, t);
        }
    }
}

}
```
