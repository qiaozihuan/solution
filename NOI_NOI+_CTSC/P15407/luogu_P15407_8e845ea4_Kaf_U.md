动态带权重心，带链修子树修。

---

这个题如果你观察过其他题解能够发现，在得知了重心的相关结论后解法就几句话，套一车数据结构板子就过了。但是这个结论小众独特，所以你可以将本文看作补充说明。

约定 $G(u)$ 为点 $u$ 的子树内点集，$S$ 为当前树上全局权值和。

我们有结论：

- 带权树上的重心是最深的满足 $\displaystyle\sum_{v\in G(u)}w_v\ge \dfrac{S}{2}$ 的点 $u$。

- 对于 DFS 序序列 $\{\operatorname{dfn}_i\}$ 和其对应的编号 $\{\operatorname{idfn}_{\operatorname{dfn}_i}=i\}$，设满足 $\displaystyle\sum_{1\le i\le x}w_{\operatorname{idfn}_i}\ge\dfrac{S}{2}$ 且最小的 DFS 序号 $x$ 对应的点为 $u=\operatorname{idfn}_x$，则重心一定位于 $u$ 到根的路径上。

符号看着非常难受，简单描述结论。第一即重心为子树权值和（下文用 $W(u\in[1,n])$ 指代这个值）大于等于全局权值和一半的最深点，若相等则有两个。第二个结论中的点 $u$ 即第一个满足 DFS 序上的权值前缀和 $\ge \dfrac{S}{2}$ 的点。

结论 1 确实是重心经典，此处感性证明：如果选定的点最深但子树和不超过总和一半，那么非子树部分就会超过一半；如果子树和超过一半但不是最深，说明其存在一个儿子的子树和也超过总和一半（否则这个点就是最深了）。二者均不满足性质。

有关结论 2，我学习了一个简单的证明。

> 做过子树有关题目的同学们都知道，子树内的 DFS
 序连续。在有 DFS 序序列的情况下点 $u$ 的子树 DFS 序范围为 $[\operatorname{dfn}_u,\operatorname{dfn}_u+\operatorname{siz}_u-1]$，其中 $\operatorname{siz}_u=|G(u)|$ 即子树大小。
>
> 所以有快速判断某个点 $v$ 是否在点 $u$ 的子树内的方法，即判断是否有 $\operatorname{dfn}_u\le\operatorname{dfn}_v\le\operatorname{dfn}_u+\operatorname{siz}_u-1$。

对于在 DFS 序上第一个满足前缀和 $\ge\dfrac{S}{2}$ 的点 $u$，对于它后面的位置的**后缀和**一定都 $<\dfrac{S}{2}$，由于某个点子树内的点 DFS
 序一定不会超过其本身的 DFS 序，并且重心的子树和也一定大于总和一半，所以重心的 DFS 序不可能在 $u$ 的 DFS 序之后，否则算上其整个后缀和也不满足性质。
 
 又因为 $u$ 是第一个前缀大于一半的点，就算令 $1$ 为重心也一定会选到 $u$ 在子树中，即 $\displaystyle\sum_{1\le i\le u}w_{\operatorname{idfn}_i}\le\dfrac{S}{2}$，故重心子树的 DFS 序上界一定位于 $\operatorname{dfn}_u$ 之后。

综上，设重心为 $c$ 则一定有 $u\in[\operatorname{dfn}_c,\operatorname{dfn}_c+\operatorname{siz}_c-1]$，故 $u$ 一定在重心的子树中。

---

感觉说了一车很显然的话，说不定只是我的理解能力人类倒数…？

总之得知结论以后即得做法，树剖拍序列后线段树维护 DFS 序区间权值和，支持线段树二分查找第一个前缀和大于总和一半的位置，以及在得到该点后用树上倍增找到最深的子树和满足条件的点即可。若上面推导过程中的不等号取到等了说明有两个重心，再输出其父亲即可。

