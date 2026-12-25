upd：能过了。

剖剖剖。

---

题意简述：

给定一棵 $n$ 个点的有根树，根节点为 $1$，每个点有初始为 $0$ 的点权 $a_i$，每条边有边权。

现有两种操作：

- 给定 $x,y$，对于所有 $u\in s(x)$，令 $a_u\gets a_u+\operatorname{dist}(u,y)$，其中 $s(x)$ 表示以 $x$ 为根的子树内点集，$\operatorname{dist}(u,y)$ 表示路径 $u\leadsto y$ 的总长度。
  
- 给定 $x$，求 $\sum\limits_{u\in s(x)}a_u$。

---

可能是对已有题解的补充……

约定标记：$w_u$ 表示 $u\to \text{fa}_u$ 这条边的权。

题目让我们把一个子树里的所有点加上自身到某个指定点的距离，考虑对于一个点 $u$ 和其父节点 $\text{fa}_u$ 而言，若指定点 $v$ 在 $u$ 的子树内，则 $\text{fa}_u$ 相对于 $u$ 而言会多经过 $u\to \text{fa}_u$ 这条边，即 $a_{\text{fa}_u}$ 相对于 $a_u$ 多增加 $w_u$；反之则少增加 $w_u$。

$a_u$ 和 $a_{\text{fa}_u}$ 的增量只会相差一个 $w_u$，考虑树上差分。

设 $d_u=a_u-a_{\text{fa}_u}$，维护这个差分值，下面对操作分讨。

### 修改

对于给定的 $x,y$：

- $y$ 不在 $x$ 的子树内；

  对于所有不为 $x$ 的 $u\in{s(x)}$，其点权相较于 $\text{fa}_u$ 会多增加 $w_u$。

  对于 $x$，由于 $\text{fa}_x$ 点权不变，所以 $d_x$ 增加 $\operatorname{dist}(x,y)$。
- $y$ 在 $x$ 的子树内；

  $x$ 需要一路向下到达 $y$，在 $x\leadsto y$ 这条路径上的所有点 $u$ 都会比其父亲**少**经过 $w_u$ 的距离；注意并不包含 $x$ 自己，因为 $\text{fa}_x$ 依旧点权不变，$d_x$ 仍然增加 $\operatorname{dist}(x,y)$。

  对于 $s(x)$ 内的其它节点，仍然增加一个 $w_u$ 即可。
- $y=x$ 时；

  这个情况没有任何特殊之处，随便并入上方的两种情况之一即可。拿出来讲单纯是警示各位同学，$y=x$ 只是意味着 $x$ 的答案不会改变，它子树内的其他点还是会变化的，所以不应该在检测到这种情况时什么都不干。

### 查询

$d_u$ 的定义为差分数组，也就是说 $a_u$ 的值为从 $u$ 开始的 $d$ 根链和。

我们要求出以 $s(x)$ 内所有点的 $d$ 根链和之和，考虑拆拆式子。

对于 $x\leadsto 1$ 这条路径上的所有点 $u$，每个点的 $d_u$ 都会被 $s(x)$ 内的所有点计算贡献，对于每个 $u$ 令答案加上 $|s(x)|\cdot d_u$；

对于 $s(x)$ 内部的所有点 $u$，其 $d_u$ 将被 $s(u)$ 内的所有点计算，对于每个 $u$ 令答案加上 $|s(u)|\cdot d_u$；

注意以上两种情况直接做会重复算一遍 $d_x\cdot|s(x)|$，随便选一种不计入 $x$ 即可。

### 实现

喜闻乐见的 DS 使用说明环节。

推线段树式子很舒服！

需要的：链减 $w_u$，子树加 $w_u$，单点加 $\operatorname{dist}$；链求 $d_u$ 和，子树求 $|s(u)|\cdot d_u$ 和。

温馨提示，把所有操作分开写应当是更稳妥的，如果你代码能力极强可以忽略这句话。

可以参考下方代码。

---

upd on 2026.1.27.

代码在下方。叠甲，本代码**仅供参考**，会在 #2 line3 挂掉。

实则是作者版本的代码调了将近 2 个月调不出来了……

放题解里供参考学习，调出来了麻烦踹我一脚。

**upd upd on 2026.8.20.**

作者调出来了，请注意修改操作中 $x=y$ 的情况并不意味着不需要进行操作……这也就是为什么上面有那个警示。

我是什么啥必脑子才能觉得这样不会有影响啊……

