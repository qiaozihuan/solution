首先，树上的路径操作加树的结构不会变，很容易想到树链剖分。

这么说，前四个操作都很好做，可是第五个呢？对平衡树很了解的朋友知道，对于一个链状数据结构，反转一段的数据可以用平衡树做。

具体的，我们可以新增一种懒标记，意思是反转。具体操作：先完整的切下操作区间，打上标记。每次打上标记，就交换这个区间的根节点的左右儿子。

恰好，平衡树又能做到线段树的功能。

考虑我们用数据结构维护这颗树的时候，不用线段树，而用平衡树。前四种操作正常做，第五种操作，在 lca 中切下所有要操作的区间，按照路径顺序拼在一起，再整体打上一个懒标记，再逐个切回去。这样，就没问题了。

注意，这里面两次修改操作的特殊性质（起点一定在终点到给定的 $r$ 点的路径上），若把 $r$ 点当成根做，就可以大大简短代码量。

单次操作时间复杂度 $\Theta(\log^2n)$，总复杂度 $\Theta(n+m\log^2n）$。

代码：
```cpp
#include <iostream>
#include <vector>
#include <random>
#include <string>
using ll = long long;

const int N = 50005;
std::mt19937 mt(114514);

struct Tree {
    std::vector<int> g[N];
    int fa[N], sz[N], hs[N], lt[N], d[N], wz[N], p;

    void addedge(int u, int v) { g[u].push_back(v), g[v].push_back(u); }
    void dfs1(int u, int pa)
    {
        fa[u] = pa, d[u] = d[pa] + 1, sz[u] = 1;
        for(int to : g[u]) {
            if(to == pa) continue;
            dfs1(to, u), sz[u] += sz[to];
            if(sz[to] >= sz[hs[u]]) hs[u] = to;
        }
    }
    void dfs2(int u, int hd)
    {
        lt[u] = hd, wz[u] = ++p;
        if(hs[u]) {
            dfs2(hs[u], hd);
            for(int to : g[u]) {
                if(to == fa[u] || to == hs[u]) continue;
                dfs2(to, to);
            }
        }
    }
} g;
struct Node {
    Node *sn[2];
    ll sm, a, mx, mn, ad;
    int xz, sz;
    unsigned long h;

	operator bool();
    void tag_add(ll w) { if(!*this) a += w, mx += w, mn += w, sm += sz * w, ad += w; }
    void tag_xz() { if(!*this) xz ^= 1, std::swap(sn[0], sn[1]); }
    void up()
    {
        sz = sn[0]->sz + sn[1]->sz + 1;
        sm = sn[0]->sm + sn[1]->sm + a;
        mx = std::max(std::max(sn[0]->mx, sn[1]->mx), a);
        mn = std::min(std::min(sn[0]->mn, sn[1]->mn), a);
    }
    void down()
    {
        sn[0]->tag_add(ad), sn[1]->tag_add(ad), ad = 0;
        if(xz) sn[0]->tag_xz(), sn[1]->tag_xz(), xz = 0;
    }
} p[N], *rt = p, *nil = p;
Node::operator bool() { return this == nil; }
struct Pair {
    Node *d0, *d1;
    auto& operator[](int idx) { return idx ? d1 : d0; }
    void operator()(Node *&a, Node *&b) { a = d0, b = d1; }
};
struct Treap {
    int stl[N], str[N];

    Pair cut(Node *v, int k)
    {
        if(*v) return { nil, nil };
        v->down();
        int d = k - v->sn[0]->sz - 1;
        bool c = d >= 0;
        Pair t = cut(v->sn[c], c ? d : k);
        v->sn[c] = t[!c];
        (t[!c] = v)->up();
        return t;
    }
    Node* link(Pair t)
    {
        Node *a, *b;
        t(a, b);
        if(*a || *b) return *a ? b : a;
        bool c = a->h < b->h;
        (a = t[c])->down();
        t[c] = t[c]->sn[!c];
        a->sn[!c] = link(t);
        a->up();
        return a;
    }
    void bd(int n)
    {
		nil->mn = 1e18;
        for(int i = 1; i <= n; ++i) {
            p[i] = { { nil, nil }, 0, 0, 0, 0, 0, 0, 1, mt() };
            rt = link({ rt, &p[i] });
        }
    }
    void add(int L, int R, ll w)
    {
        Node *rtl, *ya, *rtr;
        cut(rt, R)(rtl, rtr);
        cut(rtl, L - 1)(rtl, ya);
        ya->tag_add(w);
        rtl = link({ rtl, ya });
        rt = link({ rtl, rtr });
    }
    ll sum(int L, int R)
    {
        Node *rtl, *ya, *rtr;
        cut(rt, R)(rtl, rtr);
        cut(rtl, L - 1)(rtl, ya);
        ll ans = ya->sm;
        rtl = link({ rtl, ya });
        rt = link({ rtl, rtr });
        return ans;
    }
    ll max(int L, int R)
    {
        Node *rtl, *ya, *rtr;
        cut(rt, R)(rtl, rtr);
        cut(rtl, L - 1)(rtl, ya);
        ll ans = ya->mx;
        rtl = link({ rtl, ya });
        rt = link({ rtl, rtr });
        return ans;
    }
    ll min(int L, int R)
    {
        Node *rtl, *ya, *rtr;
        cut(rt, R)(rtl, rtr);
        cut(rtl, L - 1)(rtl, ya);
        ll ans = ya->mn;
        rtl = link({ rtl, ya });
        rt = link({ rtl, rtr });
        return ans;
    }
    void upd_add(int u, int v, ll w)
    {
        if(g.d[u] < g.d[v]) std::swap(u, v);
        while(g.lt[u] != g.lt[v]) {
            add(g.wz[g.lt[u]], g.wz[u], w);
            u = g.fa[g.lt[u]];
        }
        add(g.wz[v], g.wz[u], w);
    }
    ll que_sum(int u, int v)
    {
        ll ans = 0;
        while(g.lt[u] != g.lt[v]) {
            if(g.d[g.lt[u]] < g.d[g.lt[v]]) std::swap(u, v);
            ans += sum(g.wz[g.lt[u]], g.wz[u]);
            u = g.fa[g.lt[u]];
        }
        return ans + sum(std::min(g.wz[u], g.wz[v]), std::max(g.wz[u], g.wz[v]));
    }
    ll que_max(int u, int v)
    {
        ll ans = 0;
        while(g.lt[u] != g.lt[v]) {
            if(g.d[g.lt[u]] < g.d[g.lt[v]]) std::swap(u, v);
            ans = std::max(ans, max(g.wz[g.lt[u]], g.wz[u]));
            u = g.fa[g.lt[u]];
        }
        return std::max(ans, max(std::min(g.wz[u], g.wz[v]), std::max(g.wz[u], g.wz[v])));
    }
    ll que_min(int u, int v)
    {
        ll ans = 1e18;
        while(g.lt[u] != g.lt[v]) {
            if(g.d[g.lt[u]] < g.d[g.lt[v]]) std::swap(u, v);
            ans = std::min(ans, min(g.wz[g.lt[u]], g.wz[u]));
            u = g.fa[g.lt[u]];
        }
        return std::min(ans, min(std::min(g.wz[u], g.wz[v]), std::max(g.wz[u], g.wz[v])));
    }
    void upd_inv(int u, int v)
    {
        int t = 0;
        Node *cc = nil, *rtl, *ya, *rtr;
        if(g.d[u] < g.d[v]) std::swap(u, v);
        while(g.lt[u] != g.lt[v]) {
            ++t;
            stl[t] = g.wz[g.lt[u]], str[t] = g.wz[u];
            cut(rt, str[t])(rtl, rtr);
            cut(rtl, stl[t] - 1)(rtl, ya);
            cc = link({ ya, cc });
            rt = link({ rtl, rtr });
			u = g.fa[g.lt[u]];
        }
        ++t;
        stl[t] = g.wz[v], str[t] = g.wz[u];
        cut(rt, str[t])(rtl, rtr);
        cut(rtl, stl[t] - 1)(rtl, ya);
        cc = link({ ya, cc });
        rt = link({ rtl, rtr });
        cc->tag_xz();
        while(t) {
            cut(cc, str[t] - stl[t] + 1)(ya, cc);
            cut(rt, stl[t] - 1)(rtl, rtr);
            rtl = link({ rtl, ya });
            rt = link({ rtl, rtr });
            --t;
        }
    }
} tr;

int n, q, r;

int main()
{
    std::cin >> n >> q >> r;
    for(int i = 1, u, v; i < n; ++i) std::cin >> u >> v, g.addedge(u, v);
    g.dfs1(r, 0), g.dfs2(r, r), tr.bd(n);
    std::string op;
    int u, v;
    ll w;
    while(q--) {
        std::cin >> op >> u >> v;
        if(op == "Increase") std::cin >> w, tr.upd_add(u, v, w);
        if(op == "Sum") std::cout << tr.que_sum(u, v) << '\n';
        if(op == "Major") std::cout << tr.que_max(u, v) << '\n';
        if(op == "Minor") std::cout << tr.que_min(u, v) << '\n';
        if(op == "Invert") tr.upd_inv(u, v);
    }
}
```
