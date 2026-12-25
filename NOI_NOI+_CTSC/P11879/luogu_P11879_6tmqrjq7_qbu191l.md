# 题意
$n$ 个知识点，每个知识点（除了 $X$ ）都有 $3$ 个状态：学了前置知识再学，没学前置知识去学，不学。知识点 $X$ 是一定要学的。求最短时间。
# 分析
虽然说每个知识点（除了 $X$ ）都有 $3$ 个状态，但归到 $X$ 上只有学了前置知识再学和没学前置知识去学这两种状态。且有对应的时间，所以我们不难想到这是一个经典的二者选其一的最小割题目。
# 建图
我们先设置源点 $s$ 和汇点 $t$。因为题目给的信息更类似点权，所以我们考虑拆点。在 $i_1$ 与 $i_2$ 之间建一条容量为 $b_i$ 的边，使得割去 $i_1$ 与 $i_2$ 之间的边，付出的总代价为 $b_i$。对应第 $i$ 个知识点不经过前置知识的学习，需要付出 $b_i$ 的时间代价。我们再在 $i$ 的前置知识点的出点与 $i_1$ 之间建一条容量为 $\infty$ 的边，因为我们不希望这条边被割掉。最后我们在 $s$ 与 $i_1$ 之间建一条容量为 $a_i$ 的边，使得割去 $s$ 与 $i_1$ 之间的边，付出的总代价为 $a_i$。对应第 $i$ 个知识点在前置知识全部掌握后，需要付出 $a_i$ 的时间代价。并在 $X_2$ 与 $t$ 之间建一条容量为 $\infty$ 的边，因为 $X$ 是一定要学的。
 # 实现
 ```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
constexpr int maxn=1e3+10;
constexpr int maxm=1e5+10;
constexpr int INF=1e9;
int n,m,s,t,maxf,head[maxn],d[maxn],enums,cur[maxn];
struct edge
{
    int to,w,nxt;
    edge()=default;
    edge(int a,int b,int c):to(a),w(b),nxt(c){}
};
edge es[maxm];
void add_edge(int u,int v,int w)
{
    es[++enums]={v,w,head[u]};
    head[u]=enums;
}
void add_flow(int u,int v,int w)
{
    add_edge(u,v,w);
    add_edge(v,u,0);
}
bool bfs()
{
    memset(d,0,sizeof(d));
    queue<int>q;
    q.emplace(s);
    d[s]=1;
    cur[s]=head[s];
    while(!q.empty())
    {
        int u=q.front();
        q.pop();
        for(int i=head[u];i;i=es[i].nxt)
        {
            int &v=es[i].to;
            int &w=es[i].w;
            if(w&&!d[v])
            {
                q.emplace(v);
                d[v]=d[u]+1;
                cur[v]=head[v];
                if(v==t)
                {
                    return 1;
                }
            }
        }
    }
    return 0;
}
int dfs(int u,int limlt)
{
    if(u==t)
    {
        return limlt;
    }
    int f=0;
    for(int i=cur[u];i&&f<limlt;i=es[i].nxt)
    {
        cur[u]=i;
        int &v=es[i].to;
        int &w=es[i].w;
        if(d[v]==d[u]+1&&w)
        {
            int flow=dfs(v,min(es[i].w,limlt-f));
            if(!flow)
            {
                d[v]=0;
            }
            w-=flow;
            es[i^1].w+=flow;
            f+=flow;
        }
    }
    return f;
}
int dinic()
{
    int f=0;
    int maxf=0;
    while(bfs())
    {
        while(f=dfs(s,INF))
        {
            maxf+=f;
        }
    }
    return maxf;
}
signed main()
{
    scanf("%lld%lld",&n,&m);
    enums=1;
    s=2*n+1;
    t=2*n+2;
    for(int i=1,x,y;i<=m;++i)
    {
        scanf("%lld%lld",&x,&y);
        add_flow(x+n,y,INF);
    }
    for(int i=1,w;i<=n;++i)
    {
        scanf("%lld",&w);
        add_flow(s,i,w);
    }
    for(int i=1,w;i<=n;++i)
    {
        scanf("%lld",&w);
        add_flow(i,i+n,w);
    }
    int x;
    scanf("%lld",&x);
    add_flow(x+n,t,INF);
    n=t;
    maxf=dinic();
    printf("%lld",maxf);
    return 0;
}
```
