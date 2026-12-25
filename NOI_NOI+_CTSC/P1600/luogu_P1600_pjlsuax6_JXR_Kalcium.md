赛时打了一个 $O(nm)$ 的暴搜，结果爆掉了。这道题的思维难度较大，正解为 **LCA+树上差分**。

## 题目大意

给定一棵有 $n$ 个结点的树，编号分别为 $1\sim n$。现有 $m$ 个动点，第 $i$ 个动点的路径为 $s_i\rightarrow t_i$，第 $0$ 秒时位于 $s_i$，之后每秒经过一条 $s_i\rightarrow t_i$ 路径上的边直到到达 $t_i$。现在对于每一个观察点 $i\in[1,n]$，求出有多少动点在第 $w_i$ 秒到达观察点 $i$，数据范围 $n,m<3\times 10^5$。

## 解题思路

首先，路径 $s\rightarrow t$ 可分为两部分，一部分是 $s\rightarrow\text{LCA}(s,t)$，另一部分是 $\text{LCA}(s,t)\rightarrow t$。先看第一部分，可知如果观察点 $now$ 在这条路径上才会产生贡献，根据题目可得，若 $dep_i$ 表示点 $i$ 的深度，则 $w_{now}=dep_s-dep_{now}$，移项可得 $w_{now}+dep_{now}=dep_s$。此时可发现对于每一个观察点，$w_{now}+dep_{now}$ 都是已知的，所以只需在 $now$ 的子树中找到满足上面等式的 $s$ 即可，于是就可用桶 $P$ 维护这个个数，答案即为 $P_{w_{now}+dep_{now}}$。第二部分同理易得 $w_{now}=\left(dep_s-dep_{\text{LCA}(s,t)}\right)+\left(dep_{now}-dep_{\text{LCA}(s,t)}\right)$，移项得 $w_{now}-dep_{now}=dep_s-2dep_{\text{LCA}(s,t)}$，再开一个桶 $Q$ 维护即可。

但是很显然，不能每一个观察点都开一个桶，所以可开一个全局桶，利用树上差分，$s$ 或 $t$ 进栈就加一，到达 $\text{LCA}(s,t)$ 或 $fa_{\text{LCA}(s,t)}$ 就减一（参见上面的推导）。于是可开两个动态数组（静态会爆），$res_{x,0/1,y}$ 表示在点 $x$，在路径上第一或第二个部分，上面的等式右侧所有的值。再用 $sum_{x,0/1,y}$ 表示在点 $x$，在路径上第一或第二个部分，对桶的贡献（只能是 $\pm 1$）。这样只需跑一遍 DFS，记录上面等式左侧的值（注意第二个部分左侧可能为负数，加上 $n$ 即可）和对应两个桶里存的值，再在回溯的时候，对于当前点 $x$，使得每个 $res_{x,0/1,i}$ 分别对应的两个桶将对应的 $sum_{x,0/1,i}$ 累加，最后当前点的答案就是之前预处理的等式左侧的值对应的两个桶现在的值减去原先进栈的答案。

## AC 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
#define endl putchar(10)
#define spc putchar(32)
#define R register
using namespace std;
#ifndef ONLINE_JUDGE
#define debug(x) cerr << #x << " = " << x, endl
#endif

inline ll read()
{
    ll x=0,f=1; char c=getchar();

    while(c<48 || c>57)
    {
        if(c=='-') f=-1;
        c=getchar();
    }

    while(c>47 && c<58)
    x=(x<<1)+(x<<3)+c-48, c=getchar();
    return x*f;
}

inline void write(ll x)
{
    static ll sta[41]; ll top=0;
    if(x<0) putchar('-'), x=-x;
    do sta[top++]=x%10, x/=10; while(x);
    while(top) putchar(sta[--top]+48);
}

const ll mx=3e5+1;
ll n,m,u,v,w[mx],s,t,cnt,last[mx],q,ans[mx],fa[mx],d[mx],size[mx],son[mx],top[mx],f[mx],g[mx<<1];
vector<ll> res[mx][2],sum[mx][2];
struct edge {ll next,to;} e[mx<<1];
void add(ll u, ll v) {e[++cnt]={last[u],v}; last[u]=cnt;}

void dfs1(ll x)
{
    size[x]=1;

    for(R int i=last[x]; i; i=e[i].next)
    {
        if(e[i].to!=fa[x])
        {
            d[e[i].to]=d[x]+1; fa[e[i].to]=x;
            dfs1(e[i].to); size[x]+=size[e[i].to];
            if(size[e[i].to]>size[son[x]]) son[x]=e[i].to;
        }
    }
}

void dfs2(ll x, ll y)
{
    top[x]=y;
    if(!son[x]) return; dfs2(son[x],y);

    for(R int i=last[x]; i; i=e[i].next)
    {
        if(e[i].to!=son[x] && e[i].to!=fa[x])
        dfs2(e[i].to,e[i].to);
    }
}

ll lca(ll u, ll v)
{
    while(top[u]!=top[v])
    {
        if(d[top[u]]<d[top[v]]) u^=v^=u^=v;
        u=fa[top[u]];
    }

    return d[u]<d[v]?u:v;
}

void dfs(ll x)
{
    ll a=w[x]+d[x], b=w[x]-d[x]+mx, a1=f[a], b1=g[b];

    for(R int i=last[x]; i; i=e[i].next)
    {
        if(e[i].to!=fa[x])
        dfs(e[i].to);
    }

    for(R int i=0; i<res[x][0].size(); ++i) f[res[x][0][i]]+=sum[x][0][i];
    for(R int i=0; i<res[x][1].size(); ++i) g[res[x][1][i]+mx]+=sum[x][1][i];
    ans[x]+=f[a]+g[b]-a1-b1;
}

int main()
{
	n=read(); m=read();

    for(R int i=1; i<n; ++i)
    {
        u=read(); v=read();
        add(u,v); add(v,u);
    }

    dfs1(1); dfs2(1,1);
    for(R int i=1; i<=n; ++i) w[i]=read();
    
    for(R int i=1; i<=m; ++i)
    {
        s=read(); t=read(); q=lca(s,t);
        res[s][0].push_back(d[s]); res[t][1].push_back(d[s]-(d[q]<<1));
        res[q][0].push_back(d[s]); res[fa[q]][1].push_back(d[s]-(d[q]<<1));
        sum[s][0].push_back(1); sum[t][1].push_back(1);
        sum[q][0].push_back(-1); sum[fa[q]][1].push_back(-1);
    }

    dfs(1);
    for(int i=1; i<=n; ++i) write(ans[i]), spc;
    return 0;
}
```
