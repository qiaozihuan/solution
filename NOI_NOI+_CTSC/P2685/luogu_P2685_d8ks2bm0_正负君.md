最短路、线段树。

## 题意

给定一个有 $n$ 个点和 $m$ 条边的无向带权图，求断掉哪一条边可以让 $1$ 到 $n$ 的最短路长度最大。

## 思路

如果断掉最短路以外的边肯定不影响，所以要断最短路里的。新的最短路一定是**最短路边 $\rightarrow$ 非最短路边 $\rightarrow$ 最短路边**状物，容易证明。

枚举每条不在最短路外的边 $(u,v)$，经过这条边的最短路就是 $dis(1,u)+w(u,v)+dis(v,n)$。其中 $dis(1,u)$ 和 $dis(v,n)$ 总是从最短路偏离开来的。可以预处理这些开始偏离的点，那这两点在最短路的中间链只要断了就有可能走这条新路，直接用线段树区间赋 $\min$，最后找最短路上的 $\max$ 即可。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<cstring>
#include<vector>
#include<queue>
using namespace std;
const int N=1e5+10,INF=0x3f3f3f3f;
int n,m,edgecnt=1,tot,head[N],l[N],r[N],dis1[N],disn[N],id[N],maxx,cnt;
bool vis[N],in[N*4];
vector<int>link,ans;
struct node
{
  int id,dis;
  bool operator<(const node&x)const
  {
    return dis>x.dis;
  }
};
priority_queue<node>q;
struct edge
{
  int from,to,w,nxt;
} e[N*4];
void add(int u,int v,int w)
{
  e[++edgecnt]= {u,v,w,head[u]};
  head[u]=edgecnt;
  return;
}
struct segmenttree
{
  int minn[N*4];
  int ls(int u)
  {
    return u*2;
  }
  int rs(int u)
  {
    return u*2+1;
  }
  void build(int u,int l,int r)
  {
    minn[u]=INF;
    if(l==r)return;
    int mid=l+(r-l)/2;
    build(ls(u),l,mid);
    build(rs(u),mid+1,r);
    return;
  }
  void update(int u,int l,int r,int ql,int qr,int x)
  {
    if(ql<=l&&r<=qr)
    {
      minn[u]=min(minn[u],x);
      return;
    }
    int mid=l+(r-l)/2;
    if(ql<=mid)update(ls(u),l,mid,ql,qr,x);
    if(mid<qr)update(rs(u),mid+1,r,ql,qr,x);
    return;
  }
  int query(int u,int l,int r,int pos)
  {
    if(l==r)return minn[u];
    int mid=l+(r-l)/2,res=minn[u];
    if(pos<=mid)res=min(res,query(ls(u),l,mid,pos));
    else res=min(res,query(rs(u),mid+1,r,pos));
    return res;
  }
} t;
void Dijkstra()
{
  memset(vis,0,sizeof vis);
  memset(dis1,0x3f,sizeof dis1);
  q.push({1,0});
  dis1[1]=0;
  while(!q.empty())
  {
    int u=q.top().id,d=q.top().dis;
    q.pop();
    if(vis[u])continue;
    vis[u]=true;
    for(int i=head[u],v,w; i; i=e[i].nxt)
    {
      v=e[i].to;
      w=e[i].w;
      if(dis1[v]>d+w)
      {
        dis1[v]=d+w;
        q.push({v,dis1[v]});
      }
    }
  }
  memset(vis,0,sizeof vis);
  memset(disn,0x3f,sizeof disn);
  q.push({n,0});
  disn[n]=0;
  while(!q.empty())
  {
    int u=q.top().id,d=q.top().dis;
    q.pop();
    if(vis[u])continue;
    vis[u]=true;
    for(int i=head[u],v,w; i; i=e[i].nxt)
    {
      v=e[i].to;
      w=e[i].w;
      if(disn[v]>d+w)
      {
        disn[v]=d+w;
        q.push({v,disn[v]});
      }
    }
  }
  return;
}
void getlink()
{
  memset(vis,0,sizeof vis);
  int u=1;
  link.push_back(0);
  link.push_back(1);
  while(u!=n)
  {
    for(int i=head[u],v,w; i; i=e[i].nxt)
    {
      v=e[i].to;
      w=e[i].w;
      if(disn[u]==disn[v]+w)
      {
        u=v;
        link.push_back(v);
        in[i]=in[i^1]=true;
        break;
      }
    }
  }
  tot=link.size()-1;
  for(int i=1; i<=tot; ++i)id[link[i]]=i;
  return;
}
void dfsl(int u)
{
  for(int i=1; i<=tot; ++i)vis[link[i]]=true;
  for(int i=head[u],v,w; i; i=e[i].nxt)
  {
    v=e[i].to;
    w=e[i].w;
    if(vis[v])continue;
    if(dis1[u]+w==dis1[v])
    {
      l[v]=l[u];
      vis[v]=true;
      dfsl(v);
    }
  }
  return;
}
void dfsr(int u)
{
  for(int i=1; i<=tot; ++i)vis[link[i]]=true;
  for(int i=head[u],v,w; i; i=e[i].nxt)
  {
    v=e[i].to;
    w=e[i].w;
    if(vis[v])continue;
    if(disn[u]+w==disn[v])
    {
      r[v]=r[u];
      vis[v]=true;
      dfsr(v);
    }
  }
  return;
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>n>>m;
  if(n==1)
  {
    cout<<"0 "<<m<<'\n';
    exit(0);
  }
  for(int i=1,u,v,w; i<=m; ++i)
  {
    cin>>u>>v>>w;
    add(u,v,w);
    add(v,u,w);
  }
  Dijkstra();
  getlink();
  t.build(1,1,tot-1);
  memset(vis,0,sizeof vis);
  for(int i=1; i<=tot; ++i)
  {
    l[link[i]]=i;
    vis[link[i]]=true;
  }
  for(int i=1; i<=tot; ++i)dfsl(link[i]);
  memset(vis,0,sizeof vis);
  for(int i=1; i<=tot; ++i)
  {
    r[link[i]]=i;
    vis[link[i]]=true;
  }
  for(int i=1; i<=tot; ++i)dfsr(link[i]);
  for(int i=2; i<=2*m+1; ++i)if(!in[i])
    {
      int u=e[i].from,v=e[i].to,w=e[i].w;
      if(l[u]<r[v])t.update(1,1,tot-1,l[u],r[v]-1,dis1[u]+w+disn[v]);
    }
  ans.push_back(0);
  for(int i=1; i<tot; ++i)
  {
    int val=t.query(1,1,tot-1,i);
    if(val>maxx)
    {
      maxx=val;
      cnt=1;
    }
    else if(val==maxx)++cnt;
  }
  if(maxx==dis1[n])cnt+=m-tot+1;
  cout<<maxx<<' '<<cnt<<'\n';
  return 0;
}
```

::::
