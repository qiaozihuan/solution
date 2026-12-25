只有我没去青岛……

题意：在给定树上，求两点间最小期望时间。每次移动可以花费 $1$ 走树边，也可以花费 $1$ 随机传送到任意点。

既然是求期望，我们不妨先固定终点 $y$。设从点 $v$ 出发到达 $y$ 的最优期望代价为 $f_v$。因为传送是等概率到任意点，所以再设一个全局的平均值 $A = \frac{1}{n} \sum_{v=0}^{n-1} f_v$。

如果我们使用了一次传送门，那么期望花费显然就是 $1 + A$。为了方便，我们把这个常数记为 $h_y = 1 + A$。对于某个点 $v$，它有两种选择：要么纯走树边过去，距离是 $d(v, y)$；要么直接传送。最优策略肯定是取两者的较小值，所以 $f_v = \min(d(v, y), h_y)$。

把这个式子套回 $h_y$ 的定义里，就可以得到：
$$h_y = 1 + \frac{1}{n} \sum_v \min(d(v, y), h_y)$$

怎么解这个方程呢？我们可以设 $k_y$ 为满足 $\sum_v \max(k_y + 1 - d(v, y), 0) \ge n$ 的最小非负整数。

为了好维护，定义 $B_y(k)$ 表示距离 $y$ 不超过 $k$ 的点数，即 $|\{v: d(v,y) \le k\}|$；再定义 $S_y(k)$ 表示这些点的距离之和，即 $\sum_{d(v,y)\le k} d(v,y)$。

这样一来，上面式子里的求和部分就可以化简成 $(k+1)B_y(k) - S_y(k)$。

通过这个我们可以直接解出 $h_y$ 的精确值为 $\frac{n + S_y(k_y)}{B_y(k_y)}$。最终对于每组询问 $(x, y)$，答案其实就是 $\min(d(x, y), h_y)$，所以核心变成了求 $k_y$。

注意到 $k_y$ 其实有上界。设 $R$ 为满足 $\frac{(R+1)(R+2)}{2} \ge n$ 的最小非负整数，容易证明对于任意终点 $y$ 都有 $k_y \le R$。因为 $n \le 5\times 10^5$，算一下发现 $R \le 999$。

而且相邻两个点 $u, v$ 之间，肯定满足 $|k_u - k_v| \le 1$。这意味着我们不需要对每个点盲找：先对根节点二分求出 $k$，然后沿着树往下遍历，已知父亲的 $k$ 后，儿子的 $k$ 只可能是 $k-1, k, k+1$ 中的一个。这样一来，求所有点的 $k$ 一共只需要跑 $O(n)$ 次球查询（即查询某个范围内点数和距离和）。

接下来考虑怎么实现 $B_x(r)$ 和 $S_x(r)$ 的查询。涉及到树上距离，直接上点分治就行了。

对于每个点分树上的重心，我们维护当前分治块内所有点到重心的距离前缀信息，同时维护每个分支中所有点到重心的距离前缀信息。查询的时候，直接像往常一样，把 $x$ 在点分树上的所有祖先的总表累加，再减去包含 $x$ 的分支表即可。

这里有个小优化：因为我们只关心不超过 $R$ 的距离，大于 $R$ 的距离根本不需要记。加上距离都是整数，而且同一连通分支内从距离 0 或 1 到最大距离之间不会出现空缺，所以可以直接开数组维护按距离的前缀和。这样单次查询是纯 $O(1)$ 的，二分都省了。

最后是多组询问的处理。询问数量有 $10^6$，求两点距离也就是求 LCA，最好离线处理。我们可以用反向 DFS 先序遍历加并查集来做。这里要注意必须用真正的 DFS 先序，保证每棵子树对应连续区间。把询问挂在 DFS 序较小的端点上，反向处理时，另一个端点所在并查集的根恰好就是两者的 LCA。

点分治预处理 $O(n \log n)$，基于相邻点递推求所有点的传送期望也是 $O(n \log n)$，离线 LCA 是 $O((n+m)\alpha(n))$。所以总时间复杂度为 $O(n \log n + (n+m)\alpha(n))$。

此代码已过 qoj。

