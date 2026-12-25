[Blog](https://www.cnblogs.com/zhr0102/p/19161439)

好题。赛时只打了链的部分分，想了一车扫描线怎么维护这东西，结果链的点还挂了 4pts（？

先观察 $f(l, r)$ 的性质，考虑一个常见的**支配对**技巧：**固定左 / 右端点**，研究另一个端点移动到什么位置的时候贡献改变。

本题中可以发现，当左右端点 $l, r$ 其中有任意一个**不是连通块内的叶子节点**的时候，我一定可以右移 $l$ 或者左移 $r$，使得连通块不变。

由此我们可以先计算出每个左端点的**支配区间**，具体而言，定义 $pr_l$ 表示 $[l, n]$ 内最小的 $r$ 使得 $l$ 不是 $f(l, r)$ 的叶子。对称地，定义 $pl_r$ 表示 $[1, r]$ 内最大的 $l$ 使得 $r$ 不是 $f(l, r)$ 的叶子。

**一个区间能支配其他区间，当且仅当 $\bm{pr_l \ge r, pl_r \le l}$。**

我们考虑求解 $pl, pr$。以 $pr$ 为例，一个节点不是叶子节点，至少要存在两颗子树拥有在 $[l, r]$ 内的节点。因此我们需要查询 $u$ 的所有子树、以及 $u$ 的父亲部分的树内节点编号 $\ge u$ 的最小值，这些值中的**次小值**即为 $pr_u$ 的值。

这个可以把树拍在 **DFS 序**上，对于子树的查询是简单的，而对于父亲所在树的查询可以分两部分实现：**查询 $\bm{[1, dfn_{u} - 1]}$、和查询 $\bm{[out_u + 1, n]}$ 中 $\bm{\ge u}$ 的最小值**。有两种维护方法，一个是直接上**可持久化线段树**，另一个是**从 $\bm n$ 到 $\bm 1$ 将点加入序列中**，这样只用普通线段树就能维护 $\ge u$ 的最小值。



由此问题就被转化为了一个直接上数据结构的扫描线问题。我们先**将询问离线**下来，挂在每个 $r$ 上。然后考虑对 $r$ 扫描线，用数据结构**维护合法的 $\bm l$ 值**。设 $a_l$ 表示当前的 $l$ 是否满足 $pr_l \ge r$，$sum$ 序列表示 $a$ 序列的**历史和**。发现我们要维护下面三种操作：
- 单点修改，将不满足 $pr_l \ge r$ 的 $a$ 赋值为 $0$，将新的合法位置置为 $1$。
- 区间加历史和：对于所有的 $l\le i \le r$，进行 $sum_{i}\overset{+}\leftarrow a_i$ 的操作。
- 区间查询历史和：查询 $\sum\limits_{i = l}^r sum_i$。

显然我们可以用历史和线段树维护这个扫描线。时间复杂度为 $O((n + q)\log n)$。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc (p << 1)
#define rc ((p << 1) | 1)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ldb;
using pi = pair<int, int>;
const int N = 500005, inf = 0x3f3f3f3f;
int n, q, pr[N], pl[N], dfn[N], rx[N], idx, fa[N];
void chkmn(int &x, int &y, int v)
{
    if(v <= x)
    {
        y = x;
        x = v;
    }
    else if(v <= y)
        y = v;
}
void chkmx(int &x, int &y, int v)
{
    if(v >= x)
    {
        y = x;
        x = v;
    }
    else if(v >= y)
        y = v;
}
vector<int> g[N];
void dfs(int u, int father)
{
    fa[u] = father;
    dfn[u] = ++idx;
    for(auto v : g[u])
    {
        if(v == fa[u]) continue;
        dfs(v, u);
    }
    rx[u] = idx;
}
struct Node1{
    int l, r, mn, mx;
};
struct Segtree1{
    Node1 tr[4 * N];
    void pushup(Node1 &p, Node1 ls, Node1 rs)
    {
        p.mn = min(ls.mn, rs.mn);
        p.mx = max(ls.mx, rs.mx);
    }
    void build(int p, int ln, int rn)
    {
        tr[p] = {ln, rn, inf, -inf};
        if(ln == rn) return;
        int mid = (ln + rn) >> 1;
        build(lc, ln, mid);
        build(rc, mid + 1, rn);
        pushup(tr[p], tr[lc], tr[rc]);
    }
    void update(int p, int pos, int v)
    {
        if(tr[p].l == pos && tr[p].r == pos)
        {
            tr[p].mn = tr[p].mx = v;
            return;
        }
        int mid = (tr[p].l + tr[p].r) >> 1;
        if(pos <= mid) update(lc, pos, v);
        else update(rc, pos, v);
        pushup(tr[p], tr[lc], tr[rc]);
    }
    Node1 query(int p, int ln, int rn)
    {
        if(ln <= tr[p].l && tr[p].r <= rn) return tr[p];
        int mid = (tr[p].l + tr[p].r) >> 1;
        if(rn <= mid) return query(lc, ln, rn);
        if(ln >= mid + 1) return query(rc, ln, rn);
        Node1 tmp;
        pushup(tmp, query(lc, ln, rn), query(rc, ln, rn));
        return tmp;
    }
}tr1;
ll ans[N];
struct Node2{
    int l, r;
    ll sm, hsm, tag;
};
struct Segtree2{
    Node2 tr[4 * N];
    void pushup(int p)
    {
        tr[p].sm = tr[lc].sm + tr[rc].sm;
        tr[p].hsm = tr[lc].hsm + tr[rc].hsm;
    }
    void pushdown(int p)
    {
        if(tr[p].tag)
        {
            tr[lc].tag += tr[p].tag;
            tr[rc].tag += tr[p].tag;
            tr[lc].sm += tr[lc].hsm * tr[p].tag;
            tr[rc].sm += tr[rc].hsm * tr[p].tag;
        }
        tr[p].tag = 0;
    }
    void build(int p, int ln, int rn)
    {
        tr[p] = {ln, rn, 0, 0, 0};
        if(ln == rn) return;
        int mid = (ln + rn) >> 1;
        build(lc, ln, mid);
        build(rc, mid + 1, rn);
        pushup(p);
    }
    ll query(int p, int ln, int rn)
    {
        if(ln <= tr[p].l && tr[p].r <= rn) return tr[p].sm;
        pushdown(p);
        int mid = (tr[p].l + tr[p].r) >> 1;
        if(rn <= mid) return query(lc, ln, rn);
        if(ln >= mid + 1) return query(rc, ln, rn);
        return query(lc, ln, rn) + query(rc, ln, rn);
    }
    void update(int p, int ln, int rn, ll v)
    {
        if(ln <= tr[p].l && tr[p].r <= rn)
        {
            tr[p].sm += tr[p].hsm * v;
            tr[p].tag += v;
            return;
        }
        pushdown(p);
        int mid = (tr[p].l + tr[p].r) >> 1;
        if(ln <= mid) update(lc, ln, rn, v);
        if(rn >= mid + 1) update(rc, ln, rn, v);
        pushup(p);
    }
    void update_h(int p, int pos, int v)
    {
        if(tr[p].l == pos && tr[p].r == pos)
        {
            tr[p].hsm = v;
            return;
        }
        int mid = (tr[p].l + tr[p].r) >> 1;
        pushdown(p);
        if(pos <= mid) update_h(lc, pos, v);
        else update_h(rc, pos, v);
        pushup(p);
    }
}tr2;
struct Que{
    int l, r, id;
};
vector<Que> Ques[N];
vector<int> Del[N];
int main()
{
    // freopen("P14380.in", "r", stdin);
    // freopen("P14380.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> q;
    for(int i = 1; i < n; i++)
    {
        int u, v;
        cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs(1, 0);
    tr1.build(1, 1, n);
    for(int i = n; i >= 1; i--)
    {
        int mn1 = inf, mn2 = inf;
        int tmn1 = inf, tmn2 = inf;
        chkmn(tmn1, tmn2, tr1.query(1, 1, dfn[i]).mn);
        int mxt = dfn[i];
        for(auto v : g[i])
        {
            if(v == fa[i]) continue;
            chkmn(mn1, mn2, tr1.query(1, dfn[v], rx[v]).mn);
            mxt = max(mxt, rx[v]);
        }
        if(mxt + 1 <= n) chkmn(tmn1, tmn2, tr1.query(1, mxt + 1, n).mn);
        chkmn(mn1, mn2, tmn1);
        pr[i] = mn2;
        tr1.update(1, dfn[i], i);
    }
    tr1.build(1, 1, n);
    for(int i = 1; i <= n; i++)
    {
        int mx1 = -inf, mx2 = -inf;
        int tmx1 = -inf, tmx2 = -inf;
        chkmx(tmx1, tmx2, tr1.query(1, 1, dfn[i]).mx);
        int mxt = dfn[i];
        for(auto v : g[i])
        {
            if(v == fa[i]) continue;
            chkmx(mx1, mx2, tr1.query(1, dfn[v], rx[v]).mx);
            mxt = max(mxt, rx[v]);
        }
        if(mxt + 1 <= n) chkmx(tmx1, tmx2, tr1.query(1, mxt + 1, n).mx);
        chkmx(mx1, mx2, tmx1);        
        pl[i] = mx2;
        tr1.update(1, dfn[i], i);
    }
    for(int i = 1; i <= q; i++)
    {
        int l, r;
        cin >> l >> r;
        Ques[r].push_back({l, r, i});
    }
    tr2.build(1, 1, n);
    for(int i = 1; i <= n; i++)
    {
        tr2.update_h(1, i, 1);
        if(pr[i] <= n) Del[pr[i]].push_back(i);
        for(auto del : Del[i])
            tr2.update_h(1, del, 0);
        tr2.update(1, max(1, pl[i] + 1), i, 1);
        for(auto que : Ques[i])
        {
            int l = que.l, r = que.r, id = que.id;
            ans[id] = tr2.query(1, l, r);
        }
    }
    for(int i = 1; i <= q; i++) cout << ans[i] << "\n";
    return 0;
}
```
