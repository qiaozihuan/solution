> 给定 $n$ 条线段 $[l_i,r_i]$，第 $i$ 条线段的权值为 $(a_i,b_i)$。
>
> 构造无向图 $G$，对所有 $1 \le i<j \le n$，若 $[l_i,r_i] \cap [l_j,r_j ]\ne \varnothing$，则连边 $(i,j)$，边权为 $a_i+a_j+|b_i-b_j|$。求 $G$ 最小生成树边权和，或报告 $G$ 不连通。
>
> 多测，$\sum n \le 10^5$，5 秒，512 MB。

考虑优化 Boruvka 寻找最小边的过程。设第 $i$ 个顶点所属的连通块为 $c_i$，则我们要对每个 $i$ 找到一个 $j$ 满足：

- $[l_i,r_i] \cap [l_j,r_j ]\ne \varnothing$。
- $c_i \ne c_j$。
- $a_i+a_j+|b_i-b_j|$ 最小。

注意到 [AT_cf17_final_j](https://www.luogu.com.cn/problem/AT_cf17_final_j) 的 trick，我们同时记录最小值和次小值，并钦定二者对应的 $c_i$ 不同。这样就能去掉 $c_i \ne c_j$ 的限制。

接下来，尝试对绝对值分类讨论。这里以 $b_i \le b_j$ 为例，限制为：

- $[l_i,r_i] \cap [l_j,r_j ]\ne \varnothing$。
- $b_i \le b_j$。
- $a_i+a_j+b_j-b_i$ 最小，即 $a_j+b_j$ 最小。

按 $b_i$ 降序排序，则 $j$ 是 $j \in [1,i)$ 中满足 $[l_i,r_i] \cap [l_j,r_j ]\ne \varnothing$ 且 $a_j+b_j$ 取 $\min$ 的 $j$。拆掉 $[l_i,r_i] \cap [l_j,r_j ]\ne \varnothing$ 就变成三维偏序，复杂度 3log 难以通过。

取巧的方法是，直接将 $a_j+b_j$ 的点权挂在 $[l_j,r_j]$ 上，查询求 $[l_i,r_i]$ 中权值的 $\min$。容易理解正确性。

用线段树维护即可，总复杂度 $O(n \log^2 n)$。

本题**极度卡常**。下面放的是被卡掉的代码，扔给 GPT5.6 卡过去的，有需要可以私信。

:::::info[代码]

```cpp line-numbers
const int N = 2e5 + 5, inf = 1e9;
int n, m, d[N], fa[N], sz[N];
int find(int x) {return x == fa[x] ? x : fa[x] = find(fa[x]);}
bool unite(int x, int y) {
    x = find(x), y = find(y);
    if (x == y) return false;
    if (sz[x] > sz[y]) swap(x, y);
    return fa[x] = y, sz[y] += sz[x], true; 
}
struct seg {
    int l, r, a, b, id;
} a[N];

using info = pair<int, int>;
struct node {
    info a, b; int c;
    node() : a(inf, -1), b(inf, -1), c(-1) {}
    node(int w, int id) : a(w, id), b(inf, -1), c(find(id)) {}
};
const node I{};
node operator+ (const node& x, const node& y) {
    if (x.a.se == -1) return y;
    if (y.a.se == -1) return x;
    node z;
    if (x.c == y.c) z.a = min(x.a, y.a), z.b = min(x.b, y.b), z.c = x.c;
    else if (x.a <= y.a) z.a = x.a, z.b = min(x.b, y.a), z.c = x.c;
    else z.a = y.a, z.b = min(y.b, x.a), z.c = y.c;
    return z;
}
node& operator+= (node& x, const node& y) {return x = x + y;}
info out[N];

struct segtree {
    #define ls (rt << 1)
    #define rs (rt << 1 | 1)
    node val[4*N], tag[4*N];
    void pushup(int rt) {val[rt] = val[ls] + val[rs] + tag[rt];}
    void build(int l = 1, int r = m, int rt = 1) {
        val[rt] = tag[rt] = I;
        if (l == r) return;
        int mid = (l + r) >> 1;
        build(l, mid, ls), build(mid + 1, r, rs);
    }
    void update(int tl, int tr, const node& c, int l = 1, int r = m, int rt = 1) {
        if (tl <= l && r <= tr) return val[rt] += c, tag[rt] += c, void();
        int mid = (l + r) >> 1; 
        if (tl <= mid) update(tl, tr, c, l, mid, ls);
        if (tr > mid) update(tl, tr, c, mid + 1, r, rs);
        pushup(rt);
    }
    node ask(int tl, int tr, int l = 1, int r = m, int rt = 1) {
        if (tl <= l && r <= tr) return val[rt];
        int mid = (l + r) >> 1; node res = tag[rt];
        if (tl <= mid) res += ask(tl, tr, l, mid, ls);
        if (tr > mid) res += ask(tl, tr, mid + 1, r, rs);
        return res;
    }
} T;
 
void _main() {
    read(n), m = 0;
    for (int i = 1; i <= n; i++) {
        read(a[i].l, a[i].r, a[i].a, a[i].b), a[i].id = i;
        d[++m] = a[i].l, d[++m] = a[i].r;
    }
    sort(d + 1, d + m + 1), m = unique(d + 1, d + m + 1) - d - 1;
    for (int i = 1; i <= n; i++) {
        a[i].l = lower_bound(d + 1, d + m + 1, a[i].l) - d;
        a[i].r = lower_bound(d + 1, d + m + 1, a[i].r) - d;
    }
    sort(a + 1, a + n + 1, [](const seg& x, const seg& y) -> bool {
        return x.b > y.b;
    });
    iota(fa + 1, fa + n + 1, 1), fill(sz + 1, sz + n + 1, 1);
    i64 res = 0;
    for (int cnt = 0; cnt < n-1; ) {
        fill(out + 1, out + n + 1, info{inf, -1});
        T.build();
        for (int i = 1; i <= n; i++) {
            node x = T.ask(a[i].l, a[i].r);
            if (x.a.se != -1) x.a.fi += a[i].a - a[i].b;
            if (x.b.se != -1) x.b.fi += a[i].a - a[i].b;
            chkmin(out[find(a[i].id)], x.c == find(a[i].id) ? x.b : x.a);
            T.update(a[i].l, a[i].r, node(a[i].a + a[i].b, a[i].id));
        }
        T.build();
        for (int i = n; i >= 1; i--) {
            node x = T.ask(a[i].l, a[i].r);
            x.a.fi += a[i].a + a[i].b, x.b.fi += a[i].a + a[i].b;
            chkmin(out[find(a[i].id)], x.c == find(a[i].id) ? x.b : x.a);
            T.update(a[i].l, a[i].r, node(a[i].a - a[i].b, a[i].id));
        }
        for (int u = 1; u <= n; u++) {
            if (u != find(u)) continue;
            if (out[u].se == -1) return cout << -1 << '\n', void();
            if (unite(u, out[u].se)) cnt++, res += out[u].fi;
        }
    }
    cout << res << '\n';
} 
```

:::::