```cpp line-numbers
#include <bits/stdc++.h>
#include "teleport.h"
using namespace std;
#define ll long long

const int N = 500005;
const int M = 1000005;
const int D = 20;
const int R = 1005;
const int Z = N * (D * 2 + 1);

struct P
{
    int c;
    int s;
};

static int hd[N], to[N * 2], nx[N * 2], ec;
static int fa[N], dep[N], ord[N], pos[N], on;
static int sz[N], pa[N], nd[N];
static int sn[N], sp[N], sd[N];
static int rn[N];
static int ban[N];
static int ce[D][N];
static unsigned short ds[D][N];
static int si[D][N];
static int al[N];
static int lb[N * 2], ln[N * 2], lc;
static P pl[Z];
static int pc;
static int fc[R], fb[R];
static int kb[N], nu[N], de[N];
static int uf[N];
static int qh[N], qn[M];
static int lim;

void ae(int a, int b)
{
    to[ec] = b;
    nx[ec] = hd[a];
    hd[a] = ec++;
}

int gf(int x)
{
    int y = x;
    while (uf[y] != y)
    {
        y = uf[y];
    }
    while (uf[x] != x)
    {
        int z = uf[x];
        uf[x] = y;
        x = z;
    }
    return y;
}

int gg(int a, int b)
{
    while (b)
    {
        int c = a % b;
        a = b;
        b = c;
    }
    return a;
}

int mk(int f[], int mx)
{
    int id = lc++;
    lb[id] = pc;
    ln[id] = mx + 1;
    int c = 0;
    int s = 0;
    for (int i = 0; i <= mx; i++)
    {
        int w = f[i];
        f[i] = 0;
        c += w;
        s += w * i;
        pl[pc + i].c = c;
        pl[pc + i].s = s;
    }
    pc += mx + 1;
    return id;
}

int cen(int st)
{
    int cnt = 0;
    nd[cnt++] = st;
    pa[st] = -1;
    for (int i = 0; i < cnt; i++)
    {
        int x = nd[i];
        for (int e = hd[x]; e != -1; e = nx[e])
        {
            int y = to[e];
            if (ban[y] || y == pa[x])
            {
                continue;
            }
            pa[y] = x;
            nd[cnt++] = y;
        }
    }
    for (int i = cnt - 1; i >= 0; i--)
    {
        int x = nd[i];
        sz[x] = 1;
        for (int e = hd[x]; e != -1; e = nx[e])
        {
            int y = to[e];
            if (ban[y] || pa[y] != x)
            {
                continue;
            }
            sz[x] += sz[y];
        }
    }
    int rt = st;
    int bst = cnt;
    for (int i = 0; i < cnt; i++)
    {
        int x = nd[i];
        int mx = cnt - sz[x];
        for (int e = hd[x]; e != -1; e = nx[e])
        {
            int y = to[e];
            if (ban[y] || pa[y] != x)
            {
                continue;
            }
            mx = max(mx, sz[y]);
        }
        if (mx < bst)
        {
            bst = mx;
            rt = x;
        }
    }
    return rt;
}

int addb(int st, int p, int c, int lv)
{
    int tp = 0;
    int rc = 0;
    int mx = 0;
    sn[tp] = st;
    sp[tp] = p;
    sd[tp++] = 1;
    while (tp)
    {
        tp--;
        int x = sn[tp];
        int f = sp[tp];
        int d = sd[tp];
        ce[lv][x] = c + 1;
        ds[lv][x] = d;
        rn[rc++] = x;
        fc[d]++;
        fb[d]++;
        mx = max(mx, d);
        if (d == lim)
        {
            continue;
        }
        for (int e = hd[x]; e != -1; e = nx[e])
        {
            int y = to[e];
            if (ban[y] || y == f)
            {
                continue;
            }
            sn[tp] = y;
            sp[tp] = x;
            sd[tp++] = d + 1;
        }
    }
    int id = mk(fb, mx);
    for (int i = 0; i < rc; i++)
    {
        si[lv][rn[i]] = id + 1;
    }
    return mx;
}

void dec(int st, int lv)
{
    int c = cen(st);
    ban[c] = 1;
    ce[lv][c] = c + 1;
    ds[lv][c] = 0;
    si[lv][c] = 0;
    fc[0] = 1;
    int mx = 0;
    for (int e = hd[c]; e != -1; e = nx[e])
    {
        int y = to[e];
        if (!ban[y])
        {
            mx = max(mx, addb(y, c, c, lv));
        }
    }
    al[c] = mk(fc, mx);
    for (int e = hd[c]; e != -1; e = nx[e])
    {
        int y = to[e];
        if (!ban[y])
        {
            dec(y, lv + 1);
        }
    }
}

P one(int id, int r)
{
    if (r < 0)
    {
        return {0, 0};
    }
    int p = min(r, ln[id] - 1);
    return pl[lb[id] + p];
}

pair<int, int> ball(int x, int r)
{
    int c = 0;
    ll s = 0;
    for (int i = 0; i < D; i++)
    {
        if (!ce[i][x])
        {
            continue;
        }
        int z = ce[i][x] - 1;
        int d = ds[i][x];
        if (d > r)
        {
            continue;
        }
        P a = one(al[z], r - d);
        c += a.c;
        s += a.s + 1LL * a.c * d;
        if (si[i][x])
        {
            P b = one(si[i][x] - 1, r - d);
            c -= b.c;
            s -= b.s + 1LL * b.c * d;
        }
    }
    return {c, (int)s};
}

ll fv(int x, int r)
{
    pair<int, int> a = ball(x, r);
    return 1LL * (r + 1) * a.first - a.second;
}

vector<pair<ll, int>> teleport(int c, int n, int m, vector<int> u, vector<int> v, vector<int> x, vector<int> y)
{
    memset(hd, -1, sizeof(int) * n);
    memset(ban, 0, sizeof(int) * n);
    memset(ce, 0, sizeof(ce));
    memset(si, 0, sizeof(si));
    ec = 0;
    lc = 0;
    pc = 0;
    for (int i = 0; i < n - 1; i++)
    {
        ae(u[i], v[i]);
        ae(v[i], u[i]);
    }
    int tp = 0;
    on = 0;
    sn[tp++] = 0;
    fa[0] = -1;
    dep[0] = 0;
    while (tp)
    {
        int a = sn[--tp];
        pos[a] = on;
        ord[on++] = a;
        for (int e = hd[a]; e != -1; e = nx[e])
        {
            int b = to[e];
            if (b == fa[a])
            {
                continue;
            }
            fa[b] = a;
            dep[b] = dep[a] + 1;
            sn[tp++] = b;
        }
    }
    lim = 0;
    while (1LL * (lim + 1) * (lim + 2) / 2 < n)
    {
        lim++;
    }
    dec(0, 0);
    int lo = 0;
    int hi = lim;
    while (lo < hi)
    {
        int md = (lo + hi) >> 1;
        if (fv(0, md) >= n)
        {
            hi = md;
        }
        else
        {
            lo = md + 1;
        }
    }
    kb[0] = lo;
    for (int i = 1; i < n; i++)
    {
        int a = ord[i];
        int p = fa[a];
        int k = max(0, kb[p] - 1);
        if (fv(a, k) >= n)
        {
            kb[a] = k;
        }
        else if (fv(a, k + 1) >= n)
        {
            kb[a] = k + 1;
        }
        else
        {
            kb[a] = k + 2;
        }
    }
    for (int i = 0; i < n; i++)
    {
        pair<int, int> a = ball(i, kb[i]);
        int p = n + a.second;
        int q = a.first;
        int g = gg(p, q);
        nu[i] = p / g;
        de[i] = q / g;
    }
    memset(qh, -1, sizeof(int) * n);
    for (int i = 0; i < m; i++)
    {
        int a = pos[x[i]] < pos[y[i]] ? x[i] : y[i];
        qn[i] = qh[a];
        qh[a] = i;
    }
    for (int i = 0; i < n; i++)
    {
        uf[i] = i;
    }
    vector<pair<ll, int>> ans(m);
    for (int i = n - 1; i >= 0; i--)
    {
        int a = ord[i];
        for (int id = qh[a]; id != -1; id = qn[id])
        {
            int b = pos[x[id]] > pos[y[id]] ? x[id] : y[id];
            int z = gf(b);
            int d = dep[x[id]] + dep[y[id]] - 2 * dep[z];
            if (1LL * d * de[y[id]] <= nu[y[id]])
            {
                ans[id] = {d, 1};
            }
            else
            {
                ans[id] = {nu[y[id]], de[y[id]]};
            }
        }
        if (fa[a] >= 0)
        {
            uf[a] = fa[a];
        }
    }
    return ans;
}
