由于涉及到斐波那契数列的下标加，我们需要用到一个很重要的公式：$F_{n+m}=F_{n+1}F_{m}+F_{n}F_{m-1}$。

简证：
$$
\begin{array}{l}
\because F_n=F_{n-1}+F_{n-2} \\[1mm]
\therefore
\begin{pmatrix}F_1\\
F_0
\end{pmatrix}
\begin{bmatrix}
1 & 1\\
1 & 0
\end{bmatrix}
^n=
\begin{pmatrix}
F_{n+1} \\
F_n
\end{pmatrix}\\[3mm]
\therefore
\begin{bmatrix}
1 & 1\\
1 & 0
\end{bmatrix}
^n=
\begin{pmatrix}
F_{n+1} & F_n \\
F_n & F_{n-1}
\end{pmatrix}\\[3mm]
\because
\begin{bmatrix}
1 & 1\\
1 & 0
\end{bmatrix}
^{n+m}=
\begin{bmatrix}
1 & 1\\
1 & 0
\end{bmatrix}^n
\begin{bmatrix}
1 & 1\\
1 & 0
\end{bmatrix}
^m\\[3mm]
\therefore 
\begin{pmatrix}
F_{n+m+1} & F_{n+m}\\
F_{n+m} & F_{n+m-1}
\end{pmatrix}=
\begin{pmatrix}
F_{n+1} & F_{n}\\
F_{n} & F_{n-1}
\end{pmatrix}
\begin{pmatrix}
F_{m+1} & F_{m}\\
F_{m} & F_{m-1}
\end{pmatrix}=
\begin{pmatrix}
F_{n+1}F_{m+1}+F_nF_m & F_{n+1}F_m+F_{n}F_{m-1}\\
F_{n}F_{m+1}+F_{n-1}F_{m} & F_nF_m+F_{n-1}F_{m-1}
\end{pmatrix}\\[3.mm]
\therefore F_{n+m}=F_{n+1}F_{m}+F_{n}F_{m-1}
\end{array}
$$

注意到有子树修改和路径查询，我们采用线段树 + 树链剖分维护，但维护什么信息需要分析：

考虑进行一次 $x,k$ 的修改对 $x$ 子树内的节点 $u$ 的影响：

$$
\large
\begin{aligned}
ans_u+&=F_{dis(x,u)+k}\\
&=F_{dep_u-dep_x+k}\\
&=F_{dep_u+1}F_{k-dep_x}+F_{dep_u}F_{k-dep_x-1}
\end{aligned}
$$

因为每个点的深度是确定的，$F_{dep_u+1}$ 和 $F_{dep_u}$ 也是确定的，而每次询问的 $F_{k-dep_x}$ 和 $F_{k-dep_x-1}$ 也是确定的，所以**每次修改相当于给每个点分别加上两个固定值的固定倍**（**一般的线段树相当于加上区间长的固定倍**），于是我们在每个节点中记录 $\sum F_{dep_u+1}$，$\sum F_{dep_u}$，$\sum F_{dep_u+1}$ 的系数懒标记，$\sum F_{dep_u}$ 的系数懒标记与 $\sum ans_u$，再像平常一样维护懒标记线段树即可。

因为 $k$ 非常大，所以斐波那契数列第 $k$ 项无法预处理，需要每次单独计算，此处采用矩阵快速幂实现，时间复杂度 $O(\log k)$。

总时间复杂度 $O(n\log n+m\log^2 n+m\log k)$。

强烈建议仔细看代码！虽然长但细节多且可读性高！看了就懂实现了！

