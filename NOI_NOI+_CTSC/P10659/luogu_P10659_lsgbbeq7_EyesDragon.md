这道题似乎能用 LCT，所以我用树链剖分。

线段树不能翻转怎么办？ 把里面换成 FHQ Treap 就行了。

把路径上的段分开来翻转会 WA 飞，所以应该把要翻转的部分分裂出来，翻转完在放回原位置就行了。其他地方都好写。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 100010;
const long long INF = 2e18;

int n, m, r;
vector<int> G[MAXN];

struct FHQ_Treap {
    struct Node {
        int lson, rson, rnd, siz;
        long long val, sum, mn, mx, add_lazy;
        bool tag;
    } t[MAXN];
    
    int root, tot;

    inline void init() {
        root = tot = 0;
        t[0].lson = t[0].rson = 0; t[0].siz = 0;
        t[0].val = 0; t[0].sum = 0;
        t[0].mn = INF; t[0].mx = -INF;
        t[0].add_lazy = 0; t[0].tag = false;
    }

    inline int new_node(long long v) {
        int p = ++tot;
        t[p].lson = t[p].rson = 0;
        t[p].rnd = rand();
        t[p].siz = 1;
        t[p].val = t[p].sum = t[p].mn = t[p].mx = v;
        t[p].add_lazy = 0; t[p].tag = false;
        return p;
    }

    inline void push_up(int p) {
        if (!p) return;
        t[p].siz = t[t[p].lson].siz + 1 + t[t[p].rson].siz;
        t[p].sum = t[t[p].lson].sum + t[p].val + t[t[p].rson].sum;
        t[p].mn = min(t[p].val, min(t[t[p].lson].mn, t[t[p].rson].mn));
        t[p].mx = max(t[p].val, max(t[t[p].lson].mx, t[t[p].rson].mx));
    }

    inline void push_down(int p) {
        if (!p) return;
        if (t[p].tag) {
            t[p].tag = false;
            swap(t[p].lson, t[p].rson);
            if (t[p].lson) t[t[p].lson].tag ^= 1;
            if (t[p].rson) t[t[p].rson].tag ^= 1;
        }
        if (t[p].add_lazy != 0) {
            long long v = t[p].add_lazy;
            if (t[p].lson) {
                int l = t[p].lson;
                t[l].add_lazy += v;
                t[l].val += v;
                t[l].sum += (long long)t[l].siz * v;
                t[l].mn += v;
                t[l].mx += v;
            }
            if (t[p].rson) {
                int r = t[p].rson;
                t[r].add_lazy += v;
                t[r].val += v;
                t[r].sum += (long long)t[r].siz * v;
                t[r].mn += v;
                t[r].mx += v;
            }
            t[p].add_lazy = 0;
        }
    }

    void split(int p, int k, int &a, int &b) {
        if (!p) { a = b = 0; return; }
        push_down(p);
        if (k <= t[t[p].lson].siz) {
            b = p;
            split(t[p].lson, k, a, t[p].lson);
        } else {
            a = p;
            split(t[p].rson, k - t[t[p].lson].siz - 1, t[p].rson, b);
        }
        push_up(p);
    }

    void merge(int &p, int a, int b) {
        if (!a || !b) { p = a + b; return; }
        push_down(a); push_down(b);
        if (t[a].rnd < t[b].rnd) {
            p = a;
            merge(t[p].rson, t[p].rson, b);
        } else {
            p = b;
            merge(t[p].lson, a, t[p].lson);
        }
        push_up(p);
    }

    inline void update(int l, int r, long long v) {
        int a, b, c;
        split(root, r, b, c);
        split(b, l - 1, a, b);
        if (b) {
            t[b].add_lazy += v;
            t[b].val += v;
            t[b].sum += (long long)t[b].siz * v;
            t[b].mn += v;
            t[b].mx += v;
        }
        merge(b, a, b);
        merge(root, b, c);
    }

    inline long long query_sum(int l, int r) {
        int a, b, c;
        split(root, r, b, c);
        split(b, l - 1, a, b);
        long long ans = t[b].sum;
        merge(b, a, b);
        merge(root, b, c);
        return ans;
    }

    inline long long query_min(int l, int r) {
        int a, b, c;
        split(root, r, b, c);
        split(b, l - 1, a, b);
        long long ans = t[b].mn;
        merge(b, a, b);
        merge(root, b, c);
        return ans;
    }

    inline long long query_max(int l, int r) {
        int a, b, c;
        split(root, r, b, c);
        split(b, l - 1, a, b);
        long long ans = t[b].mx;
        merge(b, a, b);
        merge(root, b, c);
        return ans;
    }
} treap;

struct Shu_Pou {
    int fa[MAXN], dep[MAXN], son[MAXN], sz[MAXN], dfn[MAXN], top[MAXN], cnt;
    
