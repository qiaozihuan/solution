火箭奶龙毛毛虫做法。

> 给定两棵 $n$ 个点的无根树 $T_1,T_2$。对 $(u,v) \in e(T_1)$，你需要找到 $(x,y) \in e(T_2)$，使得交换 $(u,v)$ 和 $(x,y)$ 后 $T_1$ 和 $T_2$ 仍然是树。对所有 $(u,v)$ 输出构造。
>
> $n \le 2\times 10^5$，2 秒，2048 MB。

枚举 $(u,v)\in e(T_1)$，不妨设 $v$ 是较深的端点。将 $v$ 子树内节点染黑，子树外节点染白，只要在 $T_2$ 上找到 $u \leadsto v$ 树链上端点异色的边即可。

点的颜色可以在 $T_1$ 上 dsu on tree 维护。对 $T_2$ 树剖，线段树维护 01 序列，构造半群支持查询 `01` 子串存在性即可，复杂度 $O(n \log^2 n)$。

实现细节很多，考虑到应该没人想看，所以折叠了。

:::::info[赛时（？代码]
```cpp line-numbers
const int N = 2e5 + 5;
int n, ans[N];
vector<pair<int, int>> e1[N], e2[N];

namespace T2 {
    int col[N];
    int dn, fa[N], siz[N], dep[N], son[N], top[N], dfn[N], rev[N], eid[N];
    struct segtree {
        #define ls (rt << 1)
        #define rs (rt << 1 | 1)
        // int a[N];
        // void update(int u, int c) {a[u] = c;}
        // int ask(int l, int r) {
        //     for (int i = l; i < r; i++) if (a[i] ^ a[i+1]) return i;
        //     return -1;
        // }
        struct info {
            int cl, cr, pos;
            info(int a = 0, int b = 0, int c = -1) 
                : cl(a), cr(b), pos(c) {}
        } val[4*N];
        info merge(const info& a, const info& b, int m) {
            info x; x.cl = a.cl, x.cr = b.cr;
            if (a.pos != -1) x.pos = a.pos;
            else if (b.pos != -1) x.pos = b.pos;
            else if (a.cr ^ b.cl) x.pos = m;
            return x;
        }
        void update(int x, int c, int l = 1, int r = n, int rt = 1) {
            if (l == r) return val[rt] = info{c, c, -1}, void();
            int mid = (l + r) >> 1;
            if (x <= mid) update(x, c, l, mid, ls);
            else update(x, c, mid+1, r, rs);
            val[rt] = merge(val[ls], val[rs], mid);
        }
        info query(int tl, int tr, int l = 1, int r = n, int rt = 1) {
            if (tl <= l && r <= tr) return val[rt];
            int mid = (l + r) >> 1;
            if (tl <= mid && mid < tr)
                return merge(query(tl, tr, l, mid, ls), query(tl, tr, mid+1, r, rs), mid);
            return tl <= mid ? query(tl, tr, l, mid, ls) : query(tl, tr, mid+1, r, rs);
        }
        int ask(int l, int r) {return query(l, r).pos;}
    } T;
    void modify(int u, int c) {
        col[u] = c, T.update(dfn[u], c);
    }
    void dfs1(int u) {
        siz[u] = 1;
        for (auto [v, id] : e2[u]) if (v != fa[u]) {
            fa[v] = u, dep[v] = dep[u] + 1, eid[v] = id;
            dfs1(v), siz[u] += siz[v];
            if (siz[v] > siz[son[u]]) son[u] = v;
        }
    }
    void dfs2(int u, int t) {
        dfn[u] = ++dn, top[u] = t, rev[dn] = u;
        if (son[u]) dfs2(son[u], t);
        for (auto [v, id] : e2[u]) if (v != fa[u] && v != son[u]) dfs2(v, v);
    }
    int lca(int u, int v) {
        while (top[u] != top[v]) {
            if (dep[top[u]] < dep[top[v]]) swap(u, v);
            u = fa[top[u]];
        } return dep[u] < dep[v] ? u : v;
    }
    int solve(int u, int v) {
        int p = lca(u, v);
        auto check = [&](int x) -> bool {
            if (col[x] == col[fa[x]]) return false;
            if (x == p) return false;
            return true;
        };
        while (top[u] != top[v]) {
            if (dep[top[u]] < dep[top[v]]) swap(u, v);
            // [dfn[top[u]], dfn[u]]
            // mdebug(top[u], u);
            int k = T.ask(dfn[top[u]], dfn[u]);
            if (k != -1) {
                if (check(rev[k])) return eid[rev[k]];
                if (check(rev[k+1])) return eid[rev[k+1]];
            }
            if (check(top[u])) return eid[top[u]];
            u = fa[top[u]];
        }
        // mdebug(u, v);
        if (dfn[u] > dfn[v]) swap(u, v);
        int k = T.ask(dfn[u], dfn[v]);
        // assert(k != -1);
        if (check(rev[k])) return eid[rev[k]];
        if (check(rev[k+1])) return eid[rev[k+1]];
        // assert(0);
        return -1;
    }
}

namespace T1 {
    int dn, fa[N], siz[N], son[N], dfn[N], seq[N];
    void dfs1(int u) {
        siz[u] = 1, dfn[u] = ++dn, seq[dn] = u;
        for (auto [v, id] : e1[u]) if (v != fa[u]) {
            fa[v] = u, dfs1(v), siz[u] += siz[v];
            if (siz[v] > siz[son[u]]) son[u] = v;
        }
    }
    void dfs2(int u) {
        for (auto [v, id] : e1[u]) if (v != fa[u] && v != son[u]) {
            dfs2(v);
            // for (int i = dfn[v]; i < dfn[v] + siz[v]; i++) T2::modify(seq[i], 1);
            ans[id] = T2::solve(u, v);
            for (int i = dfn[v]; i < dfn[v] + siz[v]; i++) T2::modify(seq[i], 0);
        }
        for (auto [v, id] : e1[u]) if (v == son[u]) {
            dfs2(v);
            ans[id] = T2::solve(u, v);
        }
        for (auto [v, id] : e1[u]) if (v != fa[u] && v != son[u]) 
            for (int i = dfn[v]; i < dfn[v] + siz[v]; i++) T2::modify(seq[i], 1);
        T2::modify(u, 1);
    }
}

void _main() {
    cin >> n;
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        e1[u].pb(v, i), e1[v].pb(u, i);
    }
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        e2[u].pb(v, i), e2[v].pb(u, i);
    }
    T2::dfs1(1), T2::dfs2(1, 1);
    T1::dfs1(1), T1::dfs2(1);
    for (int i = 1; i < n; i++) cout << ans[i] << '\n';
} 
```
:::::