```cpp
#include <cstring>
#include <iostream>
#include <vector>

using namespace std;

const int N = 1e5 + 10, mod = 1e9 + 7;

int n, m;
vector<int> e[N];
int ans[2][2], trans[2][2], tmp[2][2];
int fa[N], dep[N], sz[N], son[N], top[N], dfn[N], id[N];

inline void speedup()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
}

inline void dfs1(int u, int father)
{
    fa[u] = father, dep[u] = dep[father] + 1, sz[u] = 1;
    for (auto j : e[u])
    {
        if (j == father)
            continue;
        dfs1(j, u);
        sz[u] += sz[j];
        if (sz[j] > sz[son[u]])
            son[u] = j;
    }
}

inline void dfs2(int u, int t)
{
    top[u] = t, dfn[++dfn[0]] = u, id[u] = dfn[0];
    if (!son[u])
        return;
    dfs2(son[u], t);
    for (auto j : e[u])
    {
        if (j == fa[u] || j == son[u])
            continue;
        dfs2(j, j);
    }
}

inline int fib(long long x)
{
    int sign = x >= 0 ? 1 : (x = -x, x % 2 ? 1 : -1);
    memset(ans, 0, sizeof ans), ans[0][0] = ans[1][1] = 1;
    memset(trans, 0, sizeof trans), trans[0][0] = trans[0][1] = trans[1][0] = 1;
    while (x)
    {
        if (x & 1)
        {
            memset(tmp, 0, sizeof tmp);
            for (int k = 0; k <= 1; k++)
                for (int i = 0; i <= 1; i++)
                    for (int j = 0; j <= 1; j++)
                        tmp[i][j] = (tmp[i][j] + (long long)ans[i][k] * trans[k][j]) % mod;
            memcpy(ans, tmp, sizeof ans);
        }
        tmp[0][0] = tmp[0][1] = tmp[1][0] = tmp[1][1] = 0;
        for (int k = 0; k <= 1; k++)
            for (int i = 0; i <= 1; i++)
                for (int j = 0; j <= 1; j++)
                    tmp[i][j] = (tmp[i][j] + (long long)trans[i][k] * trans[k][j]) % mod;
        memcpy(trans, tmp, sizeof trans);
        x >>= 1;
    }
    return sign * ans[0][1];
}

struct
{
    long long l, r, du, du1, kdx, kdx1, sum; // 前两个是常驻值，后两个是懒标记
} tr[N << 2];

inline void pushup(int u)
{
    tr[u].du = (tr[u << 1].du + tr[u << 1 | 1].du) % mod;
    tr[u].du1 = (tr[u << 1].du1 + tr[u << 1 | 1].du1) % mod;
    tr[u].sum = (tr[u << 1].sum + tr[u << 1 | 1].sum) % mod;
}

inline void pushdown(int u)
{
    if (!tr[u].kdx && !tr[u].kdx1)
        return;
    auto &root = tr[u], &left = tr[u << 1], &right = tr[u << 1 | 1];
    left.sum = (left.sum + left.du1 * root.kdx + left.du * root.kdx1) % mod;
    right.sum = (right.sum + right.du1 * root.kdx + right.du * root.kdx1) % mod;
    left.kdx = (left.kdx + root.kdx) % mod;
    right.kdx = (right.kdx + root.kdx) % mod;
    left.kdx1 = (left.kdx1 + root.kdx1) % mod;
    right.kdx1 = (right.kdx1 + root.kdx1) % mod;
    root.kdx = root.kdx1 = 0;
}

inline void build(int u, int l, int r)
{
    if (l == r)
    {
        tr[u] = {l, r, fib(dep[dfn[l]]), fib(dep[dfn[l]] + 1), 0, 0, 0};
        return;
    }
    tr[u].l = l, tr[u].r = r;
    int mid = l + r >> 1;
    build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
    pushup(u);
}

inline void modify(int u, int l, int r, int kdx, int kdx1)
{
    if (tr[u].l >= l && tr[u].r <= r)
    {
        tr[u].sum = (tr[u].sum + tr[u].du1 * kdx + tr[u].du * kdx1) % mod;
        tr[u].kdx = (tr[u].kdx + kdx) % mod;
        tr[u].kdx1 = (tr[u].kdx1 + kdx1) % mod;
        return;
    }
    pushdown(u);
    int mid = tr[u].l + tr[u].r >> 1;
    if (l <= mid)
        modify(u << 1, l, r, kdx, kdx1);
    if (r > mid)
        modify(u << 1 | 1, l, r, kdx, kdx1);
    pushup(u);
}

inline int query(int u, int l, int r)
{
    if (tr[u].l >= l && tr[u].r <= r)
        return tr[u].sum;
    pushdown(u);
    int mid = tr[u].l + tr[u].r >> 1, res = 0;
    if (l <= mid)
        res = query(u << 1, l, r);
    if (r > mid)
        res = (res + query(u << 1 | 1, l, r)) % mod;
    return res;
}

inline int query_path(int x, int y)
{
    int res = 0;
    while (top[x] != top[y])
    {
        if (dep[top[x]] > dep[top[y]])
            swap(x, y);
        res = ((long long)res + query(1, id[top[y]], id[y])) % mod;
        y = fa[top[y]];
    }
    if (dep[x] > dep[y])
        swap(x, y);
    res = ((long long)res + query(1, id[x], id[y])) % mod;
    return res;
}

int main()
{
    speedup();
    cin >> n >> m;
    for (int i = 1; i <= n - 1; i++)
    {
        int x, y;
        cin >> x >> y;
        e[x].push_back(y), e[y].push_back(x);
    }
    dfs1(1, 0), dfs2(1, 1);
    build(1, 1, n);
    while (m--)
    {
        char op;
        long long a, b;
        cin >> op >> a >> b;
        if (op == 'U')
            modify(1, id[a], id[a] + sz[a] - 1, fib(b - dep[a]), fib(b - dep[a] - 1));
        else
            cout << query_path(a, b) << "\n";
    }
    return 0;
}
```

> [一发入魂最优解！](https://www.luogu.com.cn/record/118056361)
