树上维护、树状数组、离线处理。

## 题意

给定一棵大小为 $n$ 的有根带点权树。每次询问给定 $u,x$，假设所有点权都加上 $x$，求：对于所有完全在 $u$ 子树内并包含 $u$ 的连通点集中的最大权值之和。

## 思路

首先有一个 DP 方程，设 $f_u$ 为子树 $u$ 必选 $u$ 的联通子集最大权值之和，则有 $f_u=w_u+x+\sum\max(f_v,0)$。

其中 $f_u$ 随 $x$ 单调递增，在 $x$ 增长到一定程度，$f_u\ge 0$，那么就可以去跟父亲 $fa_u$ 合并，加到 $f_{fa_u}$ 的贡献，这样一定不劣。

考虑把 $x$ 升序排序。会有一些点慢慢地 $f_u\ge 0$，用优先队列维护，当其更改时候，修改 $f_{fa_u}\gets f_{fa_u}+f_u$，重新放进优先队列里，然后这个 $f_u$ 要一路加到断了的那个节点的链上，然后查询单点。可以转换成维护差分，然后查询子树，可以用树状数组在 $dfn$ 上维护，单点加区间查。
 
::::success[代码]

```cpp line-numbers
#include<iostream>
#include<algorithm>
#include<queue>
#define int long long
using namespace std;
const int N=1e6+10;
int n,m,edgecnt,dfncnt,head[N],w[N],ans[N],f[N],fa[N],siz[N],dfn[N],rnk[N];
struct node
{
  int f,u;
  bool operator<(const node&tmp)const
  {
    return f>tmp.f;
  }
};
priority_queue<node>pq;
struct edge
{
  int from,to,nxt;
} e[N*2];
void add(int u,int v)
{
  e[++edgecnt]= {u,v,head[u]};
  head[u]=edgecnt;
  return;
}
struct bit
{
  int tree[N];
  int lowbit(int x)
  {
    return -x&x;
  }
  void update(int x,int y)
  {
    for(int i=x; i<=n; i+=lowbit(i))tree[i]+=y;
    return;
  }
  int query(int x,int y)
  {
    int res1=0,res2=0;
    for(int i=x-1; i; i-=lowbit(i))res1+=tree[i];
    for(int i=y; i; i-=lowbit(i))res2+=tree[i];
    return res2-res1;
  }
} t;
struct question
{
  int u,x,id;
  bool operator<(const question&tmp)const
  {
    return x<tmp.x;
  }
} q[N];
int find(int x)
{
  if(fa[x]==x)return x;
  return fa[x]=find(fa[x]);
}
void unionn(int u,int v)
{
  fa[find(v)]=fa[find(u)];
  return;
}
void dp(int u,int fa)
{
  f[u]=w[u];
  dfn[u]=++dfncnt;
  rnk[dfncnt]=u;
  siz[u]=1;
  for(int i=head[u],v; i; i=e[i].nxt)
  {
    v=e[i].to;
    if(v==fa)continue;
    dp(v,u);
    f[u]+=max(f[v],0ll);
    siz[u]+=siz[v];
  }
  pq.push({f[u],u});
  return;
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>n>>m;
  for(int i=2,j; i<=n; ++i)
  {
    cin>>j;
    add(i,j);
    add(j,i);
  }
  for(int i=1; i<=n; ++i)
  {
    cin>>w[i];
    fa[i]=i;
  }
  for(int i=1; i<=m; ++i)
  {
    cin>>q[i].u>>q[i].x;
    q[i].id=i;
  }
  sort(q+1,q+m+1);
  dp(1,0);
  for(int i=1; i<=m; ++i)
  {
    auto [x,u,id]=q[i];
    while(pq.top().f>=0)
    {
      auto [val,u]=pq.top();
      pq.pop();
      if(val<f[u])continue;
      unionn(fa[u],u);
      f[fa[u]]+=f[u];
      t.update(dfn[find(u)],f[u]);
      t.update(dfn[u],-f[u]);
    }
    ans[id]=t.query(dfn[u],dfn[u]+siz[u]-1);
  }
  for(int i=1; i<=m; ++i)cout<<ans[i]<<'\n';
  return 0;
}
```

::::