::::info[Code]
```
#include <bits/stdc++.h>
#define break ({break;})
#define continue ({continue;})
#define return(kafu) ({return kafu;})

using namespace std;
typedef long long i64;
typedef double f16;
typedef pair <int, int> pii;

const int N = 5e5 + 10;
int siz[N], hev[N], top[N], dfn[N], d2i[N], dcnt;
int n, q, fa[N], w[N];
i64 W[N], WS[N];
vector <int> G[N];

struct sgt
{
    struct node { int l, r; i64 d, ds; };
    node tr[N << 2]; i64 mt[N << 2];

    #define ls(i) ((i) << 1)
    #define rs(i) ((i) << 1 | 1)
    #define len(i) (tr[i].r - tr[i].l + 1)
    #define mid(i) (tr[i].l + ((len (i) - 1) >> 1))

    void update (int u)
    {
        tr[u].d = tr[ls (u)].d + tr[rs (u)].d;
        tr[u].ds = tr[ls (u)].ds + tr[rs (u)].ds;
    }

    void mul (int u, i64 c)
    {
        tr[u].d += c * (W[tr[u].r] - W[tr[u].l - 1]);
        tr[u].ds += c * (WS[tr[u].r] - WS[tr[u].l - 1]);
        mt[u] += c;
    }

    void spread (int u)
    { if (mt[u]) mul (ls (u), mt[u]), mul (rs (u), mt[u]), mt[u] = 0; }

    void build (int u, int l, int r)
    {
        tr[u].l = l, tr[u].r = r; mt[u] = 0;
        if (l == r) return tr[u].d = tr[u].ds = 0, void ();
        int m = mid (u); build (ls (u), l, m), build (rs (u), m + 1, r);
        update (u);
    }

    void modifyw (int u, int L, int R, i64 c)
    {
        if (L > R) return;
        if (L <= tr[u].l && tr[u].r <= R) return mul (u, c);
        spread (u); int m = mid (u);
        if (m >= L) modifyw (ls (u), L, R, c);
        if (m < R) modifyw (rs (u), L, R, c);
        update (u);
    }

    void modifyd (int u, int d, i64 c)
    {
        if (tr[u].l == tr[u].r)
            return tr[u].d += c, tr[u].ds += c * siz[d2i[tr[u].l]], void ();
        spread (u); int m = mid (u);
        if (m >= d) modifyd (ls (u), d, c);
        else modifyd (rs (u), d, c);
        update (u);
    }

    i64 queryd (int u, int L, int R)
    {
        if (L > R) return 0;
        if (L <= tr[u].l && tr[u].r <= R) return tr[u].d;
        spread (u); int m = mid (u); i64 res = 0;
        if (m >= L) res += queryd (ls (u), L, R);
        if (m < R) res += queryd (rs (u), L, R);
        return res;
    }

    i64 queryds (int u, int L, int R)
    {
        if (L > R) return 0;
        if (L <= tr[u].l && tr[u].r <= R) return tr[u].ds;
        spread (u); int m = mid (u); i64 res = 0;
        if (m >= L) res += queryds (ls (u), L, R);
        if (m < R) res += queryds (rs (u), L, R);
        return res;
    }
}; sgt t;

void dfs1 (int u)
{
    siz[u] = 1;
    for (int v : G[u])
    {
        dfs1 (v), siz[u] += siz[v];
        if (siz[v] > siz[hev[u]]) hev[u] = v;
    }
}

void dfs2 (int u)
{
    d2i[dfn[u] = ++ dcnt] = u;
    if (hev[u]) top[hev[u]] = top[u], dfs2 (hev[u]);
    for (int v : G[u])
        if (v != hev[u]) top[v] = v, dfs2 (v);
}

i64 dist (int u, int v)
{
    i64 res = 0;
    while (top[u] != top[v])
        if (dfn[u] > dfn[v])
            res += W[dfn[u]] - W[dfn[top[u]] - 1], u = fa[top[u]];
        else res += W[dfn[v]] - W[dfn[top[v]] - 1], v = fa[top[v]];
    if (dfn[u] > dfn[v]) swap (u, v);
    return res += W[dfn[v]] - W[dfn[u]];
}

void modify (int x, int y)
{
    if (dfn[x] <= dfn[y] && dfn[y] <= dfn[x] + siz[x] - 1)
    {
        t.modifyw (1, dfn[x] + 1, dfn[x] + siz[x] - 1, 1);
        t.modifyd (1, dfn[x], dist (x, y));
        int u = x, v = y;
        while (top[u] != top[v])
            if (dfn[u] > dfn[v])
                t.modifyw (1, dfn[top[u]], dfn[u], -2), u = fa[top[u]];
            else t.modifyw (1, dfn[top[v]], dfn[v], -2), v = fa[top[v]];
        if (dfn[u] > dfn[v]) swap (u, v);
        t.modifyw (1, dfn[u] + 1, dfn[v], -2);
        return;
    }
    t.modifyw (1, dfn[x] + 1, dfn[x] + siz[x] - 1, 1);
    t.modifyd (1, dfn[x], dist (x, y));
}

i64 query (int u)
{
    if (u == 1) return t.queryds (1, 1, n);
    i64 res = 0;
    int U = fa[u], V = 1;
    while (top[U] != top[V])
        if (dfn[U] > dfn[V])
            res += t.queryd (1, dfn[top[U]], dfn[U]), U = fa[top[U]];
        else res += t.queryd (1, dfn[top[V]], dfn[V]), V = fa[top[V]];
    if (dfn[U] > dfn[V]) swap (U, V);
    res += t.queryd (1, dfn[U], dfn[V]);
    res *= siz[u];
    res += t.queryds (1, dfn[u], dfn[u] + siz[u] - 1);
    return res;
}

int main ()
{
    cin.tie (0) -> sync_with_stdio (0);
    cin >> n >> q;
    for (int i = 2; i <= n; i ++)
        cin >> fa[i] >> w[i], G[fa[i]].push_back (i);
    top[1] = 1, dfs1 (1), dfs2 (1);
    for (int i = 1; i <= n; i ++)
        W[i] = W[i - 1] + w[d2i[i]],
        WS[i] = WS[i - 1] + (i64)w[d2i[i]] * siz[d2i[i]];
    t.build (1, 1, n);
    while (q --)
    {
        int op, x, y; cin >> op >> x;
        if (op == 1) cin >> y, modify (x, y);
        else cout << query (x) << '\n';
    }
    return 0;
}
```
::::
