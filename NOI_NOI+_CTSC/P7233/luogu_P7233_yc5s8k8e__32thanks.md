# 题目大意

共有 $n$ 个点，每个点 $i$ 都有对应的坐标 $(x_i,y_i)$ 以及范围 $r_i$ 和价值 $s_i$，若选取该点，则会获得 $s_i$ 的价值，且在 $r_i$ 范围内的所有点都必须被选取。求能获得的最大总价值。

# 解析

对于本题，我们可以用网络流进行解决。设一个超级源点 $s$ 和超级汇点 $t$。对于每个点 $i$：

- 若 $s_i \ge 0$，连边 $(s,i)$，权值为 $s_i$；
- 若 $s_i < 0$，连边 $(i,t)$，权值为 $-s_i$。

注意到 $n \le 500$，故直接遍历每个点。设当前被遍历的点为 $j$，若点 $j$ 在 $r_i$ 的范围内，则连一条边权为 $\infty$ 的边 $(i,j)$。最后跑一次最小割后再和所有正权值之和相减就好。

为什么呢？这题相当于求**最大权值闭合图**。对于每个点：

- 当我们不选一个点权为正数的点时，它与 $s$ 相连的边便会断开；
- 当我们不选一个点权为负数的点时，它与 $t$ 相连的边便会断开。

这样就能将该问题转化为标准的最小割问题。之后对于题目中的限制，若点 $j$ 在点 $i$ 的范围内，则连一条边权为 $\infty$ 的边 $(i,j)$，表示这条边不可割，即选了点 $i$ 就一定要选点 $j$。

设所有正权值之和为 $tot$，所有**未选择**的正权值之和为 $pos$，所有**选择**的负权值之和为 $neg$，答案为 $ans$，则

$$
ans = tot - (pos - neg)
$$

其中 $(pos - neg)$ 就是我们先前求出来的最小割 $minc$，则

$$
ans = tot - minc
$$

提一句，由最大流最小割定理可知，最大流等于最小割。

# AC Code

本人这里用的是链式前向星存图，ISAP 算最小割/最大流。

```cpp
#include<bits/stdc++.h>

using namespace std;
using fl=double;

#define int long long

constexpr int maxn=5e3+10;
constexpr int maxm=maxn*maxn;
constexpr int inf=1e18;

struct edge
{
    int to,nxt,w;
    edge()=default;
    edge(int to,int nxt,int w):to(to),nxt(nxt),w(w){}
}edges[maxm];
int heads[maxn],enums=1;

inline void add(int u,int v,int w)
{
    edges[++enums]={v,heads[u],w};
    heads[u]=enums;
}

inline void add_f(int u,int v,int w)
{
    add(u,v,w);
    add(v,u,0);
}

inline int dis(int x1,int y1,int x2,int y2)
{
    int a=x1-x2;
    int b=y1-y2;
    return a*a+b*b;
}

int n,s=0,t=maxn-10;
int x[maxn],y[maxn],r[maxn],ss[maxn];

int cur[maxn],d[maxn],gap[maxn];
int minc=0;

inline void bfs()
{
    queue<int> q;
    memset(d,0,n+10);
    memset(gap,0,n+10);
    q.emplace(t);
    d[t]=1;
    ++gap[d[t]];
    while(!q.empty())
    {
        int u=q.front();
        q.pop();
        for(int i=heads[u];i;i=edges[i].nxt)
        {
            int v=edges[i].to;
            if(!d[v])
            {
                d[v]=d[u]+1;
                ++gap[d[v]];
                q.emplace(v);
            }
        }
    }
}

inline int dfs(int u,int lim)
{
    if(u==t)
    {
        minc+=lim;
        return lim;
    }
    int flow=0;
    for(int &i=cur[u];i;i=edges[i].nxt)
    {
        int v=edges[i].to;
        int w=edges[i].w;
        if(w>0&&d[u]==d[v]+1)
        {
            int f=dfs(v,min(w,lim-flow));
            if(f>0)
            {
                edges[i].w -= f;
                edges[i^1].w += f;
                flow+=f;
                if(flow==lim)
                {
                    return flow;
                }
            }
        }
    }
    --gap[d[u]];
    if(gap[d[u]]==0)
    {
        d[s]=n+10;
    }
    ++d[u];
    ++gap[d[u]];
    cur[u]=heads[u];
    return flow;
}

inline int isap()
{
    bfs();
    if(!d[s])
    {
        return 0;
    }
    memcpy(cur,heads,sizeof(heads[0])*(n+10));
    while(d[s]<=n)
    {
        dfs(s,inf);
    }
    return minc;
}


signed main()
{
    scanf("%lld",&n);
    for(int i=1;i<=n;++i)
    {
        scanf("%lld%lld%lld%lld",x+i,y+i,r+i,ss+i);
    }
    int tot=0;
    for(int u=1;u<=n;++u)
    {
        if(ss[u]>=0)
        {
            add_f(s,u,ss[u]);
            tot+=ss[u];
        }
        else add_f(u,t,-ss[u]);
        for(int v=1;v<=n;++v)
        {
            if(u==v) continue;
            int dd=dis(x[u],y[u],x[v],y[v]);
            if(dd<=r[u]*r[u])
            {
                add_f(u,v,inf);
            }
        }
    }
    int ans=tot-isap();
    printf("%lld",ans);
    return 0;
}
```
第一篇题解成就达成ヽ(;▽;)ノ

审核大大求过orz
