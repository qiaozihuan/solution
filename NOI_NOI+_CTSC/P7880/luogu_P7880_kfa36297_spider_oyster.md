赛时想过同 [Tourism](https://www.luogu.com.cn/problem/P9340) 的回滚莫队+虚树做法，可惜常数太大只能过 50 pts。

考虑一个点 $x$ 何时作为 lca 产生贡献。

可以是其本身，只需要询问区间包含了 $x$ 这个点。

或者是来自 $x$ 不同两棵子树的点对 $(a,b)$，钦定 $a\leq b$。

但这样的点对太多，可以发现很多无用的点对。

对于点对 $(a,b),(c,d)$，若 $a\leq c,d \leq b$，那么 $(a,b)$ 就是无用的，因为包含了 $(a,b)$ 一定包含了 $(c,d)$。

现在考虑计算 $x$ 某棵子树 $T_y$ 的贡献，那么对于 $u \in T_y$，在集合 $T_x-T_y$ 中找到 $u$ 的前驱后继即可。即得到点对 $(pre_u,u),(u,suf_u)$。

这个可以用 dsu on tree 做，用 set 维护。

做完后，我们得到一些三元组 $(l,r,c)$ 表示只要包含了 $(l,r)$ 这个区间，那么就有一个 $c$ 的深度。

先把 $c$ 离散化，把询问和修改固定到左端点，从大到小扫描线，用树状数组维护前缀和。

对于每种深度，维护其最小的 $r$。

复杂度 $O(n\log^2 n+q\log q)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=1e5+5,inf=1e9;
int n,m,V,c[N],sz[N],son[N],d[N],lsh[N],ans[N*5],lst[N];
struct node{int l,r,id;} q[N*5];
vector<pair<int,int>> G[N],inc[N];
set<int> s[N];
void upd(int x,int v) {for(;x<=n;x+=x&-x) c[x]+=v;}
int qsum(int x) {int r=0;for(;x;x^=x&-x) r+=c[x];return r;}

inline int rd()
{
    int x=0,f=1;char c=getchar();
    for(;!isdigit(c);c=getchar()) if(c=='-') f=-1;
    for(; isdigit(c);c=getchar()) x=(x<<3)+(x<<1)+(c^48);
    return x*f;
}

void dfs(int u,int f)
{
    sz[u]=1;
    for(auto [v,w]:G[u])
    {
        if(v==f) continue;
        d[v]=d[u]+w;
        dfs(v,u);
        sz[u]+=sz[v];
        if(sz[v]>sz[son[u]]) son[u]=v;
    }
}

void calc(int u,int f,int rt)
{
    if(s[rt].size())
    {
        auto it=s[rt].lower_bound(u);
        int l=*prev(it),r=*it;
        if(l) inc[l].push_back({u,d[rt]});
        if(r!=inf) inc[u].push_back({r,d[rt]});
    }
    for(auto [v,_]:G[u]) if(v!=f) calc(v,u,rt);
}

void tadd(int u,int f,int rt)
{
    s[rt].insert(u);
    for(auto [v,_]:G[u]) if(v!=f) tadd(v,u,rt);
}

void solve(int u,int f,int kp)
{
    for(auto [v,_]:G[u]) if(v!=f&&v!=son[u]) solve(v,u,0);
    if(son[u]) solve(son[u],u,1);
    swap(s[u],s[son[u]]);
    s[u].insert(0),s[u].insert(inf);
    inc[u].push_back({u,d[u]});
    for(auto [v,_]:G[u]) if(v!=f&&v!=son[u]) calc(v,u,u),tadd(v,u,u);
    s[u].insert(u);
    if(!kp) s[u].clear();
}

signed main()
{
    n=rd(),m=rd();
    for(int i=1;i<n;i++)
    {
        int u=rd(),v=rd(),w=rd();
        G[u].push_back({v,w}),G[v].push_back({u,w});
    }
    dfs(1,0);
    for(int i=1;i<=n;i++) lsh[i]=d[i];
    sort(lsh+1,lsh+1+n),V=unique(lsh+1,lsh+1+n)-lsh-1;
    for(int i=1;i<=n;i++) d[i]=lower_bound(lsh+1,lsh+1+V,d[i])-lsh;
    solve(1,0,1);
    for(int i=1;i<=m;i++) q[i]={rd(),rd(),i};
    sort(q+1,q+1+m,[&](node a,node b){return a.l>b.l;});
    for(int i=1;i<=V;i++) lst[i]=n+1;
    for(int i=n,j=1;i>=1;i--)
    {
        for(auto [x,v]:inc[i]) if(x<lst[v]) upd(lst[v],-1),upd(lst[v]=x,1);
        while(j<=m&&q[j].l==i) ans[q[j].id]=qsum(q[j].r),j++;
    }
    for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
}
```