    void dfs1(int u, int f) {
        fa[u] = f; dep[u] = dep[f] + 1; sz[u] = 1; son[u] = 0;
        for (int v : G[u]) {
            if (v == f) continue;
            dfs1(v, u);
            sz[u] += sz[v];
            if (sz[v] > sz[son[u]]) son[u] = v;
        }
    }
    
    void dfs2(int u, int tp) {
        top[u] = tp; dfn[u] = ++cnt;
        if (son[u]) dfs2(son[u], tp);
        for (int v : G[u]) {
            if (v != fa[u] && v != son[u]) dfs2(v, v);
        }
    }
    
    inline void update_add(int u, int v, long long w) {
        while (top[u] != top[v]) {
            if (dep[top[u]] < dep[top[v]]) swap(u, v);
            treap.update(dfn[top[u]], dfn[u], w);
            u = fa[top[u]];
        }
        if (dep[u] > dep[v]) swap(u, v);
        treap.update(dfn[u], dfn[v], w);
    }
    
    inline long long query_sum(int u, int v) {
        long long ans = 0;
        while (top[u] != top[v]) {
            if (dep[top[u]] < dep[top[v]]) swap(u, v);
            ans += treap.query_sum(dfn[top[u]], dfn[u]);
            u = fa[top[u]];
        }
        if (dep[u] > dep[v]) swap(u, v);
        ans += treap.query_sum(dfn[u], dfn[v]);
        return ans;
    }
    
    inline long long query_min(int u, int v) {
        long long ans = INF;
        while (top[u] != top[v]) {
            if (dep[top[u]] < dep[top[v]]) swap(u, v);
            ans = min(ans, treap.query_min(dfn[top[u]], dfn[u]));
            u = fa[top[u]];
        }
        if (dep[u] > dep[v]) swap(u, v);
        ans = min(ans, treap.query_min(dfn[u], dfn[v]));
        return ans;
    }
    
    inline long long query_max(int u, int v) {
        long long ans = -INF;
        while (top[u] != top[v]) {
            if (dep[top[u]] < dep[top[v]]) swap(u, v);
            ans = max(ans, treap.query_max(dfn[top[u]], dfn[u]));
            u = fa[top[u]];
        }
        if (dep[u] > dep[v]) swap(u, v);
        ans = max(ans, treap.query_max(dfn[u], dfn[v]));
        return ans;
    }
    
    inline void update_rev(int u, int v) {
        pair<int, int> segs[50005];
        int len = 0;
        while (top[u] != top[v]) {
            if (dep[top[u]] < dep[top[v]]) swap(u, v);
            segs[++len] = {dfn[top[u]], dfn[u]};
            u = fa[top[u]];
        }
        if (dep[u] > dep[v]) swap(u, v);
        segs[++len] = {dfn[u], dfn[v]};

        int a, b, c, offset = 0, new_root = 0;
        for (int i = len; i >= 1; i--) {
            int L = segs[i].first, R = segs[i].second;
            treap.split(treap.root, R - offset, a, c);
            treap.split(a, L - offset - 1, a, b);
            offset += treap.t[b].siz;
            treap.merge(new_root, new_root, b);
            treap.merge(treap.root, a, c);
        }
        if (new_root) treap.t[new_root].tag ^= 1;

        for (int i = len; i >= 1; i--) {
            int L = segs[i].first, R = segs[i].second;
            int seg_len = R - L + 1;
            treap.split(new_root, seg_len, b, new_root);
            treap.split(treap.root, L - 1, a, c);
            treap.merge(a, a, b);
            treap.merge(treap.root, a, c);
        }
    }
} Shu_Pou;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    srand(time(0) ^ 233);
    
    cin >> n >> m >> r;
    for (int i = 1; i < n; i++) {
        int u, v; cin >> u >> v;
        G[u].push_back(v); 
		G[v].push_back(u);
    }
    
    treap.init();
    Shu_Pou.dfs1(r, 0);
    Shu_Pou.dfs2(r, r);
    for (int i = 1; i <= n; i++) 
        treap.merge(treap.root, treap.root, treap.new_node(0));

    while (m--) {
        string op; int x, y; long long w;
        cin >> op >> x >> y;
        if (op == "Increase") {
            cin >> w;
            Shu_Pou.update_add(x, y, w);
        } else if (op == "Sum") {
            cout << Shu_Pou.query_sum(x, y) << '\n';
        } else if (op == "Major") {
            cout << Shu_Pou.query_max(x, y) << '\n';
        } else if (op == "Minor") {
            cout << Shu_Pou.query_min(x, y) << '\n';
        } else if (op == "Invert") {
            Shu_Pou.update_rev(x, y);
        }
    }
    return 0;
}
```
