考虑 DP，得到这么一个式子：
$$f_i \gets ps_i + \max\limits_{j\in[i-k,i)\land f_j-cost(\max\limits_{l\in[j+1,i]}h_l)\ge0}f_j-ps_j-cost(\max\limits_{l\in[j+1,i]}h_l)$$
其中 $ps$ 为 $r$ 的前缀和，$cost(x)$ 为力量大于等于 $x$ 的剑价格最低是多少。

$cost$ 这一项可以用单调栈来维护，但是我们还要求 $f_j-cost(\max\limits_{l\in[j+1,i]}h_l)\ge0$，我们考虑维护区间 $f_j-cost(\max\limits_{l\in[j+1,i]}h_l)\ge0$ 的 $\min$，并且每次删除 $\min < 0$ 的区间，容易用线段树维护。由于删除一个点花费时间为 $\mathcal{O}(\log n)$。总时间复杂度 $\mathcal{O}(n\log n)$。
```cpp
namespace Loop1st {
int n, m, k, X, stk[N], top;
ll f[N], h[N], ps[N], mn[N], hs[N];
struct Sword {
    ll s, c;
    Sword(ll _s = 0, ll _c = 0): s(_s), c(_c) {}
    bool operator < (const Sword &A) const {
        return s < A.s;
    }
} a[N];
ll get(ll x) {
    int p = lower_bound(a + 1, a + m + 1, Sword(x, 0)) - a;
    return a[p].c;
}
struct SegTree {
    #define ls (u << 1)
    #define rs (u << 1 | 1)
    #define mid ((l + r) >> 1)
    ll mx[N << 2], mn[N << 2], tag[N << 2];
    void addtag(int u, ll v) { mx[u] += v; mn[u] += v; tag[u] += v; }
    void pushup(int u) { mx[u] = max(mx[ls], mx[rs]); mn[u] = min(mn[ls], mn[rs]); }
    void pushdown(int u) { if (!tag[u]) return; addtag(ls, tag[u]); addtag(rs, tag[u]); tag[u] = 0; }
    void build(int l = 0, int r = n, int u = 1) {
        if (l == r) { mx[u] = -(1ll << 60); mn[u] = 1ll << 60; return ; }
        build(l, mid, ls); build(mid + 1, r, rs);
        pushup(u);
    }
    void add(int x, int y, ll v, bool ins = 0, int l = 0, int r = n, int u = 1) {
        if (x <= l && r <= y && !ins) { 
            addtag(u, v);
            return ;
        }
        if (l == r && ins) {
            mx[u] = v; mn[u] = v + ps[l];
            return ;
        }
        pushdown(u);
        if (x <= mid) add(x, y, v, ins, l, mid, ls);
        if (mid < y) add(x, y, v, ins, mid + 1, r, rs);
        pushup(u);
    }
    void del(int l = 0, int r = n, int u = 1) {
        if (mn[u] >= 0) return ;
        if (l == r) { mx[u] = -(1ll << 60); mn[u] = 1ll << 60; return ; }
        pushdown(u);
        del(l, mid, ls); del(mid + 1, r, rs);
        pushup(u);
    }
    ll ask(int x, int y, int l = 0, int r = n, int u = 1) {
        if (x <= l && r <= y) return mx[u];
        pushdown(u);
        ll res = -(1ll << 60);
        if (x <= mid) res = max(res, ask(x, y, l, mid, ls));
        if (mid < y) res = max(res, ask(x, y, mid + 1, r, rs));
        return res;
    }
} sgt;
void Main(int tc) {
    cin >> n >> m >> k >> X;
    for (int i = 1; i <= n; i++) cin >> h[i] >> ps[i], ps[i] += ps[i - 1];
    for (int i = 1; i <= m; i++) cin >> a[i].s >> a[i].c;
    a[++m] = {1ll << 60, 1ll << 60};
    sort(a + 1, a + m + 1);
    for (int i = m - 1; i; i--) a[i].c = min(a[i].c, a[i + 1].c);
    sgt.build();
    sgt.add(0, 0, X, 1);
    for (int i = 1; i <= n; i++) {
        int p = i - 1;
        sgt.add(i - 1, i - 1, -get(h[i]));
        while (top && hs[top] < h[i]) {
            sgt.add(stk[top], p - 1, get(hs[top]) - get(h[i]));
            p = stk[top];
            top--;
        }
        stk[++top] = p;
        hs[top] = h[i];
        sgt.del();
        f[i] = sgt.ask(max(i - k, 0), i - 1) + ps[i];
        sgt.add(i, i, f[i] - ps[i], 1);
    }
    cout << (f[n] >= 0 ? "Yes\n" : "No\n");
}

}
```
