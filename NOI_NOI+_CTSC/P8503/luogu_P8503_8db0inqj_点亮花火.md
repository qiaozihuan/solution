可能做的有点麻烦？

首先考虑一棵树的情况是好做的，只需要相邻两个求一下距离，求和即可。考虑多了一条边后，图变成了一棵基环树，我们可以在某些时候绕路去解锁一些边，帮助我们在后面用更小的代价来回走。

首先一个最暴力的想法是，我们直接记录下环上每条边是否被解锁，暴力转移一下。考虑怎么能够减少记录的信息。假设 $a$ 是环上距离 $1$ 号点最近的点，则我们实际上可以把环划分成两条链，比如当前的环是 $a\to b \to c \to d \to e$，$a\to f \to e$，我们就对这个环完成了拆分。

考虑拆分后有什么性质，你发现如果想要访问环上所有边，也就是让环可以双向通行，最后一次访问到的一定是 $f\to e$ 和 $d \to e$ 两条边之一，于是我们只需要关心这两条边在什么时候被经过，就可以确定环从什么时刻开始可以任意走。要注意如果额外的边是一条返祖边，就只存在一条这样的终止边。

我们可以钦定其中的一条作为较晚被走到的边设为 $(u,v)$，假设这条边在访问完 $k$ 之后，访问 $k+1$ 之前被走到，则访问 $k+1$ 及之后的点时，这个环上的边就可以任意走。

记 $dg(s,t)$ 表示环可以任意走之后 $s,t$ 之间的距离，$dis(s,t)$ 表示原树上的距离。考虑 $dg$ 如何计算，首先 $dg(s,t)$ 可以取到 $dis(s,t)$，否则若更优则必然经过了加入的边 $(u,v)$，从 $dis(s,u) + dis(v,t)$ 和 $dis(s,v) + dis(u,t)$ 取较小值即可。

为什么从环上出去之后可以任意走树边，而不需要关心方向呢？考虑当环已经连通，环上的点一定都已经被走过了一次，也就是环上点到根路径的所有边都已变成了双向边。最优路径上只会出现向根和向下的边，向根的边已经变为了双向，向下的边最初就可以走，于是经过的树边都可以走。

此时我们就可以分析在访问完 $k$ 后连通环的贡献了：

- 从 $k$ 沿树边走到 $u$，花费 $dis(k,u)$。
- 经过边 $(u,v)$，花费 $1$。
- 从 $v$ 任意走到 $k+1$，花费 $dg(v,k+1)$。

同时由于我们钦定了 $(u,v)$ 是较晚被访问到的一条边，另一条到达 $v$ 的边一定要在之前被访问，需要加上这部分的贡献。考虑我们需要从 $k$ 之前走过的所有路径中，选出某个时刻绕出去走到 $v$ 再走回去，也就是找到前缀路径集合经过的点 $S$，取 $S$ 中的点到 $v$ 的最短路。

这个看上去很难计算，但实际上 $k$ 之前的所有路径都是一段到根路径，而 $v$ 到某个点 $x$ 到根路径的最近距离，就是走到 $lca(v,x)$，于是我们只需要同时维护 $\max\limits_{i \le k} dep_{lca(i,v)}$ 即可维护这个信息。

从前往后扫 $k$，过程中维护在每个位置连通环的贡献即可，时间复杂度 $O(n\log n)$，瓶颈在于求 lca，不难优化到 $O(n)$。

::::success[code]
```cpp
#include<bits/stdc++.h>

using namespace std;

#define ll long long
#define pii pair<int,int>
#define fi first
#define se second

const int maxn = 5e5 + 10;
const ll inf = (1ll << 62);

int n;
int in[maxn],vis[maxn];
pii e[maxn];

ll pre[maxn],lst[maxn];
vector<pii> G[maxn];

int ban;
int dep[maxn],siz[maxn],son[maxn],fa[maxn];

void dfs(int u,int fat)
{
    dep[u] = dep[fat] + 1;
    siz[u] = 1; fa[u] = fat;
    for(auto nx : G[u])
    {
        int v = nx.fi,id = nx.se;
        if(id == ban || v == fat || in[v]) continue;
        in[v] = id; vis[id] = 1;
        dfs(v,u);
        siz[u] += siz[v];
        if(siz[v] > siz[son[u]]) son[u] = v;
    }
}

int top[maxn];

void ds(int u,int tp)
{
    top[u] = tp;
    if(son[u]) ds(son[u],tp);
    for(auto nx : G[u])
    {
        int v = nx.fi,id = nx.se;
        if(id == ban || v == fa[u] || v == son[u] || in[v] != id) continue;
        ds(v,v);
    }
}

int lca(int u,int v)
{
    while(top[u] != top[v])
    {
        if(dep[top[u]] < dep[top[v]]) swap(u,v);
        u = fa[top[u]];
    }
    if(dep[u] > dep[v]) swap(u,v);
    return u;
}

int s,t;

int dis(int u,int v)
{
    int lc = lca(u,v);
    return dep[u] + dep[v] - 2 * dep[lc];
}
int dg(int u,int v)
{
    int rr = dis(u,v);
    rr = min(rr,dis(u,s) + dis(v,t) + 1);
    rr = min(rr,dis(u,t) + dis(v,s) + 1);
    return rr;
}

ll f[maxn],res[maxn];
void build(int id)
{
    ban = id;
    for(int i = 1;i <= n;i++)
    {
        in[i] = dep[i] = siz[i] = 0;
        son[i] = fa[i] = top[i] = 0;
    }
    for(int i = 1;i <= n;i++) vis[i] = 0;
    in[1] = -1;
    dfs(1,0);
    ds(1,1);
}

void solve(int id)
{
    build(id);
    s = e[id].fi,t = e[id].se;
    pre[1] = lst[1] = 0;
    for(int i = 2;i <= n;i++)
    {
        pre[i] = pre[i - 1] + dis(i - 1,i);
        lst[i] = lst[i - 1] + dg(i - 1,i);
    }
    int mx = dep[lca(t,s)];
    for(int i = 1;i < n;i++)
    {
        mx = max(mx,dep[lca(t,i)]);
        f[i] = pre[i] + dis(i,s) + 2ll * (dep[t] - mx) + 1 + dg(t,i + 1) - lst[i + 1];
    }

    ll mi = inf;
    for(int i = 2;i <= n;i++)
    {
        mi = min(mi,f[i - 1]);
        res[i] = min(res[i],pre[i]);
        res[i] = min(res[i],mi + lst[i]);
    }
}

signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);

    cin >> n;
    for(int i = 1;i <= n;i++)
    {
        int u,v;cin >> u >> v;
        e[i] = {u,v};
        G[u].push_back({v,i});
    }

    build(0);
    int c[2],cnt = 0;
    for(int i = 1;i <= n;i++)
    {
        if(!vis[i])
        {
            s = e[i].fi,t = e[i].se;
            c[cnt++] = i;
            if(lca(s,t) != t) c[cnt++] = in[t];
            break;
        }
    }

    for(int i = 1;i <= n;i++) res[i] = inf;
    for(int i = 0;i < cnt;i++) solve(c[i]);
    for(int i = 2;i <= n;i++) cout << res[i] << '\n';
    return 0;
}
```
::::
