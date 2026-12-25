换根好题/bx/bx。前置芝士：换根意义下的区间加减和查询，不会的可以去做一下[遥远的国度](https://www.luogu.com.cn/problem/P3979)。

有个重要的观察，就是对于一个树上点集 $V$ 及其对应边集 $E$，$V$ 构成的连通块数量即 $|V|-|E|$，不难发现由于树上无环这就是对的。这个性质启发我们维护连通块数，不妨先考虑 $B$ 为链的特殊性质怎么做。

:::info[$B$ 树为链的做法]
相当于只需要计数有多少区间 $[l,r]$ 在 $A$ 树上构成连通块即可。根据上面所述，我们需要维护连通块数。

套路地，对 $r$ 扫描线，对于每个 $l$ 扔到线段树上维护区间 $[l,r]$ 在 $A$ 上的连通块数。

具体的，我们想从 $r$ 推到 $r+1$。显然，每个区间都在原本的基础上多加了一个点，所以区间直接 $+1$。除此之外，若 $(r+1,x)$ 为 $A$ 树上的一条边，那么对于所有 $l\in[1,x]$ 的区间，就在 $A$ 树上多了一条边，也即连通块数减少了 $1$，直接区间 $-1$ 即可。

答案就是每个 $r$ 线段树上 $1$ 的个数之和。

直接维护还是困难的，又观察到线段树上一定有 $1$，所以 $1$ 的个数即最小值个数，此时线段树上维护最小值和个数容易做到 $O(n\log n)$。

:::

不妨把这个过程放到树上，考虑以每个点作为根，求出其余点到根路径形成的点集在 $A$ 树上的联通块个数，再求和。注意，此时会把 $(u,v),(v,u)$ 的贡献算重，需要最后特殊处理。

下文中记 $T_{u,v}$ 表示以 $u$ 为根 $v$ 子树中点构成的点集。 

要对于每个点算，故考虑换根，假设当前根为 $u$，要换到其儿子 $v$，思考对于点 $x$ ，其到根的路径怎么变：

+ 若 $x\in T_{u,v}$，$x$ 到根路径上少了点 $u$。

+ 若 $x\notin T_{u,v}$，$x$ 到根路径上多了点 $v$。

继续考虑贡献的变化：

- 若 $x\in T_{u,v}$，$x$ 到根路径上少了点 $u$，即 $|V|$ 减少了 $1$，所以贡献减 $1$。
    + 此外，少了 $u$ 还带走了边。若 $A$ 上存在边 $(u,x)$，则对于 $x$ 及其子树内的结点，$|E|$ 都减少了 $1$，此时需对 $T_{u,x}$ 中所有点贡献减 $1$。
 
- 若 $x\notin T_{u,v}$，$x$ 到根路径上多了点 $v$，即 $|V|$ 多了 $1$，所以贡献加 $1$。


  + 同上，我们也需要考虑 $A$ 上的边 $(v,x)$。同理，对于 $T_{v,x}$ 内的点 $|E|$ 都加了 $1$，也即贡献少了 $1$。
 
发现上面的贡献变化，均为子树内的整体变化，可以把点按 dfs 序拍到线段树上维护。

实现时需注意此时子树加减都为换根意义下的。写完之后会发现过不了，因为复杂度实际上是两树上度数平方之和，解决方法也很简单，对于 $A$ 树上的点 $u$ 将其相邻的点按照在 $B$ 树上的 dfs 序排序，换根到 $v$ 就找到对应的区间即可。时间复杂度 $O(n\log n)$。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
#define ls rt << 1
#define rs rt << 1 | 1
const int N = 2e5 + 7;
int n, res = 0, tot = 0, dfn[N], ed[N], cnt = 0;
// dfn[u]-ed[u]:u子树
vector<int> A[N], B[N], tmp[N];
struct NaiLong
{
    int l, r, op;
} st[N<<3];
struct node
{
    int mn, cnt, lazy;
} tr[N << 3];
inline void pushup(int rt)
{
    if (tr[ls].mn < tr[rs].mn)
        tr[rt].mn = tr[ls].mn, tr[rt].cnt = tr[ls].cnt;
    else if (tr[ls].mn > tr[rs].mn)
        tr[rt].mn = tr[rs].mn, tr[rt].cnt = tr[rs].cnt;
    else
        tr[rt].mn = tr[ls].mn, tr[rt].cnt = tr[ls].cnt + tr[rs].cnt;
    return;
}
inline void addlazy(int rt, int C)
{
    tr[rt].lazy += C, tr[rt].mn += C;
    return;
}
inline void pushdown(int rt)
{
    if (tr[rt].lazy)
    {
        addlazy(ls, tr[rt].lazy);
        addlazy(rs, tr[rt].lazy);
        tr[rt].lazy = 0;
    }
}
inline void build(int l, int r, int rt)
{
    tr[rt].lazy = 0, tr[rt].cnt = r - l + 1, tr[rt].mn = 0;
    if (l == r)
        return;
    int mid = (l + r) / 2;
    build(l, mid, ls), build(mid + 1, r, rs);
}
inline void update(int L, int R, int C, int l, int r, int rt)
{
    if (L > R)
        return;
    if (L <= l && r <= R)
    {
        addlazy(rt, C);
        return;
    }
    int mid = (l + r) / 2;
    pushdown(rt);
    if (L <= mid)
        update(L, R, C, l, mid, ls);
    if (R > mid)
        update(L, R, C, mid + 1, r, rs);
    pushup(rt);
    return;
}
inline bool cmp(int x, int y)
{
    return dfn[x] < dfn[y];
}
inline bool calc(int v, int u)
{ // v是否在u的子树中
    if (dfn[u] <= dfn[v] && dfn[v] <= ed[u])
        return 1;
    return 0;
}
inline void dfs1(int u, int fa)
{
    dfn[u] = ++tot;
    for (auto v : B[u])
        if (v != fa)
            dfs1(v, u), tmp[u].push_back(v);
    ed[u] = tot;
}
inline void dfs2(int u, int fa)
{
    update(dfn[u], ed[u], 1, 1, n, 1);
    for (auto v : A[u])
        if (calc(v, u))
            update(dfn[v], ed[v], -1, 1, n, 1);
    for (auto v : B[u])
        if (v != fa)
            dfs2(v, u);
}
inline void dfs3(int u, int fa)
{
    res += tr[1].cnt;
    int j = 0;
    while (j < int(A[u].size()) && !calc(A[u][j], u))
        j++;
    // cout << j << "\n";

    for (auto v : B[u])
        if (v != fa)
        {
            int lst = cnt;
            while (j < int(A[u].size()) && calc(A[u][j], v))
            {
                int x = A[u][j];
                update(dfn[x], ed[x], 1, 1, n, 1);
                st[++cnt] = {dfn[x], ed[x], -1};
                j++;
            }
            update(dfn[v], ed[v], -1, 1, n, 1);
            st[++cnt] = {dfn[v], ed[v], 1};
            update(1, dfn[v] - 1, 1, 1, n, 1);
            update(ed[v] + 1, n, 1, 1, n, 1);
            st[++cnt] = {1, dfn[v] - 1, -1};
            st[++cnt] = {ed[v] + 1, n, -1};
            for (auto x : A[v])
                if (!calc(x, v))
                {
                    if (calc(u, x) && u != x)
                    {
                        int l = 0, r = B[x].size() - 1, res = 0;
                        while (l <= r)
                        {
                            int mid = (l + r) / 2;
                            if (dfn[B[x][mid]] <= dfn[u])
                                res = mid, l = mid + 1;
                            else
                                r = mid - 1;
                        }
                        res = B[x][res];
                        update(1, dfn[res] - 1, -1, 1, n, 1);
                        update(ed[res] + 1, n, -1, 1, n, 1);
                        st[++cnt] = {1, dfn[res] - 1, 1};
                        st[++cnt] = {ed[res] + 1, n, 1};
                    }
                    else if (u == x)
                    {
                        update(1, dfn[v] - 1, -1, 1, n, 1);
                        update(ed[v] + 1, n, -1, 1, n, 1);
                        st[++cnt] = {1, dfn[v] - 1, 1};
                        st[++cnt] = {ed[v] + 1, n, 1};
                    }
                    else
                    {
                        update(dfn[x], ed[x], -1, 1, n, 1);
                        st[++cnt] = {dfn[x], ed[x], 1};
                    }
                }
            dfs3(v, u);
            while (cnt > lst)
            {
                update(st[cnt].l, st[cnt].r, st[cnt].op, 1, n, 1);
                cnt--;
            }
        }
}
inline void solve()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
        A[i] = {}, B[i] = {}, tmp[i] = {};
    build(1, n, 1);
    for (int i = 1; i < n; i++)
    {
        int u, v;
        cin >> u >> v;
        A[u].push_back(v);
        A[v].push_back(u);
    }
    for (int i = 1; i < n; i++)
    {
        int u, v;
        cin >> u >> v;
        B[u].push_back(v);
        B[v].push_back(u);
    }
    res = 0, tot = 0, cnt = 0;
    dfs1(1, 0);
    for (int i = 1; i <= n; i++)
        sort(A[i].begin(), A[i].end(), cmp), B[i] = tmp[i];
    // for (int i = 1; i <= n; i++)
    // for (auto x : B[i])
    // cout << x << "\n";
    dfs2(1, 0);
    // cout << tr[1].cnt << "\n";
    dfs3(1, 0);
    cout << (res + n) / 2 << "\n";
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int T;
    cin >> T;
    while (T--)
        solve();
}

```
:::
