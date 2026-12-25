其实就是 Qtree5 套了一个改边权。

看上去没什么好的性质，考虑最朴素的距离公式 $dis(u, v) = dep_u + dep_v - 2dep_{\text{lca}(u, v)}$，考虑在 $1 \rightsquigarrow u$ 的路径上枚举这个 $\text{lca}$，记为 $x, x$ 的重儿子记为 $v$，那么我们其实就要维护 $x$ 子树内深度最小的关键点的深度减去自己的深度 $\times 2$。深度可以用树状数组动态维护。

首先，若 $v$ 也是 $u$ 的祖先，那么显然 $x$ 重儿子子树内的关键点就一定不优，就只需要维护轻子树内的信息，而若 $v$ 不是 $u$ 的祖先，说明 $x$ 是 $u$ 向上跳到的一条重链的链底，这样的 $x$ 只有 $\mathcal{O}(\log n)$ 个，可以直接查询。同时，修改的时候，也只要修改这样的 $x$，因为 $u$ 只在这样的 $x$ 的轻子树。

时间复杂度 $\mathcal{O}(n \log^2 n)$。代码~~照抄~~参考了 @wangkangyou。

~~~cpp
namespace Loop1st {
int n, Q, cnt, b[N], dfn[N], sz[N], top[N], dep[N], fa[N], son[N], idx;
ll val[N];
vector<pii>e[N];
struct Fenwick {
    ll tr[N];
    void add(int x, ll v) { while (x <= n) tr[x] += v, x += x & -x; }
    void add(int l, int r, ll v) { add(l, v); add(r + 1, -v); }
    ll ask(int x) { ll res = 0; while (x) res += tr[x], x -= x & -x; return res; }
} BIT;
struct SegTree {
    #define ls (u << 1)
    #define rs (u << 1 | 1)
    #define mid ((l + r) >> 1)
    ll tr[N << 2], tag[N << 2];
    SegTree() { fill(tr + 1, tr + (N << 2), inf); }
    void upd(int u, ll v) { tr[u] += v; tag[u] += v; }
    void pushup(int u) { tr[u] = min(tr[ls], tr[rs]); }
    void pushdown(int u) { if (tag[u]) upd(ls, tag[u]), upd(rs, tag[u]), tag[u] = 0; }
    void modify(int x, ll v, int l = 1, int r = n, int u = 1) {
        if (l == r) { tr[u] = v; return ; }
        pushdown(u);
        if (x <= mid) modify(x, v, l, mid, ls);
        else modify(x, v, mid + 1, r, rs);
        pushup(u);
    }
    void add(int x, int y, ll v, int l = 1, int r = n, int u = 1) {
        if (x <= l && r <= y) { upd(u, v); return ; }
        pushdown(u);
        if (x <= mid) add(x, y, v, l, mid, ls);
        if (mid < y) add(x, y, v, mid + 1, r, rs);
        pushup(u);
    }
    ll ask(int x, int y, int l = 1, int r = n, int u = 1) {
        if (x > y) return inf;
        if (x <= l && r <= y) return tr[u];
        pushdown(u);
        if (y <= mid) return ask(x, y, l, mid, ls);
        if (mid < x) return ask(x, y, mid + 1, r, rs);
        return min(ask(x, y, l, mid, ls), ask(x, y, mid + 1, r, rs));
    }
} t1, t2;
void dfs1(int u) {
    sz[u] = 1;
    for (auto [v, w] : e[u]) if (v != fa[u]) {
        fa[v] = u;
        val[v] = w;
        dep[v] = dep[u] + 1;
        dfs1(v);
        sz[u] += sz[v];
        if (sz[v] > sz[son[u]]) son[u] = v;
    }
}
void dfs2(int u, int tp) {
    top[u] = tp; dfn[u] = ++idx;
    if (son[u]) dfs2(son[u], tp);
    for (auto [v, w] : e[u]) if (v != fa[u] && v != son[u]) dfs2(v, v);
}
ll calc(int u, int hs) {
    if (hs) return min(t1.ask(dfn[u], dfn[hs] - 1), t1.ask(dfn[hs] + sz[hs], dfn[u] + sz[u] - 1)) - BIT.ask(dfn[u]) * 2;
    else return t1.ask(dfn[u], dfn[u] + sz[u] - 1) - BIT.ask(dfn[u]) * 2;
}
void updRoute(int u) { for (; u; u = fa[top[u]]) t2.modify(dfn[u], calc(u, son[u])); }
ll qryRoute(int u) { ll res = inf; for (; u; u = fa[top[u]]) res = min(res, min(t2.ask(dfn[top[u]], dfn[u]), calc(u, 0))); return res; }
void main() {
    cin >> n >> Q;
    for (int i = 1, u, v, w; i < n; i++) {
        cin >> u >> v >> w;
        e[u].push_back({v, w}); e[v].push_back({u, w});
    }
    dfs1(1); dfs2(1, 1);
    for (int u = 1; u <= n; u++) BIT.add(dfn[u], dfn[u] + sz[u] - 1, val[u]);
    while (Q--) {
        int op, u, v;
        ll w; cin >> op >> u;
        if (op == 1) {
            cout << (cnt ? qryRoute(u) + BIT.ask(dfn[u]) : -1) << '\n';
        } else if (op == 2) {
            if (b[u]) cnt--;
            else cnt++;
            b[u] ^= 1;
            t1.modify(dfn[u], b[u] ? BIT.ask(dfn[u]) : inf);
            updRoute(u);
        } else {
            cin >> v >> w;
            if (dep[u] < dep[v]) swap(u, v);
            BIT.add(dfn[u], dfn[u] + sz[u] - 1, w - val[u]);
            t1.add(dfn[u], dfn[u] + sz[u] - 1, w - val[u]);
            t2.add(dfn[u], dfn[u] + sz[u] - 1, val[u] - w);
            val[u] = w;
            updRoute(u);
        }
    }
}

}
~~~
