# P6805 树剖 + 线段树题解

首先判无解。这个很简单，容易发现清理时叶子节点必须两两配对，所以若叶子总数为奇数，则一定无法完成清理，输出 $-1$。

然后我们考虑边的费用如何计算。设从根向下，某条边的子树中有 $s$ 个叶子节点，则不难发现以下性质：
   - 若 $s=0$，该边不被任何路径覆盖，费用为 $0$；
   - 若 $s$ 为奇数，费用至少为 $1$；
   - 若 $s$ 为偶数（非 $0$），费用至少为 $2$。

因此每条边的最小费用可以直接由子树的叶子节点数的奇偶性决定。

接下来考虑新增叶子节点的影响。若在非叶子节点挂新叶子，则该点及其所有祖先子树的叶子节点数将会 $+1$（相当于改变了奇偶性）；若在原始叶子节点挂新叶子，则该点本身不再是叶子节点，第一次挂将会使叶子节点数 $-1$ 再 $+1$（所以没有变化），第二次及之后才会使子树的叶子节点数继续 $+1$。

因此每次操作需要翻转这些节点及祖先的奇偶性。直接修改会超时，所以我们考虑树剖后使用线段树来维护。具体地，线段树的每个节点维护子树叶子节点数为奇数、偶数的边数量 `co`、`ce`，和该区间的总代价 `vc`。每次操作只需只需交换 `ce` 和 `co`，并更新代价。最后的总费用为 $d + \text{原始树总代价}$，其中 $d$ 是新加的叶子节点数量，对应 $d$ 条新边，每条边费用为 $1$。

注意每次操作是独立的，所以我们需要在每次操作完之后清空数组。

完结撒花！

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long

const int N = 100005;
const int M = 200005;

int he[N], to[M], ne[M], ec;
int deg[N], lf[N]; // 度数与是否是原始叶子
int fa[N], dep[N], sz[N], son[N];
int topv[N], id[N], rid[N], clk;
int sl[N]; // 子树原始叶子数

ll vc[N * 4]; // 区间总代价
int ce[N * 4], co[N * 4], lz[N * 4]; // 偶数边，奇数边，懒标记

int cnt[N], vis[N], ap[N], uq[N]; // 辅助数组

void add(int u, int v)
{
    to[++ec] = v;
    ne[ec] = he[u];
    he[u] = ec;
}

void dfs1(int u, int p)
{
    fa[u] = p;
    dep[u] = dep[p] + 1;
    sz[u] = 1;
    sl[u] = lf[u];
    int mx = 0;
    for (int e = he[u]; e; e = ne[e])
    {
        int v = to[e];
        if (v == p) continue;
        dfs1(v, u);
        sz[u] += sz[v];
        sl[u] += sl[v];
        if (sz[v] > mx)
        {
            mx = sz[v];
            son[u] = v;
        }
    }
}

void dfs2(int u, int tp)
{
    topv[u] = tp;
    id[u] = ++clk;
    rid[clk] = u;
    if (son[u]) dfs2(son[u], tp);
    for (int e = he[u]; e; e = ne[e])
    {
        int v = to[e];
        if (v == fa[u] || v == son[u]) continue;
        dfs2(v, v);
    }
}

void pushup(int p)
{
    vc[p] = vc[p * 2] + vc[p * 2 + 1];
    ce[p] = ce[p * 2] + ce[p * 2 + 1];
    co[p] = co[p * 2] + co[p * 2 + 1];
}

void applyt(int p)
{
    swap(ce[p], co[p]);
    vc[p] = (ll)2 * ce[p] + co[p];
}

void pushdn(int p)
{
    if (!lz[p]) return;
    lz[p * 2] ^= 1;
    lz[p * 2 + 1] ^= 1;
    applyt(p * 2);
    applyt(p * 2 + 1);
    lz[p] = 0;
}

void build(int p, int l, int r)
{
    lz[p] = 0;
    if (l == r)
    {
        int u = rid[l];
        if (u == 1)
        {
            vc[p] = 0; ce[p] = 0; co[p] = 0;
        }
        else
        {
            if (sl[u] & 1) // 奇数
            {
                vc[p] = 1; ce[p] = 0; co[p] = 1;
            }
            else // 偶数
            {
                vc[p] = 2; ce[p] = 1; co[p] = 0;
            }
        }
        return;
    }
    int m = (l + r) >> 1;
    build(p * 2, l, m);
    build(p * 2 + 1, m + 1, r);
    pushup(p);
}

void upd(int p, int l, int r, int L, int R)
{
    if (L <= l && r <= R)
    {
        lz[p] ^= 1;
        applyt(p);
        return;
    }
    pushdn(p);
    int m = (l + r) >> 1;
    if (L <= m) upd(p * 2, l, m, L, R);
    if (R > m) upd(p * 2 + 1, m + 1, r, L, R);
    pushup(p);
}

void pup(int u)
{
    while (u)
    {
        upd(1, 1, clk, id[topv[u]], id[u]);
        u = fa[topv[u]];
    }
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n, q;
    cin >> n >> q;
    for (int i = 1; i <= n - 1; i++)
    {
        int u, v;
        cin >> u >> v;
        add(u, v);
        add(v, u);
        deg[u]++; deg[v]++;
    }
    int l0 = 0;
    for (int i = 1; i <= n; i++)
    {
        if (deg[i] == 1) { lf[i] = 1; l0++; }
    }
    dfs1(1, 0);
    dfs2(1, 1);
    build(1, 1, clk);
    while (q--)
    {
        int d; cin >> d;
        ll tot = l0 + d;
        int k = 0;

        for (int i = 1; i <= d; i++)
        {
            int x; cin >> x;
            ap[i] = x;
            if (!vis[x]) { vis[x] = 1; uq[++k] = x; }
            if (lf[x] && cnt[x] == 0) tot--; // 第一次在原始叶子上挂新叶子
            cnt[x]++;
        }
        if (tot & 1)
        {
            cout << -1 << '\n';
        }
        else
        {
            // 对需要翻转的点做路径更新
            for (int i = 1; i <= k; i++)
            {
                int u = uq[i], t = cnt[u];
                int need = lf[u] ? ((t >= 1) ? ((t - 1) & 1) : 0) : (t & 1);
                if (need) pup(u);
            }
            cout << vc[1] + d << '\n';
            // 撤销翻转
            for (int i = 1; i <= k; i++)
            {
                int u = uq[i], t = cnt[u];
                int need = lf[u] ? ((t >= 1) ? ((t - 1) & 1) : 0) : (t & 1);
                if (need) pup(u);
            }
        }
        // 清空
        for (int i = 1; i <= d; i++) cnt[ap[i]] = 0;
        for (int i = 1; i <= k; i++) vis[uq[i]] = 0;
    }
    return 0;
}
```

其中预处理（DFS + 树剖 + 建树）复杂度为 $O(N)$，单次操作 $O(\log^2 N)$，总复杂度 $O(N + \sum D_i \log^2 N)$。
