板子题。

显然可以网络流来做，而且 $4$ 种方案都可以视为最后一种，考虑怎么建模。

把光明程度看作点，首先有 $s\to1$，容量为 $n$，$k\to t$，容量为 $+\infty$（$s$ 为源点，$t$ 为汇点）。

对于每一个方案 $[a1,a2]\to[b1,b2]$，建立一个点 $u$，将 $[a1,a2]$ 所有点向 $u$ 连边，容量为 $+\infty$，将 $u$ 向 $[b1,b2]$ 所有点连边，容量也为 $+\infty$。但是还需要限制流量，可以把 $u$ 变成 $u'\to v$，容量为 $l$ 的一条边。

这样暴力建图空间时间都爆炸了，发现我们需要优化的建边形式为区间对单点和单点对区间，线段树优化建图即可。

关于线段树优化建图，这里推荐一篇博客：[DS 优化建图](https://www.luogu.com.cn/article/s53nce0f)。

理解了之后代码并不难写。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
const int M = 3e7 + 5;
const int inf = 0x3f3f3f3f;
int maxflow, dep[N], cur[N];
int n, m, k, s, t, totnodes, totedges, head[N];
struct edge
{
    int nxt, to, val;
}node[M];
void addedge(int u, int v, int w)
{
    node[++totedges] = {head[u], v, w}, head[u] = totedges;
    node[++totedges] = {head[v], u, 0}, head[v] = totedges;
    return;
}
struct Seg
{
    int rtin, lsin[N << 2], rsin[N << 2];
    int rtout, lsout[N << 2], rsout[N << 2];
    void buildin(int& rt, int l, int r)
    {
        rt = ++totnodes;
        if(l == r)
        {
            addedge(l, rt, inf); 
            return;
        }
        int mid = l + r >> 1;
        buildin(lsin[rt], l, mid);
        buildin(rsin[rt], mid + 1, r);
        addedge(lsin[rt], rt, inf), addedge(rsin[rt], rt, inf);
        return;
    }
    void buildout(int& rt, int l, int r)
    {
        rt = ++totnodes;
        if(l == r)
        {
            addedge(rt, l, inf);
            return;
        }
        int mid = l + r >> 1;
        buildout(lsout[rt], l, mid);
        buildout(rsout[rt], mid + 1, r);
        addedge(rt, lsout[rt], inf), addedge(rt, rsout[rt], inf);
        return;
    }
    void updatein(int rt, int l, int r, int ql, int qr, int u)
    {
        if(!rt) return;
        if(ql <= l && r <= qr)
        {
            addedge(rt, u, inf);
            return;
        }
        int mid = l + r >> 1;
        if(ql <= mid) updatein(lsin[rt], l, mid, ql, qr, u);
        if(qr > mid) updatein(rsin[rt], mid + 1, r, ql, qr, u);
        return;
    }
    void updateout(int rt, int l, int r, int ql, int qr, int u)
    {
        if(!rt) return;
        if(ql <= l && r <= qr)
        {
            addedge(u, rt, inf);
            return;
        }
        int mid = l + r >> 1;
        if(ql <= mid) updateout(lsout[rt], l, mid, ql, qr, u);
        if(qr > mid) updateout(rsout[rt], mid + 1, r, ql, qr, u);
        return;
    }
}tr;
bool bfs()
{
    memset(dep, inf, sizeof(dep));
    for(int i = 0; i <= totnodes; cur[i] = head[i], i++);
    queue<int> q;
    q.push(s);
    dep[s] = 0;
    while(!q.empty())
    {
        int u = q.front();
        q.pop();
        for(int i = head[u]; i; i = node[i].nxt)
        {
            int v = node[i].to;
            if(dep[v] == inf && node[i].val)
            {
                q.push(v);
                dep[v] = dep[u] + 1;
            }
        }
    }
    return dep[t] != inf;
}
int dfs(int u, int flow)
{
    if(u == t)
    {
        maxflow += flow;
        return flow;
    }
    int used = 0;
    for(int i = cur[u]; i; i = node[i].nxt)
    {
        cur[u] = i;
        int v = node[i].to;
        if(dep[v] == dep[u] + 1 && node[i].val)
        {
            int rlow = dfs(v, min(node[i].val, flow - used));
            if(rlow) used += rlow, node[i].val -= rlow, node[i ^ 1].val += rlow;
            if(used == flow) break;
        }
    }
    return used;
}
void Dinic()
{
    while(bfs()) dfs(s, inf);
    return;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    totedges = 1;
    cin >> n >> m >> k;
    totnodes = t = k + 1;
    addedge(s, 1, n), addedge(k, t, inf);
    tr.buildin(tr.rtin, 1, k), tr.buildout(tr.rtout, 1, k);
    for(int i = 1, op, val, l1, r1, l2, r2, u, v; i <= m; i++)
    {
        cin >> op >> val;
        if(op == 1)
        {
            cin >> l1 >> l2;
            r1 = l1, r2 = l2;
        }
        else if(op == 2)
        {
            cin >> l1 >> r1 >> l2;
            r2 = l2;
        }
        else if(op == 3)
        {
            cin >> l1 >> l2 >> r2;
            r1 = l1;
        }
        else cin >> l1 >> r1 >> l2 >> r2;
        u = ++totnodes, v = ++totnodes;
        addedge(u, v, val);
        tr.updatein(tr.rtin, 1, k, l1, r1, u);
        tr.updateout(tr.rtout, 1, k, l2, r2, v);
    }
    Dinic();
    cout << maxflow;
    return 0;
}
```
:::