::::info[Code]
```cpp
#include <bits/stdc++.h>
#define break ({break;})
#define continue ({continue;})
#define return(kafu) ({return kafu;})

using namespace std;
typedef long long i64;
typedef double f16;
typedef pair <int, int> pii;

const int N = 1e5 + 10, LGN = 20;
int fa[N], siz[N], hev[N], top[N], dfn[N], d2i[N], dcnt;
int n, q, a[N], gfa[N][LGN + 5];
vector <int> g[N];

struct sgt
{
    struct node { int l, r; i64 sum; };
    node tr[N << 2]; i64 at[N << 2];

    #define ls(i) ((i) << 1)
    #define rs(i) ((i) << 1 | 1)
    #define len(i) (tr[i].r - tr[i].l + 1)
    #define mid(i) (tr[i].l + ((len (i) - 1) >> 1))

    void update (int u) { tr[u].sum = tr[ls (u)].sum + tr[rs (u)].sum; }

    void spread (int u)
    {
        tr[ls (u)].sum += at[u] * len (ls (u));
        tr[rs (u)].sum += at[u] * len (rs (u));
        at[ls (u)] += at[u], at[rs (u)] += at[u];
        at[u] = 0;
    }

    void build (int u, int l, int r)
    {
        tr[u].l = l, tr[u].r = r; at[u] = 0;
        if (l == r) return tr[u].sum = a[d2i[l]], void ();
        int m = mid (u); build (ls (u), l, m), build (rs (u), m + 1, r);
        update (u);
    }

    void modify (int u, int L, int R, i64 c)
    {
        if (L <= tr[u].l && tr[u].r <= R)
            return tr[u].sum += c * len (u), at[u] += c, void ();
        spread (u); int m = mid (u);
        if (m >= L) modify (ls (u), L, R, c);
        if (m < R) modify (rs (u), L, R, c);
        update (u);
    }

    i64 query (int u, int L, int R)
    {
        if (L <= tr[u].l && tr[u].r <= R) return tr[u].sum;
        spread (u); int m = mid (u); i64 res = 0;
        if (m >= L) res += query (ls (u), L, R);
        if (m < R) res += query (rs (u), L, R);
        return res;
    }

    int search (int u, i64 s, i64 lim)
    // s : Current Prefix Sum || lim : Limit All-Node Sum
    {
        if (tr[u].l == tr[u].r) return d2i[tr[u].l];
        spread (u); int m = mid (u);
        if ((s + tr[ls (u)].sum << 1) > lim)
            return search (ls (u), s, lim);
        return search (rs (u), s + tr[ls (u)].sum, lim);
    }
}; sgt t;

void dfs1 (int u, int f)
{
    fa[u] = gfa[u][0] = f, siz[u] = 1;
    for (int i = 1; i <= LGN; i ++)
        gfa[u][i] = gfa[gfa[u][i - 1]][i - 1];
    fa[u] = f, siz[u] = 1;
    for (int v : g[u])
    {
        if (v == f) continue;
        dfs1 (v, u), siz[u] += siz[v];
        if (siz[v] > siz[hev[u]]) hev[u] = v;
    }
}

void dfs2 (int u, int f)
{
    dfn[u] = ++ dcnt, d2i[dcnt] = u;
    if (hev[u]) top[hev[u]] = top[u], dfs2 (hev[u], u);
    for (int v : g[u])
        if (v != f && v != hev[u]) top[v] = v, dfs2 (v, u);
}

void modify_path (int u, int v, i64 c)
{
    while (top[u] != top[v])
    {
        if (dfn[u] < dfn[v]) swap (u, v);
        t.modify (1, dfn[top[u]], dfn[u], c), u = fa[top[u]];
    }
    if (dfn[u] > dfn[v]) swap (u, v);
    t.modify (1, dfn[u], dfn[v], c);
}

#define subsum(x) t.query (1, dfn[x], dfn[x] + siz[x] - 1)
int jump (int u, i64 lim)
{
    if ((subsum (u) << 1) >= lim) return u;
    for (int i = LGN; ~i; i --)
    {
        if (!gfa[u][i]) continue;
        if ((subsum (gfa[u][i]) << 1) < lim) u = gfa[u][i];
    }
    return fa[u];
}

void Solve ()
{
    cin >> n >> q;
    for (int i = 1; i <= n; i ++)
    {
        cin >> a[i], hev[i] = 0;
        if (g[i].size ()) g[i].clear ();
        memset (gfa[i], 0, sizeof (gfa[i]));
    }
    for (int i = 1, u, v; i < n; i ++)
        cin >> u >> v, g[u].push_back (v), g[v].push_back (u);
    top[1] = 1, dcnt = 0, dfs1 (1, 0), dfs2 (1, 0);
    t.build (1, 1, n);
    while (q --)
    {
        int op, u, v; i64 c; cin >> op >> u;
        if (op == 1) cin >> v >> c, modify_path (u, v, c);
        else cin >> c, t.modify (1, dfn[u], dfn[u] + siz[u] - 1, c);
        i64 lim = t.tr[1].sum; int cen = jump (t.search (1, 0, lim), lim);
        if (subsum (cen) << 1 == lim)
            cout << min (cen, fa[cen]) << ' ' << max (cen, fa[cen]) << '\n';
        else cout << cen << '\n';
    }
}

int main ()
{
    cin.tie (0) -> sync_with_stdio (0);
    int T; cin >> T;
    while (T --) Solve ();
    return 0;
}
```
::::
